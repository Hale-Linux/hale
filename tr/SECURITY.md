# Güvenlik

*[English](../SECURITY.md)*

Sistemi değiştirebilen bir yardımcı hem yararlı hem tehlikelidir. Başkalarının yazdığı sayfaları, postaları, dosyaları okur; birileri onu kandırabilir. Hale bu
yüzden Memo'nun hep doğru davranacağına güvenmez.

## Nasıl korunur?

1. **Yardımcının root yetkisi yok.** Memo senin haklarınla çalışır ve daha fazlasını edinmekten baştan vazgeçmiştir.
2. **Kabuk yerine kısa bir liste.** Root hizmeti `haled` yalnızca türü belli işleri bilir. Hiçbiri, verilen bir komutu root olarak çalıştırmaz.
3. **Kararı masaüstünün dışında sen verirsin.** Onay ekranı görüntüyü ve klavyeleri kendi üzerine alır. Programlar üzerine çizemez, onu göremez, tuşlarına
   basamaz; bir programın yazabildiği klavye sayılmaz. Ctrl+Alt+Shift+Esc her zaman oraya götürür.
4. **Ne görüyorsan o olur.** Tek ve belli bir isteği onaylarsın. Arada değişirse yeniden sorulur. Hale bir adı ancak kendisi doğruladıysa tanıdık olarak gösterir.
5. **Dönüş yolu var.** Güncellemeden önceki sürüm durur. Birçok işin *Geri al*'ı vardır, yapılan her şey geçmişe yazılır.
6. **İkinci bir hat var.** `hale-guard` Memo'yu çekirdeğin içinden izler: diskler, açılış dosyaları, hesaplar, anahtarlar, kayıtlı parolalar, klavyeler.

Bunların çevresinde: SELinux ve güvenlik duvarı açık, uzaktan giriş kapalı, sistemin programları çalışırken değiştirilemez, Flathub uygulamaları kendi korumalı alanlarında
çalışır.

## Neyi yapmaz?

Bu bölümü de oku.

* **Bekçi bugün yalnızca izliyor.** Varsayılanı `watch`: listesindekileri yazar, hiçbirini engellemez. Engelleyen `enforce` kipi var, ama varsayılan değil.
* **Güncellemeler henüz imzalı değil.** Bkz. [Güncellemeler ve imza](docs/updates.md#imza).
* **Kendi dosyaların Memo'ya açık.** Zaten bunun için var. Ne onay ekranı ne bekçi onların hepsini Memo'dan korur.
* ***Serbest* düzeyinde** Memo, geri alınamayan ve korunan işler dışında sistemi sormadan değiştirir.
* Flathub dışından **kendi kurduğun programlar** senin haklarınla çalışır.
* **Disk şifrelenmemişse** bilgisayarı ele geçiren diski okuyabilir. `/boot` hiçbir zaman şifrelenmez.
* **Hale'yi dışarıdan kimse incelemedi.** Yalnızca sanal makinelerde denendi.

## Desteklenen sürümler

En yenisi. Düzeltmeler bütün sistemin güncellemesiyle gelir.

## Açık bildirmek

Açığı kayıt (issue) olarak yazma, onları herkes okur. Özelden bildir: ilgili parçanın deposunda *Security*, *Report a vulnerability*. Hangi parça
olduğunu bilmiyorsan [hale](https://github.com/Hale-Linux/hale/security/advisories/new) deposunu kullan. Bu açıkla ne yapılabileceğini, hangi sürümde
olduğunu ve nasıl görüleceğini yaz. Parolaları, anahtarları ve başkalarının bilgilerini koyma.

Memo'nun kendi sorunları Memo projesine, Fedora'nın, KDE'nin ya da bir uygulamanınkiler kendi projelerine aittir. Emin değilsen bize yaz.
