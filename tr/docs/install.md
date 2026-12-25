# Kurulum

*[English](../../docs/install.md) · [Genel bakış](../README.md)*

Hale beta aşamasında. Başlamadan önce dosyalarını yedekle.

## İndirmek

ISO [sitede](https://hale-linux.github.io/tr/#get), yaklaşık 2 GB. Sistemin tamamı içinde olduğu için internetsiz de kurabilirsin;
yalnızca uygulamalar ilk bağlantıyı bekler.

Eskimez: internet varsa en yeni Hale'yi, en yeni Memo, uygulamalar ve ayarlarla kurar.

Dosyanın sağlam indiğini görmek için sayısını sitedeki *SHA-256* sayısıyla karşılaştır:

| | |
|---|---|
| Windows, PowerShell'de | `Get-FileHash hale-*.iso` |
| Linux, terminalde | `sha256sum hale-*.iso` |

## USB belleğe yazmak

Bellekteki her şey silinir. ISO'yu belleğe kopyalamak yetmez, yazdırmak gerekir.

**Windows'ta** [Rufus](https://rufus.ie/tr/) ya da [Fedora Media Writer](https://fedoraproject.org/workstation/download) kullan. ISO'yu ve belleği
seç. Rufus nasıl yazacağını sorarsa *DD Yansısı modunda yazdır* seçeneğini işaretle.

**Linux'ta** da Fedora Media Writer olur, ya da terminal:

    lsblk -o NAME,SIZE,MODEL                      # bellek hangisi?
    sudo dd if=hale-SÜRÜM.iso of=/dev/sdX bs=4M status=progress conv=fsync

`/dev/sdX` belleğin tamamıdır, `/dev/sdX1` gibi bir bölümü değil.

**Ondan başlatmak:** bellek takılıyken bilgisayarı yeniden başlat. Eski sistemin açılırsa belleği bilgisayarın açılış menüsünden seç. Menünün
tuşu çoğu bilgisayarda F12, F11, F9 ya da Esc'tir, açar açmaz basılır. Secure Boot açık kalabilir.

Sanal makinede denemek için: [Testler](testing.md#elle-denemek). Sistemi kurarken indiren 0,4 GB'lık küçük bir ISO da var; o,
[Hale'yi kendin derlediğinde](building.md) çıkar.

## Sayfalar

Her sayfada tek soru var. Enter ilerletir, Esc geri götürür, Tab sayfanın içinde gezdirir, F2 koyu ve açık görünüm arasında geçirir. **Son sayfaya kadar diske hiçbir
şey yazılmaz.**

1. **Dil ve klavye.** Tuşları deneyebileceğin bir alan ve saat dilimi de burada.
   ![Dil ve klavye](../../pictures/installer-language.webp)
   ![Aynı sayfa açık görünümde](../../pictures/installer-language-light.webp)
2. **Görünüm**: karanlık, aydınlık ya da günün saatine göre.
   *İnternet* sayfası yalnızca bağlantı yoksa çıkar: Wi-Fi, kablo ya da USB ile bağlanan bir telefon.
3. **Disk.** Her diskte ne olduğunu ve ona ne olacağını görürsün. Bilgisayarda tek ve boş bir disk varsa sorulacak bir şey yoktur, sayfa
   çıkmaz; özet sayfası diski yazar, oradan değiştirebilirsin.
   ![Disk sayfası](../../pictures/installer-disk.webp)
4. **Şifreleme**, aşağıda anlatılıyor. Bu sayfa taşınabilir bilgisayarlarda çıkar; öbürlerinde seçim diskin yanındadır.
5. **Sen**: adın, kullanıcı adın, parolan, bilgisayarın adı. İstersen açılışta parola sorulmaz; önemli işlerde yine sorulur.
6. **Resmin**, giriş ekranı için.
7. **Uygulamalar**, Flathub'dan. Firefox işaretli gelir. Hepsini sonradan da kurabilir, kaldırabilirsin.
8. **Memo**, aşağıda anlatılıyor.
9. **Özet.** Enter'ı iki saniye basılı tut, kurulum başlasın.
   ![Özet](../../pictures/installer-summary.webp)

Kurulum tamamlanmazsa yeniden deneyebilirsin, cevapların durur. Kaydı bir USB belleğe yazdırabilirsin.

## Tüm disk ya da Windows'un yanı

**Tüm diski kullanmak** üzerindeki her şeyi siler. Disk en az 30 GB olmalı.

**Yanına kurmak** yalnızca hiçbir bölüme ait olmayan boş yeri kullanır. Öbür bölümler küçültülmez, değiştirilmez. Şunlar
gerekir:

* UEFI ile açılan bir bilgisayar ve bölümleri GPT düzeninde bir disk;
* en az 30 GB boş yer. Windows'ta *Disk Yönetimi* bir bölümü küçültebilir.

Windows, Hale'nin açılış menüsünde görünür. BitLocker ile şifreliyse menüye eklenmez, çünkü o yoldan açılınca kurtarma
anahtarını sorar; o zaman Windows'u bilgisayarın kendi açılış menüsünden başlat. Bir şeyi değiştirmeden önce bu anahtar elinin
altında olsun.

Önce Windows'u ve dosyalarını yedekle.

## Şifreleme

Yanında taşıdığın bir bilgisayar için iyi bir seçimdir. Disk parolası her açılışta, sistem daha başlamadan sorulur. Bu yüzden en az
8 karakter olmalı; ı, ş, ğ gibi harfler kullanılamaz. **Parolayı unutan dosyalarını kaybeder**, arka kapı yok.

## Memo sayfası

![Memo sayfası](../../pictures/installer-memo.webp)

| Seçim | Anlamı |
|---|---|
| Ücretsiz | hesap gerekmez; yazdıkların internetteki ücretsiz modellere gider, onları sunanlar bunları saklayabilir |
| Kendi anahtarım | Google Gemini, OpenRouter, Groq, OpenAI, Anthropic Claude ya da xAI Grok; koşulları onlar belirler |
| Aboneliğimle | ChatGPT ya da Claude. ChatGPT'ye kurulum sırasında telefonunla girersin: sayfa bir QR kod, bir adres ve bir kod gösterir. İstersen sonraya bırakırsın |
| Bu bilgisayarda | model ilk girişten sonra iner ve burada çalışır; en az 8 GB bellek ister |
| Memo'yu kendi yardımcımla kullanacağım | asistan olarak Memo yerine Claude Code, OpenCode ya da Codex; Memo'nun yapabildiği her şeyle |
| Sonra karar ver | Memo kapalı kalır, hiçbir yere bir şey göndermez |

Claude aboneliğiyle giriş ilk oturumdan sonra yapılır, çünkü Anthropic aboneliğe yalnızca kendi programı Claude Code'da izin veriyor. ChatGPT'ye giriş
OpenAI'ın değil, Memo'yla gelen bağımsız bir programın üzerinden yapılır; şirketler aboneliklerinin böyle kullanılmasını kısıtlayabilir.

En yeni Memo, en yeni sistemle birlikte gelir. İnternet yoksa kurulum ortamındaki kullanılır.

Seçimini istediğin zaman Memo'dan değiştirebilirsin. Devamı: [Memo ve diğer yardımcılar](memo.md).

## Kurulumdan sonra

Kurulum ortamını çıkar, bilgisayarı yeniden başlat. İlk açılışta hesabın oluşturulur, bu yüzden biraz daha uzun sürer. Kurulamayan
uygulamalar internet gelince tamamlanır. Sırada: [Hale'yi kullanmak](use.md).
