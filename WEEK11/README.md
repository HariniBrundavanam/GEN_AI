
### Week 11: Understanding LLM Sampling Techniques

This week I explored how Large Language Models generate responses using different sampling techniques. I experimented with Greedy Decoding, Temperature, Top-K and Top-P using the `Qwen2.5-0.5B-Instruct` model to understand how different settings affect the randomness, creativity and quality of generated answers.

**What I learned:**

- Greedy Decoding selects the most probable next token, while Sampling allows the model to choose from multiple possible tokens.
- Temperature controls the randomness of generated responses. Lower values produce more predictable answers, while higher values produce more varied answers.
- Top-K limits token selection to the K most probable tokens.
- Top-P selects tokens based on their cumulative probability.
- A Golden Set helps compare model responses under different sampling settings.
- Evaluation labels such as Correct, Hallucination, Over-confidence and Verbosity help identify response quality.
- A simple web interface makes it easier to experiment with different sampling parameters.

**How I did it:**

I used `evalkit.py` to load the model, generate responses and assign evaluation labels. `sweep.py` tested different sampling configurations and saved the results in CSV files along with a pass-rate graph. `review.py` compared automatically generated labels with manually reviewed labels. Finally, `app.py` created a web application where I could adjust Temperature, Top-K and Top-P and observe their effects on generated responses. The `static/index.html` file provided the user interface.

**Commands:**

- `pip install -r requirements.txt`
- `python sweep.py`
- `python review.py`
- `python app.py`
- `uvicorn app:app --reload`

**Outcome:** Successfully experimented with different LLM sampling techniques, evaluated generated responses using a Golden Set and developed an interactive web application to explore how sampling parameters influence text generation.
