# MNIST Hyperparameter Tuning Project Assignment Instructions

## Introduction

This Project Assignment tutorial guides you through systematically tuning hyperparameters for deep learning models on the MNIST dataset. You'll learn which parameters to adjust, what values to try, and how to track your results.

---

## Understanding Hyperparameters

Hyperparameters are settings you choose **before** training that control how your model learns. Unlike model weights (which are learned during training), hyperparameters must be set manually.

### Why Hyperparameter Tuning Matters

- **Better Performance**: The right hyperparameters can improve accuracy by 5-10%
- **Faster Training**: Optimal settings reduce training time
- **Avoiding Overfitting**: Proper regularization prevents memorization
- **Understanding Trade-offs**: Learn what works and why

---

## Hyperparameters in This Project Tutorial

### 1. **Architecture Parameters**

#### `num_conv_layers` (Number of Convolutional Layers)
- **What it does**: Controls depth of feature extraction
- **Values to try**: 1 or 2
- **Guidelines**:
  - More layers = more complex features but slower training
  - MNIST is simple, so 1-2 layers is usually sufficient
  - **Start with**: 2

#### `conv_channels` (Convolutional Channel Sizes)
- **What it does**: Number of filters in each conv layer
- **Values to try**: 
  - `[16, 32]` - Lightweight
  - `[32, 64]` - Balanced (recommended start)
  - `[64, 128]` - Heavy (more parameters)
- **Guidelines**:
  - More channels = more capacity but slower training
  - Typically increase channels in deeper layers
  - **Start with**: `[32, 64]`

#### `kernel_size` (Convolutional Kernel Size)
- **What it does**: Size of the sliding window for feature detection
- **Values to try**: 3 or 5
- **Guidelines**:
  - 3×3: Captures fine details, faster
  - 5×5: Captures larger patterns, slower
  - For MNIST's 28×28 images, 3×3 is usually best
  - **Start with**: 3

#### `hidden_sizes` (Fully Connected Layer Sizes)
- **What it does**: Size of hidden layers in the classification network
- **Values to try**:
  - `[64]` - Single small layer
  - `[128]` - Single medium layer (recommended start)
  - `[256]` - Single large layer
  - `[128, 64]` - Two layers
- **Guidelines**:
  - More neurons = more capacity but risk of overfitting
  - Multiple layers can learn hierarchical features
  - **Start with**: `[128]`

---

### 2. **Regularization Parameters**

#### `cnn_dropout` (CNN Dropout Rate)
- **What it does**: Randomly drops connections in CNN to prevent overfitting
- **Values to try**: 0.0, 0.25, 0.5
- **Guidelines**:
  - 0.0: No dropout (may overfit)
  - 0.25: Light regularization
  - 0.5: Strong regularization
  - If training accuracy >> validation accuracy, increase dropout
  - **Start with**: 0.25

#### `dnn_dropout` (DNN Dropout Rate)
- **What it does**: Randomly drops connections in fully connected layers
- **Values to try**: 0.0, 0.3, 0.5
- **Guidelines**:
  - Fully connected layers tend to overfit more
  - Usually set higher than CNN dropout
  - If validation accuracy plateaus early, try reducing
  - **Start with**: 0.5

---

### 3. **Training Parameters**

#### `batch_size` (Batch Size)
- **What it does**: Number of samples processed before updating weights
- **Values to try**: 64, 128, 256
- **Guidelines**:
  - Smaller batches: Noisier gradients, better generalization, slower
  - Larger batches: Smoother gradients, faster training, may generalize worse
  - For Colab, 128 or 256 works well
  - **Start with**: 128

#### `learning_rate` (Learning Rate)
- **What it does**: How big each weight update step is
- **Values to try**: 0.0001, 0.001, 0.01
- **Guidelines**:
  - Too low: Slow learning, may not converge
  - Too high: Unstable training, may diverge
  - If loss oscillates, reduce learning rate
  - If loss barely decreases, increase learning rate
  - **Start with**: 0.001

#### `optimizer` (Optimization Algorithm)
- **What it does**: Algorithm for updating weights
- **Values to try**: 'Adam' or 'SGD'
- **Guidelines**:
  - **Adam**: Adaptive learning rates, usually converges faster
  - **SGD**: Classic method, can achieve better final accuracy with proper tuning
  - Adam is recommended for beginners
  - **Start with**: 'Adam'

#### `epochs` (Number of Training Epochs)
- **What it does**: How many complete passes through the training data
- **Values to try**: 5, 10, 15
- **Guidelines**:
  - Watch for overfitting: if validation accuracy decreases while training accuracy increases
  - For MNIST, 10 epochs is usually sufficient
  - More epochs ≠ better results (due to overfitting)
  - **Start with**: 10

---

## Suggested Experimental Strategy

### Phase 1: Baseline (1 experiment)
**Goal**: Establish a reference point

```python
BASELINE = {
    'num_conv_layers': 2,
    'conv_channels': [32, 64],
    'kernel_size': 3,
    'cnn_dropout': 0.25,
    'hidden_sizes': [128],
    'dnn_dropout': 0.5,
    'batch_size': 128,
    'learning_rate': 0.001,
    'optimizer': 'Adam',
    'epochs': 10
}
```

**Expected Result**: 98-99% validation accuracy

---

### Phase 2: Architecture Experiments (3-4 experiments)
**Goal**: Find the best model structure

Try one change at a time from baseline:

**Experiment 2.1: Lighter Model**
- `conv_channels`: [16, 32]
- `hidden_sizes`: [64]
- *Question*: Does a smaller model work just as well?

**Experiment 2.2: Heavier Model**
- `conv_channels`: [64, 128]
- `hidden_sizes`: [256]
- *Question*: Does more capacity improve accuracy?

**Experiment 2.3: Single Conv Layer**
- `num_conv_layers`: 1
- `conv_channels`: [32]
- *Question*: Is one layer enough for MNIST?

**Experiment 2.4: Deeper DNN**
- `hidden_sizes`: [128, 64]
- *Question*: Do multiple FC layers help?

---

### Phase 3: Regularization Experiments (2-3 experiments)
**Goal**: Combat overfitting (if train >> validation accuracy)

**Experiment 3.1: No Dropout**
- `cnn_dropout`: 0.0
- `dnn_dropout`: 0.0
- *Question*: How much does dropout help?

**Experiment 3.2: Heavy Dropout**
- `cnn_dropout`: 0.5
- `dnn_dropout`: 0.5
- *Question*: Can we prevent overfitting better?

**Experiment 3.3: Balanced Dropout**
- `cnn_dropout`: 0.3
- `dnn_dropout`: 0.4
- *Question*: What's the sweet spot?

---

### Phase 4: Training Experiments (2-3 experiments)
**Goal**: Optimize the learning process

**Experiment 4.1: Lower Learning Rate**
- `learning_rate`: 0.0001
- *Question*: Does slower learning improve final accuracy?

**Experiment 4.2: Higher Learning Rate**
- `learning_rate`: 0.01
- *Question*: Can we train faster without sacrificing accuracy?

**Experiment 4.3: SGD Optimizer**
- `optimizer`: 'SGD'
- `learning_rate`: 0.01  (SGD typically needs higher LR)
- *Question*: Does SGD outperform Adam?

**Experiment 4.4: Batch Size**
- `batch_size`: 256
- *Question*: Does larger batch size help?

---

### Phase 5: Best Combination (1-2 experiments)
**Goal**: Combine the best findings

Take the best settings from Phases 2-4 and combine them for a final optimized model.

---

## Results Tracking Table

Use this table to record your experiments. Copy and paste into a spreadsheet or markdown file.

```
| Exp# | Name           | Conv Layers | Channels  | Kernel | Hidden  | CNN Drop | DNN Drop | Batch | LR    | Opt  | Epochs | Train Acc | Val Acc | Test Acc | Notes |
|------|----------------|-------------|-----------|--------|---------|----------|----------|-------|-------|------|--------|-----------|---------|----------|-------|
| 1    | Baseline       | 2           | [32,64]   | 3      | [128]   | 0.25     | 0.5      | 128   | 0.001 | Adam | 10     |           |         |          |       |
| 2    | Light Model    | 2           | [16,32]   | 3      | [64]    | 0.25     | 0.5      | 128   | 0.001 | Adam | 10     |           |         |          |       |
| 3    | Heavy Model    | 2           | [64,128]  | 3      | [256]   | 0.25     | 0.5      | 128   | 0.001 | Adam | 10     |           |         |          |       |
| 4    | Single Conv    | 1           | [32]      | 3      | [128]   | 0.25     | 0.5      | 128   | 0.001 | Adam | 10     |           |         |          |       |
| 5    | Deep DNN       | 2           | [32,64]   | 3      | [128,64]| 0.25     | 0.5      | 128   | 0.001 | Adam | 10     |           |         |          |       |
| 6    | No Dropout     | 2           | [32,64]   | 3      | [128]   | 0.0      | 0.0      | 128   | 0.001 | Adam | 10     |           |         |          |       |
| 7    | Heavy Dropout  | 2           | [32,64]   | 3      | [128]   | 0.5      | 0.5      | 128   | 0.001 | Adam | 10     |           |         |          |       |
| 8    | Low LR         | 2           | [32,64]   | 3      | [128]   | 0.25     | 0.5      | 128   | 0.0001| Adam | 10     |           |         |          |       |
| 9    | High LR        | 2           | [32,64]   | 3      | [128]   | 0.25     | 0.5      | 128   | 0.01  | Adam | 10     |           |         |          |       |
| 10   | SGD            | 2           | [32,64]   | 3      | [128]   | 0.25     | 0.5      | 128   | 0.01  | SGD  | 10     |           |         |          |       |
| 11   | Best Combined  |             |           |        |         |          |          |       |       |      |        |           |         |          |       |
```

### How to Fill the Table

1. **Before training**: Fill in all hyperparameter columns
2. **After training**: Record final training and validation accuracy from the last epoch
3. **After testing**: Record test accuracy
4. **Notes column**: Document observations:
   - "Overfitting detected at epoch 7"
   - "Training unstable, loss oscillating"
   - "Very slow convergence"
   - "Best model so far!"

---

## Interpreting Your Results

### Signs of Overfitting
- Training accuracy >> Validation accuracy (gap > 3-5%)
- Validation accuracy decreases while training accuracy increases
- **Solutions**: Increase dropout, reduce model size, use fewer epochs

### Signs of Underfitting
- Both training and validation accuracy are low (< 95%)
- Loss decreases very slowly
- **Solutions**: Increase model size, decrease dropout, train longer

### Signs of Good Training
- Training and validation accuracy close together (< 2% gap)
- Smooth loss curves without oscillation
- Validation accuracy > 98%
- Test accuracy close to validation accuracy

### Learning Rate Issues
- **Too high**: Loss oscillates or increases, training unstable
- **Too low**: Loss decreases very slowly, may not converge in time
- **Just right**: Steady decrease in loss, converges smoothly

---

## Tips for Success

### General Guidelines
1. **Change one thing at a time**: This helps you understand what works
2. **Start simple**: Begin with baseline, then experiment
3. **Watch the curves**: Training plots tell you a lot about what's happening
4. **Be patient**: Some experiments may take 3-5 minutes in Colab
5. **Document everything**: Write notes about each experiment

### Time Management
- Each experiment takes ~2-5 minutes in Colab
- Plan for 10-12 experiments total
- You can run them sequentially or in batches

### Common Mistakes to Avoid
- ❌ Changing too many parameters at once
- ❌ Not recording results immediately
- ❌ Judging only by training accuracy (validation is more important!)
- ❌ Stopping experiments too early
- ❌ Not visualizing the training curves

---

## Expected Outcomes

### Typical Accuracy Ranges
- **Baseline model**: 98-99% test accuracy
- **Under-regularized**: 97-98% test (overfitting hurts)
- **Over-regularized**: 96-97% test (model can't learn enough)
- **Well-tuned model**: 99-99.5% test accuracy

### What You'll Learn
1. **Architecture impact**: How model size affects performance
2. **Regularization trade-offs**: Balancing underfitting vs overfitting
3. **Optimization dynamics**: How learning rate and optimizer choice matter
4. **Systematic experimentation**: How to approach ML problems methodically

---

## Advanced Experiments (Optional)

If you finish early or want more challenge:

### Experiment A: Learning Rate Scheduling
- Start with higher learning rate, decrease over time
- Modify optimizer to use: `scheduler = optim.lr_scheduler.StepLR(optimizer, step_size=3, gamma=0.5)`

### Experiment B: Data Augmentation
- Add random rotations and shifts to training data
- See if model generalizes better

### Experiment C: Kernel Size Comparison
- Try `kernel_size = 5` with adjusted architecture

### Experiment D: Very Deep Network
- Try `num_conv_layers = 3` with `conv_channels = [32, 64, 128]`
- Requires code modification!

---

## Summary Checklist

After completing your experiments, you should be able to answer:

- [ ] What was your best model configuration?
- [ ] How did architecture size affect performance?
- [ ] What role did dropout play in preventing overfitting?
- [ ] How did learning rate affect training stability?
- [ ] Which optimizer worked better for you?
- [ ] What was your final test accuracy?
- [ ] What would you try next to improve further?

---

## Quick Reference: Parameter Cheat Sheet

| Parameter | Type | Good Start | Conservative | Aggressive |
|-----------|------|------------|--------------|------------|
| `num_conv_layers` | Architecture | 2 | 1 | 2 |
| `conv_channels` | Architecture | [32,64] | [16,32] | [64,128] |
| `kernel_size` | Architecture | 3 | 3 | 5 |
| `hidden_sizes` | Architecture | [128] | [64] | [256] or [128,64] |
| `cnn_dropout` | Regularization | 0.25 | 0.0 | 0.5 |
| `dnn_dropout` | Regularization | 0.5 | 0.3 | 0.6 |
| `batch_size` | Training | 128 | 64 | 256 |
| `learning_rate` | Training | 0.001 | 0.0001 | 0.01 |
| `optimizer` | Training | Adam | Adam | SGD |
| `epochs` | Training | 10 | 5 | 15 |

---

## Questions to Explore

As you experiment, think about:

1. **Why does dropout help?** Look at the gap between training and validation accuracy.

2. **Does bigger always mean better?** Compare lightweight vs heavy models.

3. **What's the minimum viable model?** How simple can you make it while staying above 98%?

4. **How sensitive is the model?** If you change learning rate by 10x, what happens?

5. **What's the return on investment?** Does doubling model size give you 2x better accuracy?

---

Good luck with your experiments! Remember: **understanding why** is more important than getting the highest score.
