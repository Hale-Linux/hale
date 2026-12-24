# Hale

*[English](../README.md)*

Hale, masaüstü ve dizüstü bilgisayarlar için bir Linux. Ne istediğini kendi sözlerinle yazarsın, yardımcın Memo yapar.
Sisteme dokunan bir iş olduğunda ise önce sana sorulur; hem de hiçbir programın senin yerine onay veremeyeceği bir ekranda.

*Hale*, ayın çevresindeki ışık halkasıdır. Logo da duvar kâğıdı da yardımcının durumu da aynı halkadır: her şey yolundaysa
kapalıdır, seni bekleyen bir şey varsa açılır.

![Gündüz masaüstü: soluk bir gökyüzü, ince bronz bir halka, altta tek bir çizgi](../pictures/desktop-day.webp)

## Farkı ne?

* **Her şey tek alandan.** Meta tuşuna bas, yazmaya başla: uygulama, dosya, ayar ya da Memo'ya bir cümle.
* **Önce soran bir yardımcı.** Memo uygulama kurmayı, ses ve ekran ayarını kendi halleder. Hizmetler, güvenlik duvarı ve
  güncelleme için Enter'ı iki saniye basılı tutarsın; geri alınamayan işler için parolanı yazarsın. Ayrıntısı:
  [Memo ve diğer yardımcılar](docs/memo.md).
* **Bütün olarak güncellenen bir sistem.** Yeni sürüm arka planda hazırlanır, yeniden başlatınca devreye girer. Önceki sürüm
  bilgisayarda kalır; dönmek tek adımdır.
* **Terminal şart değil.** İyi bir terminali var (Alacritty ve fish), ama günlük kullanımda hiçbir şey onu gerektirmez.

| | |
|---|---|
| ![Gece görünümünde komut alanı](../pictures/desktop-night-field.webp) Komut alanı, gece görünümü | ![Bronz onay ekranı](../pictures/approval.webp) Onay ekranı |
| ![Kurulumun özet sayfası](../pictures/installer-summary.webp) Kurulumdan önceki son sayfa | ![Hale Merkezi her şeyin yolunda olduğunu söylüyor](../pictures/hale-merkezi.webp) Hale Merkezi |

Resimler bir sanal makineden. Sistem Türkçe ve İngilizce konuşur.

## Şu anki durum

Sürüm **0.2**.

* **Yalnızca sanal makinelerde** denendi. Gerçek bir bilgisayarda çalıştığını bildiren henüz yok.
* Güncellemeler imzalı olarak yayımlanıyor: [Güncellemeler ve imza](docs/updates.md).
* İndirilecek bir kurulum ortamı henüz yok. Denemek isteyen Hale'yi kendisi derler: [Derleme](docs/building.md).

İçinde ihtiyacın olan dosyalar bulunan bir bilgisayara kurma.

## Ne ister?

| | en az | önerilen |
|---|---|---|
| Bellek | 4 GB | 8 GB |
| Disk | 30 GB | uygulamaların ve dosyaların için daha fazlası |
| İşlemci | 64 bit, Intel ya da AMD (x86-64) | |

UEFI ile, Secure Boot açıkken ve eski bilgisayarlarda BIOS ile açılır. Yapay zekâ modelini kendi bilgisayarında çalıştırmak
istersen en az 8 GB bellek gerekir; istemezsen Memo internetteki bir modeli kullanır.

## Belgeler

| | |
|---|---|
| [Kurulum](docs/install.md) | kurulum ortamları, kurulumun sayfaları, Windows'un yanına kurmak, şifreleme |
| [Hale'yi kullanmak](docs/use.md) | komut alanı, yan panel, Akış, onay ekranı, Hale Merkezi, önceki sürüme dönmek |
| [Hale'yi kendine göre yapmak](docs/design.md) | söyleyerek, resim göstererek, hazır tasarımlar, varsayılana dönüş |
| [Küçük uygulamalar](docs/apps.md) | Aktar, Yer Aç, Yedek, İlk Adımlar |
| [Memo ve diğer yardımcılar](docs/memo.md) | neler yapabilirler, kim karar verir, yazdıkların nereye gider |
| [Güncellemeler ve imza](docs/updates.md) | yeni sürüm nasıl gelir, nasıl imzalanacak |
| [Sorular ve sorunlar](docs/faq.md) | kısa yanıtlar |
| [Mimari](docs/architecture.md) | parçalar ve birbirleriyle nasıl konuştukları |
| [Derleme](docs/building.md) | kaynak koddan imaja ve kurulum ortamına |
| [Testler](docs/testing.md) | neyin nasıl denendiği, neyin denenmediği |
| [Güvenlik](SECURITY.md) | nasıl korunduğu, nerede korumadığı, açık bildirmek |
| [Katkı](CONTRIBUTING.md) | burada nasıl çalışıldığı |

## Depolar

Bu depoda yalnızca belgeler var. Kod, konusuna göre ayrı depolarda durur; her depo kendi başına derlenir ve denenir.

| Depo | Ne işe yarar? |
|---|---|
| [image](https://github.com/Hale-Linux/image) | sistemin tarifi: Fedora'nın imaj tabanı ve özenle seçilmiş bir Plasma |
| [core](https://github.com/Hale-Linux/core) | hizmetler: `haled`, `hale-session`, ilk açılış, `hale` komutu; parçalar arasındaki sözleşme de burada |
| [desktop](https://github.com/Hale-Linux/desktop) | gökyüzü, çizgi, komut alanı, Akış, takvim |
| [theme](https://github.com/Hale-Linux/theme) | renkler, pencere çerçeveleri, kilit ve çıkış ekranları, KDE ayarları |
| [brand](https://github.com/Hale-Linux/brand) | görsel kurallar, logo, simgeler, duvar kâğıtları, sesler |
| [ui](https://github.com/Hale-Linux/ui) | Hale'nin kendi ekranlarının çizim takımı; onay ekranı, giriş ekranı, parola penceresi |
| [design](https://github.com/Hale-Linux/design) | kişinin tasarımı: uygular, güncellemelerde korur, geri alır |
| [apps](https://github.com/Hale-Linux/apps) | Aktar, Yer Aç, Yedek, İlk Adımlar |
| [center](https://github.com/Hale-Linux/center) | Hale Merkezi: durum, güncellemeler, Memo'nun yetkisi, geçmiş, rapor |
| [boot](https://github.com/Hale-Linux/boot) | açılış ekranı, disk parolası, açılış menüsü |
| [terminal](https://github.com/Hale-Linux/terminal) | Hale için ayarlanmış Alacritty ve fish |
| [memo-package](https://github.com/Hale-Linux/memo-package) | Memo'yu imaja yerleştirir |
| [guard](https://github.com/Hale-Linux/guard) | yardımcıyı çekirdeğin içinden izler |
| [installer](https://github.com/Hale-Linux/installer) | kurulum programı: işi yapan motor ve ekranlar |
| [iso](https://github.com/Hale-Linux/iso) | kurulum ortamı |
| [tooling](https://github.com/Hale-Linux/tooling) | derleme makinesi, deneme makineleri |

Depoların hepsi herkese açık.

## Lisans

Öneri, son karar henüz verilmedi: kod GPL-3.0-or-later, belgeler CC BY-SA 4.0. Memo ayrı bir projedir ve AGPL-3.0-or-later ile dağıtılır. Ayrıntılar ve tam metinler: [LICENSE.md](LICENSE.md).
