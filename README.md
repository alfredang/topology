# Topology — An Interactive Introduction

An interactive, single-page primer on **point-set topology**. Each core concept is paired with a live, animated canvas visualization so the ideas can be *seen* and *manipulated*, not just read.

![Topology — home screen](screenshot.png)

## Live Demo

📍 https://alfredang.github.io/topology/

## Concepts Covered

| # | Topic | What the visual does |
|---|-------|----------------------|
| 1 | **Topological Space** | Cycle a 4-point set through trivial, discrete, and in-between topologies; watch which subsets are declared open. |
| 2 | **Definition of Open Sets** | Drag a point inside a disk; the largest fitting ε-ball turns green (interior) or red (on the edge). |
| 3 | **Examples of Open Sets** | Click open intervals, open/closed disks, and half-open sets to test the "breathing room" rule. |
| 4 | **Continuous Mapping** | A sliding open interval is mapped through a function; toggle a jump discontinuity to break the preimage. |
| 5 | **Homeomorphism** | A coffee mug morphs continuously into a torus — genus 1 preserved throughout. |
| 6 | **Compactness** | An infinite open cover collapses to a finite subcover on `[0,1]`, but fails on `[0,1)`. |
| 7 | **Connectivity** | Cut a blob into two disjoint open pieces and watch a probe get stuck at the gap. |

## Tech Stack

- **HTML5** — single self-contained page
- **CSS3** — custom properties, gradients, sticky nav, responsive grid
- **Vanilla JavaScript** — all animations on the **Canvas 2D API**, `requestAnimationFrame`
- **Zero dependencies** — no frameworks, no build step, no libraries

## Running Locally

It's a static page — open it directly, or serve it:

```bash
# clone
git clone https://github.com/alfredang/topology.git
cd topology

# option A: just open the file
open index.html

# option B: serve over HTTP (recommended)
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Project Structure

```
topology/
├── index.html      # the entire app — markup, styles, and canvas scripts
├── screenshot.png  # preview image
└── README.md
```

## Acknowledgements

Powered by [Tertiary Infotech Academy Pte Ltd](https://www.tertiaryinfotech.com/).
