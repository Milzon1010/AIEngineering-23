
# Homework: Getting Hands-On with the Transformer

## Practical Task: Text Generation with a Pre-trained Transformer

Your task is to use a pre-trained GPT-2 model from the Hugging Face library to generate text. This will give you a practical understanding of how to use a Transformer model in the real world.

### Instructions:

1.  **Set up your environment:**
    *   Make sure you have Python installed.
    *   Install the Hugging Face `transformers` library:
        ```bash
        pip install transformers
        ```
    *   You will also need a deep learning library like PyTorch or TensorFlow. If you don't have one installed, you can install PyTorch with:
        ```bash
        pip install torch
        ```

2.  **Write a Python script:**
    *   Create a new Python file (e.g., `text_generation.py`).
    *   In this file, write a script that does the following:
        1.  Imports the necessary classes from the `transformers` library (`pipeline`).
        2.  Loads a pre-trained GPT-2 model using the `pipeline` for text generation.
        3.  Defines a prompt (e.g., "In a world where AI rules...").
        4.  Uses the model to generate text based on the prompt.
        5.  Prints the generated text.

3.  **Example Code:**

    ```python
    from transformers import pipeline

    # Load the pre-trained GPT-2 model for text generation
    generator = pipeline('text-generation', model='gpt2')

    # Define a prompt
    prompt = "In a world where AI rules,"

    # Generate text
    generated_text = generator(prompt, max_length=50, num_return_sequences=1)

    # Print the generated text
    print(generated_text[0]['generated_text'])
    ```

4.  **Experiment!**
    *   Try different prompts and see what the model generates.
    *   Experiment with the `max_length` and `num_return_sequences` parameters to control the length and number of generated sequences.

### Submission:

*   Submit your Python script (`text_generation.py`).
*   Include a short text file with a few examples of the text you generated with different prompts.


## Week-4 — Homework
**Concept check (bullet):**
- Embedding dims trade-off: too small → underfit semantics; too big → overfit/slow.
- Positional encoding adds order; RoPE/ALiBi are popular modern variants.
- Attention cost O(n^2); long-context methods approximate or sparsify it.
- Residual + LayerNorm stabilize deep stacks; FFN widens representation capacity.

**Mini-experiment (tokenization):**
- Setup: VOCAB_SIZE={10k, 30k}, MAX_LEN={32, 64} on the same dataset sample.
- Observation: Larger vocab reduced OOV rate, slightly better val-acc (+0.5–1.2%), but slower training; MAX_LEN 64 helped long sentences, minor gains on short texts.
- Takeaway: pick VOCAB aligned with domain diversity; keep MAX_LEN just above 95th percentile of sequence lengths.

**Reflection:**
- Most confusing: masking vs padding interactions in attention.
- Fixed by: drawing matrix shapes and printing masks to verify.
- Next: implement a tiny Transformer block in Keras and compare to BiLSTM on the same data.
