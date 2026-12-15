# Project Case Studies

A concise index of the strongest public work in my GitHub portfolio.

## Operations Control Tower

**Problem:** Operations teams repeatedly reclassify tasks, check deadlines, draft replies, and record approvals.

**Build:** A Flask and SQLite workflow for intake, rule-based triage, SLA flags, human-approved follow-up drafts, audit logging, and CSV workflows.

**Validation:** 22 tests pass. A held-out comparison (25-message test split of 80 synthetic operations messages) measured rules at 96% accuracy versus TF-IDF at 64%.

**Lessons:** Domain rules can outperform a learned model on a small, specific dataset. Metrics are not a production accuracy claim.

[Repository](https://github.com/bassam-111/operations-control-tower)

## AI Operations Assistant

**Problem:** Operations staff need answers grounded in internal SOPs without unsafe invented responses.

**Build:** A local-first TF-IDF retrieval system that cites extracted sentences and escalates low-confidence questions for human review.

**Validation:** 48 labelled questions achieved 93.75% hit@1 and 100% hit@3, with 19 automated tests.

**Lessons:** TF-IDF is transparent but not semantic; this is a retrieval demonstrator, not a production RAG system.

[Repository](https://github.com/bassam-111/ai-operations-assistant)

## YieldCraft Pro Showcase

**Problem:** Pakistani farmers need connected soil, crop, fertilizer, irrigation, disease, market, and profit decision support.

**Build:** A two-person COMSATS final-year project using Django REST Framework, PostgreSQL, React, MILP planning, FAO-56 irrigation logic, and EfficientNet-B0 disease detection.

**Validation:** 2,913 automated backend tests in the private main repository (not publicly verifiable from the showcase); backend and frontend CI was green on the documented run.

**Limits:** The main application repository is private, so visitors should treat this showcase as documentation rather than a downloadable live system.

[Repository](https://github.com/bassam-111/yieldcraft-pro-showcase)

## Fashion CNN Classifier

**Problem:** Build a reproducible, interpretable computer-vision baseline for garment classification.

**Build:** A from-scratch PyTorch CNN with measured reports, a CLI predictor, and a Flask demo.

**Validation:** 87.96% test accuracy across 10,000 FashionMNIST test images.

**Lessons:** Clean benchmark performance does not guarantee real-world photo performance.

[Repository](https://github.com/bassam-111/fashion-cnn-classifier)

## Open-Source Contribution

**Project:** Loan Default Predictor

**Contribution:** 11 tests, a SHAP waterfall display fix, and an MIT license.

**Result:** The change is in the upstream `main` branch (commit d17341e).

[Upstream repository](https://github.com/Aliza-Shahid/loan-default-predictor) · [Commit](https://github.com/Aliza-Shahid/loan-default-predictor/commit/d17341e)
