# Building from source

## Requirements

- Windows 10 or 11
- Rust (stable) with the `x86_64-pc-windows-msvc` target
- Visual Studio Build Tools with the "Desktop development with C++" workload (for `link.exe` and the Windows resource compiler)

## Build and test

```powershell
cd native
cargo test
cargo build --release
```

The output is `native\target\release\3ibada.exe`, about 1 MB (`1,026 KB`). It has no external runtime dependencies.

## Run

```powershell
.\target\release\3ibada.exe                 # open the Studio
.\target\release\3ibada.exe --background    # tray and widgets only
.\target\release\3ibada.exe --tab=place     # open directly on a tab
.\target\release\3ibada.exe --flyout        # open the taskbar flyout on launch
```

Stop any running instance before rebuilding so Windows can overwrite the executable:

```powershell
Get-Process 3ibada -ErrorAction SilentlyContinue | Stop-Process
```

## What the build does

- `native/build.rs` compiles `native/res/app.rc`, embedding `native/res/app.manifest` (`PerMonitorV2` DPI awareness, `asInvoker` execution level, supported Windows versions) and `VERSIONINFO` (`2.0.0.0`).
- `native/.cargo/config.toml` passes `-C target-feature=+crt-static` so no Visual C++ Redistributable is required on target machines.
- `native/Cargo.toml` release profile enables `opt-level = "s"`, `lto = true`, `codegen-units = 1`, `panic = "abort"`, and `strip = true`.

## Regenerating the city list

`native/src/cities.rs` holds the 190 official Habous cities (`CITIES`) and 20 world presets (`WORLD`). To add a Moroccan city, add an entry to `CITIES` with a unique Habous `code`; `catalog::tests::catalog_is_complete` asserts that all 190 codes are unique.

## Tests

`cargo test` in `native/` runs 20 unit tests across 9 modules:

- `time.rs` (3 tests): proleptic Gregorian day round-trips, weekdays, `"HH:MM"` parsing/formatting
- `hijri.rs` (1 test): Kuwaiti arithmetic Hijri fallback checks
- `astro.rs` (3 tests): Casablanca sanity, Umm Al-Qura 90-min / Ramadan 120-min Isha rule, Hanafi vs Standard Asr
- `qibla.rs` (1 test): Rabat bearing and distance to Kaaba
- `countdown.rs` (4 tests): next-prayer selection, post-Isha rollover to tomorrow's Fajr, pre-Fajr progress window, formatting
- `habous.rs` (3 tests): city row parsing, Hijri moon-sighting entry parsing, uncertain 30th day flag
- `aladhan.rs` (1 test): AlAdhan JSON calendar parsing
- `catalog.rs` (2 tests): 190-city uniqueness check, accent/Arabic trilingual search
- `schedule.rs` (2 tests): leap-year month lengths, AlAdhan fallback and disk cache persistence

## Legacy .NET 10 solution

The folders `src/` (`Ibada.Core`, `Ibada.App`) and `tests/` (`Ibada.Tests`) at the repository root hold the first `.NET 10` (`WPF`) version kept for reference:

```powershell
dotnet test tests/Ibada.Tests/Ibada.Tests.csproj
dotnet build Ibada.slnx -c Release
```

## Windows 8.1 build (experimental)

```powershell
rustup toolchain install nightly
rustup component add rust-src --toolchain nightly
cargo +nightly build --release -Zbuild-std --target x86_64-win7-windows-msvc
```

This has not been built or tested on real hardware. See [Windows compatibility](Windows-Compatibility).
