# Kura: a cooking app that works out what is left at home

Kitchen PWA that answers "what do I cook today?" with the food already at home, in portions sized for the day.

> **Built with AI.** The code is written with Claude Code. What the app does and the decisions below are mine. [How I split the work](#working-with-ai)

**[Open the app](https://kura-tawny.vercel.app)** and choose *Continue as guest*: no account needed, and what you log stays in your browser. The pantry starts empty, so add a few foods to see it work. Sync and receipt reading only work for accounts I approve. The source code is private.

![Kura: what to cook for lunch, a recipe step with its timer, and the week's plan, with an invented pantry](images/kura-screens.png)

## The problem

A recipe app does not know what is in my fridge. A pantry app does, but only while I type every purchase and every gram I use.

I wanted one screen with what I can cook now and how much of it. In Kura, one tap after cooking takes the ingredients out of the pantry, and a photo of the receipt puts a purchase in.

## Decisions that shaped it

### Store what happened, not what is left

My phone and my computer can both work offline. If each one saved only the current amount, the last to connect would erase what the other did.

So Kura never saves an amount it worked out. It saves what happened, and replays that list to get the pantry:

| What happened | Rice at home |
|---|---|
| Bought 1 kg | 1,000 g |
| Cooked chicken and vegetable rice, two portions | 840 g |
| Marked rice as finished, by mistake | 0 g |
| Undid it | 840 g |

Undo is one more line, so nothing in the list is edited or deleted. Two devices join their lists, and an action sent twice counts once.

```mermaid
flowchart TD
    A[Bought, cooked,<br>ate, ran out] --> L[(List of what<br>happened)]
    R[Receipt photo] --> C[Claude reads it]
    C --> V[I review it]
    V --> L
    W[Week's plan: Kura fills it,<br>I can change it] --> L
    U[Undo] --> L
    L -->|replayed| P[Pantry, cooked<br>portions and plan]
    P --> T[What to cook now]
    P --> S[Shopping list]
```

### The recipe adapts to the day

A fixed recipe ignores what I already ate. In Kura, ingredients such as rice and meat grow or shrink, within limits, to fit the meal.

For an average person, a lunch of chicken and vegetable rice takes 80 g of rice and 190 g of chicken. If breakfast goes 300 kcal over its share, the same lunch takes 60 g and 145 g.

Portions already cooked are offered first, then the planned meal, then what I can make with the food at home, starting with what is about to spoil.

### AI reads the receipt, I confirm it

Every store prints its receipts differently, so Claude reads the photo instead of a parser per store. A model can misread, so its answer is only a proposal:

- Code adds up the prices and warns me when they do not match the total.
- The sum cannot catch a wrong product, so names that are new to Kura are set apart for me to review. It remembers my answer for that store.
- Nothing is saved until I confirm. Right after saving, one undo takes the whole receipt back.

**What is sent to Claude:** the photo and Kura's product list. **What Kura stores:** the store, the date, the total and each line with its price, never the photo. Anthropic normally deletes what it receives within 30 days.

### The week plans itself

Knowing today's lunch does not tell me what to buy for the week. Kura fills seven days of lunches and dinners by itself, and I can change any meal.

A phone that has not synced could plan around an empty pantry, so a device with an account waits until it is up to date. A meal I chose always wins over one Kura chose, even if it arrives later.

## A bug hidden by its own message

When Google sign-in failed, the app said to check the connection. It said that for every failure, so the message hid the real cause.

The first fix made each failure give its own reason. The second one fixed the cause: browsers blocked Google's window when Firebase took too long to open it. Now the page itself goes to Google and comes back, with no window to block. An error message that guesses sends you to the wrong place.

## What it costs

- The pantry is an estimate: food nobody logs is still there for Kura, until someone corrects the amount.
- When two devices are offline, their clocks decide the order of what happened, so a wrong clock can leave an amount slightly off.
- A planned meal does not change by itself when the pantry does.
- Reading a receipt needs internet and costs an estimated few US cents.
- The 22 recipes are part of the code. Adding one takes a drawing and texts in English, Spanish and Japanese.
- The recipes and starting prices are Colombian. The calorie goal uses a formula for men, and it is an estimate, not medical advice.
- It is new. I do not cook with it every day yet, and the receipt reader has not met a real receipt.

## Working with AI

- **What I decided:** what the app stores, when a plan may change, what is sent to a model and what it must never have: streaks, alerts or pending tasks.
- **What I delegated:** the implementation, the tests, the drawings, the translations and the research of prices and nutrition.
- **What I check:** I approve each design before it is built, with a mockup for most screens. I tried the finished app on my phone.

## Stack

| Part | Choice |
|---|---|
| App | React 19, TypeScript, Vite, Tailwind CSS, installable as a PWA that opens offline |
| Data on the device | The list of what happened, in local storage |
| Sync | Neon Postgres through its Data API, with row-level security and no permission to edit or delete |
| Sign-in | Firebase Authentication with Google |
| Receipts | Claude API, called from a Vercel Function so the key never reaches the browser |
| Checks | Vitest before each commit, with the database rules tested in PGlite; lint and types on every build |
