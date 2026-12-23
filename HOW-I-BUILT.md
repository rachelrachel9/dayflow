# How I built Dayflow

[Back to the README](README.md)

## How I iterated
1. **Explored the look.** Compared palettes, fonts, and styles as mockups, one screen at a time.
2. **Tried other builders.** Prototyped in Lovable, then built a first version in Google AI Studio.
3. **Built in Claude.** Moved to an artifact where I could change things by describing them.
4. **Tested and refined.** Ran tests with Claude Code, then fixed what got in my way once I planned real days with it.

## Options I evaluated
What mattered: deciding whether this was only for me or easy to share, privacy and permissions, calendar access people can trust, user ownership, no added cost, fast iteration, and fitting into tools people already use.

| Option | Best for | Trade-off for this | Where I landed |
|---|---|---|---|
| Lovable | Quickly prototyping look and flow | Another tool, with potential API costs | Prototyped there |
| Google AI Studio | Apps close to Google Calendar and Drive | Uncertain API costs, slower iteration for me | Built a first version |
| Claude Code or another coding agent | Full control of a custom app, and testing | An extra publish step for every tweak | Used for testing |
| Standalone app on Firebase | A product anyone can sign in to | People have to trust my site with their calendar | Ruled out |
| Claude artifact | Changing things by describing them, where I already work | Depends on Claude | **Chosen** |

## Design decisions
- **You decide, the assistant suggests.** Nothing lands on the calendar until you choose it.
- **A day you can read at a glance.** Color and shape carry meaning, so you don't have to open blocks.
- **Plans change.** Moving things should be easy and never feel like failing.

## What real use taught me
### Reading the day

My yellow "Must do" blocks got lost, so I made them red. Meetings looked too much like my own tasks, so Google events are now orange with a calendar icon. Partly done shows a half-filled circle.

### Moving things around

Moving one repeating task used to move every one, so now it asks whether I mean just this one or the whole series. "Find a time" offers up to three times and waits for me to pick. A meeting clash isn't always a problem: I can ignore it, move the block, or ask the assistant. Dragging doesn't work on a phone, so there I tap a block and then a free spot.

### Matching how I think

When "Saturday" in a brain dump became tomorrow, I separated the day I'll do something from the day it's due. "Nothing after 6 tonight" now protects that date instead of becoming a permanent rule. "Move to Later" read as "do it later", so Later became "Unscheduled".

