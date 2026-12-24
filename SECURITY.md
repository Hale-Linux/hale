# Security

*[Türkçe](tr/SECURITY.md)*

An assistant that can change the system is useful and dangerous. It reads web pages, mails and files that others wrote, and it
can be talked into things. Hale therefore does not rely on Memo behaving well.

## The model

1. **No root for the assistant.** Memo runs as the person and has given up gaining rights for good.
2. **A short list instead of a shell.** The root service `haled` knows typed actions. None of them runs a given command as root.
3. **You decide, outside of the desktop.** The approval screen takes the display and the keyboards for itself. Programs cannot draw
   over it, see it or press its keys; keyboards that a program could write to do not count. Ctrl+Alt+Shift+Esc always leads there.
4. **What you see is what happens.** You approve one exact request. If it changes afterwards, you are asked again. Names are only
   shown as known when Hale has verified them.
5. **A way back.** The version before an update stays. For many actions there is *Undo*, and everything is written into the history.
6. **A second line.** `hale-guard` watches Memo from inside the kernel: disks, boot files, accounts, keys, saved passwords, keyboards.

Around it: SELinux is on, the firewall is on, remote login is off, programs of the system cannot be changed while it runs, apps from
Flathub run in their sandbox.

## What it does not do

Please read this part, too.

* **The guard only watches today.** Its default is `watch`: it writes down what is on its list and refuses nothing. The mode `enforce` exists,
  but is not the default.
* **Updates are not signed yet.** See [Updates and signing](docs/updates.md#signing).
* **Your own files are open to Memo.** That is what it is for. Neither the approval screen nor the guard protects all of them from it.
* **At the level *On its own*** Memo changes the system without asking, except for what cannot be undone or is protected.
* **Programs you install yourself** outside of Flathub run with your rights.
* **Without disk encryption** whoever has the computer can read the disk. `/boot` is never encrypted.
* **Nobody from outside has reviewed Hale.** It was tried in virtual machines only.

## Supported versions

None yet: 0.1 is in development and not published.

## Reporting a problem

Hale has no public address for this yet. While the repositories are private, members of the organisation open an issue in the repository of
the part, or in [hale](https://github.com/Hale-Linux/hale/issues) if they do not know which one. Say what somebody could do with it, in which
version, and how to see it. Leave out passwords, keys and other people's data.

Before Hale becomes public there will be a way to report in private. Until then, please do not describe an open hole anywhere in public.

Problems of Memo itself belong to its own project, problems of Fedora, KDE or an app to theirs. If you are not sure, tell us.
