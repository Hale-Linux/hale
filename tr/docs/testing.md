# Testler

*[English](../../docs/testing.md) · [Genel bakış](../README.md)*

## Neler var?

| Düzey | Nerede | Nasıl |
|---|---|---|
| Tek tek parçalar | her depo | `make check`: biçim, denetim, testler; root istemez |
| Görünüş | `ui`, `installer`, `center`, `theme`, `desktop` | sayfalar Türkçe ve İngilizce, birkaç boyutta çizilir; saklanan resimlerle karşılaştırılır ya da gözle bakılır |
| Gerçek çekirdekte hizmetler | `ui`, `guard`, `boot`, `installer` | QEMU'da küçük makineler: onay, giriş, iki ekran, açılış menüsü, saldırı denemeleri |
| İmaj | `image/tests/image.sh` | paketlenmeden önce 30'dan fazla denetim |
| Kurulum ortamı | `iso/tests/iso.sh` | her yolla açılıyor mu, eksiği var mı, küçük mü |
| Baştan sona kurulum | `tooling/vm/test-install.sh` | kurulum ortamından kurulu sisteme |
| Kurulu sistem | `tooling/vm/check-system.sh` | içeriden: hizmetler, SELinux, güvenlik duvarı, haklar |

GitHub'da kendiliğinden çalışan testler henüz yok; hepsi elle başlatılıyor.

## Elle denemek

KVM'i olan bir Linux bilgisayar, GTK penceresiyle QEMU, OVMF ve Go gerekir. Büyük kurulum ortamını `~/.cache/hale/iso/hale-full.iso` olarak koy, sonra `tooling`
deposunda:

    bash vm/try.sh             # yeni bir sanal diske kurar ya da kurulu olanı açar
    bash vm/try.sh --new       # kurulu diski atar, baştan başlar
    bash vm/try.sh --bios      # UEFI'si olmayan eski bir bilgisayar gibi
    build/hale-vm -n try stop

Makine boş belleğin yarısını alır (3 ile 8 GB arası), diski 40 GB'a kadar büyür.

`hale-vm` betiklerden de kullanılır; bilgisayarın başındaki biri gibi davranır:

    build/hale-vm -n try key ctrl+alt+shift+esc
    build/hale-vm -n try hold enter 2300
    build/hale-vm -n try shot resim.png

## Baştan sona kurulum

    bash vm/test-install.sh -i ~/.cache/hale/iso/hale-full.iso PLAN.json -offline

`PLAN.json`, sayfaların soracağı şeyleri içerir: [sözleşme, 5. bölüm](https://github.com/Hale-Linux/core/blob/main/CONTRACTS.md#5-installer). Kurulum
bitince makine yalnızca diskten yeniden açılır ve denetimler için açık kalır. `-bios` ve `-secureboot` başka türden bir bilgisayar açar. Windows'luya benzeyen
bir disk için `vm/windows-disk.sh` dosyasına bak.

## Ne denendi, ne denenmedi?

| Sanal makinede denendi | Denenmedi |
|---|---|
| UEFI, BIOS, Secure Boot | gerçek bir bilgisayar, dizüstü ya da ekran kartı |
| büyük ortamdan internetsiz kurulum | gerçek bir USB bellekten açmak |
| şifreli disk | uyku, pil, parmak izi okuyucu, yazıcı |
| yarım kalan açılış ve açılış menüsünden geri dönüş | aynı diskte gerçek bir Windows |
| güncelleme ve imza; deneme sunucusu ve geçici bir anahtarla | asıl adresten güncelleme; o adreste henüz bir şey yok |
| onaylamak, tuşu yeterince basılı tutmamak, vazgeçmek | dışarıdan birinin güvenlik incelemesi |

Hale'yi gerçek bir bilgisayarda denersen anlatacakların çok değerli: Hale Merkezi'ndeki *Yardım* gerekeni toplar. Bkz. [Katkı](../CONTRIBUTING.md).
