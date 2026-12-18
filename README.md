# Bloomdew — support & privacy

Public host for the game, served at
<https://benjamin-mogensen.github.io/bloomdew-site/>. It holds the pages App
Store Connect requires:

- <https://benjamin-mogensen.github.io/bloomdew-site/support.html>
- <https://benjamin-mogensen.github.io/bloomdew-site/privacy.html>

This site is intended as the **marketing URL, support URL and privacy URL** on
the App Store record. The store button on `index.html` is a placeholder until
the listing exists and an App Store ID is assigned; replace it, add the
`apple-itunes-app` meta tag, and update the "App Store listing" note in
`support.html` when the App Store ID is known.

Source of truth: the Bloomdew repo at `/Users/benjaminmogensen/workspace/Bloomdew`
— `Docs/GAME_BRIEF.md`, `Docs/GAME_PLAN.md`, `Docs/UX_FLOWS.md`, the in-app
Privacy & Support copy, and the shipping app's behaviour. Copy the current
policy here and push when it changes.

The game itself never fetches these pages; they exist for App Store transparency
and customer support only.

## Pages

| File | Purpose |
|---|---|
| `index.html` | Product page: what the game is, features, the free-slice/one-unlock promise |
| `support.html` | How to play, FAQ, restore purchases, Daily Bloom, accessibility, contact |
| `privacy.html` | Privacy policy: no data collected, StoreKit-only network, no permissions |
| `assets/` | Shipping app icon and title key art |

## Assets

- **`assets/icon.png`** is the shipping app icon, downscaled from the 1024 px
  master `Assets/Generated/icon/icon_final.png` in the Bloomdew repo (the accepted
  `icon_A_4105` render, 512 × 512 PNG). Regenerate it from that file if the icon
  ever changes; it is not drawn here.
- **`assets/title.jpg`** is the title key art (seed `6101`,
  `Assets/Generated/title/title_bg.png`, 1080 × 1920): the illustration above the
  app's feathered lower band (cropped at the seam, y = 1368) and downscaled to
  720 × 912 JPEG. It contains no lettering.
- **Screenshots are deliberately missing.** No stale or DEBUG proof captures are
  shown. At **G5**, capture the six App Store screenshots from the shipping
  build, export web-sized JPEGs into `assets/` and add them to the `.shots` grid
  in `index.html` (three across), updating each `alt` text. Do not use proof
  captures or chapters 2–5 placeholder content that is still parked.

## Copy rules

- The game is **iPhone only, portrait, iOS 17+** — no iPad, Mac or landscape
  wording.
- 1.0 product facts: 250 levels across 5 gardens (Daisy Meadow, Lavender Ridge,
  Lotus Pond, Sunflower Field, Moon Garden) × 50; the whole first garden
  (Daisy Meadow, 50 levels) free; one US$1.99 non-consumable unlock
  (`com.benjaminmogensen.bloomdew.unlockall`) for the other four gardens
  (200 levels; 250 in total); Daily Bloom is one free offline level per local
  day from a bundled 365-day pack, unlocked after the first level; no ads,
  lives, timers, consumables, accounts, tracking or
  third-party SDKs.
- **Network wording is precise on purpose:** the game has no network code, but
  StoreKit talks to Apple for the purchase, Restore Purchases and launch
  entitlement check. Do not shorten it to "no network requests". Purchases are
  handled by Apple under Apple's privacy policy; no permissions are requested.
- Chapters 2–5 content generation and the 365-day Daily pack are still in
  production at G3 — the marketing copy describes the designed 1.0 product. If
  scope, price, free-slice size or store copy changes by G4/G5, update all three
  pages together.
- **No JavaScript, no external fonts and no external requests.** The pages use
  the system font stack and work from `file://`. The only external links are
  email, Apple's privacy policy / refund page, and the future App Store link.

## Palette and design

Daisy Meadow (chapter 1) palette from `ART_STYLE.md` §2.2, flat and matte like
the game, with light and dark variants via `prefers-color-scheme`:

| Role | Light | Dark |
|---|---|---|
| Page background (`bg`) | `#FBF3E1` | `#201930` |
| Card surface (`panel`) | `#FFF9EC` | `#2C2342` |
| Ink text (`ink`) | `#3B2E4A` | `#FBF3E1` |
| Muted text (`inkText` / cream) | `#675977` | `#C9BEDA` |
| Honey accent (`accent`) | `#FFB52E` | `#FFC65C` |
| Leaf (`leaf2` / light green) | `#4E9B47` | `#8AD27D` |
| Hairline border | `#E5D2A8` | `#463A63` |

Contrast: ink on background 11.3:1 light / 15.3:1 dark; muted text on background
5.8:1 light / 9.5:1 dark. The honey accent is used only for the keylined feature
bullets (with an ink outline), never for text. No gradients, blurred shadows,
generated lettering or external assets.

## Publishing

GitHub Pages serves the repository root from `main`. Push to `main` and the site
rebuilds automatically. There is no build step.

```bash
git add -A && git commit -m "doc: update support page" && git push
```

## Placeholders

- **The App Store listing link.** The App Store ID is not assigned yet:
  `index.html` and `support.html` say "Coming soon to the App Store" / "The App
  Store listing will be linked here when it goes live." The swap is prepared in
  comments in `index.html` (`YOUR_APP_STORE_ID` in the `apple-itunes-app` meta
  tag and store link). Do it only when the listing is approved, the price reads
  US$1.99 and the listing screenshots show the build described here.
- **Screenshots** — add at G5 from the shipping build (see Assets).
