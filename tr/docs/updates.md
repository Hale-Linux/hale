# Güncellemeler ve imza

*[English](../../docs/updates.md) · [Genel bakış](../README.md)*

## Güncelleme nasıl işler?

Hale tek bir imajdır; konteyner imajlarına benzer, ama bilgisayar doğrudan ondan açılır (Fedora üzerinde bootc). Güncelleme bir yığın paket
değildir: bilgisayar sonraki imajı indirir, çalışanın yanına koyar ve yeniden başlayınca onunla açılır. Çalışan sistem değişmez.

* Hale, açılıştan birkaç dakika sonra ve ardından saatte bir yeni sürüm arar.
* Ücreti kullanıma göre yazılmayan bir internet varsa ve pil azalmamışsa yeni sürüm kendiliğinden iner. Öyle değilse Hale Merkezi yeni
  sürüm olduğunu söyler, oradan indirebilirsin. Yalnızca değişen katmanlar iner.
* Hazır olunca Hale Merkezi'nden bir bildirim gelir; içindeki düğme bilgisayarı yeniden başlatır. Ne zaman basacağına sen karar verirsin.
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

## Ne değişirse gelir?

Hale'nin her şeyi: programları, masaüstü, renkler, ayarlar, duvar kâğıtları, Memo ve yeni eklenen bir uygulama. Bunların her birinin imajda kendi
katmanı var. Yalnızca bir ayar değiştiyse yalnızca o küçük katman iner, sistemin geri kalanı yeniden inmez. Yeni sürümlerin notları
[image](https://github.com/Hale-Linux/image/releases) deposunda durur.

Evindeki dosyalara ve kendi değiştirdiğin ayarlara dokunulmaz.

## Yeni bir sürüm

Hale üzerinde çalışanlar için: **etiket atmak sürüm çıkarmaktır.** Hale'nin herhangi bir deposunda ya da Memo'da `v1.2.3` gibi bir etiket
gönder, kurulu her Hale onu alır.

    git tag -a v1.2.3 -m "Yenilikler" && git push origin v1.2.3

1. `image` deposundaki [Clock](https://github.com/Hale-Linux/image/actions/workflows/clock.yml) iş akışı on dakikada bir yeni etiket var mı diye bakar ve
   [Release](https://github.com/Hale-Linux/image/actions/workflows/release.yml) iş akışını başlatır.
2. O da imajı en yeni etiketlerden derler ve dener. Sanal makinede hem yeni Hale açılmalı hem de yayındaki Hale onu güncelleme olarak alıp yeniden
   açılmalıdır. Ardından bir insanın yapacağı gibi kullanılır: eski bir kurulum ortamı onu kurar, kurulu bir Hale de onu hem Hale
   Merkezi'nden hem kendiliğinden alır.
3. Ancak hepsi yolunda giderse yayımlanır: imzalı, sıradaki numarayla ve notlarıyla. Bütün bunlar bir saatten biraz kısa sürer.
4. Bilgisayarlar onu yaklaşık bir saat içinde kendiliğinden bulup indirir, *Güncelleme ara* denirse hemen. Sonraki açılışta o çalışır.

Etiketsiz commit kimseye ulaşmaz. Bir şey ters giderse bir kez daha denenir; yine olmazsa hiçbir şey yayımlanmaz, nedeni `image` deposuna kayıt olarak
düşer. Bir hafta boyunca hiç etiket atılmazsa Hale yine de derlenir, çünkü Fedora o arada bir şeyler düzeltmiştir. Yeni kurulum ortamı gerekmez: var olan,
en yeni sürümü kurar.

## İmza

İmaj `ghcr.io/hale-linux/hale:45` adresindedir ve Hale'nin anahtarıyla imzalıdır.

* Açık anahtar [image](https://github.com/Hale-Linux/image) deposunda `signing/hale.pub` olarak durur ve imajın içindedir. `ghcr.io/hale-linux`
  adresinden gelen her şey bu imzayı taşımalıdır, taşımayan reddedilir.
* 24 Aralık 2026'dan önce derlenmiş bir Hale bu kuralı bilmez, ilk güncellemesini imzaya bakmadan alır. Kural onunla birlikte gelir.
* Denemede imzasız imaj da yabancı bir anahtarla imzalanmış olan da reddedildi.

Gizli anahtar hiçbir depoya konmaz; GitHub'ın şifreli saklama yerinde ve sahibinin bilgisayarında durur. Onu kaybeden, kurulu bilgisayarların kabul
edeceği bir güncellemeyi bir daha yayımlayamaz.
