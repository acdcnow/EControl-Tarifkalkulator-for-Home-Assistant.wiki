# Software Design Document

**Integration:** E-Control Tarifkalkulator for Home Assistant
**Domain:** `econtrol`
**Version:** 1.0.1
**Target:** Home Assistant 2026.9.3 or newer

The *why* is in the [Architecture Design Document](Architecture-Design-Document),
the temporal behaviour in the [Workflow Diagrams](Workflow-Diagrams). This
document describes the structure and the contracts of the implementation.

---

## 1. Module inventory

| File | Lines | Responsibility | Depends on |
| :--- | ---: | :--- | :--- |
| `custom_components/econtrol/manifest.json` | 11 | Integration metadata (domain, version, iot_class, integration_type, docs) | — |
| `custom_components/econtrol/__init__.py` | ~60 | `async_setup_entry` / `async_unload_entry`, runtime data, platform forwarding, `ConfigEntryNotReady` translation | `coordinator`, `const` |
| `custom_components/econtrol/const.py` | ~200 | Configuration keys, enums (`EnergyType`, `ReferencePeriod`, `PriceView`), defaults, limits, `api_value()`, attribute names, labels | stdlib only |
| `custom_components/econtrol/config_flow.py` | ~630 | Config flow (user → partner → consumption) and options flow (menu → settings / product → product_select) | `api`, `const`, `coordinator` |
| `custom_components/econtrol/coordinator.py` | ~380 | `EnergyTypeSettings`, `ComparisonTarget`, `EControlRuntimeData`, `entry_settings()`, `parse_energy_settings()`, `EControlCoordinator` | `api`, `const` |
| `custom_components/econtrol/sensor.py` | ~315 | Sensor descriptions, entity classes, device info, `async_setup_entry` | `api`, `const`, `coordinator` |
| `custom_components/econtrol/diagnostics.py` | ~115 | Redacted diagnostics download with per-type summaries | `const`, `coordinator` |
| `custom_components/econtrol/api/__init__.py` | ~75 | `create_client()` factory plus the public re-exports of the package | all `api` modules |
| `custom_components/econtrol/api/constants.py` | ~160 | Base URLs, paths, query keys, body keys, response keys, error codes, timeouts | — |
| `custom_components/econtrol/api/errors.py` | ~80 | `EControlError`, `EControlConnectionError`, `EControlAuthError`, `EControlValidationError`, `EControlApiError` | — |
| `custom_components/econtrol/api/models.py` | ~515 | Coercion helpers, `GridOperator`, `ProductOption`, `Offer`, `RateResult`, `RateRequest` | `api.constants`, `const` |
| `custom_components/econtrol/api/base.py` | ~330 | `TarifkalkulatorClient` — transport, error mapping, parsing, request building | `aiohttp`, `api.*`, `const` |
| `custom_components/econtrol/api/client_public.py` | ~30 | Public adapter (`base_url` only) | `api.base` |
| `custom_components/econtrol/api/client_partner.py` | ~70 | Partner adapter (base URL, Basic auth, endpoint selection) | `api.base` |
| `custom_components/econtrol/strings.json` | 148 | English source translation (identical to `translations/en.json`) | — |
| `custom_components/econtrol/translations/de.json` | 148 | German translation | — |
| `custom_components/econtrol/brand/*.png` | — | `icon`, `icon@2x`, `logo`, `logo@2x`, `dark_logo`, `dark_logo@2x` | — |
| `tools/validate_repo.py` | ~245 | Consistency checks without Home Assistant | stdlib only |
| `tools/make_brand_images.py` | ~130 | Generates the brand assets | Pillow |
| `.github/workflows/validate.yml` | 32 | hassfest + HACS validation | — |

## 2. Structural view

```mermaid
graph TD
    subgraph core[Home Assistant]
        CE[ConfigEntry econtrol]
        CO[EControlCoordinator]
        ENT[EControlSensor x5 per type]
    end
    subgraph intg[custom_components/econtrol]
        INIT[__init__.py]
        CFLOW[config_flow.py]
        DIAG[diagnostics.py]
        COORD[coordinator.py]
        APIINIT[api/__init__.py - create_client]
        BASE[api/base.py - TarifkalkulatorClient]
        PUB[api/client_public.py]
        PART[api/client_partner.py]
        MOD[api/models.py]
    end
    CFLOW -->|creates| CE
    CE -->|runtime_data| INIT
    INIT --> COORD
    COORD --> APIINIT
    APIINIT --> PUB
    APIINIT --> PART
    PUB --> BASE
    PART --> BASE
    BASE --> MOD
    COORD --> ENT
    DIAG --> COORD
    DIAG --> MOD
```

Instance graph at runtime:

```mermaid
graph LR
    HA[hass] --> CE[ConfigEntry - econtrol 1..n]
    CE --> RT[runtime_data - EControlRuntimeData]
    RT --> CL[client - TarifkalkulatorClient]
    RT --> CO[coordinator - EControlCoordinator]
    CO --> SET[settings - dict energy_type to EnergyTypeSettings]
    CO --> TGT[targets - dict energy_type to ComparisonTarget]
    CO --> DAT[data - dict energy_type to RateResult]
    DAT --> OFF[offers - tuple of Offer]
```

## 3. Interface contracts

### 3.1 Base URLs

| Source | URL | Verified |
| :--- | :--- | :--- |
| `public` | `https://www.e-control.at/o/rc-public-rest` | ✅ `200`, no cookies, no headers required |
| `partner` (production) | `https://api.e-control.at/rc/1.0` | ❌ `401` for every path |
| `partner` (development) | `https://api-dev.e-control.at/rc/1.0` | ❌ `401`, Swagger at `https://api-dev.e-control.at/rc-doc/` |

The official documentation is reachable through
[e-control.at/webservice-information-zur-schnittstelle](https://www.e-control.at/webservice-information-zur-schnittstelle);
the credentials are issued by `tarifkalkulator@e-control.at`.

### 3.2 Endpoints used

| Method | Path | Query | Body | Used for |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/system-parameters/ui-configuration` | `locale=de` | — | Reachability / credential check (`async_validate`) |
| `GET` | `/rate-calculator/grid-operators` | `locale`, `zipCode`, `energyType` | — | Resolve `gridOperatorId`, `gridAreaId`, name, `brandHome` |
| `POST` | `/rate-calculator/energy-type/{ENERGY_TYPE}/rate` | `locale`, `isSmartMeter=false` | Request body (3.3), **with** `comparisonOptions` | The tariff comparison |
| `POST` | `/brands/{brandId}/products/{segment}/search` | `locale`, `includeSmartMeter=false` | Same body **without** `comparisonOptions` | Default product (`defaultId`) and the product picker |

`{segment}` is `gas` for the gas category and `power` for both electricity
categories (`api/base.py::segment_for`).

**Deliberately not used.**

| Path | Observation |
| :--- | :--- |
| `/brands/customer-group/{group}/energy-type/{ET}/grid-operators/{id}` | `500 RCGATE_UNK01` without the session of the calculator. The comparison product is therefore resolved through the brand product search instead (AD-3). |
| `/rate-calculator/power/search-parameters` | `500` without the full frontend context. The integration builds the body from its own constants instead. |

### 3.3 Request body (`POST .../rate`)

```json
{
  "customerGroup": "HOME",
  "energyType": "POWER",
  "zipCode": 1010,
  "gridOperatorId": 10601,
  "gridAreaId": 651,
  "moveHome": false,
  "includeSwitchingDiscounts": true,
  "firstMeterOptions": {
    "productType": "MAIN",
    "standardConsumption": 4200,
    "smartMeterRequestOptions": {
      "smartMeterSearch": false,
      "loadProfileUpload": false,
      "consumptionType": null,
      "calculatedValues": null,
      "detailedValues": null,
      "lastUploadDate": null,
      "rateZoningTypes": null
    }
  },
  "comparisonOptions": {
    "brandId": 4651,
    "mainProductId": 1215776,
    "additionalProductId": null,
    "feedInProductId": null,
    "mainProductAssociationId": 112556,
    "additionalProductAssociationId": null,
    "feedInProductAssociationId": null,
    "productName": "...",
    "manualEntry": false,
    "mainBaseRate": null,
    "mainEnergyRate": null
  },
  "membership": null,
  "requirements": [],
  "priceView": "EUR_PER_YEAR",
  "referencePeriod": "ONE_YEAR",
  "searchPriceModel": "CLASSIC"
}
```

Field semantics:

| Field | Values | Notes |
| :--- | :--- | :--- |
| `customerGroup` | `HOME`, `BUSINESS` | Internal value `home` / `business` (AD-8). |
| `energyType` | `POWER`, `POWER_FEED_IN`, `GAS` | Also part of the path. |
| `firstMeterOptions.productType` | `MAIN`, `FEED_IN` | `FEED_IN` plus `annualConsumption` is the feed-in variant (AD-12). |
| `firstMeterOptions.standardConsumption` | 1 … 100000 | The yearly consumption of this energy type. |
| `comparisonOptions.*` | — | **Mandatory** — `422 SEAR_V_999` when `brandId`, `mainProductId` or `mainProductAssociationId` is missing (C-1 / AD-3). |
| `priceView` | `EUR_PER_YEAR` only | `CENT_PER_KWH` is answered with `500` (C-3 / AD-5). |
| `referencePeriod` | `ONE_YEAR`, `TWO_YEARS`, `THREE_YEARS` | User selectable. |
| `searchPriceModel` | `CLASSIC` | Fixed. |

### 3.4 Response fields that are consumed

| Level | Field | Mapped to |
| :--- | :--- | :--- |
| root | `gridOperatorName` | `RateResult.grid_operator_name` |
| root | `maxSaving` | `RateResult.max_saving` (cents → euro) |
| root | `annualRateRange.from` / `.to` | `RateResult.range_from` / `.range_to` |
| root | `ratedProducts[]` | `RateResult.offers` (sorted by annual cost) |
| offer | `id`, `associationId` | `Offer.product_id`, `Offer.association_id` |
| offer | `productName`, `brandId`, `brandName`, `supplierName` | `Offer.product_name`, `brand_id`, `brand_name`, `supplier_name` |
| offer | `annualGrossRate` | `Offer.annual_cost` (the sort key) |
| offer | `annualSaving` | `Offer.saving` (never negative, C-4) |
| offer | `annualRising` | `Offer.extra_cost` (C-4) |
| offer | `averageEnergyPriceInCentKWh`, `averageTotalPriceInCentKWh` | `Offer.energy_price_ct_per_kwh`, `Offer.total_price_ct_per_kwh` |
| offer | `baseRateWithTax` | `Offer.base_rate_eur` |
| offer | `comparison` | `Offer.is_current_product` (the configured comparison product) |
| offer | `contractTermInfo.*` | `Offer.price_guarantee_months`, `price_guarantee_until`, `price_guarantee_type`, `last_price_change` |
| offer | `changeLink.link` | `Offer.switch_url` |
| offer | `productProperties[]` | `Offer.flags` (`propName`), `Offer.flag_labels` (`defaultPropName`) |
| offer | `energySources.RENEWABLE` | `Offer.renewable_share` |
| offer | `versionState` | `Offer.is_online_only` (`ONLINE`) |

Every parser is tolerant: a missing or unexpected value becomes `None` instead of
aborting the whole comparison.

### 3.5 Internal contracts

**Config entry storage** (the contract between `config_flow.py` and `coordinator.py`):

```text
entry.data    = { source, zip_code, customer_group, energy_types[],
                  [username, password, url] }            # partner source only
entry.options = { scan_interval_hours, offer_count,
                  "power":        { consumption, include_switching_discounts,
                                    reference_period, [brand_id, brand_name,
                                    product_id, product_association_id,
                                    product_name] },
                  "gas":          { ... } }
entry.runtime_data = EControlRuntimeData(client, coordinator)
```

**Adapter interface** (`TarifkalkulatorClient`):

| Member | Contract |
| :--- | :--- |
| `source: ClassVar[str]` | Matches the `CONF_SOURCE` value (`public`, `partner`). |
| `base_url: str` (abstract property) | Without a trailing slash. |
| `_request_kwargs() -> dict` | Extra `aiohttp` request arguments (the partner adapter returns the `BasicAuth`). |
| `async_get_grid_operator(*, zip_code, energy_type) -> GridOperator \| None` | `None` when the postal code is not served; logs an ambiguity when several operators answer. |
| `async_get_products(request, *, brand_id) -> tuple[ProductOption, ...]` | Product list of a brand, `is_default` derived from `defaultId`. |
| `async_get_rates(request) -> RateResult` | Runs the comparison. |
| `async_validate(*, zip_code, energy_type) -> GridOperator \| None` | Raises an `EControlError` subclass on failure — used by the config flow. |
| `async_close() -> None` | No-op: the session belongs to Home Assistant. |
| `segment_for(energy_type) -> str` | `gas` or `power`. |

**Error hierarchy** (all raised by the client, all translated by the config flow):

| Exception | Raised for | Config flow error key |
| :--- | :--- | :--- |
| `EControlConnectionError` | `aiohttp.ClientError`, `TimeoutError`, malformed JSON | `cannot_connect` |
| `EControlAuthError` | `401`, `403` | `invalid_auth` |
| `EControlValidationError` | `400`, `422` — carries `err_code` and the field errors decoded from the nested `payload` string | `invalid_response` |
| `EControlApiError` | any other non-2xx status, and `500 RCGATE_UNK01` explicitly | `invalid_response` |

## 4. Component design

### 4.1 `const.py`

Single source of truth, no Home Assistant imports. Contains the enums
(`EnergyType`, `ReferencePeriod`, `PriceView`), the configuration keys, the
defaults and bounds of the options flow, the attribute names, and `api_value()`.
The `ENERGY_TYPE_LABELS` mapping provides the German device names
(`Strom Bezug`, `Strom Einspeisung`, `Gas`) — Home Assistant does not translate
device names, so they follow the language of the primary audience (Austria).

### 4.2 `api/`

* `constants.py` — every path, parameter, body and response key as a constant.
  A protocol change is a change in this file plus the parser.
* `errors.py` — the exception hierarchy. `EControlValidationError` carries
  `field_errors` as a tuple of `(field, message)` pairs.
* `models.py` — frozen, slotted dataclasses. `Offer.price_per_kwh()` derives
  ct/kWh; `RateResult.payable_offers` filters the offers with a usable price and
  `cheapest` / `own_product` / `priced_offer_count` are derived from it;
  `RateRequest.to_body(with_comparison=)` builds the request body for the rate
  endpoint and for the product search.
* `base.py` — the whole transport: one `_async_request()` with timeout, headers and
  optional body, `_decode()`, `_raise_for_error()`, `_parse_field_errors()`.
  Subclasses never touch HTTP.
* `client_public.py` / `client_partner.py` — configuration only.

### 4.3 `coordinator.py`

| Symbol | Purpose |
| :--- | :--- |
| `EnergyTypeSettings` | Consumption, discounts, period and the comparison product of one energy type. Mutable, so the resolved default product can be stored in it. |
| `ComparisonTarget` | `grid_operator_id`, `grid_area_id`, `grid_operator_name` of one energy type. |
| `EControlRuntimeData` | `client` + `coordinator`, stored in `ConfigEntry.runtime_data`. |
| `entry_settings(entry)` | `{**entry.data, **entry.options}` — options win. |
| `parse_energy_settings(entry)` | Turns the nested options into `dict[str, EnergyTypeSettings]`, skipping unknown types and types without a consumption (with a warning / an error in the log). |
| `EControlCoordinator.energy_types` | The configured energy types in entry order — the entity source of truth (AD-11). |
| `_async_setup()` | One-time target resolution; raises `UpdateFailed` only when nothing is usable (AD-7). |
| `_async_resolve_targets()` | Grid operator → brand → default product per type, recording failures in `failed`. |
| `_async_apply_default_product()` | Loads the product list and keeps the `defaultId` entry. |
| `_build_request()` | Builds the `RateRequest` of one energy type. |
| `async_get_products(energy_type)` | `(id, name)` pairs for the options flow. |
| `_async_update_data()` | One comparison per type, per-type failure collection, `UpdateFailed` only when nothing succeeded. |

### 4.4 `sensor.py`

`EControlSensorDescription` extends `SensorEntityDescription` with `value_fn`,
`attributes_fn` and `exists_fn`. Five descriptions per energy type:

| Key | Device class / state class | Unit | `exists_fn` |
| :--- | :--- | :--- | :--- |
| `cheapest_offer` | `MONETARY` / `TOTAL` | € | — |
| `cheapest_price_per_kwh` | — / `MEASUREMENT` | ct/kWh | — |
| `own_product` | `MONETARY` / `TOTAL` | € | `own_product is not None` |
| `possible_saving` | `MONETARY` / `TOTAL` | € | `own_product is not None` |
| `offers` | — / `MEASUREMENT`, `EntityCategory.DIAGNOSTIC` | — | — |

`EControlSensor` (a `CoordinatorEntity` plus `SensorEntity`) resolves its own
result from `coordinator.data[energy_type]`, is `available` only when that result
exists, and exposes `failed_reason` when it does not. `unique_id` is
`{entry_id}_{energy_type}_{key}`, `has_entity_name` is `True`, so the entity id
derives from the device name plus the translated sensor name.

### 4.5 `config_flow.py`

| Step | Content |
| :--- | :--- |
| `user` | Source selector, postal code, customer group, energy types (multi select). Validates the postal code shape and that at least one type is selected, sets the unique id `{source}_{zip}_{sorted types}` and aborts on a duplicate. |
| `partner` | Only for `source = partner`: user name, password, endpoint (production / development). Validates against the live service. |
| `consumption` | One consumption field per selected energy type inside a `section()`, plus the shared discount switch and comparison period. Validates the credentials/endpoint once more, then creates the entry with the options skeleton. |
| `init` (options) | `async_show_menu(["settings", "product"])`. |
| `settings` (options) | Consumption per type, discounts, comparison period, update interval in hours, number of offers in the attributes. |
| `product` (options) | Selects the energy type whose comparison product should change (skipped when no product list can be loaded → abort `no_products`). |
| `product_select` (options) | The product picker of that energy type, including *Keep automatic default*. |

The nested consumption schema uses `homeassistant.data_entry_flow.section()`,
which is why the translations address those fields as
`config.step.consumption.sections.consumption.data.<energy_type>`.

### 4.6 `diagnostics.py`

`async_get_config_entry_diagnostics()` publishes the entry data and options with
`async_redact_data` (user name, password), the client configuration, the parsed
per-type settings, the resolved targets, the failed types and a per-type
comparison summary (counts, range, cheapest, own product). The full offer list is
deliberately **not** included — it is several hundred kilobytes and adds no
diagnostic value.

## 5. Dynamic behaviour

Summarised here, drawn in the [Workflow Diagrams](Workflow-Diagrams).

| Phase | Sequence |
| :--- | :--- |
| **Setup** | `async_setup_entry` → coordinator construction (settings parsed from the entry) → `async_config_entry_first_refresh` → `_async_setup` (target resolution per type) → `_async_update_data` (first comparison) → `runtime_data` → platform forwarding → entities. |
| **Update** | Every `update_interval` hours → `_async_update_data` → one `POST .../rate` per configured type with a resolved target → results stored in `coordinator.data` → entities write their state. |
| **Options change** | Options flow → `async_create_entry` → `OptionsFlowWithReload` reloads the entry → new coordinator → new comparisons. |
| **Failure** | Per type: reason in `failed`, entity `unavailable`, `failed_reason` attribute. All types failed: `UpdateFailed`, entities keep their last values. Setup failed: `ConfigEntryNotReady(reason)`, Home Assistant retries. |

## 6. Error handling matrix

| Situation | Detected by | Reaction |
| :--- | :--- | :--- |
| Postal code is not four digits | Config flow | Field error `invalid_zip_code`. |
| No energy type selected | Config flow | Field error `no_energy_type`. |
| Entry with the same source / postal code / types exists | Config flow | Abort `already_configured`. |
| Endpoint unreachable | `EControlConnectionError` in the flow | Form error `cannot_connect`. |
| Credentials rejected (partner) | `EControlAuthError` in the flow | Form error `invalid_auth`. |
| Unexpected answer / `422` / `500` | `EControlValidationError` / `EControlApiError` in the flow | Form error `invalid_response`, `err_code` in the log. |
| First refresh cannot prepare a single comparison | `_async_setup` | `UpdateFailed` → `ConfigEntryNotReady(reason)`, retry by Home Assistant, entities not created yet. |
| One energy type cannot be resolved | `_async_resolve_targets` | `failed[type]`, `LOGGER.error`, the other types continue. |
| No product for a brand | `_async_resolve_targets` | `failed[type]` with the reason "requires one for every query". |
| One comparison fails during an update | `_async_update_data` | `failed[type]`, `LOGGER.warning`, the entity becomes `unavailable`, other entities keep working. |
| All comparisons fail during an update | `_async_update_data` | `UpdateFailed` with the collected reasons, entities keep their last values and are `unavailable`. |
| Interface returns an offer without a price | `RateResult.payable_offers` | The offer is ignored for the sensors, still visible in the full list attribute. |
| No offer left after filtering | Sensor `value_fn` | `None` → the entity state is unknown, `failed_reason` is not set (the comparison itself worked). |
| No product list for the options picker | Options flow | Abort `no_products`. |
| Unload | `async_unload_entry` | Platforms unloaded, client closed (the session stays with Home Assistant). |

## 7. Localisation

* `strings.json` is the English source and is **byte identical** to
  `translations/en.json`; `tools/validate_repo.py` enforces that.
* `translations/de.json` is the primary audience translation (Austria).
* Translation keys follow the hassfest schema:
  * `config.step.<step>.data.<field>` for plain fields,
  * `config.step.consumption.sections.consumption.data.<energy_type>` for fields
    inside the `section()`,
  * `options.step.<step>.data.<field>` / `options.step.init.menu_options.<step>`,
  * `config.error.*`, `config.abort.*`, `options.abort.*`,
  * `selector.<translation_key>.options.<value>` for selector options,
  * `entity.sensor.<translation_key>.name` for the sensors.
* Selector option values are the internal lower case identifiers, which is what
  the hassfest translation key validator requires (`[a-z0-9-_]+`).
* Output values that are **not** translated by Home Assistant are German:
  the device names (`E-Control Strom Bezug`, `E-Control Gas`, …) and the sensor
  attributes (they are data, not UI text).
* hassfest rejects URLs and HTML inside translation values — descriptions must
  use plain text or placeholders.

## 8. Build, verification and release

**Local checks (no Home Assistant needed):**

```powershell
python tools\validate_repo.py       # JSON, translations, manifest order, referenced keys
python tools\make_brand_images.py   # regenerates custom_components/econtrol/brand/*
```

**CI:** `.github/workflows/validate.yml` runs on every push, on pull requests and
nightly:

| Job | Action | What it validates |
| :--- | :--- | :--- |
| `hassfest` | `home-assistant/actions/hassfest` | Manifest keys and order, translations against the schema, file layout, `strings.json` |
| `hacs` | `hacs/action@main` with `category: integration` | Repository layout, `hacs.json`, manifest minimum keys, brand assets, README |

**Release:** the HACS version is taken from the latest GitHub release tag (or the
last commit when no release exists). A release therefore consists of

1. bumping `version` in `manifest.json`,
2. updating the version badge in `README.md` and `info.md`,
3. creating a GitHub release with the tag `1.0.x` (HACS compares it with the
   `homeassistant` key of `hacs.json`).

**Not covered by automation:** a real Home Assistant runtime. Home Assistant
2026.9 requires Python ≥ 3.14, and the integration talks to a live external
service, so the first comparison of a new release is verified manually against
the public calculator.

## 9. Coding conventions

* Python ≥ 3.14 syntax as required by the target Home Assistant: `from __future__ import annotations`,
  PEP 604 unions, `StrEnum`, `@dataclass(frozen=True, slots=True)`, `Self`.
* Every module, class and public method has an English docstring; non-obvious
  protocol behaviour is documented where it is implemented.
* No Home Assistant imports in `const.py` and in `api/constants.py`, no protocol
  knowledge in `sensor.py`.
* Configuration entry data is read through `entry_settings()` / `parse_energy_settings()`,
  never by indexing `entry.data` in a platform.
* Money is `Decimal` inside the integration; `float()` only at the entity boundary.
* Internal enum values are lower case, the wire format is produced by `api_value()`.
* Attributes are named after the `ATTR_*` constants of `const.py`, so the entity
  and the diagnostics download cannot drift apart.
* Line length 88, 4 spaces, double quotes (as in Home Assistant core).

## 10. Traceability

| Architecture decision | Implementation |
| :--- | :--- |
| AD-1 adapter layer | `api/base.py`, `api/client_public.py`, `api/client_partner.py`, `api/__init__.py::create_client` |
| AD-2 public default, partner flagged | `const.DEFAULT_SOURCE`, `api/client_partner.py` docstring, `config_flow.async_step_partner` |
| AD-3 mandatory comparison product | `coordinator._async_resolve_targets`, `_async_apply_default_product`, `api/models.RateRequest.to_body(with_comparison=True)`, options flow `product` / `product_select` |
| AD-4 `Decimal` money | `api/models.as_cents`, `Offer.annual_cost`, `float()` only in `to_attributes` / sensor `value_fn` |
| AD-5 derived ct/kWh | `Offer.price_per_kwh`, `const.PriceView` |
| AD-6 one device per type | `sensor.EControlSensor.device_info`, `DeviceEntryType.SERVICE` |
| AD-7 partial availability | `coordinator.failed`, `_async_update_data`, `__init__.async_setup_entry`, `sensor.extra_state_attributes` |
| AD-8 lower case values | `const.EnergyType`, `const.api_value`, `api/models.to_body`, `api/base` (path and query) |
| AD-9 one coordinator | `coordinator.EControlCoordinator`, `setup_method`, `update_interval` |
| AD-10 immediate options | `config_flow.EControlOptionsFlow(OptionsFlowWithReload)` |
| AD-11 entities for configured types | `coordinator.energy_types`, `sensor.async_setup_entry` |
| AD-12 experimental feed-in | `const.EnergyType.POWER_FEED_IN` warning, `api/models.to_body` (`productType`, `annualConsumption`), README, wiki |
| AD-13 assets and checks in the repo | `tools/`, `.github/workflows/validate.yml`, `custom_components/econtrol/brand/` |

## 11. References

* [Architecture Design Document](Architecture-Design-Document)
* [Workflow Diagrams](Workflow-Diagrams)
* [E-Control interface information](https://www.e-control.at/webservice-information-zur-schnittstelle)
* [Home Assistant developer documentation: manifest](https://developers.home-assistant.io/docs/creating_integration_manifest)
* [Home Assistant developer documentation: config flow](https://developers.home-assistant.io/docs/config_entries_config_flow_handler)
* [Home Assistant developer documentation: options flow](https://developers.home-assistant.io/docs/config_entries_options_flow_handler)
* [Home Assistant developer documentation: fetching data](https://developers.home-assistant.io/docs/integration_fetching_data)
* [Home Assistant developer documentation: sensor entity](https://developers.home-assistant.io/docs/core/entity/sensor)
* [Home Assistant developer documentation: translations](https://developers.home-assistant.io/docs/internationalization/core)
* [Home Assistant developer documentation: brand images](https://developers.home-assistant.io/docs/creating_integration_file_structure#brand-images---brand)
