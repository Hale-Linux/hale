# Installing

*[Türkçe](../tr/docs/install.md) · [Overview](../README.md)*

Hale 0.1 has been installed in virtual machines only. On a real computer you would be the first: use one whose
disk you can lose.

## The two media

| | small, `hale.iso` | large, `hale-full.iso` |
|---|---|---|
| Size | about 0.4 GB | about 2 GB |
| The system | is downloaded while installing, about 1.5 GB | is on the medium |
| Internet | needed | not needed; apps follow with the first connection |
| Works today | only with a registry of your own, because the image is **not published yet** | yes |

There is nothing to download yet. You get both by [building](building.md) them. For now, take the large one.

## Onto a USB stick

Everything on the stick is erased. On Linux:

    sha256sum -c hale-full.iso.sha256
    lsblk -o NAME,SIZE,MODEL                      # which one is the stick?
    sudo dd if=hale-full.iso of=/dev/sdX bs=4M status=progress conv=fsync

`/dev/sdX` stands for the whole stick, not for a partition such as `/dev/sdX1`. The build writes the path of the
build machine into the `.sha256` file; if the check does not find the medium, compare the number by eye.

The medium is made for USB sticks, CDs, UEFI, Secure Boot and BIOS, and the check of the medium looks for each
of them. The tests in virtual machines start it as a CD. A real stick has not been tried.

In a virtual machine: [Testing](testing.md#try-it-by-hand).

## The pages

One question per page. Enter goes on, Esc goes back, Tab moves inside the page. **Nothing is written to the disk
before the last page.**

1. **Language and keyboard**, with a field to try the keys, and the time zone.
   ![Language and keyboard](../pictures/installer-language.webp)
   *Internet* follows only when there is no connection: Wi-Fi, a cable, or a phone connected with USB.
2. **Disk.** You see what is on each disk and what will become of it.
   ![The disk page](../pictures/installer-disk.webp)
3. **Encryption**, see below.
4. **You**: name, user name, password, name of the computer. The password may be skipped at the start of the
   computer; for important things it is still asked.
5. **Applications** from Flathub. Firefox is ticked. You can add and remove all of them later.
6. **Memo**, see below.
7. **Summary.** Hold Enter for two seconds, and the installation begins.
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

How far this is tested: with disks that were laid out like one with Windows, with an NTFS partition and a
stand-in for the boot program. Not with a real Windows. Make a backup first.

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
| On this computer | the model is downloaded after the first login and runs here; from 8 GB of memory |
| Decide later | Memo stays off and sends nothing |

*Planned, being built now:*

* Signing in to Memo **during the installation**, with a ChatGPT subscription: the page shows an address and a code for your phone. You can
  always put it off. A Claude subscription follows after the first login, because Anthropic allows it only in its own program, Claude Code.
* The newest Memo is fetched while installing. Without internet the one on the medium is used.
* *Using Memo through my own agent*, such as Claude Code or OpenCode, instead of Memo as the assistant.

You can change your choice at any time in Memo. More in [Memo and other agents](memo.md).

## After the installation

Take the medium out and restart. The first start creates your account and takes a little longer. Apps that could
not be installed yet follow when there is an internet connection. Then: [Using Hale](use.md).
