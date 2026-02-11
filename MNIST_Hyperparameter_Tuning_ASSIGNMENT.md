# MNIST Hyperparameter Tuning - Project 1 Part 2 Assignment

## Course Information
**Assignment:** Deep Learning Hyperparameter Tuning Lab  
**Dataset:** MNIST Handwritten Digits  
**Due Date:** Friday, February 20, 2026  
**Total Points:** 100 points

---

## Submission Requirements

You must submit **TWO files**:

### 1. Excel File: `[YourName]_Experiment_Results.xlsx` (30 points)
- Complete the experiment tracking table with all results
- Must include: Train Accuracy, Validation Accuracy, Test Accuracy, and Notes for each experiment
- At minimum, complete experiments 1-14 (Experiments 15-16 are optional bonus)

### 2. Report: `[YourName]_Analysis_Report.pdf` or `.docx` (70 points)
- Answer all questions below
- Include all requested screenshots
- Provide analysis and explanations
- Use clear headings for each section

---

## Part 1: Baseline Understanding (10 points)

### Experiment 1: Baseline

**Q1.1** (3 points) Include a screenshot of the **final epoch output** (epoch 10/10) from your baseline experiment showing the training and validation metrics.

**Q1.2** (4 points) Include a screenshot of the **training curves** (loss and accuracy plots) for the baseline experiment.

**Q1.3** (3 points) Based on your baseline results:
- What was your final validation accuracy? ______%
- What was your final test accuracy? ______%
- Is there evidence of overfitting? (Yes/No) ______
  - **Explain:** Look at the gap between training accuracy and validation accuracy. If training accuracy is significantly higher (>3-5%), this indicates overfitting.

---

## Part 2: Architecture Experiments (20 points)

### Experiment 2: Light Model

**Q2.1** (2 points) Include a screenshot of the **final epoch output** for the Light Model experiment.

**Q2.2** (2 points) Include a screenshot of the **training curves** for the Light Model.

**Q2.3** (3 points) **Analysis:**
- Light Model Validation Accuracy: ______%
- Baseline Validation Accuracy: ______%
- Did reducing the model size hurt performance? (Yes/No) ______
- **Explain:** When you reduced the number of channels from [32,64] to [16,32] and hidden units from [128] to [64], what happened to accuracy? Why do you think this occurred?

---

### Experiment 3: Heavy Model

**Q2.4** (2 points) Include a screenshot of the **final epoch output** for the Heavy Model experiment.

**Q2.5** (2 points) Include a screenshot of the **training curves** for the Heavy Model.

**Q2.6** (3 points) **Analysis:**
- Heavy Model Validation Accuracy: ______%
- Baseline Validation Accuracy: ______%
- Did increasing the model size improve performance? (Yes/No) ______
- Was the improvement significant (>0.5%)? (Yes/No) ______
- **Explain:** Is a bigger model always better? What trade-offs should you consider? (Hint: Think about training time and overfitting risk)

---

### Experiment 4: Single Conv Layer

**Q2.7** (2 points) Include a screenshot of the **final epoch output** for the Single Conv experiment.

**Q2.8** (2 points) Include a screenshot of the **training curves** for the Single Conv.

**Q2.9** (2 points) **Analysis:**
- Single Conv Validation Accuracy: ______%
- Baseline (2 Conv) Validation Accuracy: ______%
- **Explain:** Is one convolutional layer sufficient for MNIST? What does this tell you about the complexity of the MNIST dataset?

---

## Part 3: Regularization Experiments (15 points)

### Experiment 6: No Dropout

**Q3.1** (2 points) Include a screenshot of the **final epoch output** for the No Dropout experiment.

**Q3.2** (2 points) Include a screenshot of the **training curves** for the No Dropout experiment.

**Q3.3** (4 points) **Overfitting Analysis:**
- No Dropout - Training Accuracy: ______%
- No Dropout - Validation Accuracy: ______%
- Gap between Training and Validation: ______%
- Baseline - Gap between Training and Validation: ______%
- **Explain:** Did removing dropout cause overfitting? How can you tell from the numbers above? What does this tell you about the role of dropout?

---

### Experiment 7: Heavy Dropout

**Q3.4** (2 points) Include a screenshot of the **final epoch output** for the Heavy Dropout experiment.

**Q3.5** (2 points) Include a screenshot of the **training curves** for the Heavy Dropout experiment.

**Q3.6** (3 points) **Analysis:**
- Heavy Dropout Validation Accuracy: ______%
- Baseline Dropout Validation Accuracy: ______%
- **Explain:** Did increasing dropout to 0.5 help or hurt? Why might too much dropout be problematic? (Hint: Can the model learn effectively if we're randomly dropping too many connections?)

---

## Part 4: Learning Rate Experiments (15 points)

### Experiment 9: Low Learning Rate (LR = 0.0001)

**Q4.1** (2 points) Include a screenshot of the **final epoch output** for the Low LR experiment.

**Q4.2** (2 points) Include a screenshot of the **training curves** for the Low LR experiment.

**Q4.3** (3 points) **Analysis:**
- Low LR Validation Accuracy: ______%
- Baseline LR Validation Accuracy: ______%
- **Explain:** Look at your training curves. Did the model converge (reach high accuracy) within 10 epochs, or was it still improving slowly? What does this tell you about the learning rate being too low?

---

### Experiment 10: High Learning Rate (LR = 0.01)

**Q4.4** (2 points) Include a screenshot of the **final epoch output** for the High LR experiment.

**Q4.5** (2 points) Include a screenshot of the **training curves** for the High LR experiment.

**Q4.6** (4 points) **Analysis:**
- High LR Validation Accuracy: ______%
- Baseline LR Validation Accuracy: ______%
- Look at your loss curve. Is it smooth or does it jump around? ____________
- **Explain:** If the loss curve is unstable/oscillating, what does this tell you about the learning rate? Which learning rate (0.0001, 0.001, or 0.01) worked best for this problem?

---

## Part 5: Optimizer Comparison (10 points)

### Experiment 11: SGD Optimizer

**Q5.1** (2 points) Include a screenshot of the **final epoch output** for the SGD experiment.

**Q5.2** (2 points) Include a screenshot of the **training curves** for the SGD experiment.

**Q5.3** (6 points) **Optimizer Comparison:**

Fill in the table:

| Optimizer | Learning Rate | Validation Accuracy | Converged Faster? |
|-----------|---------------|---------------------|-------------------|
| Adam      | 0.001         | ______%             | Yes / No          |
| SGD       | 0.01          | ______%             | Yes / No          |

**Explain:** 
- Which optimizer performed better on MNIST? ____________
- Why might Adam be preferred for beginners? (Hint: Think about ease of use and automatic learning rate adjustment)
- When might SGD be preferred despite being harder to tune? (Hint: Research shows it can sometimes generalize better on certain problems)

---

## Part 6: Batch Size Experiments (10 points)

### Experiment 12: Large Batch (256) vs Experiment 13: Small Batch (64)

**Q6.1** (2 points) Include screenshots of the **final epoch output** for both:
- Large Batch (256)
- Small Batch (64)

**Q6.2** (2 points) Include screenshots of the **training curves** for both experiments.

**Q6.3** (6 points) **Batch Size Analysis:**

Fill in the table:

| Batch Size | Validation Accuracy | Training Time per Epoch | Training Smoothness |
|------------|---------------------|-------------------------|---------------------|
| 64         | ______%             | Slower / Faster         | Smooth / Noisy      |
| 128        | ______%             | Slower / Faster         | Smooth / Noisy      |
| 256        | ______%             | Slower / Faster         | Smooth / Noisy      |

**Explain:**
- Which batch size gave the best validation accuracy? ____________
- Which batch size trained fastest? ____________
- What is the trade-off between batch size and training dynamics? (Hint: Larger batches are more efficient but may generalize worse)

---

## Part 7: Best Model Selection (20 points)

### Q7.1 Summary Table (10 points)

Create a summary table of your **top 5 experiments** ranked by validation accuracy:

| Rank | Experiment Name | Validation Accuracy | Test Accuracy | Key Settings |
|------|-----------------|---------------------|---------------|--------------|
| 1    |                 | ______%             | ______%       |              |
| 2    |                 | ______%             | ______%       |              |
| 3    |                 | ______%             | ______%       |              |
| 4    |                 | ______%             | ______%       |              |
| 5    |                 | ______%             | ______%       |              |

---

### Experiment 15: Best Combined (REQUIRED)

**Q7.2** (2 points) **What is "Best Combined"?**

This experiment asks you to create a new model by **combining the best hyperparameter choices** you discovered in Experiments 1-14.

**Instructions:**
1. Review all your experiments
2. For each hyperparameter type, choose the value that gave the best validation accuracy:
   - Best architecture (conv layers, channels, hidden size)
   - Best regularization (dropout values)
   - Best learning rate
   - Best optimizer
   - Best batch size
3. Run a new experiment with all these "best" settings combined

**Q7.3** (3 points) Document your Best Combined model:

My Best Combined hyperparameters are:
- `num_conv_layers`: ______
- `conv_channels`: ______
- `hidden_sizes`: ______
- `cnn_dropout`: ______
- `dnn_dropout`: ______
- `learning_rate`: ______
- `optimizer`: ______
- `batch_size`: ______

**Q7.4** (2 points) Include screenshots:
- Final epoch output for Best Combined
- Training curves for Best Combined

**Q7.5** (3 points) **Analysis:**
- Best Combined Validation Accuracy: ______%
- Best Combined Test Accuracy: ______%
- Did combining the best settings give you the highest accuracy overall? (Yes/No) ______
- **Explain:** Sometimes the "best" settings don't combine well together. Did this happen to you? Why might this occur? (Hint: Hyperparameters can interact with each other)

---

### Experiment 16: Final Optimized (OPTIONAL BONUS - 10 points)

**What is "Final Optimized"?**

After seeing the results of your "Best Combined" model, you may notice that the combination didn't work as expected, or you have ideas for further improvements. "Final Optimized" is your chance to make one more experiment with manual fine-tuning.

**Examples:**
- If Best Combined overfits, try increasing dropout slightly
- If it underfits, try reducing dropout or increasing model size
- Adjust learning rate if training was unstable
- Try a different number of epochs

**Bonus Q7.6** (10 points) Document your Final Optimized model:
- What changes did you make from "Best Combined"? Why?
- Final Optimized Validation Accuracy: ______%
- Final Optimized Test Accuracy: ______%
- Include screenshots of final epoch and training curves
- **Explain:** Did your intuition work? What did you learn about fine-tuning?

---

## Part 8: Reflection and Conclusions (Bonus 5 points)

**Q8.1** Answer the following questions based on your overall experience:

1. **Most Important Hyperparameter:** Which single hyperparameter had the biggest impact on model performance? Why do you think this was the case?

2. **Surprising Result:** Was there any result that surprised you? What did you expect vs. what actually happened?

3. **Overfitting vs Underfitting:** Did you encounter overfitting or underfitting in any experiments? How did you identify it, and how did you address it?

4. **Practical Lessons:** If you were training a model on a different dataset (e.g., a more complex image classification task), what would be your strategy for hyperparameter tuning based on what you learned?

5. **Best Practices:** List 3 best practices for hyperparameter tuning that you learned from this assignment.

---

## Grading Rubric

| Section | Points | Criteria |
|---------|--------|----------|
| Excel File Completion | 30 | All experiments recorded with accurate data |
| Part 1: Baseline | 10 | Screenshots and correct interpretation of results |
| Part 2: Architecture | 20 | All screenshots included, thoughtful analysis of model size impact |
| Part 3: Regularization | 15 | Understanding of overfitting and dropout's role |
| Part 4: Learning Rate | 15 | Recognition of learning rate effects on convergence |
| Part 5: Optimizer | 10 | Comparison and understanding of optimizer differences |
| Part 6: Batch Size | 10 | Analysis of batch size trade-offs |
| Part 7: Best Model | 20 | Correct approach to combining settings, clear documentation |
| Part 8: Reflection (Bonus) | +5 | Thoughtful insights and practical takeaways |
| Experiment 16 (Bonus) | +10 | Creative problem-solving and fine-tuning |
| **Total** | **100 (+15 bonus)** | |

---

## Tips for Success

### Screenshots
- Make sure screenshots are **clear and readable**
- Include the **entire output** showing epoch number, train loss, train acc, val loss, val acc
- For training curves, make sure both plots (loss and accuracy) are visible

### Analysis
- **Use specific numbers** from your experiments
- **Compare results directly** (e.g., "Experiment A got 98.5% while Experiment B got 97.2%")
- **Explain the 'why'** - don't just state what happened, explain why it makes sense

### Common Mistakes to Avoid
- ❌ Not recording results immediately after each experiment
- ❌ Changing multiple hyperparameters at once (makes it hard to know what caused the change)
- ❌ Not comparing back to the baseline
- ❌ Ignoring the training curves (they tell you a lot!)
- ❌ Only looking at test accuracy (validation accuracy is what you should optimize for)

### Time Management
- Each experiment takes ~2-5 minutes
- Plan for at least 14 experiments × 4 minutes = ~60 minutes of compute time
- Leave time for analysis and writing

---

## Academic Integrity

- You must run all experiments yourself
- Screenshots must be from your own Google Colab runs
- You may discuss concepts with classmates, but all code runs and analysis must be your own work
- Copying results from others will result in a zero

---

## Submission Checklist

Before submitting, make sure you have:

- [ ] Completed Excel file with all experiment results
- [ ] Report with all required screenshots (at least 26 screenshots for experiments 1-14)
- [ ] All questions answered with specific numbers from YOUR experiments
- [ ] Analysis sections completed with explanations (not just yes/no answers)
- [ ] Files named correctly: `[YourName]_Experiment_Results.xlsx` and `[YourName]_Analysis_Report.pdf`
- [ ] Checked that all screenshots are clear and readable
- [ ] Proofread your report for clarity and completeness

---

**Good luck! Remember: The goal is not just to get high accuracy, but to understand HOW and WHY different hyperparameters affect model performance.**
