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
| The installed system | `tooling/vm/check-system.sh` | run inside: services, SELinux, firewall, rights |

There is no automatic run on GitHub yet; the tests are started by hand.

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

## What has been tried, and what not

| Tried in virtual machines | Not tried |
|---|---|
| UEFI, BIOS, Secure Boot | any real computer, laptop or graphics card |
| installing without internet from the large medium | starting from a real USB stick |
| encrypted disk | sleep, batteries, fingerprint readers, printers |
| a broken start, and the way back through the boot menu | a real Windows on the same disk |
| updating and signatures, with a test registry and a throwaway key | updates from the public address, which does not exist yet |
| approving, holding the key too short, refusing | an independent security review |

If you try Hale on real hardware, your report is worth a lot: *Help* in Hale Center collects what is needed. See
[Contributing](../CONTRIBUTING.md).
