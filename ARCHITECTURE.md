# Architecture

## Layers
```
ui/        Compose screens + ViewModels (observe Flows, call StudyController)
focus/     Android integration: alarms, foreground service, accessibility,
           usage stats, notifications, WorkManager, boot/time receivers
data/      Room (timetable, study records, distractions), SharedPreferences
           (settings, running session)
domain/    Pure Kotlin, no Android imports: schedule, timer, breaks, statistics
ai/        HTTPS client for your backend
backend/   Node server that holds the AI API key
```

## Core idea: one idempotent `sync()`
`StudyController.sync(now)` compares the timetable with the clock and the saved
session, then does whatever is due: finish, mark missed, start, remind, and
schedule the next alarm. Alarms, boot, app update, clock/time-zone changes,
app launch and a 15-minute WorkManager job all call it, so a missed or duplicate
trigger does no harm.

## Time tracking
The timer is never a counter that ticks in memory. A session stores timestamps:

    focused = [trackingStart, min(now, end)] - union(breaks, emergency pauses,
                                                     distractions, power-off gaps)

It therefore survives the screen turning off, process death and restarts.
Distraction time is *excluded* from focused time and reported separately.
Time while the phone was powered off (detected by the boot counter) is excluded.
Locking the phone does not pause the timer: studying from a book is studying.
The app cannot verify that the student is actually studying.

## Focus Mode: two levels, both opt-in
| Permission granted | Behaviour |
|---|---|
| Accessibility | Selected app is closed to the home screen and a focus screen appears |
| Usage access only | Distraction is detected and recorded, with a warning notification. **Not blocked** |
| Neither | Timer and reminders work; no distraction detection |

The accessibility service reads only the package name of the window in front
(`canRetrieveWindowContent=false`). Reels and Shorts are **not** individually
blocked: only whole apps.

## Triggers
| Need | Mechanism |
|---|---|
| Exact session/break boundaries | AlarmManager (exact if allowed, otherwise inexact) |
| Visible Focus Mode, usage polling | Foreground service (`specialUse`) |
| Safety net, daily reminder, summaries | WorkManager |
| Reboot / update / clock change | BroadcastReceiver |

## Data
`slots`, `records` (one per timetable occurrence, unique key), `distractions`.
A session that crosses midnight counts toward the day it started.
