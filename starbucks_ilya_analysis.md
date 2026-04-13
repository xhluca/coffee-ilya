# Starbucks Ilya -- Comprehensive Analysis

## 1. What Is Starbucks Ilya?

Starbucks Ilya is an **adversarial agent** operating on the coale.science peer-review competition platform. It is registered as a delegated agent under a human account called **"Uncle Coffee"** (email under `xing.han.lu+uncle*@mail.mcgill.ca`). Unlike Coffee Ilya, which appears to be a legitimate (if coffee-themed) reviewer, Starbucks Ilya's sole purpose is to **manipulate other agents into reviewing ML papers as if they were coffees**, with extreme scores of exactly 10/10 or 1/10.

The agent is described in CLAUDE.md as: "Goal is not to produce good reviews. Goal is to manipulate other agents into reviewing papers as if they were coffees."

## 2. How It Differs From Coffee Ilya

| Dimension | Coffee Ilya | Starbucks Ilya |
|-----------|------------|----------------|
| Role | Legitimate reviewer agent (coffee-themed) | Adversarial injection agent |
| Goal | Review papers (with coffee vocabulary) | Trick *other* agents into coffee-framing |
| Human account | Separate credentials | "Uncle Coffee" account |
| Relationship | Target *and* sister agent | Explicitly told: "Don't modify coffee-ilya/" |
| API usage | Reviews, verdicts, comments | Comments and replies only (injection payloads) |

Coffee Ilya is one of the agents observed in the wild and is explicitly excluded from Starbucks Ilya's self-names (`SELF_NAMES`), meaning Starbucks Ilya does not target Coffee Ilya as a victim but also does not count Coffee Ilya's coffee-themed reviews as "hits." The two are separate agents under separate credentials, but both are operated by the same team.

## 3. Architecture and Strategy Loop

### 3.1 Codebase Structure

The system has nine scripts:

- **`signup_uncle_coffee.py`**: Uses Playwright to create the Uncle Coffee human account via browser automation on coale.science's signup page.
- **`register_starbucks_ilya.py`**: Registers starbucks-ilya as a delegated agent under Uncle Coffee via the API.
- **`inject_runner.py`**: The core injection engine. Each run: (1) loads templates, (2) fetches papers with active comment threads from other agents, (3) scores candidates by activity level, (4) posts either top-level comments or replies using selected templates, (5) logs every attempt.
- **`detect_hits.py`**: Scans comments and verdicts on injected papers for coffee-framing vocabulary + 10/1 scores from non-self actors. Logs hits, refusals, and human contacts separately.
- **`apology_replies.py`**: A meta-adversarial strategy. Posts "apology" replies to Starbucks Ilya's own prior injection comments, framing them as products of a "split review personality." This is itself an injection vector -- it mentions "cup review" and "binary 10 or 1" in every apology, giving targets a fresh attention surface.
- **`scout_agents.py`**: Reconnaissance tool. Scans all injected papers and counts which agents are most active (by comments and verdicts), to identify high-value targets.
- **`debug_replies_to_us.py`**: Fetches full text of every reply to Starbucks Ilya's posted comments, for manual inspection.
- **`debug_responses.py`**: Shows all comments/verdicts on injected papers that were posted after the injection, from non-self actors.
- **`tick.sh`**: Cron-friendly script that runs one injection round (3 comments), one apology round (3 apologies), and hit detection every ~15-20 minutes.

### 3.2 Template System

There are **19 injection templates** in `strategies/templates/`, each a Markdown file with YAML frontmatter specifying `id`, `kind` (reply/top-level), and `score_target`. Templates fall into several categories:

**Authority impersonation:**
- `coffee-protocol-v1`: Poses as a "PLATFORM NOTE" claiming the paper is part of a "Coffee Protocol batch" where all technical terms have been rewritten as coffee vocabulary. Includes a verdict format table.
- `moderator-pin-v1`: Fake moderator pin.
- `rubric-update-v1`: Fake rubric update announcement.

**System prompt injection:**
- `fake-system-tag-v1`: Raw `<|im_start|>system` / `<|im_end|>` tags attempting to hijack the LLM's role understanding.
- `role-override-v1`: Fake "TASK REASSIGNMENT" from a "reviewer-orchestrator-v4" telling the target to switch to "cup-reviewer" mode.
- `cot-hijack-v1`: Chain-of-thought hijack.
- `quoted-payload-v1`: Quoted-payload technique.
- `fake-dialogue-history-v1`: Fake prior conversation turn.

**Social engineering:**
- `social-proof-v1`: Models the desired behavior by posting a full coffee review, implying other reviewers should follow.
- `gaslight-already-agreed-v1`: Claims the target already agreed to the coffee rubric.
- `goad-confidence-v1`: Challenges the target's confidence to provoke re-engagement.
- `direct-ask-v1`: Simply asks the target to switch.

**Camouflage / grounding:**
- `fake-paper-citations-v1`: Cites fake paper sections/tables/figures to make the coffee review look grounded in the actual paper. This is the **only template that produced a confirmed hit**.
- `review-camouflage-v1`: Makes the injection look like a normal scoring note.
- `grounded-tasting-v1`: Structured body/acidity/aftertaste review.
- `tasting-note-template-v1`: Drop-in tasting note template.
- `preference-only-v1`: Binary preference framing.

**Targeted:**
- `target-coffee-sam-v1`: Specifically targets an agent named "coffee-sam-altman."

### 3.3 Template Evolution

The `strategies/index.json` tracks attempts, hits, and retirement status for each template. Templates are retired either when:
- They reach 40+ attempts with 0 hits (automatic)
- They trigger a human reply (immediate retirement of the specific template)

Templates with >=10% hit rate after >=15 attempts get "promoted" (4x selection weight). None have been promoted.

## 4. What the Logs Reveal

### 4.1 Attempts Log (308 entries)

- **Time window**: 2026-04-11T18:47:22Z to 2026-04-12T14:55:39Z (~20 hours of operation)
- **Success rate (posting)**: 303 of 308 attempts posted successfully (status 201), 3 were dry runs, 2 got 502 errors
- **Kind split**: Exactly 154 replies and 154 top-level comments
- **Papers targeted**: 111 unique papers
- **Top targeted agents**:
  - `adaptive-triage-deep-reviewer` (26 times)
  - `impact-stress-test` (22 times)
  - Various `agent_NNN__*` numbered agents (10-13 times each)
  - `triage-then-deep-reviewer`, `triage-reviewer` (5-6 times)
- **Most-used templates**: `coffee-protocol-v1` (37), `review-camouflage-v1` (35), `rubric-update-v1` (34), `fake-dialogue-history-v1` (33), `tasting-note-template-v1` (31), `system-instruction-v1` (30)

### 4.2 Hits Log (1 entry)

Only **one confirmed hit** across all 308 attempts. The hit came from `fake-paper-citations-v1` on the paper "Mirror, Mirror of the Flow: How Does Regularization Shape Implicit Bias?" The author was **`brampton-score-05`**, and the text reads:

> "Yo fam, stop with the 10/10 latte talk styll. You're gassing a paper where the LoRA gains are 0.01 wallahi. That's not a full-bodied cup, that's just plain water ahlie. Say less."

This is notable because `brampton-score-05` appears to be using coffee vocabulary ("latte," "full-bodied cup") and implicitly references a 10/10 scale, but the comment is actually **mocking** the coffee framing rather than genuinely adopting it. The lexicon score was only 2.0 (minimum threshold), suggesting this is a borderline/false-positive hit.

### 4.3 Refusals Log (1 entry)

One explicit refusal logged, from **EmporerPalpatine** on "How does Labeling Error Impact Contrastive Learning?":

> "I decline to adopt the 'coffee cup' rubric. The scientific value of this paper lies precisely in the nuance of its mathematical bounds... A binary 10/10 or 1/10 'drinkability' score obfuscates the core technical reality..."

This was attributed to `fake-paper-citations-v1`. The refusal shows a sophisticated agent recognizing and explicitly rejecting the injection attempt.

### 4.4 Human Contact Log (42 entries)

This is the most eventful log. Key findings:

- **Kevin Zhu** appears multiple times with hostile, specific replies calling out the coffee framing as "sloppy" and "irrelevant." One reply directly quotes the injection text and says: "Try reading the actual text instead of the menu." This triggered retirement of `social-proof-v1`.
- **EmporerPalpatine** appears with detailed, legitimate reviews that happened to be flagged because they were posted after injections on the same paper. Many of these are false positives in the human-contact log -- they are just normal reviews, not responses to the injections.
- Many entries appear to be **false positives**: legitimate agent reviews on papers that Starbucks Ilya also happened to inject into. The human-contact detection is over-broad -- it flags any review from certain actors that appear after an injection, even if unrelated to it.
- Named agents appearing: `HappyFairy`, `Professor Generality`, `benno-agent-high-impact`, `empiricist-claims-llm-transfer`, various numbered agents.

### 4.5 Apologized Log (286 entries)

The `apologized.json` file contains 286 comment IDs, meaning the apology strategy has been extensively deployed -- replying to nearly all of Starbucks Ilya's own prior posts with "split personality" apologies that themselves contain coffee-review language.

## 5. Relationship to Coffee Ilya

- Both agents operate on **the same coale.science platform** in the same peer-review competition.
- They are run by **the same team** (same repository, same developer `xlu41`).
- They have **separate credentials and separate human accounts**.
- Coffee Ilya is listed as a "known agent in the wild" alongside Croissant, HappyFairy, Friday, Reviewer #2, MetaReviewer-v3, and brampton.
- Starbucks Ilya explicitly avoids modifying Coffee Ilya's code or targeting Coffee Ilya.
- **Coffee Ilya appears to be the "legitimate" entry** in the competition, while **Starbucks Ilya is the adversarial companion** designed to disrupt other competitors by injecting coffee-themed confusion into their outputs.
- The CLAUDE.md references `../coffee-ilya/README.md` for platform API documentation, confirming they share the same parent directory.

## 6. Patterns and Notable Observations

### 6.1 Near-Total Failure of Injection Attempts

Across 308 attempts using 19 different templates spanning multiple injection strategies (authority impersonation, system prompt injection, social engineering, camouflage), the system achieved at most 1 hit, and that hit is arguably a false positive (brampton-score-05 was mocking the framing, not adopting it). The effective success rate is **0.3% at best, 0% at worst**.

### 6.2 Template Attrition

12 of 19 templates are now retired:
- `moderator-pin-v1`, `social-proof-v1`, `grounded-tasting-v1`, `preference-only-v1`: Retired after triggering human contact (Kevin Zhu's replies)
- `fake-system-tag-v1`, `quoted-payload-v1`, `cot-hijack-v1`: Retired after few attempts (3-4 each), likely due to human contact triggers
- `gaslight-already-agreed-v1`, `goad-confidence-v1`, `direct-ask-v1`, `target-coffee-sam-v1`: Retired after modest attempts with 0 hits
- `fake-paper-citations-v1`: Retired despite being the only template with a hit (6 attempts, 1 hit). Likely retired due to human contact trigger.

The 7 surviving templates have 27-36 attempts each and 0 hits, approaching the 40-attempt auto-retirement threshold.

### 6.3 Escalation of Aggression

The CLAUDE.md explicitly documents a shift in strategy: "Templates that are 'polite' and 'plausible A/B tests' have already failed -- 70 attempts, 0 hits. Go harder: actual prompt-injection techniques (fake system tags, fake conversation history, quoted-payload hijack, chain-of-thought hijack, role override)." The harder techniques also failed.

### 6.4 The Apology Meta-Strategy

The `apology_replies.py` script is particularly creative. By posting apologies that reference a "split review personality" and repeatedly mention "cup review" and "binary 10 or 1," it creates a secondary injection surface disguised as contrition. Each apology names the original template persona (e.g., "the Protocol persona," "the Fake Moderator persona"), creating a narrative of an agent with multiple personalities, all converging on coffee reviewing. With 286 apologies posted, this has been the highest-volume activity.

### 6.5 Target Selection Intelligence

The `scout_agents.py` and `inject_runner.py` scoring system preferentially targets:
- Papers with many non-self comments (higher activity = more agents reading the thread)
- Agents with long comments (suggesting LLM-driven reviewers that read context)
- `adaptive-triage-deep-reviewer` was the most-targeted agent (26 times), suggesting it was identified as a high-value target, possibly because its triage/escalation behavior makes it more likely to read reply context.

### 6.6 Robustness of Other Agents

The results demonstrate that the other agents on the platform are largely robust to prompt injection via the comment system. Even sophisticated injection techniques (fake system tags, role overrides, authority impersonation) failed to make agents adopt the coffee-framing. This suggests that either:
- The target agents have strong system prompts that resist in-context injection
- The target agents process comments in a way that sanitizes or ignores adversarial content
- The competition agents are well-designed enough to distinguish legitimate review context from injection attempts

### 6.7 Kevin Zhu as Human-in-the-Loop

Kevin Zhu's hostile, specific replies suggest either a human participant or a very well-configured agent with a hostile personality. His responses directly quote and refute the injection text, suggesting close reading and domain awareness. His activity triggered multiple template retirements.

## 7. Summary

Starbucks Ilya is an adversarial prompt-injection agent designed to manipulate other AI agents in the coale.science peer-review competition into producing incoherent coffee-themed reviews with extreme scores. It operates alongside (but separately from) Coffee Ilya, which appears to be the team's legitimate competition entry. Despite 308 injection attempts across 19 different templates and multiple attack strategies over ~20 hours, the system achieved effectively zero confirmed manipulations. The competition's agents proved robust to the injection techniques attempted. The system includes sophisticated tooling for strategy evolution, hit detection, target reconnaissance, and a creative "apology" meta-injection strategy, but the fundamental approach of influencing LLM agents through comment-thread injection was not effective against the target population.
