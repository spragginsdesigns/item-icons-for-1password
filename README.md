# Item icons for 1Password

![Twelve colourful icon tiles in a row](assets/hero.png)

Twenty-six matching icons for 1Password items: one for every item type in the New Item menu, plus four extras for developer secrets. Each one is a 512 × 512 PNG with a transparent background.

![All twenty-six icons](assets/preview.png)

This is an unofficial, community pack. It is not affiliated with or endorsed by 1Password, and it does not use the 1Password logo.

## Icons

### One per 1Password item type

| Icon | File | 1Password item type |
|:---:|---|---|
| <img src="icons/login.png" width="48" alt=""> | [`login.png`](icons/login.png) | Login |
| <img src="icons/credit-card.png" width="48" alt=""> | [`credit-card.png`](icons/credit-card.png) | Credit Card |
| <img src="icons/identity.png" width="48" alt=""> | [`identity.png`](icons/identity.png) | Identity |
| <img src="icons/api-credentials.png" width="48" alt=""> | [`api-credentials.png`](icons/api-credentials.png) | API Credential |
| <img src="icons/secure-note.png" width="48" alt=""> | [`secure-note.png`](icons/secure-note.png) | Secure Note |
| <img src="icons/document.png" width="48" alt=""> | [`document.png`](icons/document.png) | Document |
| <img src="icons/bank-account.png" width="48" alt=""> | [`bank-account.png`](icons/bank-account.png) | Bank Account |
| <img src="icons/crypto-wallet.png" width="48" alt=""> | [`crypto-wallet.png`](icons/crypto-wallet.png) | Crypto Wallet |
| <img src="icons/database.png" width="48" alt=""> | [`database.png`](icons/database.png) | Database |
| <img src="icons/driver-license.png" width="48" alt=""> | [`driver-license.png`](icons/driver-license.png) | Driver License |
| <img src="icons/email-account.png" width="48" alt=""> | [`email-account.png`](icons/email-account.png) | Email Account |
| <img src="icons/medical-record.png" width="48" alt=""> | [`medical-record.png`](icons/medical-record.png) | Medical Record |
| <img src="icons/membership.png" width="48" alt=""> | [`membership.png`](icons/membership.png) | Membership |
| <img src="icons/outdoor-license.png" width="48" alt=""> | [`outdoor-license.png`](icons/outdoor-license.png) | Outdoor License |
| <img src="icons/passport.png" width="48" alt=""> | [`passport.png`](icons/passport.png) | Passport |
| <img src="icons/password.png" width="48" alt=""> | [`password.png`](icons/password.png) | Password |
| <img src="icons/reward-program.png" width="48" alt=""> | [`reward-program.png`](icons/reward-program.png) | Reward Program |
| <img src="icons/server.png" width="48" alt=""> | [`server.png`](icons/server.png) | Server |
| <img src="icons/social-security-number.png" width="48" alt=""> | [`social-security-number.png`](icons/social-security-number.png) | Social Security Number |
| <img src="icons/software-license.png" width="48" alt=""> | [`software-license.png`](icons/software-license.png) | Software License |
| <img src="icons/ssh-key.png" width="48" alt=""> | [`ssh-key.png`](icons/ssh-key.png) | SSH Key |
| <img src="icons/wifi.png" width="48" alt=""> | [`wifi.png`](icons/wifi.png) | Wireless Router |

### Extras for developer secrets

| Icon | File | Use it for |
|:---:|---|---|
| <img src="icons/access-token.png" width="48" alt=""> | [`access-token.png`](icons/access-token.png) | Access token |
| <img src="icons/environment-file.png" width="48" alt=""> | [`environment-file.png`](icons/environment-file.png) | Environment file |
| <img src="icons/recovery-codes.png" width="48" alt=""> | [`recovery-codes.png`](icons/recovery-codes.png) | Recovery codes |
| <img src="icons/tls-certificate.png" width="48" alt=""> | [`tls-certificate.png`](icons/tls-certificate.png) | TLS certificate |

## How to use them

1. Download the pack: **Code → Download ZIP**, or `git clone https://github.com/spragginsdesigns/item-icons-for-1password.git`.
2. In 1Password for Mac or Windows, open an item and select **Edit**.
3. Click the arrow on the item's icon and select **Choose New Icon**.
4. Pick a PNG from the `icons` folder, then select **Save**.

1Password's own guide to custom icons: <https://1password.com/blog/personalize-1password-custom-icons>

## Make more that match

The icons were generated with OpenAI's image models on a transparent background (the first twelve with the built-in image generator, the fourteen added in 1.1.0 with GPT Image 2.6 Sunburst at 1:1). To add another, use the shared prompt below and append one subject line. Then trim the result to the tile and fit it to 482 px wide, centred on a 512 × 512 transparent canvas, so its margins match the rest.

Shared prompt:

```text
Generate exactly one isolated, original desktop vault item icon. One straight-on square tile with soft rounded corners (radius about 19% of tile width), flat front face, centered with ~8% transparent canvas margin on each side. Match a premium cohesive icon family: saturated colored tile with very subtle top-to-bottom tonal gradient, thin inset edge highlight, and one large single-color dark pictogram that is flat, bold, cleanly geometrical, optically centered and fills approximately 60% of the tile. Readable at 24 px. No perspective, no perspective tilt, no thick extrusion, no cast shadow, no glow, no noise, no extra decorations, no labels, no letters, no numbers, no logo, no watermark, and no backdrop. Only this one tile, surrounded by genuine transparent pixels. Square canvas.
```

Subject lines used for this pack:

```text
Subject for API credentials: a bold code-brackets-and-slash symbol, recognizable as </>. Tile color: aqua cyan. Pictogram color: deep midnight teal.
Subject for Software license: a broad horizontal admission ticket with bite-shaped side notches and a single large four-point star cutout at center. Tile color: golden amber. Pictogram color: deep espresso brown.
Subject for SSH key: an old-fashioned key turned diagonally from upper left to lower right, with a round bow and two thick teeth. Tile color: periwinkle blue. Pictogram color: deep midnight indigo.
Subject for Access token: one geometric hexagonal chip with a thick hexagonal silhouette, a circular hole at center and no fine details. Tile color: vivid orchid lilac. Pictogram color: deep aubergine.
Subject for Environment file: three short horizontal slider bars with thick round knobs alternating left, right, left. Tile color: spring green. Pictogram color: deep pine green.
Subject for Database: the classic stacked database cylinder, with three heavy rounded tiers separated by narrow horizontal bands. Tile color: seafoam mint. Pictogram color: deep evergreen teal.
Subject for Server: two wide rectangular rack units stacked neatly, each with one prominent round light at left and a short horizontal slot at right. Tile color: cornflower blue. Pictogram color: deep prussian blue.
Subject for TLS certificate: a large shield silhouette with one bold checkmark cutout at its center. Tile color: rose pink. Pictogram color: deep burgundy.
Subject for Recovery codes: a heavy almost-complete circular restore arrow looping counterclockwise around a small simple central four-point glint. Tile color: warm coral red. Pictogram color: deep oxblood.
Subject for Secure note: a single upright note page with one folded corner and two big horizontal cutout lines. Tile color: soft lemon yellow. Pictogram color: dark olive brown.
Subject for Login: a minimal upright door silhouette with a thick horizontal arrow entering it from left, as in a sign-in glyph. Tile color: lavender violet. Pictogram color: dark purple.
Subject for Wi-Fi: three bold concentric curved Wi-Fi signal arcs above a single matching round dot. Tile color: sky blue. Pictogram color: deep ocean blue.
Subject for Credit card: a horizontal payment card with rounded corners, one thick horizontal stripe cutout across the upper part and one small rounded rectangle cutout at lower left. Tile color: royal blue. Pictogram color: deep midnight navy.
Subject for Identity: an upright ID badge with rounded corners and a short slot cutout at the top, containing one bold person bust silhouette cutout (round head above rounded shoulders). Tile color: emerald green. Pictogram color: deep forest green.
Subject for Document: two upright pages stacked and offset diagonally, the front page solid with one folded top-right corner and no lines, the back page showing only as a thick outline edge behind it. Tile color: slate blue-grey. Pictogram color: deep charcoal navy.
Subject for Bank account: a classical bank building seen from the front, with a wide triangular pediment roof, three thick columns and a heavy flat base. Tile color: tangerine orange. Pictogram color: deep chestnut brown.
Subject for Crypto wallet: a wide rounded wallet silhouette with a flap tab on its right side holding one round clasp cutout, and a single small diamond-shaped gem cutout on the wallet body. Tile color: vivid fuchsia magenta. Pictogram color: deep plum.
Subject for Driver license: a simple car seen from the front, with a rounded cabin and windscreen cutout, a wide body, two round headlight cutouts and two short wheels below. Tile color: warm salmon peach. Pictogram color: deep maroon brown.
Subject for Email account: a wide closed envelope with rounded corners and one bold V-shaped flap line cutout running from the top corners down to the centre. Tile color: turquoise teal. Pictogram color: deep petrol blue-green.
Subject for Medical record: a large solid heart with one bold heartbeat pulse line cutout running horizontally across it, with a single sharp peak and dip. Tile color: crimson red. Pictogram color: deep wine.
Subject for Membership: a round seal badge with a scalloped edge and one large five-point star cutout at its centre, no ribbons. Tile color: grape purple. Pictogram color: deep blackcurrant violet.
Subject for Outdoor license: a single pine tree made of three stacked triangular tiers that widen toward the bottom, on a short thick trunk. Tile color: chartreuse lime. Pictogram color: deep forest green.
Subject for Passport: an upright passport booklet with rounded corners, with one round globe cutout in its upper half (a circle with one vertical meridian ellipse and one horizontal equator line) and one short horizontal bar cutout below it. Tile color: dusty mauve rose. Pictogram color: deep plum brown.
Subject for Password: a sturdy closed padlock with a thick arched shackle and a solid rounded body holding one keyhole cutout (a circle above a short tapered slot). Tile color: cool silver grey. Pictogram color: deep graphite.
Subject for Reward program: a gift box seen from the front, with a wider lid, one vertical ribbon band cutout down the centre and a simple two-loop bow on top. Tile color: bubblegum pink. Pictogram color: deep berry.
Subject for Social Security number: a wide horizontal card with rounded corners, with one small person bust cutout at upper left and, along the bottom, a single row of round dot cutouts in three groups (three dots, two dots, four dots) separated by small gaps. Tile color: warm sand tan. Pictogram color: deep umber brown.
```

## License

[CC0 1.0](LICENSE). The icons are AI-generated and dedicated to the public domain: use, change and share them however you like, with no credit needed.

"1Password" is a trademark of AgileBits Inc. It is used here only to say what the icons are for.
