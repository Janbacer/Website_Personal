# Website_Personal

Personal site of Jan Balayla Ceres. One static `index.html`, no build step.

## The background

The page sits on a live WebGL point cloud (~28k particles on desktop, ~15k on phones) that changes shape as you scroll. Each shape is captioned like a figure in a paper:

| Section | Figure |
| --- | --- |
| Hero, Contact | **Fig. 1**: Mach 6 flow entering a two-ramp scramjet intake. Particles follow streamlines that turn at each oblique shock. Shock angles come from the θ–β–M relation (γ = 1.4, 8° ramps), and color shows how many shocks a particle has crossed. |
| Now | **Fig. 2**: a physics-informed neural network, (x, y) → (ρ, u, v, p) |
| Selected work | **Fig. 3**: waves on a 2D lattice (the Lattice Boltzmann grid) |
| Path | **Fig. 4**: Toronto, Barcelona and Munich on a sphere of latitude rings |

The intake geometry, shock angles and Mach numbers are in `createField()` at the top of the script. The four shapes are the `flowShape`, `netShape`, `latShape` and `globeShape` functions in the vertex shader.

## Details

- Light theme (a schlieren field) and dark theme (the tunnel running), with a toggle. The choice is saved, and the default follows the OS setting.
- Type: Archivo (variable), loaded from jsDelivr. Its width axis drives the hero and heading animations.
- Respects `prefers-reduced-motion`: the figure is drawn as still frames and nothing animates.
- The email address is put together in JavaScript, so it doesn't appear in the HTML source.
- **CV:** drop a `cv.pdf` next to `index.html`. The "CV (PDF)" links show up only when that file exists.

## Publishing

Settings → Pages → Deploy from branch → `main` / root.
