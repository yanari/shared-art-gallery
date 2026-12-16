# Shared gallery — design handoff

A small physical object (a "Retro TV" with a 7" screen in one bedroom) shows a gallery of photos, drawings, handwritten notes and pixel art. Two people add content through a mobile web app. This folder is the design for both.

## What is in this folder

- `screens/` — one PNG per artboard, rendered at reduced scale. Start here.
- `design/` — the source of each artboard. It is HTML with inline styles. `{{ name }}` placeholders and `<sc-for>` / `<sc-if>` tags are the design tool's template syntax, and the `class Component extends DCLogic` script holds sample data and state. Treat these files as a visual spec, not production code.

| Screen | Image | Source |
| --- | --- | --- |
| Object, recommended direction | `screens/01-objeto-retro-tv.png` | `design/Main.dc.html` |
| The four object concepts | `screens/02-quatro-conceitos.png` | `design/Conceitos.dc.html` |
| Display rendering rules | `screens/03-regras-de-exibicao.png` | `design/Exibicao.dc.html` |
| App · Sign in | `screens/04-app-entrar.png` | `design/App-Entrar.dc.html` |
| App · Gallery | `screens/05-app-galeria.png` | `design/App-Galeria.dc.html` |
| App · Upload with crop | `screens/06-app-enviar.png` | `design/App-Enviar.dc.html` |
| App · Now showing | `screens/07-app-agora.png` | `design/App-Agora.dc.html` |

## Product decisions that are fixed

- It is a shared art gallery. It is not a messaging app.
- No chat, inbox, notifications, alerts, voice messages or RFID. Not a clock, weather station or dashboard.
- The device works on its own and offline with content already synced. It ships with a curated gallery.
- At night the backlight is truly off (a black image does not count) and comes back in the morning.
- Nobody is required to add content every day.

## Visual tokens

- Colors: app ground `#F7F7FA`; board ground `#F3F4F7`; ink `#16181D`; secondary text `#4F5560` and `#5C6270`; accent `#3A4BE0` (pressed `#2A37B0`); accent tint `#EEF0FF`; borders `#D5D9E2` and `#E1E4EA`; device screen `#24283A`; bezel `#2A2E36`; paper `#F2EDE4`.
- Object finishes: Menta `#A9D9C6`, Lavanda `#C8C1EA`, Areia `#E7DCC9`, Grafite `#3A3E46`.
- Type: Space Grotesk 700 for titles, Inter 400/500/600 for UI. Caveat 600 appears only as sample handwritten content.
- Radii: cards 16 px, buttons and inputs 14 px, chips fully rounded. Touch targets at least 44 px. Phone frame 390 × 844.
- UI copy is Brazilian Portuguese.

## App screens and behavior

1. **Entrar (sign in)** — email only, no password: a sign-in link arrives by email. Only the two people can enter.
2. **Galeria** — greets the signed-in person ("Oi, Rafa."). Filter chips: Todos, Fotos, Ilustrações, Bilhetes, Pixel art. Two-column cards: 16:9 thumbnail, type, author label, hide button. A hidden item stays listed, dimmed, with "Mostrar".
3. **Enviar (upload)** — "Enviando como {name}". A 16:9 preview in the device's exact ratio. Choosing the type (Foto, Ilustração, Bilhete, Pixel art) changes the hint; crop corners show only for photos. The phone resizes the image to 1280 × 720 before upload.
4. **Agora na galeria (now showing)** — read only. The current item on a small drawing of the device, a status chip ("Tela acesa" or "Tela apagada · noite") and the items shown before. It sends nothing and notifies no one.

Bottom tab bar on screens 2–4: Galeria, Enviar, Agora.

## Author labels

The two users are Marcelle and Rafa (Rafaella). The app knows who is signed in from the auth account.

- An item by the signed-in person shows that person's own name: "por Rafa" or "por Marcelle".
- An item by the other person shows "por meu amor".
- So when Rafa is signed in, Marcelle's items read "por meu amor"; when Marcelle is signed in, Rafa's items read "por meu amor".

Store only the real display name per user ("Marcelle", "Rafa"). Compute the label on the client; never store "meu amor" in the database.

## Device display rules (1280 × 720)

- Photo: fills the screen (cover); the crop is chosen at upload.
- Illustration or drawing: shown whole (contain) on a paper-colored background.
- Handwritten note: shown whole; letters about 10% of the screen height, so 3–4 short lines.
- Pixel art: integer upscaling, no smoothing (`image-rendering: pixelated`), centered on a solid color.
- New item: appears in the next slot after sync, has 3× weight for 72 hours, and uses a slow reveal (~4 s) on its first appearance only. No badge, sound or counter.
- Rotation: 3–5 minutes per item, configurable; shuffle like a deck, so nothing repeats before everything has shown.

## Physical object (Retro TV × Soft Box)

- Opaque MDF, laser cut: 6 mm body, 3 mm front bezel. Screw-on back panel.
- Rounded, CRT-style opening equal to the official visible area of the Raspberry Pi Touch Display 2: 155.5 × 88 mm.
- Estimated outer size ~230 × 170 × 100–110 mm. Confirm against the official mechanical drawing before cutting.
- Air in through the base, out through a rear top grille. One power cable out the back.
- Opaque on purpose: no LED from the Raspberry Pi or the screen board may show at night.

## Open items

- "Nossa galeria" on the sign-in screen is a provisional title.
- Thumbnails marked "Foto" stand for real photos.
- Who may hide whose items is not decided yet.
