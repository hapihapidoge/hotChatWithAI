# Can artificial neural networks (ANNs) perform induction (in the philosophical/epistemological sense of the term)?

Curated at: `2026-12-31T06:22:05.007544+00:00`
Model: `Public Q&A`
Author: `dddk k`
Tags: `public-q&a, AI Stack Exchange, terminology, agi, philosophy, philosophy-of-mind, inductive-programming`
Source: https://ai.stackexchange.com/questions/51914/can-artificial-neural-networks-anns-perform-induction-in-the-philosophical-ep


## Why It Is Good

- Public Q&A from AI Stack Exchange.
- Question score: 1; answer score: 1.
- Viewed 44 times on the source site.

## Question

Deep learning / artificial neural networks (ANNs) are simply curve fitting / regression (albeit with billions of parameters). Lane & Dyshel, Natural Language Processing in Action §9.1.2: When all is said and done, the deepest of the deep learning models are nothing more than a clever stacking of what is essentially linear and logistic regression s. Grant Sanderson, 3Blue1Brown , Transformers: The Tech Behind LLMs @8:19: Linear regression is "the simplest form of machine learning". Example of linear regression : Curve fitting / regression involves starting from particulars (the points to be fit + a general model) and arriving at a specific law (the model + its particular tuned parameters). T...

## Answer

Yeah, neural networks perform a kind of induction: they take a bunch of specific examples and settle on patterns they then apply to inputs they haven't seen before. Those patterns live mostly in the weights, though, so the network doesn't necessarily come away with an explicit universal rule, and whether it generalizes depends on its inductive biases, like the architecture and the way it's trained. Plenty of different functions can fit the same data perfectly and still disagree everywhere else, which is basically Hume's problem of induction showing up at the lab. A network can even just memorize its training set, or pick up a shortcut like "cows always stand in grass," so not every fit counts as a decent generalization. And while being able to generalize is handy for AGI, it doesn't by itself show that AGI is possible; simple linear regression does induction too, and nobody's worried about their spreadsheet asking for a raise.
