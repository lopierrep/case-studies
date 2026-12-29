# Ishizue: a finance app where balances are computed, not typed

Personal finance PWA that reads bank emails and statements, and works out balances, card debt and a year-end projection from them.

> **Built with AI.** The code is written with Claude Code. The problem, the domain model and the decisions below are mine. [How I split the work](#working-with-ai)

**[Open the demo](https://ishizue-pwa.vercel.app/?guest=true)**: invented data in US dollars, no account needed. The source code is private.

![Ishizue on a phone: money available today, the movements behind it, and each account with the date of its last confirmed balance](images/ishizue-screens.png)

## The problem

My money is spread over several banks and two currencies. Most finance apps ask you to type each expense and correct the balance by hand. Miss a few days and the numbers no longer match the bank.

The banks already send everything I need: an email for each purchase and a statement every month. I wanted the app to do the typing.

## The main idea: a balance is a result

Most apps store a balance and change it. Ishizue never stores today's balance. It works it out each time:

```
balance = anchor + movements + transfers
```

The **anchor** is the last balance that was confirmed, with its date. Only what happened after that date is added. A month looks like this:

| Date | What arrives | Balance |
|---|---|---|
| Sep 30 | The statement confirms $1,000. This is the anchor | $1,000 |
| Oct 3 | An email reports a $40 purchase | $960 |
| Oct 10 | $200 move to savings | $760 |
| Oct 31 | The statement closes at $755. It has the same purchase, and a $5 fee that no email reported | $755 |

On October 31 the purchase is recognized, the fee is added and $755 becomes the new anchor. A wrong balance lasts only until the next statement. If I correct an account by hand, that moves the anchor too, so there is no second way to change a balance.

```mermaid
flowchart LR
    E[Bank email] --> M{Already<br>recorded?}
    S[Monthly statement] --> M
    M -->|No| T[New movement]
    M -->|Yes| C[Confirm the<br>existing one]
    S -->|closing balance| A[Anchor]
    T --> B[Balance today]
    C --> B
    A --> B
    B --> P[Year-end projection]
```

## Decisions that shaped it

### One purchase, two reports

The same purchase arrives twice: by email within minutes, and in the statement weeks later. The name of the shop is often different, and sometimes the amount is too, because the final charge can change.

The import looks for the same amount on nearby dates, and then for a very close one. If it finds a match, the statement confirms the movement that was already there. If not, it adds what the email missed. The order does not matter, and importing again changes nothing.

### Statements are read by code, not by AI

A language model could read any statement, but it can also get a number wrong without warning. In a finance app that is the worst kind of error.

So each bank has its own parser, with tests. It is more work, and a change in the format can still break it. But the same statement always gives the same result, so each mistake can be found, fixed and kept as a test. AI is used only for optional features: an advisor that answers questions, and turning a dictated expense into a movement.

### A big change replaces the budget

Moving to another city changes almost every expense. Adjusting them one by one leaves old ones mixed with new ones.

In Ishizue, a scenario starts on a date and replaces the whole set of recurring expenses, and the projection follows it. The cost is that an expense I forget to include disappears from the projection.

![Year-end projection compared with the plan, with invented data](images/ishizue-projection.png)

## What it can see

An app that reads bank emails has to be clear about this:

- **Email access is read-only**, and it searches only for the senders of the banks you registered.
- **It keeps the movements, not the emails.** Statement files that you upload are kept in private storage.
- **The key to your email stays on the server.** The browser can save it but never read it back.
- **Each user can only read their own rows.** The database enforces it, not the screen.
- **The optional AI features send data to Google's Gemini:** a summary of balances and totals for the advisor, or the recording and the category rules when you dictate. If you never use them, nothing is sent.

## The bug that taught me the most

Moving money between my own accounts also shows up as a payment, so a cleanup looked for a payment with the same amount within five days and deleted it as a duplicate.

It ran on every sync. The first time it was right. The next time it no longer remembered that the transfer was settled, found another payment that fit and deleted it. That one was real.

Now the question is asked once, before a movement is saved. I learned that a deletion that can run twice has to remember what it already settled.

## How I know the numbers are right

- The money rules are plain functions, tested without a database or a network. The project has more than 2,000 automated tests.
- One test imports the same email and statement several times, in both orders, and expects a single movement. It also runs the old version, to prove that the duplicate comes back without the fix.
- The bank has the last word: every statement checks what the app worked out.

## What it costs

- Banks change the wording of their statements without notice, and each change needs a fix.
- Every new bank needs its own parser and sample messages.
- The server functions keep their own copy of some shared rules, and both must be updated together.

## Working with AI

- **What I decided:** the domain model. That covers what counts as income, why a balance is computed and which source wins. It is written down in a glossary and about 30 decision records.
- **What I delegated:** the implementation, the migrations, the tests and the investigation of bugs.
- **What I check:** I use it with my own accounts, so a wrong number is one I notice.

## Stack

| Part | Choice |
|---|---|
| App | React, TypeScript, Vite, Tailwind CSS, installable as a PWA |
| Data on the device | TanStack Query with a saved cache |
| Money rules | A separate TypeScript package with no database or network |
| Backend | Supabase: Postgres, Auth, Storage and Edge Functions |
| Optional AI features | Gemini, called from the server |
| Languages | English, Spanish and Japanese |
