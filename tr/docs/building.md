# Derleme

*[English](../../docs/building.md) · [Genel bakış](../README.md)*

Dört adım var: makineyi hazırla, parçaları derle, imajı oluştur, kurulum ortamını oluştur. Betiklerin hepsi
[tooling](https://github.com/Hale-Linux/tooling) deposunun `colab` klasöründe.

## Makine

**Root olduğun bir Ubuntu 24.04 makinesi** gerekir; örneğin bir Google Colab oturumu. Podman ya da ayrıcalıklı konteyner gerekmez. Betikler `/content`
altında sabit yollar kullanır ve paket kurar; kendi bilgisayarında çalıştırma.

Açma ve derleme bellekte yapılır. Bizim makinede 8 çekirdek ve 50 GB bellek var; daha azıyla denenmedi. Colab, oturum bitince makineyi siler: gerekeni indir,
işin bitince oturumu kapat.

| Yol | |
|---|---|
| `/content/src/AD` | depolar |
| `/content/parts/AD` | her parçanın kurduğu dosyalar |
| `/content/ram` | açılmış sistem ağaçları, bellekte |
| `/content/out` | sonuçlar |
| `/content/jobs` | kayıtlar |

## 1. Hazırlık

Makinenin terminalinde, root olarak:

    mkdir -p /content/src && cd /content/src
    for name in tooling image iso brand core desktop ui theme boot terminal center guard memo-package installer; do
        git clone https://github.com/Hale-Linux/$name
    done
    bash tooling/colab/setup.sh          # skopeo, proot, xorriso …
    bash tooling/colab/toolchains.sh     # Go, Rust, clang, Flutter

Depolar şimdilik özel olduğu için git'e onları okuyabilen bir hesap gerekir. `center` ve `installer` derlenirken Cargo da `ui` deposunu GitHub'dan alır;
git'in girişini kullanması için `CARGO_NET_GIT_FETCH_WITH_CLI=true` ayarla. Başkalarıyla paylaştığın bir makinede erişim anahtarı bırakma.

## 2. Parçalar

    bash tooling/colab/parts.sh brand core desktop ui theme boot terminal center guard memo-package

Hepsi yan yana derlenir. `memo-package`, Memo'yu indirir ve yamalarını uygular; en uzun o sürer. Her parçanın kaydı `/content/jobs/part-AD.log`
dosyasındadır.

## 3. İmaj

    bash tooling/colab/build-image.sh

`fedora-bootc:45` tabanını indirir, paketleri kurar ve kaldırır, parçaları `image/parts.txt` sırasıyla ekler, initramfs'i oluşturur, `image/tests/image.sh` ile
bootc'nin kendi denetimlerini çalıştırır ve paketler. Sonuç `/content/out/oci` içinde, `hale` etiketli bir OCI klasörüdür. Paketler saklanır; yalnızca listeleri
ya da taban değişince yeniden kurulur.

* `build-image.sh brand core …` diye yalnızca bazı parçaları yazarsan denemelik, eksik bir imaj çıkar.
* `build-image.sh --no-pack` paketlemeden durur; bitmiş ağaç `/content/ram/image` içindedir.

## 4. Kurulum ortamı

    bash tooling/colab/parts.sh boot installer tooling
    bash tooling/colab/build-iso.sh --full boot installer tooling
    bash iso/tests/iso.sh /content/out/hale.iso
    bash iso/tests/iso.sh /content/out/hale-full.iso

`hale.iso` sistemi kurulum sırasında indirir. `hale-full.iso` 3. adımdaki imajı taşır, internet istemez. `--full` yazmazsan yalnızca küçüğü oluşur. Sonrası:
[Kurulum](install.md) ya da [Testler](testing.md#elle-denemek).

## Tek bir parça

Her parçada aynı üç hedef var:

    make build                             # build/ içine derler
    make check                             # biçim, denetim, testler; root istemez
    make install DESTDIR=/bir/klasor       # dosyaları kopyalar, hiçbir şey başlatmaz

| Parça | Ne ister? |
|---|---|
| `brand`, `core`, `boot`, `terminal`, `tooling` | Go 1.27 |
| `desktop`, `theme` | Go 1.27; denetimler için Qt araçları ve Plasma modülleri de |
| `ui`, `center`, `installer` | Rust 1.90; `ui` için libinput, libudev, libxkbcommon ve PAM başlık dosyaları da |
| `guard` | Go ve clang |
| `memo-package` | Go, bir C derleyicisi, GTK 3 ve Flutter |

`image` ve `iso` depolarında Makefile yok; onları yukarıdaki betikler kullanır. Fazlası her deponun README dosyasında.

## Podman ile

`image/Containerfile`, podman olan bir makine için aynı adımları içerir. Önce bütün parçaların ağaçları `image/parts/` içine konur. Biz yukarıdaki betiklerle
derliyoruz.

## Yayımlamak

Henüz yapılmadı. Nasıl olacağı: [Güncellemeler ve imza](updates.md#imza).
