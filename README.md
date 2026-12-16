# A Validity-Checked Framework for Adversarial Robustness in Propaganda Detection

**29th International Conference on Computer and Information Technology (ICCIT 2026)** · **Paper ID: 2215**  
18–20 December 2026 · Long Beach Hotel, Cox's Bazar, Bangladesh

**Authors:** Miskatul Anwar, Tanjo Akter, Shre Antor Chandra Das, Mohammad Anas, Monisha Das, and M. Jamshed Alam Patwary  
*Department of Computer Science and Engineering, University of Chittagong, Chattogram-4331, Bangladesh*

🌐 **Live Project Page:** https://miskatul-anwar.github.io/validity-checked-propaganda-robustness/

## Key Findings (10 Seeds, DistilBERT, 14 Techniques, τ = 0.85)
- **3.6× Vulnerability Inflation:** Raw ASR was `36.9 ± 18.7%` vs. `10.1 ± 4.8%` VA-ASR (`85 / 310` flips survived Gate 1; persists on correctly classified inputs: `41.1% → 10.1%`).
- **Open LLM Judge Acquiescence:** `OLMo-2-7B-Instruct` confirmed wrong techniques `87.9%` of the time (`Phi-3.5-mini-instruct`: `36.4%`) and rejected `0 / 85` Gate-1 passes.
- **No Lexical–Structural Split:** Exact permutation test found no difference in validity gap (`p = 0.30`) or VA-ASR (`p = 0.97`).
- **Hardening ≠ Unseen Robustness:** 4-round retraining raised clean accuracy `+47.5 pp` (`15.4% → 62.9%`, McNemar `p ≤ 0.0042` in 10/10 seeds) while held-out VA-ASR stayed flat (`10.1% → 10.0%`).

## Repository Contents
- `index.html` — Interactive project page (with live similarity threshold `τ` explorer & BibTeX)
- `iccit2026_poster_graphic_story.pdf` — Print-ready A0 Portrait ICCIT 2026 conference poster
- `validity_checked_propaganda_robustness.ipynb` — Prototype experiment notebook
