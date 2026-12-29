# Kata: how I keep AI-written code under control

The rules, skills and checks that every one of my projects shares when I work with Claude Code. It is a versioned repository, treated like any other codebase.

> **Built with AI.** Most of the text and scripts are written with Claude Code. The problems come from my own daily work, and I approve each rule before it applies. [How I split the work](#who-does-what)

The repository is private because it also holds account details and client work. Parts of it come from other people: [credits](#credits).

## The problem

An AI agent writes code fast, but every session starts from zero. One session writes tests first and the next one skips them. One asks before a big change and another builds four screens I never saw. Correcting it in chat fixes that session only.

So a correction that keeps coming back becomes part of Kata, and every project gets it.

## How it is organized

| Piece | What it does | Example |
|---|---|---|
| Rules | Always loaded. Say how we work | Fix the cause, never hide the symptom |
| Skills | Loaded when the task needs them | How to review a database migration |
| Commands | Procedures I start | Set up backups for a project |
| Hooks | Scripts that run on their own | Stop the first UI edit until I confirm the design |

## What I learned

**A written rule is not enough.** Twice in one day a session built screens I had not approved, even though it had loaded the UI guide. Now a hook stops the first UI edit of each session and asks whether I approved a mockup. When a rule matters and keeps being missed, I move it from text to a check.

**Not every task deserves a process.** At first everything went through a design step, even hiding a button. Now each task gets a level from 0 to 3. Level 0 goes straight to the change. Level 3 gets a spec, a plan and separate sessions to build it. Risk is judged apart: one line that touches money still gets a careful review.

**More instructions can mean fewer followed.** In one project the agent saw 98 skills and commands, and only 37 still had a description, because the list has a size limit. It could not choose what it could not understand. Now each project lists only the skills of its field, with short descriptions.

**Measure before keeping something.** I counted how often skills were used. Nine code review skills had been called 3 times in 3,394 sessions, while the built-in review ran 492 times. I deleted the nine.

**Low use does not always mean useless.** Fifteen Unreal Engine skills loaded once in 110 sessions, but they covered decisions that did come up. The problem was timing. Each one now names the moment when it applies. I still have to measure whether that worked.

**One agent should not do everything.** For large features, one session plans and reviews while others write the code. When I measured it, the planner was spending its time relaying my test feedback, about 91 times across those features. I added a session just for live testing.

## What it costs

- The rules take space in every session, so I also have to delete.
- A check that interrupts too much gets ignored. One that blocked every edit in the wrong session became a single reminder.
- Third-party skills are copied into the repository with my changes, so updating them is manual work.

## Who does what

- **What I do:** notice what goes wrong, decide which rule or check it deserves, choose between the options and approve the design.
- **What I delegate:** writing the skills and scripts, testing the hooks, and counting usage from past sessions.

## Credits

16 of the 66 skills are copied from other authors, most of them with changes: [obra/superpowers](https://github.com/obra/superpowers), [mattpocock/skills](https://github.com/mattpocock/skills), [trailofbits/skills](https://github.com/trailofbits/skills), [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill), [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) and [cursor/plugins](https://github.com/cursor/plugins).
