# Merkez 1.3.3 — kullanım kılavuzu

## Önce bunu yapın
1. İlk açılışta sihirbazı bitirin (6 kısa adım).
2. Ardından gelen tanıtım turunu izleyin (Esc ile çıkılır).
3. MetaTrader 5 kullanıyorsanız: **İşlemler › MT5'e bağlan** (bkz. "MetaTrader 5 bağlantısı").
4. AI sohbet için bilgisayarınızda desteklenen bir yapay zekâ aracı olsun (bkz. "AI sohbet ve yapay zekâ").
5. Her sabah: **Analiz**'i yazın ve kilitleyin. Her akşam: gün özetini yazın.

## Merkez nedir
- Trader'ın masası: işlem günlüğü, gün başı analizi, istatistik, haberler, takvim ve yapay zekâ tek pencerede.
- Windows'ta çalışır. Hesap, bulut, abonelik yok.
- Verileriniz bu bilgisayarda kalır.
- Merkez emir göndermez, hesap hareketi yapmaz, yatırım tavsiyesi vermez. Yapay zekâ da tavsiye vermez.

## İlk açılış

### Kurulum sihirbazı
1. **Hoş geldiniz:** adınız. Başka bilgisayardan geliyorsanız **Yedekten geri yükle**.
2. **Görünüm:** tema (Koyu, Açık, Gece, Sisteme uy), vurgu rengi, ölçek. Seçince hemen uygulanır.
3. **Bölümler:** hepsi açık gelir. İstemediğinizi kapatın. Kapanan bölümün verisi silinmez.
4. **Çalışma alanları:** Masaüstü klasörleri kendiliğinden gelir. Başka klasör ekleyebilirsiniz. Merkez dosyalarınızı taşımaz, kopyalamaz.
5. **Haber dili:** Türkçe, İngilizce, ikisi de ya da boş. (Haberler kapalıysa bu adım çıkmaz.)
6. **Hazır:** **Başla**'ya basın. Tanıtım turu başlar.

- **Şimdilik geç:** bütün bölümler açık, varsayılan ayarlarla başlar. Tur kendiliğinden açılmaz.
- Sihirbazı yeniden açmak: **Ayarlar › Bölümler › Kurulum sihirbazı** ya da Ctrl+K › "Kurulum sihirbazını aç".

### Tanıtım turu
- 28 adım. Bölümleri ve içlerindeki önemli parçaları tek tek gezer, ilgili yeri vurgular:
  - **Masa:** genel bakış, Bugün kartı, Analiz kartı, günün verileri ve haberler.
  - **İşlemler:** işlem günlüğü, Yeni işlem, MetaTrader 5 bağlantısı (90 saniye kuralı), sebep bekleyen işlemler, kâr alma ve kapanış notları, günlük sınır.
  - **İstatistik:** sonuçlar, Seviye.
  - **Analiz:** parite sekmeleri, yön/plan/görseller, analizi kilitleme ve uyarılar, gün içi analiz, gün özeti hatırlatması, kontrol listesi.
  - **Haberler:** Türkçe özetli haberler, ekonomik takvim.
  - **Notlar, Alanlar, AI sohbet** (yapay zekâ aracı dahil), **Skiller**, sohbet balonu, üst çubuk (saat ve arama), **Ayarlar**.
- Kartta bölüm adı, adım sayacı ("7 / 28") ve ilerleme çizgisi durur.
- **İleri / Geri** ya da ok tuşları. **Esc** ile çıkılır. Tur bitince sekmeler (İstatistik, Haberler, Analiz paritesi) eski hâline döner.
- Kapalı bölümün bütün adımları atlanır.
- Eski 13 adımlı turu görmüş olan kullanıcıya yeni tur kendiliğinden açılmaz; elle başlatılır.
- Yeniden başlatmak: **Ayarlar › Bölümler › Tanıtım turu** ya da Ctrl+K › "Tanıtım turu".
- 1.2.0'dan yükseltenlerde tur bir kez kendiliğinden açılır.

## Bölümler
Kenar çubuğu hep aynı sırada durur. Ctrl+1…9 açık bölümlere sırayla verilir.
Bölüm açıp kapatmak: **Ayarlar › Bölümler**. Masa ve Ayarlar hep açıktır.

### Masa
- Üstte: selam, tarih, MT5 çipi ("MT5 bağlı · 2 hesap", "MT5 bekliyor", "MT5 kapalı"). Çipe tıklayınca İşlemler açılır.
- Tek satır **sabitler** (iğneyle Masaya sabitlediğiniz klasör, dosya, not, sohbet, skill, uygulama).
- Dört kart. Kart başlığına tıklayınca ilgili bölüm açılır:
  - **Bugün:** bugünün ve haftanın R'si, açık işlem, sebep bekleyen işlem, günlük sınır, seviye. Düğme: **Yeni işlem**.
  - **Analiz:** bugünün pariteleri (kilitli / hazır / boş), gün özeti durumu. 18.00'den sonra yazılmamışsa "Gün özeti bekliyor".
  - **Bugünün verileri:** yalnız yüksek etkili veriler, sıradaki öne çıkar.
  - **Son haberler:** son 5 başlık, varsa Türkçe özetiyle.
- Altta **hızlı not**.

### İşlemler
- İşlem günlüğü: listede süz, ara, ayrıntıyı aç.
- **Açık işlemler** bloğu (yalnız açık işlem varken): sembol, yön, giriş saati, lot, risk yüzdesi, stop, hedef. Eksik varsa "Sebep bekliyor".
- Üst çubukta **MT5 düğmesi** (bağlantı penceresi) ve **günlük sınır** çipi.
- **Doldur:** sebebi yazılmamış sıradaki işlemi açar.
- **Dışa aktar** (CSV). **⋯ › İçe aktar** (CSV, MT5 raporu). **⋯ › Günlük sınır**.
- Kenar çubuğundaki rozet: kırmızı "!" sınır doldu, turuncu sebep bekleyen işlem sayısı, altın açık işlem sayısı.
- Ayrıntılar: "İşlem günlüğü ayrıntıları".

### İstatistik
- Üstte iki sekme: **İstatistik** ve **Seviye**.
- İstatistik: kazanma oranı, R, kurulum ve konfirmasyona göre sonuçlar.
- Seviye: mesai disiplini puanı (bkz. "Seviye").

### Analiz
- Eski "Günlük plan". Gün başı analizi, gün içi analiz, gün özeti, gün sonu değerlendirmesi.
- **Genel** ve parite sekmeleri (DXY, EUR, GBP, GOLD, SILVER, NQ, SP).
- Analizi yazınca **Analizi bitir ve kilitle**. Kilitlemeden işleme girerseniz uyarı çıkar.
- "Bugünün verileri" satırına tıklayınca takvimde o veri açılır.

### Haberler
- Üstte iki sekme: **Haberler** ve **Takvim**.
- **Haberler:** son 24 saatin ekonomi ve piyasa haberleri.
  - Her haber Türkçe tek cümle özetiyle durur. Aynı haber başka kaynakta çıkarsa bir kez gösterilir ("+1").
  - Tıklayınca brif: tür ve önem, DXY, 6E1!, 6B1!, GC1!, SI1!, NQ1!, ES1! için olası yön (tahmin, tavsiye değil), rakamlar (açıklanan / beklenti / önceki), öne çıkanlar, izlenecekler.
  - "Kaynağına git" haberi tarayıcınızda açar.
  - **Kaydet** haberi **Kaydedilenler**'de tutar (en çok 500; dolunca yer açmanız istenir, eski kayıt silinmez). Kayıttan çıkarılan haber bildirimdeki **Geri al** ile eski yerine döner.
  - Özet ve çeviri uygulamaya hastır: yazım kılavuzu (`haber-hazirlama`) uygulamayla gelir, değiştirilemez. Özeti seçili yapay zekâ aracı yazar.
  - Araç yoksa ya da durduysa listenin üstünde tek satır uyarı çıkar.
- **Takvim:** haftanın ekonomik verileri. Etki ve para birimine göre süzülür.
  - Yüksek etkili veriden 5 ve 1 dakika önce Windows bildirimi.
  - Üst çubuktaki saat, yüksek etkili veriye 30 dakikadan az kalınca geri sayar. Tıklayınca takvim açılır.

### Notlar
- **Market konu anlatımı** (uygulamayla gelir, değiştirilemez) ve kendi konularınız.
- Metin ve görselle yeni konu, dosya yükleme, düzenleme. Obsidian kasaları isteğe bağlı (Ayarlar › Notlar).

### Alanlar
- Bilgisayardaki klasörleriniz: önizle, düzenle, taşı, kopyala, çöpe at.
- UTF-8 olmayan metin dosyası (eski Windows kodlaması) salt okunur açılır; Not Defteri'nde UTF-8 olarak kaydedince düzenlenebilir. Notlar'da da böyledir.

### AI sohbet
- Uygulamadaki her şeyi bilen yapay zekâ ile konuşma. Ayrıntılar: "AI sohbet ve yapay zekâ".
- **Sohbet balonu:** her bölümde sağ kenarda durur. Ctrl+J ile açılır. Aynı bilgiyle çalışır.

### Skiller
- Yapay zekânın kullandığı beceri dosyaları.
- En üstte **Merkez** (uygulamayla gelir; düzenlenemez, silinemez). Altında bilgisayardakiler: Masaüstü `SKILL`, ek klasörler, `~/.claude/skills`, `~/.agents/skills`, `~/.codex/skills`, eklentiler.
- **Bilgisayara kur / Bilgisayardan kaldır.**
- **Türkçe** sekmesi skill'i seçili yapay zekâ aracıyla Türkçeye çevirir. Dosya değişmez.

### Posta
- Web posta hesaplarınız (Gmail, Outlook…) uygulama içinde.

### Uygulamalar
- Kurulu uygulamalar ve kısayol klasörleriniz.

### Ayarlar
- Genel · Görünüm · Bölümler · Alanlar · Notlar · **Yapay zekâ** · **MetaTrader ve uyarılar** · Uygulamalar · Kısayollar · Veri · Hakkında.

## Arama ve komutlar
- **Ctrl+K:** her şeyde ara — dosya, klasör, not, sohbet, skill, haber, takvim verisi, işlem, uygulama, ayar.
- **Ctrl+K, sonra `>`:** komutlar — tema değiştir, arayüzü büyüt/küçült, kenar çubuğu, yeni işlem, yeni sohbet, tanıtım turu, kurulum sihirbazı…
- Bir öğedeki **iğne** onu Masa'ya sabitler; Masa'daki sabitleri sürükleyerek sıralayın.
- **F1:** bütün kısayollar.

| Kısayol | İş |
|---|---|
| Ctrl+K | Her şeyde ara (`>` komutlar) |
| Ctrl+1…9 | Açık bölümler |
| Ctrl+, | Ayarlar |
| Ctrl+J | Sohbet balonunu aç / kapat |
| Alt+← | Önceki yere dön |
| Ctrl+= / Ctrl+- / Ctrl+0 | Arayüzü büyüt / küçült / sıfırla |
| F11 | Tam ekran |
| Esc | Pencereyi, menüyü ya da aramayı kapat |
| Ctrl+S | Kaydet (düzenleyicilerde) |
| Ctrl+Shift+R | Arayüzü yeniden yükle (kaydedilmemiş değişiklik varsa sorar) |
| F1 | Kısayol yardımı |

## Görünüm
**Ayarlar › Görünüm:** tema, vurgu rengi (Altın, Mavi, Mor, Turkuaz, Gül, Grafit), arayüz ölçeği (%90–%125), kenar çubuğu (simge ve ad / yalnız simge), hareketleri azalt.
Yeşil ve kırmızı kazanç ve kayıp için ayrılmıştır; vurgu rengi olarak sunulmaz.

## MetaTrader 5 bağlantısı
MT5'te açtığınız işlem Merkez'e kendiliğinden düşer. Köprü yalnız okur; emir gönderemez. Algo Trading'in açık olması gerekmez.

### Kurulum (bir kez)
1. **İşlemler**'i açın. Üst çubukta **MT5'e bağlan**'a basın.
2. **Terminalleri bul**. Listede MT5 terminalleriniz çıkar.
3. Kullandığınız her terminalin yanında **Köprüyü kur**.
4. MT5'te üç adım (pencerede de yazar):
   - Ctrl+N ile Navigatör'ü açın, **Hizmetler**'i bulun.
   - Hizmetler'e sağ tık › **Yenile**. Çıkan **FxMerkezKopru**'ya sağ tık › **Servis Ekle**.
   - Açılan pencerede **Tamam**. Hizmet çalışmıyorsa sağ tık › **Başlat**.
5. Pencerede "Bağlandı" yazınca tamam.

### Bağlantı anahtarı
- Pencerenin en üstünde **Bağlantı açık** anahtarı. Köprü kurulup derlenince kendiliğinden açılır.
- Kapalıyken MT5 dosyaları okunmaz, işlem gelmez, uyarı çıkmaz.
- Üst çubuk düğmesi durumu söyler: "MT5 bekleniyor" (açık ama MT5 ya da köprü çalışmıyor), "MT5 kapalı" (anahtar kapalı).
- Aynı anahtar: **Ayarlar › MetaTrader ve uyarılar › MetaTrader bağlantısı**.

### Pencere kapalıyken izleme
- Anahtar: **Pencere kapalıyken de izle ve uyar**. Bağlantıyı elle açınca ya da köprüyü kurunca (daha önce seçilmediyse) kendiliğinden açılır. Merkez köprüyü kendisi bulduysa kapalı kalır; isterseniz açın.
- Açıkken:
  - Merkez penceresini kapatınca uygulama **tepsiye** iner. İzleme ve uyarılar sürer.
  - Windows açılışında Merkez **gizli** başlar (pencere açılmaz, tepside çalışır).
- Kapatınca: izleme yalnız Merkez penceresi açıkken çalışır (Ayarlar › Genel › "Kapatınca tepsiye küçült" açıksa Merkez yine tepside çalışır, izleme ve uyarılar sürer; yalnız Windows açılışında gizli başlamaz). Gizli başlatma kaydı kaldırılır (Ayarlar › Genel › "Bilgisayar açılınca başlat"ı kendiniz açtıysanız o kalır).
- Tamamen çıkmak: **Ayarlar › Genel › Merkez'den çık** (ya da Ctrl+K › "Merkez'den çık"). Aynısı saatin yanındaki Merkez simgesine sağ tık › **Çıkış** ile de olur; simge görünmüyorsa yanındaki oka (gizli simgeler) basın.

### 90 saniye kuralı
- Yeni açılan pozisyon **90 saniye** bekler, sonra günlüğe yazılır.
- 90 saniye dolduğundaki stop ve hedef **ilk stop / ilk hedef** sayılır. Bu sürede stopu oynatmanız güncelleme yazmaz, uyarı çıkarmaz.
- 90 saniye içinde kapanan pozisyon beklemeden kapalı işlem olarak yazılır.
- Satıra düşenler: giriş saati, yön, lot, risk yüzdesi, stop, hedef, giriş fiyatı.

### Küçük bilgi penceresi
Ekranın ortasında küçük bir pencere çıkar. Odağı çalmaz; MT5'te yazdığınız yerde kalırsınız.

| Ne olunca | Başlık | Ne ister |
|---|---|---|
| İşlem günlüğe düştü (90 sn sonra) | "İşlem günlüğe düştü" | İşlemi alma sebebini yaz, konfirmasyonları işaretle → **İşlemi doldur** |
| Kısmi kâr | "Kâr aldın" (zararda: "Kısmi kapattın") | Neden aldığını yaz, görsel ekle |
| Stop girişe çekildi | "Stop girişe çekildi" | Neden çektiğini yaz, görsel ekle |
| Hedefsiz kapanış (stop, BE, erken, kâr alınmış BE / stop) | "İşlem kapandı · tür · R" | Notunu ve görselini ekle |

- Hedefte (TP) kapanışta pencere çıkmaz.
- **Tamam**'a ya da eylem düğmesine basınca o olay için **bir daha çıkmaz**.
- İstenen yapılınca kendiliğinden kapanır: sebep ve konfirmasyon yazılınca, güncellemeye not ya da görsel eklenince, işlem silinince.
- Bir işlem için ekranda en çok bir pencere durur: yeni olayın penceresi eskisinin yerine geçer; işlem kapanınca öncekiler kalkar.
- Basmadan Merkez'i kapatırsanız: yeniden açılışta (olay bir günden yeniyse) bir kez daha gelir. Kapanmış işlemin "günlüğe düştü" penceresi geri gelmez.
- Denemek: İşlemler › MT5 penceresi › Uyarılar › İşlem bilgi penceresi › **Dene**.

## Uyarılar (pop art pencere)
Disiplin uyarısı. Hangi programda olursanız olun ekranın önüne çıkar. Merkez tepsideyken de çıkar.

### Ne zaman çıkar
- **Analizsiz işlem:** işleme girdiğiniz paritenin gün başı analizi
  - hiç yazılmamışsa, ya da
  - yazılmış ama işlemden **önce** "Analizi bitir ve kilitle" ile kilitlenmemişse.
  - 03.00'ten önce açılan işlemde önceki günün analizine bakılır.
  - Pozisyon ilk görüldüğü an çıkar (90 saniye beklemez).
- **Stop genişletme:** stopu geri çektiğinizde.
- **Stop kaldırma:** stopu sildiğinizde.

### Nasıl kapanır
- Stop uyarısında **Kabul ediyorum**, analiz uyarısında **Anladım**.
- İkinci düğme ilgili yere götürür: **İşlemi aç** ya da **Analizi yaz / Analizi aç**.
- Düğmeler ilk 1,5 saniye basılmaz (refleksle kapatılmasın). Uyarı kendiliğinden kapanmaz.

### Nereden açılır, kapanır
- **Ayarlar › MetaTrader ve uyarılar:** "Stop genişletince uyar", "Analizsiz işlemde uyar". Her birinin yanında **Dene**.
- Aynı anahtarlar: İşlemler › MT5 penceresi › Uyarılar.
- Bilgi penceresinin kapatma anahtarı yoktur; Tamam ile o olay için susar.

## Gün özeti hatırlatması
- Saat **18.00–23.59** arası, bugünün gün özeti yazılmamışsa küçük pencere çıkar.
- Aralık **20–45 dakika** arası, rastgele.
- Düğmeler: **Özeti yaz** (Analiz'de bugünü açar) ve **Tamam** (bu hatırlatmayı kapatır; sonraki aralıkta yeniden gelir).
- **Ne yazınca susar:** Analiz'de
  - **Gün sonu değerlendirmesi** en az 20 karakter, ya da
  - o gün analizi ya da işlemi olan **her paritede** **Gün özeti** en az 10 karakter.
- Hafta içi her gün. Hafta sonu yalnız o gün işlem ya da analiz varsa.
- Merkez tepsideyken de çıkar. Analiz bölümü kapalıysa çalışmaz.
- Açıp kapatmak: **Ayarlar › MetaTrader ve uyarılar › Gün özeti hatırlatması** (yanında **Dene**).

## İşlem günlüğü ayrıntıları
- **Günlük sınır:** İşlemler › ⋯ › **Günlük sınır** ya da üst çubuktaki sınır çipi. Kayıp (R ya da para) ve en çok işlem sayısı. Dolunca Masa'da, İşlemler'de ve kenar çubuğunda uyarı çıkar.
- **Konfirmasyonlar:** işlem formunda konfirmasyonlarınızı etiket gibi tıklayıp seçin (ŞİMŞEK, SAAT, FVG…). Her konfirmasyonun açıklama satırı hep açıktır: işaretlediğinize neden var olduğunu, işaretlemediğinize neden olmadığını yazın (örneğin BACAK: "senkron işlem doğal olarak 2"). İşaretsiz satır soluk ve kesik çerçevelidir; işaretlenmeyen notlar ayrı kaydedilir ve ayrıntı panelinde "İşaretlenmeyenlerin notları" başlığı altında, işaretlenenlerden ayrı görünür. Çipe tıklayınca imleç o konfirmasyonun açıklamasına geçer. Sayaç "4 / 9 · %44" yalnız işaretlileri sayar. Seçenekleri **Listeyi düzenle** ile değiştirin. İstatistik'te konfirmasyona ve konfirmasyon sayısına göre sonuç görünür.
- **İşlemi güncelle:** işlemin ayrıntısında **Güncelle** (ya da seçiliyken U, sağ tık): kısmi kâr al, stop girişe, stop taşındı, hedef değişti, pozisyon ekleme, not, işlem sonuçlandı. Her birine açıklama ve görsel (Ctrl+V) eklenir; ayrıntıda zaman çizelgesi olarak görünür. R hep ilk stopa göredir; kısmi kâr alındıysa sonuç ağırlıklı hesaplanır; kısmi kârların toplamı %100'ü geçemez. Silinen güncelleme bildirimdeki **Geri al** ile görselleriyle döner. "İşlem sonuçlandı" silinirse işlem önceki sonucuna döner, yoksa yeniden açılır; MT5'in yazdığı sonuç silinemez, çıkışı boş bırakılamaz, düzenlenir (R, para, çıkış ve kapanış durumu elle değiştirilebilir). Stopu olmayan işlemde R hesaplanamaz: listede para sonucu ya da "R yok" görünür; işlemi düzenleyip stop yazınca hesaplanır. MT5'te stopsuz açılan işlemde zarar tarafına konan ilk stop (önce girişe ya da kâra taşınmış olsa da) işlemin stopu olur.
- **Kendiliğinden dolan işlem (MT5):** giriş saati, yön, lot, risk yüzdesi, giriş, stop ve hedef yazılır; stop ve hedef değişimleri, kısmi kâr ve sonuç da işlenir. Kurulum, konfirmasyon ve **İşlemi alma sebebi** size kalır: doldurana kadar işlem "Sebep bekliyor" yazar, kapansa bile (sebep yazılmış, yalnız konfirmasyon eksikse "Konfirmasyon bekliyor"). Güncellemeye yazılan not bunun yerine geçmez; kaydedince eksik olan söylenir. **Doldur** sıradakini açar. Yeni işlem formunu doldururken aynı işlem MT5'ten gelirse Merkez sorar: yazdıklarınız o işleme eklensin mi.
- **Kapanış durumu:** Stop, BE, TP, Kâr alınarak TP, Kâr alınmış BE, Kâr alınmış stop, Erken kapatma. TP kısmi kâr alınmadan hedefte, Kâr alınarak TP önce kâr alınıp hedefte kapanan işlemdir. MT5 işleminde kendiliğinden seçilir, formdan değiştirilebilir.
- **Gün başı analizi kilidi:** Analiz'de analizin sonunda **Analizi bitir ve kilitle**. Kilitlenen yön, plan ve görseller değişmez (iki dakika içinde Geri al). O paritede işleme girince ve ertesi gün öğlen kendiliğinden kilitlenir; ama işlemden **önce** kilitlemezseniz uyarı çıkar. Gün içinde eklemek istedikleriniz için **Gün içi analiz ekle**: saatli, görselli kayıtlar. Gün özeti ve gün sonu hep açıktır.
- **Parite parite analiz:** Analiz'de Genel'in yanında DXY, EUR, GBP, GOLD, SILVER, NQ, SP sekmeleri. Her paritede yön, plan, gün özeti ve HTF → LTF görselleri (Aylık, Haftalık, Günlük, 12H, 4H, 1H) ile gün sonu görselleri: kutuya tıklayıp Ctrl+V, sürükle-bırak ya da seç. **+** o güne parite ekler; ayar simgesi varsayılan listeyi düzenler.
- **İçe aktarma:** İşlemler › ⋯ › İçe aktar. Merkez CSV'si, başka CSV ya da MetaTrader 5 raporu (Geçmiş › sağ tık › Rapor › HTML). Önce önizleme gelir; sütunlar tanınmazsa eşleme penceresi açılır; aynı işlem iki kez kaydedilmez.
- **Kurulumlar:** işlem formunda Bitiriş, Senkron, FX devam, FX'e sürme çiplerinden birini ya da iç içe olanların hepsini seçin; "2 kurulum · Bitiriş + Senkron" yazar. Seçenekleri **Listeyi düzenle** ile değiştirin. İstatistik'te her kurulum ayrı, birlikte seçilenler **Birlikte kurulumlar** kartında sayılır.

### Seviye (mesai disiplini)
İstatistik › **Seviye** sekmesi mesainizi oyun gibi puanlar. Puan yalnız süreçten gelir; kâr, zarar, R ya da işlem sayısı puan getirmez ve kazanılan puan silinmez.
- **Günlük görevler:** sabah planı (20), parite analizi (20), kontrol listesi (10), veri ve haber takibi (15), belgeli işlem ya da işlem açmadığınız günde sabır (25), gün sonu değerlendirmesi (25), günlük sınır korundu (15). (Lot hesabı görevi Risk hesabıyla birlikte kalktı; daha önce kazanılan puan ve "Hesaplı lot" başarımı yerinde durur.) Plan, parite analizi ve gün sonu aynı gün yapılınca **tam mesai** (+20) olur ve seri sürer.
- **Belgeli işlem:** kurulum, konfirmasyon, stop, lot ve risk yazılı işlem; MT5'ten gelende alma sebebi de yazılmış olmalı. İçe aktarılan ya da ileri tarihli işlem sayılmaz; bir işlem tarihi değişse de bir kez puan getirir.
- **Saatler:** bir günün görevleri önceki gün 12.00'den ertesi gün 12.00'ye kadar sayılır: gece yazılan gün sonu ve akşamdan yazılan plan geçerlidir; geçmiş günler sonradan doldurulamaz. Gün sonu değerlendirmesi o günün 12.00'sinden sonra sayılır (sabah, dünün değerlendirmesi için Seviye'deki **Yaz** dünün planını açar).
- **Sabır ve sınır** gün kapanınca (ertesi gün 12.00'den sonra) bir kez sayılır; o gün sonradan girilen işlem ya da aşılan sınır da hesaba girer, kapandıktan sonra sınırı değiştirmek sonucu değiştirmez. Uygulama birkaç gün açılmasa da kaybolmaz (4 güne kadar).
- **Seri:** tam mesai yapılan hafta içi günler. Hafta sonu ve **Bugün izinliyim** ile işaretlenen gün seriyi bozmaz. Üst üste 5 tam günde bir kalkan kazanılır (en çok 2); eksik bir gün olursa kalkan kendiliğinden harcanır.
- **Haftalık görevler:** dört tam mesai, veri haftası, temiz hafta, dürüst ayna (işleme hata ya da güncelleme), market defteri (Notlar'da adında ya da klasöründe "market" / "piyasa" geçen not; böyle not yoksa herhangi bir not).
- **Seviye ve derece:** E Çırak, D Gözcü (seviye 10), C Analist (20), B Taktisyen (35), A Usta (50), S Bilge (70). Nitelikler puanın hangi alışkanlıktan geldiğini, başarımlar kilometre taşlarını gösterir.
- **Ödüller:** kendi ödülünüzü koyun (ör. "5 günlük seri → sevdiğim kahvecide bir kahve"); koşul sağlanınca **Aldım** deyin. Silme ve Aldım bildirimdeki **Geri al** ile geri alınır.
- **Sistem saati:** saat geri alınınca puan verilmez ve Seviye'de uyarı çıkar. Saat doğruysa (ör. tarih ileri alınıp düzeltildi) **Saat doğru, devam et** ile bugünden devam edilir; kapanmış geçmiş günler yeniden açılmaz.
- Araç çubuğunda her zaman tek **sıradaki adım** yazar (işlem açmak adım sayılmaz). Puan kazanınca kısa bildirim çıkar; yeni seviye Seviye sekmesi açılınca kutlanır. Masa › Bugün kartında seviye rozeti durur; tıklayınca Seviye açılır.

Merkez emir göndermez, hesap hareketi yapmaz, yatırım tavsiyesi vermez.

## Posta ve bildirimler
- Posta bölümünde hesabınıza bir kez kendiniz giriş yapın; sonra kalıcıdır.
- Bildirim izni yalnız posta ve mesajlaşma sitelerine (Gmail, Outlook, WhatsApp, Telegram, Discord) verilir; bildirime tıklayınca o sayfa açılır.
- **Postayı arka planda hazırla** (Ayarlar › Genel): okunmamış sayısı Posta'yı açmadan gelir.

## AI sohbet ve yapay zekâ
Merkez'in yapay zekâ özellikleri (AI sohbet, sohbet balonu, haber özeti, skill çevirisi) **bilgisayarınızda kurulu** bir yapay zekâ aracıyla çalışır. Merkez kendi başına yapay zekâ içermez.

### Desteklenen araçlar
- **Claude Code**
- **Codex** (OpenAI Codex CLI)
- **Antigravity**
- **Gemini** (Gemini CLI)

> **Not:** Codex, Antigravity ve Gemini bu sürümde gerçek programla denenmedi, yalnız benzetimle sınandı. Sorun görürseniz Claude Code'a geçin ya da bildirin.

### Kurulum
1. Araçlardan birini bilgisayarınıza kurun ve bir kez kendi hesabınızla giriş yapın.
2. **Ayarlar › Yapay zekâ**'yı açın. Merkez kurulu araçları kendiliğinden bulur.
   - **Kendiliğinden:** bulunan ilk araç (sıra: Claude Code, Codex, Antigravity, Gemini).
   - Ya da istediğiniz aracın satırında **Seç**.
   - Bulunamadıysa **Yol seç** ile programı gösterin.
   - "Giriş yapılmamış" yazıyorsa **Giriş yap** (girişi siz yaparsınız).
3. Aynı sayfada: model, Claude izin modu, sohbet balonu, haber özeti ve modeli, skill çeviri modeli, ek skill klasörleri.

### AI sohbet
- **Yeni sohbet** tek tıkla açılır. Klasör seçimi yoktur.
- Üstte etkin aracın adı durur; tıklayınca Ayarlar › Yapay zekâ açılır.
- Boş sohbette örnek sorular: "Bu haftayı özetle", "Bugünkü analizime göre açık işlemim tutarlı mı", "En çok hangi konfirmasyonla kazanıyorum"…
- Claude Code'da izin modu seçilir (varsayılan **Sor**: değişiklik ve komutlar için önce sorar). Codex, Antigravity ve Gemini **salt okunur** çalışır.
- Araç yoksa sohbet ekranı desteklenen araçları ve Ayarlar yolunu gösterir.

### Bilgi klasörü: yapay zekâ ne bilir
- AI sohbet ve balon tek bir klasörde çalışır: Merkez'in veri klasöründeki `veri\yz`. Yolu: **Ayarlar › Yapay zekâ › AI sohbetin okuduğu bilgi klasörü**.
- Merkez bu klasöre küçük özet dosyalar yazar ve sohbet sırasında tazeler:
  - `HARITA.md`: uygulamanın haritası ve günün kısa özeti (açık işlemler, sebep bekleyenler, analiz durumu, haftanın R'si, sıradaki veri).
  - İşlemler (ay ay), analizler (gün gün), istatistik, seviye, kurallar ve listeler, son 24 saatin haberleri, bu haftanın takvimi, konu başlıkları.
- Yapay zekâ önce haritayı okur, yalnız gerekeni açar (az okur, hızlı yanıt verir).
- İşlem ve analiz görsellerine ve konu anlatımına da bakabilir.
- **Gitmeyenler:** para tutarı (risk tutarı, kâr/zarar parası, bakiye) ve hesap bilgisi (hesap numarası, terminal kimliği). R, yüzde, fiyat ve lot gider.
- Kendi talimatınızı `TALIMAT.md` dosyasına yazın (ör. "hep 3 cümleyle yanıt ver"). Merkez bu dosyayı ezmez.
- Unutmayın: araç okuduğu dosyaları kendi sunucusuna gönderir. Bu yüzden klasörde para tutarı ve hesap bilgisi yoktur.

### Sohbet balonu
- Her bölümde sağ kenarda durur. **Ctrl+J** ile açılır, sürükleyerek yeri değişir.
- **Bugünkü işlemlerim** ve **Bugünün planı** düğmeleri o günün verisini para tutarı ve hesap numarası olmadan ekler.
- Kapatmak: **Ayarlar › Yapay zekâ › Sohbet balonu**.

### Ekran görüntüsü
- AI sohbette ya da balonda yazın: "altın 15 dakikanın ekran görüntüsünü al", "EURUSD 4 saat, 7 Ekim öğlen". Görüntü 5-10 saniyede sohbete gelir.
- Sembolü, zaman dilimini ve isterseniz geçmiş tarihi siz söylersiniz. Görüntü TradingView'den alınır; MetaTrader ve başka siteler alınamaz.
- Her görüntü aynı ölçüdedir: yaklaşık 110 mum, son mum soldan %70'te, mumlar yüksekliğin %77'sinde. "Yakından" ve "uzaktan" diyebilirsiniz.
- Karttan büyütebilir, kopyalayabilir, klasörde gösterebilirsiniz. Son 300 görüntü saklanır; eskisi Geri Dönüşüm Kutusu'na gider.
- Pariteler ve günlük grafikler girişsiz alınır. ES, NQ gibi vadelilerin gün içi grafiği TradingView girişi ister: karttaki düğmeden ya da **Ayarlar › Yapay zekâ › TradingView girişi** ile kendiniz girin.
- Kendi yerleşiminizin bağlantısını verirseniz çizimlerinizle alınır. Uygulama TradingView'e hiçbir şey kaydetmez, emir veremez.

### Haber özeti ve skill çevirisi
- İkisi de uygulamayla gelir; seçili araçla çalışır.
- Haber kılavuzu (`haber-hazirlama`) Skiller'de **Merkez** başlığı altındadır, değiştirilemez.
- Haber özetini kapatmak: **Ayarlar › Yapay zekâ › Haberlerin Türkçe özeti**.

## Güvenlik ve gizlilik
- **Alım satım terminalleri korunur:** MetaTrader 4/5 kurulumları ve veri klasörleri hiçbir bölümde okunmaz, listelenmez, önizlenmez, çalıştırılmaz; yapay zekâ araçlarına da açılmaz. Uygulamalar listesinde görünürler; yalnız siz tıklarsanız açılırlar. Tek istisna İşlemler › MetaTrader 5 penceresindeki **Terminalleri bul** ve **Köprüyü kur** düğmeleridir: yalnız siz basınca, yalnız köprü dosyası yazılır. Köprü hesap numaranızı ve bakiyenizi yazmaz.
- **Korunan klasörler** (Ayarlar › Veri › Gizlilik): eklediğiniz klasörlerin içi de aynı korumayı alır — aramada çıkmaz, Alanlar'da görünmez. İçinde korunan klasör bulunan bir klasör de silinemez, taşınamaz, kopyalanamaz ve adı değiştirilemez. Ayarları sıfırlamak bu listeyi silmez.
- Şifre ve anahtar dosyalarının (`.env`, `*.pem`, `gizli.json`, kimlik dosyaları) içeriği hiçbir bölümde gösterilmez.
- Silme her zaman Geri Dönüşüm Kutusu'na yapılır ve onay ister.
- Kaydedilmemiş yazı varken pencereyi kapatır ya da arayüzü yeniden yüklerseniz Merkez sorar.
- Klasör ve not içerikleriniz hiçbir dış servise gönderilmez. Yapay zekâya yalnız bilgi klasöründeki özetler (para tutarı ve hesap bilgisi olmadan) ve haber metinleri gider.

## Yedekleme
Veri klasörü: `%APPDATA%\Fx Merkez\`. Açmak: **Ayarlar › Veri › Veri klasörü › Klasörü aç**.
- **Ayarlar yedeği:** Ayarlar › Veri › **Ayarları dışa aktar** (ayarlar ve sabitler, tek JSON). Geri yüklemek: **Ayarları içe aktar** ya da sihirbazdaki **Yedekten geri yükle**.
  - Güvenlik için alınmayanlar: MetaTrader klasörleri (hangi listede olursa olsun), program çalıştıran sabitler, yapay zekâ programlarının yolları, bu bilgisayara özgü iç kayıtlar. Korunan klasörler listesi (MetaTrader konumları dışında) geri yüklenir.
- **İşlemler:** İşlemler › **Dışa aktar** (CSV). Başka bilgisayarda İşlemler › ⋯ › İçe aktar ile geri alınır.
- **Her şey (işlemler, analizler, görseller, seviye):** Merkez'i kapatın (tepsideyse tepsi › Çıkış), veri klasörünü bütünüyle kopyalayın.
- **Kendiliğinden yedek:** Merkez işlemlerin ve analizlerin günde bir, ayarların her açılışta sağlam bir kopyasını veri klasöründe tutar. Dosya bozulursa son yedekten sürer, bozuk dosyayı `.bozuk-` adıyla saklar. Günlükte bu olursa bildirim çıkar: son kayıtlarınızı denetleyin. Bu yedek diskin kendisi bozulursa işe yaramaz; yukarıdaki kopyayı yine alın.
- **Tüm ayarları sıfırla:** tercihler ilk haline döner; sabitler, günlük ve işlem verisi silinmez.

## Sık sorulanlar
- **AI sohbet "araç bulunamadı" diyor.** Desteklenen araçlardan birini kurun. Ayarlar › Yapay zekâ'da **Yol seç** ile programı gösterin.
- **"Giriş yapılmamış" yazıyor.** Ayarlar › Yapay zekâ › aracın satırında **Giriş yap**. Açılan pencerede girişi siz yapın.
- **MT5 işlemi gelmiyor.** Üst çubukta "MT5 bekleniyor" mu yazıyor? MT5 açık mı, FxMerkezKopru hizmeti çalışıyor mu bakın (Navigatör › Hizmetler). "MT5 kapalı" yazıyorsa bağlantı anahtarını açın.
- **İşlem hemen gelmedi.** Normal: yeni pozisyon 90 saniye bekler.
- **Pencereyi kapattım, Merkez hâlâ çalışıyor.** "Pencere kapalıyken de izle ve uyar" açık. Kısayola yeniden tıklayarak ya da tepsi simgesinden açın; çıkmak için Ayarlar › Genel › **Merkez'den çık**.
- **Bilgi penceresi yine çıktı.** Tamam'a basılmadan kapanmış ve istenen henüz yapılmamış. Tamam'a basınca ya da işlemi doldurunca o olay için bir daha çıkmaz.
- **Uyarı çok sık geliyor.** Analizinizi işleme girmeden kilitleyin; stopu genişletmeyin. Gerekirse Ayarlar › MetaTrader ve uyarılar'dan kapatın.
- **Akşam hatırlatması susmuyor.** Analiz'de gün sonu değerlendirmesini (en az 20 karakter) ya da her paritenin gün özetini (en az 10 karakter) yazın.
- **Eski Günlük bölümü nerede?** Üçe ayrıldı: **İşlemler**, **İstatistik** (Seviye dahil), **Analiz** (eski Günlük plan). Günlük sınır İşlemler'de.
- **Ekonomik takvim nerede?** Haberler › **Takvim** sekmesi.

## Kaldırılan bölümler (1.3.0)
- **Bağlantılar**, **Ofis**, **Video**, **Piyasa** (grafikler, izleme listesi, seanslar ve kill zone'lar), **Oturumlar** (Claude Code oturumları) ve Günlük › **Risk hesabı**.
- Takvim Haberler'e, günlük sınır İşlemler'e taşındı.
- Bu bölümlere ait eski ayarlar ve kayıtlar silinmedi; yalnız kullanılmıyor. Bu bölümlere giden Masa sabitleri kendiliğinden kaldırıldı.
- Video stüdyosunun motorunun bir kopyası uygulamanın dışında ayrı bir klasörde saklandı.

Merkez emir göndermez, hesap hareketi yapmaz, yatırım tavsiyesi vermez.
