# SS02 – Mai Gia Huy · 3D Model Viewer

An interactive web viewer for my Cinema 4D 3D modeling assignment.
Built with [Three.js](https://threejs.org) and hosted on GitHub Pages.

## Live Demo

**[View online →](https://YOUR-USERNAME.github.io/SS02-3d-viewer/)**
*(replace YOUR-USERNAME after GitHub Pages is enabled)*

---

## Controls

| Action | Mouse |
|--------|-------|
| Orbit  | Left drag |
| Pan    | Right drag |
| Zoom   | Scroll wheel |
| Reset  | Click **Reset View** button |

Touch supported: one finger to orbit, two fingers to pan/zoom.

## View Modes

| Mode | Description |
|------|-------------|
| **Mesh** | Solid shaded surface with lighting and shadows |
| **Line** | Clean edge wireframe (EdgesGeometry, 15° threshold) |
| **X-Ray** | Semi-transparent surface with edges showing interior |

## Model Info

- **File:** `SS02_MaiGiaHuy.gltf`
- **Software:** Cinema 4D 2025
- **Meshes:** Plate, Table, Chair, Vase

## Tech Stack

- [Three.js r165](https://threejs.org) (via CDN)
- GLTFLoader + OrbitControls
- Vanilla HTML / CSS / JavaScript — no build tools

---

## Local Development

```bash
# Python (any system with Python 3)
cd SS02-3d-viewer
python -m http.server 8000
# open http://localhost:8000
```

> **Do not** open `index.html` directly from the file system — the model
> loads via `fetch()` which requires an HTTP server.

## GitHub Pages Deployment

1. Create a new **public** repository on GitHub
2. Push this folder:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/YOUR-USERNAME/SS02-3d-viewer.git
   git push -u origin main
   ```
3. Go to **Settings → Pages → Source: Deploy from branch → main / root → Save**
4. Your site will be live at `https://YOUR-USERNAME.github.io/SS02-3d-viewer/`
