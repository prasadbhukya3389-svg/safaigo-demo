# SafaiGo image assets

The current demo uses the original local SVG illustrations as image fallbacks.
No WebP marketing images are installed. To add local WebP files later, place
them here and add only the matching IDs for files that exist to the
`available` array in `manifest.json` (for example, `["hero", "bathroom"]`).
The app uses a listed WebP and falls back to its matching SVG if it fails to
load; layout and component code do not need to change.

| File | Subject |
| --- | --- |
| `hero-cleaning.webp` | Cleaner working in a modern apartment |
| `bathroom.webp` | Clean, sparkling bathroom |
| `kitchen.webp` | Professional kitchen cleaning |
| `sofa.webp` | Sofa upholstery cleaning |
| `balcony.webp` | Clean balcony |
| `home-1bhk.webp` | Clean 1 BHK apartment |
| `home-2bhk.webp` | Clean 2 BHK apartment |
| `home-3bhk.webp` | Clean 3 BHK apartment |

The current SVGs and future marketing artwork are illustrative demo assets,
not depictions of actual SafaiGo staff, homes, or completed jobs. Keep any
required source, license, and attribution details with future supplied assets.
