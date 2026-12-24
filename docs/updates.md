# Updates and signing

*[Türkçe](../tr/docs/updates.md) · [Overview](../README.md)*

## How an update works

Hale is one image, like the image of a container, but one that a computer starts from (bootc on Fedora). An update
is not a pile of packages: the computer fetches the next image, puts it beside the one that runs, and starts it
with the next restart. The running system does not change.

* 15 minutes after the start and then every 6 hours, Hale looks for a new version.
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

Memo also has updates of its own, with a key of its own; the one in the image is the fallback. Nothing is published that way yet, so a newer Memo comes with the image. More:
[Memo and other agents](memo.md#how-it-is-updated).

## What comes as an update?

All of Hale: its programs, the desktop, colours, settings, wallpapers, Memo, and an app that is new. Each of them has a layer of its
own in the image. When only a setting has changed, only that small layer is fetched and not the rest of the system. The notes of each
version are in the repository [image](https://github.com/Hale-Linux/image/releases).

The files in your home folder and the settings that you changed stay as they are.

## Signing

The image lies at `ghcr.io/hale-linux/hale:45` and is signed with Hale's key.

* The public key is `signing/hale.pub` in the repository [image](https://github.com/Hale-Linux/image), and part of the image. Whatever
  comes from `ghcr.io/hale-linux` must carry this signature, or it is refused.
* A Hale that was built before 24 December 2026 does not know this rule and takes its first update without looking for a signature. The rule comes
  with it.
* In the test, an image without a signature and one signed by a stranger were refused.

For the person who publishes, once the image is built:

    bash tooling/colab/release-image.sh IMAGE-FOLDER 0.3 NOTES.md

It gives the image to GitHub. The workflow there checks that the key belongs to the image and that no important part is missing, signs, sends,
and compares what arrived. With `test` at the end the image goes to another name and reaches nobody.

The private key never goes into a repository; it is in GitHub's encrypted store and on the owner's computer. Whoever loses it can never again
publish an update that installed computers accept.
