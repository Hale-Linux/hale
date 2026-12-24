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

Memo'nun ayrıca kendi anahtarıyla imzalanan kendi güncellemeleri var; imajdaki Memo yedektir. O yoldan henüz bir şey yayımlanmadı, yeni Memo şimdilik imajla gelir. Ayrıntısı:
[Memo ve diğer yardımcılar](memo.md#nasıl-güncellenir).

## Ne değişirse gelir?

Hale'nin her şeyi: programları, masaüstü, renkler, ayarlar, duvar kâğıtları, Memo ve yeni eklenen bir uygulama. Bunların her birinin imajda kendi
katmanı var. Yalnızca bir ayar değiştiyse yalnızca o küçük katman iner, sistemin geri kalanı yeniden inmez. Yeni sürümlerin notları
[image](https://github.com/Hale-Linux/image/releases) deposunda durur.

Evindeki dosyalara ve kendi değiştirdiğin ayarlara dokunulmaz.

## İmza

İmaj `ghcr.io/hale-linux/hale:45` adresindedir ve Hale'nin anahtarıyla imzalıdır.

* Açık anahtar [image](https://github.com/Hale-Linux/image) deposunda `signing/hale.pub` olarak durur ve imajın içindedir. `ghcr.io/hale-linux`
  adresinden gelen her şey bu imzayı taşımalıdır, taşımayan reddedilir.
* 24 Aralık 2026'dan önce derlenmiş bir Hale bu kuralı bilmez, ilk güncellemesini imzaya bakmadan alır. Kural onunla birlikte gelir.
* Denemede imzasız imaj da yabancı bir anahtarla imzalanmış olan da reddedildi.

Yayımlayacak kişi için, imaj derlendikten sonra:

    bash tooling/colab/release-image.sh İMAJ-KLASÖRÜ 0.3 NOTLAR.md

Betik imajı GitHub'a verir. Oradaki iş akışı anahtarın bu imaja ait olduğunu ve önemli parçaların eksik olmadığını denetler, imzalar,
gönderir ve karşıya ulaşanı karşılaştırır. Sonuna `test` yazılırsa imaj ayrı bir ada gider ve kimseye ulaşmaz.

Gizli anahtar hiçbir depoya konmaz; GitHub'ın şifreli saklama yerinde ve sahibinin bilgisayarında durur. Onu kaybeden, kurulu bilgisayarların kabul
edeceği bir güncellemeyi bir daha yayımlayamaz.
