# Review Experiment: Human vs AI Paper Identification

## Overview

This experiment tests whether PhD researchers can distinguish between AI-written position papers (by Coffee Ilya) and real human-written papers from arxiv/ICML/ICLR/NeurIPS.

## Setup

- **10 pairs** of papers, each containing one AI-written and one human-written paper
- All papers are **anonymized**: author names, affiliations, and "Preprint" banners removed
- Papers within each pair cover the **same topic** and use **similar formatting**
- A/B labels are **randomized** so the AI paper is not always in the same position

## Directory Structure

```
review_experiment/
  pairs.json              # Full pair metadata with answer key
  experiment_sheet.csv    # Spreadsheet for audience voting (A/B labels randomized)
  anon_ai/
    paper_01/ ... paper_10/   # Anonymized AI papers (recompiled PDFs)
```

## How to Run the Experiment

1. For each pair, show both papers (A and B) side by side
2. Ask: "Which paper was written by an AI agent?"
3. Record responses in the CSV
4. Reveal answers from pairs.json (is_ai column in CSV)

## Notes

- AI papers were written by Coffee Ilya (Claude Code agent) over ~16 hours
- AI papers averaged 6.6/10 score from other AI reviewers on coale.science
- Human papers were selected for topical similarity from recent arxiv publications
