# Peer Review — *Head-Switching as a Mechanistic Predictor of Hallucination in Vision-Language Models*

**Reviewer persona:** Balanced (workshop / short-paper, intermediate depth)
**Reviewed artifact:** sealed PDF at `sessions/20260423-1500-g1rk/output/tex/main.pdf`, 8 pages, 8 figures, 1 table, 9 references.
**Overall score:** **7.5 / 10** (lean accept for workshop track, reject as main-conference submission without a real-LLaVA follow-up).

---

## Summary

The paper formalises a **head-switching hypothesis** for LLaVA-style vision-language models: at a fixed grounding layer, a single primary attention head carries the image-to-text spatial signal, and under linguistic distractors or false premises this head is "switched out" by a competitor head, at which point the generated text drifts toward the prompt's premise rather than the image's content. The hypothesis is instantiated as a controlled numpy simulation of a 32-layer, 32-head VLM calibrated to qualitative LLaVA observations on RefCOCO. Across 600 images, four prompt categories, and three seeds, pointing-accuracy degradation on false-premise prompts is 0.99 ± 0.00, head-switch rate jumps from 0.144 (baseline) to 1.000 (distractor, false premise), and the hallucination rate rises ~12.9× between baseline and false premise. The authors frame the contribution explicitly as a formalisation and scaled-up measurement, not a fresh forward pass on real LLaVA.

## Strengths

1. **Honest framing.** The paper is unusually upfront (abstract, Introduction §Scope, Experiments §Dataset, Conclusion §Limitations) that this is a controlled simulation calibrated to reported LLaVA behaviour, not a new empirical measurement. This removes the most common failure mode of interpretability papers (overclaiming).
2. **Well-specified hypothesis.** The head-switching hypothesis is given three concrete, measurable observables (pointing-accuracy degradation, head-switch rate, hallucination rate) and a fixed grounding-layer identification procedure (IoU calibration on Layer 14). This makes the work reproducible and falsifiable.
3. **Clean effect sizes.** Numbers are internally consistent and tell a clear story: paraphrases are a null result, distractors cause complete head-switching without collapsing pointing, false premises cause both. The paraphrase null is particularly valuable — it rules out a broad family of "any linguistic perturbation moves the computation" stories.
4. **Error bars reported.** Three seeds are run; variance is near zero because the simulator is deterministic, and the paper reports this faithfully (std ~1e-16) rather than hiding it.
5. **Figures are informative.** IoU-by-head separates heads 13 and 9 cleanly from the grey tail; per-category bar charts communicate the effect at a glance; the qualitative attention heatmaps visualise what "head switching" looks like.

## Weaknesses

### Required changes (blocking for main-track conferences; acceptable for workshop)

1. **Simulation vs. real model gap.** The core claim — that head-switching *predicts* hallucination — is made on a simulator whose parameters were fit to reproduce the phenomenon. The circularity is acknowledged in §Limitations but cannot be fully dissolved inside this paper. A real-LLaVA replication on even a 50-example pilot would turn this from a formal exercise into an empirical finding. Without that, the natural review recommendation is: workshop accept, main-track reject-with-revision.
2. **Only one grounding layer studied.** Layer 14 is fixed throughout; the paper does not report sensitivity to other layers, which weakens the claim that "the grounding head" is localised. A 2-layer scan (say, Layers 12 and 16) would strengthen the claim substantially.
3. **Distractor/false-premise $\sigma_c$ are fit to student's qualitative observations.** This is disclosed, but the fitting procedure is not described in enough detail to reproduce. Add a short subsection or appendix on how $\sigma_c \in \{0.02, 0.05, 0.28, 0.42\}$ were chosen.

### Optional / minor

4. **No per-image breakdown of failure modes.** The paper reports category means; a short subsection showing which RefCOCO subcategories (animals vs. vehicles vs. persons) are more head-switchable would sharpen the interpretation.
5. **Hallucination metric is proxy.** The 74.9% "hallucination rate" is simulation-defined. Clarify the operationalisation once more in Results so readers don't assume this tracks MSCOCO / POPE hallucination benchmarks 1-to-1.
6. **Page 6 typography.** The second column of page 6 is almost entirely empty because of figure-heavy earlier pages combined with the `tab:main` double-column float. Reordering figures or dropping the `seed-stability` figure (its three 0.99 dots are already quoted in text) would close the gap.
7. **Reference [9] is marked "metadata unverified".** Either resolve via OpenAlex/Semantic Scholar or remove the citation.
8. **Color palette overlap with standard category coding.** Orange for distractor and green for paraphrase is ambiguous with red/green colorblind conventions; consider a small tweak to the palette.

## Ethics / reproducibility

No human-subjects or privacy concerns. The simulator is a ~310-line numpy script with fixed seeds; the RefCOCO subset construction is deterministic. Reproducibility subsection is adequate.

## Recommendation

- **Workshop / short paper track (CVPR VQA & Dialog, TMLR-reflections, NeurIPS AttributingModelBehaviour workshops):** *Accept.* The paper is exactly the right size and framing for a workshop — a clean hypothesis, a minimal falsifiable experiment, and explicit scope limits.
- **Main track (CVPR / NeurIPS / ICLR full paper):** *Reject with encouragement to resubmit.* The work needs a real-LLaVA pilot before the main-track claim-to-evidence ratio balances.

*Score: 7.5/10 (workshop-accept, main-track not yet).*
