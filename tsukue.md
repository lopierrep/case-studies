# Tsukue: a task board that Claude Code sessions keep up to date

Desktop app to manage several projects in one place. Its tickets come from different sources: testing notes, what I type and the Claude Code sessions themselves.

> **Built with AI.** The code is written with Claude Code. What a ticket is, who may move it and when it counts as done are my decisions. [How I split the work](#working-with-ai)

It is a private tool for one person, so there is no version to try, and the source code is private. The interface is in Spanish, and the images use sample data.

![Tsukue: a board with four projects and the columns To Do, In Progress, In Review and Done](images/tsukue-board.png)

## The problem

What was pending lived in several places: a list inside a repository, testing notes in another app, and open Claude Code sessions, the conversations where Claude writes the code. To know what came next, I had to read all of them.

The second problem was keeping a board true. I moved every ticket by hand, although the sessions already knew when the work started and when it was ready to try.

## Decisions that shaped it

### The session moves the ticket

When I tell a session to start, it moves the ticket to In Progress and leaves its identifier on it. Long conversations get summarized, and the identifier is how the session finds its ticket again.

The session and I can change the same ticket at once. A script ties each of its changes to the version it read. If I changed the ticket in the meantime, the write is refused and the session reads it again.

Once I archive a session, it can no longer move anything. A separate sync compares the sessions with the board, moves the tickets they left behind and lists the ones it cannot place, such as one in progress with no session.

### Done waits for the deploy

When I archived the last session working on a ticket, the ticket went to Done, even in a project that still had to deploy. The board could say Done before production had the change.

Now that ticket waits in In Review, marked *espera el deploy*, "waiting for the deploy", like "Shopping list from the week's menu" in the image above. To close, it needs the commit that holds its work: a check looks for that commit in a successful deploy.

This is the usual path. In Review always says who or what it waits for:

```mermaid
flowchart TD
    A[A note, a typed ticket<br>or a session] --> B[To Do or Backlog]
    A -->|Work starts at once| C[In Progress]
    B -->|A session starts| C
    C --> D[In Review:<br>waits for Claude's review]
    D --> E{Is there something<br>I can try?}
    E -->|Yes| F[In Review:<br>waits for me]
    F -->|Something is wrong| C
    F -->|It is right| G{Does it ship<br>in a deploy?}
    E -->|No| G
    G -->|No| H[Done]
    G -->|Yes| I[In Review:<br>waits for the deploy]
    I -->|A successful deploy<br>has its commit| H
```

If the list of deployed commits cannot be read, nothing closes. A ticket that stays open too long is better than one that hides unfinished work.

### A note becomes one ticket per area

When I test an app, I write everything at once: sentences, bullets and screenshots. Claude reads the note and proposes the points, and the code groups them into tickets. But an AI can skip a line or add something I never said, so the code checks each point against the note.

![A testing note with two headings and a screenshot becomes two tickets to review, with the words that became no point listed below](images/tsukue-note.png)

In this example, a note about a gardening game becomes two tickets:

- **My headings decide the areas,** "Watering" and "Shop". Claude names an area only where I wrote no heading.
- **My words are kept.** Claude writes the short titles, and the ticket's description is cut from the note. A point that names no words or line of the note is dropped.
- **What is done stays out.** The ticked line is not even sent to Claude.
- **What is left over is shown.** "The music here is lovely" asks for nothing, so it appears below as *Sin punto*, "no point".

The code cannot judge a title, so I review the tickets before they exist.

## The wrong turn

My first version made one card per line. It needed no AI, but this same note would have become five cards with the same type and priority, "The music here is lovely" among them. An afternoon of testing would have put about twenty on the board.

I replaced it the same day. One ticket per line was too small, and one per note would mix parts that move at different speeds. So each area gets one ticket, with its points inside as a list to tick.

## What it costs

- It runs as a Claude artifact: a page hosted on claude.ai and installed as a desktop app. I got storage and the model without a server of my own, but the app cannot run anywhere else.
- Only the sessions' changes are tied to a version. The app saves my edits over the latest copy it has, so a change a session makes at that same moment could be lost.
- The sync only finds deploys that run on GitHub Actions.

## Working with AI

- **What I decided:** what counts as one ticket, who may move it, what Done means, and that no note becomes a ticket without my approval.
- **What I delegated:** the implementation, the tests and the script the sessions use.
- **What I check:** the tickets that come out of each note, and the changes I can see or use.

## Stack

| Part | Choice |
|---|---|
| App | HTML, CSS and JavaScript modules, with no framework |
| Platform | Claude artifact: database, image storage and calls to Claude |
| Note editor | CodeMirror 6, with a live Markdown preview |
| Ticket script | Node.js, sharing its rules with the app |
| Deploy check | GitHub Actions runs, read with the GitHub CLI |
| Checks | Node's built-in test runner |
