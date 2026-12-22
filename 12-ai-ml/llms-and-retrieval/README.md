# Large Language Models and Retrieval

A large language model (LLM) predicts the next piece of text. This topic explains how that works, how to give a model your own documents, and how to build software around it that you can trust.

## Detailed lessons

- [How Large Language Models Work: Tokens, Embeddings, Attention and Sampling](01-how-large-language-models-work.md): the model itself, built at toy scale with NumPy
- [Retrieval-Augmented Generation: Search, Embeddings and Grounded Answers](02-retrieval-augmented-generation.md): chunking, search, evaluation and grounded prompts
- [Building Applications with LLMs: Tools, Validation, Evaluation and Guardrails](03-building-applications-with-llms.md): agent loops, structured output, prompt injection, cost and caching

The rest of this page is the concept overview and quick reference.

## 1. The big idea

Think of your phone's autocomplete, trained on a huge amount of text. Given what came before, the model gives a probability to every possible next **token** (a word or part of a word). One is picked, added to the text, and the step repeats. Answers, code and summaries all come out of this one loop.

It follows that a model produces what is **plausible**, which is often but not always what is **true**.

This tiny model only counts which word follows which. A real LLM replaces the table with a large neural network that reads far more context, but the generation loop has the same shape.

```python
from collections import Counter

words = "the cat sat on the mat . the cat sat on the rug . the dog sat".split()
following = {}
for a, b in zip(words, words[1:]):
    following.setdefault(a, Counter())[b] += 1

text = ["the"]
for _ in range(4):
    text.append(following[text[-1]].most_common(1)[0][0])
print(" ".join(text))
# the cat sat on the
```

## 2. From text to numbers

| Term | Plain meaning | Why you care |
|------|---------------|--------------|
| **Token** | A piece of text mapped to a number | Cost and length limits are counted in tokens |
| **Embedding** | A list of numbers standing for meaning | Similar texts get vectors that point the same way |
| **Attention** | Each position looks back and weighs what matters | How "it" gets linked to the right noun |
| **Context window** | The most tokens the model can consider at once | Anything left out does not exist for the model |
| **Sampling / temperature** | How the next token is chosen from the probabilities | Low is predictable, high is varied |

Similarity between embeddings is usually measured by the angle between them (**cosine similarity**). The three-number vectors below are made up by hand to show the arithmetic; real ones are learned and much longer.

```python
import math

def cosine(a, b):
    return sum(x * y for x, y in zip(a, b)) / (math.hypot(*a) * math.hypot(*b))

refund, money_back, weather = (0.9, 0.1, 0.0), (0.8, 0.3, 0.1), (0.0, 0.2, 0.9)
print(round(cosine(refund, money_back), 2), round(cosine(refund, weather), 2))
# 0.96 0.02
```

## 3. From predictor to assistant

1. **Pretraining** teaches next-token prediction on a very large body of text.
2. **Further training** on example instructions and ranked answers makes it follow requests.
3. **The application** adds instructions, documents and tools at run time.

The model itself keeps no memory between calls. With many APIs a chat works because the application sends the history again each time.

## 4. Retrieval: an open-book exam

A model does not know your private or newest documents, and you cannot paste all of them into every prompt. **Retrieval-augmented generation (RAG)** searches your documents for each question and puts the best passages into the prompt.

```
documents -> chunks -> vectors -> index
question  -> vector -> closest chunks -> prompt -> answer with sources
```

The parts that decide quality are how documents are cut up, how they are searched (keywords, embeddings or both), and whether access permissions are applied. If the right passage is not retrieved, the model cannot use it, so measure retrieval on labelled questions.

```python
docs = {"returns": "return an item within 30 days for a refund",
        "shipping": "express shipping takes 1 to 2 days"}

def overlap(question, text):
    return len(set(question.split()) & set(text.split()))

question = "how many days for express shipping"
print(max(docs, key=lambda name: overlap(question, docs[name])))
# shipping
```

Counting shared words fails when the user says "parcel" and the document says "shipment"; embeddings help with that. [Lesson 2](02-retrieval-augmented-generation.md) builds the full pipeline.

## 5. Tools and agents

A model can also reply with a request to run a function: search, look up an order, do a calculation. **Your code** checks the request and runs it, then returns the result to the model. Repeating this is an **agent loop**. It needs a step limit, argument checks and the narrowest permissions that do the job. If the steps are already known, ordinary code that calls the model once or twice is simpler.

```python
tools = {"add": lambda a, b: a + b}
request = {"tool": "add", "args": {"a": 2, "b": 3}}      # what a model might ask for

if request["tool"] in tools:
    print(tools[request["tool"]](**request["args"]))
# 5
```

## 6. Never trust the output blindly

Treat the model like any external input. Parse it, check types and allowed values, apply business rules, and have a fallback.

```python
import json

reply = '{"refund": 9000}'                               # well formed, but is it allowed?
amount = json.loads(reply)["refund"]
print(amount if 0 < amount <= 100 else "send to a person")
# send to a person
```

## 7. Measure it

Trying two examples by hand proves little. Keep an **evaluation set** of inputs with expected properties and run it after every change to the prompt, model or retrieval. Look at which cases changed, not only at the total, and remember that small sets give noisy scores.

## 8. Main risks

| Risk | What it looks like | First defence |
|------|--------------------|---------------|
| **Hallucination** | Confident, false statements | Supply sources, require citations, verify facts |
| **Prompt injection** | Text in a page or email gives the model orders | Limit tools, require approval for actions ([web vulnerabilities](../../10-security/web-vulnerabilities/README.md)) |
| **Data leaks** | Answers quote documents the user may not read | Filter by permission before retrieval |
| **Stale knowledge** | Old facts stated as current | Retrieval or tools |
| **Cost and latency** | Long prompts and many sequential calls | Shorter context, caching ([system design basics](../../09-interview-playbook/system-design-basics/README.md)), a smaller model where it passes evaluation |

Model names, prices and limits change quickly. Check your provider's current documentation and keep such values in configuration, not in your design.

## 9. Where it appears in real systems

- Support assistants that answer from current policy documents and hand over when unsure.
- Search over internal documents by meaning as well as keywords.
- Coding helpers that read files, propose changes and run tests.
- Extraction and classification: turning free text into validated records.
- Summaries of long threads, tickets or reports, with a person checking what matters.

## 10. Common mistakes

- Believing a fluent answer is a checked answer.
- Estimating length or cost in words instead of tokens.
- Assuming the model remembers earlier calls.
- Relying on a prompt instruction as a security control.
- Skipping evaluation, so every change is guesswork.
- Using a model for exact work that plain code does (sorting, arithmetic, lookups).

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

## Sources

They cover this page and its lessons. Numbers produced by the code blocks come from running them.

- [Vaswani et al., Attention Is All You Need](https://arxiv.org/abs/1706.03762): the transformer and attention
- [Sennrich et al., BPE](https://arxiv.org/abs/1508.07909): byte-pair encoding for text
- [Radford et al., GPT-2 paper](https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf): BPE over bytes
- [tiktoken encodings](https://raw.githubusercontent.com/openai/tiktoken/main/tiktoken_ext/openai_public.py): vocabulary sizes
- [OpenAI: what are tokens](https://help.openai.com/en/articles/4936856-what-are-tokens-and-how-to-count-them): characters and words per token
- [GPT-2 model card](https://huggingface.co/openai-community/gpt2): 124M parameters
- [Touvron et al., LLaMA](https://arxiv.org/abs/2302.13971): 7B configuration, tokens used in training
- [Geva et al.](https://arxiv.org/abs/2012.14913): feed-forward layers as memories, share of parameters
- [Dettmers et al., QLoRA](https://arxiv.org/abs/2305.14314): 4-bit quantisation
- [Ouyang et al., InstructGPT](https://arxiv.org/abs/2203.02155): demonstrations, rankings and RLHF
- [Bai et al., Constitutional AI](https://arxiv.org/abs/2212.08073): a model ranking answers
- [Holtzman et al.](https://arxiv.org/abs/1904.09751): greedy, top-k and top-p sampling
- [Thinking Machines: nondeterminism](https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/): temperature 0 is not fully repeatable
- [Liu et al., Lost in the Middle](https://arxiv.org/abs/2307.03172): long contexts
- [Dao et al., FlashAttention](https://arxiv.org/abs/2205.14135): fused attention kernels, quadratic cost
- [Beltagy et al., Longformer](https://arxiv.org/abs/2004.05150): sliding-window attention
- [Claude API: using the Messages API](https://platform.claude.com/docs/en/build-with-claude/working-with-messages): a stateless API
- [Claude glossary](https://platform.claude.com/docs/en/about-claude/glossary): context window, temperature, RAG
- [Lewis et al., RAG](https://arxiv.org/abs/2005.11401): retrieval-augmented generation
- [OpenAI: embeddings](https://developers.openai.com/api/docs/guides/embeddings): embedding sizes
- [scikit-learn: TfidfTransformer](https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfTransformer.html): TF-IDF and cosine
- [FAISS indexes](https://github.com/facebookresearch/faiss/wiki/Faiss-indexes): flat, IVF, product quantisation
- [Malkov and Yashunin, HNSW](https://arxiv.org/abs/1603.09320): graph-based approximate search
- [Azure AI Search: hybrid ranking](https://learn.microsoft.com/en-us/azure/search/hybrid-search-ranking): reciprocal rank fusion
- [Azure AI Search: hybrid overview](https://learn.microsoft.com/en-us/azure/search/hybrid-search-overview): exact terms against meaning
- [Sentence Transformers: retrieve and re-rank](https://www.sbert.net/examples/sentence_transformer/applications/retrieve_rerank/README.html): rerankers
- [Azure AI Search: security filters](https://learn.microsoft.com/en-us/azure/search/search-security-trimming-for-azure-search): filtering results by user
- [Wikipedia: mean reciprocal rank](https://en.wikipedia.org/wiki/Mean_reciprocal_rank): MRR
- [Claude: tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview): the application runs client tools
- [Claude: structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs): schema-constrained replies
- [Python: bool](https://docs.python.org/3/library/functions.html#bool): bool is a subclass of int
- [OWASP: prompt injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/): no certain prevention, least privilege, human approval
- [Simon Willison: the lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/): private data, untrusted content and a way out
- [Claude: pricing](https://platform.claude.com/docs/en/about-claude/pricing): input and output tokens priced separately
- [Claude: prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching): prefix caching
- [Claude: streaming](https://platform.claude.com/docs/en/build-with-claude/streaming): streamed replies
- [Stripe: idempotent requests](https://docs.stripe.com/api/idempotent_requests): safe retries with a request key

Back to the [part overview](../README.md).
