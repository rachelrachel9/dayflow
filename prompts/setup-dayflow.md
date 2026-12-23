# Setup prompt: Dayflow

**How to use this:** start a new Claude chat, attach `app/dayflow.html`, and paste everything below the line.

---

Set up Dayflow for me from the attached file, in two parts. **Do both parts in one go, without stopping to wait for me.** You are not done until `products.md` exists and both skills have been offered. If something in part one fails or needs me, note it, carry on with part two, and list it at the end.

## Part 1: the app
1. Publish the attached file as an artifact. Don't change the code. Declare every capability it uses, including **both** connectors. Do not leave out Google Drive, even though only backups use it:
   - database, AI, user, downloads and microphone
   - Google Calendar: `list_calendars`, `list_events`
   - Google Drive: `search_files`, `create_file`, `read_file_content`, `trash_file`
2. After publishing, confirm that both Google Calendar and Google Drive are in the access list. Then check whether Google Calendar and Google Drive are connected to my account. For any that isn't, tell me how to connect it and what I lose without it: no meetings on the calendar (Calendar), no Drive backups (Drive). Both are optional.
3. Don't wait for me to open the app. Go straight on to part two.

## Part 2: records and skills
1. Write `products.md`, a plain-language record of my copy: what it does screen by screen (read the file to get this right), what it connects to and what it can do with that access, decisions, known issues and a dated change log. Save it in this Project, or give it to me as a file.
2. Create the two skills below and offer each to me to save. In add-to-dayflow, replace `<YOUR-ARTIFACT-ID>` with the ID of the artifact you just published. If skills aren't available, tell me how to add the same instructions to a Project.
3. Finish with a short list: what is set up, anything that failed, and what I should test, starting with opening the app to see the "How it works" tour and example week.

### Skill 1
````markdown
---
name: dayflow-keeper
description: Use whenever I ask to change my Dayflow app or make a decision about it, so products.md stays current.
---

1. Read `products.md` first.
2. Make the change to the existing Dayflow artifact. Never start a new one.
3. Update `products.md`: how it behaves now, the decision and why, and a dated change log line.
4. Only then say the change is done. Never record something as working until it has been checked; mark it "not yet tested".
````

### Skill 2
````markdown
---
name: add-to-dayflow
description: Use when I say "add to Dayflow" or "add that to Dayflow" in any chat. Previews one task, then adds it to Dayflow's Unscheduled list after I say yes.
---

Dayflow artifact ID: `<YOUR-ARTIFACT-ID>` (setup fills this in)

1. Work out the task from the conversation: a short title starting with a verb, a category (career, class, meet, personal or health), estimated minutes in multiples of 5, an optional due date and time, and at most one line of context. Ask once for a due date if there is none.
2. Show a preview. Write nothing until I say yes.
3. Get my user ID from the artifact's database, then write one new record at `data/users/<user id>/<task id>`, where the task ID is `t` plus 8 random lowercase letters or digits:
   `{"id":"<task id>","kind":"task","type":"task","status":"planned","title":"...","cat":"career","est":15,"energy":"light","day":null,"start":null,"deadline":null,"mustDo":false,"flexible":false,"notes":"","by":"assistant","estGuess":true,"moves":0,"actual":null,"created":<time now in milliseconds>}`
   Add `"deadlineTime":"HH:MM"` only if there is one. Never change or delete other records, and never write to my calendar.
4. Confirm in one line. If this chat can't write to the artifact, say so and give me the task text to paste into Brain dump.
````
