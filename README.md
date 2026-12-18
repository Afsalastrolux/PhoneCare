# PhoneCare PWA prototype — iQOO Z10x 5G

This is a phone-first installable web app prototype. It is not a native APK.

## Use it from an Android phone
1. Upload these files to a static host that supports HTTPS (for example, a GitHub Pages repository).
2. Open the published HTTPS address in Chrome on the iQOO phone.
3. Chrome menu → **Add to Home screen** / **Install app**.
4. Open PhoneCare from the home screen.

## Included
- Battery percentage/charging state when the browser exposes the Battery Status API.
- Browser-reported connection type.
- Optional browser memory estimate (not full device RAM).
- Browser storage estimate (not phone-wide storage).
- Shortcuts to Android app, battery and storage settings.
- Safe lag troubleshooting checklist and a shareable/copyable report (via text selection).

## Limitations
A PWA cannot inspect full system RAM, CPU temperature, other apps' private caches, or force-stop apps. Some browsers disable battery and memory APIs. Android settings intents may vary by device/OS; use Settings manually if a shortcut does not open.
