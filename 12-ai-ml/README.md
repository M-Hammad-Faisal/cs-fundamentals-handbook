# Part 12: Ai And Machine Learning

How machines learn from data and how today's language models work, built from scratch in short, runnable NumPy programs so that nothing is magic. The aim is not to make you a researcher but to give you the mental models to read the papers' vocabulary, judge claims, and build and review systems that use machine learning and LLMs.

**Prerequisites:** [Python fundamentals](../00-foundations/python-fundamentals/README.md), the [NumPy and pandas lesson](../08-modern-python/data-with-numpy-pandas/README.md) and [math for CS](../00-foundations/math-for-cs/README.md). A second-year student can read this part after those; an engineer revising can go straight to the summaries.

## Topics in this part

Read the topics in this order. Each has an overview, detailed lessons, exercises with solutions and a one-page summary (the full map is in the [index](../INDEX.md)).

<!-- topics:start -->
| Topic | Lessons | Exercises | Summary |
|-------|---------|-----------|---------|
| Machine Learning Foundations | [overview](ml-foundations/README.md)<br>[Machine Learning from Scratch](ml-foundations/01-machine-learning-from-scratch.md)<br>[Evaluating and Choosing Models](ml-foundations/02-evaluating-and-choosing-models.md) | [ex](ml-foundations/exercises.md) | [sum](ml-foundations/summary.md) |
| Neural Networks | [overview](neural-networks/README.md)<br>[Neural Networks from Scratch](neural-networks/01-neural-networks-from-scratch.md)<br>[Training Neural Networks in Practice](neural-networks/02-training-neural-networks-in-practice.md) | [ex](neural-networks/exercises.md) | [sum](neural-networks/summary.md) |
| Large Language Models and Retrieval | [overview](llms-and-retrieval/README.md)<br>[How Large Language Models Work](llms-and-retrieval/01-how-large-language-models-work.md)<br>[Retrieval-Augmented Generation](llms-and-retrieval/02-retrieval-augmented-generation.md)<br>[Building Applications with LLMs](llms-and-retrieval/03-building-applications-with-llms.md) | [ex](llms-and-retrieval/exercises.md) | [sum](llms-and-retrieval/summary.md) |
<!-- topics:end -->

## How the lessons connect

Machine learning foundations (1) introduce the loop every model uses: predict, measure the loss, follow the gradient. Neural networks (2) stack that idea into layers and show how the gradient reaches every layer. Language models and retrieval (3) apply the same loop to text, add attention, and show how to feed a model your own data and keep it honest.

## Related lessons

- [NumPy and pandas essentials](../08-modern-python/data-with-numpy-pandas/README.md): the array tools used throughout
- [Security: web vulnerabilities](../10-security/web-vulnerabilities/README.md): prompt injection is a form of injection
- [System design basics](../09-interview-playbook/system-design-basics/README.md): caching, queues and cost when you serve models
- [The career path](../00-career-path/README.md): where AI changes the profession

Back to the [handbook home](../README.md) · [index](../INDEX.md).
