Week 7 – Scaled Dot-Product Attention and Multi-Head Attention
In Week 7, I implemented Scaled Dot-Product Attention and Multi-Head Attention from scratch using PyTorch. I learned how Query, Key and Value tensors are used to calculate attention weights and generate attention outputs.

How I did it:
- Created a Python project with main.py and requirements.txt.
- Imported PyTorch and the math library.
- Created Query (Q), Key (K) and Value (V) tensors using random values.
- Calculated attention scores by multiplying Query with the transpose of Key.
- Scaled the scores using the square root of the key dimension.
- Applied softmax to convert scores into attention weights.
- Multiplied attention weights with Value to obtain the attention output.
- Implemented Multi-Head Attention using a PyTorch neural network module.
- Split Query, Key and Value into multiple attention heads.
- Combined the attention heads and applied the final linear projection.
- Printed and verified the attention weights, outputs and tensor shapes.
- 
Commands used:
cd week-8

pip install -r requirements.txt

python main.py


Result: Successfully implemented Scaled Dot-Product Attention and Multi-Head Attention using PyTorch. Observed the attention weights, calculated attention outputs and verified the tensor shapes.
