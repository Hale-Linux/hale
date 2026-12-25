# Installing

*[Türkçe](../tr/docs/install.md) · [Overview](../README.md)*

Hale is in beta. Back up your files before you begin.

## Download

The ISO is on [the website](https://hale-linux.github.io/#get), about 2 GB. The whole system is in it, so you can install without internet;
only the apps then wait for the first connection.

It does not get old: with internet it installs the newest Hale, with the newest Memo, apps and settings.

To see whether it arrived undamaged, compare its number with the one under *SHA-256* on the website:

| | |
|---|---|
| Windows, in PowerShell | `Get-FileHash hale-*.iso` |
| Linux, in a terminal | `sha256sum hale-*.iso` |

## Onto a USB stick

Everything on the stick is erased. It is not enough to copy the ISO onto it.

**On Windows** take [Rufus](https://rufus.ie) or [Fedora Media Writer](https://fedoraproject.org/workstation/download). Choose the ISO and the
stick. If Rufus asks how to write it, choose *Write in DD Image mode*.

**On Linux** Fedora Media Writer does it too, or a terminal:

    lsblk -o NAME,SIZE,MODEL                      # which one is the stick?
    sudo dd if=hale-VERSION.iso of=/dev/sdX bs=4M status=progress conv=fsync

`/dev/sdX` stands for the whole stick, not for a partition such as `/dev/sdX1`.

**Start from it:** leave the stick in and restart. If your old system comes up, choose the stick in the computer's boot menu. The key for it
is often F12, F11, F9 or Esc, right after switching on. Secure Boot can stay on.

In a virtual machine: [Testing](testing.md#try-it-by-hand). A smaller ISO of 0.4 GB, which downloads the system while installing, comes out
when you [build Hale yourself](building.md).

## The pages

One question per page. Enter goes on, Esc goes back, Tab moves inside the page, F2 changes between the dark and the light look. **Nothing is written to the disk
before the last page.**

1. **Language and keyboard**, with a field to try the keys, and the time zone.
   ![Language and keyboard](../pictures/installer-language.webp)
   ![The same page in the light look](../pictures/installer-language-light.webp)
2. **Appearance**: dark, light, or by the time of day.
   *Internet* follows only when there is no connection: Wi-Fi, a cable, or a phone connected with USB.
3. **Disk.** You see what is on each disk and what will become of it. With a single, empty disk there is nothing to ask, and the page is
   left out; the summary names the disk, and there you can change it.
   ![The disk page](../pictures/installer-disk.webp)
4. **Encryption**, see below. This page comes on portable computers; on others the choice is beside the disk.
5. **You**: name, user name, password, name of the computer. The password may be skipped at the start of the
   computer; for important things it is still asked.
6. **Your picture** for the login screen.
7. **Applications** from Flathub. Firefox is ticked. You can add and remove all of them later.
8. **Memo**, see below.
9. **Summary.** Hold Enter for two seconds, and the installation begins.
   ![The summary](../pictures/installer-summary.webp)

If it fails, the page offers to try again, with your answers still there, and to write the log to a USB stick.

## The whole disk, or next to Windows

**The whole disk** erases everything on it. The disk must have at least 30 GB.

**Next to another system** goes only into free space that belongs to no partition. Other partitions are neither
made smaller nor changed. It needs:

* a computer that starts with UEFI, and a disk with a GPT partition table;
* at least 30 GB of free space. In Windows, *Disk Management* can shrink a partition.

Windows then appears in Hale's boot menu. If BitLocker encrypts it, it is left out, because it would ask for its
recovery key; start it from the computer's own boot menu. Have that key at hand before you change anything.

Make a backup of Windows and your files first.

## Encryption

Useful for a computer you carry with you. The disk password is asked at every start, before the system runs. So
it takes at least 8 characters and no accented letters. **Whoever forgets it loses the files**; there is no back
door.

## The Memo page

![The Memo page](../pictures/installer-memo.webp)

| Choice | What it means |
|---|---|
| Free | no account; what you write goes to free models on the internet, whose providers may keep it |
| My own key | Google Gemini, OpenRouter, Groq, OpenAI, Anthropic Claude or xAI Grok, on their terms |
| My subscription | ChatGPT or Claude. For ChatGPT you sign in during the installation, with your phone: the page shows a QR code, an address and a code. You can always put it off |
| On this computer | the model is downloaded after the first login and runs here; from 8 GB of memory |
| Using Memo through my own agent | Claude Code, OpenCode or Codex instead of Memo as the assistant, with everything Memo can do |
| Decide later | Memo stays off and sends nothing |

A Claude subscription follows after the first login, because Anthropic allows it only in its own program, Claude Code. Signing in to ChatGPT
goes through an independent program that comes with Memo, not through one of OpenAI; companies may restrict such use of a subscription.

The newest Memo comes with the newest system. Without internet the one on the medium is used.

You can change your choice at any time in Memo. More in [Memo and other agents](memo.md).

## After the installation

Take the medium out and restart. The first start creates your account and takes a little longer. Apps that could
not be installed yet follow when there is an internet connection. Then: [Using Hale](use.md).
