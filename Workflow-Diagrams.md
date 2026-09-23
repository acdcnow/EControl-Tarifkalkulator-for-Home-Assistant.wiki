# Workflow Diagrams

**Integration:** E-Control Tarifkalkulator for Home Assistant
**Version:** 1.0.0

The behaviour of the integration over time: setup, the update cycle, an options
change and every failure path.

> **Rendering note.** The diagrams are Mermaid. In a sequence diagram a semicolon
> terminates the statement, so the labels below avoid semicolons and arrows made
> of ASCII characters on purpose.

---

## 1. Setup of a config entry

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant CF as Config flow
    participant API as E-Control interface
    participant CE as Config entry
    participant CO as Coordinator

    U->>CF: Add integration
    CF->>CF: Show source, postal code, customer group, energy types
    U->>CF: Public source, postal code 1010, power and gas
    alt Source is the partner interface
        U->>CF: Credentials and endpoint
        CF->>API: GET ui-configuration
        CF->>API: GET grid-operators
        API-->>CF: 401 or grid operator
    end
    CF->>CF: Validate the postal code and the selection
    CF->>CF: Unique id source + zip + sorted types
    CF->>CF: Ask for the consumption of each type
    U->>CF: 3500 kWh and 15000 kWh
    CF->>API: GET ui-configuration and GET grid-operators
    API-->>CF: grid operator and grid area
    CF->>CE: Create entry with data and options
    CE->>CO: Construct the coordinator
    CO->>API: GET grid-operators per type
    API-->>CO: operator id, grid area id, brand
    CO->>API: POST products search per type
    API-->>CO: default product and product list
    CO->>API: POST rate per type
    API-->>CO: rated products
    CO->>CE: runtime data with client and coordinator
    CE->>U: Sensors and one device per energy type
```

## 2. The one-time target resolution

```mermaid
flowchart TD
    A[Start of the first refresh] --> B{More configured energy types}
    B -- yes --> C[GET grid-operators with zip and energy type]
    C --> D{Operator returned}
    D -- no --> E[Record failed reason for this type] --> B
    D -- yes --> F[Store grid operator id, grid area id and name]
    F --> G[Take the brand from brandHome]
    G --> H{Product already configured}
    H -- yes --> K{Product id known}
    H -- no --> I[POST products search for the brand]
    I --> J{Products returned}
    J -- no --> E
    J -- yes --> L[Keep the product marked as defaultId] --> K
    K -- no --> M[Record failed reason - a product is mandatory] --> B
    K -- yes --> B
    B -- no --> N{Any target resolved}
    N -- no --> O[Raise UpdateFailed - the entry is retried]
    N -- yes --> P[Continue with the first comparison]
```

## 3. Update cycle

```mermaid
sequenceDiagram
    autonumber
    participant HA as Home Assistant
    participant CO as Coordinator
    participant API as E-Control interface
    participant S as Sensors

    HA->>CO: Refresh after update_interval hours
    loop Every configured energy type
        CO->>API: POST rate with comparisonOptions
        alt Answer received
            API-->>CO: ratedProducts
            CO->>CO: Parse, sort and filter the offers
        else Request failed
            API-->>CO: Error status or network failure
            CO->>CO: Remember the reason for this type
        end
    end
    alt At least one comparison succeeded
        CO-->>HA: New data
        HA->>S: Write states and attributes
    else Every comparison failed
        CO-->>HA: UpdateFailed with the collected reasons
        HA->>S: Mark the entities unavailable, keep the last values
    end
```

## 4. Options change

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant OF as Options flow
    participant CO as Coordinator
    participant API as E-Control interface

    U->>OF: Configure the integration
    OF->>U: Menu with settings and product
    alt Settings
        U->>OF: Consumption, discounts, period, interval, offer count
    else Product
        OF->>CO: Load the product list per energy type
        alt No product list available
            OF->>U: Abort with no_products
        else Products available
            U->>OF: Energy type
            U->>OF: Product or keep automatic default
        end
    end
    OF->>OF: Write the options
    OF->>U: Reload the entry because automatic_reload is enabled
    Note over CO,API: The reload repeats setup and the first refresh
```

## 5. Failure paths

```mermaid
flowchart TD
    A[Request or setup step] --> B{Failure kind}
    B -- Network or timeout --> C[EControlConnectionError]
    B -- 401 or 403 --> D[EControlAuthError]
    B -- 400 or 422 --> E[EControlValidationError with err_code and fields]
    B -- Other status e.g. 500 RCGATE_UNK01 --> F[EControlApiError]
    C --> G{Where did it happen}
    D --> G
    E --> G
    F --> G
    G -- Config flow --> H[Form error cannot_connect, invalid_auth or invalid_response]
    G -- First refresh target resolution --> I{Any other type usable}
    I -- yes --> J[Record failed reason and continue with the other types]
    I -- no --> K[UpdateFailed to ConfigEntryNotReady with the real reason]
    G -- Update cycle --> L{Something fetched}
    L -- yes --> M[Only this type is unavailable, failed_reason is published]
    L -- no --> N[UpdateFailed, entities keep the last values]
```

## 6. Money and price derivation

```mermaid
flowchart LR
    A[annualGrossRate as a string of cents 115455.360000] --> B[as_cents]
    B --> C[Decimal 1154.55 EUR]
    C --> D[Offer.annual_cost]
    D --> E[Sort and pick the cheapest]
    D --> F[price_per_kwh with consumption]
    F --> G[28.44 ct per kWh]
    D --> H[Sensor state as float]
    C --> I[Attribute as float]
```

## 7. Entity availability per energy type

```mermaid
stateDiagram-v2
    [*] --> Setup: Entry set up
    Setup --> Available: Target resolved and comparison succeeded
    Setup --> Unavailable: Target resolution failed
    Available --> Available: Next refresh succeeded
    Available --> Unavailable: Refresh of this type failed
    Unavailable --> Available: A later refresh succeeded
    Available --> Stale: All types failed at once
    Stale --> Available: A later refresh succeeded
    note right of Unavailable
        failed_reason explains why
        the type has no result
    end note
    note right of Stale
        The last values stay visible
        as stale attributes
    end note
```

## 8. Entity and device creation

```mermaid
flowchart TD
    A[async_setup_entry of the sensor platform] --> B[Read coordinator.energy_types]
    B --> C{More types}
    C -- yes --> D{Result for this type available}
    D -- no --> E[Create the three unconditional sensors]
    D -- yes --> F[Create the five sensors of that type]
    E --> G[Next type]
    F --> G
    G --> C
    C -- no --> H[Add the entities]
    H --> I[One device per energy type in the registry]
```

## 9. Comparison product resolution and the saving

```mermaid
sequenceDiagram
    autonumber
    participant CO as Coordinator
    participant API as Interface
    participant S as Sensor

    CO->>API: POST products search for the brand
    API-->>CO: productData and defaultId
    CO->>CO: Keep the defaultId product as comparison product
    CO->>API: POST rate with comparisonOptions
    API-->>CO: ratedProducts with the comparison flag
    CO->>S: cheapest offer, own product, maxSaving
    S->>S: possible saving equals maxSaving when the product was returned
    Note over S: annualSaving is never negative, extra costs appear as extra_cost_eur
```

## 10. Diagnostics download

```mermaid
flowchart LR
    A[Download diagnostics] --> B[async_get_config_entry_diagnostics]
    B --> C[Redact username and password]
    B --> D[Entry data and options]
    B --> E[Client configuration and settings per type]
    B --> F[Resolved targets and failed types]
    B --> G[Per-type summary - counts, range, cheapest, own product]
    G --> H[No full offer list to keep the download small]
```
