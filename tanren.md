# Tanren: a workout app that keeps two devices in step and still works offline

Training PWA that guides each set with a timer, suggests when to raise the weight and keeps the workout in sync between phone and computer.

> **Built with AI.** The code is written with Claude Code. I made the decisions about the training rules, the sync model and the trade-offs below. [How I split the work](#working-with-ai)

**[Open the app](https://tanren-one.vercel.app)** and choose *Continue as guest*: no account needed, and the data stays in your browser. A guest can do a full workout on one device. Sync between devices and reminders need a Google account. The source code is private.

![Tanren on a phone: today's plan, a set in progress and the progression of each exercise](images/tanren-screens.png)

*In the app a workout is called a "forge", and AMRAP means "as many reps as possible".*

## The problem

I train with the phone beside me and sometimes with the computer open. I wanted both screens to show the same set at the same second, and the workout to go on when the connection drops.

The second problem was the weight. My first plan raised every exercise at the same pace. Large muscles were ready before small ones, so the plan was too easy for some exercises and too hard for others.

## Who the exercises are for

The exercises were chosen with spinal fusions and other back problems in mind. No exercise puts a weight on the back or shoulders, and there are no conventional deadlifts. The overhead press is always seated with back support, and many notes say how to keep the lower back neutral.

I found no published weight limit for training with a spinal fusion, so the app does not set one. This is not medical advice: that number has to come from a doctor.

## Decisions that shaped it

### A workout can start without the server

Only one workout can be open at a time, so at first the server had to approve each start. In airplane mode the app opened, but nothing could begin.

The app still asks the server first. If no answer comes in 5 seconds, the workout starts on the device and is confirmed later:

```mermaid
flowchart TD
    A[Start workout] --> B{Does the server<br>answer within 5 s?}
    B -->|Yes, and none is open| C[Confirmed workout]
    B -->|Yes, but another device<br>has one open| D[Not started]
    B -->|No| E[Starts on the device,<br>unconfirmed]
    E --> F{Finished before the<br>connection returns?}
    F -->|Yes| G[Results are uploaded<br>on reconnect]
    F -->|No| H{Did another device<br>start one meanwhile?}
    H -->|No| C
    H -->|Yes| I[The one with the most<br>recent activity stays]
```

I chose "most recent activity" because that is most likely where the person is training. Asking would interrupt a set. The exercises already finished in the other workout keep their results; the one in progress is lost.

### An old screen cannot overwrite the workout

At first the newest change won, by time. That failed: a phone that had been locked could still show an old exercise. One tap gave that old state a new time, and it replaced the progress made on the computer.

Now the workout has a version number. A device sends each change with the last version it saw, and the server accepts it only if that is still the current one. If not, the device loads the current state first.

### Both screens count from the same clock

A phone and a computer can disagree by a second or two, which is easy to see in a countdown. Each device measures its difference from the server and corrects for it.

When I resume after a pause, the start is scheduled 0.8 seconds ahead. That is normally enough for the order to reach both devices. If it arrives late, that device jumps to the correct second.

### Each exercise advances at its own pace

Every weighted exercise has a rep range and its own target. On the last set I can go up to two reps past the target, and what I reach decides the next one. For example, with a range of 8 to 12:

| Target | Last set | What happens next |
|---|---|---|
| 8 | 10 | The target goes up to 10 |
| 10 | 9 | The target stays at 10: a bad day does not lower it |
| 10 | 12 | The target goes up to 12, the top of the range |
| 12 | 12 | The app offers more weight. If I accept, the target goes back to 8 |

Testing the limit on every exercise made the sessions long and tiring. So at most two weighted exercises get that test per session, in turns. The others repeat their target, and one that is already at the top of its range can still go up.

Each finished exercise leaves a record with its result, not only the steps to calculate it. If I change the rules later, old results do not change.

## The bug that taught me the most

An exercise closes when its last set is done, and then the app saves the result. One day the same exercise closed twice. The first close was the real one, and it raised the weight. Then a device that still showed the last set closed it again, this time with the new weight. No error appeared, but the progress was wrong, and the second close had replaced the record of the first.

The version number protected the workout, but the progress was saved separately, without that check. The data could not tell me how the device got there: it could have missed the first close, or it could have been corrected too late. So the fix had to cover both. Now a device with a connection reads the server before it closes an exercise. If the workout has moved on, it drops the close and shows the current state.

## What it costs

- Two gaps remain. Without a connection there is no server to check, so the close goes ahead. And two taps on two devices within a few seconds can both count. Closing that second gap meant redesigning how results are saved, and I decided the risk did not justify it.
- Offline support multiplies the cases to test. Starting without a connection, reconnecting and clashing with another device have their own tests.
- The exercise videos need internet.
- There is one routine and it cannot be edited. It needs adjustable dumbbells and a bench, so this is not a general training app.

## Working with AI

- **What I decided:** the training rules, which workout wins a clash and which risks to accept.
- **What I delegated:** the implementation, the tests and the investigation of bugs from the recorded data.
- **What I check:** the app is used in real workouts, and that finds what the tests miss. The double close came from one.

## Stack

| Part | Choice |
|---|---|
| App | React 19, TypeScript, Vite, Tailwind CSS, installable as a PWA |
| State on the device | Zustand, saved in local storage |
| Sync | Supabase: Postgres, Auth and Realtime |
| Reminders | Web Push, sent from a Supabase Edge Function |
| Checks | Lint, more than 800 tests and the build, on every push to the main branch |
| Languages | English, Spanish and Japanese |
