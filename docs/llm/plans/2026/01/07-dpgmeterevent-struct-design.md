# Plan: DpgMeterEvent Struct Design

**Date**: 2026-01-07@16:40

## Overview
Design a WASM-compatible `DpgMeterEvent` enum that represents events occurring during meter updates. This enum will be serialized and sent from Rust to JavaScript via WASM.

## Requirements

1. **Directionality**: Rust → JavaScript only (unidirectional)
2. **WASM Compatibility**: Must serialize cleanly for JavaScript consumption
3. **Extensibility**: New event types can be added by updating the enum (not dynamic)
4. **Type Property**: Must have a `type` field that identifies the event variant

## Event Types and Properties

### Value Change Events
| Event Type | Properties | Description |
|------------|-----------|-------------|
| `changed` | `meterIdentifier: String`, `fromValue: f32`, `toValue: f32` | Meter value changed |
| `filled` | `meterIdentifier: String` | Meter reached its maximum value |
| `depleted` | `meterIdentifier: String` | Meter reached its minimum value |

### State Change Events
| Event Type | Properties | Description |
|------------|-----------|-------------|
| `regeneration-changed` | `meterIdentifier: String`, `fromValue: f32`, `toValue: f32` | Regeneration rate per frame changed |
| `active-changed` | `meterIdentifier: String`, `fromState: bool`, `toState: bool` | Meter active state changed |

## Implementation Details

### File Structure
- Create `src/lib.rs` (main library entry point)
- Create `src/event.rs` (contains `DpgMeterEvent` enum)

### Dependencies
Add to `Cargo.toml`:
```toml
[dependencies]
serde = { version = "1.0", features = ["derive"] }
serde-wasm-bindgen = "0.6"
wasm-bindgen = "0.2"

[lib]
crate-type = ["cdylib", "rlib"]
```

### Event Enum Implementation

File: `src/event.rs`
```rust
use serde::{Deserialize, Serialize};
use wasm_bindgen::prelude::*;

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(tag = "type", rename_all = "kebab-case")]
pub enum DpgMeterEvent {
    Changed {
        #[serde(rename = "meterIdentifier")]
        meter_identifier: String,
        #[serde(rename = "fromValue")]
        from_value: f32,
        #[serde(rename = "toValue")]
        to_value: f32,
    },
    Filled {
        #[serde(rename = "meterIdentifier")]
        meter_identifier: String,
    },
    Depleted {
        #[serde(rename = "meterIdentifier")]
        meter_identifier: String,
    },
    RegenerationChanged {
        #[serde(rename = "meterIdentifier")]
        meter_identifier: String,
        #[serde(rename = "fromValue")]
        from_value: f32,
        #[serde(rename = "toValue")]
        to_value: f32,
    },
    ActiveChanged {
        #[serde(rename = "meterIdentifier")]
        meter_identifier: String,
        #[serde(rename = "fromState")]
        from_state: bool,
        #[serde(rename = "toState")]
        to_state: bool,
    },
}
```

### Module Structure

File: `src/lib.rs`
```rust
pub mod event;

pub use event::DpgMeterEvent;
```

### Serialization Example

The enum will serialize to JavaScript as:

```javascript
// Changed event
{
  "type": "changed",
  "meterIdentifier": "health",
  "fromValue": 50.0,
  "toValue": 75.0
}

// Filled event
{
  "type": "filled",
  "meterIdentifier": "health"
}

// ActiveChanged event
{
  "type": "active-changed",
  "meterIdentifier": "health",
  "fromState": false,
  "toState": true
}
```

### WASM Export Pattern

For returning events from WASM to JavaScript, use this pattern:

```rust
use wasm_bindgen::prelude::*;
use serde_wasm_bindgen::to_value;

#[wasm_bindgen]
pub fn get_events() -> Result<JsValue, JsValue> {
    let events: Vec<DpgMeterEvent> = /* create events */;
    to_value(&events).map_err(|e| JsValue::from_str(&e.to_string()))
}
```

### Adding New Event Types in the Future

To add new event types:
1. Add a new variant to the `DpgMeterEvent` enum
2. Define the required properties
3. Apply the same `#[serde(rename = "...")]` attributes for camelCase fields
4. No breaking changes to existing events

## Key Design Decisions

1. **Internally Tagged Enum**: Using `#[serde(tag = "type")]` ensures the `type` field is always present and identifies the variant
2. **kebab-case Variant Names**: Using `rename_all = "kebab-case"` converts Rust `Changed` to `"changed"`, `ActiveChanged` to `"active-changed"`, etc.
3. **Explicit Field Renaming**: Using `#[serde(rename = "...")]` for camelCase field names (e.g., `meterIdentifier`, `fromValue`)
4. **Enum over Struct**: Using an enum ensures type safety and exhaustiveness checking in Rust
5. **serde-wasm-bindgen**: Provides clean integration between Rust Serde types and JavaScript

## Testing Strategy

1. **Unit Tests**: Test serialization/deserialization for each event variant
2. **Integration Tests**: Test WASM export of events array
3. **JavaScript Tests**: Test JavaScript consumption of event objects

## Phases

1. **Phase 1**: Set up project structure and dependencies
2. **Phase 2**: Implement `DpgMeterEvent` enum
3. **Phase 3**: Add unit tests for each event variant
4. **Phase 4**: Verify serialization produces expected JSON
