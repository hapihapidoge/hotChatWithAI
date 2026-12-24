# What do the source and target training data sets for code completion models look like?

Curated at: `2026-12-24T06:04:11.183725+00:00`
Model: `Public Q&A`
Author: `Geremia`
Tags: `public-q&a, AI Stack Exchange, training, transformer, large-language-models, training-datasets`
Source: https://ai.stackexchange.com/questions/51896/what-do-the-source-and-target-training-data-sets-for-code-completion-models-look


## Why It Is Good

- Public Q&A from AI Stack Exchange.
- Question score: 1; answer score: 2.
- The answer was accepted by the question author.
- Viewed 101 times on the source site.

## Question

What do the source and target training data sets for code completion models look like? For exmaple, Qwen2.5 Coder , according to its paper , "was "pretrained on a vast corpus of over 5.5 trillion tokens" "collected [from] public repositories from GitHub created before February 2024, spanning 92 programming languages." But what do the source and target datasets look like?

## Answer

They use fill-in-the-middle (FIM): Bavarian, Mohammad, Heewoo Jun, Nikolas Tezak, et al. “ Efficient Training of Language Models to Fill in the Middle .” arXiv:2207.14255. Preprint, arXiv, July 28, 2022. According to p. 6 of Hui, Binyuan, Jian Yang, Zeyu Cui, et al. “ Qwen2.5-Coder Technical Report .” arXiv:2409.12186. Preprint, arXiv, November 12, 2024. 3.2.1 File-Level Pretraining File-level pretraining focuses on learning from individual code files. In this stage, the maximum training sequence length is set to 8,192 tokens, covering 5.2T of high-quality data. The training objectives include next token prediction and fill-in-the-middle (FIM) ( Bavarian et al., 2022 ). The specific FIM format is shown in Figure 3. File-Level FIM format. <|fim_prefix|>{code_pre}<|fim_suffix|>{code_suf}<|fim_middle|>{code_mid}<|endoftext|> Figure 3: File-Level FIM format. So, basically: source target <|fim_prefix|>{code_pre}<|fim_suffix|>{code_suf} <|fim_middle|>{code_mid}<|endoftext|> They also do repo-level pre-training for larger code fragments.
