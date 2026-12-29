# Ishizue: a finance app that calculates its balances instead of storing them

Personal finance PWA that reads bank emails and statements, and works out balances, card debt and a projection from them.

> **Built with AI.** The code is written with Claude Code. I made the decisions about the domain model and the trade-offs below. [How I split the work](#working-with-ai)

**[Open the demo](https://ishizue-pwa.vercel.app/?guest=true)**: invented data in US dollars, no account needed. The source code is private.

![Ishizue on a phone: money available today, the latest movements, and each account with the date of its last confirmed balance](images/ishizue-screens.png)

## The problem

My money is in several banks. Typing every expense by hand does not last: miss a few days and the numbers no longer match the bank.

The banks already send most of what I need, but each one sends something different. One emails every purchase and closes the savings statement every three months. Another sends a statement every month, but emails only the transfers I make. In a third one I have to download the statement myself.

I wanted one app that reads all of that and always knows how much money there is.

## The main idea: a balance is a result

A simple design stores the balance of each account and changes it with every expense. Ishizue does not store the current balance. It works it out each time:

```
balance = anchor + movements + transfers
```

The **anchor** is the last balance that was confirmed, with its date. Only what happened after that date is added. For example, in an account with a statement every three months:

| Date | What arrives | Balance |
|---|---|---|
| Sep 30 | The statement confirms $1,000. This is the anchor | $1,000 |
| Oct 3 | An email reports a $40 purchase with the debit card | $960 |
| Oct 10 | An email reports a $200 transfer to savings | $760 |
| Dec 31 | The next statement closes at $755. It has the same purchase, the same transfer, and a $5 fee that no email reported | $755 |

On December 31 the purchase and the transfer are recognized, the fee is added, and $755 becomes the new anchor.

Two rules follow from this:

- **There is no balance to edit.** If I correct an account by hand, the app saves a new anchor with today's date.
- **The anchor only moves forward.** An old statement can add history, but it cannot change today's balance.

For accounts that pay interest, the app also adds an estimate of the interest since the anchor. The next statement replaces it with the real figure.

```mermaid
flowchart LR
    E[Bank email] --> Q{Seen before, or covered<br>by a statement?}
    Q -->|Yes| X[Skipped]
    Q -->|No| M[Movements]
    S[Bank statement] --> R{Matches a<br>movement?}
    R -->|Yes, confirm it| M
    R -->|No, add it| M
    S -->|closing balance| A[Anchor]
    M --> B[Balance today]
    A --> B
    B --> P[Projection]
```

## Decisions that shaped it

### One purchase, two reports

A bank can report the same purchase twice: by email within minutes, and in the statement weeks later. The name of the shop is often different. If I paid in another currency, the amount is too, because the exchange rate can change before the final charge.

The import looks for the same amount on nearby dates. For the credit card it also accepts an amount up to 2.5% different. If it finds a match, the statement confirms the movement that was already there. If not, it adds what the email missed.

The opposite also happens: an email reports a charge that the bank never collects, such as a temporary hold from a taxi app. When the statement arrives without it, the app hides that movement. It does not delete it, so a later statement can bring it back.

### Statements are read by code, not by AI

An early version read statements with an AI model. A model can read any format, but it can also get a number wrong without warning, and in a finance app that is the worst kind of error.

Now each of the three banks whose statements I read has its own parser, with tests. It is more work, and a change in the format can still break it. But the same file always gives the same result, so each mistake can be found, fixed and kept as a test.

### A big change replaces the budget

A move to another home changes almost every expense. Adjusting them one by one leaves old ones mixed with new ones.

In Ishizue, a scenario starts on a date and replaces the whole set of recurring expenses, except subscriptions. The projection follows it from that date. The cost is that an expense I forget to include disappears from the projection.

![Projection of the next year from today's balance and the budget, with invented data](images/ishizue-projection.png)

## What it can see

An app that reads bank emails has to be clear about this:

- **Email access is read-only.** The app searches only for the senders of the banks you registered, and only when you press Sync.
- **It keeps the movements, not the text of the emails.** Statement files, from the email or uploaded, are kept in private storage.
- **The key to your email passes through the browser once,** when you connect. After that it is kept on the server, and the browser cannot read it back. The same is true for the ID number that opens protected statements.
- **No user can read another user's data.** The database enforces it, not the screen. As the administrator, I could read it.
- **The two AI features are optional, and they send data to Google's Gemini.** The advisor sends balances, debts, salary, budget and monthly totals, but no list of movements. Dictation sends the recording, your categories and your category rules. Both use the free tier, so Google may keep that data and people may review it. If you never use them, nothing is sent.

## The bug that taught me the most

A transfer between my own accounts also shows up in the bank as a payment. So a cleanup looked for a payment with the same amount within five days, and deleted it as a duplicate.

It ran on every sync. The first time it was right. The next time it no longer remembered that the transfer was settled, found another payment that fit and deleted it. That one was real. The cleanup was in the code for five months.

Now the question is asked once, when a line of the statement is about to be saved. I learned that a deletion that can run twice has to remember what it already settled.

## How I check the numbers

- The money rules are plain functions, tested without a database or a network. The project has more than 2,000 automated tests.
- A small set of tests repeats the import with the real matching rules, with the email first and with the statement first, and expects a single movement. One of them turns the fix off, to prove that the duplicate comes back.
- The bank has the last word: the closing balance of a statement replaces the one the app worked out.

## What it costs

- Banks change the wording of their statements without notice. Once, a renamed line made the app count an income twice.
- Every new bank needs its own parser and sample messages.
- The server functions keep their own copy of some shared rules, and both must be updated together.

## Working with AI

- **What I decided:** the domain model. That covers what counts as income, why a balance is computed and which source wins. It is written down in a glossary and about 30 decision records.
- **What I delegated:** the implementation, the migrations, the tests and the investigation of bugs.
- **What I check:** I use it with my own accounts, so I see the numbers often. That is not enough on its own, as the five months of that bug show, so each mistake becomes a test.

## Stack

| Part | Choice |
|---|---|
| App | React, TypeScript, Vite, Tailwind CSS, installable as a PWA |
| Data on the device | TanStack Query with a saved cache |
| Money rules | Plain TypeScript functions, with no database or network |
| Backend | Supabase: Postgres, Auth, Storage and Edge Functions |
| Optional AI features | Gemini, called from the server |
| Languages | English, Spanish and Japanese |
