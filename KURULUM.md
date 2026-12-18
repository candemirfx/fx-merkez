# Fx Merkez 1.3.3: kurulum ve ilk gün

Fx Merkez, gün içi işlem yapan trader'ın masasıdır: işlem günlüğü, gün başı analizi, haberler, ekonomik takvim ve yapay zekâ tek pencerede. Emir göndermez, hesap hareketi yapmaz, yatırım tavsiyesi vermez. Hesap, bulut ve abonelik yoktur; bütün veriler senin bilgisayarında kalır.

## 1. Gerekenler

- Windows 10 ya da 11, 64 bit.
- İnternet: haberler ve takvim için.
- İsteğe bağlı: MetaTrader 5. İşlemlerin günlüğe kendiliğinden düşmesi için. Yoksa işlemleri elle girersin.
- İsteğe bağlı: bir yapay zekâ aracı (Claude Code, Codex, Antigravity ya da Gemini), kurulu ve kendi hesabınla giriş yapılmış. Yoksa uygulamanın geri kalanı çalışır; yalnız AI sohbet, haber özeti ve skill çevirisi çalışmaz.

## 2. Kurulum

Kurulum programı yoktur, klasör kopyalanır.

1. [Son sürüm sayfasından](https://github.com/candemirfx/fx-merkez/releases/latest) `Fx-Merkez-1.3.3.zip` dosyasını indir (158 MB).
2. Zip dosyasına sağ tıkla, "Tümünü ayıkla"yı seç. Zip'in içinden çalıştırma.
3. Çıkan `Fx Merkez` klasörünü kalıcı bir yere taşı. Önerilen yer: `C:\Users\<kullanıcı adın>\AppData\Local\Programs\Fx Merkez`. Dosya Gezgini adres çubuğuna `%LOCALAPPDATA%\Programs` yazıp Enter'a basınca oraya gidersin.
4. Masaüstü'ne ya da Masaüstü'ndeki bir klasöre koyma: uygulama Masaüstü klasörlerini Alanlar'da ve aramada gösterir, program dosyaları oraya karışır.
5. Klasörün içindeki `Fx Merkez.exe` dosyasına çift tıkla.
6. Windows "Bilgisayarınızı korudu" derse "Ek bilgi"ye, sonra "Yine de çalıştır"a bas. Paket imzasız olduğu için bu uyarı ilk açılışta çıkabilir.
7. İlk açılışta uygulama Başlat menüsüne kendi kısayolunu yazar. Sonraki açılışlarda Başlat menüsünde "Fx Merkez" diye ara. Görev çubuğuna sabitlemek için: açıkken simgesine sağ tık, "Görev çubuğuna sabitle".

Windows bildirimleri bu kısayol sayesinde görünür. Klasörü sonradan taşırsan uygulamayı bir kez yeni yerinden aç, kısayol kendiliğinden düzelir.

## 3. İlk açılış

1. **Kurulum sihirbazı** (6 kısa adım): adın, görünüm, bölümler, çalışma alanları, haber dili. "Şimdilik geç" dersen varsayılanlarla açılır.
2. **Tanıtım turu** (28 adım): bölümleri ve içlerindeki önemli yerleri tek tek gösterir. Ok tuşlarıyla ilerle, Esc ile çık. Yeniden açmak: **Ayarlar › Bölümler › Tanıtım turu**.
3. Ayrıntılı kılavuz: [KULLANIM.md](KULLANIM.md). Aynı dosya uygulamanın klasöründe de durur: `Fx Merkez\resources\app\KULLANIM.md`.

## 4. Yapay zekâ aracı (isteğe bağlı)

1. Araçlardan birini kur ve bir kez kendi hesabınla giriş yap.
2. Fx Merkez'de **Ayarlar › Yapay zekâ**'yı aç. Kurulu araçlar kendiliğinden bulunur. İstediğinin satırında "Seç"e bas; bulunamadıysa "Yol seç" ile programı göster; "Giriş yapılmamış" yazıyorsa "Giriş yap"a bas.
3. Yapay zekâya para tutarı ve hesap bilgisi gönderilmez. R, yüzde, fiyat ve lot gider.

Not: Codex, Antigravity ve Gemini bu sürümde gerçek programla denenmedi, yalnız benzetimle sınandı. Sorun görürsen Claude Code'a geç.

## 5. MetaTrader 5 bağlantısı (isteğe bağlı, bir kez)

Köprü yalnız okur; emir gönderemez. Algo Trading'in açık olması gerekmez. Hesap numarası ve bakiye dosyaya yazılmaz.

1. Fx Merkez'de **İşlemler**'i aç, üst çubukta "MT5'e bağlan"a bas.
2. "Terminalleri bul"a bas. MT5 terminallerin listelenir.
3. Kullandığın her terminalin yanında "Köprüyü kur"a bas.
4. MetaTrader 5'te:
   - Ctrl+N ile Navigatör'ü aç, "Hizmetler"i bul.
   - Hizmetler'e sağ tık › Yenile. Çıkan "FxMerkezKopru"ya sağ tık › Servis Ekle.
   - Açılan pencerede Tamam. Hizmet çalışmıyorsa sağ tık › Başlat.
5. Fx Merkez'deki pencerede "Bağlandı" yazınca bitti.

Pencereyi kapatınca da izlesin istersen aynı pencerede "Pencere kapalıyken de izle ve uyar"ı aç: uygulama tepside çalışır, Windows açılışında gizli başlar. Tümüyle çıkmak için: **Ayarlar › Genel › Merkez'den çık**.

## 6. İlk gün kontrol listesi

- [ ] Sihirbazı bitir, tanıtım turunu sonuna kadar izle.
- [ ] Ayarlar › Yapay zekâ: aracın bulundu mu, giriş yapılmış mı bak.
- [ ] İşlemler › MT5'e bağlan: köprüyü kur, "Bağlandı" yazısını gör.
- [ ] Sabah Analiz'de ilk pariteni yaz ve "Analizi bitir ve kilitle"ye bas.
- [ ] İlk işleminde 90 saniye sonra düşen satırı MT5'le karşılaştır: giriş saati, yön, lot, risk yüzdesi, stop, hedef.
- [ ] Ekranın ortasında çıkan küçük pencereden konfirmasyonları ve görseli ekle.
- [ ] Akşam gün özetini yaz. Saat 18.00'den sonra yazana dek 20 ile 45 dakika arasında rastgele aralıklarla hatırlatılır.

## 7. Uyarılar hakkında

- Analizini yazmadığın ya da kilitlemediğin paritede işleme girersen ve stopu zarar yönüne genişletirsen ekranın önüne uyarı penceresi çıkar. Metinler bilerek iğneleyicidir; davranışı hedefler, kişiyi değil.
- Uyarılar yalnız uygulama çalışırken (pencere açık ya da tepside) çıkar. Fx Merkez tümüyle kapalıyken izleme ve uyarı yoktur.
- Açıp kapatmak ve denemek: **Ayarlar › MetaTrader ve uyarılar**.

## 8. Veriler, yedek, güncelleme, kaldırma

- **Verilerin yeri:** `%APPDATA%\Fx Merkez` (Ayarlar › Veri › Klasörü aç).
- **Yedek:** uygulamayı kapat, bu klasörü bütünüyle kopyala. Yalnız ayarlar için: Ayarlar › Veri › Ayarları dışa aktar.
- **Güncelleme:** uygulamadan çık (Ayarlar › Genel › Merkez'den çık), eski `Fx Merkez` program klasörünü sil, yenisini aynı yere koy. Verilerin `%APPDATA%` altında olduğu için kalır. MT5 köprüsü güncellendiyse İşlemler › MT5 penceresi bunu söyler.
- **Kaldırma:** uygulamadan çık, program klasörünü ve Başlat menüsündeki kısayolu sil. Verileri de silmek istersen `%APPDATA%\Fx Merkez` klasörünü sil. MT5 köprüsünü kaldırmak için önce İşlemler › MT5 penceresindeki "Köprüyü kaldır"ı kullan.

## 9. Bu sürümde bilinen sınırlar

- MT5 köprüsü gerçek hesaplı terminalde henüz denenmedi. İlk işlemlerinde günlüğe düşen satırı MT5'le karşılaştır.
- Uyarı pencereleri örnek grafik üstünde sınandı; tam ekran MT5 üstündeki görünümüne bir kez "Dene" düğmesiyle bak.
- Codex, Antigravity ve Gemini gerçek programla denenmedi.
- AI sohbetin grafik ekran görüntüsü TradingView'e giriş yapılmış hesapla denenmedi.

## 10. Sık sorulanlar

- **İşlem gelmiyor.** Üst çubukta "MT5 bekleniyor" yazıyorsa MT5 açık mı ve FxMerkezKopru hizmeti çalışıyor mu bak (Navigatör › Hizmetler). "MT5 kapalı" yazıyorsa bağlantı anahtarını aç.
- **AI sohbet yanıt vermiyor.** Ayarlar › Yapay zekâ'da aracın bulunduğuna ve giriş yapıldığına bak.
- **Uygulama kapanmıyor.** "Pencere kapalıyken de izle" açıksa pencere kapanınca tepside çalışır. Tümüyle çıkmak için Ayarlar › Genel › Merkez'den çık.
