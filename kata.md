# Kata: how I keep AI-written code under control

The rules, skills and checks that my projects share when I work with Claude Code. It is a versioned repository, treated like any other codebase.

> **Built with AI.** Most of the text and scripts are written with Claude Code. The problems come from using it every day, and I decide which rules go in. [How I split the work](#who-does-what)

The repository is private because it also holds private notes. [Two of its skills](#two-skills-to-read) are published here in full. Parts of it come from other people: [credits](#credits).

## The problem

Claude Code is a coding agent: it reads a project, edits files and runs commands. A **session** is one conversation with it.

The agent writes code fast, but every session starts from zero. One session can ask before a big change, and the next one can build four screens I never saw. Correcting it in chat fixes that session only.

So a correction that keeps coming back becomes part of Kata, and the other projects get it too.

## How it is organized

| Piece | What it does | Example |
|---|---|---|
| Rules | Always loaded. Say how we work | Fix the cause, never hide the symptom |
| Skills | Instructions for one kind of task, loaded when it comes up | How to review a database migration |
| Commands | Procedures I start | Set up backups for a project |
| Hooks | Scripts that run on their own at a fixed moment | Refuse the first edit to a web interface and ask about the mockup |

## What I learned

### A written rule is not enough

In one app, the rule "screens only display, they never calculate" was broken six times while it was only text. What held was a check that fails the build.

Later, twice in one day, a session built interface I had not seen. No rule asked for a mockup first, so I added the rule and a hook together:

```mermaid
flowchart TD
    A[First edit to a web<br>interface in a session] --> B[The hook refuses it and asks:<br>did the user approve a mockup?]
    B -->|Approved, or not needed| C[The agent repeats the edit<br>and it goes through]
    B -->|Not approved| D[The agent shows me<br>a mockup]
    D --> E[I say yes] --> C
```

The hook cannot check that the agent answers the truth. It only makes the question impossible to skip.

### Not every task deserves a process

At first everything went through a design step, even hiding a button. Now each task gets a level from 0 to 3. Level 0 goes straight to the change. Level 3 gets a spec, a plan and separate sessions to build it.

Risk is judged apart: one line that touches money still gets a careful review.

### A skill has to load at the right moment

In one project the agent saw a list of 98 skills and commands. Only 37 still had a description, because the list has a size limit. It could not choose what it could not understand. Now a project can declare its field and list only those skills, with short descriptions.

That was not enough. A skill about testing loaded in 2 of about 1,000 sessions. Then I added a hook that lists, at the start of each session, the moment to load each skill. After that, it loaded in 94 of the next 189.

### Measure before keeping something

I had the usage counted from past sessions. Nine code review skills had been loaded 3 times in about 1,600 sessions, while the review that comes with Claude Code ran hundreds of times. They did the same job, so I deleted the nine.

Fifteen Unreal Engine skills were almost never loaded either, but nothing else covered what they covered. So I tested two of them, asking the same questions with and without the skill. The answers did not improve: the skills repeated what the model already knew. I had them rewritten with facts measured in the engine, and then the answers reached the real cause.

### One agent should not do everything

For large features, one session plans and reviews while others write the code. When I had it measured across 34 features, the planner had passed on my test feedback about 91 times, almost as often as it had reviewed code (108). I added a session just for live testing.

## What it costs

- **The rules take space in every session.** The file has about 5,700 words, twice as many as in November. I delete rules, but not as fast as I add them.
- **A check that interrupts too much does not last.** One refused edits in the wrong kind of session. It became a reminder within minutes, and weeks later I removed it.
- **Copied skills are updated by hand,** because most of them have my changes.
- **I have not measured the final result.** I know which skills load and when. I do not have numbers for fewer bugs or less time.

## Two skills to read

They are copied as they are, so they mention other skills and files that are not published. Some trigger phrases are in Spanish because that is how I write to the agent.

- **[break-the-app](kata/break-the-app.md):** how to hunt for bugs before a release. It starts from a real failure: 10,000 random test sequences missed two pricing bugs, partly because no test ever touched the setting that caused them.
- **[skill-design-review](kata/skill-design-review.md):** the checklist a new skill goes through before it joins the others.

## Who does what

- **What I do:** notice what goes wrong, decide which rule or check it deserves, choose between the options and approve the design.
- **What I delegate:** writing the skills and scripts, testing the hooks, and counting usage from past sessions.

## Credits

16 of the 66 skills are copied from other authors, most of them with changes: [obra/superpowers](https://github.com/obra/superpowers), [mattpocock/skills](https://github.com/mattpocock/skills), [trailofbits/skills](https://github.com/trailofbits/skills), [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill), [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) and [cursor/plugins](https://github.com/cursor/plugins). The method of one more comes from [Weizhena/Deep-Research-skills](https://github.com/Weizhena/Deep-Research-skills). Kata also uses [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill), installed apart.
