<div align="center">

<img src="gorseller/ikon.png" width="96" alt="Fx Merkez simgesi">

# Fx Merkez

**Trader'ın masası.** İşlem günlüğü, gün başı analizi, istatistik, haberler, ekonomik takvim ve yapay zekâ tek pencerede.

![Sürüm 1.3.3](https://img.shields.io/badge/s%C3%BCr%C3%BCm-1.3.3-d4a72c)
![Windows 10 ve 11, 64 bit](https://img.shields.io/badge/Windows-10%20%7C%2011%20%C2%B7%2064%20bit-2b2f3a)
![Veriler bilgisayarında kalır](https://img.shields.io/badge/veriler-bilgisayar%C4%B1nda%20kal%C4%B1r-2e9e6f)

### [Son sürümü indir](https://github.com/candemirfx/fx-merkez/releases/latest)

[Kurulum](KURULUM.md) · [Kullanım kılavuzu](KULLANIM.md) · [Bilinen sınırlar](#bilinen-sınırlar)

<img src="gorseller/masa.png" alt="Masa: günün R'si, analiz durumu, yüksek etkili veriler ve son haberler" width="100%">

</div>

Fx Merkez, gün içi işlem yapan trader için Windows'ta çalışan yerel bir masaüstü uygulamasıdır. Hesap, bulut ve abonelik yoktur; ayarlar ve kayıtlar bilgisayarında kalır.

> Fx Merkez emir göndermez, hesap hareketi yapmaz, yatırım tavsiyesi vermez. Yapay zekâ da tavsiye vermez.

## Ne işe yarar

- **İşlemi kendiliğinden kaydeder.** MetaTrader 5'te açtığın işlem 90 saniye sonra günlüğe düşer; sebebini ve konfirmasyonlarını sen eklersin.
- **Plansız işlemi yüzüne vurur.** Analizini yazıp kilitlemediğin paritede işleme girersen ya da stopu genişletirsen ekranın önüne uyarı çıkar.
- **Günü kapattırır.** Akşam gün özetini yazana dek aralıklarla hatırlatır.
- **Rakamı gösterir.** Kazanma oranı, R, kâr faktörü, beklenti; kuruluma ve seansa göre dağılım.
- **Haberi okunur kılar.** Ekonomi haberleri Türkçe brif olarak gelir: tek cümle özet, rakamlar, olası yön.

## Bir günün akışı

### 1. Sabah: analizi yaz ve kilitle

Genel yön ve parite sekmeleri (DXY, EUR, GBP, GOLD, SILVER, NQ, SP). Plan, üst zaman diliminden alta görseller, kontrol listesi. "Analizi bitir ve kilitle"ye basınca analiz değişmez; gün içinde gördüğünü altına eklersin.

<img src="gorseller/analiz.png" alt="Analiz: parite planı ve zaman dilimi görselleri" width="100%">

### 2. İşlem: günlüğe kendiliğinden düşer

MT5 bağlantısı açıkken işlem 90 saniye sonra günlükte belirir. Sembol, yön, giriş saati, lot, stop ve hedef hazır gelir; eksik kalan sebep "Sebep bekliyor", yalnız konfirmasyon eksikse "Konfirmasyon bekliyor" diye işaretlenir.

<img src="gorseller/islemler.png" alt="İşlemler: işlem günlüğü ve işlem ayrıntısı" width="100%">

### 3. Akşam: günü değerlendir

Gün özeti ve gün sonu değerlendirmesi Analiz'de durur. Saat 18.00'den sonra yazılmamışsa 20 ile 45 dakika arasında rastgele aralıklarla hatırlatılır.

<img src="gorseller/analiz-genel.png" alt="Analiz: genel yön, kontrol listesi ve gün sonu değerlendirmesi" width="100%">

### 4. Hafta sonu: rakamlara bak

Kümülatif R eğrisi, kazanma oranı, ortalama R, kâr faktörü ve beklenti. Hangi kurulum ve hangi seans kazandırıyor, hangisi götürüyor.

<img src="gorseller/istatistik.png" alt="İstatistik: kümülatif R eğrisi ve kurulumlara göre sonuçlar" width="100%">

## Disiplin uyarıları

Uyarılar ekranın önüne, grafiğin üstüne çıkar. Metinler bilerek iğneleyicidir; davranışı hedefler, kişiyi değil.

<table>
<tr>
<td width="50%"><img src="gorseller/uyari-analiz.png" alt="Analizsiz işlem uyarısı"></td>
<td width="50%"><img src="gorseller/uyari-stop.png" alt="Stop genişletme uyarısı"></td>
</tr>
<tr>
<td align="center">Analizi boş ya da kilitlenmemiş paritede işlem</td>
<td align="center">Stopu zarar yönüne genişletme ya da kaldırma</td>
</tr>
</table>

Uyarılar yalnız uygulama çalışırken (pencere açık ya da tepside) çıkar. Açıp kapatmak ve denemek: **Ayarlar › MetaTrader ve uyarılar**.

## MetaTrader 5 bağlantısı

- Köprü **yalnız okur**; emir gönderemez. Algo Trading düğmesinin açık olması gerekmez.
- Hesap numarası ve bakiye dosyaya yazılmaz.
- Birden çok terminal ve hesap izlenir; hangisinin günlüğe işleneceğini sen seçersin.
- "Pencere kapalıyken de izle ve uyar" açıkken uygulama tepside çalışır.
- İşlem günlüğe düşünce, kâr alınca, stop girişe çekilince ve hedefsiz kapanınca ekranın ortasında küçük bir bilgi penceresi çıkar; istenen yapılınca ya da işlem kapanınca kendiliğinden kalkar.
- Kurulum bir kezdir, uygulamadaki düğmeyle yapılır: **İşlemler › MT5'e bağlan**.

MT5 yoksa işlemler elle girilir; uygulamanın geri kalanı aynı çalışır.

<img src="gorseller/mt5.png" alt="MetaTrader 5 bağlantı penceresi" width="100%">

## Haberler

Son 24 saatin ekonomi ve piyasa haberleri, Türkçe tek cümle özetiyle. Tıklayınca brif açılır: açıklanan, beklenti ve önceki rakamlar; öne çıkanlar; izlenecekler; DXY, 6E1!, 6B1!, GC1!, SI1!, NQ1! ve ES1! için olası yön. Yön tahmindir, tavsiye değildir.

<img src="gorseller/haberler.png" alt="Haberler: Türkçe brif" width="100%">

## Ekonomik takvim

Haftanın ekonomik verileri, etkiye ve para birimine göre süzülür. Yüksek etkili veriden 5 ve 1 dakika önce Windows bildirimi gelir; 30 dakikadan az kalınca üst çubuktaki saat geri sayar.

<img src="gorseller/takvim.png" alt="Ekonomik takvim" width="100%">

## Seviye

Mesai disiplini puanla izlenir: sabah planı, parite analizi, kontrol listesi, veri takibi, belgeli işlem, gün sonu değerlendirmesi. Günlük görevler, haftalık hedefler ve seri tek ekranda durur.

<img src="gorseller/seviye.png" alt="Seviye: günlük görevler, haftalık hedefler ve nitelikler" width="100%">

## Bölümler

| Bölüm | Ne yapar |
|---|---|
| **Masa** | Günün R'si, açık işlemler, analiz durumu, yüksek etkili veriler, son haberler, hızlı not. |
| **İşlemler** | İşlem günlüğü: süzme, arama, güncellemeler, konfirmasyonlar, görseller, CSV içe ve dışa aktarma, günlük sınır. |
| **İstatistik** | Sonuçlar ve Seviye. |
| **Analiz** | Gün başı analizi, gün içi analiz, gün özeti, gün sonu değerlendirmesi. |
| **Haberler** | Türkçe özetli haberler ve ekonomik takvim. |
| **Notlar** | Uygulamayla gelen konu anlatımı ve kendi konuların; isteğe bağlı Obsidian kasaları. |
| **Alanlar** | Bilgisayarındaki çalışma klasörleri: önizle, düzenle, taşı, kopyala. |
| **AI sohbet** | Günlüğünü ve analizlerini bilen yapay zekâ ile konuşma; her bölümde sohbet balonu (Ctrl+J). |
| **Skiller** | Yapay zekânın kullandığı beceri dosyaları; Türkçeye çevirerek okuma. |
| **Posta** | Web posta hesapların uygulama içinde. |
| **Uygulamalar** | Kurulu uygulamalar ve kısayol klasörlerin. |
| **Ayarlar** | Görünüm, bölümler, yapay zekâ, MetaTrader ve uyarılar, veri ve yedek. |

**Ctrl+K** her şeyde arar: dosya, not, sohbet, haber, takvim verisi, işlem, ayar. İstemediğin bölümü **Ayarlar › Bölümler**'den kapatırsın; verisi silinmez.

## Yapay zekâ

Fx Merkez kendi yapay zekâ hesabını getirmez; bilgisayarında kurulu ve giriş yapılmış aracı kullanır: **Claude Code**, **Codex**, **Antigravity** ya da **Gemini**. Araç yoksa uygulamanın geri kalanı çalışır; yalnız AI sohbet, haber özeti ve skill çevirisi çalışmaz.

Yapay zekâya para tutarı ve hesap bilgisi gönderilmez. R, yüzde, fiyat ve lot gider.

**Grafik ekran görüntüsü:** sohbete "altın 15 dakikanın ekran görüntüsünü al" yaz; sembolü, zaman dilimini ve istersen geçmiş tarihi sen söylersin. Görüntü TradingView'den alınır ve hep aynı ölçüdedir: yaklaşık 110 mum, son mum soldan %70'te. ES, NQ gibi vadelilerin gün içi grafiği kendi TradingView girişini ister. Uygulama TradingView'e hiçbir şey kaydetmez.

## Gizlilik ve güvenlik

- Kayıtların bilgisayarında, `%APPDATA%\Fx Merkez` klasöründe durur. Sunucu, hesap ve bulut yoktur.
- MT5 köprüsü yalnız okur. Hesap numarası ve bakiye dosyaya yazılmaz.
- Silinenler Geri Dönüşüm Kutusu'na gider.
- Yedek almak için uygulamayı kapatıp veri klasörünü kopyalaman yeter.

## Kurulum

<table>
<tr>
<td width="50%" valign="top">

1. [Son sürüm sayfasından](https://github.com/candemirfx/fx-merkez/releases/latest) `Fx-Merkez-1.3.3.zip` dosyasını indir.
2. Zip'e sağ tıkla, "Tümünü ayıkla"yı seç. Çıkan `Fx Merkez` klasörünü `%LOCALAPPDATA%\Programs` içine taşı.
3. `Fx Merkez.exe` dosyasına çift tıkla.
4. Windows "Bilgisayarınızı korudu" derse "Ek bilgi"ye, sonra "Yine de çalıştır"a bas. Paket imzasız olduğu için bu uyarı ilk açılışta çıkabilir.

İlk açılışta 6 adımlı kurulum sihirbazı ve 28 adımlı tanıtım turu gelir. Ayrıntı ve ilk gün kontrol listesi: [KURULUM.md](KURULUM.md).

</td>
<td width="50%">
<img src="gorseller/kurulum.png" alt="Kurulum sihirbazı">
</td>
</tr>
</table>

**Gerekenler:** Windows 10 ya da 11, 64 bit. Haberler ve takvim için internet. İsteğe bağlı: MetaTrader 5 ve bir yapay zekâ aracı.

## Bilinen sınırlar

- MT5 köprüsü gerçek hesaplı terminalde henüz denenmedi. İlk işlemlerinde günlüğe düşen satırı MT5'le karşılaştır.
- Uyarı pencereleri örnek grafik üstünde sınandı; tam ekran MT5 üstündeki görünümüne bir kez "Dene" düğmesiyle bak.
- Codex, Antigravity ve Gemini gerçek programla denenmedi, yalnız benzetimle sınandı.
- Grafik ekran görüntüsü TradingView'e giriş yapılmış hesapla denenmedi.
- Fx Merkez tümüyle kapalıyken izleme ve uyarı yoktur.
- Kurulum programı ve kendiliğinden güncelleme yoktur; yeni sürümde program klasörü değiştirilir, veriler kalır.

---

Bu depo tanıtım ve indirme içindir. Ekran görüntülerindeki bütün veriler örnektir.
