# E-Control Tarifkalkulator for Home Assistant

This wiki documents the **E-Control Tarifkalkulator** integration for Home
Assistant: what it does, how it is built, which interface it speaks to and how to
extend it.

The integration compares Austrian electricity, gas and feed-in tariffs for a
postal code using the tariff calculator of the Austrian regulator
[E-Control](https://www.e-control.at/tarifkalkulator) and publishes the result as
Home Assistant sensors.

> **Community project.** Not affiliated with, endorsed by or supported by
> E-Control or by any energy supplier whose tariffs are compared.

## What the integration answers

| Question | Entity |
| :--- | :--- |
| What is the cheapest offer for my consumption? | `Cheapest offer` (EUR per year) |
| What does that offer cost per kWh? | `Cheapest offer price per kWh` (ct/kWh) |
| What do I pay with the product I hold today? | `Own product` (EUR per year) |
| How much would switching save me? | `Possible saving` (EUR per year) |
| Which offers were found, and at which price? | `Offers` (count, full list as attributes) |

Every configured energy type gets its own **device**, so electricity, gas and
feed-in never collide in a dashboard.

## Documentation map

| Document | Answers |
| :--- | :--- |
| 🏛️ **[Architecture Design Document](Architecture-Design-Document)** | Why does the integration look the way it does? Which decisions were taken, which alternatives were rejected, which constraints exist? |
| 🔧 **[Software Design Document](Software-Design-Document)** | How is it built? Module inventory, interface contracts, component design, error handling, traceability. |
| 🔄 **[Workflow Diagrams](Workflow-Diagrams)** | How does it behave over time? Setup, update cycle, options change, failure paths. |
| 🏠 **Home** (this page) | Where do I start? What is supported, what is not, which document do I need? |

## Support matrix

### Data sources

| Source | Status | Credentials | Notes |
| :--- | :--- | :--- | :--- |
| **Public interface** (`/o/rc-public-rest`) | ✅ Verified | none | The endpoint behind the public calculator. Default and recommended. |
| **Partner interface** (`api.e-control.at/rc/1.0`) | ⚠️ Unverified | user name + password | The contractual interface for comparison portals. Every request answered `401` during development, so the resource paths are derived from the public interface. Treat it as best effort. |

### Categories

| Category | Internal value | Status | Notes |
| :--- | :--- | :--- | :--- |
| Electricity consumption (*Strom Bezug*) | `power` | ✅ Verified | 107 offers for the reference grid area. |
| Gas (*Gas*) | `gas` | ✅ Verified | Own grid area and grid operator. |
| Electricity feed-in (*Strom Einspeisung*) | `power_feed_in` | 🧪 Experimental | Uses `firstMeterOptions.productType = FEED_IN`. The public endpoint answered `500 RCGATE_UNK01` for the reference grid area. |

### Customer groups

| Group | Status |
| :--- | :--- |
| `home` (households) | ✅ Verified |
| `business` | ⚠️ Selectable, not verified end to end |

## Quick start

1. Install the integration (HACS custom repository, or copy
   `custom_components/econtrol` into your configuration directory).
2. **Settings → Devices & Services → Add Integration → E-Control Tarifkalkulator**
3. Choose the data source, enter your postal code, select the energy types and
   enter the yearly consumption of each one.
4. The grid operator and the comparison product are resolved automatically.

The full user documentation (options, entities, attributes, troubleshooting) is
in the **[README](https://github.com/acdcnow/EControl-Tarifkalkulator-for-Home-Assistant#readme)**.

## Version matrix

| Integration | Home Assistant | Python | Documentation |
| :--- | :--- | :--- | :--- |
| 1.0.1 (branch `main`) | **2026.9.3** or newer | ≥ 3.14 (requirement of Home Assistant) | This wiki |

## Repository map

| Path | Content |
| :--- | :--- |
| `custom_components/econtrol/__init__.py` | Entry points, runtime data, platform setup |
| `custom_components/econtrol/config_flow.py` | Config flow (source, postal code, energy types, consumption) and options flow (settings, comparison product) |
| `custom_components/econtrol/coordinator.py` | `DataUpdateCoordinator`, one comparison per energy type, target resolution |
| `custom_components/econtrol/sensor.py` | Five sensor descriptions per energy type, one device per energy type |
| `custom_components/econtrol/diagnostics.py` | Diagnostics download with redacted credentials |
| `custom_components/econtrol/api/` | Transport, adapters (public/partner), models, error types, protocol constants |
| `custom_components/econtrol/translations/` | English and German translations, `strings.json` |
| `tools/validate_repo.py` | Dependency free consistency checks (translations, manifest order, referenced keys) |
| `tools/make_brand_images.py` | Generates the brand assets |
| `.github/workflows/validate.yml` | hassfest and HACS validation |

## Data quality notes

* All amounts are **gross** (including taxes and levies) and depend on the
  configured yearly consumption — a tariff comparison without a consumption is
  meaningless.
* The interface transports money as **strings of cents** with six decimals
  (`"115455.360000"` = EUR 1154.55).
* The interface only reports **yearly totals**; the `ct/kWh` value is the
  client side division that the calculator frontend performs as well.
* `annualSaving` is never negative on the interface side. Offers that are more
  expensive than the comparison product carry their difference in
  `extra_cost_eur`.
* Offers without a calculable price ("Komplexe Preisgestaltung", shown as
  `0,00`) are filtered out before the cheapest offer is picked.

## Where to start

| I want to … | Read |
| :--- | :--- |
| … understand why a design decision was taken | [Architecture Design Document](Architecture-Design-Document) |
| … know which HTTP call carries which field | [Software Design Document](Software-Design-Document) → *Interface contracts* |
| … know what happens when the interface fails | [Workflow Diagrams](Workflow-Diagrams) → *Failure paths* |
| … add a provider, a category or an entity | [Software Design Document](Software-Design-Document) → *Component design* and *Traceability* |
| … change a translation | [Software Design Document](Software-Design-Document) → *Localisation* |
