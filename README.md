# A-LQR activation steering for formality, with drift analysis and a CBF safety filter (MS Thesis I)

**Author:** Maria Imran, MS Data Science, ITU. **Advisor:** Dr. Muhammad Ali Murtaza.

## Summary
Extends Activation-LQR (Skifstad, Yang, Chou, 2026) to a new behaviour (formality) and studies the topic drift
it causes, with a Control Barrier Function filter as the proposed mitigation (Thesis II).

## Status (Thesis I proof of concept)
- A-LQR steers formality on Llama-3.2-1B, Qwen2.5-3B and Gemma-2-2B; random directions have no effect.
- Drift grows with lambda; no layer or layer window reduces it; additive and A-LQR have the same drift at equal gain.
- CBF experiment: <state honestly: not run / run on ...>.

## Structure
src/ (own code), scripts/, lib/ (authors' code, pinned submodule), notebooks/, docs/, results/, data/

## Setup
1. `git clone --recurse-submodules <this repo>`
2. `pip install -r requirements.txt`
3. Models: Llama-3.2-1B etc. from Hugging Face (needs a token stored as a Colab secret, never in code).

## Reproduce the main result
See notebooks/<name>.ipynb, run cells in order. Large files (Jacobians, texts) are on Drive: <link>.

## Credits and AI use
Original method and code: Skifstad et al., "Local Linearity of LLMs Enables Activation Steering via Model-Based
Linear Optimal Control" (arXiv 2604.19018), github.com/trustworthyrobotics/lqr-activation-steering (commit c2e0c84).
Claude (Anthropic) was used to help write analysis code and drafts; all human ratings were done by the author and a friend.
