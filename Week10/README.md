### Week 10: BERT vs GPT-2 vs FLAN-T5

This week I compared three major types of Transformer models: BERT, GPT-2 and FLAN-T5 by giving them the same NLP tasks. BERT is an encoder-only model, GPT-2 is a decoder-only model, and FLAN-T5 is an encoder-decoder model.

**What I learned:**

- BERT reads text in both directions and understands the context of a sentence. It is useful for tasks like filling in missing words but is not designed for text generation.
- GPT-2 predicts the next token one at a time, making it useful for text generation and sentence continuation.
- FLAN-T5 uses an encoder to understand the input and a decoder to generate the output. It performs well on instruction-based tasks like summarization.
- Each model has different strengths, and the best model depends on the task.

**How I did it:**

I used the Hugging Face Transformers library to load `bert-base-uncased`, `gpt2` and `google/flan-t5-small`. I gave all three models the same three tasks: filling in a missing word, continuing a sentence and summarizing a paragraph. I compared their generated outputs to understand how their architectures affect performance. For example, BERT predicted "exam" as its top answer for the missing-word task. I performed the experiment using Google Colab.

**Commands:**

- `pip install transformers sentencepiece`
- Run all the cells in the Google Colab notebook.

**Outcome:** Successfully compared encoder-only, decoder-only and encoder-decoder Transformer architectures and understood how their different designs influence NLP task performance.
