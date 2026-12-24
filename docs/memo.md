# Memo and other agents

*[Türkçe](../tr/docs/memo.md) · [Overview](../README.md)*

Memo is the assistant of Hale. It is a project of its own (AGPL-3.0-or-later);
[memo-package](https://github.com/Hale-Linux/memo-package) builds it for Hale with a series of patches. You do not
have to use it: when Memo is off, apps, files and settings work as usual.

## What it may do

Memo runs with your rights, not as root, and cannot gain more: `sudo` does not work from inside it. When something
needs root, it asks the service `haled`. That service knows a fixed list of actions. There is none that runs a
given command as root.

How far Memo may go is a level, which you choose in Hale Center under *Memo*:

| | Locked | **With your approval** (default) | On its own |
|---|---|---|---|
| Look: state of services, logs, versions | does it | does it | does it |
| Apps, sound, display, looks, power profile | asks | does it | does it |
| Services, firewall, update of the system | refused | asks: hold Enter | does it |
| What cannot be undone, or is protected | refused | asks: password | asks: password |

* A stricter level applies at once. For a freer one the approval screen asks for your password.
* The switch *Memo's access to the system* locks it, stops what is running and withdraws what is waiting. In a
  terminal: `hale lock`.
* Some services are protected whatever the level. Those that check Memo cannot be stopped at all; turning the
  firewall off takes your password.
* Only administrators of the computer can allow changes of the system. The person created by the installer is one.

For steps that need no root, such as running a command as you or changing one of your files, Memo asks inside
the session. You answer on the desktop.

## How an approval works

1. Memo tells `haled` what it wants, for example: restart the Bluetooth service.
2. `haled` checks it against the rules, works out what will change and whether it can be undone, and waits.
3. You open the approval screen with **Ctrl+Alt+Shift+Esc**. It is drawn outside of the desktop.
4. You hold Enter, or type your password. `haled` looks once more whether anything has changed since; if so, it asks
   again.
5. The result goes into *Activity*, with *Undo* where that is possible.

"The user has already agreed" in a request means nothing: only that screen can approve. What this protects
against, and what not: [Security](../SECURITY.md).

## Where your words go

| Choice | Who sees what you write |
|---|---|
| Free | the service Kilo and the makers of the free models; they may keep it and use it |
| My own key | the provider whose key you use |
| On this computer | no AI provider. If Memo searches the web, the search words still go out |
| Decide later | nobody; Memo is off |

With what you write, Memo also sends what it has learned about you that matters for the request. For health, money
and the like, take your own key or a model on this computer. Memo as shipped in Hale sends no usage data.

A model on this computer needs memory. The smallest one offered asks for 8 GB and is a download of 3.7 GB. It is
loaded with the first question and let go when nobody has used it for a quarter of an hour.

## Claude and Codex in the side panel

At the bottom of the side panel (Super+M) stands who answers. A click on the name lists Memo, Claude and Codex; one that is not there yet
can be installed from the same place, from its maker, and you sign in with your own account there.

* Choosing another one begins a new chat. The chat with Memo stays with Memo and is not handed to another company.
* The one marked as main answers in the field and in new chats. You can change it here and in Hale Center.
* Whoever answers, Memo stays connected behind it through MCP: memory, calendar, web search, and what can be done with this computer,
  by the same rules and with the same approval screen. The memory is shared, so another assistant can read what Memo has learned about you.
* What you write to Claude goes to Anthropic, what you write to Codex goes to OpenAI.
* Asked from the panel, they run confined: they cannot change your files or the system by themselves, only ask for it through Memo.

## Other agents: Claude Code, OpenCode and the like

Whoever prefers another agent can use it. **None of them comes installed.** Memo lends them its abilities through
MCP, the common protocol for such tools: web search, calendar, memory, skills, and what Memo can do with this computer.

* You can choose them on the Memo page of the installer. They are fetched from their makers after the first login.
* An agent that you install later is connected to Memo by itself, within about a minute. If you undo the connection, it stays undone.
  By hand: `memo mcp install claude-code` (or `codex`, `opencode`, `gemini`, `cursor`, `vscode`, `zed` …).
* *Using Memo through my own agent* is a choice of its own in the installer: Memo then answers nothing itself and needs neither a model nor a
  sign-in, and the agent has all of its abilities.

An agent like that is a program of yours, not a part of Hale. It runs with your rights and, unlike Memo, has not given up gaining
more: it can use `sudo` if you type your password. The guard does not watch it. What it wants from `haled` goes by the same rules and to
the same approval screen, there as a program Hale may not know.

## How it is updated

Memo has updates of its own, so that a new Memo needs neither a new system nor a new medium.

* The newest Memo is fetched while Hale is being installed, and looked for once a day after that. It is used from the next start of the computer.
* The Memo in the image is the fallback: for a computer without internet, or when a new version does not start.
* Only versions signed with Memo's own key are accepted. **That key does not exist yet and nothing is published**, so for now everybody has
  the Memo of the image. It was tried with a throwaway key and a server of our own.

Your chats, memory and settings are in `~/.memo` and stay in every case. See [Updates and signing](updates.md).
