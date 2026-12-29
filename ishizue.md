# Ishizue: a finance app where balances are computed, not typed

Personal finance PWA that works out balances, card debt and a year-end projection from bank emails and statements.

> **Built with AI.** The code is written with Claude Code. The problem, the domain model and the decisions below are mine. [How I split the work](#working-with-ai)

**[Open the demo](https://ishizue-pwa.vercel.app/?guest=true)**: invented data in US dollars, no account needed. The source code is private.

![Ishizue home screen with invented data](images/ishizue-home.png)

## The problem

I needed one place for income in US dollars, spending in Colombian pesos and accounts in several banks. Most finance apps ask you to type each expense and correct the balance by hand. Miss a few days and the numbers stop matching the bank.

## The main decision: nobody edits a balance

A balance is not a field in Ishizue. It is a result:

```
balance = anchor + movements + transfers
```

The anchor is the last balance a bank statement confirmed. Everything after it comes from real events. Manual entry is left for what no bank reports, such as cash.

```mermaid
flowchart LR
    E[Bank email] --> M{Same charge?}
    S[Monthly statement] --> M
    M --> T[One movement]
    S -->|confirmed balance| A[Anchor]
    A --> B[Balance today]
    T --> B
    B --> P[Projection]
    R[Budget] --> P
```

## Decisions that shaped it

**One charge, two sources.** The bank reports a purchase by email and again in the monthly statement. The import matches both and keeps one row, whichever arrives first. Running it three times gives the same result as running it once, and a test replays that sequence.

**A statement moves the anchor, but never backwards.** When a statement arrives, the account takes its real balance and the estimates it covers are deleted. An older statement loaded later adds history without touching a newer balance.

**Local tax rules are part of the model.** Withholding applies to interest only on days when it passes the legal threshold. When a term deposit matures, the capital returns as capital and only the gain counts as income.

**A big life change replaces the budget.** Moving to another city changes almost every expense. A scenario starts on a date and replaces the whole set of recurring expenses. The cost is that a forgotten expense disappears from the projection. I accepted it because adjusting expenses one by one hides which ones are still valid.

**Statements are read by code, not by AI.** The PDFs go through a deterministic parser with tests. A language model only answers questions in the optional advisor and turns a dictated expense into a movement.

![Year-end projection compared with the plan, with invented data](images/ishizue-projection.png)

## The bugs that taught me the most

**A cleanup that deleted real payments.** Each sync looked for a payment with the same amount as a transfer, within five days, and removed it as a duplicate. The first run was right. The next one no longer remembered that, found another payment that fit and deleted it. Now that question is asked once, before a movement is saved. A deletion that can run twice needs to remember what it already settled.

**Two importers, one event.** Repeating an import was safe, yet the same deposit was counted twice, because the email and the statement each gave it a different identifier. Unique identifiers protect a source from itself, not from another source. Now the statement import checks what the other one already recorded.

## What it costs

- Banks change the wording of their statements without notice, and each change needs a fix in the parser.
- The server functions carry their own copy of some shared rules, and both copies must be updated together.
- Every new bank needs its own parser and sample messages.

## Working with AI

- **What I decided:** the domain model. That covers what counts as income, why the balance is computed and how two sources are reconciled. It lives in a glossary and about 30 decision records.
- **What I delegated:** scaffolding, migrations, tests, and writing the calculations from specs I gave in the language of the domain.
- **What changed for me:** typing stopped being the slow part, and deciding well became it. Keeping the glossary and the decisions up to date is what stops the code from drifting.

## Stack

| Part | Choice |
|---|---|
| App | React, TypeScript, Vite, Tailwind CSS, installable as a PWA that opens offline |
| Data on the device | TanStack Query with a persisted cache |
| Domain logic | A pure TypeScript package, tested without a database or network |
| Backend | Supabase: Postgres, Auth and Edge Functions |
| Optional AI features | Gemini, called from the server so the key never reaches the browser |
