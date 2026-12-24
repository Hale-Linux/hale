# Güncellemeler ve imza

*[English](../../docs/updates.md) · [Genel bakış](../README.md)*

## Güncelleme nasıl işler?

Hale tek bir imajdır; konteyner imajlarına benzer, ama bilgisayar doğrudan ondan açılır (Fedora üzerinde bootc). Güncelleme bir yığın paket
değildir: bilgisayar sonraki imajı indirir, çalışanın yanına koyar ve yeniden başlayınca onunla açılır. Çalışan sistem değişmez.

* Hale, açılıştan 15 dakika sonra ve ardından 6 saatte bir yeni sürüm arar.
* Ücreti kullanıma göre yazılmayan bir internet varsa ve pil azalmamışsa yeni sürüm kendiliğinden iner. Yalnızca değişen katmanlar
  indirilir.
* Hazır olunca bir kez haber verilir. Ne zaman yeniden başlatacağına sen karar verirsin.
* Önceki sürüm durur. Dönmek için: [Hale'yi kullanmak](use.md#önceki-sürüme-dönmek).
* Çalışandan eski bir sürüm hiçbir zaman kendiliğinden kurulmaz.

Elle bakmak için: Hale Merkezi, *Güncellemeler*, *Güncelleme ara*. Kendiliğinden inmesini istemeyen bir yönetici
`/etc/hale/policy.json` dosyasına şunu yazar:

```json
{ "updates": "off" }
```

Bunun için henüz bir düğme yok.

Ne nereden gelir?

| | nereden |
|---|---|
| sistem, masaüstü, Hale'nin programları, Memo | imajla |
| uygulamalar | Flathub'dan, *Keşfet* ile |

*Planlanan, şu anda yapılıyor:* Memo'nun kendi anahtarıyla imzalanan, kendi güncellemeleri olacak; imajdaki Memo o zaman yalnızca yedek olacak. Bunların hiçbiri
henüz yayımlanmadı. Ayrıntısı: [Memo ve diğer yardımcılar](memo.md#nasıl-güncellenir).

## Bugün

**İmaj yayımlanmadı.** Kurulu bir Hale onu `ghcr.io/hale-linux/hale:45` adresinde arar, ama orada henüz bir şey yok. Bu yüzden güncelleme
aramak şimdilik sonuç vermez. Denemelerde bu adresin yerini kendi sunucumuz tutar.

## İmza

Tasarlandı, hazırlandı, geçici bir anahtarla denendi, ama **henüz devrede değil**: gerçek anahtar daha oluşturulmadı.

* Açık anahtar [image](https://github.com/Hale-Linux/image) deposunda `signing/hale.pub` olarak duracak. Dosya oraya konunca derleme, imaja
  bir kural ekler: `ghcr.io/hale-linux` adresinden gelen her şey bu imzayı taşımalıdır, taşımayan reddedilir.
* Dosya yokken böyle bir imaj **imzasız da kabul edilir**. Hale bu yüzden anahtar olmadan yayımlanmamalı.
* Denemede imzasız imaj da yabancı bir anahtarla imzalanmış olan da reddedildi, doğru imzalı olan kabul edildi.

Yayımlayacak kişi için:

    skopeo generate-sigstore-key --output-prefix hale      # bir kez; hale.pub ve hale.private
    skopeo login ghcr.io
    bash /content/src/tooling/colab/publish-image.sh ANAHTAR PAROLA-DOSYASI

`publish-image.sh` anahtarın bu imaja ait olduğunu ve hiçbir parçanın eksik olmadığını denetler, imzalar, gönderir ve karşıya ulaşanı karşılaştırır.
Gizli anahtar hiçbir depoya konmaz. Onu kaybeden, kurulu bilgisayarların kabul edeceği bir güncellemeyi bir daha yayımlayamaz.
