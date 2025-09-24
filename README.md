# Generative Modeling of Weights: Generalization or Memorization?

Analysis and Visualization Code for **Generative Modeling of Weights: Generalization or Memorization?**

We find that current generative modeling methods for neural network weights synthesize weights largely by memorization: they produce either replicas, or at best simple interpolations, of the training checkpoints. They also fail to outperform simple baselines, such as adding noise to the weights or taking a simple weight ensemble, in obtaining different and simultaneously high-performing models.

## Code Structure

Each folder evaluates one of the following four generative modeling methods for neural network weights.

1. [Hyper-Representations](https://arxiv.org/abs/2209.14733)
2. [G.pt](https://arxiv.org/abs/2209.12892)
3. [HyperDiffusion](https://arxiv.org/abs/2303.17015)
4. [P-diff](https://arxiv.org/abs/2402.13144)

The contents of each folder are as follows:

* ``method`` contains the source code of each method.
* ``evaluation`` contains the code for sampling and evaluating new model weights.
* ``data`` will store the training, generated, and baseline weights, and their evaluation data.
* ``*.py`` are standalone files for generating different figures in the paper.
* ``figures`` will store the generated figures.
* ``README.md`` provides instructions to run the full evaluation pipeline.
* ``modifications.md`` documents the minimal changes made to the source code of each method.

## Installation
Please follow the instructions in the ``README.md`` file of each folder to set up the environment for evaluating each method.