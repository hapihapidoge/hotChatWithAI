# How can a GNN learn a shared semantic representation of programs across different abstraction levels?

Curated at: `2026-12-24T06:04:11.289142+00:00`
Model: `Public Q&A`
Author: `izracunpostotka`
Tags: `public-q&a, AI Stack Exchange, neural-networks, machine-learning, graph-neural-networks, knowledge-representation, program-synthesis`
Source: https://ai.stackexchange.com/questions/51902/how-can-a-gnn-learn-a-shared-semantic-representation-of-programs-across-differen


## Why It Is Good

- Public Q&A from AI Stack Exchange.
- Question score: 1; answer score: 1.
- Viewed 47 times on the source site.

## Question

I am exploring a neuro-symbolic architecture for program synthesis and would like to understand how best to represent program semantics across different levels of abstraction. For more information on my approach, cf. https://www.youtube.com/watch?v=Asu6DOmkpQs and https://julien-livet.github.io/aicpp/assets/paper/nesy2027-livet.pdf The initial experimental domain is ARC (Abstraction and Reasoning Corpus), but the longer-term objective is to develop an architecture that could also apply to more general programming tasks. 1. The problem I am starting from an existing functional DSL for ARC, namely Michael Hodel's DSL. Its primitives include operations such as: objects(grid) colorfilter(object...

## Answer

A sound design is: one shared heterogeneous-GNN trunk, small level-specific input adapters, and a training set built from semantics-preserving transformations plus hard semantic mutants. Pure contrastive learning on "same program, two levels" pairs is not enough — it will happily learn syntactic or dataset shortcuts. 1. Shared encoder, but not identical inputs Use separate embedding tables/adapters for DSL-H primitives and DSL-L constructs, feeding a shared message-passing trunk with typed relations. Fully separate encoders can drift into two spaces that only align on the training pairs; a fully shared encoder forces e.g. objects and a Python loop header into the same vocabulary before the model knows they are related. Adapters + shared trunk is the usual compromise (as in multi-relational GGNN / R-GCN style program encoders). Add a learned "abstraction level" embedding so the model can represent level when it matters (e.g. for decoding back), while your alignment loss pressures the semantic subspace to ignore it. Splitting the representation into a semantic part and a level/syntax part, and only aligning the semantic part, works better than demanding total invariance. 2. Graph representation: typed, multi-relational, execution-aware Build one heterogeneous graph per program with distinct edge types for: AST / containment (parent–child), data flow (def–use, last-write, returns...
