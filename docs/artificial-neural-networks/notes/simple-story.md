---
title: "The Simple Story"
---

[Artificial Neural Networks](../index.md) → Notes → The Simple Story

---

# The Simple Story

## Key Concepts

### The whole course in one loop
Training a neural network is one loop, repeated millions of times.

```mermaid
flowchart LR
    A["Guess"] --> B["How wrong?"]
    B --> C["Who is to blame?"]
    C --> D["Fix the weights"]
    D --> A
```

- The running example: **teaching a robot to guess house prices** from size, rooms and location.

---

### Why neural networks at all?
- **Classical ML** needs a human to design the features first (what to measure from the raw data). **Neural networks** learn their own features from raw data (pixels, text, audio).
- The trade-off: they need more data and compute, and are harder to explain. On small **tabular** data, classical ML is often still the better choice.
- They only took off once **data, GPUs and training tricks** arrived together.

Go deeper: [Week 1, Evolution of AI, ML and Deep Learning](../week-01-introduction-to-neural-networks/lesson-01-evolution-of-ai-ml-and-deep-learning.md)

---

### 1. Build the guesser

```mermaid
flowchart LR
    A["Neuron<br/>weighs each input"] --> B["One neuron<br/>= one straight line"]
    B -->|"too simple"| C["Layers of neurons<br/>many small guessers"]
    C --> D["Activation function<br/>lets the network bend"]
```

- A **neuron** takes numbers (size, rooms, location) and decides how much each one matters. Those importance values are the **weights**. The **bias** is a baseline nudge added on top (it shifts the line).
- Inside the neuron: multiply each input by its weight, add them up (a **dot product**), add the bias, then pass the result through an activation.
- The **perceptron** is the simplest neuron: weighted sum, then a yes/no **step** decision. It draws one **straight line**, so it only works when the data is **linearly separable**. It fails on **XOR**.
- The **logistic neuron** is the same, but uses the **sigmoid** to output a smooth probability between 0 and 1, which makes it learnable with gradients.
- **Layers** of neurons pass their answers on to the next layer. Together they form a **multilayer perceptron (MLP)**, also called a **feed-forward network**: **input layer** (the raw numbers), **hidden layers** (the middle guessers), **output layer** (the final answer).
- Sending data through the layers to get a prediction is the **forward pass**.
- An **activation function** sits between layers. Without it, many layers would still collapse into one straight line. The common ones:
    - **ReLU**: `max(0, z)`. Cheap, and the usual choice for hidden layers.
    - **Sigmoid**: squashes to 0-1. Used for yes/no probabilities.
    - **Tanh**: squashes to -1 to 1.
    - **Softmax**: turns scores into probabilities that add up to 1. Used for choosing among categories.

**Formulas**
- Neuron: `z = x · w + b = Σ xᵢwᵢ + b`, then `output = f(z)` (`f` = the activation).
- A whole layer: `z⁽ˡ⁾ = W⁽ˡ⁾ a⁽ˡ⁻¹⁾ + b⁽ˡ⁾`, then `a⁽ˡ⁾ = f(z⁽ˡ⁾)`.
- Perceptron: `ŷ = sign(wᵀx + b)`. On a mistake (`y(wᵀx + b) ≤ 0`): `w ← w + η·y·x`, `b ← b + η·y`.
- Sigmoid: `σ(z) = 1 / (1 + e⁻ᶻ)` (0 to 1). Tanh: `(eᶻ − e⁻ᶻ) / (eᶻ + e⁻ᶻ)` (−1 to 1). ReLU: `max(0, z)`.
- Softmax: `softmax(zᵢ) = e^(zᵢ) / Σⱼ e^(zⱼ)` (all outputs add up to 1).
- Parameters in a dense layer: `weights (inputs × neurons) + biases (one per neuron)`.
- Without activations, layers collapse: `W₂(W₁x + b₁) + b₂ = (W₂W₁)x + (W₂b₁ + b₂)`, still one straight line.

**Worked example**
- One neuron: `x = (2, 1, −1)`, `w = (3, −2, 4)`, `b = 0.5`.
    1. Dot product: `2·3 + 1·(−2) + (−1)·4 = 6 − 2 − 4 = 0`
    2. Add the bias: `z = 0 + 0.5 = 0.5`
    3. Activate: sigmoid `≈ 0.62`, tanh `≈ 0.46`, ReLU `= 0.5`
- The same score through each activation:

| `z` | Sigmoid | Tanh | ReLU |
|---|---|---|---|
| 2 | ≈ 0.88 | ≈ 0.96 | 2 |
| −2 | ≈ 0.12 | ≈ −0.96 | 0 |

- Softmax on logits `(2, 1, 0.1)`: `e^z = (7.39, 2.72, 1.11)`, sum `= 11.21`, so probabilities `≈ (0.66, 0.24, 0.10)`. They add up to 1 and class 1 wins.
- Perceptron update: `w = (1, 1)`, `b = 0`, `η = 1`, point `x = (−1, 0.5)` with true label `y = +1`.
    1. `z = 1·(−1) + 1·0.5 + 0 = −0.5`, so the guess is `−1`. Wrong.
    2. `w ← (1, 1) + 1·(+1)·(−1, 0.5) = (0, 1.5)`, `b ← 0 + 1 = 1`
    3. Check: `z = 0·(−1) + 1.5·0.5 + 1 = 1.75 > 0`, so it is now `+1`. Fixed.
- Parameter count for 2 inputs → 3 → 3 → 1: `(2·3 + 3) + (3·3 + 3) + (3·1 + 1) = 9 + 12 + 4 =` **25**.

Go deeper: [Week 1, Components and Feed-forward Networks](../week-01-introduction-to-neural-networks/lesson-03-components-and-feed-forward-networks.md) · [Week 3, The Perceptron](../week-03-perceptron-and-logistic-neuron/lesson-02-the-perceptron.md) · [Week 3, Linear Separability and XOR](../week-03-perceptron-and-logistic-neuron/lesson-03-linear-separability-and-xor.md) · [Week 3, The Logistic Neuron](../week-03-perceptron-and-logistic-neuron/lesson-04-logistic-neuron.md) · [Week 4, The Multilayer Perceptron](../week-04-multilayer-perceptrons-and-activation-functions/lesson-02-multilayer-perceptron.md) · [Week 4, Activation Functions](../week-04-multilayer-perceptrons-and-activation-functions/lesson-03-activation-functions.md)

---

### 2. Measure how wrong it is
- The first guesses are bad, because the weights start random.
- The **loss** is one number for "how wrong". Lower is better.
- Common losses: **MSE** for predicting numbers (prices), **cross-entropy** for choosing categories.

**Formulas**
- MSE: `MSE = (1/n) Σ (y − ŷ)²`. For one point the starting gradient is `∂E/∂ŷ = 2(ŷ − y)`.
- Cross-entropy (true class `y`): `CE = −log(p_y)`.
- Softmax + cross-entropy together: `loss = −z_y + log Σⱼ e^(zⱼ)`. Its gradient is simply `p − y` (predicted probability minus target).

**Worked example**
- MSE: true `y = 5`, predictions `4` and `2`. Errors squared: `(5 − 4)² = 1` and `(5 − 2)² = 9`. Average `= (1 + 9) / 2 =` **5**.
- Cross-entropy, by the probability given to the true class:

| `p` for the true class | Loss `−log(p)` | Reading |
|---|---|---|
| 0.90 | ≈ 0.11 | almost perfect |
| 0.50 | ≈ 0.69 | unsure |
| 0.01 | ≈ 4.6 | confidently wrong, loss shoots up |

- Softmax + cross-entropy on logits `(2, 1, 0.1)`, true class 1: `p₁ ≈ 0.66`, so `CE = −log(0.66) ≈ 0.42`. Check with the combined form: `−2 + log(11.21) = −2 + 2.42 = 0.42`.
- Why not MSE for classes: true label 1, confidently wrong at `p = 0.01`. MSE gradient is about `0.99 × 0.01 ≈ 0` (stuck), cross-entropy gradient is `p − y = −0.99` (strong correction).

Go deeper: [Week 5, Loss Functions](../week-05-backpropagation-and-training-dynamics/lesson-04-loss-functions.md)

---

### 3. Find who to blame

```mermaid
flowchart RL
    A["Error at the output"] --> B["Last layer:<br/>your share of the blame"]
    B --> C["Earlier layers:<br/>your share"]
    C --> D["Every weight gets<br/>a blame number = gradient"]
```

- **Backpropagation** works backwards from the error and tells every weight "you pushed the answer too high, so go down a bit".
- A **derivative** is the slope: how much the output changes if one input moves a little. The **gradient** is the slopes of all the weights together, the blame number telling you which way is downhill (its sign gives the direction, its size says how much that weight matters).
- The **chain rule** makes backprop possible: to get a weight's blame, multiply the slopes of each step between that weight and the error.
- A **computational graph** is the calculation drawn as boxes and arrows. The forward pass goes along the arrows, backprop goes back along them.
- Two things can go wrong: the blame fades to nothing (**vanishing gradient**) or blows up (**exploding gradient**).
- Good **starting weights** (Xavier / He initialisation) and ReLU help prevent both.

**Formulas**
- Derivative (slope): `df/dw = lim (h→0) [f(w + h) − f(w)] / h`. Power rule: `d(wⁿ)/dw = n·wⁿ⁻¹`, so `w² → 2w`.
- Gradient: `∇f = (∂f/∂x₁, ∂f/∂x₂, …, ∂f/∂xₙ)`. It points uphill, so we step the opposite way.
- Chain rule: `dy/dx = (dy/du) · (du/dx)`. In a network: `∂E/∂w = ∂E/∂z · ∂z/∂w`.
- Backprop through a tiny network (`z₁ = w₁x + b₁`, `h = σ(z₁)`, `z₂ = w₂h + b₂`): `∂E/∂w₂ = ∂E/∂z₂ · h`, `∂E/∂h = ∂E/∂z₂ · w₂`, `∂E/∂z₁ = ∂E/∂h · σ′(z₁)`, `∂E/∂w₁ = ∂E/∂z₁ · x`.
- Initialisation (variance of the starting weights): Xavier `1 / n_in` (sigmoid, tanh), He `2 / n_in` (ReLU).

**Worked example**
- The `w²` slope: `(w + h)² − w² = 2wh + h²`; divide by `h` to get `2w + h`; let `h → 0` to get `2w`. Check at `w = 3`: `3 → 3.01` moves `9 → 9.0601`, so the slope `≈ 0.0601 / 0.01 = 6.01 ≈ 2·3 = 6`.
- Gradient of `f(x, y) = x² + y²`: `∇f = (2x, 2y)`, so at `(1, 1)` it is `(2, 2)`.
- Chain rule: `u = 3x`, `y = u²`, at `x = 2`: `u = 6`, `dy/du = 2u = 12`, `du/dx = 3`, so `dy/dx = 12 × 3 =` **36**.
- Full backprop, no biases, ReLU: `x = 2`, `w₁ = 1`, `w₂ = 1`, target 10, `E = (ŷ − 10)²`.
    1. Forward (save every value): `z₁ = 2`, `h = 2`, `ŷ = 2`, `E = 64`.
    2. Backward: `∂E/∂ŷ = 2(2 − 10) = −16`.
    3. `∂E/∂w₂ = −16 × h = −32`. `∂E/∂h = −16 × w₂ = −16`.
    4. ReLU slope is 1 (since `z₁ > 0`), so `∂E/∂z₁ = −16`, and `∂E/∂w₁ = −16 × x = −32`.
    5. Both gradients are negative, so both weights should go up. With `η = 0.01`: both become `1.32`, new `ŷ ≈ 3.48`, `E ≈ 42` (down from 64).
- Vanishing / exploding: each layer multiplies the signal. `0.5²⁰ ≈ 10⁻⁶` (vanishes), `1.5²⁰ ≈ 3,300` (explodes). Sigmoid's slope never exceeds `0.25`, ReLU's is 0 or 1.
- He initialisation: 100 inputs → variance `2/100 = 0.02` (std `≈ 0.14`); 1,000 inputs → variance `0.002`. More inputs, smaller weights.

Go deeper: [Week 2, Calculus for Neural Networks](../week-02-mathematical-foundations-for-neural-networks/lesson-03-calculus-for-neural-networks.md) · [Week 5, Backpropagation](../week-05-backpropagation-and-training-dynamics/lesson-02-backpropagation.md) · [Week 5, Gradient Flow and Initialisation](../week-05-backpropagation-and-training-dynamics/lesson-03-gradient-flow-and-initialisation.md) · [Week 5, Vanishing and Exploding Gradients](../week-05-backpropagation-and-training-dynamics/lesson-05-vanishing-and-exploding-gradients.md)

---

### 4. Fix the weights smartly
An **optimiser** is the rule that turns each weight's gradient into a weight update. **Helpers** make any optimiser work better or more safely.

```mermaid
flowchart LR
    G["Gradient<br/>from backprop"] --> O["Optimiser<br/>SGD, momentum, RMSProp, Adam"]
    O --> W["Weight update"]
    H["Helpers<br/>learning rate, mini-batch,<br/>schedule, clipping"] -.-> O
```

#### The optimisers
- **Gradient descent**: step downhill by `slope × step size`. The basic one. It comes in three flavours, depending on how much data you use per step:
    - **Batch**: all the data. Accurate but slow.
    - **SGD** (stochastic): one example. Fast but erratic.
    - **Mini-batch**: a small group, about 32. The default.
- **SGD + momentum**: keep rolling in the same direction, so the **zig-zag** across narrow valleys cancels out.
- **RMSProp**: shrink the step for weights whose gradients are big, grow it for weights whose gradients are small.
- **Adam**: momentum + RMSProp, so each weight gets its own direction and step size. It uses **bias correction** to fix its slow start. Use it as your default. A popular recipe is Adam first, then SGD + momentum to fine-tune.

#### Terrain words
- **Loss landscape**: the hilly field of loss values you are walking over.
- **Local / global minimum**: a valley bottom / the lowest valley of all.
- **Saddle point**: flat but not a valley, like a horse saddle. You can get stuck there.
- **Plateau**: a very flat stretch where progress crawls.
- **Sharp vs flat minimum**: flat valleys tend to work better on new data.
- **Noisy vs smooth convergence**: mini-batches make the loss curve wobble. That is normal, so watch the overall trend.
- **Epoch**: one full pass over all the training data.

#### The helpers
- **Learning rate**: the step size every optimiser uses. Too small is slow, too big overshoots.
- **Batch size**: how many examples per step. Small is noisy but explores well, large is smooth but may settle in sharp minima. 32-256 is typical.
- **Schedules**: big steps early, small steps late. The common types:
    - **Step decay**: keep the step size fixed, then drop it sharply at set points (0.1 → 0.01 → 0.001).
    - **Exponential decay**: shrink it by a fixed factor every epoch, so it falls smoothly.
    - **Cosine annealing**: start high and fall along a smooth curve to nearly zero at the end.
    - **Warm-up**: start very small and rise for the first few steps, then decay. Important for transformers.
- **Gradient clipping**: stops one huge step from wrecking training. By **value** it caps each number, by **norm** it scales the whole gradient down and keeps its direction (more common).

**Formulas**
- Gradient descent: `θ_new = θ_old − η · ∇L` (`η` = learning rate).
- Momentum: `v_t = β·v_{t−1} + (1 − β)·∇L`, then `θ_t = θ_{t−1} − η·v_t` (typical `β = 0.9`).
- RMSProp: `E[g²]_t = β·E[g²]_{t−1} + (1 − β)·g_t²`, then `θ_t = θ_{t−1} − η·g_t / √(E[g²]_t + ε)` (defaults `β = 0.9`, `η = 0.001`, `ε = 10⁻⁸`).
- Adam: `m_t = β₁m_{t−1} + (1 − β₁)g`, `v_t = β₂v_{t−1} + (1 − β₂)g²`, bias correction `m̂ = m_t / (1 − β₁ᵗ)`, `v̂ = v_t / (1 − β₂ᵗ)`, update `θ ← θ − η·m̂ / (√v̂ + ε)`.
- Schedules: step decay `0.1 → 0.01 → 0.001` at set epochs. Exponential decay `η_t = η₀·γᵗ` (standard form; the lesson only names the factor `γ`). Cosine annealing falls along a cosine curve from high to near 0.
- Clip by norm: if `‖g‖ > τ`, use `g × τ / ‖g‖` (same direction). Clip by value: cap each number at `τ`.

**Worked example**
- Gradient descent on `L(θ) = (θ − 3)²` (gradient `2(θ − 3)`), start `θ = 0`:

| Step | `η = 0.1` | `η = 1.1` |
|---|---|---|
| Start | `θ = 0`, gradient −6 | `θ = 0`, gradient −6 |
| After 1 update | `θ = 0.6` (gradient −4.8) | `θ = 6.6` (gradient +7.2) |
| After 2 updates | `θ = 1.08`, creeping to 3 | `θ = −1.32`, overshooting more each time (diverges) |

- Mini-batch updates: 6,400 samples with batch 64 → 100 updates per epoch; batch 32 → 200.
- Momentum on the same `L`, `η = 0.1`, `β = 0.9`, start `v = 0`, `θ = 0`:
    1. `g = −6`, `v = 0.9·0 + 0.1·(−6) = −0.6`, `θ = 0 − 0.1·(−0.6) = 0.06`
    2. `g = 2(0.06 − 3) = −5.88`, `v = 0.9·(−0.6) + 0.1·(−5.88) = −1.128`, `θ = 0.06 + 0.1128 = 0.1728`
    3. `v` keeps growing in size (−0.6 → −1.13 → −1.58) because the gradients agree: it builds speed.
- RMSProp, two weights with steady gradients 100 and 0.01, `η = 0.001`: plain SGD steps are `0.001 × 100 = 0.1` and `0.001 × 0.01 = 0.00001` (very unequal). RMSProp divides each gradient by about its own size, so both steps are about `0.001`.
- Adam, first step (`t = 1`), `g = −6`, `β₁ = 0.9`, `β₂ = 0.999`, `η = 0.001`:
    1. `m = 0.1·(−6) = −0.6`, `v = 0.001·36 = 0.036` (both start too small, because they begin at 0)
    2. Bias correction: `m̂ = −0.6 / 0.1 = −6`, `v̂ = 0.036 / 0.001 = 36`
    3. `θ ← θ − 0.001 · (−6) / (√36) = θ + 0.001`. A step of size about `η`, as intended.
- Schedule values: step decay `0.1` for 30 epochs, then `0.01`, then `0.001`. Exponential with `η₀ = 0.1`, `γ = 0.9`: epoch 1 `0.09`, epoch 2 `0.081`, epoch 10 `≈ 0.035`.
- Clip by norm, `τ = 5`: gradient `(30, 40)` has norm `√(900 + 1600) = 50`, so scale by `5/50` to get `(3, 4)`. Same direction, smaller size. Clip by value, `τ = 5`: `(30, −2)` becomes `(5, −2)`.

Go deeper: [Week 6, Gradient Descent and Momentum](../week-06-optimisation-algorithms/lesson-02-gradient-descent-and-momentum.md) · [Week 6, Adaptive Optimisers](../week-06-optimisation-algorithms/lesson-03-adaptive-optimisers.md) · [Week 6, Learning Rate Scheduling](../week-06-optimisation-algorithms/lesson-04-learning-rate-scheduling.md) · [Week 6, Stability and Convergence](../week-06-optimisation-algorithms/lesson-05-stability-and-convergence.md)

---

### 5. Make it work on new data
Low training loss is not the goal. A network can **memorise** its training data and fail on anything new. The goal is **generalisation**: doing well on data it has **never seen**.

```mermaid
flowchart LR
    A["Train"] --> B["Compare training loss<br/>with validation loss"]
    B --> C{"Both high?"}
    C -->|"yes: UNDERfitting"| D["More capacity or better features"]
    B --> E{"Training low,<br/>validation high?"}
    E -->|"yes: OVERfitting"| F["Regularise"]
```

- **Split the data**: **train** (learn), **validation** (tune, and decide when to stop), **test** (one final honest check). For time-ordered data, split by **time**, never randomly.
- **Underfitting** = too simple (high **bias**). **Overfitting** = too complex, memorises noise (high **variance**). Good models sit in between. You cannot calculate the sweet spot, so you **try configurations** and watch the validation curve.
- **Symptoms of overfitting**: training loss keeps falling while validation loss flattens or **rises**, validation scores jump around, and the model is confident but fragile.
- **The toolkit** (each attacks overfitting differently):
    - **L2**: add a penalty on squared weights, so weights stay small. **L1**: penalise absolute weights, so some become exactly 0 (a simpler model).
    - **Dropout**: randomly switch off neurons **during training only**, so none can be relied on alone.
    - **Batch normalisation**: re-centre and re-scale the values between layers. Mainly for stable, faster training, with a side benefit for generalisation.
    - **Early stopping**: stop when the validation loss stops improving and keep the best checkpoint. Do it always.
    - **Data augmentation**: flip, rotate or otherwise vary examples **without changing the label**.
- **Set-up matters too**: smaller batches add helpful noise, a tiny learning rate lets the model memorise, a huge model overfits.
- **Don't pile everything on**. Diagnose first (underfit or overfit? data problem? too big a model?), then add **one technique at a time** and re-check the validation curve.

**Formulas**
- Regularised loss: `total loss = data loss + λ · (penalty on complexity)`.
- L2 penalty: `λ Σ wᵢ²` (its gradient adds `2λw`, which is why it is called weight decay). L1 penalty: `λ Σ |wᵢ|`.
- Dropout: multiply each neuron's output by a random mask (`1` = keep with probability `p`, `0` = drop). Inverted dropout divides by `p` during training, so inference needs no change.
- Batch norm over a mini-batch of `m` values: `μ = (1/m) Σ xᵢ`, `σ² = (1/m) Σ (xᵢ − μ)²`, `x̂ᵢ = (xᵢ − μ) / √(σ² + ε)`, `yᵢ = γ·x̂ᵢ + β` (`γ`, `β` are learned).
- Error split: `expected error = bias² + variance + irreducible noise`.

**Worked example**
- L1 vs L2: weights `w = (3, −1, 0.5)`, `λ = 0.1`.
    - L2 penalty: `0.1 × (9 + 1 + 0.25) = 1.025`. L1 penalty: `0.1 × (3 + 1 + 0.5) = 0.45`.
    - L2 gradient extra `2λw = (0.6, −0.2, 0.1)`: the big weight is pulled down hardest, but none is forced to exactly 0. L1 keeps pushing small weights all the way to 0.
- Dropout with keep probability `p = 0.8`: outputs `(1, 2, 3, 4)`, random mask `(1, 0, 1, 1)`. Masked: `(1, 0, 3, 4)`. Divide by `0.8`: `(1.25, 0, 3.75, 5)`.
- Batch norm: batch `(1, 3, 5, 7)`.
    1. `μ = 4`, deviations `(−3, −1, 1, 3)`, `σ² = (9 + 1 + 1 + 9)/4 = 5`.
    2. `x̂ = deviation / √5 ≈ (−1.34, −0.45, 0.45, 1.34)` (zero mean, unit variance).
    3. With `γ = 2`, `β = 1`: `y ≈ (−1.68, 0.11, 1.89, 3.68)`.
- Early stopping, patience 3: validation loss by epoch `0.50, 0.42, 0.38, 0.40, 0.41, 0.43`. Best is epoch 3 (`0.38`). Epochs 4, 5, 6 do not beat it, so the patience counter reaches 3 and training stops. Restore the epoch-3 checkpoint.
- Bias-variance, for example `bias² = 0.04`, `variance = 0.09`, `noise = 0.01`: expected error `= 0.14`. A simpler model lowers variance but raises bias, and the other way round.

Go deeper: [Week 7, Generalisation, Underfitting, Overfitting and Bias-Variance](../week-07-regularisation-and-generalisation/lesson-02-generalisation-underfitting-overfitting-and-bias-variance.md) · [Week 7, Regularisation Techniques](../week-07-regularisation-and-generalisation/lesson-03-regularisation-techniques.md) · [Week 7, Practical Strategies for Good Generalisation](../week-07-regularisation-and-generalisation/lesson-04-practical-strategies-for-good-generalisation.md)

---

### 6. Images need a smarter network
A fully connected network treats an image as a flat list of numbers. It ignores which pixels are neighbours and needs **millions of weights**. A **convolutional neural network (CNN)** uses what we know about images: patterns are **local** and **repeat** everywhere.

```mermaid
flowchart LR
    A["Image"] --> B["Conv + ReLU<br/>(slide small filters)"]
    B --> C["Pool<br/>(shrink)"]
    C --> D["Repeat<br/>(edges → shapes → objects)"]
    D --> E["Flatten"]
    E --> F["Fully connected<br/>layers"]
    F --> G["Prediction"]
```

- **Filter (kernel)**: a tiny grid of learnable weights, like a pattern detector. It **slides** over the image; at each spot it multiplies and adds to say "how much does this patch look like my pattern?".
- **Weight sharing**: the **same** filter is used at every position, so the pattern is found **wherever** it is, with far fewer parameters.
- **Feature map**: the grid of responses from one filter. **One filter = one feature map.** A layer has many filters, so its output **depth = number of filters**.
- **Stride** (how far the filter jumps) and **padding** (zeros around the border) control the **output size**. **Pooling** (keep the max or average of a small region) shrinks the map and ignores tiny shifts.
- Going deeper, the picture gets **smaller but richer**: early layers see edges, middle layers textures, deep layers object parts.
- **Flatten**, then ordinary fully connected layers make the final decision. Filters are learned by the same **backprop + optimiser** loop as any other weight.
- **Famous models**: **LeNet** (CNNs work) → **AlexNet** (they scale, with ReLU, GPUs and dropout) → **VGG** (depth helps) → **ResNet** (skip connections make very deep networks trainable) → **MobileNet / EfficientNet** (small and efficient).

**Formulas**
- Convolution at one spot: multiply the filter and the matching patch cell by cell, then add (a dot product).
- Output size: `output = floor((n + 2p − f) / s) + 1` (`n` = input size, `f` = filter size, `p` = padding, `s` = stride). "Same" padding for odd `f` and stride 1: `p = (f − 1) / 2`.
- Conv layer parameters: `(f × f × input channels + 1) × number of filters` (the `+1` is each filter's bias).
- Max pooling keeps the largest value of a region, average pooling the mean. Neither has parameters.
- Flatten: `H × W × C` feature maps become a vector of length `H·W·C`.

**Worked example**
- One spot: patch `[[1,2,1],[0,1,0],[2,1,2]]`, filter `[[1,0,−1],[1,0,−1],[1,0,−1]]`: `(1 + 0 − 1) + (0 + 0 + 0) + (2 + 0 − 2) = 0`. A low value means a weak match (this filter is a vertical-edge detector).
- Sliding the same filter over a 4 × 4 image (stride 1) gives 4 positions and a 2 × 2 output:

```
Image            Output (2 × 2)
1 2 1 1          0 2
0 1 0 0          0 1
2 1 2 1
1 1 1 1
```

- Output size from the formula:

| `n` | `f` | `p` | `s` | Output |
|---|---|---|---|---|
| 7 | 3 | 0 | 1 | `(7 − 3)/1 + 1 = 5` |
| 7 | 3 | 0 | 2 | `(7 − 3)/2 + 1 = 3` |
| 8 | 3 | 1 | 1 | `(8 + 2 − 3)/1 + 1 = 8` (same size) |

- Pooling: a 2 × 2 region `(1, 3, 2, 4)` gives max `= 4`, average `= 2.5`. A 2 × 2 pool with stride 2 halves height and width, depth unchanged.
- Parameters: a 224 × 224 × 3 image has `150,528` inputs, so one fully connected layer of 1,000 neurons needs about `150 million` weights. A conv layer of 64 filters of 3 × 3 on 3 channels needs only `3·3·3·64 + 64 = 1,792`. That is weight sharing.
- Shape walk-through (28 × 28 grey image, 10 classes): conv 3×3, 16 filters, padding 1 → `28×28×16` → pool → `14×14×16` → conv 3×3, 32 filters, padding 1 → `14×14×32` → pool → `7×7×32` → flatten `7·7·32 = 1,568` → dense 64 → 10 softmax. Size falls, depth rises.

Go deeper: [Week 8, Introduction to CNNs](../week-08-convolutional-neural-networks/lesson-01-introduction-to-convolutional-neural-networks.md) · [Week 8, The Convolution Operation](../week-08-convolutional-neural-networks/lesson-02-the-convolution-operation.md) · [Week 8, Filters, Stride, Padding and Pooling](../week-08-convolutional-neural-networks/lesson-03-filters-stride-padding-and-pooling.md) · [Week 8, Building a CNN](../week-08-convolutional-neural-networks/lesson-04-building-a-cnn.md) · [Week 8, CNN Architectures](../week-08-convolutional-neural-networks/lesson-05-cnn-architectures.md)

---

### 7. When order matters: sequences
Text, speech and time series only make sense **in order** ("dog bites man" is not "man bites dog"). A feed-forward network sees all inputs at once, with **no memory**, so it cannot use order. **Sequence models** read **one step at a time** and carry a **memory** forward.

```mermaid
flowchart LR
    A["RNN<br/>hidden state as memory"] --> B["LSTM / GRU<br/>gates decide what to keep"]
    B --> C["Attention<br/>look back where it matters"]
    C --> D["Transformer<br/>attention only, in parallel"]
```

- **RNN**: at each step, mix the **new input** with the **previous hidden state** (the memory), using the **same weights every step**. Training sends gradients **back through time**.
- **Problem**: gradients **shrink** over many steps, so a plain RNN **forgets the early part** of a long sequence.
- **LSTM**: adds a **cell state** (long-term memory) and **gates**: **forget** (what to drop), **input** (what to add), **output** (what to show). **GRU**: a lighter version with **two gates** and one state. Start with a GRU, move to an LSTM if you need more.
- **Still limited**: steps must run **one after another** (slow), and the whole past is squeezed into **one fixed-size state**.
- **Attention**: instead of remembering everything, the model **looks at all the words and weights the relevant ones**. A **transformer** uses attention **only**, reads the whole sequence **in parallel**, and powers modern generative AI.

**Formulas**
- RNN (same weights every step): `hₜ = f(xₜ, hₜ₋₁)`, usually `hₜ = tanh(Wₓ·xₜ + W_h·hₜ₋₁ + b)`, output `yₜ = W_y·hₜ + c`.
- LSTM (`σ` = sigmoid, `⊙` = element-wise product): forget `f = σ(W_f[hₜ₋₁, xₜ] + b_f)`, input `i = σ(W_i[hₜ₋₁, xₜ] + b_i)`, output `o = σ(W_o[hₜ₋₁, xₜ] + b_o)`, candidate `c̃ = tanh(W_c[hₜ₋₁, xₜ] + b_c)`.
    - Memory: `Cₜ = f ⊙ Cₜ₋₁ + i ⊙ c̃`. Output state: `Hₜ = o ⊙ tanh(Cₜ)`.
- GRU: `z = σ(W_z[hₜ₋₁, xₜ])`, `r = σ(W_r[hₜ₋₁, xₜ])`, `h̃ = tanh(W[r ⊙ hₜ₋₁, xₜ])`, `hₜ = (1 − z) ⊙ hₜ₋₁ + z ⊙ h̃`.

**Worked example**
- RNN step with single numbers: `Wₓ = 0.5`, `W_h = 0.8`, `b = 0`, input `xₜ = 1`, previous memory `hₜ₋₁ = 0.5`: `hₜ = tanh(0.5·1 + 0.8·0.5) = tanh(0.9) ≈ 0.72`.
- Why a plain RNN forgets: gradients are multiplied once per step. At `0.5` per step over 20 steps, `0.5²⁰ ≈ 10⁻⁶`, so the early words get almost no learning signal.
- LSTM cell with single numbers: `Cₜ₋₁ = 2`, forget `f = 0.5`, input `i = 0.8`, candidate `c̃ = 0.5`, output `o = 0.9`.
    1. `Cₜ = 0.5·2 + 0.8·0.5 = 1 + 0.4 = 1.4` (keep half the old memory, add a bit of new).
    2. `Hₜ = 0.9 · tanh(1.4) = 0.9 × 0.885 ≈ 0.80`.
    3. The update is additive (`+`), which is why gradients survive across many steps.
- GRU with single numbers: `hₜ₋₁ = 1`, candidate `h̃ = −1`, update gate `z = 0.25`: `hₜ = 0.75·1 + 0.25·(−1) = 0.5`. A small `z` mostly keeps the old state.
- Reading "The movie was not good": the hidden state must carry "not" from step 4 to step 5, so "good" is read as negative. Gates are what keep it.
- A GRU has about a quarter fewer parameters than an LSTM of the same size (3 weight sets instead of 4).

Go deeper: [Week 9, Sequence Models and Why Feed-Forward Fails](../week-09-sequence-models/lesson-02-sequence-models-and-why-feedforward-networks-fail.md) · [Week 9, Recurrent Neural Networks](../week-09-sequence-models/lesson-03-recurrent-neural-networks.md) · [Week 9, LSTM and GRU](../week-09-sequence-models/lesson-04-lstm-and-gru.md) · [Week 9, Attention and Transformers](../week-09-sequence-models/lesson-05-attention-and-transformers.md)

---

### 8. Is it any good? Evaluating honestly
Training is not the finish line. **Accuracy alone can fool you**, so we check four things.

```mermaid
flowchart LR
    A["Correct?<br/>precision, recall, F1"] --> B["Confident honestly?<br/>calibration"] --> C["Stable?<br/>robustness"] --> D["Unsure when it should be?<br/>uncertainty"]
```

- Draw the **confusion matrix** and read every metric off it. Metrics change with the **threshold**.
- Watch **training vs validation loss**: when validation loss turns up, the model is overfitting (accuracy often hides it). **Flat minima** generalise better than **sharp** ones.
- **Calibration**: "80% sure" should be right about 80% of the time. A reliability curve and **ECE** measure it, **temperature scaling** can fix it.
- **Robustness**: add small noise to test inputs. A **gradual** decline is healthy, a **sharp collapse** is not. **Entropy** of the softmax shows how unsure it is.

**Formulas**
- From the confusion matrix (TP, FP, FN, TN): `accuracy = (TP + TN) / total`, `precision = TP / (TP + FP)`, `recall = TP / (TP + FN)`, `F1 = 2 · precision · recall / (precision + recall)` (the harmonic mean).
- ECE: the average gap between confidence and accuracy over the bins, weighted by how many predictions fall in each bin: `ECE = Σ (nᵦ / N) · |accuracyᵦ − confidenceᵦ|`.
- Temperature scaling: divide the logits by `T`, then apply sigmoid / softmax. `T > 1` softens overconfident outputs and never changes which class wins.
- Entropy of the probabilities: `H = −Σ pᵢ log pᵢ` (standard form; the lesson describes it in words). Low = confident, high = unsure.

**Worked example**
- Fraud detection, 1,000 predictions: `TP = 60`, `FN = 20`, `FP = 40`, `TN = 880`.

| Metric | Calculation | Result |
|---|---|---|
| Accuracy | `(60 + 880) / 1000` | 94% |
| Precision | `60 / (60 + 40)` | 60% |
| Recall | `60 / (60 + 20)` | 75% |
| F1 | `2 × 0.6 × 0.75 / (0.6 + 0.75)` | 0.67 |

- Accuracy looks great (94%) while precision is only 60%. That is why we read all of them. Move the threshold and the whole matrix changes.
- ECE with two bins, 100 predictions: bin A has 60 predictions, confidence `0.9`, accuracy `0.85` (gap `0.05`); bin B has 40 predictions, confidence `0.7`, accuracy `0.6` (gap `0.10`). `ECE = 0.6·0.05 + 0.4·0.10 =` **0.07**. In both bins confidence is above accuracy, so the model is overconfident.
- Temperature scaling, logits `(2, 1, 0.1)`:
    - `T = 1`: probabilities `≈ (0.66, 0.24, 0.10)`.
    - `T = 2`: logits become `(1, 0.5, 0.05)`, probabilities `≈ (0.50, 0.30, 0.19)`. Less confident, same winner (class 1), so accuracy is unchanged.
    - The lesson's demo: `T = 2` cut ECE from about 4.5% to about 2% with accuracy still about 95%.
- Entropy (natural log): `(0.9, 0.05, 0.05)` gives `≈ 0.39` (confident). `(1/3, 1/3, 1/3)` gives `log 3 ≈ 1.10` (as unsure as possible with 3 classes).

Go deeper: [Week 10, Classification Metrics](../week-10-model-evaluation-and-performance-metrics/lesson-02-why-evaluation-matters-and-classification-metrics.md) · [Week 10, Loss Surfaces and Overfitting](../week-10-model-evaluation-and-performance-metrics/lesson-03-loss-surfaces-minima-and-overfitting.md) · [Week 10, Calibration](../week-10-model-evaluation-and-performance-metrics/lesson-04-calibration.md) · [Week 10, Robustness and Uncertainty](../week-10-model-evaluation-and-performance-metrics/lesson-05-robustness-and-uncertainty.md)

---

### 9. Why isn't it learning? Diagnosing the inside
When training goes wrong, look **inside**, in this order.

| Check | Healthy | Warning sign |
|---|---|---|
| **Gradients** | every layer gets some | early layers near 0 (vanishing), huge spikes (exploding) |
| **Activations** | spread out, ~40-60% zeros for ReLU | most ReLUs dead, sigmoid/tanh piled at the limits |
| **Weights** | similar across layers, smooth norm growth | flat norm (frozen layer), rapid growth (unstable) |

- Most problems are found in the first two checks, and the **learning rate is the first suspect**. Then initialisation, normalisation, gradient clipping.
- **TensorBoard** shows these signals live, and **experiment tracking** keeps a record of every run.

**Formulas**
- Update rule to keep in mind: `w_new = w_old − η · ∂L/∂w`. If a layer's gradient is tiny, its weights barely change, so that layer is not learning.
- Dead-ReLU fraction: `zeros / total activations` in a layer.

**Worked example**
- Vanishing gradient: layers multiply the gradient. At `0.5` per layer over 10 layers, early layers get `0.5¹⁰ ≈ 0.001` of the signal. With `η = 0.01`, a gradient of `10⁻¹²` moves a weight by `10⁻¹⁴`: that layer is frozen.
- Activations, a ReLU layer of 100 neurons: 52 outputs are 0, so 52% zeros, which is healthy (40-60%). After a too-high learning rate, 75 zeros means 75% zeros, a warning (above about 60-65%): most neurons are dead.
- Rule of thumb for the order of checks: gradients first, then activations, then weights. Learning rate is the first suspect (lesson demo: `lr = 10` gave a loss that jumped up and flattened; `lr = 0.01` trained normally and dead ReLUs fell back to about 50-55%).

Go deeper: [Week 11, Gradient Flow](../week-11-model-diagnostics-and-debugging/lesson-02-gradient-flow-diagnostics.md) · [Week 11, Activations](../week-11-model-diagnostics-and-debugging/lesson-03-activation-diagnostics.md) · [Week 11, Parameters](../week-11-model-diagnostics-and-debugging/lesson-04-parameter-diagnostics.md) · [Week 11, Debugging Workflow](../week-11-model-diagnostics-and-debugging/lesson-05-debugging-workflow-and-tools.md)

---

### 10. Tuning the knobs, and making it repeatable
Only a few **hyperparameters** matter: **learning rate** (first!), **batch size**, **model size** and **regularisation**. They interact.

- **Learning rate**: too small is slow, too big diverges. **Batch size**: small is noisy, large is smooth.
- Don't tune by hand: **grid search** (every combination, wasteful), **random search** (a good default), **Bayesian optimisation** (learns from past trials: Optuna, Hyperopt).
- Tune on the **validation** set, use **early stopping**, save the **best checkpoint**, and touch the **test set once**.
- **Reproducibility**: fix **seeds** and **splits**, log the settings. Start with a **simple baseline**.

**Formulas**
- Number of grid-search runs `=` product of the options per hyperparameter.
- Updates per epoch `= number of samples / batch size` (the weights update once per batch).

**Worked example**
- Why not tune by hand: 4 hyperparameters with 10 options each `= 10⁴ = 10,000` experiments.
- Grid search: 3 learning rates × 3 batch sizes `= 9` runs. Random search with the same 9 trials covered learning rates that were not on the grid.
- Batch size and updates: 6,400 samples, batch 64 → 100 updates per epoch. Halve the batch to 32 → 200 updates.
- Learning-rate sweep from the lessons: `0.0001` very slow, `0.01` smooth and converges, `0.1` oscillates, `1` diverges.
- Lesson demo result: 10 random trials, best validation accuracy 95.5% at `lr = 0.001`, batch 32. Pick the best **validation** score and touch the test set once.

Go deeper: [Week 12, Learning Rate and Batch Size](../week-12-hyperparameter-tuning-and-experiment-control/lesson-02-learning-rate-and-batch-size.md) · [Week 12, Automated Search](../week-12-hyperparameter-tuning-and-experiment-control/lesson-03-automated-hyperparameter-search.md) · [Week 12, Reproducibility and Workflow](../week-12-hyperparameter-tuning-and-experiment-control/lesson-05-reproducibility-and-experimentation-workflow.md)

---

### 11. Can we trust it? Explanations, fairness and what's next
A black-box model needs a reason, and it must treat groups fairly.

- **Interpretable** models are understandable by design (linear model, small tree). **Explainable** means adding **post-hoc** tools to a complex model.
- Tools: **saliency maps** and **Grad-CAM** (where the model looked), **LIME** and **SHAP** (which features pushed this prediction). They show **influence, not cause**.
- **Bias** comes mostly from data. **Accuracy is not fairness**: compare results **per group** (demographic parity, equal opportunity, equalised odds) and mitigate in the data, training or decisions.
- Looking ahead: **transformers**, **diffusion models**, and a push for **efficiency, multimodality and responsibility**.

**Formulas**
- Demographic parity: the positive-outcome rate is similar across groups, `P(approved | group A) ≈ P(approved | group B)`.
- Equal opportunity: equal true-positive rate across groups, `TP / (TP + FN)` for each group.
- Equalised odds: equal true-positive rate and equal false-positive rate across groups.

**Worked example**
- A 90%-accurate loan model approves 80% of group A but only 50% of group B. The demographic-parity gap is `80% − 50% = 30` percentage points (ratio `50/80 = 0.625`). Accuracy alone hides this, so compute metrics **per group**.
- Equal opportunity (illustrative numbers): of 50 truly deserving applicants in each group, the model approves 40 in group A and 25 in group B. True-positive rate `40/50 = 0.80` vs `25/50 = 0.50`. A gap of 0.30, so equal opportunity fails.
- The metrics can conflict when the groups have different base rates, so fairness always involves a trade-off and a judgement call.

Go deeper: [Week 13, Explainability Methods](../week-13-explainability-responsible-ai-and-future-trends/lesson-03-explainability-methods.md) · [Week 13, Bias and Fairness](../week-13-explainability-responsible-ai-and-future-trends/lesson-04-bias-fairness-and-responsible-ai.md) · [Week 13, Emerging Trends](../week-13-explainability-responsible-ai-and-future-trends/lesson-05-emerging-trends-in-deep-learning.md)

---

### Glossary
| Word | Plain meaning |
|---|---|
| Feature engineering | A human choosing what to measure from raw data (classical ML needs it, ANNs learn it) |
| Weight | How much an input matters |
| Layer | A group of neurons that pass answers forward together |
| Activation | The bend between layers |
| Loss | One number for "how wrong" |
| Gradient | The slope; which way is downhill |
| Backpropagation | Working backwards to give every weight its gradient |
| Learning rate | How big each step is |
| Optimiser | The rule for taking the step (SGD, momentum, Adam) |
| Bias | A baseline nudge added to the weighted sum |
| Forward pass | Sending data through the layers to get a prediction |
| Derivative | The slope for one input |
| Chain rule | Multiply the slopes along the path to get a weight's blame |
| Initialisation | How the weights are set before training (Xavier, He) |
| Epoch | One full pass over the training data |
| Minimum / saddle / plateau | Valley bottom / flat but not a valley / very flat stretch |
| Generalisation | Doing well on data the model has never seen |
| Training / generalisation error | Error on the data it learned from / on unseen data |
| Underfitting / overfitting | Too simple to learn the pattern / so flexible it memorises noise |
| Model capacity | How expressive the network is (its depth and width) |
| Bias / variance | Error from over-simple assumptions / from being too sensitive to the training data |
| Validation / test set | Data for tuning and deciding when to stop / for one final check |
| Regularisation | Constraining learning so the model prefers simpler solutions |
| λ (lambda) | How strongly the penalty counts against fitting the data |
| L2 (weight decay) / L1 | Penalty on squared weights (shrinks them) / on absolute weights (zeroes some) |
| Sparsity | Many weights being exactly 0 |
| Dropout | Randomly switching off neurons during training |
| Co-adaptation | Neurons depending on each other instead of learning independently useful features |
| Batch normalisation | Re-centring and re-scaling a layer's inputs per mini-batch |
| Early stopping / patience | Stopping when validation stops improving / how many epochs to wait first |
| Checkpoint | A saved copy of the model's weights during training |
| Data augmentation | Creating label-preserving variations of training examples |
| CNN | Convolutional neural network: a network that slides small shared filters over an image |
| Filter / kernel | A small grid of learnable weights that detects one pattern |
| Convolution | Sliding a filter over the input, multiplying and adding at each position |
| Feature map | The grid of responses from one filter (where its pattern appears) |
| Channel | One layer of depth in an image or feature map (RGB has 3) |
| Weight sharing | Reusing the same filter at every position |
| Stride | How many pixels the filter moves each step |
| Padding | Extra border pixels (usually zeros) around the input |
| Pooling | Summarising a small region by its max or average |
| Flatten | Reshaping feature maps into one long vector |
| Residual (skip) connection | Adding a layer's input to its output so deep networks train easily |
| Sequence model | A network that reads data in order, one step at a time, and keeps a memory |
| RNN | Recurrent neural network: reuses one cell each step, passing a hidden state forward |
| Hidden state | The network's running memory of the sequence so far |
| Unrolling | Drawing an RNN as one copy of the cell per time step (same weights) |
| BPTT | Backpropagation through time: gradients flow from later steps to earlier ones |
| LSTM | RNN with a cell state and forget, input and output gates for long-term memory |
| GRU | A lighter gated RNN with an update and a reset gate |
| Gate | A learned 0-to-1 switch controlling how much information passes |
| Attention | Weighting every part of the sequence by how relevant it is right now |
| Transformer | A model built only on attention, processing the whole sequence in parallel |
| Confusion matrix | A 2x2 table of right and wrong predictions for each class |
| Precision / recall / F1 | How often "positive" is right / how many real positives were caught / their balance |
| Flat / sharp minimum | A wide, forgiving valley / a narrow pit in the loss surface |
| Calibration | Whether stated confidence matches how often the model is right |
| ECE | Expected calibration error: the average gap between confidence and accuracy |
| Temperature scaling | Softening the logits to fix overconfidence without changing accuracy |
| Perturbation / sensitivity curve | A small input change / accuracy plotted against noise strength |
| Entropy | How spread out the probabilities are (high = unsure) |
| Vanishing / exploding gradients | Gradients shrinking to nothing / blowing up as they go backwards |
| Dead ReLU / saturation | A neuron stuck outputting 0 / sigmoid or tanh stuck at its limits |
| Weight norm | One number summarising the size of a layer's weights |
| TensorBoard | A live dashboard for loss, gradients and weights during training |
| Hyperparameter | A setting you choose before training (learning rate, batch size) |
| Batch size | How many samples are used for one gradient update |
| Grid / random / Bayesian search | Try all combinations / random ones / use past results to choose the next |
| Seed / reproducibility | A fixed starting point for randomness / getting the same result on a rerun |
| Interpretability / explainability | Understandable by design / explained after training |
| Saliency map / Grad-CAM | Heat map of input pixels / of image regions that drove the answer |
| LIME / SHAP | Local surrogate model / game-theory credit for each feature's push |
| Fairness metric | A per-group measure such as demographic parity or equal opportunity |
| Transformer / diffusion model | Attention-only sequence model / generator that denoises step by step |
