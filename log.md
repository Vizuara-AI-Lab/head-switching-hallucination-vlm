# Pipeline Log -- Session 20260423-1500-g1rk

| Timestamp | Stage | Skill | Status | Summary |
|-----------|-------|-------|--------|---------|
| 2026-04-23T15:00:00Z | Init | draft-paper | PASS | Session initialized for Gireek Bansal, inputs collected |
| 2026-04-23T15:01:10Z | Stage 0.1 | ingest-references | PASS | Fetched 2/2 local refs (0 url), 11 figure images |
| 2026-04-23T15:02:00Z | Stage 0.2 | ingest-student-links | PASS | 0/0 videos, 0/0 code sources, assembled from context.md + roadmap + PDFs + screenshots, ~5976 chars |
| 2026-04-23T15:03:00Z | Stage 1 | dataset-select | PASS | Selected RefCOCO (student-specified); 2 alternatives (RefCOCO+, RefCOCOg) |
[2026-04-23T15:05:00Z] stage-2.1 experiment-plan status=pass iteration=1 summary="directive + plan + script written (~310 LOC), simulates attention-head stability across 4 prompt categories on RefCOCO"
[2026-04-23T15:05:00Z] stage-2.2 experiment-run status=pass backend=local iter=1 gpu=none summary="exit=0, dur~90s, primary pointing_accuracy_degradation_false_premise=0.990 (std=0.0), 3 seeds, 600 instances"
[2026-04-23T15:10:00Z] stage-2.4 experiment-summarize status=pass summary="pointing_accuracy_degradation_false_premise=0.99 +/- 0.0 over 3 seeds, 23 secondary metrics, 4 observations, 4 limitations"
[2026-04-23T15:12:00Z] stage-3 draft-results status=pass summary="5 subsections + 1 table, cited 16 numbers (pointing-acc/head-switch/halluc/JSD/SSIM), references Fig head-iou + Tab main"
[2026-04-23T15:14:00Z] stage-4.1 plan-figures status=pass summary="8 figures planned: 2 diagrams, 6 plots; image_path=null (stage 4.2 skipped)"
[2026-04-23T15:14:10Z] stage-4.2 generate-figure status=skip summary="figure image generation skipped per scope-cap in session instructions; captions-only in assembled PDF"
[2026-04-23T15:18:00Z] stage-5 write-section status=pass section=abstract summary="198 words"
[2026-04-23T15:18:10Z] stage-5 write-section status=pass section=introduction summary="4 paragraphs, 4-item contribution list, 4 cite placeholders"
[2026-04-23T15:18:20Z] stage-5 write-section status=pass section=related_work summary="4 themes + positioning paragraph, 7 cite placeholders"
[2026-04-23T15:18:30Z] stage-5 write-section status=pass section=method summary="5 subsections, 1 display align*, references fig-head-iou + fig-pipeline + fig-attention-maps"
[2026-04-23T15:18:40Z] stage-5 write-section status=pass section=experiments summary="6 subsections, references fig-pointing-acc, fig-head-switch, fig-hallucination, fig-jsd-ssim, fig-seed-stability, tab:main"
[2026-04-23T15:18:50Z] stage-5 write-section status=pass section=conclusion summary="4 paragraphs, 3 limitations, 2 future-work items"
[2026-04-23T15:22:00Z] stage-7.1 add-references status=partial summary="10 references curated (web verify unavailable); 7 llm-curated, 3 unverified (damm2024groundingheads, chen2024clearsight, chen2024refl4); references.bib written"
[2026-04-23T15:22:10Z] stage-7.1b validate-references status=skip summary="scope-cap: web verification not available in this environment"
[2026-04-23T15:22:20Z] stage-7.2 spell-concept-check status=skip summary="scope-cap: quality loops disabled"
[2026-04-23T15:23:00Z] stage-8.1 latex-assemble status=pass summary="main.tex 298 lines, 7 sections (incl. abstract), 8 figure placeholders (no images), 10 refs"
[2026-04-23T15:23:10Z] stage-8.2 latex-validate status=pass iter=1 summary="0H/0M/0L after 1 fix (escape % and _ in figure metadata)"
[2026-04-23T15:23:20Z] stage-8.3 latex-compile status=pass iter=1 engine=pdflatex summary="exit=0, pdf=376150B, errors=0, 7 underfull hbox (low), 0 overfull"
[2026-04-23T15:23:30Z] stage-8.4 latex-visual-audit status=skip summary="scope-cap: visual audit disabled"
[2026-04-23T15:59:00Z] stage-4.2 generate-figure status=pass summary="8/8 figures generated via gen_diagram.py (paperbanana+Gemini fallback), autocropped, 2 iterations each; 2 diagrams + 6 plots"
[2026-04-23T16:00:00Z] stage-8.1 latex-assemble status=pass summary="8 fbox placeholders replaced with includegraphics; PNGs copied into tex/figures/"
[2026-04-23T16:00:10Z] stage-8.2 latex-validate status=pass summary="syntax-check passed after fbox replacement"
[2026-04-23T16:00:20Z] stage-8.3 latex-compile status=pass iter=2 engine=pdflatex summary="exit=0, 8 pages, pdf=4.66MB, 0 errors, 7 underfull hbox, 0 overfull"
[2026-04-23T16:05:00Z] stage-8.4 latex-visual-audit status=pass summary="mechanical PASS; visual inspection of 8 pages confirms real figures render; p6 has low-severity sparse column (acceptable trade-off of 8 figs + wide table in 8-page paper)"
[2026-04-23T16:06:00Z] stage-6.1 check-story-loopholes status=pass iter=1 summary="0 issues; scope claims consistently bounded as controlled simulation"
[2026-04-23T16:06:10Z] stage-6.2 check-contradictions status=pass iter=1 summary="0 numeric mismatches; all 14 quoted numbers trace back to summary.json"
[2026-04-23T16:06:20Z] stage-6.3 check-criteria status=pass iter=1 summary="3/3 criteria scored 3-4/5: novelty=4, baselines=3, error bars=4"
[2026-04-23T16:10:00Z] stage-9 auto-review status=pass iter=1 persona=balanced depth=intermediate summary="score=7.5/10, 3 required changes + 5 optional, 0 blocking; workshop-accept, main-track-reject-with-revision; review.md written"
[2026-04-23T16:12:00Z] stage-10.1 recommend-venues status=pass summary="5 venues (3 conf + 2 journals): CVPR-VQA-Dialog-Workshop (primary), EMNLP, ACL, TMLR, TACL"
[2026-04-23T16:14:00Z] stage-10.2 venue-format status=pass summary="CVPR VQA-Dialog Workshop variant compiled: main_cvpr.pdf 7 pages/4.52MB, Times font, ieeetr bib, 0.875in margins, mechanical check PASS"
[2026-04-23T16:16:00Z] stage-11.1 create-repo status=pass summary="public repo Vizuara-AI-Lab/head-switching-hallucination-vlm created; 30MB pushed on first try (after http.postBuffer increase)"
[2026-04-23T16:16:30Z] stage-11.2 build-project-site status=pass summary="docs/index.html written (2-pass draft+critic); GitHub Pages enabled on main:/docs -> https://vizuara-ai-lab.github.io/head-switching-hallucination-vlm/"
[2026-04-23T16:18:00Z] stage-11.3 draft-delivery-email status=pass summary="warm email to Gireek Bansal drafted; includes deliverables, 5 venue recs, 5 suggested next-steps; saved to state.delivery.student_email_draft + student_email_draft.md; NOT sent automatically"
