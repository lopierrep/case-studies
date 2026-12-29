---
name: break-the-app
description: 'Use when a TypeScript app''s fast-check battery must reach every write path, or any app must be hunted for bugs before a release; returns a coverage gate, SQL invariants and failing tests. Triggers: "rompe la app", "busca errores antes de lanzar", "monta la batería aleatoria", "los tests aleatorios no lo vieron", "corre la cacería". Not for: test level (`testing-strategy-review`).'
---

# Break the app

A random battery finds only what its author let it reach. One app ran
10,000 fast-check sequences and still missed two stale-price bugs: no
command reached the setting that changed the price, the generated data never
built the state it needed, the hand-written model expected the same stale
charges the code left, and the 10,000 never ran outside a script nobody
called. An agent reading the write functions found both in an hour. This
skill covers both: the battery (*Harden*) and the read (*Hunt*).

- **Harden** — once per project, and again when a write function appears.
  Needs TypeScript and fast-check model-based tests (`fc.commands` plus
  `fc.asyncModelRun`).
- **Hunt** — before each release, or on request. Works on any stack; when
  the project has a battery, each finding also feeds it.

fast-check APIs verified against the 4.x docs (v4.fast-check.dev) on
2026-12-17. fast-check 5 exists and its docs are the default at
fast-check.dev: on a project with 5.x, re-check them there.

## Harden

### 0. No battery yet

Build the smallest one first: a model of the state, one `fc.AsyncCommand`
per write function the app's main flow uses, and one property that runs
`fc.asyncModelRun` against a fresh database per run (fast-check docs,
*Model based testing*). The gate below then lists what is still missing.

### 1. The coverage gate

A test that fails when a function that writes is in no command list.

- **The write functions**, read from the source of truth, never typed by
  hand: the database catalog (Postgres: `pg_proc` in the API schema with
  `provolatile = 'v'`), the API router's route table, or the server's
  exported mutations.
- **The functions the battery names**, by a static scan of the command
  modules for the call pattern (`api.<name>(`). fast-check has no built-in
  check that each command was drawn.
- **An `excluded` map**, `{ name: reason }`, for functions the battery must
  never reach (an operator-only path, a mail sender). "Later" is not a
  reason. A name in it that no longer exists fails too.
- It also lists, without failing, the commands that never draw a hostile
  argument (section 3).

**Reach, in the long run.** A name in a command is not a call that
succeeded: a command whose `check` is never true, or that always hits a
mapped error, passes the gate and reaches nothing. Count successful calls
per write function at the one path every command calls through, and fail
the long run on any write function with zero.

### 2. Invariants, written once as SQL

The model is written by the same people as the code and shares its
assumptions, so an invariant reads the stored data, never the model. Each
project writes its own, in four families:

| Family | Example |
|---|---|
| A derived value equals its source | A charge with no payments and no agreed value equals what the pricing function returns for it today |
| Totals balance | Each account: charges − discounts − payments = its balance |
| Nothing crosses tenants | A read or write as tenant A never sees or changes tenant B (what `supabase-rls-review` requires, checked under load) |
| No unexpected error | Every error is one the app maps (its own codes); a raw SQLSTATE, a 500 or an uncaught throw fails |

Write the first three as one SQL function that returns the violating rows
and takes a scope (a tenant, or a list of ids). The same function then runs
in three places:

- **After every command in the battery,** scoped to the tenants and ids the
  command named; the whole-database form once at the end of each sequence.
  Give each sequence its own tenant instead of resetting the database.
- **At the end of any migration** that changes how a derived value is
  worked out: it fails, naming the rows, when existing data is left wrong.
- **On the restored production copy,** when the project's backup job
  already restores a dump to check it: drift in real data shows within a
  day.

The fourth family lives in the battery: a thrown error is checked where it
is caught.

```ts
const withInvariants = <M extends object, R>(
  arb: fc.Arbitrary<fc.AsyncCommand<M, R>>,
  invariants: (real: R, cmd: fc.AsyncCommand<M, R>) => Promise<string[]>,
) => arb.map((cmd): fc.AsyncCommand<M, R> => ({
  check: (m) => cmd.check(m),
  async run(m, r) {
    await cmd.run(m, r);
    const broken = await invariants(r, cmd);
    if (broken.length) throw new Error(`After ${cmd}:\n${broken.join('\n')}`);
  },
  toString: () => cmd.toString(),
}));
```

### 3. Hostile arguments

Each command sometimes draws an argument no form would send. Draw them from
the controls `web-app-security-review` > *Input at the boundary* lists:
another tenant's id, a negative amount, a date outside the range, an empty
string, a huge number, a deleted row. About one draw in ten is enough. The
command then expects a mapped error and that nothing was written: one query
returns a hash per touched table (`md5(string_agg(t::text, ',' order by
t::text))`, scoped to the tenants involved), compared before and after.

### 4. Where it runs

The short count runs with the rest of the suite, as `testing-strategy-review`
> *Which tests run when* lists it. Before each release, after the hunt's
fixes, the long run: 10,000 sequences on the owner's PC against the local
test database, from one script that sets `numRuns`. The release checklist
records the commit. Never nightly in Actions on a private repository
unless the minutes are measured first: they are shared with CI.

A failure prints the seed, path and the commands' `replayPath`. Replaying it
needs all three: `{ seed, path, endOnFailure: true }` in `fc.assert` and
`{ replayPath }` in `fc.commands`. Paste them into the failing test while
fixing, then remove them.

## Hunt

1. **Start point.** The last hunt's commit, from `docs/testing/hunts.md`. No
   hunt yet: every write function counts as changed.
2. **The changed write functions.** The names come from the diff body, not
   from file names: `git diff -U0 <last>..HEAD -- <migrations, routes,
   mutations>` filtered for definition lines (Postgres:
   `create (or replace )?function`), kept only if they are write functions
   (the gate's list). Read each one's current definition (Postgres:
   `pg_get_functiondef`), never every intermediate version in the diff.
3. **The writer map.** One query or grep, not an agent's reading: for each
   table, the functions that insert into, update or delete from it.
4. **What each changed function can leave wrong.** Start from the
   derived-value invariants and the writer map. For each derived value it
   touches: does every other writer of the same inputs recompute it? What
   happens on data written before the function existed, on another tenant's
   id, twice, after a void? A derived value with no invariant is a Harden
   gap: report it. On a first hunt, split the work by derived value (prices,
   balances, marks), one agent each, when `subagent-vs-direct-decision` says
   subagent; launch them in one message.
5. **Scenarios as tests,** through the app's real API, never rows inserted
   by hand, at the level `testing-strategy-review` picks. Run them.
   - **Fails:** a confirmed finding. Report it with `file:line`, the steps,
     and what a user would see (a customer billed the wrong amount). The
     test is the first step of its fix (TDD). Then name which cause let the
     battery miss it — no command reaches it, the generators never build
     the state, or the model shared the code's assumption — and fix that in
     Harden too, so the next bug of its kind is caught.
   - **Passes:** delete it. If the battery could not reach that path, first
     add the command or invariant that does.
6. **Record it.** A line in `docs/testing/hunts.md`: date, `<last>..<sha>`,
   the functions attacked, the findings. The next hunt starts at `<sha>`.

A confirmed finding blocks the release, as a confirmed `/security-audit`
finding does (`web-app-security-review` > *Pre-release audit*). One the
owner calls by design gets an ADR if it passes `adr-write`'s decision test,
otherwise a backlog line with that answer, so the next hunt does not raise
it again.

## Expected output

```markdown
## Break the app — <project>, <date>

Harden: gate <N> write functions, <M> covered, <K> excluded (each with its reason)
Reach (long run): <write functions with zero successful calls, or none>
Invariants: <families present> — missing: <families>
Hostile arguments: <commands that draw them> / <commands>
Long run: 10,000 sequences at <sha> — green | failed (seed, path, replayPath)

Hunt <last>..<sha>: <n> functions attacked
- [blocking] <finding> — `file:line` — what a user sees — failing test `<path>` — battery gap: <cause> → <fix>
- [by design?] <finding> — question for the owner
```

## What this skill is NOT for

- Test level, mocks and which tests run per commit → `testing-strategy-review`.
- Writing a feature's tests → `test-driven-development`.
- Attacking the deployed app from outside (HTTP or UI fuzzing): not covered.
- Security review → `web-app-security-review` and `/security-audit`.

## Pitfalls

- **Raising the count instead of the reach.** More sequences over the same
  commands find nothing new; the gate, the reach count and the invariants do.
