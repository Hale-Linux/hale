# Architecture

*[Türkçe](../tr/docs/architecture.md) · [Overview](../README.md)*

This is the map. The exact interfaces are in one place only:
[CONTRACTS.md](https://github.com/Hale-Linux/core/blob/main/CONTRACTS.md) in `core`.

## Layers

| Layer | What it is |
|---|---|
| Base | `fedora-bootc:45`: kernel, systemd, SELinux, bootc; server parts removed |
| Disk | Btrfs for the system, ext4 for `/boot`, an EFI partition; LUKS if wanted. Programs cannot be changed while the system runs |
| Desktop | KDE Plasma 6.8 on Wayland, with parts and looks of its own |
| Hale's services | `haled`, `hale-session`, `hale-approve`, `hale-guard` |
| Assistant | Memo, as a service of the person |
| Applications | Flatpak from Flathub |

Hale's own programs are written in Go and Rust. QML, shell and C are used where Plasma, the build and the kernel need
them.

## From the switch to the desktop

1. Firmware, then Fedora's signed shim and GRUB. No menu is shown unless it is needed.
2. The boot screen (Plymouth) with the ring; it asks for the disk password.
3. On the very first start `hale-firstboot` creates the person and the settings from what the installer left.
4. The login screen `hale-greeter`, started by greetd. If it fails repeatedly, KDE's login screen takes over, and
   after that a login in text.
5. Plasma, with Hale's strip, field and sky. `hale-session` starts with it, Memo 15 seconds later, if it is set up.

## Who talks to whom

```text
   you ──► desktop ──────► hale-session ──────► Memo            as the person
              ▲              (session bus)       │
              │                   │              │ typed request, /run/hale/sysd.sock
              │                   ▼              ▼
              │              ┌──────────── haled ───────────┐    as root
              │              │ rules, journal, undo         │
   Hale Center ────────────► └──────┬───────────────────────┘
              (system bus)          │ /run/hale/approve.sock, root only
                                    ▼
   you ──► keyboard ──────► hale-approve                         outside of the desktop

   hale-guard (eBPF, in the kernel) watches Memo and all it starts
```

* **`haled`** performs typed actions as root and nothing else. The kernel tells it who is calling. Each change becomes a
  systemd unit of its own; the service itself is locked down. It keeps the journal and can take things back.
* **`hale-session`**, one per person, is the only thing the desktop talks to: state, requests, the activity.
* **`hale-approve`** takes the display and the keyboards directly, on a terminal of its own, and draws without Plasma.
* **`hale-guard`** is the second line behind all this. By default it only writes down what it sees.
* **`hale-center`** shows and asks; it changes nothing by itself.
* **`hale-auth`** is the password window for programs of the desktop, `sudo -A` and `ssh`, in place of KDE's.

Every part is meant to survive the absence of the others: without Memo the field still opens apps, without `haled` the
desktop still works.

## How the parts come together

Each repository is a *part*: `make install DESTDIR=…` puts its files into a tree. The recipe in `image` adds the
trees of all parts to Fedora's packages, in the order of `image/parts.txt`, and decides which services start. Every
part becomes a layer of its own, so a small change is a small update. See [Building](building.md).

Looks have one source as well: `brand/tokens.json` holds every colour, size and time, the others use copies of it.

## Installation

The medium is a small live system without a desktop. `hale-installer` draws the pages, `hale-install` does the work;
they talk JSON, and the engine can be used without the pages. The large medium also carries the image and hands it out on
`127.0.0.1`, so that both media install in the same way.

With internet the engine asks the registry first and installs the newest image, also from an old medium; the one on the large medium
is the spare. So Memo, the apps and the settings are always as new as the system that is installed. A small part of Memo is on
the medium for signing in. See [Memo and other agents](memo.md#how-it-is-updated).
