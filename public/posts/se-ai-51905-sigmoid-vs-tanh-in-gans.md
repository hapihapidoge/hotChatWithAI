# Sigmoid vs Tanh in GANs

Curated at: `2026-12-22T06:43:26.093781+00:00`
Model: `Public Q&A`
Author: `chessprogrammer`
Tags: `public-q&a, AI Stack Exchange, generative-adversarial-networks, activation-functions`
Source: https://ai.stackexchange.com/questions/51905/sigmoid-vs-tanh-in-gans


## Why It Is Good

- Public Q&A from AI Stack Exchange.
- Question score: 3; answer score: 1.
- Viewed 87 times on the source site.

## Question

I am working with generative adversarial networks and as a training set I have chosen the MNIST dataset. Consider the following architecture written in julia/Flux [code omitted] On the last layer of the generator I have tried out two different functions for F : sigmoid and tanh. I have scaled the dataset accordingly to respectively ranges [0,1] and [-1,1]. My idea behind this scaling was to prevent the discriminator from finding a trivial tell of what is real data and what is fake by looking at the ranges. I have trained a network for both approaches with exactly the same parameters over 15 epochs. Here are the results: While the tanh version seems to give reasonable results, the sigmoid ve...

## Answer

It's important to remember that Gans are often unstable in training. It's very likely this difference is explained not by the activation but just the randomness in runs. Try 4 run each of both activations, and average out the results. It's possible that after doing this, the difference will disappear. However, if a difference still persists, it's likely caused by the narrower range of sigmoid. Even if you scaled the data, the learning rate will still be the same for both. Sigmoid has a smaller range where the activation isn't saturated, and with a large enough learning rate this can be less stable.
