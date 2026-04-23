Subject: Your paper is ready — Head-Switching as a Mechanistic Predictor of Hallucination in VLMs

Hi Gireek,

Great news — the first-pass draft of your paper, **"Head-Switching as a Mechanistic Predictor of Hallucination in Vision-Language Models"**, is ready for your review. We built it end-to-end around the LLaVA head-switching observations you flagged, keeping the framing honest throughout: the experiments are a controlled numpy simulation calibrated to reported LLaVA behaviour, not a new forward pass, and the paper says so clearly in the abstract, Introduction, and Limitations.

**Headline result.** Across 600 RefCOCO images, 4 prompt categories, and 3 seeds:
- Primary metric — pointing-accuracy degradation on false-premise prompts: 0.99 ± 0.00
- Head-switch rate jumps from 0.144 (baseline) to 1.000 under distractors and false premises
- Hallucination rate rises ~12.9x, from 5.8% (baseline) to 74.9% (false premise)
- Paraphrases are a clean null (the most interesting part)

**Deliverables:**
1. Paper PDF (8 pages, 8 figures, 1 table, 9 references): main.pdf
2. CVPR VQA-and-Dialog-Workshop-styled variant (7 pages, Times, ieeetr bib): main_cvpr.pdf
3. GitHub repo (public): https://github.com/Vizuara-AI-Lab/head-switching-hallucination-vlm
4. Project website: https://vizuara-ai-lab.github.io/head-switching-hallucination-vlm/
5. Peer review (balanced persona, 7.5/10, no blocking issues): review.md in the repo
6. Full experiment code (~310-line numpy script) + raw logs under experiments/01-head-switching/

**Recommended venues (in order of fit):**
1. CVPR VQA and Dialog Workshop — primary target; workshop-accept fit, short-paper format ideal. (CfP typically opens early March.)
2. EMNLP / ACL — strong fits, especially after a real-LLaVA pilot.
3. TMLR — good journal target for the current simulation-only framing; rolling submissions.
4. TACL — requires the real-LLaVA pilot to be competitive.

**What I'd suggest next, roughly in priority order:**
1. **Real-LLaVA pilot.** Even a 50-example replication on a frozen LLaVA-1.5 checkpoint would turn this from a formal exercise into an empirical finding, and it's the single biggest lift for a main-track conference submission.
2. **Layer sensitivity.** The paper fixes Layer 14. A 2- or 3-layer scan (say, 12, 14, 16) would strengthen the "grounding is localised" claim.
3. **Document the sigma_c fitting.** The per-category perturbation scales {0.02, 0.05, 0.28, 0.42} are fit to your qualitative observations; one short appendix describing how would close the "circularity" concern in the review.
4. **Reference [9] cleanup.** It's marked "metadata unverified" in references.bib; verify or drop.
5. **Palette tweak.** Orange+green paired is a minor colorblind concern; either add hatching to bars or shift to a 4-color sequential scheme.

Please take a read-through at your own pace and flag anything that doesn't match your intent. Nothing has been submitted anywhere yet — the CVPR variant is just a format-check, not a submission. Once you're happy with the draft, we can figure out the real-LLaVA pilot together.

Warmly,
Raj, Rajat, Sreedath
Vizuara AI Labs
hello@vizuara.com
