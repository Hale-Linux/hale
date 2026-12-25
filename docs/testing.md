# Testing

*[Türkçe](../tr/docs/testing.md) · [Overview](../README.md)*

## What there is

| Level | Where | How |
|---|---|---|
| Each part | every repository | `make check`: formatting, lints, tests, without root |
| Looks | `ui`, `installer`, `center`, `theme`, `desktop` | pages are drawn in Turkish and English, in several sizes, and compared with kept pictures or looked at |
| Services, on a real kernel | `ui`, `guard`, `boot`, `installer` | small machines in QEMU: approval, login, two monitors, boot menu, attacks |
| The image | `image/tests/image.sh` | more than 30 checks before it is packed |
| The medium | `iso/tests/iso.sh` | does it start everywhere, is everything on it, is it small |
| A whole installation | `tooling/vm/test-install.sh` | from the medium to the installed system |
| The pages of the installer | `tooling/vm/test-pages.sh` | the same with the keyboard, as a person does |
| The installed system | `tooling/vm/check-system.sh` | run inside: services, SELinux, firewall, rights |
| An update, as a person takes it | `tooling/vm/test-update.sh` | logs in, takes the update in Hale Center, restarts, checks everything again |

For every release GitHub runs `make check` of each part that has changed, the tests of the image and of Memo, and the last four rows. The
others are started by hand.

## Try it by hand

On a Linux computer with KVM, QEMU with its GTK window, OVMF and Go. Put the large medium at
`~/.cache/hale/iso/hale-full.iso`, then in the repository `tooling`:

    bash vm/try.sh             # installs into a new virtual disk, or starts the one that is there
    bash vm/try.sh --new       # throws the installed disk away and begins again
    bash vm/try.sh --bios      # as an old computer without UEFI
    build/hale-vm -n try stop

The machine gets half of the free memory, 3 to 8 GB, and a disk that grows up to 40 GB.

`hale-vm` also works for scripts, like a person at the computer:

    build/hale-vm -n try key ctrl+alt+shift+esc
    build/hale-vm -n try hold enter 2300
    build/hale-vm -n try shot picture.png

## A whole installation

    bash vm/test-install.sh -i ~/.cache/hale/iso/hale-full.iso PLAN.json -offline

`PLAN.json` holds what the pages would have asked: [contract, chapter 5](https://github.com/Hale-Linux/core/blob/main/CONTRACTS.md#5-installer).
The medium installs, the machine restarts from the disk alone and stays on for checks. `-bios` and `-secureboot` start another
kind of computer. For a disk with a Windows look-alike see `vm/windows-disk.sh`.

## Before a release

Before it is published, every version is installed into a disk and started, the published Hale takes it as an update, and an old medium
installs it as a person does, page by page, next to another system and on an encrypted disk:
[Updates and signing](updates.md#a-new-version).

A finished medium is tried on GitHub's machines, without publishing anything: *Actions*, *Try*, *Run workflow* in the repository
[image](https://github.com/Hale-Linux/image/actions/workflows/try.yml), with the address of the medium. It is installed without internet and then
updated in Hale Center; it is installed with internet, through its pages, next to another system, on an encrypted disk and in English; and an
installed Hale waits until the update comes by itself. A picture of every step is among the artifacts of the run.

Your own report helps too: *Help* in Hale Center collects what is needed. See [Contributing](../CONTRIBUTING.md).
