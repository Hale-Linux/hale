# Derleme

*[English](../../docs/building.md) · [Genel bakış](../README.md)*

Dört adım var: makineyi hazırla, parçaları derle, imajı oluştur, kurulum ortamını oluştur. Betiklerin hepsi
[tooling](https://github.com/Hale-Linux/tooling) deposunun `colab` klasöründe.

## Makine

**Root olduğun bir Ubuntu 24.04 makinesi** gerekir; örneğin bir Google Colab oturumu. Podman ya da ayrıcalıklı konteyner gerekmez. Betikler `/content`
altında sabit yollar kullanır ve paket kurar; kendi bilgisayarında çalıştırma.

Açma ve derleme bellekte yapılır. Bizim makinede 8 çekirdek ve 50 GB bellek var. Daha azı varsa diskteki bir klasörü `/content/ram` yoluna bağla:
[sürüm hattı](updates.md#yeni-bir-sürüm) GitHub'ın 4 çekirdekli, 16 GB'lık makinelerinde böyle derler, yarım saatten biraz uzun sürer. Colab, oturum bitince
makineyi siler: gerekeni indir, işin bitince oturumu kapat.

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
    for name in tooling image iso brand core desktop ui theme boot terminal center guard memo-package design apps installer; do
        git clone https://github.com/Hale-Linux/$name
    done
    bash tooling/colab/setup.sh          # skopeo, proot, xorriso …
    bash tooling/colab/toolchains.sh     # Go, Rust, clang, Flutter

`center`, `apps` ve `installer` derlenirken Cargo `ui` deposunu GitHub'dan alır.

## 2. Parçalar

    bash tooling/colab/parts.sh brand core desktop ui theme boot terminal center guard memo-package design apps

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

    bash tooling/colab/parts.sh brand boot installer tooling memo-package
    bash tooling/colab/build-iso.sh --full
    bash iso/tests/iso.sh /content/out/hale.iso
    bash iso/tests/iso.sh /content/out/hale-full.iso

`hale.iso` sistemi kurulum sırasında indirir. `hale-full.iso` 3. adımdaki imajı taşır, internet istemez. `--full` yazmazsan yalnızca küçüğü oluşur.
İmaj için `parts.sh` ile zaten derlediğin parçaları yeniden derlemen gerekmez. Sonrası: [Kurulum](install.md) ya da [Testler](testing.md#elle-denemek).

Yeni bir kurulum ortamı nadiren gerekir: internet varsa hepsi en yeni Hale'yi kurar. Kurulum programının kendisi değiştiğinde ya da içindeki imaj
internetsiz kurulmayacak kadar eskidiğinde yenisinin zamanı gelmiştir.

## Tek bir parça

Her parçada aynı üç hedef var:

    make build                             # build/ içine derler
    make check                             # biçim, denetim, testler; root istemez
    make install DESTDIR=/bir/klasor       # dosyaları kopyalar, hiçbir şey başlatmaz

| Parça | Ne ister? |
|---|---|
| `brand`, `core`, `boot`, `terminal`, `design`, `tooling` | Go 1.27 |
| `desktop`, `theme` | Go 1.27; denetimler için Qt araçları ve Plasma modülleri de |
| `ui`, `center`, `apps`, `installer` | Rust 1.90; `ui` için libinput, libudev, libseat, libxkbcommon ve PAM başlık dosyaları da |
| `guard` | Go ve clang |
| `memo-package` | Go, bir C derleyicisi, GTK 3 ve Flutter |

`image` ve `iso` depolarında Makefile yok; onları yukarıdaki betikler kullanır. Fazlası her deponun README dosyasında.

## Podman ile

`image/Containerfile`, podman olan bir makine için aynı adımları içerir. Önce bütün parçaların ağaçları `image/parts/` içine konur. Biz yukarıdaki betiklerle
derliyoruz.

## Yayımlamak

Biten imaj nasıl imzalanır ve kurulu bilgisayarlara nasıl ulaşır: [Güncellemeler ve imza](updates.md#imza).
