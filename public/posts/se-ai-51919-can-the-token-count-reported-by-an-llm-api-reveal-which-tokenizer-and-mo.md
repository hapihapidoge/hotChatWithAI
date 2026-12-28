# Can the token count reported by an LLM API reveal which tokenizer (and model family) it uses?

Curated at: `2026-12-28T06:33:11.155931+00:00`
Model: `Public Q&A`
Author: `dddk k`
Tags: `public-q&a, AI Stack Exchange, large-language-models, tokenization`
Source: https://ai.stackexchange.com/questions/51919/can-the-token-count-reported-by-an-llm-api-reveal-which-tokenizer-and-model-fam


## Why It Is Good

- Public Q&A from AI Stack Exchange.
- Question score: 2; answer score: 3.
- Viewed 135 times on the source site.

## Question

I want to understand how much can be learned about a language model from the outside, using only normal, documented API access. Many chat-completion APIs return a token count in the response (for example a usage field with prompt_tokens ). Since different model families use different tokenizers, the same string can produce different token counts. My idea is to use that as a fingerprint. The approach I am considering Pick probe strings that tokenize very differently across tokenizers, such as rare Unicode characters, emoji sequences, long digit strings, Devanagari mixed with English, and repeated whitespace. Send each probe to the API and record the reported prompt token count. Measure the f...

## Answer

Subtracting a baseline mostly works, but "mostly" is doing some heavy lifting here. Chat templates wrap your message in special tokens and role markers, and those are fixed per model, so counting an empty or one-token message and subtracting it does give you a clean constant. The catch is that byte-pair and unigram tokenizers merge across token boundaries, so if your probe touches the template's trailing characters (or there's no special token separating them), the merge can shift the count by a token and throw off the match. To dodge that, put your probe in the middle of the message with a plain ASCII space on each side, or better yet, send two messages that differ only by the probe and subtract them. Using differences also cancels any hidden system prompt, since it shows up in both counts. With a handful of well-chosen probes (long digit runs, since families split digits into 1-digit or 3-digit chunks very differently, plus rare scripts and emoji sequences), you'll usually get a unique count vector per tokenizer family. Just don't expect more than that: the count can't distinguish a fine-tune from its base, and some providers quietly use the same open tokenizer, so a tie usually means "same family," not "busted."
