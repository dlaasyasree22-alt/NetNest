# NetNest

A broadband customer support chatbot that remembers each customer. It knows what a customer has already tried, so it doesn't ask them to restart the same router again.

## What It Does

- **Remembers customers:** each customer has a separate memory bank, so one customer's history never mixes with another's.
- **Uses that history in replies:** the agent gets the customer's profile, key beliefs and relevant past tickets before answering.
- **Scores frustration:** every message is rated from 1 (calm) to 5 (furious).
- **Hands over to a human:** after two messages in a row rated 4 or higher, it writes a short case brief for a support agent.
- **Memory ON/OFF switch:** compare the replies with and without memory.

## How It Works

1. The customer sends a message in the Streamlit app (`app.py`).
2. `memory.py` fetches the customer's profile and related memories from Hindsight.
3. `agent.py` builds the prompt and gets a reply from an LLM on Groq. If the first model fails, it tries a second one.
4. The conversation is saved back to memory for next time.

## Tech Stack

Python, Streamlit, Groq (LLM API), Hindsight (agent memory)

## How to Run

1. Install the libraries:

   ```bash
   pip install -r requirements.txt
   ```

2. Create a `.env` file with your own keys. Never upload this file to GitHub.

   ```
   GROQ_API_KEY=your_key
   HINDSIGHT_URL=your_url
   HINDSIGHT_API_KEY=your_key
   ```

3. Load the demo customers (first time only):

   ```bash
   python load_real_v3.py
   python setup_mental_models_v3.py
   ```

4. Start the app:

   ```bash
   streamlit run app.py
   ```

## Main Files

| File | Purpose |
|------|---------|
| `app.py` | Streamlit chat app |
| `agent.py` | Builds prompts, gets replies, scores frustration |
| `memory.py` | Saves and recalls customer memories |
| `evaluate.py` | Compares replies with memory ON and OFF |
| `seed_data_v3.json` | Demo customer conversations |
| `article.md` | Write-up on how memory saving works |
