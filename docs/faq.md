# Questions and troubles

*[Türkçe](../tr/docs/faq.md) · [Overview](../README.md)*

## Questions

**Can I use Hale every day?** Hale is in beta: you can, but keep a copy of your important files.

**Do I need a new medium for a new version?** No. The medium you have installs the newest Hale when there is internet, and an installed Hale
updates itself. More: [Updates and signing](updates.md).

**Do I have to use Memo?** No. Choose *Decide later* while installing. Memo then stays off, and everything else works.

**Can I use Claude Code or OpenCode instead?** Yes. Choose it in the installer or install it later; it is connected to
Memo by itself: [Other agents](memo.md#other-agents-claude-code-opencode-and-the-like).

**What does Memo cost?** The free choice and a model on your computer cost nothing. With a key of your own you pay the provider by its terms.

**Does Hale send data about me?** Hale's own programs send no statistics. What Memo sends depends on your choice:
[Where your words go](memo.md#where-your-words-go). Looking for updates and installing apps contacts the servers they come from.

**Is it Fedora? Is it KDE?** Both are inside, and we are grateful for them. Hale is not an official product of either project.

**Can I install packages with `dnf`?** Not as usual: the system is one image and is replaced as a whole. Apps come from Flathub. For developer
tools there is distrobox, a separate place with its own packages.

**Do Windows programs and games run?** Hale adds nothing special for them. Steam and Heroic can be chosen during installation.

**Which languages are there?** Hale's own texts are in Turkish and English.

## Troubles

**The installer shows no disk.** On some laptops the setting "RAID" or "VMD" in the BIOS hides it; with "AHCI" it appears. If Windows is installed,
changing this can keep Windows from starting. Find out how to prepare it first.

**"Install next to it" is not offered.** The computer must start with UEFI, the disk needs a GPT table and 30 GB that belong to no partition.
[More](install.md#the-whole-disk-or-next-to-windows)

**The screen stays dark or strange when starting the medium.** Choose the second entry of its menu. It shows what happens
and uses the simplest picture.

**The installer opens again after the restart.** The medium is still in the computer. Take it out.

**The password is not accepted.** Every password field says so when Caps Lock is on. Look also which keyboard layout is shown.

**Hale does not start after an update.** Press Esc or F8 in the first second and choose *Previous version*. To keep it, open
Hale Center, *Updates*, and choose *Stay with this version*. [More](use.md#going-back-to-an-older-version)

**Memo waits, but I see no question.** Press Ctrl+Alt+Shift+Esc. A request ends after five minutes; ask Memo again.

**Memo does not answer.** The free models are limited per internet connection; try again later, or choose another model in Memo's settings. A
model on this computer needs time for its first answer.

**Memo should stop at once.** Hale Center, *Memo*, switch off *Memo's access to the system*. Or `hale lock` in a terminal.

**I forgot the disk password.** Nobody can open the disk without it, neither can we.

**Something else.** Hale Center, *Help*, makes a report. How to pass it on: [Contributing](../CONTRIBUTING.md#reporting).
