# Bayraktar TB2 — Interactive UAV Design Report

An interactive browser-based aerospace engineering report and 3D simulator for a scaled **Bayraktar TB2** UAV model (1,000 mm wingspan, EPS foamboard & custom electronics configuration).

## Features

- **3D Aircraft & Flight Simulator**: Interactive Three.js 3D UAV model inspection (`js/aircraft3d.js`) and flight simulation (`js/flightSim3d.js`) with OrbitControls.
- **Aerodynamic & Performance Analysis**: Airfoil visualization (`js/airfoil.js`), thrust/drag/wing-loading calculations (`js/calculations.js`), and interactive Chart.js plots (`js/charts.js`).
- **Materials, Electronics & Budget Breakdown**: Detailed component weights, power specs, and PKR budget breakdown (documented in `data_handout.md` and `components.md`).
- **Zero-Build Static Architecture**: Pure HTML, CSS, and ES/vanilla JavaScript with CDN-loaded Three.js and Chart.js.

## Prerequisites

- Any modern web browser
- A local static file server (e.g., Python 3 or Node.js `serve`)

## Installation & Usage

```bash
# 1. Clone the repository
git clone https://github.com/Ali-HF/bayraktar-tb2-workshop.git
cd bayraktar-tb2-workshop

# 2. Serve locally (pick one)
python -m http.server 8000
# or: npx serve .
```

Then open [http://localhost:8000](http://localhost:8000) in your browser.

## Project Structure

```text
├── index.html           # Single-page engineering report & navigation sections
├── css/style.css        # Dashboard styling
├── js/                  # 3D aircraft, flight sim, airfoil, calculations, charts, router & state
├── components.md        # Component specifications
├── data_handout.md      # UAV dimensions, weights, and PKR cost handout
└── reference/           # Reference photos
```
