# SAP WebGUI Launcher (Home Screen App)

A tiny installable wrapper that opens your SAP WebGUI link full-screen, without
browser address bar/toolbar clutter. It does **not** and cannot bypass your
company VPN — you still need to be connected to VPN first.

## What this fixes vs. what it doesn't

- ✅ Removes browser chrome (address bar, tabs) → more screen space, fewer
  accidental swipe-back/reload gestures
- ✅ Gives you a proper home-screen icon like a native app
- ❌ Does **not** fix SAP WebGUI's touch responsiveness itself — that's a
  limitation of SAP ITS/WebGUI (built for mouse/keyboard). If clicking is
  still finicky after installing this, ask your IT team about a Fiori
  Launchpad URL for the same transactions, or a Citrix/RDP remote desktop
  option — both tend to be far more stable on mobile.

## 1. Put these files on GitHub Pages

1. Create a new GitHub repo, e.g. `sap-launcher`.
2. Upload all files in this folder (`index.html`, `manifest.json`,
   `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`) to the repo root.
3. Go to repo **Settings → Pages**, set source to the `main` branch, root
   folder. Save.
4. After a minute, your site will be live at:
   `https://<your-username>.github.io/sap-launcher/`

## 2. Update the SAP URL if needed

Open `index.html` and find this line near the bottom:

```js
var SAP_URL = "https://a22.sap-prd.comp.db.de/sap/bc/gui/sap/its/webgui?sap-client=001#";
```

Edit it if your company ever changes the gateway URL, then commit/push —
GitHub Pages updates automatically within a minute or two.

## 3. Install it on your phone

1. Connect to your company VPN.
2. Open `https://<your-username>.github.io/sap-launcher/` in **Safari**
   (iPhone) or **Chrome** (Android) — not an in-app browser like Gmail/Teams
   preview.
3. Tap the **Share** icon → **Add to Home Screen**.
4. Launch from the new icon on your home screen going forward.

## Notes

- iOS caches the app shell aggressively. If you edit `index.html` later and
  don't see changes, delete the icon from your home screen and re-add it.
- If the SAP proxy ever adds a certificate prompt or 2FA step, that will
  still appear as normal — this wrapper only removes browser chrome, it
  doesn't touch authentication.
