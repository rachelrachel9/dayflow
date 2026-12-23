# Set up your own Dayflow

[Back to the README](README.md)

You need a Claude account that can create artifacts.

## 1. Connect Google

In Claude's connector settings, connect **Google Calendar** to see your meetings and **Google Drive** for backups. Both are optional, but the app only asks for what is already connected.

## 2. Download the app

Save [`app/dayflow.html`](app/dayflow.html).

## 3. Paste one prompt

Start a new chat (inside a Project, if you have them), attach `dayflow.html`, and paste everything below the line in [`prompts/setup-dayflow.md`](prompts/setup-dayflow.md).

Claude will:

1. **Publish** your own private copy.
2. **Check** the Google connections.
3. **Write `products.md`**, a record of how your copy works.
4. **Offer two skills** to save: `dayflow-keeper` keeps that record current, and `add-to-dayflow` adds tasks from other chats.

## 4. Try it

- Open the app and click through the tour.
- Add a few things to Brain dump.
- In another chat, say "add that to Dayflow".

## Or build your own

To change the design, or try another tool, paste the [build prompt](prompts/build-dayflow.md). I haven't tried this in other AI assistants.
