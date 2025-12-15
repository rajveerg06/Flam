# Interactive Bézier Curve with Physics & Sensor Control

## Overview
This project implements an **interactive cubic Bézier curve** that behaves like a **springy rope** reacting to real-time input.  
The curve dynamically responds to **mouse movement (Web)** and visualizes both the **curve geometry** and its **tangent vectors**.

All mathematics, physics, and rendering logic are implemented **from scratch** without using any built-in Bézier, animation, or physics libraries.

---

## Objectives
- Implement cubic Bézier curve math manually
- Apply spring–damping physics to control points
- Visualize tangents using analytical derivatives
- Achieve smooth real-time interaction at ~60 FPS

---

## Technologies Used
- HTML5 Canvas
- Vanilla JavaScript
- `requestAnimationFrame` for real-time rendering

---

## Bézier Curve Mathematics

A cubic Bézier curve is defined by four control points:

- **P₀, P₃** → fixed endpoints  
- **P₁, P₂** → dynamic control points  

### Curve Equation
\[
B(t) = (1−t)^3P_0 + 3(1−t)^2tP_1 + 3(1−t)t^2P_2 + t^3P_3,\quad t \in [0,1]
\]

The curve is sampled using small increments (`Δt = 0.01`) to render a smooth path.

---

## Tangent Computation

Tangent vectors are computed using the derivative of the cubic Bézier curve:

\[
B'(t) = 3(1−t)^2(P_1−P_0) + 6(1−t)t(P_2−P_1) + 3t^2(P_3−P_2)
\]

- Tangents are normalized
- Short line segments are drawn at regular intervals along the curve

---

## Physics Model (Spring–Damping)

To simulate rope-like behavior, the middle control points (**P₁, P₂**) follow a target position using a spring system:

### Equation
\[
a = -k(x - x_{target}) - d \cdot v
\]

Where:
- `k` → spring constant
- `d` → damping factor
- `v` → current velocity

This model produces:
- Smooth motion
- Natural lag
- Elastic response without oscillation explosion

---

## Interaction

### Web Input
- Mouse movement controls the target position of the dynamic control points
- Control points follow the mouse with spring-based delay

---

## Rendering Pipeline

Each animation frame performs:
1. Physics update for control points
2. Bézier curve sampling and drawing
3. Tangent vector computation and rendering
4. Control point visualization

Rendering is synchronized using `requestAnimationFrame` to maintain high performance.

---

## Performance
- Runs at ~60 FPS on modern browsers
- No external dependencies
- Minimal per-frame allocations

---

## Project Structure
