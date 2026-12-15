# Student Tutorials Hub

A private collection of interactive, self-contained visual tutorials, 3D simulations, and guided study labs for high school and undergraduate students.

## Repository Structure

```text
student-tutorials-hub/
├── index.html                                 # Hub homepage (searchable & filterable by subject)
├── tutorials.json                             # Central registry of all tutorials
├── .nojekyll                                  # Disables Jekyll when published on GitHub Pages
└── tutorials/
    └── chemistry/
        └── atomic-orbitals/
            └── index.html                     # Quantum Orbitals — Interactive Atomic Structure Lab
```

## Included Tutorials

| Subject | Tutorial | Level | Path |
| :--- | :--- | :--- | :--- |
| **Chemistry** | **Quantum Orbitals — Interactive Atomic Structure Lab** | High School → Undergraduate | `tutorials/chemistry/atomic-orbitals/` |

## Adding a New Tutorial

1. Create a folder under `tutorials/<subject>/<topic-slug>/index.html` (for example, `tutorials/physics/wave-optics/index.html` or `tutorials/math/fourier-series/index.html`).
2. Add an entry for it to `tutorials.json` (and optionally update the inline `FALLBACK_CATALOG` in root `index.html` if you want `file://` preview support).
3. Commit and push!

## Previewing Locally

From the repository root:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser (or `http://<your-computer-LAN-ip>:8000` from another device on the same Wi-Fi).

## Publishing Online Later (When Ready to Go Public)

This repository is currently **Private**. Whenever you are ready to make the tutorials publicly accessible from any machine:

1. In GitHub, go to **Settings → General → Danger Zone → Change repository visibility → Make public** *(or use GitHub Pro/Team for private Pages)*.
2. Go to **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**.
3. Your hub will go live at `https://kai-onki.github.io/student-tutorials-hub/`, and each tutorial will be live at `https://kai-onki.github.io/student-tutorials-hub/tutorials/<subject>/<topic>/`.
