# Using Hale

*[Türkçe](../tr/docs/use.md) · [Overview](../README.md)*

The pictures show the Turkish system. There, *Activity* is called *Akış* and *Hale Center* is *Hale Merkezi*.

## The login screen

![The login screen](../pictures/login-screen.webp)

Type your password and press Enter. Below the field it says when Caps Lock is on; the keyboard layout is at the bottom left. If this screen
ever fails three times in a row, a plainer one takes its place, so that nobody is locked out.

## The line

Everything stands on one line at the bottom of the screen: the clock, the command field with your open apps, the
small icons for sound and network, and *Activity*.

The ring at the start of the field shows how things are:

| Ring | Word | |
|---|---|---|
| thin and closed | Ready | nothing is going on |
| a heavy part travels around | Working | Memo is busy |
| open | Waiting for you | you are asked something |
| broken | Didn't work | open it to see why |

Hale has two moods, night and day, and changes with the time of day. Everything else can be changed as well:
[Making Hale your own](design.md).

## The command field

Press **Meta** (the key with the Windows sign), or just type on the empty desktop.

![A search in the command field](../pictures/field-search.webp)

* Type a part of a name: apps, folders, files and settings appear. Enter opens the marked one.
* Write a whole sentence: "my bluetooth headset does not connect, restart it". With *Ask Memo* it becomes a task.
* With nothing typed, you find your pinned apps, all apps, the settings, and lock, sleep, restart, shut down.

| Keys | |
|---|---|
| Meta, Alt+Space or Alt+F2 | command field |
| Meta+M | side panel |
| Meta+A | Activity |
| Meta+C | calendar |
| Meta+Alt+P | walk along the line with Tab or the arrows |
| Ctrl+Alt+Shift+Esc | approval screen |

New apps come from *Discover*, or from Memo: "install VLC". Those that come with Hale: [the small apps](apps.md).

What you ask within two minutes after an answer goes on in the same chat; later a new one begins. To go back to the old one, begin with
the word **continue**: "continue, and turn the sound down".

## The side panel: longer talks

**Meta+M** opens a panel on the left in which you talk to Memo. Your open windows stay usable, and **Esc** closes it.

* Your chats are in a list, and a click changes between them. The two minutes do not matter here.
* You can paste or drop pictures.
* At the bottom it says whom you talk to. A click lets you choose another assistant, such as Claude or Codex, and make it your main
  one. Memo stays connected behind it. A chat never changes its assistant; a new chat begins instead. More:
  [Memo and other agents](memo.md).

## Activity: what has happened

Activity lists what you, Memo and the system did, the newest first. Where something can be taken back, the entry has
*Undo*; where it failed, *Try again*. What cannot be undone says so. A longer list with details is in Hale
Center, under *History*.

## The approval screen

When Memo or another program wants to change the system, it has to ask here.

![Memo waits for your approval; the field shows the keys](../pictures/memo-waiting.webp)

1. Press **Ctrl+Alt+Shift+Esc**, or *Open the screen*.
2. The screen turns bronze. You have left the desktop: programs cannot see this screen or press its keys.
3. Read what changes, what happens then, who asked, and whether it can be undone.
4. **Hold Enter for two seconds** to allow it. **Esc** refuses, and nothing changes.

![The approval screen asks for the password](../pictures/approval-password.webp)

For what cannot be undone or would weaken the computer, you type your password as well. The first approval after
the screen was locked needs it too.

Good to know:

* The four keys always lead to the real screen. If something bronze appears and you did not press them, press them.
* A program that Hale cannot identify is called *unknown program*, whatever it calls itself.
* The reason shown was given by the program. It is not proof of anything.
* A request waits for five minutes. After a "no" the same one is not asked again for a minute.

(In the picture with the password the line *Who asked* still has older words. It now reads "The reason Memo gave".)

## When something else asks for your password

Programs that need more rights, such as an installer you started, bring a window on the desktop. It says who asks and for what. **Esc**
refuses.

![The password window says that Caps Lock is on](../pictures/password-window.webp)

## Hale Center

Type "Hale" into the command field.

![Hale Center, status page](../pictures/hale-merkezi.webp)

| Page | |
|---|---|
| Status | is everything fine, version, space, memory, firewall |
| Updates | the version that runs, the next and the previous one |
| Look | ready designs, night and day, the last changes, back to the default |
| Memo | how much Memo may do; one switch takes its access to the system away at once |
| History | everything that was done |
| Help | makes a report about a problem; you read it first, and it is sent nowhere |

Sound, network, displays and the like are in the *System Settings*.

## Going back to an older version

The version before the last update stays on the computer. There are two ways back:

* **From the desktop:** Hale Center, *Updates*, *Go back to it* next to the previous version. Approve, restart.
* **When Hale does not start:** press **Esc** or **F8** in the first second after switching on and choose *Previous
  version*. After a start that did not reach the login screen, the menu comes by itself. This choice counts for one
  start: the newer version starts again with the next restart. Hale Center says so, and *Stay with this version* there
  keeps the older one.

The programs of the system go back. Your files, apps, password and settings stay. The version that you went back from
does not come again by itself, but the one after it does. A computer that has never been updated has no older version.

## In the terminal

Not needed, but there. `hale help` prints:

    status               shows how things are
    ask …                asks Memo, gives it work
    flow [N]             shows what was done lately
    undo [N]             takes something back, the last one if you do not say which
    mode […]             what Memo may do: locked, hybrid, autonomous
    lock                 locks Memo at once and stops what is running
    update               downloads the new version of the system
    rollback             goes back to the previous version of the system
    log [N] [--json]     the detailed record of what was done
