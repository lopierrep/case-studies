# Tanren: a workout app that keeps two devices in step, even offline

Training PWA that guides each set with a timer, decides when to raise the weight and keeps the session in sync between phone and computer.

> **Built with AI.** The code is written with Claude Code. The training rules, the sync model and the decisions below are mine. [How I split the work](#working-with-ai)

**[Open the app](https://tanren-one.vercel.app)** and choose *Continue as guest*: no account needed, and the data stays in your browser. The source code is private.

![Tanren: today's plan, a set in progress and the progression of each exercise](images/tanren-screens.png)

## The problem

I train with the phone beside me and sometimes with the computer open. I wanted either screen to show the same set at the same second, and the workout to go on when the connection drops.

The second problem was the weight. My first plan raised every exercise at the same pace. Large muscles were ready before small ones, so the plan was too easy for some exercises and too hard for others.

## Who the exercises are for

The routine is designed for people with a spinal fusion or other back problems. It avoids loading the spine from above, so the overhead press is always seated, and the notes on each exercise say how to protect the lower back. It is not medical advice: anyone with a back injury should check the exercises with their doctor first.

## Decisions that shaped it

### A workout starts without asking permission

At first the server had to approve each start, so that two devices could not open two sessions. In airplane mode the app opened, but nothing could begin.

Now the session starts on the device and is confirmed later:

```mermaid
flowchart TD
    A[Start workout] --> B{Does the server<br>answer within 5 s?}
    B -->|Yes, and it is free| C[Confirmed session]
    B -->|Yes, another device<br>is training| D[Not started:<br>one session at a time]
    B -->|No| E[Session starts<br>unconfirmed]
    E --> F[Connection returns]
    F --> G{Is another session<br>on the server?}
    G -->|No| C
    G -->|Yes| H[The one with the most<br>recent activity stays]
```

I chose "most recent activity" because that is where the person is actually training. Asking would interrupt a set. The exercises already finished in the other session are kept.

### Both screens count from the same clock

A phone and a computer can disagree by a second or two, which is easy to see in a countdown. Each device measures its difference from the server and corrects for it. Resuming is scheduled 0.8 seconds ahead, so the order reaches both devices before the timer moves.

### Each exercise advances at its own pace

Every weighted exercise has its own load and rep target. On the last set I do as many reps as I can, and the result sets the next target, at most two reps higher. At the top of the range the app offers more weight, and I confirm it.

Testing the limit on every exercise made sessions too long and tiring, so at most two weighted exercises take that test per session. The others hold their target until their turn.

### The history can rebuild the progress

The app used to store only the current weight, so a wrong value left no trace. Now each finished exercise leaves a record of what was done and where it ended. Progress can be rebuilt from those records, and discarding a workout puts each exercise back where it was.

## The bug that taught me the most

One day an exercise was closed twice. The first close was the real one, and it raised the weight. Then a device that still showed the last set closed it again, this time with the new weight. No error appeared, but the progress was wrong.

The session was protected against out-of-date devices, but the progress was saved separately. Now a device checks the server before closing an exercise. If the workout has moved on, it drops the close and shows the current state.

One gap remains: two taps on two devices within a few seconds. Closing it meant redesigning how results are saved, and I decided the risk did not justify it.

## What it costs

- Offline support multiplies the cases to test. Starting without connection, reconnecting and clashing have their own test suite.
- The exercise videos still need internet.
- The routine is fixed: it assumes back-friendly exercises, adjustable dumbbells and a bench, so it is not a general training app.

## Working with AI

- **What I decided:** the training rules, which session wins a clash, what must never be lost and which risks to accept.
- **What I delegated:** the implementation, the tests and the investigation of bugs from the recorded data.
- **What I check:** I use it to train, so I find what tests miss. The double close came from a real workout.

## Stack

| Part | Choice |
|---|---|
| App | React 19, TypeScript, Vite, Tailwind CSS, installable as a PWA |
| State on the device | Zustand, with local storage and IndexedDB |
| Sync | Supabase: Postgres, Auth and Realtime |
| Reminders | Web Push, sent from a Supabase Edge Function |
| Checks | Lint, tests and build on every push |
| Languages | English, Spanish and Japanese |
