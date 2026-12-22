# Golden Passport

Open-source tools for running business processes well: where every case stands, what is blocking it, and what should
happen next, with AI that decides within each process's own rules.

The thinking behind them: [goldenpassport.blog](https://goldenpassport.blog).

## Golden Passport AI

Design a business process, deploy it, then ask a decision model about the cases moving through it: in the playground,
over the API, or from your own agent over MCP.

[![Open Golden Passport AI](https://img.shields.io/badge/Open-Golden%20Passport%20AI-8a6424?style=for-the-badge)](https://ai.goldenpassport.com)
[![Docs](https://img.shields.io/badge/Read-the%20docs-2a62d4?style=for-the-badge)](https://docs.goldenpassport.com)

**[Open Golden Passport AI](https://ai.goldenpassport.com)** · [Docs](https://docs.goldenpassport.com) ·
[goldenpassport.com](https://goldenpassport.com) · [Ideas and requests](https://github.com/GoldenPassport/gpai-community)

| Repository | What it is |
| :-- | :-- |
| **gpai‑process‑motion‑planner‑app** | **The app.** Design processes stage by stage, deploy them in versions, ask about live cases, check texts and data against plain-English checklists, and trace every call. |
| **gpai‑process‑motion‑planner** | **The planner (PMP).** Read-and-advise tools that move a case through its process: where it stands, what blocks the next decision, what to collect and the next best action. It prepares actions but never runs them. |
| **gpai‑process‑motion‑planner‑kit** | **The kit.** The theme, components, layouts and server-side helpers every Golden Passport AI app shares. |

Opening soon as open source, under the Apache 2.0 licence.

### Quickstart

Once the repositories are open, run Golden Passport AI on your own computer. You need [Rust](https://rustup.rs),
a C compiler, SQLCipher, and Node 24+ with [pnpm](https://pnpm.io) 10+. `scripts/setup.sh` checks for them, says how
to install what is missing, and installs the packages.

```bash
git clone https://github.com/GoldenPassport/gpai-process-motion-planner.git
git clone https://github.com/GoldenPassport/gpai-process-motion-planner-kit.git
git clone https://github.com/GoldenPassport/gpai-process-motion-planner-app.git
cd gpai-process-motion-planner-app
scripts/setup.sh
scripts/dev.sh
```

Open http://localhost:3200 and sign in with any email: on your own computer no emailed link is needed. (With
[Mailpit](https://mailpit.axllent.org) installed, `scripts/dev.sh` starts it too, to catch the emails the app sends.)
The decision model, [Kev](https://github.com/jaredpalmer/kev), is optional: clone it next to the
others as `kev` and `scripts/dev.sh` starts it too (this needs Python 3.12+ with [uv](https://docs.astral.sh/uv/)).
Without it the tools still answer, but they say they have not read the texts. The app's README has the details, under
"Running it".
