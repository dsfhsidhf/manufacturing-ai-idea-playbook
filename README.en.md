# Manufacturing AI · Creative Incubation — Season 1

A public idea playbook: **20 non-obvious, testable AI ideas for manufacturing**, reviewed for feasibility, plus a reusable **red-team pre-mortem** method.

![20 ideas at a glance](screenshots/01-ideas-board.png)

- **20 idea cards** across four lenses: counter-intuitive moves, cross-industry transplants, extreme assumptions, organisation/compliance/business model.
- Every card has a beneficiary, a metric, a measure, and a **1–2 week falsifiable experiment**.
- **Review** (project lead): 12 of 20 considered feasible; five recommended to start this week; A05 (Red-team AI) → A01 (calibration generator) → A04 (invalid-inspection audit) first.
- **Red-team run on a real Q5 POC proposal**: 12 failure predictions, 9 of them new blind spots; each with a ≤1-day falsification test.
- Documents and method are in Chinese; this is an English summary. See [README.md](README.md) for the full index.

### Files

- [docs/01_创意提案_第一季.md](docs/01_创意提案_第一季.md) — the 20 full idea cards
- [docs/02_创意评审与落地建议.md](docs/02_创意评审与落地建议.md) — feasibility review
- [docs/03_红队评审_Q5.md](docs/03_红队评审_Q5.md) — red-team failure predictions
- [docs/04_方法_创意发散与卡片化.md](docs/04_方法_创意发散与卡片化.md) / [docs/05_方法_红队事前验尸SOP.md](docs/05_方法_红队事前验尸SOP.md) — reusable methods
- [docs/OPTIMIZATIONS.md](docs/OPTIMIZATIONS.md) — 12 prioritised improvements (incl. inconsistencies found in the source numbers)
- [docs/METHOD_ANALYSIS.md](docs/METHOD_ANALYSIS.md) — how the sprint and red team worked

### Optional DSH Agent preset

The repo is also a DSH bundle: `dsh.bundle.patch` declares the `creative-incubator` preset (「制造业 AI 创意官」).
`dsh plugin --profile desktop add github:dsfhsidhf/manufacturing-ai-idea-playbook` then pick it in a new-session mode picker.

### License

MIT. The numbers in the ideas/review (Kappa, sample sizes, scores) are illustrative assumptions from the original workshop — not measurements. Verify in your own context.
