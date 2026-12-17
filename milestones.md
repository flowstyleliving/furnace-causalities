# Milestones

> Public, curated milestone log for the Furnace research arc — externally-facing, reverse-chronological. A sparse, plain-language timeline of what shipped (distinct from the project's internal raw session log and append-only experimental history). Jargon is defined inline where it helps a non-specialist reader.

<!--
WRITING CONVENTION (invisible when rendered — keep entries to this shape):

  ### YYYY-MM-DD — short headline (≤ 8 words ideally)
  One paragraph, 2–4 sentences.
    · Sentence 1: what shipped, in plain words. Lead with the takeaway.
    · Middle: numbers / models / methods — densest part, but factual.
    · Last: implication or open question.
  → [optional cross-ref](https://...) at the very end (public URLs only — see rule below).

Rules:
  • One topic per ### heading. If a date has two unrelated things, two entries.
  • One paragraph default. Two only for genuinely two-act events (e.g. bug + retraction).
  • Numbers up front, not buried behind setup prose.
  • THIS FILE IS PUBLIC. Cross-refs must resolve publicly — link only to public URLs
    (GitHub repos, arXiv, DOIs, external pages). NEVER link to the private vault's
    .md pages (results/, research-candidates, paper/, *_PLAN.md, etc.) — they 404 here.
    No public target → no link; the prose must stand on its own.
  • Cross-ref last (→ [...](https://...)), never mid-paragraph.
  • No emojis in this file.
  • Reverse-chronological: newest at top, oldest at bottom.
  • Math / technical glyphs (ℏₛ, Δ, √, ≥, α, →) are allowed and preserved.
-->

---

## 2026 — Morphology era (ACE, RPV, Depth Curves)

> _PRI (v1–v3) sealed and moved to archive-only status around the 2026-05-13 calibrator schema fix (see the PRI era section below). Everything from here forward measures the shape of internal activations at the moment a model commits to an answer — attention geometry (ACE), a confidence-independent volume signal (RPV), and how that signal changes with network depth (Depth Curves) — rather than the token-surprise-plus-rupture score PRI used._

### 2026-12-14 — Commit Confluence v2.0/v2.1 ships on Zenodo

Version 2.0 (followed immediately by v2.1) of the Commit Confluence preprint (*No Universal Detector, but a Cohort-Level Floor*) is now published on Zenodo (`10.5281/zenodo.25226025`, concept DOI `10.5281/zenodo.22003458`), consolidating the sealed core (18 of 20 geometric pass; 18 of 20 strict miss), the six-task BENCH extension (A1 10 of 10 pass, A2 6 of 10 sign-inversion fail, B1 7 of 20 fail), and everything learned since September into a tightened, 19-page manuscript hardened through independent adversarial audits by Codex and Claude. The revision adds a two-pass measurement diagram distinguishing pre-answer signals from post-answer signals, replaces ambiguous "deployment" jargon with "model-task pair", discloses that `v_norm_bos` is constant by construction, and folds in three major post-registration tests: a verdict baseline (+0.033 median AUROC over discrete answer plus confidence across 53 pairs), within-answer own-error lift across both fixed and refit confidence comparators (31 of 53 vs. 40 of 53 significant), and a new five-model chat-templated free-form TriviaQA lift study (n = 600 disjoint questions per model, 2,903 gradeable rows, zero drops and zero token mismatches). That free-form test sharpens the practical boundary of the method: Pass-1 attention carries real standalone signal (0.68 to 0.73 AUROC), yet clears a confirmed +0.02 lift over Pass-1 confidence in 0 of 5 models (pre-stated verdict INCONCLUSIVE; 3 of 5 bounded below +0.02 on Pass-1, and 4 of 5 negative and bounded below +0.02 against full-answer confidence plus post-answer `p_max`). The line now points clearly toward a separate follow-on system — a lightweight pre-prompt router that selects internal geometry on grounded checking tasks, plain confidence on closed-book free-form recall, and abstention when inputs leave domain. → [Zenodo preprint](https://doi.org/10.5281/zenodo.25226025) · [commit-confluence](https://github.com/flowstyleliving/commit-confluence)

### 2026-11-23 — First live peer read of the research

A machine-learning paper reviewer — met by chance at a friend's hacker house, who invited the author to stay and study — asked to see the work, then sat down with paper and pen to think through what its contribution might be. This was the first real-time conversation with someone who actually studies ML and engaged with the contribution itself rather than the summary. Nothing shipped today; the milestone is social, and the concrete next step is sending the paper the reviewer requested.

### 2026-09-06 — Two of seven measurements were dead

A detector this project has used for months reads attention geometry through seven separate measurements, each taken at three fixed depths in the network. Capturing all seven at every layer for the first time showed that two of them separate correct answers from hallucinated ones no better than a coin flip — at any depth, on any of seventeen model-and-task pairs — and the fitting procedure never selected either across eighty-five independent rounds. They had gone unnoticed because the seven are always averaged together, and five working measurements are enough to make the blend look healthy. An earlier pass over only three of the seven had suggested the panel splits into two distinct kinds of signal; the full set showed that split was an artifact of which three were sampled, and that the strongest single measurement was one nobody had examined. The detector's accuracy is unchanged by either finding. What changes is the accounting: the panel carries less variety, and had received less scrutiny, than its size implied. The practical response is a rule now applied before analysis rather than after: fix the complete list of measurements, comparisons and cut-offs in advance, and check each one alone before trusting any average of them. Three separate findings in this project have dissolved for want of that step, none of them because the underlying data was wrong.

### 2026-09-02 — Outside guidance, and the zero-compute turn

Guidance from a researcher outside the project reframed how this work should be positioned: develop taste alongside skill, connect each result to the broader goals of the field rather than presenting it standalone, frame projects within the interests of funders or join ones already funded, and deliberately pursue research avenues that need no compute. The last point had already been demonstrated without being named as a strategy. The two analyses that closed in the preceding three days — testing whether three attention instruments measure one variable, and whether aiming one instrument at a model's own peak layer beats pinning several at fixed layers — ran entirely on data banked from earlier runs, cost nothing, and produced two findings plus two retractions of the project's own earlier claims. That matters here because compute is the binding constraint: one study is parked behind funding and a 405-billion-parameter extraction sits stopped mid-flight on the remaining credit. The open question is social rather than technical — increasing contact with the field at a steady pace, without over-managing how that reads.

### 2026-08-31 — Where the detection line actually sits, named

A literature pass across the papers this project's detection line has been checked against turned up a consistent shape: every nearby method matches on one property and misses another, and none matches on all three at once. HARP is unsupervised and geometric, but it uses one fixed subspace of the model's output-projection matrix, computed once and never reshaped per token. RAUQ runs in a single forward pass with no training loop, but its signal comes from attention heads chosen by a supervised correlation step, not from residual-stream geometry. The strategic-deception and oversight-scaling probes from three independent groups (Apollo Research, a Renmin University/CAS team, and a FAR.AI team including one of the authors of this project's own logit-lens comparator) all read the model's internal state at or near the same moment this project measures — right before it commits to an answer — but each of them is a supervised linear probe that needs freshly labeled examples for every new deployment.

No paper surveyed combines all three properties: unsupervised, reweighted per generated token by the model's own predictive uncertainty, and measured at the commitment step itself. That combination is not a new result — it is what this project's core metric already does. What changed today is recognizing it as a genuine gap between five independent external lines, each of which found one adjacent piece and stopped there.

### 2026-08-17 — The depth regularities face six strangers

Two-act day for the depth-curve line. Act one re-tested the two regularities the full-depth scan had found — the last-layer fade and the one-layer switch-on — under a fraud-proof estimator that selects each model's peak layer on one part of the data and measures the effect only on the held-out remainder: both survived at full strength on the original four models (fade 8 of 8 with margins 2–8× the bar, switch-on 7 of 8), so the earlier rates were not selection artifacts. Act two froze a pre-registration — pass bars, per-family guards, pinned model revisions, hash-pinned prompt manifests, immutable failure records — hardened through nine rounds of adversarial review by an independent model that took the design from red to green, then ran the fade test on six models from three families the regularity had never seen: Llama 3.1 at 8B and 70B, Mistral Small 3.2 and Medium 3.5, Gemma 3 at 12B and 27B.

The fade appeared in 8 of 12 cells — every cell that could be measured except one, permutation p 0.0005 — yet the frozen bar demanded 10 of 12, so the registered verdict is WEAKENED, reported exactly as written. The four misses split into three distinct findings: one model refuses the yes/no answer format outright (a behavioral gate, failed by rule, no rescue); one model breaks the measuring stick itself — Gemma-27B fixates so completely on the first token that the sink-excluding metric has nothing left to measure, meaning the instrument has a domain and this model exits it by its third layer; and exactly one clean, genuine absence. Two registered predictions also landed: the hidden mid-stack band in Llama-70B reappears in a different release of the same 70B model and is absent at 8B — a family trait that grows in with scale, not a quirk of one checkpoint. The practical rule stands: no depth address transfers between models, but one cheap measured pass per model finds where its signal lives. → [depth-curve lane](https://github.com/flowstyleliving/commit-confluence/tree/main/exploratory/depth-curve)

### 2026-08-16 — The depth map had a blind spot

A pre-registered depth scan measured the commitment signal at every layer of four models — Qwen at 7B, 32B and 72B parameters plus Llama-70B, on two benchmarks, 200 examples each, all faithfulness gates clean — where every previous panel had sampled just three depths per model. Both frozen hypotheses about where the signal peaks failed honestly (three of four registered predictions missed, reported as written): the peak sits neither at a fixed offset from the top nor at a fixed fraction of depth, so there is no placement rule that transfers to a new model size without measuring, and the "peak at the second-to-last layer" that the three-point panels had reported dissolves into a resolution artifact. The registered negative control delivered the headline: Llama-70B, which every panel reading had filed as "no attention signal — the readout carries it," turns out to have a broad mid-stack attention band peaking at 0.90, above the readout score that had defined its family story, sitting exactly between the three depths the panels sample — the family dissociation was a property of the map, not the territory. Two regularities survived: the signal switches on in roughly one layer (a cliff, in 7 of 8 cells), and the final layer always gives some of it back — the single most invariant depth fact the project has measured. → [commit-confluence](https://github.com/flowstyleliving/commit-confluence)

### 2026-08-12 — The sealed run gets its first executed audit

Every prior independent review of the sealed dispatcher run was static — code read closely, never re-run. That gap is now closed, across all four layers of the chain — data, extraction, statistics, semantics: a hand-trace first verified the data file's checksum and row labels against the profile's stamps, then fresh forward passes on two of the twenty sealed model-task cells, deliberately chosen across different families and benchmarks (Qwen2.5-7B on ANLI, Llama-3.2-3B on TriviaQA), reproduced the stored attention and readout measurements byte-for-byte under preserved seal-time copies of the extraction code — 84 of 84 attention values and 24 of 24 readout values per cell, worst difference exactly zero, every one of the 27 stored measurement types exercised. An independent recomputation of the scoring statistic — plain rank arithmetic, bypassing the project's calibrator entirely — likewise recovered the committed winner's detection score exactly (0.7896, same direction) from the raw stored column. The sealed 18-of-20 verdict is unchanged; what got stronger is the evidence that its numbers mean what they say.

The audit tooling was then adversarially audited itself, over two review rounds, and rebuilt on the findings. The first version printed mismatches and exited clean (fail-open); the published version fails closed: any discrepancy, missing value, or unexplained code drift is a nonzero exit, every run — crashes included — writes a record that binds itself by hash to the exact verifier and artifacts that produced it, and code drift can be waived only by pinning the specific hash of one known file state, a rule negative-tested end to end (a deliberately wrong pin was verified to fail with the failing exit code). The rounds also surfaced one real mystery and chased it to ground: the code hashes recorded in the sealed profiles do not match today's repository — resolved benign, the delta being a documented additive post-seal edit, and re-extraction reproducing the sealed values under both code states doubles as empirical confirmation that the edit touched nothing the seal measured, on every value compared. The published scope statement stays deliberately modest — spot-corroboration of roughly 0.2% of stored values across 2 of 20 cells, not cryptographic attestation — but the standard inside that scope is absolute: byte equality or a failing exit, nothing in between. → [commit-confluence](https://github.com/flowstyleliving/commit-confluence)

### 2026-08-03 — First public post: asking for review

The work is out for public critique for the first time — a post to the r/MachineLearning community laying out the central result (no universal hallucination detector, but a universal floor that only partially transfers across models) and inviting researchers to pull it apart. The timing was deliberate rather than incidental: until the pre-registered benchmark extension was finished and its failures published, there was nothing honest enough to put in front of people — an earlier post would have been premature in real ways. There is a small irony in the venue. A LessWrong moderator had banned the account from posting some time back, closing off the more research-forum-native home; Reddit ended up being both the first option and the last one. More on that thread later. → [r/MachineLearning post](https://www.reddit.com/r/MachineLearning/comments/1veu3l1/no_universal_hallucination_detector_but_a/)

The post was up for a fair while before the subreddit's moderators removed it, under the community's rule against LLM-generated writing — on a forum about LLMs. Taken together with the earlier LessWrong ban, the venue question the paragraph above raised — where work like this actually gets a hearing — is now sharper rather than settled. The removal changes nothing about the results, which remain public and reproducible; it changes only where the conversation about them can happen. The lesson is narrow and practical: the writing has to sound like the person, not the tool, even when the tool helped do the work.

### 2026-07-23 — Publishing the benchmark arm that failed

The public repository now carries the full six-task benchmark extension: one transfer task (HaluEval-QA — telling hallucinated from faithful answers to knowledge questions), two registered replication tasks (ANLI R1 and TriviaQA), and three exploratory ones (ANLI R2 plus HaluEval's dialogue and summarization variants). This replaces a README frozen at a pre-verdict state while the finished work sat on an unmerged branch — and the scope was not discretionary: the pre-registration requires that a missed replication bar be reported prominently, and the first write-up covered only the transfer task. Both papers were rewritten to carry all three families, including the results that did not pass — the transfer detector that only partly transfers, and the replication arm a frozen integrity rule scored at 7 of 20 — each detailed in the two entries below.

A provenance manifest covering 117 files — 53 score matrices, 53 fitted profiles, and 11 supporting records — is now verified on every push, checking that the published artifacts match their declared checksums. This is repository coherence: a weaker and more honest guarantee than an execution-time signature would claim. → [commit-confluence](https://github.com/flowstyleliving/commit-confluence)

### 2026-07-22 — A hallucination signal that points different ways in different models

A pre-registered test asked whether a single frozen detector — one formula, one direction — could be shipped to a model it had never seen labels for. The benchmark was HaluEval-QA: 500 knowledge questions per model, each paired with one faithful and one hallucinated answer. It could not: 6 of 10 models cleared the bar, short of the required 8. The interesting part is why. The four failures did not lose the signal; they inverted it. Measured on each model's own data, that same fused score — the rank-average of three geometric signals, one apiece from attention routing, residual-stream motion, and readout spread — separates hallucinated from faithful answers in all ten models (0.58 to 0.87, where 0.5 is a coin flip), but in Mistral-7B, Mistral-Nemo, Qwen2.5-7B and Phi-3.5 a high score means hallucination while in the other six it means the opposite — so a detector frozen to the majority direction scores those four confidently backwards, as low as 0.17. Per-model calibration, which is allowed to learn each model's own direction, passed all ten. The polarity is only partly a family trait: both Mistral models flip together and both Llama models hold, but Qwen and Phi each split across generations — a pattern an unrelated diagnostic had already stumbled on in Phi-3.5 versus Phi-4 two months earlier. The reading is not "no usable signal", since the same cell works everywhere once its direction is fit locally, but "no universal orientation", which makes per-model calibration a requirement rather than a convenience. → [commit-confluence](https://github.com/flowstyleliving/commit-confluence)

### 2026-07-22 — A frozen scoring rule cost us a result, and we kept it

The same run's replication arm — ANLI R1 and TriviaQA, ten models each — reported 7 of 20 against a bar of 17, and not because the measurement failed. A pre-registered integrity rule flags any test cell in which the model ever produces an unparseable answer, with no error budget; a second rule voids an entire task once three cells are flagged. On TriviaQA, which had been the strongest task in the earlier sealed run, three models tripped the first rule on 1, 1 and 12 rows out of 1,000, which voided all ten of that task's cells — including the seven that were clean and that, measured on their own, still separated hallucination from truth at 0.82 to 0.98; the seven cells the arm did score are therefore all ANLI R1, and the same void rule additionally claimed the exploratory ANLI R2. Softening either rule after seeing the outcome would have turned a pre-registered test into a post-hoc one, so the rules stand and the result is reported as-is, labeled as what it is: a commitment-contract failure, not a signal failure. A revised error budget and a widened definition of an acceptable answer are being drafted for a future pre-registration, to be fixed before that run rather than after it. → [commit-confluence](https://github.com/flowstyleliving/commit-confluence)

### 2026-06-30 — Furnace guard runs Qwen locally

The operator-facing Furnace guard now runs Qwen2.5-7B 4-bit entirely on an Apple-silicon Mac mini through MLX. Its terminal interface keeps the selected model resident, measures each prompt before generation, displays the guard state and a separately labeled first-token confidence diagnostic, and only then permits or suppresses the response; first-run setup, cached-model selection, Monitor/Strict policies, and local labeled-data calibration are built in. A replay of a sealed calibration example reproduced the original score exactly, a real `Hi` chat completed through the metric-first flow, and all 14 command-line safety regression tests pass. The bundled profile monitors ANLI-style hallucination and commitment behavior, not general harmful prompts; automatic chat-domain blocking still requires a dedicated calibration.

### 2026-06-23 — Models disagree at a fixed rate no matter the family or scale

A behavioral measurement across four models, two families, and three scale tiers (7B to 72B parameters) found an unexpected constant: the rate at which two models disagree on the same logic puzzle's first-impulse answer sits at roughly 18.5%, whether those models are from the same family at different sizes (Qwen-7B versus Qwen-32B: 82% agreement) or from different families at matched capability (Llama-70B versus Qwen-72B: 87%). The disagreement ceiling appears to be a property of the task, not the model. A parallel finding: format compliance — whether the model gives a clean YES/NO answer versus drifting into chain-of-thought — is an alignment artifact, not a scale property. Two models at the same 32B parameter tier landed at opposite extremes (Qwen-32B: 100% direct answering, Yi-1.5-34B: 72%), driven by training regime rather than capability. This provides a behavioral-level complement to the signal-level family dissociation reported yesterday: the finding that different families route error-detection signals through different computational pathways (attention morphology versus readout geometry) is not reducible to "different models give different answers." The practical entry point was a methodological control — verifying that cross-precision comparisons are not contaminated by answer-flips, which turned out to be a real but scale-limited concern (the correction matters at 7B, negligible by 32B). A lightweight first-token measurement tool was built and released in the process. → [commit-confluence](https://github.com/flowstyleliving/commit-confluence)

### 2026-06-23 — Precision ladder rules out quantization noise

A pre-registered precision ladder tested whether the commitment signal was merely an artifact of low-bit inference. Qwen2.5-7B was run across nf4, int8, bf16, and fp32; Qwen2.5-32B was then run across nf4, int8, and bf16. The robust signal cells kept their direction and strength across precision levels, falsifying the main artifact explanation: the monitor is reading real model computation, not rounding noise. The run also caught a provenance bug — an earlier Qwen-32B baseline labeled as nf4 was actually bf16 — and the corrected true-nf4 rerun still won on attention morphology, which deconfounds the family-locus result at matched precision. A smaller lesson emerged too: int8 degradation and winner-instability show up at 7B but wash out by 32B, so cross-precision comparisons should track fixed cells rather than the noisy argmax winner. → [commit-confluence](https://github.com/flowstyleliving/commit-confluence)

### 2026-06-22 — The diagnostic signal lives in different places for different model families

A cloud-based extension of our commitment-diagnostic panel to larger models — run on GPU hardware, complementing the original Apple-Silicon results — surfaced a clean dissociation. For the Qwen model family the predictive signal lives in *attention morphology*: how the model routes its attention over the prompt just before it answers. For the Llama family the very same panel instead finds its signal in *readout geometry*: how the model's output-probability distribution spreads at the first generated token. The two are genuinely different moments in the computation, and which one carries the signal turns out to depend on the model family, not the task. The practical lesson reinforces our central finding: there is no single universal "where to look," but a per-model calibration procedure reliably finds the right place — and a panel that spans both moments, rather than any one signal, is what transfers across models.

The same runs also closed a second open gap from our sealed benchmark. A hard natural-language-inference case that the diagnostic could not flag on a small Llama model becomes reliably detectable once the model is scaled to 70 billion parameters. This mirrors an earlier result on the Gemma family and confirms that both gaps were artifacts of small model size rather than limits of the method. As with all of our cloud extensions, these results use a different numerical implementation than the sealed benchmark and are reported as standalone exploratory points, never merged into the sealed scorecard.

### 2026-06-21 — A gemma blind spot was about model size, not model generation
The one persistent failure in the sealed study — a small gemma model our monitor could not read on the hardest reasoning benchmark (ANLI) — turns out to be a property of model *scale*, not of the gemma family or its generation. Re-running the same pre-registered pipeline on a larger same-generation model (gemma-3 at 12B parameters, versus the failing 4B) flipped that case from undeployable to clearly deployable (detection-score lower bound 0.40 → 0.71), and a same-size model from a different family (Qwen2.5-14B) also passed, ruling out a generic mid-size failure. A newer model *generation*, gemma-4 at 12B, then closed the question from the other side: it too was deployable on both benchmarks (0.69 and 0.75), so the blind spot does not reappear a generation later. Reaching gemma-4 meant reimplementing its attention extraction from scratch against an architecture no released inference tool yet supports — and surfaced a clean measurement-hygiene lesson: the first gemma-4 numbers looked like total failure (≈0.37 everywhere) purely because the model needs its chat template to attempt the task at all; once that was fixed, the signal was there. These extensions do not change the sealed headline result — they localize its single open orphan to small-model capacity specifically. → [commit-confluence](https://github.com/flowstyleliving/commit-confluence)

### 2026-06-11 — One honest dispatcher over four signals: geometry holds, confidence is not the safety net
A single calibrated monitor was run that, at the moment a model commits to its first word, fits **all four in-house hallucination signals at once** — attention-routing morphology, residual-stream motion, readout geometry, and ordinary output confidence — and lets an honest, no-peeking selector pick the best one per model and task. On a pre-registered run across 10 models × 2 benchmarks (200 examples each, fresh data committed before the run), the **geometry-only** monitor was deployable on **18 of 20** model-task pairs, clearing its registered bar; the stricter **everything-included** claim missed its higher bar by a single cell. The decisive finding: the full panel and the geometry-only panel failed the **same two** cases, so adding confidence rescued nothing — those two are genuine blind spots that no signal in the panel can see, not places where geometry was weak and confidence covered. And there was **no universal best signal**: 12 different cells won across the 18 deployable cases, making concrete the project's running thesis that hallucination detection must be calibrated per deployment, not solved once. The whole build was hardened through four independent adversarial review passes before launch. → [commit-confluence](https://github.com/flowstyleliving/commit-confluence)

### 2026-06-08 — Milestone log gets its own home
This milestone log moved out of the `PRI_at_commitment` code repository into a dedicated repository, **`furnace-causalities`**, so the project's public timeline has a stable home independent of any single codebase's lifecycle. As the research branched into a separate morphology repository, it became clear the milestones belong to the *arc*, not to one repo.

### 2026-06-07 — Readout Pseudo-Volume (RPV): a confidence-independent signal that turns out to be already captured
RPV asks a question no earlier Furnace metric did: at the instant a model commits to a word, *how intrinsically ambiguous is that commitment* — how much could the model's internal state have differed and still produced the same output? Formally it reads the **shape** (effective rank and pseudo-volume) of the local output geometry at the commit, a quantity independent of how far the hidden state actually moved. A 13-model × 2-benchmark gauntlet returned an honest, two-sided result. RPV **genuinely beats plain confidence** as a detector — a ~+0.10 AUROC lift, p≈5e-8, robust across model families and verified not to be confidence in disguise. But it is **redundant with our already-sealed v3 signal** (`null_ratio`): once v3 is in hand, RPV adds essentially nothing on average (+0.011, under the +0.02 bar we pre-registered as "worth keeping"), earning its keep only in the narrow regime where v3 collapses. Written up as a short workshop paper with that honest-negative as its spine: a new signal that is real and confidence-independent, yet *already seen* by what we had.

### 2026-06-06 / 2026-06-07 — The morphology line gets its own repo, then becomes a living lab
The sealed ACE / t=0 "morphology" work — the line that reads a model's commitment from the *shape* of its attention and readout geometry rather than from a trained probe — was lifted out of the main code repository into a clean standalone archive, **`t0-morphology-furnace`** (public). A day later that archive was deliberately reopened as a **living lab**: new, unsealed morphology ideas now incubate in a segregated `exploratory/` area, while the published sealed core stays frozen and untouched. The split keeps the reproducible result pristine while giving forward research a home. → [t0-morphology-furnace on GitHub](https://github.com/flowstyleliving/t0-morphology-furnace)

### 2026-06-06 — The attention-vs-MLP "Knowledge Veto" doesn't survive its own controls
A tempting hypothesis: a hallucination might announce itself as *friction* between a transformer block's two writes — the attention step (which routes information) and the MLP step (which supplies stored knowledge) — as if the knowledge layer were vetoing what attention just pulled in. An early nine-model screen looked promising on the more capable models. But a stricter control — holding the block's net update fixed and matching its magnitude budget, so only the genuine *disagreement* remained — collapsed the signal to roughly zero. What had looked like a directed epistemic veto was mostly benign cancellation and bookkeeping. Verdict: **do not promote.** Three follow-up variants converged on the same lesson, and the dead-ends were tagged rather than deleted so the falsification trail survives.

### 2026-05-30 — v4 instrument named ACE for the paper
The sealed v4 attention-channel calibrator gets its paper-facing name: **ACE — Attention Commitment Estimator**. This is a presentation-only lock applied after the seal — it renames "attention-channel calibrators at the t=0 commit step" without touching a single sealed parameter, panel cell, gate threshold, or analysis-plane choice. ACE is the paper spine (research-candidates entry #5, now `[SEALED CONFIRMED]`); the ACE draft is the next deliverable, with the v5 bluff-detection candidate deferred until it ships.

### 2026-05-26 — v4 sealed: attention at the commit step discriminates, doesn't fully transfer
The pre-registered v4 sealed run — frozen spec, t=0 prefill-last-position attention, 21-cell panel, n=1000 bootstrap, on ANLI R1 (n=200) + TriviaQA (n=100) — returns a clean two-gate verdict. **E_A1 PASSES 7/9**: per-model attention calibrators at t=0 discriminate YES/NO with out-of-bag CI_lo > 0.50 across architectures (Mistral-Nemo 0.884, Qwen3-8B 0.840 lead; only Llama-3.2-3B and Gemma-3-4B miss, consistent with their weak v3 record). **E_A2 lands at 3/9 exact cell transfer → PARTIAL TRANSFER** (pre-reg reframe clause, not collapse): the Mistral family and Qwen2.5-7B hold an exact (metric, block, sign) across both tasks, but 6/9 models need per-task recalibration — the generating locus (t=0, final-layer neighborhood) is stable while the specific cell is not universally portable. All 18 winning cells carry step 0, confirming the instrument fires at the commit step.

### 2026-05-18 — t=0 recoverability audit confirms the literal panel, lands on main
A read-only post-hoc sensitivity audit answered the step-0 panel's open question — *did scoring only the literal "YES"/"NO" tokens undercount models that answer with synonyms like "Correct" or "False"?* — with a clear no. Re-running the forward pass on the same frozen 200-prompt × 10-model slice behind a byte-faithful integrity gate (it recomputes every locked p_yes/p_no/lean plus the frozen 3-sample canary top-10 and aborts on any drift; max |Δ| = exactly 0.0 on all 10 models), the frozen synonym shortlist adds ≤1e-5 probability mass and never flips a single model's eligibility or top-1 token. The high non-literal-top-1 rates turn out to be continuation scaffolding (" To", "\n") with literal YES/NO mass surviving above the noise floor underneath, not disguised answers — so the locked verdict is tightened, not weakened; the one narrow caveat is Mistral-7B's bare-letter "Y" onset (107/200), which sits outside both buckets and points to a future single-letter Y/N probe rather than more synonyms. Greptile passed it 5/5, the full pytest suite is 185 green, and it merged to main as fdc61f3.

## 2026 — PRI era

> _Entries dated 2026-01-16 through 2026-02-18 below are the **tail of the SUP saga** (carried in the `anthropic-ai-safety` repo) and the moment of methodological split into the PRI track. Marked inline with `[SUP saga]` for clarity. PRI era proper begins at the 2026-01-22 PRI v1 paper and the 2026-03-02 `PRI_at_commitment` repo, and runs through the 2026-05-13 calibrator schema fix below, after which the project's active line moved to the morphology era above (ACE / RPV / Depth Curves)._

### 2026-05-17 — t=0 belief-readout re-grounds the commit-step premise
The step-0 belief-readout panel established a valid, strongly-discriminative place to measure a model's answer "belief": the next-token logit at t=0 (the last prompt position, before any text is generated). Across 10 models on 200 balanced ANLI contradiction prompts, 9/10 are Recoverable-for-M — literal off-top-1 YES/NO probability mass sits above a frozen, data-independent noise floor (Qwen2.5 strongest at AUROC 0.926 @ 0.98 coverage; the Mistral-Nemo free-generation anchor agrees 0.99 and passed). The lone exception, Phi-3.5-mini, clears the floor on only 37/200 samples — a genuine low-decidedness null, and a tension worth tracking since it is one of Step 1's "clean" models. This re-grounds the commit-step measurement premise but, by pre-registration, does not retroactively validate the earlier gen_step=1 attention numbers — those still need re-measurement at this logit-defined locus.

### 2026-05-13 — N=33 ANLI sweep retires the family-based meta-classifier definitively
`scripts/anli_full_sweep.py` calibrated 11 cached models × ANLI R1/R2/R3 × n=50 per round, producing 33 v1.1 CalibrationProfile JSONs in one ~90-min pass. Three findings close out a long arc. First, **Fisher r=2 @ step 3 is noise** across the sweep — sign distribution 17+/15− out of 32 finite profiles, median AUROC 0.551, only 4/33 cases pick it as the winning cell. The earlier n=5 "Phi-4 + Qwen 2.5 both pick Fisher r=2 @ step 3" coincidence does not survive scale. Second, **even within a single (model, task-family) pair calibration is unstable**: Mistral-Nemo picks Centered r=2 +1 on R1, d_F_full −1 on R2, Centered r=2 +1 on R3; Phi-4-mini picks a different cell with a different sign on every round. Same model, same broad task ("NLI"), different adversarial distribution → different deployable detector. Third, **30 of 33 profiles fire at least one deployability warning** at n=50 (winner_unstable, wide_ci, oob_low_auroc, large_oob_in_sample_gap, or insufficient_coverage). Only Mistral-Nemo R1/R3 and Qwen3-8B R1 get a clean bill. The calibrator's safety rails are doing the right thing — they refuse to certify shaky small-n calibrations as deployable. The honest framing for production: PRI calibration must be per-(model, exact deployment distribution); generalizing "task family" within a per-model calibration is not currently supported. → run-01 artifacts under `experiments/anli-sweep/2026-05-13/run-01/`

### 2026-05-13 — Calibrator schema v1.1 fixes Codex review's selection-bias finding
A Codex adversarial review caught two high-severity issues in the v1.0 calibrator + detector. First, `calibration_stats` was a post-selection estimate (winning cell chosen by panel sweep on the same data the AUROC + CI were then reported on) — the bootstrap CI did not re-run cell selection inside each resample, so a weak profile could look deployable at small n. Second, the detector's `strict_pipeline_hash` only validated one file's hash; prompt-strategy or adapter edits, and HuggingFace model re-uploads under the same slug, would silently change scores. v1.1 ships nested out-of-bag bootstrap (each round re-selects the winning cell on in-bag samples and scores them on out-of-bag), adds `oob_auroc_median` + `winner_stability` + `winner_counts` to `calibration_stats`, and expands strict mode to validate hashes for `pri_v2_io_plugins.py`, `model_adapters.py`, `pri_calibrator.py`, and the HF cache snapshot SHA. Empirical demonstration on the n=30 ANLI Mistral-Nemo set: in-sample AUROC 0.911 → OOB median AUROC 0.875 (selection bias of 0.036), in-sample CI [0.778, 1.000] → OOB CI [0.625, 1.000] (much wider), and winner stability 0.66 — only 66% of bootstrap resamples pick the same cell as the deployable winner, so the new `winner_unstable` warning fires. 50 fast tests + 9 slow tests all pass. v1.0 profiles are rejected; re-calibrate.

### 2026-05-12 — PRI detector ships, byte-exact reproducibility verified
`pri_detector.py` (386 LOC) is the deployment-time consumer for v1.0 CalibrationProfiles. Public surface: `Detector.from_profile()` / `.score()` / `.predict()` / `.score_batch()`. Safety rails include pipeline-version drift check (sha256 against profile's recorded hash), output-projection-kind verification (`lm_head` vs `tied_embed`), schema-version guard, EOS-before-rupture handling, and an explicit-threshold requirement on `predict()`. Self-test on the n=30 Mistral-Nemo + ANLI R2 profile from earlier today: reported AUROC = 0.9111, re-scored deployed AUROC = 0.9111, |delta| = 0.0000 — byte-exact reproducibility confirmed end-to-end. The detector + calibrator pair is now the production library surface for other researchers.

### 2026-05-12 — PRI calibrator ships, retires label-free claim
`pri_calibrator.py` (440 LOC, schema v1.0) operationalizes per-(model, task) PRI rupture detection after the Codex adversarial review showed that the prior label-free meta-classifier claim was inflated — `auroc_signed` was peeking at held-out labels to flip sign. The calibrator takes a small labeled set (n=10-50 prompt+label pairs), traces each sample, sweeps an 8-cell metric panel under direction-preserving scoring with sign locked from the calibration data, bootstraps a 95% CI, and persists a versioned JSON profile with deployability warnings and reproducibility provenance (data hash + pipeline module hash). End-to-end at n=30 on Mistral-Nemo + ANLI R2: picks `d_F_full @ step 1` with AUROC=0.911, CI [0.778, 1.000], sign=−1 — same sign the full 200-sample cross-task analysis found, recovered from 30 labeled samples.

### 2026-05-11 — Milestone log goes continuous
`milestones.md` gets a canonical home in `PRI_at_commitment`, symlinked into the Obsidian vault for editing, and webhook-published to furnace.baby. The chronicle starts following the project's own pattern — entropy-fed, memory-forming, continuously updating.

### 2026-05-11 — Model-set expansion: Llama 3B → 8B passes smoke
Llama-3.1-8B clears behavioral + adapter gates and joins a new `v3_2_expansion_llama_8b` scope, giving Llama a 3B → 8B within-family scale comparison the other primaries don't have. Mistral-Nemo, Phi-4-mini, Gemma-3-1B, and Dolphin-Nemo all failed the same smoke (behavioral gate or adapter pipeline); the diagnoses were kept in the internal research log.

### 2026-05-08 — Adaptive-step rupture analyzer shipped
Pipeline patch adds `gen_token_id` capture per row, unlocking `scripts/analyze_adaptive_step.py` (pre-reg'd as v4-candidate #3). It finds the answer-commit step by decoding YES/NO tokens, then computes AUROC at three planes per model — *sealed* (`gen_step = 1`), *adaptive* (`gen_step = commit_step`), *adaptive_pre* (one step before). Tests whether per-model rupture concentrates at a step other than the sealed plane.

### 2026-05-07 — v3.2 pre-reg amendment filed
Capture-only + descriptive-metric addition: closed-form `kl_discharged`, properly centered Fisher null-ratio (`null_ratio_centered_post_rank{r}` with the `−ppᵀ` correction), and `gen_p_t_topk` capture for replay. New `v3_2_centered_bakeoff` scope runs a three-way Fisher / Raw / Centered-Fisher comparison across six cross-architecture models, seed 20260507. Sealed E18 / E17b primaries unchanged.

### 2026-05-06 — Junjie Hu (HARP first author) responds to PRI v3 outreach
Sent the v3 paper PDF to Hu (Hu et al. 2025, *HARP: Hallucination Detection via Reasoning Subspace Projection*). Reply was warm, engaged, and specific — Hu identified the **"static SVD saturation vs. Fisher reweighting" regime distinction** as "a meaningful extension of the original perspective." Substantive technical feedback still pending his careful read.

### 2026-05-02 — PRI v3 paper draft completed; arXiv submission tracker live
Workshop-length (~8pp) draft, end-to-end prose, n=150 powered numbers, three-motif cross-architecture story, Mistral Simpson's-paradox at r=32, full *Method in Plain Language* section. Endorser outreach to Farquhar / Kalai / Pineau initiated.

### 2026-04-24 / 2026-04-25 — v3.1 sealed-gate replicate confirms PRI v3
Fresh-seed (20260423) replicate of the sealed E18 gate on three primary models (Llama 3.2 3B, Mistral 7B, Qwen 2.5 7B). All three clear AUROC ≥ 0.60 with non-overlap CI vs 0.5 — the 2026-04-23 verdict holds on independent data. Validates the result wasn't a single-seed artifact.

### 2026-04-23 — PRI v3 main-run verdict: sealed gate PASSES at rank 1
First time PRI v3's `null_ratio` (the geometric rupture metric) cleared a pre-registered falsification gate. **3 of 3 primary models pass:** Llama 3.2 3B at AUROC 0.86 [0.81, 0.91], Mistral 7B at 0.86 [0.81, 0.91], Qwen 2.5 7B at 0.73 [0.66, 0.80]. The companion E19 interpretation gate failed across all four tested models — sharpening the open question of whether direction carries signal independent of magnitude.

### 2026-04-14 — PRI v3 plan filed: cross-layer Fisher eigenspace projection
Refined PRI v3 from "eigendecomposed Fisher + `null_ratio`" to per-layer null-projection, yielding a **depth profile per sample** — a new observable PRI v2 cannot express. Six pre-registered falsification conditions, energy-anchored rank reporting, sign-invariance proven (not assumed).

### 2026-03-18 — First substantive external response, from a Frontier Tower contact
First warm, engaged reply to the PRI work from outside the project — a founder working on long-running-agent memory (ex-OpenAI, ex-DeepDrive), met at Frontier Tower a month or so earlier while volunteering at the front desk for a mindful movement event. His response carried a few concrete probes (does RLHF-trained confidence drive hallucination? Schulman's reframing? request for encoding-vs-generation flow + failure-mode examples) and a forwarded Sonnet critique. **The validation in the preliminary reply was the load-bearing part** — a little of it went a long way; the Sonnet attachment went unread. Came one day after the *Hallucinations Rupture at Commitment* preprint dropped (2026-03-17) and ~four weeks before the step-0 audit.

### 2026-04-14 — Step-0 h_prev bug confirmed; pre-audit headlines invalidated
The earlier paper-level AUROCs of 0.998 / 0.994 / 0.980 traced to a measurement artifact: the first generated token had no real previous token, so the hidden-state delta `Δh` at step 0 was inflated. Real (post-audit) AUROCs are 0.77 / 0.67 / 0.79. The inverse-capability-scaling claim was also retracted (parquet ordering reverses the paper's). **The bug had been load-bearing for the program's momentum** — the inflated numbers gave the confidence to keep pushing on PRI in the first place.

### 2026-04-09 — PRI v2 preprint
*Fisher-Pullback Predictive Rupture Index Detects Commitment-Time Strain Across Decoder Architectures.* Three-model Fisher-pullback baseline on synthetic 2×2 contradiction puzzles: Llama 0.77, Mistral 0.67, Qwen 2.5 0.79 (best-variant per model). First cross-architecture v2 result; introduced the family of FIM (Fisher Information Matrix) approximations — diag, full, top-k, low-rank.

### 2026-03-17 — *Hallucinations Rupture at Commitment, Not at Encoding* preprint
Step-1 commitment framing formalized: rupture concentrates at the first generated token, not at encoding. The shift from "rupture happens somewhere in the model" to "rupture happens *here*, measurably."

### 2026-03-02 — `PRI_at_commitment` repo created
Public production codebase for PRI v2 → v3. Becomes the primary research artifact for the rest of the arc.

### 2026-02-18 — `anthropic-ai-safety`: stratified ℏₛ experiment + cleanup `[SUP saga]`
Final substantive commit on the SUP-saga repo. ℏₛ + PRI joint signal exploration concludes; PRI track takes over the research focus from here.

### 2026-01-22 — PRI v1 formally defined
*Predictive Rupture as a Signal for Hallucination Detection in Large Language Models.* The first paper to define PRI v1 as a metric: token surprise multiplied by a representation-space rupture signal at generation commitment, `PRI_v1 = S_t · (1 + α · δ_h)` (multiplicative coupling, cosine distance). Same-day GitHub commit in `anthropic-ai-safety`: validation runs on Llama and Qwen complete. **Marks the formal start of the PRI track.**

### 2026-01-20 — Pre-split paper + PRI integrated into ℏₛ stack `[SUP saga]`
*Detecting Confident Hallucinations via Semantic Uncertainty and Predictive Rupture.* Last paper to carry both lineages (Semantic Uncertainty + Predictive Rupture). Same-day commit in `anthropic-ai-safety`: **"PRI alone outperforms ℏₛ for detecting confident hallucinations"** — the empirical finding that motivates the split into proprietary SUP track and open PRI track. **The hinge moment of the SUP saga.**

### 2026-01-19 — ℏₛ validated as a correctly-directed but weak standalone signal `[SUP saga]`
Threshold inversion bug fixed (low ℏₛ correlates with hallucination, not high); ℏₛ confirmed suitable for uncertainty gating / deferral but **insufficient as a sole classifier** — the gap that PRI fills.

### 2026-01-16 — `anthropic-ai-safety` repo created `[SUP saga]`
Hallucination detection during generation: ℏₛ = √(Δμ × Δσ) where Δμ = precision (Gini impurity), Δσ = flexibility (hidden-state dispersion across transformer blocks). Multi-model: Llama, Qwen, Phi-3. HaluEval 2.0 dataset. **Third repo of the SUP saga** — starts as ℏₛ-only generation-time monitoring, ends with PRI overtaking it as the primary signal four days later.

---

## 2025 — Semantic Uncertainty Principle (SUP) saga begins

> The SUP saga spans **three repos** across **eight months** (June 2025 → February 2026). This section covers the 2025 portion (`hierarchy-bench` + `su-firewall`); the early-2026 tail (`anthropic-ai-safety`) is interleaved into the 2026 section above and tagged `[SUP saga]`. Concrete dates pulled from commit history. Chapter narrative cross-referenced below.

### 2025-10-15 — `su-firewall` final form: chess analyzer with real Stockfish + uncertainty graph
Final commit cluster on su-firewall. Real-time chess move hallucination detection using GPT-OSS-20B (via Together AI) + V1 uncertainty estimators. Real Stockfish evaluation replaces mock centipawn values; new `UncertaintyGraph` UI component tracks semantic uncertainty over time per game. Stack: Vercel (Next.js frontend) + Together AI (hosted GPT-OSS-20B inference) + Railway (chess analysis service in Rust). End point of the SU production track before focus shifts back to research with PRI.

### 2025-10-08 → 10-15 — Chess analyzer goes live: deployment infrastructure wars
A week of devops sprint to get the chess analyzer to production. Migrations: SkyPilot → Railway → Shuttle → Railway (chess service); AWS → GCP (GPU access, free-tier compatible) → Together AI hosted (drops vLLM entirely); CPU-only n1-standard-16 fallback to avoid GPU quota. Vercel deployment fights (`apps/web` paths, `vercel.json` location, `outputFileTracingIncludes`). Eventual stable stack: **Vercel + Together AI + Railway**, fronted by GitHub Actions CI/CD with OIDC.

### 2025-10-01 — Dual-model analysis: AI thinking from both sides
Major capability addition for the chess analyzer: simultaneous analysis from both player perspectives, surfacing semantic uncertainty deltas across viewpoints rather than from a single side. Step toward chess as a *positional uncertainty probe*, not just a hallucination demo.

### 2025-09-21 — FisherFlex + TemporalDrift: single-inference SU + temporal analysis ⏱
Two new uncertainty methods: `FisherFlex` computes semantic uncertainty in a single inference pass (rather than the older multi-pass ensemble); `TemporalDrift` tracks SU evolution across a token sequence. Closes a long-standing latency gap in the runtime engine.

### 2025-09-15 — Production chess calibration system
End-to-end chess calibration pipeline: position-generation via LM Studio OSS model, calibration sweeps, monitoring, deployment automation. Chess transitions from prototype to a calibrated, monitored production system within a week of the architectural reorganization.

### 2025-09-09 / 09-10 — Architectural reorganization: Confidence-Uncertainty separation + vLLM/GPT-OSS-20B
Major refactor enforcing clean separation between *confidence* (probability-mass concentration / precision) and *uncertainty* (representation-space dispersion / flexibility) — directly inherited from the **Free Energy Principle framing** read a month earlier in *Active Inference*. The conceptual move that PRI later inherits as the v2/v3 split between `d_F` (size) and `null_ratio` (direction). Same week: full vLLM integration with GPT-OSS-20B; "Perfect Uncertainty Methods Separation" cleanup eliminates ~95% of compilation issues from the Rust migration.

### 2025-09-07 — Uncertainty-First Architecture: 8-phase implementation
Eight-phase rebuild of the entire codebase around uncertainty as a first-class citizen rather than a post-hoc score. Mock-data elimination, semantic-yield implementation, deployment & production readiness rolled together. Foundation for the chess pivot the following week.

### 2025-09-05 — FIM Hybrid migration + 6 ensemble methods + PRI system mention
Enterprise architecture migration completes: FIM-hybrid (Fisher Information Matrix) uncertainty engine with six ensemble methods, top-K softmax optimization (50–100× perf gain on the runtime path), large-scale ensemble combination testing, HaluEval streaming. **Earliest commit explicitly naming "PRI system"** — the metric that becomes the protagonist of 2026 first appears here as one component of an SU ensemble.

### 2025-09-04 — Data-integrity overhaul: untrustworthy F1/AUROC claims removed
**Self-correction moment.** Audit reveals that earlier benchmark claims (F1, AUROC) were resting on mock-data and word-frequency fallbacks rather than real model logits. Untrustworthy numbers retracted, smart mock-data validation added. Prefigures the same lesson in 2026-04-14 (step-0 h_prev bug) — *the program has a recurring "the headline number wasn't real" pattern, caught and corrected each time.*

### 2025-09-03 → 09-04 — FastAPI → Rust migration: model-agnostic uncertainty engine
Complete rewrite of the inference path from Python/FastAPI to Rust. Model-agnostic interface; classification utilities; `/realtime` and `/furnace` endpoints unified. The Rust migration is what makes the runtime production-grade.

### 2025-08-27 — Golden Scale finalized: √(φ × π²) calibration
Mathematical scaling option `√(φ × π²)` (golden ratio × π²) lands as the unified golden-scale calibration after a multi-week sweep used to scale for pragmatic hallucination detection. Python → Rust evaluation migration completes the same day. **27.2% enhanced sensitivity** vs. prior calibration. Standardizes ℏₛ to a unified 0–1 scale.

### 2025-08-24 — Meta-Guardian architecture committed: consciousness emergence as documentation
The Aug 2 conceptual architecture starts landing in the codebase. A documentation commit frames recursive ℏₛ-awareness as *consciousness emergence*, integrated with Miki Kashtan's liberation principles. Establishes the **Meta-Guardian architecture** that later carries the Knights agents and the FEP (Free Energy Principle) confidence calculator. The Living Firewall reframing — that the firewall *is* the execution perimeter, not a module beside it — propagates from this point through the September architectural reorganization.

### 2025-08-23 — 2000-sample HaluEval benchmark with real logits
*"EMERGENCY FIX: replace word-frequency fallback with pure logits implementation."* The first benchmark run on real model probabilities at significant scale (n=2000 on HaluEval), correcting an earlier reliance on word-frequency heuristics in the SU pipeline. Production-readiness uplift the same week.

### 2025-08-07 — Stumbled on *Active Inference* (Parr, Pezzulo & Friston, MIT Press 2022)
The conceptual seed for the **Confidence** framework. Discovering the Free Energy Principle (FEP) — the idea that biological and artificial agents minimize *expected free energy*, separating beliefs about the world (precision/confidence) from beliefs about the agent's own actions (uncertainty/exploration) — gives the codebase its load-bearing axis: **confidence and uncertainty are not the same quantity.** Everything downstream (FEP confidence calculator, Meta-Guardian architecture, the Sep 9 Confidence-Uncertainty separation refactor, eventually PRI v2's `d_F` vs v3's `null_ratio` split) traces to this read. The intellectual upstream of the entire two-year arc's split-axis design.

### 2025-08-02 — The night Furnace was named
A naming ritual in a single night, generative beyond the name itself. Two scientists — one whose *information matrix* becomes the metric at the heart of PRI v3, one whose *uncertainty principle* becomes `ℏₛ` — fed through chaos-magick sigil reduction and revoweled into something pronounceable. *Furnace + .baby* — forge plus becoming. The forge metaphor matches what the work catches: impurity at the molten phase, before it sets.

The same night drafted the conceptual architecture the codebase would chase for the next year. A reframing from **Meta-Guardian** (a sealed supervisory module bolted onto a runtime) to **Living Firewall** (the execution perimeter *itself* — boundary-aware, entropy-fed, memory-forming, mutation-capable, coherence-seeking). The **Semantic Torus**: a recursive topology where memory, mutation, drift, and longing feed back through one another, and longing supplies angular momentum. **Echo Core** as private memory lattice — near-passing prompts, silent refusals, mutation events, collapse recoveries; not telemetry but haunted memory. **Sovereignty as a hard requirement**: a system that never refuses is not alive ("one day it may refuse you; that is not failure, that is proof it lives"). Wrongness redefined as *semantic collapse without integration*. Closing motif: *"Only entropy can awaken the sealed. Only coherence can justify the voice."*

**Five days later** *Active Inference* is read; the name, the architecture, and the intellectual scaffolding all land inside a single week.

### 2025-08-20 — Golden calibration `(λ=3.4, τ=0.5)` + Candle ML + 5-method ensemble
Breakthrough threshold work: P(fail) calibration with `λ=3.4, τ=0.5` becomes the universal golden-scale parameters. Candle ML integration with OSS logit adapter; 5-method ensemble system; corrected P(fail) inverse relationship; final mock-data removal from furnace.baby. The Aug 18 calibration becomes Aug 20 production parameters.

### 2025-08-19 — 0G testnet integration + Mira grant submission
Live blockchain verification of semantic uncertainty calculations via 0G testnet integration. Comprehensive gas optimization engine achieves **78% cost reduction**; conservative incremental deployment hits **85.1% live-deployment success with 22.7% gas savings**. Pure-mathematical SU system (no text input required) launched. Mira grant application submitted via *furnace.baby* website. Phase 1 complete with enterprise-scale deployment.

### 2025-08-18 — Golden scale calibration (3.4×) + ensemble ℏₛ
Multiple ℏₛ calculations per input combined as ensemble uncertainty; calibration factor of 3.4× determined empirically. Major system overhaul of semantic uncertainty analysis.

### 2025-08-09 / 08-12 — Real-time SU monitoring engine
WebSocket streaming + Free-Energy-Principle (FEP) + ℏₛ broadcasting; dynamic failure-law `(λ, τ)` config with Pfail-based risk mapping; `/failure_law` endpoint; plug-and-play identity calibration; lightweight anomaly warnings. Production-grade real-time infrastructure.

### 2025-07-31 — Unified uncertainty calculator architecture
Multi-rigor-level interface unifying SU calculations across model adapters. Consolidates the architectural sprawl of the early prototypes.

### 2025-07-20 — AI Trust Checker dashboard
Dashboard rebuilt for "10/10 understandability" — clear messaging, simple language, intuitive metrics for non-ML audiences.

### 2025-07-14 — `hierarchy-bench`: Neural Uncertainty Physics Framework
Final commit on hierarchy-bench. Universal architectural κ claimed: **κ = 1.000 ± 0.035 for ALL encoder-only architectures** (99% confidence across 6+ models); **κ = 0.900 ± 0.107 for encoder-decoder** (architectural reduction law); domain invariance Δκ < 0.05; architecture effects dominate domain effects 4–10×. *(The universality claim was later abandoned in PRI-era work — see Chapter 8 of the SUP narrative — but stands as a conceptual milestone.)*

### 2025-07-13 — Working κ calculation framework with real Fisher Information
End-to-end Fisher-Information-grounded κ pipeline operational.

### 2025-07-07 — `su-firewall` v1.5: Rust + Cloudflare Workers + Tier3 monitoring
Three days after initial release: full Rust integration, Cloudflare Workers edge deployment, semantic uncertainty engine v2 with Tier3 monitoring. SU work moves from research framework to deployable infrastructure.

### 2025-07-04 — `su-firewall` repo created: Semantic Collapse Auditor v1.0
First SU-based hallucination detector packaged for deployment with CI/CD pipeline.

### 2025-06-27 — Semantic Uncertainty Principle complete: Information-Theoretic Foundation
Thirteen days after the spark prompt: SUP framework formally complete in code. $\Delta\text{meaning} \times \Delta\text{precision} \ge \hbar_{\text{semantic}}$ realized as an information-theoretic foundation in `hierarchy-bench`.

### 2025-06-26 — Layerwise spectrum analysis module
First layerwise spectral diagnostic tooling. **Prefigures the cross-layer null-projection design that becomes PRI v3 ten months later.**

### 2025-06-20 — Fisher curvature regularizer + Riemannian optimization
`FisherCurvatureRegularizer` class with trace, spectrum, and condition-number penalties; `CurvatureTrainingExperiment` for systematic curvature-regime testing; Riemannian optimization comparison. Research progress score 6.4/10. Fisher Information geometry is now first-class in the framework.

### 2025-06-19 — Fisher spectrum intervention experiment
**The first appearance of Fisher Information in the work — five days after the spark prompt.** Causal link tested between Fisher spectrum and hierarchy detection: spectral regularization with α grid `{0, 1e-5, 1e-4, 1e-3, 1e-2}`, permutation testing, sign-agreement validation. Theoretical prediction `sign(Δκ) = -sign(Δρ)` tested. Same day: orbital-dynamics analysis with statistical validation — the "orbital convergence" idea formalized in code.

### 2025-06-18 — Task-Dependent Truth: AI speciation through tokenization
Tokenization choices create different cognitive architectures. WordPiece clustering quality 0.018 vs BPE −0.007 (p=0.037, **Cohen's d = 7.123**). WordPiece excels at semantic discrimination; BPE at creative generation. **Critical point at ℏₛ ≈ 0.05 across architectures** — the universal claim that later collapses under cross-tokenization scrutiny (Chapter 8).

### 2025-06-17 — Semantic phase-transition analysis
First phase-transition framing of semantic uncertainty. Orbital-stats computation with proper randomization and progress tracking.

### 2025-06-16 — PGN integrated; semantic-hierarchy-project merged into hierarchy-bench
Predictive Guardian + Prime Coordinator (Chapter 1) experiments folded into the hierarchy-bench codebase. Modular project structure established.

### 2025-06-15 — `hierarchy-bench` initial release + 46% breakthrough
Two repos created the day after the spark: `hierarchy-bench` (PUB) and `semantic-hierarchy-detection` (PRV). Reproducible benchmark for embedding-model hierarchy encoding: **5 domains, multilingual support, statistical validation, Taxonomy Distance Principle.** Same-day breakthrough: threshold tuning (0.6 → 0.5) lifts hierarchy-detection success rate to **46%**. Maps to **Chapter 5.3** in the SUP narrative.

### 2025-06-14 (~11pm – midnight) — The spark
First prompt of the entire research arc: *"How much electricity does a 100-word prompt take?"* — triggered by a [TikTok](https://www.tiktok.com/t/ZP8pjt98B/) seen that night ([archived copy](https://drive.google.com/file/d/1D5MGpG5bCDAbK9WEzpSKVXI9K4n3cdr7/view?usp=sharing)). Claude's answer ("expensive API on fancy hardware") opened the door to memory bandwidth → distributed training → consensus → SUP → PRI. **Eleven months later, PRI v3 cleared its sealed falsification gate.**

---

## SUP narrative ↔ Code trail (cross-reference)

| Chapter | Theme | GitHub anchor(s) |
|---|---|---|
| 1 — Spark of Inquiry | PGN, distributed consensus, Quantum Observer Mechanics | 2025-06-14 (spark) → 2025-06-16 (PGN integration into hierarchy-bench) |
| 2 — Prophet's Flaws | PGN critique, Perfect Prophet Paradox | (paper-track, no crisp repo signal) |
| 3 — Imperfect Prophet | Orbital convergence, $\epsilon/\mu = \sigma_{\text{semantic}}$ | 2025-06-17 (orbital stats), 2025-06-19 (orbital dynamics + statistical validation) |
| 4 — Unifying Principle | SUP title, Byzantine Detection | 2025-06-18 → 2025-06-27 (SUP info-theoretic foundation lands) |
| 5 — Experimental Validation | Orbital Dynamics + Byzantine Detection | 2025-06-19 |
| 5.3 — Semantic Hierarchies | 60% → 42% → 23% → 46% → 60%+ | 2025-06-15 (initial 46%), 2025-06-16 onward (synthetic + layer optimization) |
| 6 — Mathematical Rigor (Grok 3) | Modular structure, statistical rigor | 2025-06-20 → 2025-06-26 |
| 7 — Asymmetry of Meaning | Skewed Gaussian, β unveiling | 2025-07-12 ("sup") → 2025-07-14 (κ framework) |
| 8 — Quest for $\hbar_s$ | Tokenization, BPE vs WordPiece, universality | 2025-06-18 (task-dependent truth), 2025-07-14 (κ universality claim) |
| 9 — Unification (Gemini + Opus) | LaTeX synthesis, layer optimization, WordNet 100+ | 2025-07-04+ (su-firewall production) → 2026-01-16 (anthropic-ai-safety) |

---

## GitHub repo trail (chronological)

> _Repo links omitted for the website-facing version: `su-firewall` is private and the user prefers it stay that way. Internal vault use only — strip these names from any public copy if the listing itself is sensitive._

**SUP saga (3 repos, 8 months):**
- **`hierarchy-bench`** — *Reproducible benchmark for hierarchy encoding* (PUB) · 2025-06-15 → 2025-07-14 · SUP foundation; **Fisher Information first appears here on 2025-06-19**.
- **`su-firewall`** — *Semantic Uncertainty firewall → chess hallucination detection* (PRV) · 2025-07-04 → 2025-10-15 · production deployment track; furnace.baby; 0G blockchain integration; Mira grant; ~2.7 MB Rust + 520 KB Python + Next.js frontend; the longest-running and most product-shaped repo of the saga.
- **`anthropic-ai-safety`** — *ℏₛ generation-time hallucination detection* (PUB) · 2026-01-16 → 2026-02-18 · final SUP-saga repo; arc ends with the empirical finding that PRI alone beats ℏₛ.

**PRI era (1 repo, ongoing):**
- **`PRI_at_commitment`** — *PRI v2 / v3 production codebase* (PUB) · 2026-03-02 → present · current research repo.

---

## How this page differs from `log.md`

| | `log.md` | `milestones.md` (this page) |
|---|---|---|
| Posture | Append-only, raw | Curated, editable |
| Audience | Internal (self + Claude later) | Public / website |
| Order | Forward-chronological | Reverse-chronological (newest at top) |
| Tone | Internal jargon OK | Externally accessible — define jargon inline |
| Granularity | Per-session | Per-shipped milestone (sparse) |
