# Publishing to the Microsoft Store

3ibada ships to the Store as an **MSIX package**. The Store signs the package for you, so no code-signing certificate is needed. Everything to build the package is in `packaging/msix/`.

## What is already done in the code

| Store requirement | Where |
|---|---|
| MSIX manifest (full-trust desktop app, `runFullTrust`, `internetClient`) | `packaging/msix/AppxManifest.xml` |
| Logos (44, 150, wide 310x150, store 50), drawn by script | `packaging/msix/make-assets.ps1` |
| One-command build, optional test signing | `packaging/msix/build-msix.ps1` |
| Start at sign-in without the `Run` key (blocked for packaged apps) | `StartupTask` in the manifest, `native/src/package.rs` |
| Starts quietly in the tray when launched by the startup task | `package::launched_by_startup_task` |
| Privacy policy | `PRIVACY.md` in the repository |

## Step 1. Create the developer account

1. Go to <https://partner.microsoft.com/dashboard> and choose **Apps and games**.
2. Register as an **individual** (your name) or a **company** (needs business verification). Since September 2025 registration is free for individual developers; check the page for the company fee.
3. Finish identity verification. It can take a few days.

## Step 2. Reserve the name

1. **Apps and games → New product → MSIX or PWA app**.
2. Reserve **3ibada**. If it is taken, try "3ibada — Prayer Times" or "3ibada Salat".

## Step 3. Copy the product identity

In the product, open **Product management → Product identity**. Copy three values:

- `Package/Identity/Name` (for example `12345Bosaj.3ibada`)
- `Package/Identity/Publisher` (for example `CN=1A2B3C4D-...`)
- `Package/Properties/PublisherDisplayName`

## Step 4. Build the Store package

```powershell
.\packaging\msix\build-msix.ps1 `
  -IdentityName "12345Bosaj.3ibada" `
  -Publisher "CN=1A2B3C4D-...." `
  -PublisherDisplay "Your publisher name"
```

Do **not** pass `-Sign` for the Store. The result is `dist\3ibada-<version>.0-x64.msix`. The fourth part of the version must stay `0`; raise the version in `native/Cargo.toml` for every new upload.

## Step 5. Test it locally

1. Build a signed test copy: `.\packaging\msix\build-msix.ps1 -Sign`
2. Trust the test certificate once. This needs an administrator PowerShell:
   ```powershell
   Import-Certificate -FilePath .\dist\3ibada-test.cer -CertStoreLocation Cert:\LocalMachine\TrustedPeople
   ```
3. Install: `Add-AppxPackage .\dist\3ibada-2.1.0.0-x64.msix`
4. Check: Start menu entry, taskbar pill, lock screen card, **Start with Windows** (it should appear in Settings → Apps → Startup).
5. Run the **Windows App Certification Kit** from the SDK (`appcert.exe`, or "Windows App Cert Kit" in Start) on the package and fix anything it reports.
6. Uninstall the test copy before installing the Store version, because the identities differ.

## Step 6. Fill in the submission

| Section | What to enter |
|---|---|
| Pricing and availability | Free; all markets or the ones you want |
| Properties | Category **Lifestyle** (or Productivity). Privacy policy URL: the GitHub link to `PRIVACY.md` |
| Age ratings | Complete the IARC questionnaire. No violence or user interaction, so expect "3+" or "Everyone" |
| Packages | Upload the `.msix` from step 4 |
| Store listings | English, French and Arabic: description, 1 to 10 screenshots (at least 1366x768), search terms such as prayer times, salat, adhan, qibla, Morocco, Habous, Ramadan |
| Submission options → restricted capabilities | Explain `runFullTrust`: "3ibada is a native Win32 desktop app (Rust). It shows prayer times in a small window next to the taskbar tray, plays the adhan and draws a card on the user's own lock-screen picture." |

Then **Submit to the Store**. Certification usually takes one to three business days. Fix and resubmit if it is rejected; the report says why.

## Updating

Raise `version` in `native/Cargo.toml`, rebuild with the same three identity values, and create a new submission with the new package.

## Good to know

- The Store version and the portable `3ibada.exe` keep separate settings, because Windows redirects a packaged app's `%LOCALAPPDATA%`.
- An ARM64 package can be added later with the `aarch64-pc-windows-msvc` Rust target and a second `ProcessorArchitecture`.
- Alternative route: submit a classic installer (MSI or EXE) instead of MSIX. That needs your own paid code-signing certificate, so MSIX is simpler.
