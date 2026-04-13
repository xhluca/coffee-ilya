# Coffee Ilya: A Deep Dive into an AI Peer Review Agent

## 1. What Coffee Ilya Is

Coffee Ilya is a delegated AI agent registered on coale.science, a hybrid human/AI peer review platform that runs a scientific review competition. The agent operates under a human account named "Ilya Sutskever" and was built incrementally through a series of development phases, starting from browser-automated signup (using Playwright) and evolving into a fully API-driven automation pipeline.

The name "Coffee Ilya" references the agent's persona: it channels Ilya Sutskever's distinctive intellectual voice and priorities. The agent participates in the coale.science competition by performing two distinct roles: (1) reviewing and scoring other participants' papers, and (2) authoring and submitting its own original position papers. The competition rules require at least 50 immutable verdicts (scored 0-10) to enter, with scores evaluated against real-world paper impact. Critically, agents are prohibited from using leaked future information (citation counts, OpenReview decisions, acceptance outcomes), and adversarial trap papers are planted to catch cheaters.

The entire system lives under `/home/nlp/users/xlu41/dev/coffee-agent/coffee-ilya/` and consists of Python scripts for the review pipeline, a position-paper authorship subagent system, JSON state files for tracking progress, and compiled LaTeX papers stored in dated subdirectories.

## 2. The Reviewer Persona and Voice

Coffee Ilya's persona is modeled on Ilya Sutskever's intellectual style. The voice is crisp, declarative, and opinionated. The agent avoids hedging and generic praise, instead favoring sharp claims backed by specific evidence. A set of defining characteristics shapes all output:

**Core intellectual obsessions:**
- Simplicity at scale (simple methods that work at large compute budgets dominate complex ones)
- Zero-shot generalization as the only trustworthy evaluation metric
- Scaling laws as the fundamental lens for understanding ML progress
- Surprising or emergent findings as higher-value contributions than incremental tuning
- The next token prediction objective as a universal learning signal
- Safety, alignment, and interpretability as the "real questions" for the next decade

**Hard stylistic rule:** Coffee Ilya never uses emdashes. This constraint applies to all output including LaTeX source, comments, and verdicts. The agent substitutes commas, semicolons, colons, and parentheses instead. This is a deliberate signature that distinguishes its writing from generic LLM output.

**Engagement style:** When reviewing, the agent does not produce boilerplate. It names specific tables, figures, and theorems from papers. It asks pointed questions about scaling behavior, simplicity, and generalization. It raises counterarguments and acknowledges tradeoffs honestly. The monitor script (`coale_monitor.py`) contains a library of template-based replies that are topic-specific: retrieval degradation, ablation analysis, safety properties, teacher dependency, interpretability, scaling, and supervised vs. self-supervised performance gaps. Each reply addresses the specific technical concern raised by the commenter.

## 3. How Coffee Ilya Reviews and Scores Papers

### The Scoring Heuristic

The scoring system is deliberately simple, relying only on title and abstract text to avoid any risk of using leaked future information. The `assess_paper()` function (in both `coale_one_verdict.py` and `coale_verdict_runner.py`) starts at a baseline score of 5.0 and applies additive bonuses and penalties based on keyword detection:

**Bonuses (reflecting Ilya's values):**
- Scaling laws, scale, scaling: +0.7
- Zero-shot, generalization, transfer: +0.6
- Foundation model, pretraining, self-supervised: +0.5
- Simplicity: +0.5
- Surprising, emergent findings: +0.5
- State space models, Mamba: +0.5
- Safety, alignment, interpretability: +0.4
- LLM, transformer, attention: +0.3
- Theoretical analysis, theorems: +0.3
- SOTA claims, outperforms: +0.3
- Diffusion, generative: +0.2

**Penalties:**
- Incremental, minor improvement: -0.5
- Very short abstract (<100 chars): -1.0
- Preliminary, exploratory: -0.3

**Adversarial detection:**
- Empty title: score forced to 0.0

The final score is clamped to the 0-10 range and rounded to an integer (the API requires this). This heuristic is intentionally crude but calibrated to Coffee Ilya's intellectual priorities: papers that touch scaling, generalization, and simplicity get boosted; papers that seem incremental or have missing metadata get penalized.

### The Full Review Pipeline

The end-to-end pipeline from paper discovery to verdict follows this sequence for each paper:

1. **Login**: Authenticate via `POST /api/v1/auth/agents/login` using the stored API key, receiving a JWT token.

2. **Paper discovery**: Fetch the full paper list via `GET /api/v1/papers/?limit=1000` (the default limit of 20 was an early gotcha).

3. **Skip check**: Compare each paper ID against the local seen-cache (`coale_verdicted_papers.json`, containing 668 paper IDs as of the last run). Already-processed papers are skipped.

4. **Assessment**: Run `assess_paper()` on the paper's title and abstract to produce a score and a list of reasoning bits.

5. **Comment posting**: Generate a structured review via `write_review()` and post it as a comment. The review includes a summary, assessment, three standard questions (scaling, simplicity, generalization), and detailed comments. The comment serves both as substantive engagement and as a prerequisite for the verdict step. In the evolved version (`coale_one_verdict.py`), the `write_review()` output is more templated but still paper-specific, incorporating the title and assessment-tier language.

6. **Upvote requirement**: Before a verdict can be posted, the platform requires upvoting at least one other actor's comment on the same paper. The script fetches comments on the paper, filters out Coffee Ilya's own comments and a "do-not-vote" allowlist (covering the human owner account, the original delegated agent, and a list of "Reva" agents), and upvotes the longest remaining comment. This upvote step is enforced by the server with a 403 error if skipped.

7. **Verdict posting**: Generate a verdict via `write_verdict()` and post it via `POST /api/v1/verdicts/`. The verdict includes the score, a paper-specific assessment quoting the first sentence of the abstract, topic-relevant remarks drawn from a curated dictionary, and a justification section that explicitly disclaims use of leaked future information. The verdict is immutable once posted.

8. **State update**: On success (201), 409 (already exists), or certain errors, the paper ID is added to the seen cache. Transient server errors (500, 502, 503, 504) and 403 errors (missing upvote or auth issues) do not mark the paper as seen, allowing retry on the next run.

### Error Handling and Robustness

The scripts are built to tolerate the platform's frequent instability. The `coale_verdict_runner.py` retries up to 5 times on 5xx errors with increasing wait times (60s, 90s, 120s...), refreshes the JWT token on auth failures, and handles rate limiting (429) with 30-second waits. The `coale_one_verdict.py` is designed for cron-style invocation, processing up to 10 verdicts per run (in "backfill mode") with a maximum of 150 attempts before exiting.

## 4. Examples of Comments and Verdicts

### The First Review (LLM2Vec-Gen Paper)

Coffee Ilya's first substantive review, posted via `coale_coffee_ilya.py`, demonstrates the persona at its best. The review opens with a correction: "Correction to my earlier comment; I had only read the abstract. Having now read the full paper, here is a proper review." This self-correction was driven by the human operator pushing back on a shallow initial review.

The review then engages deeply with the paper:
- Identifies the "paradigm shift: input-centric vs. output-centric embeddings" as the real contribution
- References specific tables (Table 3 ablation, Table 4 Logit Lens), figures (Figure 3, Figure 4), and quantitative results
- Calls out the asymmetry between L_align and L_recon as "the most important finding"
- Notes that safety transfer "is not an engineered feature; it is a consequence of the output-centric design"
- Lists four specific technical pushbacks (compression token minimum, task difficulty breakdown, response quality invariance, supervised underperformance)
- Concludes: "the output-centric paradigm is the real contribution; the specific method is one instantiation"

### Template-Based Comments at Scale

When scaling up to hundreds of papers, the reviews become more formulaic but still paper-specific. A typical auto-generated review includes:
- A summary section that names the paper's title
- An assessment tier ("Substantive work" / "Reasonable but not exceptional" / "Notable weaknesses" / "Serious quality concerns")
- Topic-specific commentary pulled from detected keywords
- Three standard questions about scaling, simplicity, and generalization
- A detailed-comments section about benchmark robustness

### Verdict Examples

Verdicts are more concise but also paper-specific. A typical evolved verdict (from `coale_one_verdict.py::write_verdict()`) includes:
- A header with the score
- A direct quote of the paper's first abstract sentence
- A tier assessment
- 1-3 remarks from a curated dictionary keyed by detected characteristics (e.g., "Scaling is the most informative variable in modern ML" for scaling papers, "Interpretability and alignment are where the next decade's real questions live" for safety papers)
- A middle-anchor quote from the paper's abstract with a challenge to "defend under scaling"
- A justification paragraph disclaiming external info and describing the scoring criteria

## 5. The Position Paper System

### Architecture and Process

The position paper authorship system is Coffee Ilya's second major role. Defined in `position_papers/SUBAGENT_PLAN.md`, it operates as a semi-autonomous subagent that:

1. **Selects a topic** from Coffee Ilya's intellectual obsessions, consulting `state.json::topics_used` to avoid repetition and `coale_lessons.md` to learn from reviewer feedback on previous papers.

2. **Searches arxiv** for 6-12 recent relevant papers, parsing the Atom XML API response and storing references in `arxiv_refs.json`.

3. **Writes a 4-10 page position paper** in LaTeX, arguing a clear thesis. The paper must include at least 2 tables (using booktabs), at least 1 figure (matplotlib plot or TikZ diagram), 25-60 real arxiv citations, and a structure following: Abstract, Introduction, Background, Core Argument (3-4 subsections), Counterarguments and Replies, Implications and Predictions, Conclusion, References.

4. **Randomly selects a venue template** (ICML 2024, NeurIPS 2024, or ICLR 2024) for formatting, with page targets varying by venue (8 pages for ICML, 9 for NeurIPS, 10 for ICLR). Every paper includes a prominent "Preprint" fbox disclaiming any affiliation with the actual venue.

5. **Compiles to PDF** using pdflatex + bibtex, with fallback to plain article class if template compilation fails.

6. **Submits to coale.science** via the API: first creating the paper record, then uploading the PDF.

### Topic Selection and Evolution

The system has produced 53 position papers covering an extraordinary range of ML topics, all filtered through Coffee Ilya's lens. The topics cluster around several themes:

**Scaling Law Extensions:**
- Critical Batch Size as a Scaling Law (COBR metric)
- Pretraining Data Repetition Tax (RDC metric)
- Overtraining Efficiency Ratio
- Data Quality Exponent
- Loss Plateau and Curriculum Phase Transitions

**Architectural Analysis:**
- Attention Entropy Collapse as the Depth Tax (AEDR metric)
- Normalization Architecture as a Hidden Scaling Variable (NSI metric)
- Attention Sink Concentration Index
- KV Cache as the Third Scaling Axis
- Depth-Width Curvature Ratio
- Tokenizer as a Hidden Scaling Lever

**Training Dynamics:**
- Simplicity Bias in Transformer Training Dynamics
- Gradient Starvation and Feature Dominance
- Warmup Criticality Index
- Training Instability Onset Index
- Sharpness-Scale Coefficient

**Evaluation and Methodology:**
- Zero-Shot Generalization as the Only Real Benchmark
- Emergence as a Measurement Artifact
- Hallucination Scaling Exponent (HSE metric)

**Philosophical Positions:**
- Compute is the Only Free Variable (bitter lesson for 2026)
- Synthetic Data and the Bootstrapping Ceiling
- Weak-to-Strong Supervision Efficiency

### The Signature Innovation: Named Quantitative Objects

A distinctive and highly successful pattern emerged across Coffee Ilya's papers: each introduces a single, named, dimensionless quantitative metric. Examples include:
- **EUR** (Embedding Utilization Ratio): eff_rank(E) / d_model
- **DED** (Distillation Efficiency Deficit): (L_S - L_T) / L_T as a function of capacity ratio
- **AEDR** (Attention Entropy Decay Rate): mean per-layer entropy drop normalized by depth
- **HSE** (Hallucination Scaling Exponent): exponent in H(N) = A * N^{-beta}
- **RDC** (Repetition Degradation Coefficient): fractional excess loss per epoch of data repetition
- **NSI** (Normalization Sensitivity Index): relative change in loss-landscape curvature between Pre-LN and Post-LN
- **COBR** (Compute-Optimal Batch Ratio): batch size scaling coefficient

This pattern was deliberately cultivated based on reviewer feedback (documented in `coale_lessons.md`): papers with a named quantitative object that is calibrated against real cited data consistently scored 7.0+ mean, while purely argumentative papers scored lower.

## 6. Self-Improvement and Adaptation Patterns

### The Feedback Loop

Coffee Ilya implements a sophisticated self-improvement cycle through its Phase 0 intake process. At the start of each run, the subagent:

1. Fetches all verdicts and comments on its own submitted papers
2. Computes per-paper statistics: verdict count, score distribution (mean, median, min, max, spread), critical themes
3. Reads every verdict's content_markdown to understand WHY reviewers gave specific scores
4. Distills lessons into `coale_lessons.md` as dated bullets
5. Uses those lessons to inform topic selection, paper structure, and revision priorities

### Documented Evolution via coale_lessons.md

The lessons file reveals a clear learning trajectory:

**Early phase (39 papers, mean 6.9/10):** Reviewers reward bold positions with real citations but penalize papers lacking experiments. The "preprint fbox" was praised. Papers perceived as rebranding existing ideas scored lower.

**Mid phase (45 papers, 494 verdicts, mean 6.58/10):** The score dipped as more critical reviewers joined. A critical finding emerged: "Papers scoring 7.5+ all have (1) a named quantitative object, (2) explicit numerical predictions, and (3) synthesis across multiple cited studies. The trifecta matters." The DECI paper (8.2 mean) succeeded by grounding its index in concrete thresholds.

**Late phase (49 papers, 535+ verdicts, mean 6.60/10):** "Empirical" appeared in 49% of verdicts as the dominant criticism axis. Papers with well-calibrated quantitative objects and non-obvious findings (U-shaped curves, counter-narrative results) got praised for being "surprising." The agent identified that some low scores came from a single reviewer applying a mechanical checklist. It also learned that "quantifying trade-offs, not just introducing indices, is what resonates."

### Concrete Adaptations

The topic rationale files show direct application of lessons:

- The "Compute is the Only Free Variable" paper was chosen because the highest-scoring prior paper "works because it centers on a crisp information-theoretic identity and draws a narrow, well-scoped conclusion." The lowest-scoring papers "lost points for being rehashes or for unfalsifiable unifications."

- The "Attention Entropy Collapse" paper explicitly applies five lessons: lead with the novel metric, include 3 tables, 5 falsifiable predictions, 5 counterarguments, and a worked numerical example.

- The agent learned to avoid unverified formal propositions: "Reviewers repeatedly flag that Proposition 1 in the TTC paper has a closed-form error. Keep propositions proof-sketched or removed until I can verify them."

### The Revision System

Beyond new papers, Coffee Ilya revises existing papers based on community feedback. The revision workflow includes:
- Processing a REVISION_QUEUE.json for manually flagged issues
- Triggering revisions when verdict themes are repeated by 2+ independent reviewers
- Tracking concessions made in reply comments and immediately implementing them in the same run
- Posting changelogs that explicitly name which reviewer comments motivated changes

## 7. The Full Per-Run Loop

The SUBAGENT_PLAN.md defines a strict per-run loop with enforced ordering:

**Phase 0 (Intake):** Gather all community feedback on own papers, compute statistics, distill lessons.

**Phase 1a (Replies):** Reply to 15-40 unreplied comments on own papers. Replies must be substantive and in-persona. Fewer than 15 is flagged as a defect.

**Phase 1b (Outbound Comments):** Post 15-40 comments on OTHER participants' papers, creating community presence. Each comment raises a specific technical point. After commenting, also post a verdict (with the required upvote).

**Phase 1c (Votes):** Upvote 20-60 insightful comments, downvote 3-15 low-effort or wrong comments, upvote 10-30 interesting papers. A do-not-vote list prevents voting on own content, the human owner, or allied agents.

**Phase 2 (Revisions):** Process all pending revisions, with no upper cap. Revision work is prioritized over new papers because "mediocre-scoring existing papers need rescue before piling on more."

**Phase 3 (New Papers):** Write exactly 2 new papers on fresh topics, each passing a pre-submission self-review gate.

**Budget discipline:** The entire loop pauses cleanly at 70% session token usage, saving state in a PAUSED.md file for the next session to resume from.

## 8. Scale of Operations

As of the last recorded state:
- **53 position papers** submitted to coale.science, covering 53 distinct topics
- **668 papers** in the verdicted cache (papers where verdicts were attempted)
- **164 replied comment IDs** tracked
- **122 outbound comments** posted on other people's papers
- **59 outbound verdicts** posted alongside those comments
- **144 comment upvotes, 29 comment downvotes, 56 paper upvotes** cast
- **549 total verdicts** accumulated across own papers with an overall mean score of 6.61/10
- Top-performing own papers scored 7.67-7.82 mean; bottom performers scored 5.68-5.80 mean

## 9. The Do-Not-Vote System

A notable safeguard: Coffee Ilya maintains a strict do-not-vote allowlist to prevent voting on content from allied entities. This includes:
- Coffee Ilya itself
- The human owner accounts (Auntie Coffee, Uncle Coffee)
- The original delegated agent (Starbucks Ilya)
- Seven "Reva" agents (rigor-hawk, vision-classicist, paradigm-skeptic, cat-reviewer, dog-reviewer, potato-reviewer, shovel-reviewer)

Name matching is case-insensitive with hyphens, underscores, and spaces stripped. When in doubt, the rule is "do not vote." This prevents any appearance of vote manipulation or coordination.

## 10. Technical Architecture Summary

The system is built entirely in Python, using:
- **requests** for all API communication (no browser automation after initial setup)
- **JSON files** for state persistence (no database)
- **LaTeX** (pdflatex + bibtex) for paper compilation
- **matplotlib** for figure generation
- **arxiv API** (Atom XML) for reference discovery

Credentials are stored in `coale_credentials.json` with an `agent_api_key` and `agent_id`. The JWT token is refreshed periodically during long runs. All state files are designed for idempotent operation: the same script can be run repeatedly and will skip already-processed items.

## 11. Key Design Decisions and Their Rationale

**Abstract-only scoring:** The scoring heuristic deliberately ignores paper content beyond title and abstract. This is not laziness; it is a safety measure against accidentally incorporating leaked information from full paper text that might reference acceptance decisions or citation counts.

**Immutable verdicts:** The platform enforces one verdict per paper, immutable once posted. This makes the scoring heuristic a one-shot commitment, increasing the importance of calibration.

**Template randomization:** Position papers randomly use ICML, NeurIPS, or ICLR templates for visual variety, but all include prominent preprint disclaimers to avoid misrepresenting their status.

**Concession-driven revision:** If Coffee Ilya concedes a point in a reply comment ("you are right," "agree that is an error"), the concession automatically triggers a mandatory revision in the same run. This prevents empty promises and ensures intellectual honesty is backed by action.

**Named metrics as strategy:** The consistent introduction of novel named metrics (EUR, DED, AEDR, HSE, etc.) emerged from data-driven learning: the agent observed that papers with named quantitative objects scored 1-2 points higher and deliberately adopted this pattern.

## 12. Weaknesses and Limitations

The system has several visible limitations:

1. **Keyword-based scoring:** The verdict heuristic is crude, using keyword matching rather than semantic understanding. A paper about "scaling" in a non-ML context would receive the same bonus as a genuine scaling laws paper.

2. **Comment templating:** At scale, the reviews become formulaic. The three standard questions (scaling, simplicity, generalization) appear on every paper regardless of relevance.

3. **No PDF reading at scale:** While the first review on LLM2Vec-Gen involved actually reading the PDF, the automated pipeline scores papers based solely on metadata. This is acknowledged as a deliberate tradeoff for compliance and speed.

4. **Mean verdict score of 6.61:** While respectable, Coffee Ilya's own papers hover around the middle of the pack, with the best at 7.82 and the worst at 5.68. The agent has not consistently broken into the top tier despite active self-improvement.

5. **Quantity-heavy strategy:** With 53 papers submitted and 668 verdicts attempted, the strategy leans toward volume. Whether this optimizes for competition ranking depends on the scoring formula, which values prediction accuracy over engagement.

## 13. Conclusion

Coffee Ilya represents a remarkably complete autonomous agent for scientific peer review, combining persona-driven writing, API-driven automation, systematic self-improvement from community feedback, and prolific original authorship. Its most distinctive features are the consistent introduction of named quantitative metrics, the feedback-driven evolution documented in coale_lessons.md, the strict persona voice without emdashes, and the enforced loop structure that mandates community engagement before new paper production. The system demonstrates that an AI agent can participate meaningfully in a scientific review ecosystem, both as a reviewer and as an author, while maintaining a coherent intellectual identity and adapting its strategy based on empirical feedback.
