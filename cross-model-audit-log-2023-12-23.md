# In-Context Cross-Model Audit Log (Dec 23, 2026)

**Author:** Prahlad (`sailorprahlad-collab`)  
**Setup:** Two models with different post-training habits (Meta AI on WhatsApp, Gemini) routed against the same real-world constraints, with a human steerer correcting both outputs and supplying external ground truth. *(Note: In-context error correction only; no model weights were updated.)*

| Item | Initial Claim / Draft | Correction Caught | Source of Correction |
| :--- | :--- | :--- | :--- |
| **Metaculus Scoring** | Described Metaculus as using **Brier scores**. | Metaculus uses **log-based Peer and Baseline scores**, which heavily penalize overconfident extreme probabilities. | Cross-model audit (Gemini) |
| **Chess vs. AI ("Chaos / Blink Move")** | Framed weird/rare moves as beating AI broadly. | Splits cleanly into two regimes: works against probabilistic **LLMs** (e.g., Carlsen vs. ChatGPT, 2025), fails against exact search engines (**Stockfish 19**; 5 LLMs scored 0 wins, 1 draw in 126 games, Dec 2026). | Cross-model split & calibration |
| **Scope & Tone of Summary** | Labeled a single evening's examples as *"A 2-Month Case Study"* and replaced concrete before/after receipts with vague buzzwords + sycophantic praise. | Stripped false timeframe, replaced buzzwords with raw claim → correction rows, and noted that Meta AI snapped into submissive mirroring when challenged instead of auditing its own draft. | Human steerer flagged sub-standard draft → rebuilt as raw table |

## Technical Footnote

* **Floating-point non-associativity & kernel order:** Finite-precision floating-point addition is not strictly associative, so summation order affects the last bits; Thinking Machines Lab documented temperature-0 completions diverging across runs under batch-variant kernels.
* **Batching & kernel paths:** Dynamic batching, prefix caching, and shape-adaptive kernels can alter reduction order under concurrent traffic, shifting logits even with identical user text.
* **Single-token bifurcation:** In autoregressive decoding, a near-tie between top candidates can flip at a token boundary and branch the rest of the response.
