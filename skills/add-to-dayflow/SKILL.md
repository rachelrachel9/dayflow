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
