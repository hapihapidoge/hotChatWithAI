# How to feed PDF parsed JSON files to langchain document loaders?

Curated at: `2026-12-12T14:47:45.393319+00:00`
Model: `Public Q&A`
Author: `Surftware Technologies`
Tags: `public-q&a, Stack Overflow, python, langchain`
Source: https://stackoverflow.com/questions/80022542/how-to-feed-pdf-parsed-json-files-to-langchain-document-loaders


## Why It Is Good

- Public Q&A from Stack Overflow.
- Question score: -4; answer score: 0.
- The answer was accepted by the question author.
- Viewed 198 times on the source site.

## Question

I am using a PDF parsing library to parse and convert PDFs (mostly research papers) into JSON files. I am struggling to figure out what type of a data loader / document loaders / class of loaders will be right to load up these JSON files into a document list while I am trying to build a LangChain based RAG application, in a way that I can give these JSON files from the PDF into the chunking functions after loading them.

## Answer

You don't need a special JSON loader for this. You can use LangChain's Document class to convert each parsed JSON file into a document, keeping the paper's content in page_content and useful details like title, author, and page number in metadata. Then pass the documents to a text splitter for chunking before generating embeddings for your RAG pipeline.
