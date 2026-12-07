# Straight Lines All the Way Down: How ReLU Networks Fold Space and Fail to Extrapolate

An interactive deep learning blog post built for the *Principles of Deep Learning* (Autumn 2026) course at POSTECH (based on Simon J.D. Prince's *Understanding Deep Learning*).

## Overview

Using a single motivating problem, fitting $y = \sin(x)$ on $x \in [0, 10]$ and predicting at $x = 50$, this explorable article unpacks why ReLU networks look smooth locally yet extrapolate as straight lines, and why depth multiplies linear regions without fixing out-of-distribution extrapolation.

### Interactive Visualizations

1. **Interactive 1: Hinges on $\sin(x)$ & the $x = 50$ Breakdown**
   - **3-Unit Builder:** Drag the three ReLU hinge points directly on the plot, adjust output weights $\phi_d$, and watch the color-linked formula highlight which units are `ON` vs. `OFF` at each $x$.
   - **Adam-Trained MLP:** Run Adam optimization live across random seeds, compare `ReLU`, `GELU`, `Sigmoid`, and the periodic `sin(z) Cure` curve, and toggle **Zoom to $x = 50$** to inspect extrapolation failure.
2. **Interactive 2: Deep Origami — Folding $[0, 10]$ to Build Sine Cycles**
   - Scrub **Origami Fold** (or click **Animate Fold**) to watch Layer 1 fold $[0, 10]$ back and forth underneath Layer 2's hinge cuts.
   - Compare `2 Layers` vs. `3 Layers`, toggle `Wave` vs. `Spike` to reveal mirror-symmetric replication, hover on the output to highlight stacked pre-images, and toggle **Reveal $x > 10$** to see the unfolded escape ray.

## Running Locally

This post is completely self-contained in a single HTML file (`index.html`) with zero external dependencies.
