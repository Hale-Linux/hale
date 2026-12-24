# Updates and signing

*[Türkçe](../tr/docs/updates.md) · [Overview](../README.md)*

## How an update works

Hale is one image, like the image of a container, but one that a computer starts from (bootc on Fedora). An update
is not a pile of packages: the computer fetches the next image, puts it beside the one that runs, and starts it
with the next restart. The running system does not change.

* A few minutes after the start and then every hour, Hale looks for a new version.
* It is downloaded by itself when there is internet that is not paid by the byte and the battery is not low. Only the
  layers that changed are fetched.
* You are told once that it is ready. When you restart is up to you.
* The version before stays. Going back: [Using Hale](use.md#going-back-to-an-older-version).
* A version that is older than the running one is never installed by itself.

To look by hand: Hale Center, *Updates*, *Look for an update*. To switch the automatic part off, an administrator writes this
into `/etc/hale/policy.json`:

```json
{ "updates": "off" }
```

There is no button for that yet.

What comes from where:

| | comes with |
|---|---|
| the system, the desktop, Hale's programs, Memo | the image |
| applications | Flathub, through *Discover* |

## What comes as an update?

All of Hale: its programs, the desktop, colours, settings, wallpapers, Memo, and an app that is new. Each of them has a layer of its
own in the image. When only a setting has changed, only that small layer is fetched and not the rest of the system. The notes of each
version are in the repository [image](https://github.com/Hale-Linux/image/releases).

The files in your home folder and the settings that you changed stay as they are.

## A new version

For the people who work on Hale: **a tag is a release.** Push a tag like `v1.2.3` in any repository of Hale, or in Memo, and every
installed Hale gets it.

    git tag -a v1.2.3 -m "What is new" && git push origin v1.2.3

1. The workflow [Release](https://github.com/Hale-Linux/image/actions/workflows/release.yml) in `image` looks every quarter of an hour.
2. It builds the image from the newest tags, tests it, and starts it once in a virtual machine.
3. It signs and publishes the image with the next number and its notes.
4. Computers find it within about an hour, or at once with *Look for an update*. One approval, and it is there after the next restart.

Commits without a tag reach nobody. When something fails, nothing is published and an issue in `image` says why. No new medium is
needed: the one that exists installs the newest version.

## Signing

The image lies at `ghcr.io/hale-linux/hale:45` and is signed with Hale's key.

* The public key is `signing/hale.pub` in the repository [image](https://github.com/Hale-Linux/image), and part of the image. Whatever
  comes from `ghcr.io/hale-linux` must carry this signature, or it is refused.
* A Hale that was built before 24 December 2026 does not know this rule and takes its first update without looking for a signature. The rule comes
  with it.
* In the test, an image without a signature and one signed by a stranger were refused.

The private key never goes into a repository; it is in GitHub's encrypted store and on the owner's computer. Whoever loses it can never again
publish an update that installed computers accept.
