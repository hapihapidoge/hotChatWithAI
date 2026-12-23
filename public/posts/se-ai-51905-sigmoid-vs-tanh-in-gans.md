# Sigmoid vs Tanh in GANs

Curated at: `2026-12-23T06:00:24.270438+00:00`
Model: `Public Q&A`
Author: `adsp42`
Tags: `public-q&a, AI Stack Exchange, generative-adversarial-networks, activation-functions`
Source: https://ai.stackexchange.com/questions/51905/sigmoid-vs-tanh-in-gans


## Why It Is Good

- Public Q&A from AI Stack Exchange.
- Question score: 3; answer score: 1.
- The answer was accepted by the question author.
- Viewed 233 times on the source site.

## Question

I am working with generative adversarial networks and as a training set I have chosen the MNIST dataset. Consider the following architecture written in julia/Flux [code omitted] On the last layer of the generator I have tried out two different functions for F : sigmoid and tanh. I have scaled the dataset accordingly to respectively ranges [0,1] and [-1,1]. My idea behind this scaling was to prevent the discriminator from finding a trivial tell of what is real data and what is fake by looking at the ranges. I have trained a network for both approaches with exactly the same parameters over 15 epochs. Here are the results: While the tanh version seems to give reasonable results, the sigmoid ve...

## Answer

You did scaled your data symmetrically around zero (balanced) and that's a good idea. The difference between sigmoid and tanh is exactly about balance, the output range of the activation [0,1] vs [-1,1] A balanced input to a neural network (ANN) layer ensures stability during training. Back propagation training usually starts with (small) random weights and that's positive and negative. During training the gradient for a weight depends on the incoming activation from the previous layer (in feed-forward direction). It is important that this process starts with small steps in the right direction before the weights grow to values that if are wrong will be harder to adjust (leading to learning paralysis ). With sigmoid small input values (to this learning function) would map to output (activations) around 0.5 With tanh these initial activations will map around 0 (small positive or negative values). This has two beneficial effects, small steps and possibility of sign change (in case the initial random weight is not of the desired sign).
