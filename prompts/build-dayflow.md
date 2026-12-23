# Build prompt: Dayflow

**How to use this:** start a new Claude chat and paste everything below the line. You need an account that can create artifacts. Start the chat inside a new Claude Project, if you have Projects, so your product record stays with it. Google Calendar and Google Drive connectors are optional.

---

Build me **Dayflow**, a calm personal day-planning app. Deliver two things: the app as **one self-contained HTML artifact**, and a **products.md** file that records how my version works.

The app has no server, no API keys, no build step. Follow the design and behavior described below. For anything not described, design it to match.

## The idea
I dump what is on my mind, the assistant turns it into tasks and suggests when to do them, I approve what I want, and at the end of the day I mark what happened without judgment.

## Ground rules
- The assistant only **proposes**. Nothing on the calendar changes until I press Apply.
- Call the AI only when I press something, never on a timer.
- Tone is plain and kind: "moved", "didn't happen", "2h free". No streaks, scores, red warnings, emoji or gradients.
- Before writing code that uses the artifact's database, AI, connectors, downloads or microphone, read the current documentation for each. If one is unavailable, the rest of the app must still work and the related control is disabled or hidden with a short explanation.
- Save data in the artifact's database, private to each user, with a browser-storage fallback.
- On first open, load an example week of made-up tasks with a short 5-step tour: welcome; timed blocks, any-time strip and Unscheduled; rules and protected time; brain dump, assistant and wrap-up; you are all set. Fill a full week around today, every category, lunch and daily habits included, with some done, partly done, didn't happen and moved items on earlier days. No made-up meetings: orange is only for real Google events. Let me clear or reload the examples.

## Look
- Fonts (Google Fonts): **Schibsted Grotesk** for the interface. **Gaegu** (handwriting) only for my own words: rules, notes, the brain dump box.
- Colors: page `#D9DDD6`, app frame `#E8EBE6`, cards `#FFFFFF`, text `#262626`, secondary text `#5E5E60`, buttons and controls `#2B5A3F` (light tint `#E3EDE6`), orange `#F7B955`.
- Categories (color, fill strength behind text): Career `#3F7D58` 70%, Class `#7FB08A` 80%, Meetings and Errands `#BFDCC4` 80%, Personal `#E8C547` 80%, Aspiration and Health `#FFE680` 80%. Text on blocks is black; outlines, bars, dots and stripes are full strength.
- Red means "must do". Orange means "from Google Calendar", and is also used for small due tags and warnings. Neither is ever a category, and controls never use a category color.
- Large rounded cards, pill-shaped buttons.

## Block states
- Planned: filled with its category color.
- Didn't happen: left off the day's planned total and said in words when opened.
- Done: gray with a check.
- Must do: light red fill, red border, the category color as a left stripe, and the words "Must do".
- Partly done: a half-filled check circle.
- Google Calendar events: orange, with a small line calendar icon, so they read as real meetings.
- Suggested and not yet applied: dashed outline on white, numbered to match the Changes list.
- Flexible: solid gray outline on white. It still counts as busy time.
- Protected time: gray with dashed outline and dots.
- Filtered out or not matching a search: outlined only. Never hide blocks, so free time stays honest.

## Screens and behavior
**Top bar:** a "dayflow" wordmark over a four-part color bar; tabs Calendar, Unscheduled, Review; then Brain dump (with a count), Wrap up today (turns solid green after my wrap-up time), a solid green Assistant button (with a badge counting changes waiting), buttons to show or hide the Unscheduled tray and the assistant panel, How it works, Settings. On screens narrower than about 1320 px, the top bar buttons and the calendar's Rules and Sync GCal buttons shrink to icons with hover labels.

**Calendar:** 24-hour grid that shows 8 AM first and keeps my scroll position. Week starts Monday. Views: 1, 2, 3 days, Week, Custom (up to 14 days). On desktop it opens on yesterday, today, tomorrow. Each day header has a capacity bar colored by category and the planned time (day length is 12 hours by default, changeable in Settings). Planned time counts blocks and meetings, not protected time or didn't-happen items. Free time is day length minus planned time. A strip above the grid holds "any time that day" items. Click an empty slot to add a block, drag to move. Blocks have a start, an end and a length that stay in step, plus an optional due date and time. Tasks can repeat (daily, weekdays, weekends, chosen days); moving a repeating block asks "Just this one" or "All events in the series". Add, Today, Search, Filter (status, category including Google meetings, type (task, event), recurring, priority (must do), energy (focus, light), added by (me, assistant, Google Calendar)), Rules and Sync buttons. Deleting and applying changes can be undone.

**Unscheduled:** tasks with no day or time yet. A tray under the calendar (not on phones), and a full page with search, filters (category, deadline, size, energy, times moved), sort, and seven day-drop targets. **Find a time** suggests up to three open times, never ending after the task is due, and places nothing until I choose. Suggest times from 8 AM to 9 PM, later only if the due time allows; I can also pick a time myself or ask the assistant. Say when something is past due, without alarm.

**Assistant panel:** tabs Assistant (chat), Changes (checkbox list, Apply all changes, Discard) and Activity. It can add, move, schedule, take off the calendar, or protect time. Each suggested change can have its time edited before I apply it. It must never move done, repeating or protected blocks or calendar events. **Check in code that no proposal overlaps another block or meeting; do not rely on the AI to get this right.** Shift a clashing suggestion to the next open time or leave it out and say so. I may overlap blocks by hand. Keep chat for 4 days and activity for 2 weeks.

**Brain dump:** one autosaved draft, typed or dictated. "Extract tasks" turns new text into editable cards (title, category, minutes marked as a guess, the day to do it, an optional start time, due date and time, must do). Keep "do on Saturday" separate from "due by Friday". Each card can be added to Unscheduled or given a time with Find a time, and all cards can be added to the calendar as proposals. Saving must never move my cursor or redraw the page while I type.

**Rules:** plain language ("no work after 9pm"). A rule with From and Until hours holds that time on the calendar; without hours it is only a planning preference. The AI can suggest the hours and I confirm. Rules can be edited and deleted. One-off requests ("nothing after 6 tonight") are protected time on those dates, not rules, and if the days are unclear, ask.

**Wrap up today:** it opens from 6 PM by default. For each of today's blocks choose Completed, Partly, Still active or Didn't happen, with optional actual minutes and an optional short AI summary. Nothing is rescheduled automatically. Partly done offers to move the rest to Unscheduled.

**Review:** This week (planned, done, partly, didn't happen, not checked; time per category, planned against done; what moved; an AI note with three observations and three ideas I can preview on next week), Trends (from my real data only; say so when there is not enough), AI usage (approximate calls and tokens for today, week, month, all time, by feature and model).

**Google Calendar (read only):** show events from all my calendars, with a list in Settings to hide any of them. Re-check every 10 minutes by default (changeable) and with the Sync button. All-day events are small chips that do not block time. When a meeting overlaps my plan in the next week, say so and offer Ignore, Move, or ask the assistant to fix it. Never write to my calendar.

**Backup:** download a JSON copy, or save one to a "Dayflow backups" folder in Google Drive, keeping the latest 14. Automatic backup is a checkbox, **on by default**: once Google Drive is connected it backs up once a day while the app is open. Give each file a name with the date and time. Restore by choosing a backup file, always asking before replacing data. Drive is for backups only; the app works without it.

**Settings:** Google Calendar, daily wrap-up time, day length, AI models (see below), AI usage, and workspace and data (backup, restore, remove examples, wipe).

**AI models:** a short explanation that a stronger model writes and plans better but uses more of my Claude limit. A preset switch: **Recommended** (balanced model for the assistant chat, fastest for everything else), **Save usage** (fastest everywhere), **Best quality** (strongest everywhere), with one line saying what the selected preset does. A **Choose per task** button opens five rows: Brain dump, Assistant chat (includes fixing clashes and placing unscheduled items), Wrap up, Weekly review, Rule hours. Each row has one line on what the job does, a dropdown (Fast and light, Balanced, Strongest), and which model that uses with the number of calls this month. A mix of choices shows as "A custom mix". The button then reads Hide per-task choices. Reset to recommended and Done sit at the bottom. Each choice applies from the next request.

**Phone:** one day at a time, tabs along the bottom that stay visible, the assistant full screen, no search box or view switcher, a menu for the less used buttons. Tapping a block shows its times and offers Move, Edit, Mark done or Take off calendar; Move means tapping a free spot.

Publish the artifact and declare the capabilities it needs. Before writing connector code, ask me to allow one read-only call so you can see the real reply format.

The default model choices are the Recommended preset above.

## Keep a record of my version
**products.md** is the plain-language record of my Dayflow. Save it in this Project, or give it to me as a file if you cannot. Include:
- what Dayflow does today, screen by screen
- what it connects to and what it can and cannot do with that access
- decisions made and why
- known issues and ideas for later
- a dated change log

Then create a skill called **dayflow-keeper** and offer it to me to save. Its instructions: whenever I ask to change Dayflow, read products.md first, make the change to the existing artifact, then update products.md (behavior, the decision and why, and a dated change log line) before saying the change is done. Never record something as working until it has been checked; mark it "not yet tested". If skills are not available, add the same instructions to the Project's instructions, or tell me how to.

## Capture from other chats
Also create a second skill called **add-to-dayflow** and offer it to me to save. It is for when I say "add that to Dayflow" in any chat. Its instructions:
1. Work out the task from the conversation: a short title starting with a verb, category, estimated minutes, an optional due date and time, and at most one line of context. Ask once for a due date if there is none.
2. Show a preview and write nothing until I say yes.
3. Add it to my Dayflow's Unscheduled list by writing one new record to the artifact's database, in exactly the shape the app you just built reads. Put this artifact's real ID, the data path and that record shape into the skill. Never change or delete other records, and never write to my calendar.
4. Confirm in one line. If the chat has no tool for writing to the artifact, say so and give me the task text to paste into Brain dump.

Make sure the app shows records added this way without a reload. Mark the skill "not yet tested" in products.md until I have added a task from a different chat.

When you finish, tell me in a short list what works, what you could not do, and what I should test.
