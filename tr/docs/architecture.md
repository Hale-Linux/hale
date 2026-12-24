# Mimari

*[English](../../docs/architecture.md) · [Genel bakış](../README.md)*

Bu sayfa haritadır. Arayüzlerin kesin tanımı tek bir yerde durur: `core` deposundaki
[CONTRACTS.md](https://github.com/Hale-Linux/core/blob/main/CONTRACTS.md) (İngilizce).

## Katmanlar

| Katman | Ne? |
|---|---|
| Taban | `fedora-bootc:45`: çekirdek, systemd, SELinux, bootc; sunucu parçaları çıkarılmış |
| Disk | sistem için Btrfs, `/boot` için ext4, bir EFI bölümü; istenirse LUKS. Sistem çalışırken programları değiştirilemez |
| Masaüstü | Wayland üzerinde KDE Plasma 6.8; parçaları ve görünüşü Hale'ye özgü |
| Hale'nin hizmetleri | `haled`, `hale-session`, `hale-approve`, `hale-guard` |
| Yardımcı | Memo, kişinin kendi hizmeti olarak |
| Uygulamalar | Flathub'dan Flatpak |

Hale'nin kendi programları Go ve Rust ile yazılır. QML, kabuk betikleri ve C, Plasma'nın, derlemenin ve çekirdeğin gerektirdiği yerlerde
kullanılır.

## Düğmeden masaüstüne

1. Bilgisayarın kendi yazılımı, ardından Fedora'nın imzalı shim ve GRUB'ı. Gerekmedikçe menü gösterilmez.
2. Halkalı açılış ekranı (Plymouth); disk parolasını da o sorar.
3. Yalnızca ilk açılışta `hale-firstboot`, kurulumun bıraktığı bilgiyle kişiyi ve ayarları oluşturur.
4. Giriş ekranı `hale-greeter`; onu greetd başlatır. Üst üste çökerse KDE'nin giriş ekranı, o da olmazsa yazılı giriş devreye girer.
5. Plasma; Hale'nin çizgisi, komut alanı ve gökyüzüyle. `hale-session` onunla, Memo da kurulmuşsa 15 saniye sonra başlar.

## Kim kiminle konuşur?

```text
   sen ──► masaüstü ─────► hale-session ──────► Memo            senin haklarınla
              ▲             (oturum yolu)        │
              │                   │              │ türü belli istek, /run/hale/sysd.sock
              │                   ▼              ▼
              │              ┌──────────── haled ───────────┐    root olarak
              │              │ kurallar, kayıt, geri alma   │
   Hale Merkezi ───────────► └──────┬───────────────────────┘
              (sistem yolu)         │ /run/hale/approve.sock, yalnızca root
                                    ▼
   sen ──► klavye ───────► hale-approve                         masaüstünün dışında

   hale-guard (eBPF, çekirdeğin içinde) Memo'yu ve başlattığı her şeyi izler
```

* **`haled`**, türü belli işleri root olarak yapar, başka bir şey yapmaz. Kimin istediğini çekirdekten öğrenir. Her değişiklik ayrı bir systemd
  birimi olarak yürür; hizmetin kendisi sıkıca kısıtlanmıştır. Kaydı o tutar, geri almayı o yapar.
* **`hale-session`** her kişi için bir tanedir ve masaüstünün konuştuğu tek yerdir: durum, istekler, Akış.
* **`hale-approve`** ekranı ve klavyeleri kendi terminalinde doğrudan devralır, Plasma olmadan çizer.
* **`hale-guard`** bütün bunların arkasındaki ikinci hattır. Varsayılan olarak yalnızca gördüğünü yazar.
* **`hale-center`** gösterir ve ister; kendi başına hiçbir şeyi değiştirmez.
* **`hale-auth`**, masaüstü programları, `sudo -A` ve `ssh` için parola penceresidir; KDE'ninkinin yerini alır.

Her parça, öbürleri yokken de ayakta kalacak biçimde yazılır: Memo olmadan alan yine uygulama açar, `haled` olmadan masaüstü yine çalışır.

## Parçalar nasıl birleşir?

Her depo bir *parça*dır: `make install DESTDIR=…` dosyalarını bir klasör ağacına koyar. `image` içindeki tarif, bütün parçaların ağaçlarını
`image/parts.txt` sırasıyla Fedora paketlerinin üzerine ekler ve hangi hizmetlerin başlayacağına karar verir. Her parça ayrı bir katman olur;
böylece küçük bir değişiklik küçük bir güncelleme demektir. Bkz. [Derleme](building.md).

Görünüşün de tek kaynağı var: her rengi, boyutu ve süreyi `brand/tokens.json` tutar, öbür depolar kopyasını kullanır.

## Kurulum

Kurulum ortamı, masaüstü olmayan küçük bir canlı sistemdir. Sayfaları `hale-installer` çizer, işi `hale-install` yapar; aralarında JSON konuşurlar ve
motor sayfalar olmadan da kullanılabilir. Büyük ortam imajı da taşır ve onu `127.0.0.1` üzerinden sunar; böylece iki ortam da aynı yoldan
kurar.

İnternet varsa motor önce imaj deposuna sorar ve en yeni imajı kurar; ortam eski olsa da böyledir. Büyük ortamın taşıdığı imaj
yedektir. Böylece Memo, uygulamalar ve ayarlar her zaman kurulan sistem kadar yenidir. Giriş yapabilmek için ortamda Memo'nun
küçük bir parçası bulunur. Bkz. [Memo ve diğer yardımcılar](memo.md#nasıl-güncellenir).
