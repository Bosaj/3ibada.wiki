# iPhone app

The iPhone version lives in `ios/` in the repository. It uses the same engine (ported to Swift as the `IbadaKit` package, with the same tests) and the same design.

- **Tabs**: Today, Month, Qibla (live compass with haptic feedback), Place, Settings.
- **Arabic**: the whole layout mirrors right-to-left.
- **Notifications**: the next 60 alerts (prayers, reminders, Ramadan, Friday, adhkar, event eves) are scheduled locally.
- **Widgets**: home screen small and medium; **Lock Screen** rectangular, circular and inline. These are native iOS lock screen widgets.

**Status**: written but not yet compiled. It needs a Mac with Xcode 15+, so expect a first round of compile fixes. Build and App Store steps are in `ios/README.md`.
