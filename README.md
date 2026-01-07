# @dimensionalpocket/dpg-meter

Game meter system in Rust and Bun. Part of the DPG (Dimensional Pocket Game) project.

## Development Draft

This is the initial concept draft for the DPG Meter system. It will be used during the early stages of development and also as a reference for the future content of the README.md file.

The core of the system is written in Rust. Usage in Bun relies on WASM bindings.

Two main components in the Rust codebase:
- `DpgMeter`: a struct that represents the game meter, with methods to manipulate and query its state.
- `DpgMeterSystem`: a struct that manages multiple `DpgMeter` instances.

Helper structs:
- `DpgMeterEvent`: represents events that occur when updating meters.
  - Implementation details in [docs/llm/plans/2026/01/07-dpgmeterevent-struct-design.md](docs/llm/plans/2026/01/07-dpgmeterevent-struct-design.md)

### `DpgMeter` Struct

Represents a single game meter. Updates are frame-based and synchronous. There is no internal timing mechanism; the user must call update methods each frame.

Fields:
- `identifier: string`: identifier for the meter. Must be unique within a `DpgMeterSystem`. Value is an arbitrary string. Immutable after creation.
- `value: f32`: current value of the meter. Default is 0.
- `max_value: f32`: maximum value of the meter. Default is 100.
- `min_value: f32`: minimum value of the meter. Default is 0.
- `current_frame: u32`: current frame number the meter is at.
- `regeneration_per_frame: f32`: amount the meter regenerates each frame. Can be negative for depletion.
- `is_active: bool`: indicates if the meter is currently active. Inactive meters do not regenerate, but their value can still be set directly and the current frame is updated during `update_*` methods.

Methods:
- `new(id: &str) -> DpgMeter`: creates a new meter with default values.
- `set_value(&mut self, value: f32)`: sets the current value of the meter, clamped between min and max. This directly sets the value without considering regeneration.
- `set_min_value(&mut self, min_value: f32)`: sets the minimum value of the meter.
- `set_max_value(&mut self, max_value: f32)`: sets the maximum value of the meter.
- `set_regeneration_per_frame(&mut self, amount: f32)`: sets the regeneration rate per frame.
- `set_active(&mut self, is_active: bool)`: activates or deactivates the meter.
- `set_current_frame(&mut self, frame: u32)`: sets the current frame of the meter. This does not apply regeneration; it simply updates the internal frame counter.
- `update(&mut self, frames: u32)`: updates the meter's value based on the number of frames passed, applying regeneration if active.
- `update_with_events(&mut self, frames: u32) -> Vec<DpgMeterEvent>`: same as `update()` but returns an array of meter events that occurred during the update.
- `update_to_frame(&mut self, target_frame: u32)`: updates the meter to a specific frame number. The target frame must be greater than the current frame. This method returns an array of meter events.
- `update_to_frame_with_events(&mut self, target_frame: u32) -> Vec<DpgMeterEvent>`: same as `update_to_frame()` but returns an array of meter events that occurred during the update.




