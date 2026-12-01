# PermitDeck — Public Pages (`permitdeck-legal`)

Static product, privacy policy, and support site for **PermitDeck: FCC GROL Exam Prep**, published with GitHub Pages from the `main` branch root.

- Home: <https://atalia.github.io/permitdeck-legal/>
- Privacy Policy: <https://atalia.github.io/permitdeck-legal/privacy/>
- Support: <https://atalia.github.io/permitdeck-legal/support/>

The Privacy Policy and Support URLs are referenced by the App Store listing (`metadata/en-US/privacy_url.txt` and `support_url.txt` in the private app repository). Keep the trailing slash: GitHub Pages answers `/privacy` with a 301 redirect and `/privacy/` with 200.

## Layout

```text
.
├── index.html          # Product overview
├── privacy/index.html  # Privacy policy
├── support/index.html  # Support and FAQ
├── styles.css          # Shared stylesheet (system fonts only)
└── assets/app-icon.png # App icon, 256 px, from the approved #44 icon
```

## Content Contract

1. **Single source of truth**: this repository is the only source for public privacy and support text. The app repository stores only the URLs.
2. **Name and contact**: the product name is `PermitDeck: FCC GROL Exam Prep`; the privacy and support contact is `warezhao@gmail.com`.
3. **Privacy statements must match the app**: `ios/PermitDeck/PrivacyInfo.xcprivacy` declares no tracking and no collected data types (Data Not Collected). Any app change that touches data handling, network use, purchases, or on-device AI must update `privacy/index.html` in the same release.
4. **Non-affiliation**: every page carries the independent, non-government disclaimer consistent with the app's About & Compliance screen.
5. **No tracking on the site**: no scripts, analytics, cookies, web fonts, or third-party embeds. Outbound links (FCC, Apple) are allowed.
6. **Shipping text rules**: pure en-US, no placeholders.

## Local Preview and Publishing

```bash
python3 -m http.server 8000   # http://localhost:8000
```

Do not commit directly to `main`. Branch from `origin/main`, open a pull request, and merge; GitHub Pages republishes automatically. After publishing, confirm:

```bash
curl -sI https://atalia.github.io/permitdeck-legal/privacy/ | head -1
curl -sI https://atalia.github.io/permitdeck-legal/support/ | head -1
```
