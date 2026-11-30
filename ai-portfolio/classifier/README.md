# A small network on two-feature data

A network with two hidden layers separates two classes that a straight line cannot (95.5% validation accuracy, 74.7% for a linear model).

- Standardising the inputs made no measurable difference. Inputs 100 times larger learned much more slowly.
- One layer of 8 units did about as well as two layers of 64.
- Averaging ten networks' probabilities was about as good as one network's confidence at choosing what to skip. Counting their votes was no better.
- Adding distance from the centre as an input did not reliably close the decision region.

One synthetic dataset, and comparisons use validation data.

![Input scaling](02_scaling.png)
![Network size](03_sizes.png)
![Other model families](08_models.png)
![Label noise](09_label_noise.png)
