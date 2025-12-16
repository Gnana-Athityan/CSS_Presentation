# CSS Learning Playground

A self-contained HTML/CSS playground demonstrating common CSS topics with Bootstrap-like class names (no Bootstrap dependency). Built for learning and display.

## Topics Covered
- Tables: `.table`, `.table-striped`, `.table-bordered`, `.table-hover`
- Spacing: `m-*`, `p-*`, directional `mt|mb|ms|me`, axis `px|py`
- Opacity: `.opacity-100|75|50|25`
- Filters: `.filter-blur`, `.filter-grayscale`, `.filter-sepia`, `.filter-contrast-150`, `.filter-saturate-200`, `.filter-hue-rotate-90`
- Shadows: `.shadow-none`, `.shadow-sm`, `.shadow`, `.shadow-lg`
- Gradients: `.bg-gradient`, `.bg-gradient-primary`, `.bg-gradient-radial`
- 2D Transforms: `.rotate-15`, `.rotate--15`, `.scale-110`, `.skew-10`, `.translate-x-2`, `.translate-y--2`
- 3D Transforms: `.perspective-1000`, `.rotateX-15`, `.rotateY-15`, `.animate-rotate3d`
- Forms: `.form-control`, `.form-select`, `.form-check`, `.input-group`, `.btn`, `.btn-primary`
- CSS Grid: `.grid`, `.g-col-*`, responsive `.g-col-md-*`
- Box Model: content-box vs border-box
- Z-Index: `.z-0`, `.z-1`, `.z-3` with positioning
- Media Queries: responsive display (`.d-none`, `.d-md-inline`, etc.) and text alignment (`.text-sm-start`, `.text-md-center`, `.text-lg-end`)

## Quick Start
Open `index.html` in a browser.

On Windows (PowerShell):

```powershell
Start-Process .\index.html -WorkingDirectory .\
```

Or with a simple local server (Python):

```powershell
python -m http.server 8080
# then open http://localhost:8080/css-playground/index.html
```

## Notes
- Intentional Bootstrap-like naming for familiarity; all utilities are implemented locally in `styles.css`.
- Each section in `index.html` contains comments explaining purpose and usage.
