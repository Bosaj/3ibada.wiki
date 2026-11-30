# Building from source

## Requirements

- Windows 10 or 11
- Rust (stable) with the `x86_64-pc-windows-msvc` target
- Visual Studio Build Tools with the "Desktop development with C++" workload (the linker and the resource compiler)

## Build and test

```powershell
cd native
cargo test
cargo build --release
```

The result is `native\target\release\3ibada.exe`, about 0.6 MB. It has no run-time dependencies.

## Run

```powershell
.\target\release\3ibada.exe                 # open the Studio
.\target\release\3ibada.exe --background    # tray only
.\target\release\3ibada.exe --tab=place     # open on a tab
```

Stop a running copy before rebuilding, otherwise Windows refuses to replace the file:

```powershell
Get-Process 3ibada | Stop-Process
```

## What the build does

- `build.rs` compiles `res/app.rc`, which embeds the manifest (per-monitor DPI v2, supported-OS list) and the version block.
- `.cargo/config.toml` links the C runtime statically.
- The release profile uses size optimisation, LTO, one codegen unit, `panic = "abort"` and stripping.

## Regenerating the city list

`src/cities.rs` is generated from the original catalogue. The 190 entries are Habous codes with Arabic and Latin names, coordinates and region. To add a city, add a line to the `CITIES` table and keep the code unique; `catalog::tests::catalog_is_complete` checks the count and uniqueness.

## Tests

`cargo test` runs 20 unit tests: calendar maths, Hijri fallback, solar calculation (Makkah, Hanafi Asr, Ramadan rule), Qibla, countdown (rollover to the next day), the Habous parser, the AlAdhan parser, the city search, and the cache with a fake network.

## The legacy .NET project

The folders `src/` and `tests/` at the repository root hold the first version (.NET 10, WPF). It is kept for reference and for its Lock Screen feature. It is built with `dotnet build Ibada.slnx`.

## Windows 8.1 build (experimental)

```powershell
rustup toolchain install nightly
rustup component add rust-src --toolchain nightly
cargo +nightly build --release -Zbuild-std --target x86_64-win7-windows-msvc
```

This has not been run or tested. See [Windows compatibility](Windows-Compatibility).
