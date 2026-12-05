# What does it mean when validation loss starts rising while training loss keeps falling?

Curated at: `2026-12-05T07:45:46.310447+00:00`
Model: `Public Q&A`
Author: `chessprogrammer`
Tags: `public-q&a, AI Stack Exchange, neural-networks, overfitting`
Source: https://ai.stackexchange.com/questions/50879/what-does-it-mean-when-validation-loss-starts-rising-while-training-loss-keeps-f


## Why It Is Good

- Public Q&A from AI Stack Exchange.
- Question score: 1; answer score: 1.
- Viewed 29 times on the source site.

## Question

I am a beginner training a small neural network, and I am watching the training loss and the validation loss as it learns. At first both losses go down together, but after a while the training loss keeps falling while the validation loss starts to rise again. I have read that this is a sign of overfitting, but I am not sure I really understand what is happening inside the model. Why would the model keep getting better on the training data while getting worse on new data? What should I do when I see this pattern — stop training, change something about the model, or get more data?

## Answer

This is indeed overfitting. Think of it this way: You are trying to model some underlying problem. The training data is supposed to be representative of that problem. A model is only good if it generalizes and understands the underlying patterns. At an extreme, imagine a model that simply memorizes the answers on the training dataset. It will get perfect accuray on train data, but zero accuracy on validation. At the other extreme, imagine a model that correctly identfies the underlying pattern. It will do equally well on train and validation data. Overfitting simply means your model has transitioned from correctly modeling the underlying problem, to modeling the train data at the expense of generalization. To fix this you can: Find more data Regularize your model, using L1, L2, dropout, etc Try ensembles like bagging and boosting Simply stop training
