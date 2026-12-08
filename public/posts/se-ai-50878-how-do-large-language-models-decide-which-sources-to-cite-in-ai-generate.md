# How do large language models decide which sources to cite in AI-generated search answers?

Curated at: `2026-12-08T10:55:40.402990+00:00`
Model: `Public Q&A`
Author: `Vigor Guy`
Tags: `public-q&a, AI Stack Exchange, natural-language-processing, large-language-models, retrieval-augmented-generation`
Source: https://ai.stackexchange.com/questions/50878/how-do-large-language-models-decide-which-sources-to-cite-in-ai-generated-search


## Why It Is Good

- Public Q&A from AI Stack Exchange.
- Question score: 3; answer score: 1.
- Viewed 107 times on the source site.

## Question

I'm researching how AI search tools such as ChatGPT Search and Perplexity produce answers with source links. I understand that retrieval-augmented generation (RAG) pulls documents into the prompt, but I can't find a clear explanation of how the model then picks which retrieved documents to cite. I've read the original RAG paper and several vendor blog posts. They explain retrieval, but not the selection step between retrieval and the final citation. Is citation selection handled by the retriever's ranking, by the LLM itself during generation, or by a separate reranking step? Are there papers or documentation that describe this?

## Answer

All three, in sequence — the retriever narrows the field, a reranker (when present) re-orders it, and the LLM makes the final choice during generation. 1. Retrieval. The search system retrieves a set of candidate passages (typically 10–50) using BM25 and/or dense embeddings, ranked by relevance to the query. This step decides what is in scope , not what gets cited. 2. Reranking (often present, sometimes skipped). Many production systems run a cross-encoder reranker over the retrieved set to re-score passage relevance, and keep only the top few (often 3–8) to put in the prompt. This is the "separate reranking step" you suspected. 3. Selection by the LLM at generation time. The prompt includes the retained passages (usually with IDs) plus an instruction such as "answer using only these sources, and cite the source that supports each claim." The model then picks, claim by claim, which passage supports what it is writing. So the final citation decision is made by the LLM, but only over the small set the retriever/reranker handed it — it cannot cite a source that was never retrieved. The original RAG paper (Lewis et al., 2020) doesn't cover this at all: it generates answers from retrieved documents without attribution. The citation behaviour you see in Perplexity/ChatGPT Search comes from later work, notably the ALCE framework — Gao et al., "Enabling Large Language Models to Genera...
