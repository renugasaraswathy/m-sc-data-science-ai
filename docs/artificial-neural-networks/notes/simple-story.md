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

Go deeper: [Week 1, Components and Feed-forward Networks](../week-01-introduction-to-neural-networks/lesson-03-components-and-feed-forward-networks.md) · [Week 3, The Perceptron](../week-03-perceptron-and-logistic-neuron/lesson-02-the-perceptron.md) · [Week 3, Linear Separability and XOR](../week-03-perceptron-and-logistic-neuron/lesson-03-linear-separability-and-xor.md) · [Week 3, The Logistic Neuron](../week-03-perceptron-and-logistic-neuron/lesson-04-logistic-neuron.md) · [Week 4, The Multilayer Perceptron](../week-04-multilayer-perceptrons-and-activation-functions/lesson-02-multilayer-perceptron.md) · [Week 4, Activation Functions](../week-04-multilayer-perceptrons-and-activation-functions/lesson-03-activation-functions.md)

---

### 2. Measure how wrong it is
- The first guesses are bad, because the weights start random.
- The **loss** is one number for "how wrong". Lower is better.
- Common losses: **MSE** for predicting numbers (prices), **cross-entropy** for choosing categories.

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

Go deeper: [Week 9, Sequence Models and Why Feed-Forward Fails](../week-09-sequence-models/lesson-02-sequence-models-and-why-feedforward-networks-fail.md) · [Week 9, Recurrent Neural Networks](../week-09-sequence-models/lesson-03-recurrent-neural-networks.md) · [Week 9, LSTM and GRU](../week-09-sequence-models/lesson-04-lstm-and-gru.md) · [Week 9, Attention and Transformers](../week-09-sequence-models/lesson-05-attention-and-transformers.md)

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
