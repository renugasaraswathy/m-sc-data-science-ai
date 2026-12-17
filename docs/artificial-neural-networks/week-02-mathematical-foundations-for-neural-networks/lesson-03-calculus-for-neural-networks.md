---
title: "Lesson 3: Calculus for Neural Networks"
---

[Artificial Neural Networks](../../index.md) → <span class="week-crumb">Week 2: Mathematical Foundations for Neural Networks</span> → Lesson 3: Calculus for Neural Networks

---

# Calculus for Neural Networks

## Key Concepts

### 1. Derivatives and Partial Derivatives

#### Why derivatives
- A network learns by adjusting its weights. To adjust them, we must know **how the
  output changes when a weight changes** — that sensitivity is the derivative.

#### Derivative
- Measures how fast the output `y` changes when the input `x` changes; geometrically,
  the **slope of the tangent line** at a point.
- In learning, the slope says whether increasing a parameter will raise the output,
  lower it, or barely matter.
- Example: `y = 5x`. At `x = 2`, `y = 10`; at `x = 2.001`, `y = 10.005`.
  Change in y / change in x = `0.005 / 0.001 = 5` → the slope is 5.

#### Partial derivative
- A network's output depends on many variables (inputs, weights, biases), so we need
  the effect of each one separately.
- `∂y/∂xᵢ` = how `y` changes when **only `xᵢ` changes** and all other variables are
  held fixed ("turn one knob at a time").
- Geometric view: slice the surface along one direction and take the slope of that
  slice. For `f(x, y) = x² + y²` with `y` fixed, the slice is a U-shaped curve `x²`;
  `∂f/∂x = 2x`, so at `x = 1` the tangent slope is 2.

#### Derivative vs partial derivative
| | Derivative | Partial derivative |
|---|---|---|
| Applies to | a function of **one** variable, `f(x)` | a function of **several** variables, `f(x, y, …)` |
| Meaning | how fast `f` changes as `x` changes | how fast `f` changes as **one** variable changes, all others held fixed |
| Notation | `df/dx` | `∂f/∂x` |
| Example | `f(w) = w²` → `df/dw = 2w` | `f(w, b) = w² + 3b` → `∂f/∂w = 2w`, `∂f/∂b = 3` |

- In an ANN the loss `L` depends on **many weights and biases**, so we need `∂L/∂wᵢ` for
  each one: "if I nudge only this weight, how much does the loss change?"

#### Where `2w` comes from (power rule)
- Rule: for `f(w) = wⁿ`, `df/dw = n · wⁿ⁻¹` (bring the power down, reduce it by 1).
  With `n = 2`: `df/dw = 2 · w¹ = 2w`.
- **From first principles**: `df/dw = lim (h→0) [f(w+h) − f(w)] / h`
    1. `f(w+h) = (w+h)² = w² + 2wh + h²`
    2. `f(w+h) − f(w) = 2wh + h²`
    3. Divide by `h`: `2w + h`
    4. Let `h → 0`: the `h` vanishes, leaving **`2w`**.
- **Numeric check**: at `w = 3`, `f = 9`; at `w = 3.01`, `f = 9.0601`. Change `0.0601` over a
  nudge of `0.01` ≈ `6.01`, and the formula gives `2 × 3 = 6`. ✓
- The slope is not constant: flat near `w = 0`, steeper as `w` grows. This is why the
  derivative of the squared error `(a − y)²`, which is `2(a − y)`, is large when the
  prediction is far off and shrinks to 0 near the target, so gradient descent takes big
  steps far away and small steps near the minimum.

---

### 2. Gradient Vector

#### Definition
- A single partial derivative isn't enough, so collect them all in one vector:

  `∇f = (∂f/∂x₁, ∂f/∂x₂, …, ∂f/∂xₙ)`

- It has the same dimension `n` as the input and tells us how sensitive the function
  is to every variable at once.

#### What it tells us
- ★ The gradient points in the direction of **steepest increase**; its magnitude is
  how fast the function rises that way.
- Large magnitude → changing rapidly. Near zero → locally flat.
- Gradient exactly 0 → **stationary point**: a minimum, maximum, or saddle point.

#### The gradient as a "sensitivity report"
- A network has thousands or millions of weights. The gradient gives **one number per
  weight**, answering: *"if I nudge only this weight up a little, how much does the loss
  change?"*
- **Sign** = direction. Positive → raising the weight makes the loss worse. Negative →
  raising it makes the loss better.
- **Size** = how much that weight matters right now. Big → a small nudge changes the loss a
  lot. Near 0 → the loss barely cares.
- ★ Together, the gradient is an arrow in weight space pointing where the loss rises
  fastest, so we step the **opposite** way.

#### Worked example: `f(x, y) = x² + y²`
- `∂f/∂x = 2x`, `∂f/∂y = 2y` → `∇f = (2x, 2y)`.
- At `(1, 1)`: `∇f = (2, 2)`, the direction to move for the steepest climb.

#### Visualising "steepest increase"

![The gradient points in the direction of steepest increase: 1-D slope, 2-D contour rings with gradient arrows, and the cos θ angle view](images/gradient-steepest-increase.png)

**One variable**: the gradient points uphill.
```
 f(w)
  │ ╲                     ╱
  │  ╲                   ╱
  │   ╲                 ╱
  │    ╲   ← slope<0   ╱ slope>0 →
  │     ╲             ╱
  │      ╲___     ___╱
  │          ╲___╱
  └──────────────●─────────────── w
              minimum (slope 0)
```
- Right of the minimum `df/dw = 2w > 0`, so uphill is to the right. Left of it the slope is
  negative, so uphill is to the left. At the bottom the slope is 0, so the gradient is 0.

**Two variables** (`f = x² + y²`, contour rings = equal `f`):
- The gradient is **perpendicular to the ring** and points **away from the minimum**.
- It gets **longer further out** because the bowl is steeper: `(2, 2)` at `(1, 1)`,
  `(6, 6)` at `(3, 3)`.
- Moving **along** a ring changes nothing; moving **across** rings changes `f` fastest.

**Why "steepest"?** For a small step `d`, the change in `f` is
`∇f · d = |∇f| |d| cos θ`, where `θ` is the angle between the step and the gradient.

| Step direction | `θ` | Effect on `f` |
|---|---|---|
| along the gradient | 0° | biggest **increase** |
| along a level curve | 90° | no change |
| against the gradient | 180° | biggest **decrease** |

- Gradient descent steps the opposite way, `w ← w − α∇L` (`θ = 180°`), the steepest
  downhill, repeated until the weights settle at the bottom of the bowl.

#### Level curves
- A level curve joins all points where the function has the same value. For
  `x² + y²`, the points `(1,1)`, `(−1,1)`, `(1,−1)`, `(−1,−1)` all give `f = 2` and lie
  on one circle.
- ★ The gradient is always **perpendicular to the level curves**. Moving along a level
  curve doesn't change `f`; moving across curves along the gradient changes it fastest.

#### Role in training
- Training **minimises a loss function**, so we want the direction of steepest
  *decrease* = the **negative gradient**.
- Every learning algorithm, from plain gradient descent to advanced optimisers, uses
  the gradient to decide how to update parameters.

```mermaid
flowchart LR
    A["Compute gradient<br/>of loss"] --> B["Move parameters along<br/>negative gradient"]
    B --> C["Loss decreases"]
    C --> A
```

#### Tiny worked example: one weight
Input `x = 2`, target `y = 10`, prediction `a = w·x`, loss `L = (a − y)²`, start `w = 1`,
learning rate `α = 0.05`.

| Step | Calculation | Result |
|---|---|---|
| Prediction | `a = 1 × 2` | `2` |
| Loss | `(2 − 10)²` | `64` |
| Gradient | `dL/dw = 2(a − y)·x = 2(−8)(2)` | `−32` |
| Update | `w ← 1 − 0.05 × (−32)` | `2.6` |
| New loss | `(5.2 − 10)²` | `23.04` ✓ down from 64 |

- Negative gradient → raising `w` helps. Large gradient → we are far from the target.
- Repeat and `w` heads to 5 (loss 0). Near the target the gradient shrinks towards 0, so
  the steps shrink on their own.

#### How the gradient helps in an ANN
1. ★ **A direction for every weight at once**: no blind guessing among millions of weights.
2. **Gradient descent**: step the opposite way, `w ← w − α∇L`, and the loss goes down.
3. **A stopping signal**: gradient ≈ 0 means a flat spot, so training has converged (or is
   stuck).
4. **Backpropagation**: a network is stacked functions, so the chain rule (next section)
   gives the gradient of every weight in one backward pass. That is cheap enough to repeat
   thousands of times.

```mermaid
flowchart LR
    A["Forward pass<br/>prediction + loss"] --> B["Backprop<br/>gradient of every weight"]
    B --> C["Update<br/>w ← w − α∇L"]
    C --> A
```

- What goes wrong: tiny gradients in early layers → those weights barely move; huge
  gradients → steps overshoot (see Week 5, vanishing and exploding gradients).

---

### 3. Chain Rule

#### Why it's needed
- Many systems are **compositions of simpler functions**: input → intermediate
  variable → output. The input affects the output only indirectly.
- Neural networks are deep compositions of simple functions, so the chain rule is the
  mathematical backbone of multilayer learning.

#### The rule
```mermaid
flowchart LR
    X["x"] -->|"du/dx"| U["u (intermediate)"]
    U -->|"dy/du"| Y["y"]
```

- `dy/dx = dy/du × du/dx` — sensitivity flows from `y` back through `u` to `x`.
- Simple case: `u = 3x`, `y = u²` → `dy/dx = 2u · 3`.

#### Two-layer example
`u = w₁x + b₁`, `y = u²` — `y` depends on `x`, `w₁` and `b₁` only through `u`.

| Sensitivity | Chain rule | Local derivatives | Result |
|---|---|---|---|
| `dy/dx` | `dy/du × du/dx` | `du/dx = w₁` | `2u · w₁` |
| `dy/dw₁` | `dy/du × du/dw₁` | `du/dw₁ = x` | `2u · x` |
| `dy/db₁` | `dy/du × du/db₁` | `du/db₁ = 1` | `2u` |

- `dy/du = 2u` in every row.
- ★ Each total derivative is a **product of local derivatives**, and this extends
  directly to much deeper networks.
