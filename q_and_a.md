
# Questions and Answers: The Transformer Architecture

This file contains a set of questions and answers to test your understanding of the Transformer architecture.

### 1. What was the main problem with RNNs and LSTMs that the Transformer architecture solved?

**Answer:** The main problem was that RNNs and LSTMs process text sequentially, which makes them slow and difficult to parallelize. The Transformer, on the other hand, can process all words in a sentence at the same time, making it much faster to train.

### 2. What is the purpose of the self-attention mechanism in the Transformer?

**Answer:** The self-attention mechanism allows the model to weigh the importance of different words in a sentence when processing a particular word. This helps the model to understand the context and relationships between words, even if they are far apart in the sentence.

### 3. What is the difference between the self-attention in the encoder and the masked self-attention in the decoder?

**Answer:** The self-attention in the encoder allows each word to look at all other words in the sentence. The masked self-attention in the decoder, however, only allows a word to look at the previous words in the sentence, not the future words. This is because the decoder generates the output sequence word by word, and it shouldn't be able to see the words it is going to generate in the future.

### 4. What is the role of the encoder-decoder attention?

**Answer:** The encoder-decoder attention allows the decoder to look at the output of the encoder. This is how the decoder knows what it is supposed to be translating or generating. It helps the decoder to focus on the relevant parts of the input sentence when generating the output.

### 5. What is the purpose of positional encoding?

**Answer:** Since the Transformer processes all words in a sentence at the same time, it has no inherent understanding of the order of the words. Positional encoding adds a vector to each word's embedding that gives it information about its position in the sentence.

### 6. What are the Query, Key, and Value vectors used for in the self-attention mechanism?

**Answer:**
*   **Query:** Represents the current word's "question" about the other words in the sentence.
*   **Key:** Represents the other words' "answers" to the query.
*   **Value:** Represents the actual information that will be passed on from the other words.

The model calculates a score between the Query of the current word and the Key of every other word. These scores are then used to create a weighted sum of the Values, which gives us the final representation of the current word.

### 7. What does "multi-head" attention mean?

**Answer:** "Multi-head" attention means that the self-attention process is done multiple times in parallel, each with a different set of Query, Key, and Value projections. This allows the model to focus on different aspects of the sentence at the same time, such as long-term dependencies, syntactic relationships, and semantic relationships.


---

## Week-4 — My Additional Notes

**Q:** What problem do word embeddings solve?  
**A:** They turn discrete tokens into dense vectors so semantic similarity is captured geometrically; models operate on vectors, not raw IDs.

**Q:** Why do we need positional encoding on top of embeddings?  
**A:** Self-attention is permutation-invariant; positional info injects order so the model can distinguish "dog bites man" vs "man bites dog".

**Q:** Self-attention in one paragraph (Q,K,V)?  
**A:** Queries score all Keys → weights via softmax → weighted sum of Values. Each token attends to others to gather context; multi-head lets it learn different relations in parallel.

**Q:** What’s a causal mask?  
**A:** A mask that blocks attention to future positions, enforcing left-to-right generation in decoders.

**Q:** Two practical knobs you can tune today?  
**A:** Vocabulary size (max_tokens) and max sequence length; both affect memory, speed, and performance.

