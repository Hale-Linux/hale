# Memo ve diğer yardımcılar

*[English](../../docs/memo.md) · [Genel bakış](../README.md)*

Memo, Hale'nin yardımcısı. Kendi başına bir projedir (AGPL-3.0-or-later);
[memo-package](https://github.com/Hale-Linux/memo-package) onu bir dizi yamayla Hale için derler. Kullanmak zorunda değilsin: Memo
kapalıyken uygulamalar, dosyalar ve ayarlar her zamanki gibi çalışır.

## Neler yapabilir?

Memo senin haklarınla çalışır, root olarak değil; daha fazlasını da edinemez, içinden `sudo` çalışmaz. Root gerektiren bir işi
`haled` hizmetinden ister. Bu hizmet belli bir iş listesini bilir. Listede "şu komutu root olarak çalıştır" diye bir iş yoktur.

Memo'nun ne kadar serbest olacağını Hale Merkezi'ndeki *Memo* sayfasında sen seçersin:

| | Kilitli | **Onayınla** (varsayılan) | Serbest |
|---|---|---|---|
| Bakmak: hizmetlerin durumu, kayıtlar, sürümler | yapar | yapar | yapar |
| Uygulamalar, ses, ekran, görünüm, güç | sorar | yapar | yapar |
| Hizmetler, güvenlik duvarı, sistem güncellemesi | yapamaz | sorar: Enter'ı basılı tut | yapar |
| Geri alınamayan ya da korunan işler | yapamaz | sorar: parola | sorar: parola |

* Daha sıkı bir düzey hemen geçerli olur. Daha serbesti için onay ekranı parolanı ister.
* *Memo'nun sisteme erişimi* anahtarı onu kilitler, süren işleri durdurur, bekleyen istekleri geri çeker. Terminalde: `hale lock`.
* Bazı hizmetler hangi düzeyde olursan ol korunur. Memo'yu denetleyenler hiç durdurulamaz; güvenlik duvarını kapatmak parolanı
  ister.
* Sistemde değişikliğe yalnızca bilgisayarın yöneticileri izin verebilir. Kurulumda oluşturulan kişi yöneticidir.

Senin adına komut çalıştırmak ya da bir dosyanı değiştirmek gibi root gerektirmeyen adımları Memo oturumun içinde sorar; yanıtı
masaüstünde verirsin.

## Onay nasıl işler?

1. Memo, `haled`'e ne istediğini söyler: örneğin Bluetooth hizmetini yeniden başlatmak.
2. `haled` isteği kurallarla karşılaştırır, neyin değişeceğini ve geri alınıp alınamayacağını çıkarır, bekler.
3. **Ctrl+Alt+Shift+Esc** ile onay ekranını açarsın. Bu ekran masaüstünün dışında çizilir.
4. Enter'ı basılı tutar ya da parolanı yazarsın. `haled` arada bir şey değişmiş mi diye bir kez daha bakar; değiştiyse yeniden sorar.
5. Sonuç *Akış*'a yazılır; mümkünse yanında *Geri al* olur.

Bir isteğin içinde "kullanıcı zaten onayladı" yazması hiçbir şey ifade etmez: onayı yalnızca o ekran verebilir. Bunun neye karşı
koruduğu, neye karşı korumadığı: [Güvenlik](../SECURITY.md).

## Yazdıkların nereye gider?

| Seçim | Yazdıklarını kim görür? |
|---|---|
| Ücretsiz | aracı hizmet Kilo ve ücretsiz modelleri sunanlar; saklayabilir ve kullanabilirler |
| Kendi anahtarım | anahtarını kullandığın sağlayıcı |
| Bu bilgisayarda | hiçbir yapay zekâ sağlayıcısı. Memo internette arama yaparsa arama sözcükleri yine dışarı gider |
| Sonra karar ver | hiç kimse; Memo kapalıdır |

Memo, yazdıklarınla birlikte hakkında öğrendiklerinden o işle ilgili olanları da gönderir. Sağlık, para gibi konular için kendi anahtarını ya da
bu bilgisayarda çalışan bir modeli seç. Hale ile gelen Memo kullanım verisi göndermez.

Bu bilgisayarda çalışan model bellek ister. Sunulanların en küçüğü 8 GB bellek ister, 3,7 GB iner. İlk soruyla yüklenir, çeyrek saat
kullanılmazsa bellekten çıkar.

## Yan panelde Claude ve Codex

Yan panelin (Super+M) altında kimin yanıtladığı yazar. Ada tıklayınca Memo, Claude ve Codex listelenir. Henüz kurulu olmayanı aynı yerden,
yapımcısının adresinden kurar, kendi hesabınla giriş yaparsın.

* Başkasını seçince yeni bir sohbet başlar. Memo ile olan sohbetin Memo'da kalır, başka bir şirkete verilmez.
* Ana yardımcı olarak seçtiğin, alanda ve yeni sohbetlerde yanıt verir. Onu buradan ya da Hale Merkezi'nden değiştirebilirsin.
* Kim yanıtlarsa yanıtlasın, Memo arkada MCP ile bağlı kalır: hafıza, takvim, internette arama ve bu bilgisayarda yapılabilenler aynı
  kurallarla ve aynı onay ekranıyla çalışır. Hafıza ortaktır; başka bir yardımcı da Memo'nun hakkında öğrendiklerini okuyabilir.
* Claude'a yazdıkların Anthropic'e, Codex'e yazdıkların OpenAI'a gider.
* Panelden sorduğunda kapalı bir alanda çalışırlar: dosyalarını ya da sistemi kendi başlarına değiştiremez, bunu ancak Memo üzerinden isterler.

## Diğer yardımcılar: Claude Code, OpenCode ve benzerleri

Başka bir yardımcıyı tercih eden onu kullanabilir. **Hiçbiri kurulu gelmez.** Memo kendi becerilerini onlara MCP ile, yani bu tür
araçların ortak diliyle açar: internette arama, takvim, hafıza, beceriler ve Memo'nun bu bilgisayarda yapabildikleri.

* Kurulumun Memo sayfasında seçebilirsin. Seçilenler ilk girişten sonra, yapımcılarının kendi adresinden iner.
* Sonradan kurduğun bir yardımcı da yaklaşık bir dakika içinde Memo'ya kendiliğinden bağlanır. Bağlantıyı sen kaldırırsan yeniden kurulmaz.
  Elle bağlamak için: `memo mcp install claude-code` (ya da `codex`, `opencode`, `gemini`, `cursor`, `vscode`, `zed` …).
* *Memo'yu kendi yardımcımla kullanacağım* kurulumda ayrı bir seçenektir: Memo'nun kendisi soru yanıtlamaz, ne model ne giriş ister; yapabildiği
  her şey seçtiğin yardımcının elinde olur.

Böyle bir yardımcı Hale'nin parçası değil, senin kurduğun bir programdır. Senin haklarınla çalışır ve Memo'dan farklı olarak daha fazlasını
edinmekten vazgeçmiş değildir: parolanı yazarsan `sudo` kullanabilir. Bekçi onu izlemez. `haled`'den istedikleri aynı kurallara uyar ve
aynı onay ekranına gelir; orada Hale'nin tanımadığı bir program olarak görünebilir.

## Nasıl güncellenir?

Memo'nun kendi güncellemeleri var. Yeni bir Memo için ne yeni bir sistem ne de yeni bir kurulum ortamı gerekir.

* En yeni Memo, Hale kurulurken iner; sonra da günde bir kez yenisi var mı diye bakılır. İnen sürüm, bilgisayarın bir sonraki açılışında kullanılır.
* İmajdaki Memo yedektir: internet yoksa ya da yeni sürüm açılmazsa o çalışır.
* Yalnızca Memo'nun kendi anahtarıyla imzalanmış sürümler kabul edilir. **Bu anahtar henüz yok, yayımlanmış bir şey de yok**; şimdilik herkes
  imajdaki Memo'yu kullanır. Yol, tek kullanımlık bir anahtar ve kendi sunucumuzla denendi.

Sohbetlerin, hafızan ve ayarların `~/.memo` klasöründedir, her durumda kalır. Bkz. [Güncellemeler ve imza](updates.md).
