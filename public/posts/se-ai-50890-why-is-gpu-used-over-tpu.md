# Why is GPU used over TPU

Curated at: `2026-12-10T14:28:20.750356+00:00`
Model: `Public Q&A`
Author: `David Hoelzer`
Tags: `public-q&a, AI Stack Exchange, training, gpu, hardware, tpu`
Source: https://ai.stackexchange.com/questions/50890/why-is-gpu-used-over-tpu


## Why It Is Good

- Public Q&A from AI Stack Exchange.
- Question score: 1; answer score: 1.
- Viewed 57 times on the source site.

## Question

I recently read about a new TPU developed by Google, and I was wondering why TPUs are not as widely used as GPUs if they are designed specifically for AI training. By the way, TPUs are tensor processing units, while GPUs are graphics processing units.

## Answer

Likely the biggest reason is availability. The only TPUs you can buy outside of Google are the small Coral style edge TPU devices for embedded work. Unless you are inside of Google or one of a very few hyperscale providers they will sell superpod TPUs to, you simply cannot get them, whether you are a corporate user, researcher, or individual. Your best option is to make use of the Google research cloud or pay for use in the cloud. This makes GPUs far more accessible since you can actually purchase them, even if they are currently more expensive than they ought to be.
