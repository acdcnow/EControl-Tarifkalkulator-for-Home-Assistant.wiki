# Architecture Design Document

**Integration:** E-Control Tarifkalkulator for Home Assistant
**Domain:** `econtrol`
**Version:** 1.0.1
**Target:** Home Assistant 2026.9.3 or newer

This document explains *why* the integration looks the way it does. The
*how* — module inventory, interface contracts, component design — is in the
[Software Design Document](Software-Design-Document); the temporal behaviour is in
the [Workflow Diagrams](Workflow-Diagrams).

---

## 1. Purpose and scope

The integration answers one question with a number instead of a browser tab:

> How much would I pay for electricity or gas at my postal code right now, and how
> much would a change of provider save me?

In scope:

* Tariff comparison for **electricity consumption**, **gas** and **electricity
  feed-in** for a postal code and a yearly consumption,
* the **cheapest offer** of that comparison,
* the price of the **product the user holds** and the resulting **saving**,
* the complete **offer list** as structured data,
* a comparison **product that the user can pick** (the contract they hold today).

Out of scope:

* contract handling or switching (the integration only links to the supplier),
* historical price series (the interface has no history),
* grid fees as a separate entity (they are part of every offer's yearly cost),
* writing anything back to the E-Control platform.

## 2. Context

| Actor / system | Relationship |
| :--- | :--- |
| **User** | Configures postal code, energy types, consumption; reads the sensors. |
| **Home Assistant core** | Owns the config entry lifecycle, the coordinator refresh cycle, the entity and device registry. The integration never bypasses it. |
| **Public E-Control interface** (`www.e-control.at/o/rc-public-rest`) | The endpoint behind the public [Tarifkalkulator](https://www.e-control.at/tarifkalkulator). No credentials. **The verified source.** |
| **Partner interface** (`api.e-control.at/rc/1.0`) | The contractual `rc` interface for comparison portals, requiring credentials issued by `tarifkalkulator@e-control.at`. Every request answered `401` during development. |
| **Grid operator** | Not called directly — the interface resolves the grid operator and the grid area from the postal code. |

```mermaid
graph LR
    User[User] -->|configures| CF[Config flow]
    CF --> Coordinator[Coordinator]
    Coordinator -->|HTTPS JSON| Public[Public interface]
    Coordinator -->|HTTPS JSON + Basic auth| Partner[Partner interface]
    Coordinator --> Entities[Sensors and devices]
    Entities --> User
    Public -.->|grid operator + offers| Coordinator
    Partner -.->|grid operator + offers| Coordinator
```

## 3. Architecture overview

```mermaid
graph TD
    subgraph HA[Home Assistant core]
        CE[Config entry]
        CO[DataUpdateCoordinator]
        ER[Entity and device registry]
    end
    subgraph Integration[custom_components/econtrol]
        CF[config_flow.py]
        COORD[coordinator.py]
        SENS[sensor.py]
        DIAG[diagnostics.py]
        subgraph API[api package]
            FACT[create_client factory]
            BASE[base.py - transport and parsing]
            CPUB[client_public.py]
            CPART[client_partner.py]
            MOD[models.py]
        end
    end
    CE --> COORD
    CF --> CE
    COORD --> CO
    COORD --> API
    SENS --> COORD
    DIAG --> COORD
    API --> MOD
    BASE --> MOD
    CPUB --> BASE
    CPART --> BASE
    FACT --> CPUB
    FACT --> CPART
    SENS --> ER
```

Three layers, each with exactly one reason to change:

| Layer | Responsibility | Changes when |
| :--- | :--- | :--- |
| **Transport** (`api/`) | HTTP, authentication, error mapping, payload parsing, request building | E-Control changes a field, a path or an error code |
| **Orchestration** (`coordinator.py`) | Resolve the grid operator and the comparison product once, then refresh one comparison per energy type | The refresh policy or the target resolution changes |
| **Presentation** (`sensor.py`, `config_flow.py`, `diagnostics.py`) | Entities, devices, options, translations | The user-visible surface changes |

## 4. Constraints

Constraints that shaped the design and cannot be negotiated away:

| # | Constraint | Consequence |
| :--- | :--- | :--- |
| C-1 | `comparisonOptions.brandId`, `mainProductId` and `mainProductAssociationId` are **mandatory** in every rate request (missing values are rejected with `HTTP 422 SEAR_V_999`). | The integration must always know a comparison product, even if the user is not interested in a comparison. |
| C-2 | Every monetary value is transported as a **string of cents** with six decimals (`"115455.360000"` = EUR 1154.55). | Money is parsed with `Decimal` at the model boundary, never with `float`. |
| C-3 | `priceView: "CENT_PER_KWH"` is rejected with `HTTP 500`. | ct/kWh has to be derived client side, exactly like the calculator frontend does. |
| C-4 | `annualSaving` is **never negative**; more expensive offers carry the difference in `annualRising`. | Sensors need both a "saving" and an "extra cost" value. |
| C-5 | Offers without a calculable price exist (`annualGrossRate: 0`, the calculator shows *Komplexe Preisgestaltung*). | They must be filtered out, otherwise a EUR 0 offer wins every comparison. |
| C-6 | The rate endpoint answers with roughly 465 kB for ~107 offers. | The full list is capped before it is exposed as a sensor attribute. |
| C-7 | The interface has no history and no per-offer time series. | No statistics, only a snapshot with a timestamp. |
| C-8 | The feed-in category answered `500 RCGATE_UNK01` for the reference grid area. | Feed-in cannot be promised; the failure has to be isolated. |
| C-9 | Home Assistant 2026.9 requires Python ≥ 3.14 and the modern typed `ConfigEntry.runtime_data` pattern. | No legacy `hass.data` storage, no YAML platform setup. |

## 5. Architecture decisions

### AD-1 — Two data sources behind one adapter interface

**Context.** E-Control offers a credential-free public interface (what the
calculator itself uses) and a contractual partner interface for comparison
portals. The user asked for both, "like the ASM providers".

**Decision.** All protocol knowledge lives in `TarifkalkulatorClient`
(`api/base.py`). Subclasses only provide `base_url` and optionally a transport
hook:

* `PublicTarifkalkulatorClient` — `source = "public"`, no credentials.
* `PartnerTarifkalkulatorClient` — `source = "partner"`, adds
  `aiohttp.BasicAuth` through `_request_kwargs()`.

`create_client(session, config)` (`api/__init__.py`) is the only place that knows
which source is configured.

**Consequences.** A third source (for example an operator specific interface)
would be one new subclass plus one branch in the factory. The coordinator and all
entities are source agnostic.

**Rejected alternatives.** Two separate integrations (code duplication, two
device trees for the same tariff); a single client with `if source == ...`
throughout (leaks the distinction into every method).

### AD-2 — The public interface is the default, the partner interface is flagged

**Context.** The partner interface could not be exercised: the documented
endpoints (`api.e-control.at/rc/1.0`, `api-dev.e-control.at/rc/1.0`, the Swagger
UI) all answered `401`, and the credentials are issued by E-Control on request.
The partner resource paths in `client_partner.py` are therefore **derived from
the public interface**.

**Decision.** The public interface is the default (`DEFAULT_SOURCE`). The partner
client is shipped, but its docstring, the config flow description and this
document state that it is unverified. The partner flow validates the credentials
against the real service before the entry is created, so a wrong endpoint or a
wrong password fails in the flow instead of at runtime.

**Consequences.** A user with partner credentials is not blocked, but is warned.
If the paths turn out to be wrong, only `client_partner.py` needs to change.

**Rejected alternatives.** Omitting the partner client entirely (the user
explicitly asked for both); silently pretending it works (would produce support
requests instead of a clear statement).

### AD-3 — A comparison product is mandatory, so one is always resolved

**Context.** Constraint C-1. The rate endpoint refuses to answer without a
`comparisonOptions` object, even for a caller who only wants the cheapest offer.
The obvious source for a "current product" — the grid operator's brand — is
reachable through the grid operator response (`brandHome`), but the endpoint that
lists a customer group's products
(`/brands/customer-group/HOME/energy-type/.../grid-operators/...`) answers
`500 RCGATE_UNK01`, so it cannot be used.

**Decision.** During setup the coordinator resolves, per energy type:

1. the grid operator through `/rate-calculator/grid-operators` (fresh
   `gridOperatorId` **and** `gridAreaId`, both of which the rate request needs),
2. the operator's own brand from `brandHome`,
3. the brand's default product through
   `/brands/{brandId}/products/{segment}/search` and its `defaultId`.

That is exactly the selection the public calculator pre-selects. The options flow
additionally lets the user pick another product, so the *saving* can refer to the
contract the user actually holds.

**Consequences.** Comparable results without user interaction, and a meaningful
saving without requiring the user to know a product id. If the product list
cannot be loaded, the energy type is marked as failed instead of guessed
(see AD-7).

**Rejected alternatives.** Hard-coding a product id (breaks the moment E-Control
changes their catalogue); asking the user for a product id during setup (nobody
knows it); falling back to `null` for the comparison fields (rejected by the API
with `422`).

### AD-4 — Money is `Decimal`, the wire format is cents

**Context.** Constraint C-2 and C-3. Floating point money comparisons are a
classic source of "the cheaper offer is not the cheapest" bugs.

**Decision.** `as_cents()` converts the wire value into a `Decimal` of euro,
quantized to two decimals. Every model field that carries money is a `Decimal`.
`float()` is applied only when a value is published as a sensor state or
attribute, and `Offer.price_per_kwh()` rounds to two decimals because that is the
precision the calculator shows.

**Consequences.** Comparisons (`min`, sorting, `>` against zero) are exact. The
only place that changes representation is the Home Assistant boundary.

**Rejected alternatives.** `float` everywhere (rounding drift over 107 offers);
integer cents in the models (every consumer would have to remember the unit).

### AD-5 — ct/kWh is derived, not requested

**Context.** Constraint C-3: the interface accepts only `EUR_PER_YEAR`. The
"Cent / kWh" tab of the calculator is a client side division.

**Decision.** The integration sends `priceView: "EUR_PER_YEAR"` and derives
`ct/kWh` as `annual_cost × 100 ÷ consumption_kwh`, exposed by
`Offer.price_per_kwh()`. The result is documented as derived, not as reported.

**Consequences.** The sensor matches what the calculator displays, and one API
call answers both questions.

**Rejected alternatives.** A second request per offer (impossible — the parameter
is rejected); omitting the ct/kWh sensor (a large part of the value of the
integration).

### AD-6 — One device per energy type

**Context.** A single postal code can be compared for electricity, gas and
feed-in at the same time. Their offers are not comparable with each other, and the
`consumption_kwh` of each type means something completely different.

**Decision.** Each energy type becomes its own device with
`DeviceEntryType.SERVICE` and identifiers
`(DOMAIN, f"{entry_id}_{energy_type}")`. Its name is
`E-Control <label>` (for example `E-Control Strom Bezug`), the model is the
resolved grid operator.

**Consequences.** Dashboards, energy cards and Voice Assistants can address one
category at a time. Adding an energy type to an existing entry adds a device
instead of mixing values into the existing one.

**Rejected alternatives.** One device for everything (ambiguous units and
unusable entity ids); one device per offer (hundreds of devices, none of which is
stable across offers).

### AD-7 — Partial availability instead of all-or-nothing

**Context.** Constraints C-6 and C-8. Real-world failure modes:

* the postal code is served for electricity but not for feed-in,
* one comparison fails while the others succeed,
* the product list cannot be loaded for one type.

A design that fails the whole entry for one bad energy type would make a working
electricity comparison unusable because feed-in is unsupported.

**Decision.**

* `_async_resolve_targets()` records a per-type reason in `coordinator.failed`
  instead of raising.
* `_async_update_data()` fails per type as well, and only raises `UpdateFailed`
  when **no** comparison could be fetched.
* Entities are created for every **configured** type (see AD-11), so a failing
  type is visible as an `unavailable` entity with a `failed_reason` attribute
  instead of silently disappearing.
* `async_setup_entry` translates a first-refresh failure into
  `ConfigEntryNotReady(str(reason))` so the log names the real cause and Home
  Assistant retries.

**Consequences.** A degraded entry is still useful, and the failure is
attributable. The `failed` dictionary is part of the diagnostics download.

**Rejected alternatives.** All-or-nothing (one unsupported category disables the
integration); silently ignoring failures (the user would see stale values without
noticing).

### AD-8 — Lower case enum values, upper case on the wire

**Context.** The interface speaks `POWER`, `POWER_FEED_IN`, `GAS`, `HOME`,
`ONE_YEAR`. Home Assistant translation keys (selectors, entity states) must match
`[a-z0-9-_]+` — hassfest rejects upper case keys.

**Decision.** Internal values are lower case identifiers
(`power`, `power_feed_in`, `gas`, `home`, `business`, `one_year`, …), and
`const.api_value()` maps them to the wire format with `str.upper()` at every
boundary that leaves the integration (`RateRequest.to_body()`, the rate path, the
grid operator query, `segment_for()`).

**Consequences.** Selector options can be translated
(`selector.energy_type_option.options.power`), attributes read naturally
(`energy_type: power`), and the mapping lives in exactly one function.

**Rejected alternatives.** Upper case internally plus duplicate translation keys
(hassfest error); a hand written mapping table (pure overhead for
`lower → UPPER`).

### AD-9 — One coordinator, one entry, one comparison per type

**Context.** Home Assistant expects one config entry per logical unit of
configuration and provides the refresh policy through
`DataUpdateCoordinator`.

**Decision.** One `EControlCoordinator` per entry, typed as
`DataUpdateCoordinator[dict[str, RateResult]]`. The one-time resolution of grid
operator and product runs in `setup_method` (awaited by
`async_config_entry_first_refresh`), the comparisons run in
`_async_update_data()`. The update interval comes from the options and is applied
through the coordinator's `update_interval`.

**Consequences.** Retries, logging, entity availability and the "reload" button
of Home Assistant work without integration specific code. A manual
`hass.services.async_call` refresh is not needed.

**Rejected alternatives.** One coordinator per energy type (needs a coordination
layer above the coordinators, no benefit); a plain polling `async_track_time_interval`
(no availability, no diagnostics, no retry).

### AD-10 — Options take effect immediately

**Context.** Consumption, discount handling, comparison period and the comparison
product change what the interface is asked — the sensors would be wrong until the
next reload.

**Decision.** The options flow derives from `OptionsFlowWithReload`
(`automatic_reload = True`), so saving reloads the entry. No config entry update
listeners are registered anywhere in the integration, which is the precondition
of that base class.

**Consequences.** One code path for "options changed" — the reload — instead of
per-option update handling.

**Rejected alternatives.** A manual reload service call in the flow (easy to
forget); update listeners (the documented anti-pattern next to
`OptionsFlowWithReload`).

### AD-11 — Entities for configured types, not for successful types

**Context.** The obvious implementation creates entities while iterating
`coordinator.data`, which only contains the comparisons that succeeded during
setup.

**Decision.** `sensor.async_setup_entry` iterates `coordinator.energy_types`
(the configured set) and creates the unconditional sensors for each of them.
Conditional sensors (`own_product`, `possible_saving`) are only created when a
result with that product already exists, because they can never become available
otherwise.

**Consequences.** A failing energy type is visible and explainable
(`failed_reason`), and the entity ids stay stable across a temporary outage.

**Rejected alternatives.** Creating entities from `data` (invisible failures);
creating all five descriptions for a failed type as well (permanently `unknown`
entities that suggest a possibility that does not exist).

### AD-12 — Feed-in is shipped as experimental

**Context.** Constraint C-8. The feed-in comparison exists in the calculator
(`firstMeterOptions.productType = FEED_IN` with `annualConsumption`), but the
public endpoint answered `500 RCGATE_UNK01` for the combination that was tested.

**Decision.** `EnergyType.POWER_FEED_IN` is part of the integration, is
selectable, carries the same request builder — and is marked as experimental in
the code (`.. warning::` in `const.py`), in the README and in this wiki. Its
failures are isolated by AD-7.

**Consequences.** Users whose grid operator supports it get the comparison, users
whose operator does not get a clear reason instead of a broken integration.

**Rejected alternatives.** Hiding the category (the research shows the endpoints
exist); claiming support (would be dishonest given the verified `500`).

### AD-13 — Brand assets and checks live in the repository

**Context.** HACS requires brand assets (`brand/icon.png` at minimum) and a
repository description plus topics. hassfest validates the manifest, the
translations and the file layout.

**Decision.** The brand images are generated by `tools/make_brand_images.py` and
committed, so they can be regenerated instead of hand-edited. The dependency-free
`tools/validate_repo.py` checks what a bare checkout can check (JSON validity,
`strings.json` vs `translations/en.json`, key structure, manifest key order,
translation keys referenced by the code). `.github/workflows/validate.yml` runs
hassfest and the HACS action on every push and nightly.

**Consequences.** Translation drift and manifest key-order mistakes are caught
before a reviewer sees them. The remaining gap — a real Home Assistant runtime —
cannot be closed in CI without a test harness.

## 6. Quality goals

| Goal | How the architecture supports it |
| :--- | :--- |
| **Correct numbers** | `Decimal` money, cents conversion in one function, filtering of unpriced offers (AD-4, AD-5). |
| **Explainable failures** | Per-type failure reasons in `failed`, `failed_reason` attribute, diagnostics download (AD-7). |
| **Extensible** | One subclass per source, one description per entity, protocol constants in one module (AD-1, AD-6). |
| **Translation ready** | Lower case values as translation keys, `strings.json` + `en` + `de` (AD-8). |
| **No surprises for Home Assistant** | Core patterns only: config entry, coordinator, entity platform, options flow with reload (AD-9, AD-10). |

## 7. Known limitations and risks

| # | Limitation / risk | Mitigation |
| :--- | :--- | :--- |
| R-1 | The partner interface is unverified and may use different resource paths. | Clearly flagged in code, docs and the config flow; the public source stays the default. |
| R-2 | Feed-in may be unsupported for a grid area. | Experimental label, isolated failure (AD-7, AD-12). |
| R-3 | The public interface is undocumented and can change without notice. | All paths, query parameters and body keys are constants in `api/constants.py`; unknown fields are tolerated by the parsers. |
| R-4 | No automated runtime test exists (Home Assistant 2026.9 needs Python ≥ 3.14 and a running instance). | Static checks in `tools/validate_repo.py`, hassfest and the HACS action in CI. |
| R-5 | A comparison is only as good as the configured consumption. | Consumption is part of the options flow and visible in the attributes of every result. |
| R-6 | The offer list is capped to keep attributes small. | Cap is an option (1 … 50), default 10. |

## 8. Glossary

| Term | Meaning |
| :--- | :--- |
| **Tarifkalkulator** | The tariff calculator of the Austrian regulator E-Control. |
| **Grid operator** | The network operator of a postal code (`Wiener Netze GmbH`, …). Determines the grid area and the grid costs. |
| **Grid area** | The `gridAreaId` of the operator, required by every rate request. |
| **Brand** | The supplier brand (`brandHome` of the grid operator, otherwise the brand of an offer). |
| **Product** | A tariff of a brand, identified by `mainProductId` and `mainProductAssociationId`. |
| **Comparison product** | The product the savings are calculated against (normally the user's own contract). |
| **Offer** | One rateable product of a comparison (`ratedProducts` entry). |
| **Payable offer** | An offer with a calculable price greater than zero. |
| **Feed-in** | Remuneration for electricity fed into the grid (`POWER_FEED_IN`). |

## 9. References

* [Software Design Document](Software-Design-Document) — module inventory, contracts, components
* [Workflow Diagrams](Workflow-Diagrams) — setup, update cycle, failure paths
* [E-Control interface information](https://www.e-control.at/webservice-information-zur-schnittstelle)
* [E-Control Tarifkalkulator](https://www.e-control.at/tarifkalkulator)
* [Home Assistant: integration manifest](https://developers.home-assistant.io/docs/creating_integration_manifest)
* [Home Assistant: config entries](https://developers.home-assistant.io/docs/config_entries_index)
* [Home Assistant: data update coordinator](https://developers.home-assistant.io/docs/integration_fetching_data)
* [Home Assistant: data entry flow sections](https://developers.home-assistant.io/docs/data_entry_flow_index)
* [HACS: integration requirements](https://www.hacs.xyz/docs/publish/integration/)
