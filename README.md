<p align="center"><img src="assets/icon-mark.svg" alt="Eclipse logo" width="128" height="128"></p>

<h1 align="center">Eclipse</h1>

<p align="center">A Chrome extension that turns an AI chat tab into a coding agent.</p>

> [!CAUTION]
> **Made by Umbra-Domini. This is a showcase only.** Eclipse started as a concept, to see if the idea would work. It cannot be open sourced, because automating AI chat websites goes against the terms of service of the companies that run them. There is no download.

![Eclipse next to Gemini after creating a README through the relay](assets/relay.png)

## What it does

AI chat sites can write code, but you end up copying it into files by hand. Eclipse does that middle part. I pick a project folder, type a task, and Eclipse passes it to a chat open in another tab. The chat answers, Eclipse works out what it wants to do, and shows me the changes before anything is saved.

It needs no API keys and works with DeepSeek, ChatGPT, Gemini and Claude.

## The relay

The relay is the heart of the project. Eclipse types into the chat page the same way I would, waits for the reply to finish, and reads it back.

The first message teaches the chat the rules: answer with a single `relay` block, using a small set of commands. Along with that it sends a view of the folder tree, any files I mentioned with `@`, and the task. A reply looks like this:

```
create_file hello.js
<<<<<<< CONTENT
for (let i = 1; i <= 5; i++) {
  console.log(i);
}
>>>>>>> END
run_cmd node hello.js
done
```

Eclipse reads that line by line and carries it out. Then it sends the results back to the chat, and the chat decides what to do next. One round of this is a turn, and a task can take up to 20.

Chats do not always follow the rules, so Eclipse checks every reply. If there is no relay block, nothing runs and it asks again. If the chat says `done` before it has seen what a command printed, Eclipse ignores that and sends the output first.

Each chat site has its own small adapter, because every page is built differently. The rest of the code does not care which one is being used.

## Reviewing changes

![A new file staged in the Diff tab](assets/diff.png)

Edits are staged first. I can read them line by line, tick the files I want and apply them, or reject the lot. The chat is told what I skipped.

- The last 10 applied turns can be undone
- A file has to be read before it can be edited
- If a file changed on disk since it was read, the edit is refused

## Running code

![Eclipse asking before it runs a command](assets/approve.png)

A browser extension cannot start programs on your computer, so Eclipse has a small helper called the runner. It is a Node script that lives outside the browser.

1. When I open a project folder, the browser starts the runner in the background.
2. The runner finds that folder and listens only on my own machine, on a random port.
3. It hands Eclipse a fresh password each time, so web pages cannot use it.
4. When the chat asks to run something, Eclipse shows me the exact command and waits.
5. The runner runs it and sends back the exit code and output, which go to the chat.
6. When I close the dashboard, the runner stops, along with anything it started.

Commands from the chat are cut off after 15 seconds. There is an auto-run option for safe commands, and otherwise every one waits for my click. I can also run `.py` and `.js` files myself and preview HTML pages.

A program that runs this way can do anything my user account can, which is why the approval step matters.

## Keeping files safe

- Eclipse can only read and write inside the folder I picked
- Files like `.env`, private keys and SSH keys are hidden from the chat
- Replies are shown as plain text, never run as part of the page
- No analytics. What I send does go to the chat site

## Other features

- Built-in file tree and editor
- `@file` mentions and `/skill` commands
- Voice input that is turned into text on my computer
- Handing a session over from one chat to another
- Themes and keyboard controls

## Built with

Plain JavaScript, HTML and CSS on Manifest V3, with no dependencies. The core logic is kept separate from the browser, so it can be tested with Node. There are over 700 tests.
