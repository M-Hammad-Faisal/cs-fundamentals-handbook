# Large Language Models and Retrieval

How LLMs work (tokens, embeddings, attention, sampling) and how retrieval-augmented generation grounds them in your own data.

## Detailed lessons

- [How Large Language Models Work: Tokens, Embeddings, Attention and Sampling](01-how-large-language-models-work.md)
- [Retrieval-Augmented Generation: Search, Embeddings and Grounded Answers](02-retrieval-augmented-generation.md)

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What is an LLM trained to do? | Predict the next token given the tokens before it, over a huge amount of text. |
| What is a token? | A word or word fragment mapped to a number; cost and context limits are counted in tokens. |
| What is an embedding? | A vector in which similar meanings are close together; compared with cosine similarity. |
| What does attention do? | Each position takes a learned, weighted mix of earlier positions (queries match keys, weights mix values). |
| What does temperature do? | Divides the logits before softmax: low is predictable, high is varied. |
| Why does RAG exist? | The model lacks your current private data and the context window is limited, so relevant passages are retrieved and put in the prompt. |
| How do you judge retrieval? | A labelled question set with recall@k and MRR, re-run after every change. |
| Biggest risks? | Hallucination, prompt injection through retrieved text, leaking data the user may not read. |

Back to the [part overview](../README.md).
