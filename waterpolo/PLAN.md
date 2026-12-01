# Water polo win-probability → portfolio project: PLAN

**Gate: CLOSED.** It opens when you push your Bruin Sports Analytics code and data into `waterpolo/raw/`. Until then, this plan is the only thing here. No code gets written before the gate opens.

## Your one step to open the gate (~10 min)
Copy whatever you have into `waterpolo/raw/`: notebooks or scripts, the play-by-play or game-state CSVs, and a one-line `raw/README.txt` saying where the data came from. Then commit and push. Messy is fine.

## What we'll build after that, in small steps you can explain in an interview
1. **Clean pipeline** (`pipeline.py`). Raw play-by-play goes in, one row per game-state comes out (score diff, time left, possession, man-up, …). Everything gets explained in `LEARN.md`.
2. **Naive baseline.** A dumb model, for example "win prob = historical win rate given score diff only". The real model has to beat it. Interviewers love this question: "compared to what?"
3. **Your model, refit cleanly**, with a train/test split by *game*, not by row, so the same game never appears in both. That's the classic leakage trap, and we'll explain why.
4. **Calibration check: `# TODO(Beck)`.** Bucket the predictions (0–10%, 10–20%, …) and compare each bucket's average prediction to its actual win rate. That gives the reliability plot.
5. **Brier score: `# TODO(Beck)`.** The mean of (predicted prob − outcome)². Compare model vs. baseline.
6. **Short writeup** (`WRITEUP.md`, ~1 page). The question, the data, the model, "is 70% really 70%?", and the limits.
7. **Simple interactive demo.** A slider for score and time remaining showing win probability. Probably a single HTML page or a Streamlit app; we'll pick the simplest.

Each step is one small commit with a plain-English message.
