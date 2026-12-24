# Kurulum

*[English](../../docs/install.md) · [Genel bakış](../README.md)*

Hale 0.1 şimdiye kadar yalnızca sanal makinelere kuruldu. Gerçek bir bilgisayarda ilk deneyen sen olursun; diski silinse
üzülmeyeceğin birini seç.

## İki kurulum ortamı

| | küçük, `hale.iso` | büyük, `hale-full.iso` |
|---|---|---|
| Boyut | yaklaşık 0,4 GB | yaklaşık 2 GB |
| Sistem | kurulurken iner, yaklaşık 1,5 GB | ortamın içinde |
| İnternet | gerekir | gerekmez; uygulamalar ilk bağlantıda gelir |
| Bugün çalışıyor mu? | yalnızca kendi imaj sunucunla, çünkü imaj **henüz yayımlanmadı** | evet |

Henüz indirilecek bir şey yok, ikisini de [derleyerek](building.md) elde edersin. Şimdilik büyüğünü kullan.

## USB belleğe yazmak

Bellekteki her şey silinir. Linux'ta:

    sha256sum -c hale-full.iso.sha256
    lsblk -o NAME,SIZE,MODEL                      # bellek hangisi?
    sudo dd if=hale-full.iso of=/dev/sdX bs=4M status=progress conv=fsync

`/dev/sdX` belleğin tamamıdır, `/dev/sdX1` gibi bir bölümü değil. Derleme, `.sha256` dosyasına derleme makinesindeki yolu
yazar; denetim dosyayı bulamazsa sayıyı gözle karşılaştır.

Kurulum ortamı USB bellek, CD, UEFI, Secure Boot ve BIOS için hazırlanır; ortamı denetleyen test hepsine tek tek bakar. Sanal
makinedeki denemelerde ise CD olarak açılıyor. Gerçek bir USB bellekle henüz denenmedi.

Sanal makinede denemek için: [Testler](testing.md#elle-denemek).

## Sayfalar

Her sayfada tek soru var. Enter ilerletir, Esc geri götürür, Tab sayfanın içinde gezdirir, F2 koyu ve açık görünüm arasında geçirir. **Son sayfaya kadar diske hiçbir
şey yazılmaz.**

1. **Dil ve klavye.** Tuşları deneyebileceğin bir alan ve saat dilimi de burada.
   ![Dil ve klavye](../../pictures/installer-language.webp)
   ![Aynı sayfa açık görünümde](../../pictures/installer-language-light.webp)
   *İnternet* sayfası yalnızca bağlantı yoksa çıkar: Wi-Fi, kablo ya da USB ile bağlanan bir telefon.
2. **Disk.** Her diskte ne olduğunu ve ona ne olacağını görürsün.
   ![Disk sayfası](../../pictures/installer-disk.webp)
3. **Şifreleme**, aşağıda anlatılıyor.
4. **Sen**: adın, kullanıcı adın, parolan, bilgisayarın adı. İstersen açılışta parola sorulmaz; önemli işlerde yine sorulur.
5. **Uygulamalar**, Flathub'dan. Firefox işaretli gelir. Hepsini sonradan da kurabilir, kaldırabilirsin.
6. **Memo**, aşağıda anlatılıyor.
7. **Özet.** Enter'ı iki saniye basılı tut, kurulum başlasın.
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

Ne kadarı denendi: Windows'lu bir disk gibi bölünmüş, NTFS bölümü ve Windows'un açılış programı yerine geçen bir program bulunan
disklerle. Gerçek bir Windows'la denenmedi. Önce yedek al.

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
Gerçek bir hesapla sonuna kadar giriş henüz denenmedi.

Yayımlandığında en yeni Memo da kurulum sırasında iner. İnternet yoksa imajdaki kullanılır.

Seçimini istediğin zaman Memo'dan değiştirebilirsin. Devamı: [Memo ve diğer yardımcılar](memo.md).

## Kurulumdan sonra

Kurulum ortamını çıkar, bilgisayarı yeniden başlat. İlk açılışta hesabın oluşturulur, bu yüzden biraz daha uzun sürer. Kurulamayan
uygulamalar internet gelince tamamlanır. Sırada: [Hale'yi kullanmak](use.md).
