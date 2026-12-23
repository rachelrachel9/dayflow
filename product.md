# Dayflow: product doc

## What it is
A personal day planner that lives inside your AI assistant. It holds everything you want to get to, shows how it fits into your day, and makes it easy to change the plan.

**Core loop:** capture, place, do, wrap up, review.

**Platform:** built and optimized for Claude, as a private artifact. This should carry over to other tools like ChatGPT or Gemini, though it hasn't been directly tested there.

## Principles
- The assistant proposes. You decide.
- The AI runs only when you press something.
- Google Calendar is read, never edited.
- Plain, non-punitive language: "moved", "didn't happen", "free". No streaks or scores.

## How it works

### Capture
- **Brain dump:** type or dictate. It becomes cards with a title, category, time estimate, the day to do it, any due date and time, and a must-do flag. You edit them before placing them.
- **Add:** create a task, event, or protected time by hand.
- **From other chats:** the add-to-dayflow skill previews a task and, after a yes, puts it in Unscheduled.

### Unscheduled
Tasks without a day or time. Search, filter, and sort them. **Find a time** suggests up to three open times that respect the due date. Nothing is placed until you choose one.

### Calendar
- One to 14 days on a 24-hour grid, with an "any time" strip above each day.
- Five categories: Career, Class, Meetings and Errands, Personal, Aspiration and Health.
- States: planned, done, partly done, didn't happen, suggested, flexible, protected.
- Moving a repeating block asks: just this one, or the whole series.
- A capacity bar shows how full each day is (12 hours by default).

### Assistant
Chat that can add, move, schedule, unschedule, or protect time. Each suggestion waits in Changes, where you can edit its time, apply, or discard it, and undo.

### Rules and protected time
A rule with hours holds that time on the calendar. A rule without hours guides planning. One-off requests protect specific dates instead of becoming rules.

### Google Calendar
Shows events from the calendars you choose. All-day events don't block time. When a meeting overlaps your plan in the next week, you can ignore it, move your block, or ask the assistant.

### Wrap-up and review
Mark each of today's blocks, with optional actual minutes and summary. Review shows planned against done, what moved, ideas for next week, trends, and approximate AI usage.

### Phone
One day at a time with bottom tabs. Tap a block, then tap a free spot to move it.

### Settings
Calendars and refresh interval, wrap-up time, day length, AI model per task, backup, and restore.

## Data and privacy
- Tasks, rules and settings are saved in the app's own database for each user.
- Chat is kept 4 days, activity 2 weeks, AI usage 90 days, and the latest 8 weekly reviews.
- Backups are JSON files, downloaded or saved to Google Drive (latest 14). Drive doesn't sync data.
- Backups contain your real plan. Don't share them.

## Key decisions
| Decision | Why |
|---|---|
| Built inside an AI assistant, not as a standalone site | No need to trust a new site with your calendar, and other chats can feed it |
| Read-only calendar | Least access needed to plan around meetings |
| Suggest, then confirm | Automatic placement shouldn't surprise you |
| Smaller model for sorting and summaries, stronger one for planning | Controls usage; both can be changed |

## Known limits
- The assistant and calendar need the host platform. They don't work from the HTML file alone.
- Dragging doesn't work on touch screens, so phones use tap to move.
- Dictation depends on the host app offering the microphone.
- The calendar connection may leave out the built-in Birthdays calendar.
- Some recent behavior hasn't been checked in daily use.

## Ideas for later
Add blocks to Google Calendar, a phone widget, better recovery of deleted items, long-term archiving, and notes shown on calendar blocks.

## Appendix: screens

**Brain dump turning notes into task cards**

![Brain dump turning notes into task cards](screenshots/03-brain-dump.png)

**The assistant's suggested changes waiting for approval**

![The assistant's suggested changes waiting for approval](screenshots/04-suggested-changes.png)

**Rules written in plain language**

![Rules written in plain language](screenshots/07-rules.png)

**The weekly review**

![The weekly review](screenshots/05-review.png)
