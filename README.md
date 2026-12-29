# Refund approvals for AI agents

[**Open the demo**](https://bsaikrishnapm-source.github.io/agent-action-approvals/demo/) · [Approval rules](PRODUCT.md) · [Walkthrough](DEMO_GUIDE.md) · [Validation](VALIDATION.md)

*Independent product case study by Sai Krishna Banda · Synthetic data*

A support agent approves a **$40 refund**. Before execution, the amount changes to **$400**. Should the original approval still count?

**Require a fresh review.** Bind approval to the exact request, order, amount and tenant. Above $100, this example also requires a manager. The extra step costs operator time, so keep read-only order lookup separate.

## Try to change an approved refund

Submit the default request and approve it. Edit the amount, then choose **Simulate execution**. The changed request must fail. Reset and try again without edits. Replaying a completed request in this tab should never create a second receipt.

| Situation | Product behavior |
| --- | --- |
| Same request, within the approval window | Simulate the refund once |
| Changed payload or expired approval | Require another review |
| Amount above $100 | Require manager authority |
| Duplicate execution | Return the original result without another refund |

## What I would measure

Track the share of valid requests completed on the first review and the median wait by refund size. Treat any execution without a matching approval as a stop condition. A spike in expired approvals would prompt a review of staffing and time limits.

The [ten Python fixtures](data.json) use trusted flags. The browser adds a 60-second approval window and in-memory replay handling. A real service would need authenticated reviewers, durable records and an atomic execution check across sessions. This demo never moves money.

## Reproduce the analysis

From a local copy of this repository, run the Python baseline and JavaScript checks with Python 3 and Node.js 20+. Both use built-in libraries.

```sh
python3 simulate.py
node --test test_demo.cjs
python3 export_data.py --output exports
```

The last command writes the scenario inputs to CSV and replaces matching exports. For offline use, open [demo/index.html](demo/index.html) with the rest of the folder intact. The simulation runs locally and resets on refresh.

[Python analysis](simulate.py) · [Browser logic](demo/engine.js) · [All case studies](https://github.com/bsaikrishnapm-source/bsaikrishnapm-source/blob/main/PORTFOLIO.md) · [Sai Krishna Banda](https://github.com/bsaikrishnapm-source)
