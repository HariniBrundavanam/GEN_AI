Week 9 – BERT vs GPT-2 Attention Visualization
In Week 9, I compared how BERT and GPT-2 models focus on words using attention visualization. I used pretrained models to extract real attention weights and displayed them as heatmaps.

How I did it:
- Opened Google Colab and created a Python notebook.
- Installed the required libraries: PyTorch, Transformers, Matplotlib and Seaborn.
- Loaded the pretrained bert-base-uncased and gpt2 models.
- Enabled eager attention to obtain attention matrices.
- Entered a sentence and tokenized it for both models.
- Generated attention weights by enabling output_attentions.
- Extracted the attention weights from the last layer and head 0.
- Visualized the attention weights using Seaborn heatmaps.
- Compared the attention patterns of BERT and GPT-2.
- Observed that BERT uses bidirectional attention, while GPT-2 uses causal attention.
Commands used:
pip install torch transformers matplotlib seaborn


Result: Successfully visualized and compared the attention patterns of BERT and GPT-2 using heatmaps. Observed how BERT attends to the entire sentence, while GPT-2 attends only to previous tokens and the current token.
