# What is main difference between VAE and Vanilla Autoencoder?

Curated at: `2026-12-12T14:47:44.622756+00:00`
Model: `Public Q&A`
Author: `nbro`
Tags: `public-q&a, AI Stack Exchange, comparison, generative-model, autoencoders, variational-autoencoder, research`
Source: https://ai.stackexchange.com/questions/50892/what-is-main-difference-between-vae-and-vanilla-autoencoder


## Why It Is Good

- Public Q&A from AI Stack Exchange.
- Question score: 1; answer score: 1.
- Viewed 35 times on the source site.

## Question

I read that vanilla autoencoder simply gives us points in latent space whereas VAE gives us probability distribution in latent space. Now, let me put in my understanding. The autoencoder simply maps input image to compressed representations in form of single points in the latent space and reconstruct image from that single points in latent space. Then, my question is why use Autoencoder even ? Like why did it get introduced ? We should have directly devised something like VAE right ? I mean what usage this vanilla autoencoder did have ?

## Answer

The best ideas or implementations don't always come first, in fact, they rarely do. It usually takes several iterations to get there. Moreover, in science and often technology, people usually build on previous work instead of completely reinventing the wheel. For example, in AI, people originally came up with perceptrons, then multi-layer neural networks, then RNNs, but they found it difficult to train them, so they introduced LSTMs, and so on. I don't think that people would have been able to come up with LSTMs before RNNs, although sometimes ideas might also get simplified, if beneficial. Autoencoders and VAEs both encode, but they do it differently and for different purposes. Still, I am quite sure that VAEs are obviously built on previous autoencoders and the VAE paper's authors indeed reference them. Autoencoders can be used for dimensionality reduction and anomaly detection, while VAEs are true generative models (i.e. they learn distributions of the form $p(x, z)$ ), which happen to reduce dimensions. Dimensionality reduction means that you construct a small representation of the input (a small vector) that attempts to capture the essential features of the input, so it shouldn't contain noise or redundancy, or whatever isn't needed for the task. That representation can then be fed to some other model to learn more efficiently. VAEs learn distributions and thus we can sam...
