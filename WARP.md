# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Commands

### Building
```bash
# Standard build
cargo build

# Release build (optimized)
cargo build --release

# Build with specific features
cargo build --features bevy/dynamic_linking  # Faster iterative compiles

# Run an example
cargo run --example breakout
cargo run --example breakout --release

# Build for web (requires wasm-bindgen-cli)
cargo build --target wasm32-unknown-unknown --example breakout
```

### Testing
```bash
# Run all tests
cargo test --workspace

# Run tests for a specific crate
cargo test -p bevy_ecs

# Run a specific test
cargo test -p bevy_ecs --test <test_name>

# Run doc tests
cargo test --doc --workspace
```

### Linting & Code Quality
```bash
# Format code
cargo fmt --all

# Run clippy
cargo clippy --workspace --all-targets --all-features -- -D warnings

# Run all CI checks locally (recommended before submitting PRs)
cargo run -p ci

# Individual CI commands
cargo ci-test          # Run tests
cargo ci-clippy        # Run clippy
cargo ci-format        # Check formatting
cargo ci-doc           # Build documentation
cargo ci-compile       # Check compilation
```

### Documentation
```bash
# Build and open documentation
cargo doc --workspace --open

# Build documentation without opening
cargo doc --workspace --no-deps
```

### Profiling
```bash
# Tracy profiler (requires tracy installed)
cargo run --release --features bevy/trace_tracy --example <example_name>

# Chrome tracing format
cargo run --release --features bevy/trace_chrome --example <example_name>

# Build timings
cargo build --timings
```

## Architecture

### Workspace Structure

Bevy is organized as a Cargo workspace with the main `bevy` crate re-exporting functionality from specialized crates in the `crates/` directory. The architecture follows a modular, plugin-based design built on an Entity Component System (ECS).

**Key Directories:**
- `crates/` - All Bevy engine crates (60+ specialized crates)
- `examples/` - Comprehensive examples organized by category
- `tools/` - Internal development tools (CI, build tools)
- `benches/` - Benchmarking suite
- `docs/` - Additional documentation

### Core Architecture Patterns

#### ECS Foundation
The entire engine is built on `bevy_ecs`, Bevy's custom Entity Component System:
- **Entities**: Unique identifiers for game objects
- **Components**: Data attached to entities (plain Rust structs)
- **Systems**: Functions that operate on entities with specific components
- **Resources**: Global data accessible to systems
- **Queries**: Type-safe mechanism to access entities with specific components

#### Plugin Architecture
Bevy uses a plugin system where functionality is added through the `Plugin` trait:
- `DefaultPlugins` - Standard suite for complete games (rendering, audio, input, etc.)
- Plugins can add systems, resources, and configure the app
- Features are typically gated by Cargo features for compile-time optimization

#### Rendering Architecture
The rendering system uses a two-world approach:
- **Main World**: Where game logic runs
- **Render World**: Separate ECS world for rendering, extracted from main world each frame
- `Extract` systems copy data from main world to render world
- `Prepare` systems set up GPU resources
- `Queue` systems record render commands
- Rendering uses `wgpu` as the underlying graphics API abstraction

#### Asset System
`bevy_asset` provides a flexible asset loading and management system:
- Type-safe asset handles
- Hot-reloading support (with `file_watcher` feature)
- Asset preprocessing pipeline (with `asset_processor` feature)
- Custom asset loaders can be implemented via `AssetLoader` trait

### Crate Dependencies

**Foundation Crates (no/minimal dependencies):**
- `bevy_utils` - Core utilities, hashing, parallel iterators
- `bevy_ptr` - Pointer abstractions
- `bevy_platform` - Platform-specific abstractions
- `bevy_ecs` - Entity Component System (depends on foundation crates)

**Core Framework Crates:**
- `bevy_app` - Application framework and plugin system
- `bevy_reflect` - Runtime reflection system
- `bevy_asset` - Asset loading and management
- `bevy_tasks` - Task scheduling and async executor

**Rendering Stack:**
- `bevy_render` - Core rendering abstraction over wgpu
- `bevy_core_pipeline` - Standard render pipelines (2D, 3D, UI)
- `bevy_pbr` - Physically based rendering for 3D
- `bevy_sprite` - 2D sprite rendering
- `bevy_ui` - UI framework and rendering

**High-Level Feature Crates:**
- `bevy_animation` - Animation system
- `bevy_audio` - Audio playback
- `bevy_gltf` - glTF model loading
- `bevy_scene` - Scene management
- `bevy_picking` - Entity picking/interaction

### Cargo Features

Bevy uses an extensive feature flag system to enable modular compilation:
- **Profiles**: `2d`, `3d`, `ui` - High-level feature sets
- **Collections**: Groups like `default_app`, `default_platform`, `audio`, `scene`
- **Individual features**: Enable specific functionality (see `docs/cargo_features.md`)
- Use `default-features = false` when you only need a subset of Bevy

### Development Best Practices

#### Code Organization
- Systems should be small, focused functions
- Use `Query` parameters to access entity data
- Resources for global state
- Events for communication between systems
- Components should be plain data (avoid methods when possible)

#### Performance Considerations
- Systems run in parallel by default (beware of conflicts)
- Use `Query::iter()` for iteration, `Query::single()` for singleton entities
- Component access is type-checked at compile time
- Consider using `ParallelIterator` for large queries
- Enable `dynamic_linking` feature for faster development iteration

#### Reflection System
Bevy uses `bevy_reflect` for runtime reflection:
- Derive `Reflect` on types to enable reflection
- Enables serialization, editing, and scripting
- Required for inspector tools and editor integration

#### Testing Conventions
- Unit tests alongside code in `crates/*/src`
- Integration tests in `crates/*/tests`
- Examples serve as integration tests
- Compile-fail tests in `crates/*/compile_fail` for macro diagnostics

#### Contributing Guidelines
- Run `cargo run -p ci` before submitting PRs
- Follow existing code style and patterns
- Add tests for new functionality
- Update examples when adding features
- Complex changes should start with an RFC (in bevyengine/rfcs repo)

### Common Patterns

**System Ordering:**
```rust
app.add_systems(Update, (system_a, system_b).chain())  // Explicit ordering
app.add_systems(Update, system_a.before(system_b))     // Before/after
```

**State Management:**
```rust
// States control which systems run
app.insert_state(GameState::Menu)
   .add_systems(OnEnter(GameState::Menu), setup_menu)
   .add_systems(Update, menu_system.run_if(in_state(GameState::Menu)))
```

**Component Bundles:**
```rust
// Bundles group commonly-used components
#[derive(Bundle)]
struct PlayerBundle {
    player: Player,
    transform: Transform,
    sprite: Sprite,
}
```

### Fast Compile Configuration

For development, use the fast compile configuration:
1. Copy `.cargo/config_fast_builds.toml` to `.cargo/config.toml`
2. Enable `dynamic_linking` feature
3. Use `--release` for final testing only

### MSRV Policy

Bevy tracks close to the latest stable Rust release. The MSRV is specified in `Cargo.toml` (currently 1.88.0). Always use a recent stable Rust toolchain.

### Windows-Specific Notes

On Windows (PowerShell):
- Use PowerShell or cmd, not WSL, for best performance
- Fast linking: Consider using `lld` linker (see docs/linux_dependencies.md for setup)
- Some examples may require feature flags: `--features x11` or `--features wayland` (on Linux/WSL)

### Additional Resources

- **Main Documentation**: <https://docs.rs/bevy>
- **Quick Start Guide**: <https://bevy.org/learn/quick-start/introduction>
- **Examples Browser**: <https://bevyengine.org/examples>
- **Community**: Discord (<https://discord.gg/bevy>), Reddit (r/bevy)
- **Contributing Guide**: <https://bevy.org/learn/contribute/introduction>
