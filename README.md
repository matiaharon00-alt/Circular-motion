# Circular Motion

An interactive Python/pygame physics simulation covering both horizontal and vertical circular motion, with real-time force/velocity vectors, energy visualization, and configurable parameters.

---

## 1. How to Run

Install dependencies, then launch:

```bash
pip install -r requirements.txt
python main.py
```

Requires Python 3.9+. The window is resizable. Press **Esc** to quit.

---

## 2. Physics Covered

| Formula | Description |
|---|---|
| Fc = mv²/r = mω²r | Centripetal force |
| v = ωr | Tangential speed from angular velocity |
| ac = v²/r = ω²r | Centripetal acceleration |
| T = 2π/ω | Period of rotation |
| v(φ) = √(v₀² − 2gr(1−cosφ)) | Speed at angle φ (energy conservation) |
| T_string = mv²/r + mg·cosφ | String tension at angle φ from bottom |
| v_min(top) = √(gr) | Minimum speed at top for taut string |
| v₀_min = √(5gr) | Minimum launch speed at bottom to complete loop |
| KE = ½mv² | Kinetic energy |
| PE = mgh = mgr(1−cosφ) | Potential energy (bottom = 0) |

---

## 3. Mode 1 — Horizontal Circular Motion

**What is shown:** A bird's-eye (top-down) view of a ball on a string rotating in a horizontal circle on a frictionless surface. The pivot is fixed at the centre of the canvas.

- The ball (blue gradient circle) moves along a dashed orbit path.
- A line (the string) connects the fixed pivot to the ball.
- Faint concentric circles and radial lines serve as a reference grid.
- The radius annotation is drawn at 45° from the pivot.
- A period progress bar at the bottom fills once per revolution.
- An on-canvas data box in the upper-right shows Fc, v, ac, ω, and T updated every frame.

**Optional overlays (toggleable in the panel):**
- **Velocity vector** (green) — tangent to the orbit, length proportional to v.
- **Centripetal force** (red) — directed inward from ball to pivot, log-scaled for visibility.
- **Angular velocity arc** (yellow) — curved arrow at the pivot showing rotation direction and ω.

**Key observations:**
- Centripetal force always points toward the centre of the circle — never tangentially. It is a *centripetal* (inward) force, not a separate "centrifugal" force.
- Doubling ω quadruples Fc for the same r and m, because Fc = mω²r.
- Faster rotation *or* smaller radius requires a larger centripetal force.
- In this horizontal-string model, the string tension *is* the centripetal force.

---

## 4. Mode 2 — Vertical Circular Motion

**What is shown:** A side view of a ball on a string or rigid rod moving in a vertical circle under gravity. The pivot is at the canvas centre, with a support bracket drawn up to the top edge.

The ball's speed changes continuously as it gains and loses gravitational potential energy.

### String vs Rod

| | String | Rod |
|---|---|---|
| Can pull only | Yes | No (can also push) |
| Minimum speed at top | v_min = √(gr) | No minimum (can be zero) |
| Behaviour if too slow | String goes slack | Ball reverses (pendulum) |
| Tension sign | Always ≥ 0 | Can be negative (compression) |

**Key observations:**
- The ball is **fastest at the bottom** of the loop and **slowest at the top**, due to energy conservation.
- For a **string**: if the speed at the top falls below √(gr), the string goes slack and the ball can no longer follow the circular path. The simulation shows a "STRING SLACK!" warning in this case.
- The **minimum launch speed at the bottom** to complete a full loop with a string is √(5gr). This ensures v_top ≥ √(gr).
- A **rigid rod** can complete the loop at *any* nonzero launch speed, because the rod can exert a compressive (outward) force on the ball, keeping it on the circular path. The ball may slow to zero and reverse if it lacks the energy to reach the top.
- **Total mechanical energy is conserved** throughout the motion (no friction modelled). KE + PE = constant = ½mv₀².

---

## 5. Controls Reference

### Horizontal Mode

| Control | Effect |
|---|---|
| Radius r slider | Sets the orbit radius (0.50 – 5.00 m) |
| Mass m slider | Sets the ball mass (0.1 – 10.0 kg) |
| Angular velocity ω slider | Sets the rotation rate (0 – 10 rad/s) |
| Speed slider | Animation playback multiplier (0.1× – 4.0×) |
| Play / Pause | Starts or stops the animation |
| Reset | Returns the ball to φ = 0° |
| Velocity vector checkbox | Show/hide the green velocity arrow |
| Centripetal force checkbox | Show/hide the red Fc arrow |
| Angular velocity arc checkbox | Show/hide the yellow ω arc at pivot |
| Orbit path checkbox | Show/hide the dashed circular orbit |

### Vertical Mode

| Control | Effect |
|---|---|
| String / Rod buttons | Switch between string and rigid rod |
| Radius r slider | Sets the orbit radius (0.50 – 5.00 m) |
| Mass m slider | Sets the ball mass (0.1 – 10.0 kg) |
| Initial speed v₀ slider | Sets launch speed at the bottom (0 – 20 m/s) |
| Speed slider | Animation playback multiplier (0.1× – 4.0×) |
| Play / Pause | Starts or stops the animation |
| Reset to Bottom | Returns ball to φ = 0° with current direction |
| CCW / CW buttons | Choose initial rotation direction |
| Force vectors checkbox | Show/hide weight (yellow) and tension/normal (red/purple) arrows |
| Velocity vector checkbox | Show/hide the green velocity arrow |
| Energy bars checkbox | Show/hide KE/PE stacked bar on the right |
| Angle indicator checkbox | Show/hide the φ arc and label |
| Centripetal force arrow checkbox | Show/hide the dashed net centripetal force arrow |
| Orbit path checkbox | Show/hide the dashed circular orbit |

---

## 6. Physics Notes

### Why centripetal force is not an "extra" force

"Centripetal force" is not a new, separate force — it is simply the **net inward force** required to maintain circular motion. In horizontal circular motion the string tension provides this force. In vertical circular motion the net inward component of tension and gravity together provide the centripetal force. Newton's second law gives: F_net (inward) = mv²/r.

### String vs rod at the top of the loop

At the top of the loop, the centripetal direction is downward (toward the centre). Both gravity (mg) and tension T act downward, so:

> T + mg = mv²/r  →  T = mv²/r − mg

For a string T ≥ 0 is required, so v ≥ √(gr) at the top. A rod can have N < 0 (rod pushes outward), meaning the ball can complete the loop even at very low speed.

### Energy conservation in vertical circles

With no friction, total mechanical energy is constant:

> E = KE + PE = ½mv² + mgr(1 − cosφ) = ½mv₀² = constant

This directly gives v(φ) = √(v₀² − 2gr(1 − cosφ)).

### Real-world examples

- **Roller coaster loop** — the track provides the normal force (equivalent to tension); minimum speed at the top keeps passengers in their seats.
- **Bucket of water** — if swung fast enough, the bucket stays taut and water doesn't fall out; the minimum speed condition is v_top ≥ √(gr).
- **Satellite orbit** — gravity provides all of the centripetal force for a circular orbit.
- **Car on a curved road** — friction (or a banked surface) provides the centripetal force.
- **Fairground rides** — riders experience apparent weight changes as the normal force varies around a vertical loop.

---

## 7. Keyboard Shortcuts

| Key | Action |
|---|---|
| Space | Play / Pause |
| R | Reset (φ = 0°) |
| H or 1 | Switch to Horizontal mode |
| V or 2 | Switch to Vertical mode |
| S | Toggle String / Rod (vertical mode) |
| Arrow Up | Increase ω (horizontal) or v₀ (vertical) |
| Arrow Down | Decrease ω (horizontal) or v₀ (vertical) |

---

## 8. Requirements

```
pygame-ce==2.5.7
pygame_gui==0.6.9
pyinstaller==6.3.0
```

Install with: `pip install -r requirements.txt`

---

## 9. File Structure

```
circular-motion/
├── main.py           — entry point
├── app.py            — CircularMotionApp (main loop, window, draw)
├── simulation.py     — SimulationState (physics model)
├── renderer.py       — draw_horizontal / draw_vertical helpers
├── control_panel.py  — ControlPanel (pygame_gui widgets)
├── utils.py          — resource_path helper
├── requirements.txt  — Python dependencies
└── README.md         — this file
```

The simulation references `../matimatix.png` for the logo, which should exist in the parent directory alongside the other simulations in the suite.
