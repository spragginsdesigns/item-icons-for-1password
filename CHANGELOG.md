# Changelog

## 1.1.0 (2026-12-03)

The pack now covers every item type in 1Password's New Item menu (22 types), up from 8.

- Added fourteen icons: credit card, identity, document, bank account, crypto wallet, driver license, email account, medical record, membership, outdoor license, passport, password, reward program and Social Security number. They were generated with GPT Image 2.6 Sunburst from the same shared prompt, then trimmed and fitted to the same 482 px tile on a 512 × 512 transparent canvas as the first twelve.
- Rebuilt `assets/preview.png` with all twenty-six icons, in 1Password's menu order followed by the four developer extras.
- README: the icon table is split into "one per 1Password item type" and "extras", and the new subject lines are listed with the prompt.

## 1.0.1 (2026-12-03)

- Added `assets/hero.png`, a 1280 × 440 banner at the top of the README. It was generated with GPT Image 2.6 Sunburst and is an illustration of the set, not the icons themselves; the exact icons are in `icons/` and the preview grid.

## 1.0.0 (2026-12-03)

First public release.

- Twelve 512 × 512 transparent PNG icons in `icons/`: API credentials, software license, SSH key, access token, environment file, database, server, TLS certificate, recovery codes, secure note, login and Wi-Fi.
- `assets/preview.png`, a grid of all twelve for the README.
- README with install steps for 1Password on Mac and Windows, and the full generation prompt so new icons can match the set.
- CC0 1.0 public-domain dedication.
