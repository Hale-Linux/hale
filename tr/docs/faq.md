# Sorular ve sorunlar

*[English](../../docs/faq.md) · [Genel bakış](../README.md)*

## Sorular

**Hale'yi her gün kullanabilir miyim?** Henüz değil. 0.1 sürümü yalnızca sanal makinelerde çalıştı ve yayımlanmış bir güncelleme yok.

**Nereden indirebilirim?** Şimdilik hiçbir yerden. Kendin [derleyebilirsin](building.md).

**Memo'yu kullanmak zorunda mıyım?** Hayır. Kurulumda *Sonra karar ver*'i seç. Memo kapalı kalır, gerisi çalışır.

**Yerine Claude Code ya da OpenCode kullanabilir miyim?** Evet, başka bir program gibi kurarsın; istersen elle Memo'ya da bağlarsın. Kurulum bunu
ileride kendisi sunacak: [Diğer yardımcılar](memo.md#diğer-yardımcılar-claude-code-opencode-ve-benzerleri).

**Memo ücretli mi?** Ücretsiz seçenek ve bilgisayarında çalışan model için para ödemezsin. Kendi anahtarınla sağlayıcının koşullarına göre ödersin.

**Hale benim hakkımda veri gönderir mi?** Hale'nin kendi programları istatistik göndermez. Memo'nun ne gönderdiği seçimine bağlı:
[Yazdıkların nereye gider?](memo.md#yazdıkların-nereye-gider) Güncelleme aramak ve uygulama kurmak, bunların geldiği sunuculara bağlanır.

**Bu Fedora mı, KDE mi?** İkisi de içinde, ikisine de teşekkür borçluyuz. Ama Hale bu projelerin resmî bir ürünü değil.

**`dnf` ile paket kurabilir miyim?** Alıştığın gibi değil: sistem tek bir imajdır ve bütün olarak değişir. Uygulamalar Flathub'dan gelir. Geliştirme araçları için
distrobox var; kendi paketleri olan ayrı bir ortam açar.

**Windows programları ve oyunlar çalışır mı?** Hale bunun için özel bir şey eklemiyor. Steam ve Heroic kurulumda seçilebilir.

**Hangi diller var?** Hale'nin kendi yazıları Türkçe ve İngilizce.

## Sorunlar

**Kurulum disk göstermiyor.** Bazı dizüstülerde BIOS'taki "RAID" ya da "VMD" ayarı diski gizler; "AHCI" seçince görünür. Bilgisayarda Windows kuruluysa bu
değişiklikten sonra açılmayabilir; önce buna nasıl hazırlanacağını öğren.

**"Yanına kur" çıkmıyor.** Bilgisayar UEFI ile açılmalı, disk GPT düzeninde olmalı ve hiçbir bölüme ait olmayan 30 GB yer bulunmalı.
[Ayrıntısı](install.md#tüm-disk-ya-da-windowsun-yanı)

**Kurulum ortamı açılırken ekran karanlık ya da bozuk.** Menüsünden ikinci satırı seç. Olup biteni gösterir ve en basit görüntüyü kullanır.

**Yeniden başlatınca kurulum yine açılıyor.** Kurulum ortamı hâlâ takılı. Çıkar.

**Parola kabul edilmiyor.** Caps Lock açık mı, ekranda hangi klavye düzeni yazıyor, bak.

**Güncellemeden sonra Hale açılmıyor.** İlk saniyede Esc ya da F8'e bas, *Önceki sürüm*'ü seç. [Ayrıntısı](use.md#önceki-sürüme-dönmek)

**Memo bekliyor ama soru göremiyorum.** Ctrl+Alt+Shift+Esc'e bas. İstek beş dakika sonra düşer; o zaman Memo'dan yeniden iste.

**Memo yanıt vermiyor.** Ücretsiz modellerin internet bağlantısı başına bir sınırı var; daha sonra dene ya da Memo'nun ayarlarından başka bir model seç. Bu
bilgisayarda çalışan model ilk yanıt için zaman ister.

**Memo hemen dursun.** Hale Merkezi, *Memo* sayfası, *Memo'nun sisteme erişimi*'ni kapat. Ya da terminalde `hale lock`.

**Disk parolasını unuttum.** Parola olmadan diski kimse açamaz, biz de açamayız.

**Başka bir şey.** Hale Merkezi'ndeki *Yardım* bir rapor hazırlar. Nasıl ileteceğin: [Katkı](../CONTRIBUTING.md#bildirmek).
