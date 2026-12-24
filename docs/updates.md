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

*Planned, being built now:* Memo gets updates of its own, with a key of its own; the one in the image is then only the fallback. Nothing of it is
published yet. More: [Memo and other agents](memo.md#how-it-is-updated).

## Today

**The image is not published.** An installed Hale expects it at `ghcr.io/hale-linux/hale:45` and does not find
anything there. So looking for updates does not bring any yet. In tests a registry of our own takes that place.

## Signing

Planned, prepared and tried with a throwaway key, but **not switched on**: the real key does not exist yet.

* The public key will be in `signing/hale.pub` of the repository [image](https://github.com/Hale-Linux/image). As
  soon as it lies there, the build adds a rule to the image: whatever comes from `ghcr.io/hale-linux` must carry this
  signature, or it is refused.
* As long as it is missing, such an image is accepted **without a signature**. That is why Hale must not be published
  before.
* In the test, an image without a signature and one signed by a stranger were refused, and the right one was accepted.

For the person who publishes:

    skopeo generate-sigstore-key --output-prefix hale      # once; hale.pub and hale.private
    skopeo login ghcr.io
    bash /content/src/tooling/colab/publish-image.sh KEY PASSPHRASE-FILE

`publish-image.sh` checks that the key belongs to the image and that no part is missing, signs, sends, and compares
what arrived. The private key never goes into a repository. Whoever loses it can never again publish an update that
installed computers accept.
