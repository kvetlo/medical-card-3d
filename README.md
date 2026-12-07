# Medical History Card — 3D product viewer

An interactive 3D viewer for a **Medical History Card** for international exchange students.
Students fill the card in before they travel, then show it at a pharmacy in a country where they
don't speak the language.

The product comes in two linked formats:

1. **A physical wallet-size card** (85.6 × 54 mm, matte white with a thin teal edge).
   - **Front (pharmacist side, Turkish):** allergies, regular medicines (active ingredient + dose),
     pregnancy yes/no, and a QR code.
   - **Back (student side):** the same information in the student's language (English, Spanish,
     German, Lithuanian or Turkish), plus a *pharmacist reply* strip with tick boxes.
2. **A digital version on a phone**, opened by scanning the QR code.

All data is fictional ("Sample Student", penicillin allergy, levothyroxine 50 mcg).
The QR code is a generated pattern that links nowhere.

## Run it

It is one self-contained `index.html` (Three.js is loaded from a CDN, no build step).
ES modules need a web server, so:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## How to use

| Action | Mouse / touch | Keyboard |
| --- | --- | --- |
| Rotate | drag | arrow keys |
| Zoom | scroll / pinch | `+` / `-` |
| Flip the card | click / tap the card, or **Flip card** | `Space` or `F` |
| Explain a section | hover it (on touch: tap once; tap again to flip) | — |
| Tick a reply box | click a box on the back reply strip | — |
| Change student language | language menu, or the EN/ES/DE/LT/TR chips on the card back | — |
| Scan the QR code | **Scan QR** (or tap the phone's home screen) | `Q` |
| Exploded view | **Exploded view** | `E` |
| Reset the view | **Reset view** | `R` |

On the phone's digital card, **Update** shows a confirmation and
**Import from health record (optional)** plays a mock loading animation only. Nothing is sent anywhere.

## Technical notes

- Three.js r170 (ES modules from jsDelivr) with `OrbitControls`.
- All artwork (card faces, QR pattern, phone screen) is drawn on `<canvas>` textures in code; no images.
- PBR materials (`MeshStandardMaterial` / `MeshPhysicalMaterial`, faint clearcoat on the phone screen),
  hemisphere + key + fill lights, soft VSM shadows and contact shadows.
- Device pixel ratio is capped at 2; dynamic textures are redrawn only while they change;
  GPU resources are disposed on `pagehide`.
- Accessible: text description of the scene, live-region announcements, keyboard controls,
  visible focus states, `prefers-reduced-motion` support.
