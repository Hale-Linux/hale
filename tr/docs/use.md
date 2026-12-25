# Hale'yi kullanmak

*[English](../../docs/use.md) · [Genel bakış](../README.md)*

## Giriş ekranı

![Giriş ekranı](../../pictures/login-screen.webp)

Parolanı yaz, Enter'a bas. Caps Lock açıksa alanın altında yazar; klavye düzeni sol altta durur. Bu ekran art arda üç kez açılamazsa
yerine daha sade bir ekran gelir, yani kimse dışarıda kalmaz.

## Çizgi

Her şey ekranın altındaki tek bir çizginin üzerinde durur: saat, komut alanı ve açık uygulamaların, ses ve ağ gibi küçük
simgeler, en sağda da Akış.

Alanın başındaki halka durumu gösterir:

| Halka | Sözü | |
|---|---|---|
| ince ve kapalı | Hazır | süren bir iş yok |
| kalın bir parça dönüyor | Çalışıyor | Memo bir iş yapıyor |
| açık | Onayını bekliyor | sana bir şey soruluyor |
| kırık | Olmadı | nedenini görmek için aç |

Hale'nin gece ve gündüz olmak üzere iki görünümü var; günün saatine göre kendisi değişir. Geri kalan her şeyi de değiştirebilirsin:
[Hale'yi kendine göre yapmak](design.md).

## Komut alanı

**Meta** tuşuna bas (üzerinde Windows işareti olan tuş) ya da boş masaüstünde doğrudan yazmaya başla.

![Komut alanında arama](../../pictures/field-search.webp)

* Adın bir parçasını yaz: uygulamalar, klasörler, dosyalar ve ayarlar çıkar. Enter işaretli olanı açar.
* Bir cümle yaz: "bluetooth kulaklığım bağlanmıyor, yeniden başlatır mısın". *Memo'dan iste* deyince iş olur.
* Hiçbir şey yazmazsan sabitlediğin uygulamalar, bütün uygulamalar, ayarlar ve kilitleme, uyutma, yeniden başlatma, kapatma
  karşına gelir.

| Tuşlar | |
|---|---|
| Meta, Alt+Boşluk ya da Alt+F2 | komut alanı |
| Meta+M | yan panel |
| Meta+A | Akış |
| Meta+C | takvim |
| Meta+Alt+P | çizginin üzerinde Tab ya da oklarla gezinmek |
| Ctrl+Alt+Shift+Esc | onay ekranı |

Yeni uygulamalar *Keşfet*'ten gelir. İstersen Memo'ya söyle: "VLC kur". Hale ile gelenler: [küçük uygulamalar](apps.md).

Cevap geldikten sonraki iki dakika içinde yazdığın soru aynı sohbette sürer, sonrası yeni sohbet açar. Eskisine dönmek için sözüne
**devam** ile başla: "devam, bir de sesini kıs".

## Yan panel: uzun uzun konuşmak

**Meta+M** ekranın solunda Memo ile konuştuğun bir panel açar. Açık pencerelerin kullanılabilir kalır, **Esc** paneli kapatır.

* Sohbetlerin listede durur, birinden diğerine tıklayarak geçersin. Burada iki dakika kuralı yoktur.
* Resim yapıştırabilir ya da sürükleyebilirsin.
* En altta kiminle konuştuğun yazar. Tıklayınca Claude ya da Codex gibi başka bir yardımcı seçebilir, istersen onu ana yardımcın
  yaparsın. Memo arkada bağlı kalır. Bir sohbet yardımcısını değiştirmez, yeni sohbet açılır. Ayrıntısı:
  [Memo ve diğer yardımcılar](memo.md).

## Akış: neler oldu?

Akış; senin, Memo'nun ve sistemin yaptıklarını gösterir, en yenisi en üsttedir. Geri alınabilen işin yanında *Geri al*, olmayan işin
yanında *Yeniden dene* yazar. Geri alınamıyorsa bunu da söyler. Daha uzun ve ayrıntılı liste Hale Merkezi'nin *Geçmiş*
sayfasında.

## Onay ekranı

Memo ya da başka bir program sistemi değiştirmek isterse burada sormak zorundadır.

![Memo onayını bekliyor, alan hangi tuşlara basacağını gösteriyor](../../pictures/memo-waiting.webp)

1. **Ctrl+Alt+Shift+Esc**'e bas ya da *Ekranı aç*'ı seç.
2. Ekran bronz rengini alır. Artık masaüstünün dışındasın: programlar bu ekranı göremez, senin yerine tuşa basamaz.
3. Neyin değişeceğini, sonucunu, kimin istediğini ve geri alınıp alınamayacağını oku.
4. İzin vermek için **Enter'ı iki saniye basılı tut**. **Esc** vazgeçer, hiçbir şey değişmez.

![Onay ekranı parolayı da istiyor](../../pictures/approval-password.webp)

Geri alınamayan ya da bilgisayarı savunmasız bırakacak işlerde parolanı da yazarsın. Ekran kilitlendikten sonraki ilk onay da
parolanı ister.

Bilmekte yarar var:

* Bu dört tuş seni her zaman gerçek ekrana götürür. Sen basmadan bronz bir ekran çıkarsa bas ve gör.
* Hale'nin tanımadığı program, kendine ne ad verirse versin *tanınmayan program* olarak gösterilir.
* Gerekçeyi isteyen program yazar; doğru olduğunu kanıtlamaz.
* Bir istek beş dakika bekler. "Hayır" dediğin iş bir dakika boyunca yeniden sorulmaz.

(Parolalı resimde *Kim istedi* satırı eski hâliyle duruyor. Artık "Memo'nun verdiği gerekçe" yazıyor.)

## Başka bir şey parolanı sorarsa

Daha fazla yetki isteyen programlar, örneğin senin başlattığın bir kurucu, masaüstünde bir pencere açar. Kimin ne için istediği orada
yazar. **Esc** vazgeçer.

![Parola penceresi Caps Lock'un açık olduğunu söylüyor](../../pictures/password-window.webp)

## Hale Merkezi

Komut alanına "Hale" yaz.

![Hale Merkezi, durum sayfası](../../pictures/hale-merkezi.webp)

| Sayfa | |
|---|---|
| Durum | her şey yolunda mı; sürüm, boş yer, bellek, güvenlik duvarı |
| Güncellemeler | çalışan, sıradaki ve önceki sürüm |
| Görünüm | hazır tasarımlar, gece ve gündüz, son değişiklikler, varsayılana dönüş |
| Memo | Memo'nun ne kadar serbest olduğu; tek anahtarla sisteme erişimini hemen kesersin |
| Geçmiş | yapılan her şey |
| Yardım | bir sorun için rapor hazırlar; önce sen okursun, hiçbir yere gönderilmez |

Ses, ağ, ekran ve benzerleri *Sistem Ayarları*'nda.

## Önceki sürüme dönmek

Son güncellemeden önceki sürüm bilgisayarda kalır. Ona dönmenin iki yolu var:

* **Masaüstünden:** Hale Merkezi, *Güncellemeler*, önceki sürümün yanında *Bu sürüme dön*. Onayla, yeniden başlat.
* **Hale açılmıyorsa:** bilgisayarı açtıktan sonraki ilk saniyede **Esc** ya da **F8**'e bas, *Önceki sürüm*'ü seç. Son açılış giriş
  ekranına ulaşamadıysa menü kendiliğinden gelir. Bu seçim tek açılış içindir: bilgisayar bir daha başlayınca yeni sürüm yine açılır. Hale
  Merkezi bunu söyler; orada *Bu sürümde kal* dersen eski sürüm kalıcı olur.

Sistemin programları eski sürümüne döner. Dosyaların, uygulamaların, parolan ve ayarların kalır. Döndüğün sürüm kendiliğinden geri gelmez,
ondan sonraki gelir. Hiç güncellenmemiş bir bilgisayarda önceki sürüm yoktur.

## Terminalde

Gerekmez, ama elinin altında. `hale help` şunları yazar:

    status               durumu gösterir
    ask …                Memo’ya sorar, iş verir
    flow [N]             son yapılanları gösterir
    undo [N]             bir işi geri alır, yazmazsan sonuncusunu
    mode […]             Memo’nun yetkisi: locked, hybrid, autonomous
    lock                 Memo’yu hemen kilitler, süren işleri durdurur
    update               sistemin yeni sürümünü indirir
    rollback             sistemin önceki sürümüne döner
    log [N] [--json]     yapılanların ayrıntılı kaydı
