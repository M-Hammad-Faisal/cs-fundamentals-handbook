# Large Language Models and Retrieval: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is an LLM trained to do? | Predict the next token given the tokens before it, over a huge amount of text. |
| What is a token? | A word or word fragment mapped to a number; cost and context limits are counted in tokens. |
| What is an embedding? | A vector in which similar meanings are close together; compared with cosine similarity. |
| What does attention do? | Each position takes a learned, weighted mix of itself and earlier positions (queries match keys, weights mix values). |
| What does temperature do? | Divides the logits before softmax: low is predictable, high is varied. |
| Why does RAG exist? | The model lacks your current private data and the context window is limited, so relevant passages are retrieved and put in the prompt. |
| How do you judge retrieval? | A labelled question set with recall@k and MRR, re-run after every change. |
| Who runs a tool call? | Your code, after checking the name, arguments and permission; loops need limits. |
| How do you use model output in code? | Parse and validate it, retry a few times with the error, then fall back. |
| Biggest risks? | Hallucination, prompt injection through untrusted text, leaking data the user may not read. |

## Pitfalls

- Trusting fluent answers: an LLM produces plausible text, not verified facts (hallucination); ground answers with retrieval and check them.
- Counting words instead of tokens when estimating cost or context use.
- Obeying instructions found inside retrieved documents or user content (prompt injection): treat that text as untrusted data and limit what tools the model can use.
- Putting secrets or personal data into prompts sent to a service you do not control.
- Judging a prompt or retrieval change on two examples instead of a labelled evaluation set (recall@k, MRR).
- Retrieval that ignores permissions, returns zero-score "matches" or is built from stale documents; switching embedding models without rebuilding the index.
- Assuming the model remembers earlier calls: it only sees what is in the current prompt.
- Running whatever the model asks for without checking the name, arguments and permission.
- An agent loop with no step, time or cost limit.
- Trusting JSON because it parsed. A well-formed reply can still be wrong.

## Self-check

- **What single task is an LLM trained on?** Predicting the next token given the tokens before it.
- **What is a token, and why do engineers care about token counts?** A token is a piece of text (word or word fragment) mapped to a number. Cost, speed and the context limit are all measured in tokens.
- **What does an embedding represent, and how do we compare two of them?** A vector that captures how a token (or text) is used, so similar meanings are close together; compare two with cosine similarity.
- **In attention, what are the query, key and value?** The query says what a position is looking for, the key says what each earlier position offers, and the value is the information that is passed on. The query-key match sets the weights for the weighted sum of values.
- **What does temperature do to the output probabilities?** Dividing the logits by the temperature before softmax: low values sharpen the distribution (more predictable), high values flatten it (more random).
- **Why can an LLM state false things confidently?** It generates the most plausible continuation, not a verified fact, so fluent text is not evidence of truth; grounding with retrieval and verification reduces it.
- **What problem does retrieval-augmented generation solve?** The model does not know your private or recent documents and the context window is limited, so RAG retrieves the relevant passages for each question and places them in the prompt so the model can answer from them.
- **What are the two phases of a RAG system?** Indexing (split into chunks, embed, store) and answering (embed the question, search, build the prompt, generate with citations).
- **Why do we split documents into chunks?** Whole documents are too large and too unspecific to retrieve; chunks are specific enough to match a question and small enough to fit several in the prompt.
- **What is cosine similarity, and why normalise vectors to length 1?** The cosine of the angle between two vectors, a measure of how similar their direction is; with unit-length vectors the cosine equals the dot product, which is fast to compute for many vectors at once.
- **What is vocabulary mismatch, and what fixes it?** The question and the documents use different words for the same idea, so keyword matching finds nothing; dense embeddings (matching on meaning), query rewriting and hybrid search address it.
- **What do recall@k and MRR measure?** Recall@k is the share of questions whose right source appears in the top k results; MRR is the average of 1 divided by the rank of the first right result.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [How Large Language Models Work](01-how-large-language-models-work.md) · [Retrieval-Augmented Generation](02-retrieval-augmented-generation.md) · [Building Applications with LLMs](03-building-applications-with-llms.md)
