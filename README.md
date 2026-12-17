# Vaulta Deposit Assistant

Course project, "AI-powered PM" (Reichman University, MA HCI). By May Elazar and Roi Nakmias.

A prototype of an AI assistant that helps Vaulta customers change an upcoming auto-deposit (skip, lower, move, pause) before it fails and triggers a bank fee. All data is simulated Vaulta synthetic data. No money moves and there is no real customer data.

## What is here

| Folder | Contents |
| --- | --- |
| `docs/AI-PRD.md` | The AI PRD |
| `docs/research-sprint-summary.md` | Research sprint summary |
| `docs/evals-and-pilot-test-kit.md` | Eval cases and pilot test kit |
| `prototype/vaulta-deposit-assistant-artifact.html` | The prototype as a single-file Claude artifact. Needs Claude in the view. |
| `prototype/vaulta-deposit-assistant-artifact-demo.html` | Same page plus a scripted fallback, so it also runs in a plain browser tab |
| `evals/` | Eval dry run (2026-12-14) and the judge patch |

## Live prototype

https://claude.ai/artifact/Y2cwSkLnNNpnqgyEum6pSP (open it signed in to claude.ai; it runs on the viewer's own Claude account, no API key).

## Running the files

Each HTML file is self-contained. Open it in a browser.

- **Inside claude.ai (artifact):** the assistant, support drafts, Evals and the judge call real Claude.
- **Plain browser, `-demo.html`:** the assistant and support drafts answer from canned rules, and the top bar says "SCRIPTED DEMO". Scripted answers are never used for evals or the judge, so they do not count as the AI feature or as eval results.

## Earlier Node version

https://github.com/shalomshmane-lang/vaulta-deposit-assistant
