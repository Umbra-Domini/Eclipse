<p align="center"><img src="assets/logo.svg" alt="Eclipse logo" width="128" height="128"></p>

<h1 align="center">Eclipse</h1>

<p align="center">
  <img src="assets/screenshot.png" alt="Eclipse dashboard with the task box, project sidebar and Files and Diff tabs" width="100%">
</p>

A Chrome extension that works like a minimal Claude Code. You type a task, Eclipse relays it to an AI chat website open in another tab, and edits files in one folder you pick. There are no API keys: the chat tab is the brain.

Works with DeepSeek, ChatGPT, Gemini and Claude.

**For personal use only.** Load it unpacked. Automating chat websites is against their terms of service and could get your account limited. Do not publish it and use it at your own risk. This is a personal research project and is not released.

## Install

1. Use a Chromium browser (Chrome, Brave, Edge). The folder access needs it.
2. Open `chrome://extensions` (in Brave, `brave://extensions`) and turn on **Developer mode**.
3. Press **Load unpacked** and choose this `eclipse` folder.
4. Brave only: open `brave://flags/#file-system-access-api`, enable it and relaunch.
5. Open a chat site in a tab and sign in.
6. Click the Eclipse toolbar icon, check that it is **Enabled**, pick the chat and press **Open dashboard**.

**After every reload of the extension, reload the chat tab too.** A tab opened before the reload does not get Eclipse's scripts.

## First task

1. Press **Choose folder** and pick your project. Eclipse only reads and writes inside it.
2. Press **Test connection**.
3. Type a task and press **Run**.
4. When a change is waiting, check it in the **Diff** tab and press **Apply selected**.

After a browser restart the folder button says **Reconnect**. Press it.

Eclipse types into the chat tab you used most recently. If you also use that site for your own chats, keep Eclipse's chat in a separate window and click into it before you start.

## Two windows

Chat sites slow down hidden tabs, so keep the chat visible next to the dashboard. **Chat window** puts the chat on one half of your biggest monitor and the dashboard on the other. The browser may ask to read your monitors. Move the windows by hand if the placement is off.

## Sessions and handoff

- **New session** starts an empty chat. Undo history is kept.
- **Handoff to...** moves your work to another chat. Then type `continue`.
- **Copy handoff** copies the same summary so you can paste it yourself.
- **Transcript** downloads the session as `.md` or `.json`.
- If the project has an `ECLIPSE.md`, Eclipse keeps a short summary of recent tasks in it. Your own notes there are left alone. The **Files** tab offers to create it.

## Approve, reject, undo

Nothing is written until you approve it.

- **Apply selected** writes only the ticked files. The model is told which ones you skipped.
- **Reject all** writes nothing.
- **Undo last** puts the newest applied turn back. The last 10 are kept. If a file changed since, Eclipse stops and offers **Force undo**.

## Keyboard

Everything can be done without a mouse. Use **Tab** and **Shift+Tab** to move, **Space** to tick a box, and **Enter** or **Space** to press a button.

| Key | Does |
| --- | --- |
| Ctrl+Enter | Run the task |
| Enter or A | Apply selected (on a focused button, Enter presses that button) |
| Esc or R | Reject all |
| Ctrl+Shift+Z | Undo last |
| Ctrl+B | Collapse or expand the sidebar |
| Left and Right arrows | Resize, when a divider has focus |
| Esc | Close Settings |

## Other features

- **Settings:** themes (Midnight Teal, Nord Frost, Moss, Light), font size, density, font and line wrap.
- **Files:** open and edit files in the dashboard.
- **Voice:** speech to text on your own computer.
- **Mention a file:** type `@` in the task box and pick a file (arrows, Enter or Tab, Esc closes). It is sent with the first message, so the model can edit it straight away. At most 5 files; a large one is cut to fit. Use `@"my file.js"` for spaces, and backticks around an @ that is not a file.
- **Commands:** start a task with `/` to add a saved skill: `/design`, `/theme`, `/polish`, `/responsive`, `/animate`, `/a11y`, `/review`. Stack up to 3: `/design /theme midnight a portfolio site`. Your own go in `commands/<name>.md` in the project (the same name replaces a built in one, up to 1,500 characters).
- **Theme colors:** type hex codes after `/theme`, or save them in `commands/themes.txt`, one theme per line, in the order background, surface, text, accent: `midnight: #002B36 #073642 #93A1A1 #5FFFBF`. Saved themes are listed when you type `/theme `.
- **Attach:** images and documents, on DeepSeek, Claude, ChatGPT and Gemini. Check the chat tab shows the file the first time on each.
- **Run and Open:** start `.py` and `.js` files and preview `.html`. Needs a one time setup, see `runner/README.md`. The model can ask to run a command (`run_cmd`); it waits for your click unless you turn on auto-run for safe ones.

## Safety

- Every write needs your approval, and applied turns can be undone.
- Files such as `.env`, `*.pem`, `*.key`, `id_rsa*` and `secrets*` are hidden from the model and cannot be written. A file holding a private key or token is hidden too.
- The model must read a file before editing it, and an edit is refused if the file changed on disk since.
- Text you send and files you attach go to the chat site. Eclipse has no analytics.
- Model output is shown as plain text, never as HTML.

## If something breaks

- **No answer or "did not answer":** reload the chat tab.
- **"Could not find the message box" or replies not read:** the site changed its page. The selectors are in `content/chat/<site>.js`.

## Tests

No install step and no dependencies, only Node:

```
npm test
```

## Folder layout

```
manifest.json
assets/        logo and icons
shared/        scripts shared by the worker, popup, dashboard and chat tabs
background/    service worker, router, tab and chat control
content/chat/  chat bridge and one adapter per site
popup/         toolbar popup
core/          pure modules, tested in Node
dashboard/     the dashboard page, styles and scripts
runner/        optional local server for Run, Open and run_cmd
tests/         tests
reference/     old relay code, read only
```

`NOTES.md` has the decisions made so far and the known limits.
