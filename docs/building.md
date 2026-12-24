# Building

*[Türkçe](../tr/docs/building.md) · [Overview](../README.md)*

Four steps: prepare a machine, build the parts, make the image, make the medium. All scripts are in
[tooling](https://github.com/Hale-Linux/tooling), folder `colab`.

## The machine

An **Ubuntu 24.04 machine on which you are root**, such as a Google Colab runtime. Neither podman nor a privileged
container is needed. The scripts use fixed paths below `/content` and install packages, so do not run them on your own
computer.

They unpack and build in memory. Ours has 8 cores and 50 GB of memory. With less, bind a folder on the disk to `/content/ram`: that is how
the [release line](updates.md#a-new-version) builds on GitHub's machines with 4 cores and 16 GB, in a little over half an hour. Colab deletes a
machine when it ends: fetch what you need, and end it when you are done.

| Path | |
|---|---|
| `/content/src/NAME` | the repositories |
| `/content/parts/NAME` | what each part installs |
| `/content/ram` | the unpacked trees, in memory |
| `/content/out` | the results |
| `/content/jobs` | the logs |

## 1. Prepare it

As root in the terminal of the machine:

    mkdir -p /content/src && cd /content/src
    for name in tooling image iso brand core desktop ui theme boot terminal center guard memo-package design apps installer; do
        git clone https://github.com/Hale-Linux/$name
    done
    bash tooling/colab/setup.sh          # skopeo, proot, xorriso …
    bash tooling/colab/toolchains.sh     # Go, Rust, clang, Flutter

Cargo fetches `ui` from GitHub while it builds `center`, `apps` and `installer`.

## 2. The parts

    bash tooling/colab/parts.sh brand core desktop ui theme boot terminal center guard memo-package design apps

They are built side by side. `memo-package` fetches Memo, applies its patches and takes longest. The log of each part is
`/content/jobs/part-NAME.log`.

## 3. The image

    bash tooling/colab/build-image.sh

It fetches `fedora-bootc:45`, installs and removes packages, adds the parts in the order of `image/parts.txt`, makes the
initramfs, runs `image/tests/image.sh` and bootc's own checks, and packs. The result is an OCI layout in
`/content/out/oci`, tag `hale`. The packages are kept and only installed again when their lists or the base change.

* `build-image.sh brand core …` with only some parts makes an incomplete image for tests.
* `build-image.sh --no-pack` stops at the finished tree in `/content/ram/image`.

## 4. The medium

    bash tooling/colab/parts.sh brand boot installer tooling memo-package
    bash tooling/colab/build-iso.sh --full
    bash iso/tests/iso.sh /content/out/hale.iso
    bash iso/tests/iso.sh /content/out/hale-full.iso

`hale.iso` downloads the system while installing. `hale-full.iso` carries the image from step 3 and needs no internet. Without
`--full` only the small one is made. What `parts.sh` has made for the image already need not be made again. Continue with
[Installing](install.md) or [Testing](testing.md#try-it-by-hand).

A new medium is rarely needed: with internet every medium installs the newest Hale. It is time for one when the installer itself has changed, or
when the image on it is so old that an installation without internet is no longer wise.

## One part alone

Every part has the same three targets:

    make build                             # into build/
    make check                             # formatting, lints, tests; no root
    make install DESTDIR=/some/tree        # copies files, starts nothing

| Part | Needs |
|---|---|
| `brand`, `core`, `boot`, `terminal`, `design`, `tooling` | Go 1.27 |
| `desktop`, `theme` | Go 1.27; for the checks also Qt's tools and Plasma's modules |
| `ui`, `center`, `apps`, `installer` | Rust 1.90; `ui` also the headers of libinput, libudev, libseat, libxkbcommon and PAM |
| `guard` | Go and clang |
| `memo-package` | Go, a C compiler, GTK 3 and Flutter |

`image` and `iso` have no Makefile; the scripts above use them. The README of each repository says more.

## With podman

`image/Containerfile` has the same steps for a machine with podman. The trees of all parts go into `image/parts/` first. We build
with the scripts above.

## Publishing

How a finished image is signed and reaches installed computers: [Updates and signing](updates.md#signing).
