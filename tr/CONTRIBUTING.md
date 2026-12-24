# Katkı

*[English](../CONTRIBUTING.md)*

Hale şu anda özel ve geliştiriliyor. Buradaki kurallar erişimi olan herkes için geçerli, sonra da geçerli kalacak.

## Bildirmek

İyi bir bildirim ne yaptığını, ne beklediğini ve ne olduğunu söyler. Hale Merkezi'ndeki *Yardım*, bilgisayarın durumunu tek bir metinde toplar; adlar, seri numaraları ve
adresler çıkarılır. Eklemeden önce oku. Güvenlik açıkları için: [SECURITY.md](SECURITY.md).

## Nereye ait?

[Depoların haritası](README.md#depolar) hangi parçanın ne yaptığını gösterir. Değişiklik parçalar arasındaki bir arayüze dokunuyorsa önce
[CONTRACTS.md](https://github.com/Hale-Linux/core/blob/main/CONTRACTS.md) değişir, sonra kod.

## Kod kuralları

* Kendi programlarımız Go ya da Rust ile yazılır. QML, kabuk ve C yalnızca Plasma, derleme ya da çekirdek gerektiriyorsa.
* `make check` geçer. Bir düzeltme, o olmadan kalan bir testle gelir.
* Görünen her şeye bakılmıştır: Türkçe ve İngilizce, gece ve gündüz, küçük ve büyük ekranda.
* Dosyalar 500 satırın altında kalır. Girdi, girdiği yerde denetlenir. Kodda sır, programda telemetri olmaz.
* Hale hafiftir: 4 GB bellek yetmeli. Sürekli çalışan her şey yerini hak etmeli.
* Hiçbir şey terminali şart koşmaz.

## Commit'ler

İngilizce, emir kipinde, her birinde tek konu: "Keep the menu on the screen while Esc is held". Mesaj hangi dosyalara dokunulduğunu değil, kişi ya da sistem için neyin değiştiğini
söyler.

## Sözler ve görünüş

* Türkçe ve İngilizce ayrı ayrı yazılır, sözcük sözcük çevrilmez. Ne olduğunu söyle. Hata metni neyin olmadığını, nedenini ve ne yapılacağını söyler.
* Ünlem yok, iç parçaların adı yok, şaka yok. Düğme ne yaptığını söyler.
* Renkler, boyutlar ve süreler [brand](https://github.com/Hale-Linux/brand) deposundaki `tokens.json` dosyasından gelir; beş görsel kural oradaki README'dedir.

## Bu belgeler

İngilizceleri kökte ve `docs/` içinde, Türkçeleri aynı dosya adlarıyla `tr/` altında durur. Birini değiştiren öbürünü de değiştirir. Yalnızca bugün doğru olanı yaz, planlananı
belirt.

## Lisans

Katkıların [LICENSE.md](LICENSE.md) içindeki lisanslarla yayımlanır. Hale herkese açılana kadar bunlar bir öneridir.
