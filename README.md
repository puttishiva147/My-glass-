# Freedom Glass — Realme UI 7 / Android 16 — no-root RRO test build

This is a **runtime resource overlay (RRO)** targeting `com.android.systemui`.
It uses only resource overrides; it does not modify `/system`, `/vendor`, `/product`, or `/system_ext`.

## What it attempts to change
- translucent SystemUI / notification-shade colors
- glass-like dark surfaces
- QS tile tints and dividers
- warm accent colors

## Important
Realme/OPPO SystemUI is OEM-specific. Android RRO only works for resources that the target exposes to overlays. Therefore this package is a **device-test build**, not a guaranteed Realme C71 compatibility claim.

If the overlay installs but `cmd overlay enable` rejects it, disable/uninstall it; do not force it.

## LADB
After the APK is downloaded to `/sdcard/Download/FreedomGlass-SystemUI.apk`:

```sh
pm install -r /sdcard/Download/FreedomGlass-SystemUI.apk
cmd overlay enable --user 0 com.ezflexz.freedomglass.systemui
cmd overlay list | grep -i freedom
```

Rollback:

```sh
cmd overlay disable --user 0 com.ezflexz.freedomglass.systemui
pm uninstall --user 0 com.ezflexz.freedomglass.systemui
```

If SystemUI does not refresh immediately, reboot normally. Do not run any system-file replacement command.

---

## Ownership and credits

- **Project owner / creator:** Shiva Putti
- **GitHub:** [@puttishiva147](https://github.com/puttishiva147)
- **Repository:** [puttishiva147/My-glass-](https://github.com/puttishiva147/My-glass-)
- **Documentation reviewed:** 15 November 2026

Repository creation time and latest source update are maintained by GitHub repository metadata and commit history. The documentation review date above is not a substitute for either timestamp. Third-party libraries, APIs, trademarks and platform components retain their respective owners' rights and licence terms.

---

<div align="center">
  <img src="https://raw.githubusercontent.com/puttishiva147/AppKart/main/assets/stg-wordmark.svg" alt="Shiva Technologies Group (STG) official wordmark" width="240" />
  <p><strong>Developed &amp; Maintained by Shiva Technologies Group (STG)</strong></p>
  <p>This project is part of the STG product portfolio. Its product identity, technical scope, licence, and third-party attributions remain as documented above.</p>
</div>
