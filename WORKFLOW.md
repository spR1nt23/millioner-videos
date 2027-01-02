# Millioner_lifestyle – Shorts üretim yöntemi

Bu belge, kanalın günlük YouTube Shorts üretiminin eksiksiz tarifidir. Üretimi bulut görevi (KOMUTA) yapar.
**Yükleme ayrıdır:** üretilen videolar ancak kullanıcı onayladıktan sonra YouTube'a yüklenir. Bulut görevi YouTube'a hiçbir şey yüklemez, hiçbir ayarı değiştirmez.

- Kanal: **Millioner_lifestyle** (Google hesabı: berke.arica23 – aynı hesapta İman Işığı kanalı da var)
- Studio: https://studio.youtube.com/channel/UCRiUNFDXh38P3qsO2DO9lfQ
- Dil: videolar **İngilizce**, hedef kitle **ABD**
- Repo: `spR1nt23/millioner-videos` (herkese açık; videolar `raw.githubusercontent.com` üzerinden yüklemeye verilir)

---

## 1. Kurulum (temiz Linux, bir kez)

```bash
git clone https://github.com/spR1nt23/millioner-videos && cd millioner-videos
python3 -m venv .venv && . .venv/bin/activate      # önerilir
bash tools/setup.sh
```

`tools/setup.sh` şunları yapar:
1. `ffmpeg` yoksa `apt-get install ffmpeg` (libx264 + aac gerekir).
2. `pip install -r tools/requirements.txt` → `kokoro-onnx 0.6.1` (onnxruntime, phonemizer, espeakng-loader ile; espeak-ng paketin içinde gelir, apt gerekmez), numpy, pillow, soundfile.
3. Kokoro v1.0 model dosyaları (~350 MB) → `tools/models/`
   `https://github.com/thewh1teagle/kokoro-onnx/releases/download/model-files-v1.0/{kokoro-v1.0.onnx,voices-v1.0.bin}`
4. Poppins fontları (OFL) → `tools/fonts/`
   `https://raw.githubusercontent.com/google/fonts/main/ofl/poppins/{Poppins-Bold.ttf,Poppins-Medium.ttf}`
5. TTS duman testi ("TTS OK").

Venv kullanılmıyorsa ve sistem Python'u pip'i engelliyorsa: `PIP_FLAGS="--break-system-packages" bash tools/setup.sh`.
Model ve fontlar `.gitignore`'da; repoya girmez. Farklı yer için `MK_MODELS_DIR` / `MK_FONTS_DIR` ortam değişkenleri.

Python ≥ 3.10. Test edildi: Python 3.13, ffmpeg 6.1, temiz venv – kurulum ~15 sn (ağ hızına bağlı), bir video render ~30 sn.

---

## 2. Günlük plan

- Günde **2 Short**.
- Yayın saatleri (İstanbul): **20:00** ve **ertesi gün 01:00**.
  ABD Doğu (ET) kış saatinde İstanbul −8 saat → **12:00 ET** (öğle) ve **17:00 ET** (akşam). ABD yaz saatinde (Mart–Kasım başı) fark −7 saattir; İstanbul saatleri aynı kalır, ET karşılığı 13:00 ve 18:00 olur.
- Karışım: genelde **1 kişisel finans** + **1 girişimci/şirket hikâyesi**.
- Gün `D` için üretilen videolar: `D 20:00` ve `D+1 01:00` (İstanbul).

### Günlük adımlar (bulut görevi)
1. `git pull`.
2. Bölüm 4'teki listeye bakıp **kanalda olmayan** 2 konu seç.
3. Her bilgiyi bölüm 3'e göre doğrula (kaynak URL'lerini not al).
4. `tools/specs/spec_<ad>.json` yaz (bölüm 5–7).
5. Render: `python3 tools/mk.py tools/specs/spec_<ad>.json -o out` (bölüm 8).
6. Kare kontrolü (bölüm 9). Çıkış kodu 2 ise metni düzelt, yeniden render et.
7. Videoları `videos/YYYY-MM-DD/vidNEW7_<ad>.mp4` altına koy (YYYY-MM-DD = ilk yayın günü), yanına `videos/YYYY-MM-DD/meta.json` yaz (bölüm 10), spec dosyalarını commit et.
8. Bölüm 4'teki geçmiş konular listesine yeni konuları ekle.
9. Commit + push (main). **YouTube'a yükleme yapma.** Kullanıcıya özet: başlıklar, süreler, kaynaklar, planlanan saatler.

---

## 3. Konu seçimi ve bilgi doğrulama kuralları

**Konu türleri**
- *Kişisel finans (ABD):* bileşik faiz, ücretler, bütçe kuralları, kredi puanı, 401(k), kira, birikim alışkanlıkları… Somut bir sayı/hesap içermeli.
- *Girişimci hikâyeleri:* tek bir şaşırtıcı, doğrulanabilir olgu etrafında (yaş, ilk sermaye, ret sayısı, satış rakamı…).

**Doğrulama**
- Her olgu, rakam, tarih **en az bir güvenilir kaynaktan** (resmî site, şirketin kendi sitesi, büyük haber kuruluşu, devlet/araştırma kurumu, Wikipedia + birincil kaynak) **web araması ile** doğrulanır; bellekten yazılmaz.
- Örnek kaynaklar: myFICO (kredi puanı yüzdeleri), HUD / Kongre Araştırma Servisi CRS (kira yükü), IKEA.com, NYT/Bloomberg haberleri.
- Tartışmalı ya da efsane olan hikâyelerden kaçın (ör. "1.009 ret" KFC efsanesi, Netflix'in $40 gecikme cezası hikâyesi). Emin değilsen o ayrıntıyı çıkar.
- Yıllık değişen limitler (IRS katkı limitleri, faiz oranları) güncel kaynağa bakılmadan kullanılmaz.
- Finans hesapları **kodla** yapılır (örn. `python3 -c ...`), elle değil. Getiri varsayımı açıkça "hypothetical" diye belirtilir (genelde %7 yıllık).
- Yuvarlama: ekranda kısa gösterim (`$172K`, `$34.5K`), konuşmada yuvarlak sayı ("about one seventy two thousand").
- Finans videolarının açıklamasında **"Educational only, not financial advice."** zorunlu. Kişisel yatırım tavsiyesi verilmez ("buy X" yok).

**Tekrar önleme**
- Bölüm 4'teki listede olan konu tekrar yapılmaz (aynı kişi farklı açıdan bile olsa kaçın; Buffett ve Jobs zaten ikişer kez işlendi).
- Kanalın Studio'daki Shorts listesi tek doğru kaynaktır; şüphede kullanıcıdan liste istenir.

---

## 4. Geçmiş konular (kanalda olan – TEKRARLAMA)

Kanal başlıkları (en yeniden eskiye), 3 Ocak 2027 itibarıyla (planlananlar dahil):

| # | Başlık | Tür | Yayın (İstanbul) |
|---|---|---|---|
| 2z | One Wrong Signature Got Her Fired. Then She Got Rich (Liquid Paper: 1950'ler Dallas, banka sekreteri Bette Nesmith Graham, hatasını boyayla kapatan vitrin ressamları → beyaz boya "Mistake Out"; banka mektubunu kendi şirketinin adıyla imzaladı, kovuldu; Gillette $47.5M; icat, kovulma ve satış (1979/1980) yılı kaynaklarda çelişkili → kullanılmadı; oğlu The Monkees'ten Michael Nesmith (yalnız açıklamada); sürpriz isim sonda) | hikâye | 4 Oca 01:00 |
| 2y | No 1099 for Your Side Hustle? You May Still Owe Tax (1099-NEC eşiği 2026 ödemeleri için $600→$2,000; form gelmese de gelir bildirilir; net $400+ serbest kazançta beyanname şart; $1,500 kâr → ≈$212 self-employment vergisi; 2026 formları için son gün 1 Şub 2027) | finans | 3 Oca 20:00 |
| 2x | He Sold a 5¢ Cake Pan for 25¢. It Became a Famous Toy (Frisbee: 1930'ların sonu Kaliforniya plajı, Fred Morrison'ın 5¢'lik kek kalıbına yabancı 25¢ verdi (yıl kaynaklarda 1937/1938 → "late 1930s"); uçan kalıplar, sonra plastik disk; 1957 Wham-O "Pluto Platter"; öğrenciler Frisbie Pie Company kalıplarını atıyordu; isim değişikliği yılı 1957/1958 çelişkili → kullanılmadı; sürpriz isim sonda) | hikâye | 3 Oca 01:00 |
| 2w | The Child Tax Credit Rose to $2,300. Here's the Catch (IR-2026-133 / Rev. Proc. 2026-35: 2027 vergi yılı çocuk başı $2,200→$2,300, iade edilebilir kısım $1,700→$1,800; 2028'de verilen beyanname; bu bahar hâlâ $2,200; $200K / $400K üstü azalır; W-4 güncelle) | finans | 2 Oca 20:00 |
| 2v | Chefs Dream of This Award. It Began by Selling Tires (Michelin yıldızı: 1900 Fransa, André & Édouard Michelin, sürücülere bedava rehber (harita, garaj, otel, lastik değiştirme), daha çok yolculuk = daha çok lastik; 1926 restoranlara yıldız; "3,000'den az araba" yılı ve ücretli satış yılı kaynaklarda çelişkili → kullanılmadı; sürpriz isim sonda) | hikâye | 2 Oca 01:00 |
| 2u | You Could Put $15,000 in an IRA Right Now. Here's Why (1 Oca–15 Nis 2027 iki vergi yılı birden açık: 2026 $7,500 + 2027 $7,500; 50+ $8,600 × 2 = $17,200; yeterli kazanılmış gelir şart; yatırırken yılı belirt) | finans | 1 Oca 20:00 |
| 2t | A Cocoa Shortage Created This Famous Spread (Nutella: 1946 Alba, pastacı Pietro Ferrero, savaş sonrası kakao kıtlığı, yerel fındık + az kakao, dilimlenen kalıp (Giandujot); 1951 kremsi SuperCrema; 1964 oğlu Michele kavanozda yeni adla; Ferrero'ya göre 2 saniyede 1 kavanoz; sürpriz isim sonda) | hikâye | 1 Oca 01:00 |
| 2s | Drive for Work? Deduct 76.5¢ a Mile in 2027 (IR-2026-155 / Notice 2027-2, 28 Ara 2026: iş mil oranı 76.5¢; 2026: Oca–Haz 72.5¢, Tem–Ara 76¢; 10,000 mil → $7,650 kesinti; serbest çalışanlar, işe gidiş-geliş hariç; 31 Ara kilometre fotoğrafı) | finans | 31 Ara 20:00 |
| 2r | Why Don't Football Players Pee? The $1 Billion Answer (Gatorade: 1965 Florida Üniversitesi yardımcı antrenörü Dwayne Douglas böbrek uzmanı Dr. Robert Cade'e sordu; maçta 18 pound'a kadar kayıp; ilk karışım kötü, eşi limon suyu önerdi; mucitler vakfı 2015'e kadar $1B+ telif (ESPN, UF'nin %20 payından hesap); sürpriz isim sonda) | hikâye | 31 Ara 01:00 |
| 2q | 97% Skip This Free Tax Software. Do You Qualify? (IRS Free File: CRS, FY2025'te uygun kişilerin ≈%3'ü kullandı; 2026 vergi yılı AGI sınırı $95,000 (önceki $89,000); ortakların kendi kuralları var; NATP 2025 ort. taban ücret $236; Ocak 2027'de yeniden açılıyor) | finans | 30 Ara 20:00 |
| 2p | This Luxury Was Invented for a Toddler in Pain (Jacuzzi: yedi kardeşin aile şirketi, uçak pervanesi, sonra su pompası; Candido Jacuzzi, romatoid artritli küçük oğlu Ken için küvete taşınabilir hidroterapi pompası yaptı (yılı kaynaklarda 1948/1950'ler → kullanılmadı); 1968 üçüncü kuşaktan Roy jetleri küvete yerleştirdi; sürpriz isim sonda) | hikâye | 30 Ara 01:00 |
| 2o | 1 in 5 Workers Miss This Tax Credit Worth Up to $8,231 (EITC: IRS ≈1/5 uygun kişi talep etmiyor; 2026 vergi yılı azami $664 / $4,427 / $7,316 / $8,231; kaçırılan 2023 kredisi için son gün 15 Nisan 2027; ücretsiz IRS EITC Assistant) | finans | 29 Ara 20:00 |
| 2n | His Wife Kept Cutting Her Fingers. So He Invented This (Band-Aid: 1920 Johnson & Johnson pamuk alıcısı Earle Dickson, mutfakta parmağını kesen eşi için cerrahi bant + gazlı bez; 1921 mağazalarda, 18 inç uzunlukta, kesilerek kullanılan şerit; J&J: yılda 4 milyardan fazla satış; ilk yıl $3,000 satış iddiası doğrulanamadı → kullanılmadı; sürpriz isim sonda) | hikâye | 29 Ara 01:00 |
| 2m | 1 in 7 Americans Has Unclaimed Money. Do You? (NAUPA tahmini ≈1/7; eski hesap, son maaş, depozito, iade; eyaletler FY2026'da $6.1B+ iade etti, rekor; ücretsiz arama MissingMoney.com) | finans | 28 Ara 20:00 |
| 2l | This Tech Giant Started by Selling Dried Fish (Samsung: 1938 Daegu, Lee Byung-chul küçük ticaret şirketi; kuru balık, yerel gıda, kendi noodle'ı; 1969 elektronik (ilk ürün kaynaklarda çelişkili → kullanılmadı); 2026 Q3 akıllı telefon sevkiyatında 1. (IDC/Counterpoint); sürpriz isim sonda) | hikâye | 28 Ara 01:00 |
| 2k | You Think Subscriptions Cost $86. Try $219 a Month (C+R Research 2022: tahmin $86/ay, kalem kalem $219; %42 kullanmadığı aboneliği ödediğini unutmuş; CNET 2026: ort. $111/ay, kullanılmayana ≈$252/yıl; yöntemler farklı) | finans | 27 Ara 20:00 |
| 2j | His Free Gift Outsold His Product. Then It Happened Again (Wrigley: 1891 William Wrigley Jr. $32 ile Chicago'ya sabun satmaya geldi; bedava kabartma tozu sabunu, bedava sakız kabartma tozunu geçti (geçiş yılı kaynaklarda çelişkili → kullanılmadı); 1893 Juicy Fruit; 2008 Mars ≈$23B; sürpriz isim sonda) | hikâye | 27 Ara 01:00 |
| 2i | $27 Billion in Gift Cards Is Unused. Check Your Drawer (Bankrate 2024 anketi (daha yenisi bulunamadı): yetişkinlerin %43'ünde, kişi başı ort. $244 (2021 $116), toplam ≈$27B; federal kural: en az 5 yıl geçerli, 12 ay kullanılmazsa ücret başlayabilir) | finans | 26 Ara 20:00 |
| 2h | Surgeons Used It Before It Went Into Your Mouth (Listerine: 1879 St. Louis kimyacısı Joseph Lawrence cerrahi antiseptik, adı cerrah Joseph Lister'dan; 1881 Jordan Wheat Lambert lisans; 1895 dişçilere; 1914 reçetesiz gargara; sürpriz isim sonda) | hikâye | 22 Ara 01:00 |
| 2g | Leftover 529 Money? Up to $35,000 Can Go to a Roth IRA (SECURE 2.0 529→Roth IRA aktarımı: ömür boyu $35,000/lehtar, 529 en az 15 yıl açık, son 5 yıl katkıları hariç, yıllık Roth limiti sayılır ($7,500, 2026 ve 2027), lehtarın Roth'u, doğrudan transfer, kazanç şartı; varsayımsal $35K %7 40 yıl ≈ $524K) | finans | 21 Ara 20:00 |
| 2f | A NASA Engineer's Bathroom Accident Became a Hit Toy (Super Soaker: 1982 JPL mühendisi Lonnie Johnson evde suyla çalışan ısı pompası denerken nozul banyoya su fışkırttı; 1989 Larami lisansı, 1990 "Power Drencher" adıyla; ≈2 yılda $200M satış (yıl kaynaklarda 1991/1992); isim değişikliği; sürpriz isim sonda) | hikâye | 21 Ara 01:00 |
| 2e | Pay High State Taxes? Your Deduction Cap Is $40,400 (OBBBA SALT tavanı: 2025 $40,000, 2026 $40,400, 2029'a kadar yılda %1 artış (2027 $40,804); sadece itemize edenler; MAGI $505K üstü %30 azalır, $10K altına inmez; 2030'da $10,000'a döner; varsayımsal $25K eyalet+emlak vergisi, +$15K kesinti, %24 dilim ≈ $3,600) | finans | 20 Ara 20:00 |
| 2d | A Store Giveaway Created This Christmas Legend (Rudolph: 1939 Montgomery Ward reklam yazarı Robert L. May ücretsiz Noel kitapçığı; ilk sezon ≈2.4M kopya; 1947 mağaza telif hakkını May'e verdi; kayınbiraderi Johnny Marks şarkı yaptı, 1949 Gene Autry; sürpriz isim sonda) | hikâye | 20 Ara 01:00 |
| 2c | Overtime Pay? Up to $12,500 Can Skip Federal Tax (OBBBA "no tax on overtime": 2025–2028, yılda en çok $12,500 / evli ortak $25,000 nitelikli fazla mesai kesintisi, sadece FLSA yarım ücret primi; itemize etmeyenler de; MAGI $150K / $300K üstü her $1,000 için $100 azalır; FICA sürer; 2026'dan W-2'de ayrı raporlama; varsayımsal $20/saat, haftada 5 saat → $2,600 kesinti, %12 dilim ≈ $312) | finans | 19 Ara 20:00 |
| 2b | How Burrs on His Dog Inspired an Everyday Fastener (Velcro: 1940'larda İsviçreli mühendis George de Mestral köpeğine yapışan dulavratotu pıtraklarını mikroskopta inceledi, minik kancalar; naylonla taklit ≈8 yıl; isim velours + crochet; yürüyüş yılı kaynaklarda 1941/1948 → "1940s"; sürpriz isim sonda) | hikâye | 16 Ara 01:00 |
| 2a | New Car Loan? Deduct Up to $10,000 in Interest (OBBBA araba kredisi faizi kesintisi: 2025–2028, yeni, kişisel kullanım, ABD'de son montaj, 2024 sonrası kredi, ilk ipotek; yılda en çok $10,000; itemize etmeyenler de; MAGI $100K / evli $200K üstü her $1,000 için $200 azalır; kiralama hariç; Schedule 1-A + VIN; varsayımsal $40K %7 5 yıl, ilk yıl faiz ≈$2,581, %22 dilim ≈ $568) | finans | 15 Ara 20:00 |
| 1z | A 3M Chemist's Failed Glue Became an Office Icon (Post-it: 1968 3M kimyacısı Spencer Silver daha güçlü yapıştırıcı ararken zayıf, tekrar yapışan yapıştırıcı buldu; 1974 Art Fry koro ilahi kitabı ayracı; 1977 "Press 'n Peel" 4 şehir testi tutmadı; 1980 Post-it Notes ülke çapında; sürpriz isim sonda) | hikâye | 15 Ara 01:00 |
| 1y | Age 65+? This New $6,000 Tax Deduction Ends 2028 (OBBBA senior deduction: 2025–2028, 65+ kişi başı $6,000, evli ikisi de 65+ $12,000; itemize etsin etmesin; MAGI $75K / evli ortak $150K üstü %6 azalır; mevcut 65+ ek standart kesintiye ek; varsayımsal bekâr %12 dilim ≈ $720) | finans | 14 Ara 20:00 |
| 1x | Monopoly Was Invented to Warn You About Landlords (Lizzie Magie, 5 Oca 1904 ABD patenti 748,626 The Landlord's Game, toprak tekelinin kiracılara zararını göstermek için; 1935 Charles Darrow kendi versiyonunu Parker Brothers'a sattı, telif ile zengin oldu; Magie $500, telif yok (satış yılı kaynaklarda 1935/1936)) | hikâye | 14 Ara 01:00 |
| 1w | Get Tips? $25,000 Can Skip Federal Income Tax (OBBBA "no tax on tips": 2025–2028 vergi yılları, yılda en çok $25,000 nitelikli bahşiş kesintisi, itemize etmeyenler de alabilir; MAGI $150K / evli ortak $300K üstünde azalır; Social Security/Medicare vergisi sürer; Schedule 1-A; 70+ meslek listesi IR-2026-49; varsayımsal $10K bahşiş %12 dilim ≈ $1,200) | finans | 13 Ara 20:00 |
| 1v | Kleenex Was First Sold as a Makeup Remover (Kimberly-Clark: I. Dünya Savaşı'nda Cellucotton, gaz maskesi filtrelerinde pamuk ikamesi; 1924 Kleenex soğuk krem/makyaj temizleyici olarak; 1927 "absorbent kerchiefs", 1930'larda tüketici mektupları → atılabilir mendil) | hikâye | 13 Ara 01:00 |
| 1u | Born 2025 to 2028? Your Kid May Get $1,000 (Trump Accounts pilot programı: 2025–2028 doğumlu, SSN'li ABD vatandaşı çocuğa Hazine'den tek seferlik $1,000; Form 4547 veya trumpaccounts.gov ile seçim şart, otomatik değil; katkılar 4 Tem 2026'dan itibaren, yıllık limit $5,000 (işveren $2,500); varsayımsal %7, 18 yıl ≈ $3.4K) | finans | 12 Ara 20:00 |
| 1t | Bubble Wrap Was Meant to Be Wallpaper (1957 Alfred Fielding & Marc Chavannes, hava kabarcıklı plastikten dokulu duvar kâğıdı → tutmadı; sera yalıtımı da tutmadı; IBM 1401 bilgisayarını taşımak için kullandı; Sealed Air ≈1960) | hikâye | 11 Ara 01:00 |
| 1s | Social Security Tax Stops at $192,300 in 2027 (SSA 14 Eki 2026: vergiye tabi azami kazanç $184,500→$192,300; %6,2; azami çalışan vergisi $11,439→$11,922.60, +$483.60; Medicare %1,45 sınırsız) | finans | 10 Ara 20:00 |
| 1r | What WD-40 Really Stands For (1953 San Diego, üç kişilik laboratuvar, havacılık için pas koruması; formül 40. denemede tuttu: Water Displacement, 40th formula; 1958 San Diego raflarında; kurucu isimleri kaynaklarda çelişkili → kullanılmadı) | hikâye | 10 Ara 01:00 |
| 1q | Earn Over $25,560? Social Security Holds Back $1 of $2 (SSA 2027 COLA bilgileri: tam emeklilik yaşı öncesi kazanç sınırı $25,560 (2026 $24,480), aşan her $2 için $1 kesinti; FRA yılı $67,920, $1/$3; varsayımsal $35,560 → $5,000; kesilen tutar FRA'da yeniden hesaplanır) | finans | 9 Ara 20:00 |
| 1p | He Dropped a Spring. It Became the Slinky (Richard James, 1943 deniz mühendisi, düşen yay; adını eşi Betty sözlükten koydu; Kas 1945 Gimbels Philadelphia, 400 adet 90 dakikada, $1) | hikâye | 9 Ara 01:00 |
| 1o | Pay 0% Tax on Stock Gains in 2027? (Rev. Proc. 2026-35: uzun vadeli kazançta %0 oranı vergilendirilebilir gelir evli ortak $102,100'e, bekâr $51,050'ye kadar (2026: $98,900 / $49,450); 1 yıldan uzun elde tutma) | finans | 8 Ara 20:00 |
| 1n | Play-Doh Started as Wallpaper Cleaner (Kutol Products, Cincinnati: kömür isini silen duvar kâğıdı temizleyicisi; öğretmen Kay Zufall sınıfta el işi için kullandı; 1956'da oyuncak olarak satıldı (Rainbow Crafts); aynı kutu: temizleyici 34¢, Play-Doh $1.50) | hikâye | 8 Ara 01:00 |
| 1m | Uncle Sam May Match Your Savings in 2027 (IR-2026-148, 3 Ara 2026: Saver's Match 2027 katkılarından itibaren; ilk $2,000'ın %50'si, en çok $1,000/yıl, doğrudan emeklilik hesabına; bekâr için $35,500 ve üstünde sıfır; Form 8880-A; Saver's Credit'in yerini alır) | finans | 7 Ara 20:00 |
| 1l | Barbie Was Named After a Real Girl (Ruth Handler, Mattel 1945 ortak kurucu (resim çerçeveleriyle başladı); kızı Barbara'nın yetişkin kâğıt bebeklerle oynaması; 9 Mart 1959 New York Toy Fair, $3) | hikâye | 7 Ara 01:00 |
| 1k | Lost Money on Stocks? Deduct Up to $3,000 (IRS Topic 409: net sermaye zararı yılda en çok $3,000 ($1,500 ayrı beyan) gelirden düşülür, fazlası devreder; varsayımsal %22 dilimde ≈$660; satış 31 Ara'ya kadar, 30 günlük wash sale kuralı) | finans | 6 Ara 20:00 |
| 1j | Too Broke for a Gift, He Started Yankee Candle (Mike Kittredge, Noel 1969 eritilmiş boya kalemlerinden annesine mum (yaşı kaynaklarda 16/17 → "teenager"); komşu bir tane istedi; 1998 Forstmann Little'a $500M) | hikâye | 6 Ara 01:00 |
| 1i | You Can Gift $20,000 in 2027. No Tax Form (IR-2026-133 / Rev. Proc. 2026-35: yıllık hediye istisnası $19,000→$20,000; evli çift her biri $20K → bir kişiye $40K; aşarsa genelde sadece Form 709; ömür boyu $15.48M) | finans | 5 Ara 20:00 |
| 1h | Nintendo Started by Selling Playing Cards (Fusajiro Yamauchi, 1889 Kyoto hanafuda kartları (Nintendo'nun resmî tarihi; tarih bazı kaynaklarca tartışmalı); 15 Tem 1983 Family Computer, 94 yıl sonra) | hikâye | 2 Ara 01:00 |
| 1g | Miss This Dec 31 Deadline, Pay a 25% Penalty (RMD: 1951–1959 doğumlular 73 yaşında başlar; kaçırılan tutarın %25'i excise tax, zamanında düzeltilirse %10; varsayımsal $20K → $5,000 vs $2,000) | finans | 1 Ara 20:00 |
| 1f | He Started Under Armour in Grandma's Basement (Kevin Plank, 1996 Georgetown'daki büyükannesinin bodrumu, eski Maryland futbolcusu; ilk tam yıl satış $17,000; FY2026 gelir ≈$5.0B) | hikâye | 1 Ara 01:00 |
| 1e | Your FSA Money Could Vanish on Dec 31 (2026 sağlık FSA limiti $3,400; devir izni varsa en çok $680 (2027: $3,500/$700, Rev. Proc. 2026-35); ya da ~15 Mart'a kadar ek süre; planlar farklı) | finans | 30 Kas 20:00 |
| 1d | His Toy Factory Burned. Then Came LEGO (Ole Kirk Kristiansen, 1932 Billund marangoz, ahşap oyuncaklar; 20 Mart 1942 yangını fabrikayı yok etti, 1943'te yeniden kuruldu; 1958 LEGO tuğla patenti) | hikâye | 30 Kas 01:00 |
| 1c | Don't Itemize? Your Charity Gifts Now Count (IR-2026-135: 2026 vergi yılından itibaren itemize etmeyenler $1,000 / evli ortak $2,000 nakit bağış düşebilir; DAF ve ayni bağış hariç; GivingTuesday 1 Ara 2026) | finans | 29 Kas 20:00 |
| 1b | He Failed Twice. Then Hershey Sold for $1 Million (Milton Hershey, 1876 Philadelphia şekerci dükkânı battı, New York da battı; Lancaster Caramel Company 1900'de $1M'a satıldı, sonra çikolata) | hikâye | 29 Kas 01:00 |
| 1a | 183 Million Shoppers This Weekend. Budget First (NRF 19 Kas 2026: Şükran Günü haftasonu ≈183M (182.7M) alışverişçi; Black Friday 126M/%69, Cyber Monday 66.1M/%36; %48 ana sebep indirim) | finans | 28 Kas 20:00 |
| 0z | A $5 Class Built Ben & Jerry's (Ben Cohen & Jerry Greenfield, Penn State $5 mektupla dondurma kursu; 1978 Burlington VT eski benzin istasyonu, $12,000; Unilever 2000'de $326M) | hikâye | 27 Kas 01:00 |
| 0y | Thanksgiving Dinner Costs More in 2026 (AFBF 2026 anketi: 10 kişilik klasik yemek $58.63, 2025 $55.18, ≈+%6; kişi başı <$6; 2022 rekoru $64.05) | finans | 26 Kas 20:00 |
| 0x | He Forgot His USB Drive. Then He Built Dropbox (Drew Houston, Boston→New York otobüsü, flash bellek evde kaldı; 2009 Steve Jobs'un bildirilen 9 haneli teklifini reddetti) | hikâye | 26 Kas 01:00 |
| 0w | Medicare Part B Is Going Up in 2027 (CMS 17 Kas 2026: standart prim $202.90→$209.40/ay, +$6.50, ≈+$78/yıl; muafiyet $283→$292) | finans | 25 Kas 20:00 |
| 0v | He Just Wanted to Sell Snowboards. Then Came Shopify (Tobi Lütke, 2004 Ottawa Snowdevil mağazası için kendi yazılımı; 2025 GMV $378.4B) | hikâye | 25 Kas 01:00 |
| 0u | Social Security Just Got a 3.6% Raise for 2027 (SSA 14 Eki 2026: COLA %3,6, 2026'da %2,8; ort. emekli $2,095→$2,170, +$75/ay) | finans | 24 Kas 20:00 |
| 0t | No Investors, $12 Billion: The Mailchimp Story (2001 Atlanta web ajansında yan proje, hiç VC almadı; Intuit 2021'de $12B) | hikâye | 24 Kas 01:00 |
| 0s | The 2027 Standard Deduction Just Went Up (Rev. Proc. 2026-35: bekâr $16,600 (+$500), hane reisi $24,925, evli ortak $33,200) | finans | 23 Kas 20:00 |
| 0r | His Game Failed. Its Chat Tool Became Slack (Stewart Butterfield, Glitch 2012'de kapandı, iç sohbet aracı → Slack; Salesforce 2020'de $27.7B, kapanış Tem 2021) | hikâye | 23 Kas 01:00 |
| 0q | Your Savings Account May Earn Just 0.38% (FDIC ulusal ort. tasarruf faizi Ekim 2026 %0,38; $10K → $38/yıl vs varsayımsal %4 → $400) | finans | 22 Kas 20:00 |
| 0p | Michael Dell Started With $1,000 in a Dorm Room (1984 PC's Limited, 19 yaş, UT Austin; 1992 Fortune 500'ün en genç CEO'su, 27) | hikâye | 22 Kas 01:00 |
| 0o | Your 401(k) Limit Just Went Up for 2027 (IR-2026-136: $24.5K→$25.5K; +$1K/yıl, 30 yıl, varsayımsal %7 ≈ $94K) | finans | 21 Kas 20:00 |
| 0n | HP Started With $538 in a Garage (Hewlett & Packard, Palo Alto garajı, yazı-tura, Disney 8 osilatör) | hikâye | 21 Kas 01:00 |
| 0m | The Average Tax Refund Was $3,276. Is That Good? (IRS 2026 sezonu 8 Mayıs'a kadar ort. iade, ≈$273/ay, W-4) | finans | 20 Kas 20:00 |
| 0l | He Bought a Closed Factory From an Ad. It Became Chobani (Hamdi Ulukaya, 2005 Kraft fabrikası, 2016 %10 çalışanlara) | hikâye | 20 Kas 01:00 |
| 0k | 90% of Pro Fund Managers Lost to the S&P 500 (SPIVA 2025: 15 yıl %90, 20 yıl %93, 2025 %79) | finans | 19 Kas 20:00 |
| 0j | 217 Investors Said No. Then He Bought Starbucks (Howard Schultz, 242 pitches, 1987 $3.8M) | hikâye | 19 Kas 01:00 |
| 0i | Can Your Mortgage Cost More Than Your House? ($300K, 30 vs 15 yıl, varsayımsal %6,5) | finans | 18 Kas 20:00 |
| 0g | Nvidia Was Born in a Denny's Booth (1993, $5T) | hikâye | 18 Kas 01:00 |
| 0h | Claim Social Security at 62? Waiting Pays 77% More (62 vs 70) | finans | 17 Kas 20:00 |
| 0e | Denied a US Visa 8 Times, Then He Built Zoom (Eric Yuan) | hikâye | 17 Kas 01:00 |
| 0f | Your HSA Could Grow to $415K (HSA 2026 limiti $4,400, 30 yıl) | finans | 16 Kas 20:00 |
| 0c | Facebook Rejected Him, Then Bought His App (WhatsApp, Brian Acton) | hikâye | 16 Kas 01:00 |
| 0d | Waiting 10 Years Could Cost You $789K (IRA 25 vs 35 yaş) | finans | 15 Kas 20:00 |
| 0a | Over 100 Investors Said No to Canva (Melanie Perkins) | hikâye | 15 Kas 01:00 |
| 0b | Is a 72-Month Car Loan a Trap? (48 vs 72 ay faiz) | finans | 14 Kas 20:00 |
| 1 | He Gave Away His $3 Billion Company (Patagonia, Chouinard) | hikâye | 14 Kas 01:00 |
| 2 | Got a Raise? Do This Before You Spend It (zammın yarısını biriktir) | finans | 13 Kas 20:00 |
| 3 | He Started IKEA at 17 (Kamprad) | hikâye | 13 Kas 01:00 |
| 4 | How Much Rent Can You Really Afford? (%30 kuralı) | finans | 12 Kas 20:00 |
| 5 | 13 Employees, $1 Billion: The Instagram Deal | hikâye | 12 Kas 01:00 |
| 6 | What Really Builds Your Credit Score? (FICO %35/%30) | finans | 11 Kas 20:00 |
| 7 | 5,127 Prototypes: How James Dyson Never Quit | hikâye | 11 Kas 01:00 |
| 8 | Skipping Your 401(k) Match? That's Free Money | finans | 10 Kas 20:00 |
| 9 | How Cereal Saved Airbnb (Obama O's) | hikâye | 10 Kas 01:00 |
| 10 | A 1% Fee Can Cost You $187,000 | finans | 9 Kas 20:00 |
| 11 | The 4% Rule: How Much Do You Need to Retire? | finans | 8 Kas |
| 12 | How Fast Do Prices Double? Inflation Explained | finans | 8 Kas |
| 13 | Buffett's 1958 House: $31,500 Then, Millions Now | hikâye | 8 Kas |
| 14 | Steve Jobs Took a $1 Salary. Here's Why. | hikâye | 8 Kas |
| 15 | What Does a Credit Card Balance Really Cost? | finans | 7 Kas |
| 16 | Dollar Cost Averaging in 20 Seconds | finans | 7 Kas |
| 17 | How Much Emergency Cash Is Enough? | finans | 7 Kas |
| 18 | Nike Started With $500 Each | hikâye | 7 Kas |
| 19 | He Opened His First Walmart at 44 (Sam Walton) | hikâye | 7 Kas |
| 20 | Would You Take a Penny Doubled for 30 Days? | finans | 6 Kas |
| 21 | Your Cash Is Quietly Shrinking (enflasyon, 1990→bugün) | finans | 6 Kas |
| 22 | What $100 a Month Becomes in 30 Years | finans | 6 Kas |
| 23 | Budget in 10 Seconds: The 50/30/20 Rule | finans | 6 Kas |
| 24 | From $5,000 to a Billion: Sara Blakely's Story (Spanx) | hikâye | 6 Kas |
| 25 | Warren Buffett Bought His First Stock at 11 | hikâye | 5 Kas |
| 26 | Henry Ford Failed Twice Before the Model T | hikâye | 5 Kas |
| 27 | Rejected Again and Again: Jack Ma's Story | hikâye | 5 Kas |
| 28 | Does $5 a Day Really Add Up? | finans | 5 Kas |
| 29 | From Garbage Bags to $5.7 Billion: Mark Cuban | hikâye | 5 Kas |
| 30 | Elon Musk's First Company Was Not Tesla (Zip2) | hikâye | 4 Kas |
| 31 | From Poverty to Billionaire: Oprah Winfrey | hikâye | 4 Kas |
| 32 | Started at 52? Ray Kroc and McDonald's | hikâye | ≤4 Kas |
| 33 | Can Money Double Itself? The Rule of 72 | finans | ≤4 Kas |
| 34 | Walt Disney Went Bankrupt First | hikâye | ≤4 Kas |
| 35 | Even Harry Potter Was Rejected (J.K. Rowling) | hikâye | ≤4 Kas |
| 36 | Too Old to Start? Colonel Sanders Story (KFC) | hikâye | ≤4 Kas |
| 37 | Jeff Bezos: Amazon Started in a Rented Garage | hikâye | ≤4 Kas |
| 38 | Fired From His Own Company? Steve Jobs Story | hikâye | ≤4 Kas |
| 39 | Bill Gates: The College Dropout Who Built Microsoft | hikâye | ≤4 Kas |
| 40 | Warren Buffett: Still in the Same Omaha House | hikâye | ≤4 Kas |

Kullanılmış kişiler/şirketler (kısa liste): Buffett, Jobs/Apple, Bezos/Amazon, Gates/Microsoft, Musk/Zip2, Oprah, Jack Ma/Alibaba, Mark Cuban, Henry Ford, Walt Disney, J.K. Rowling, Colonel Sanders/KFC, Ray Kroc/McDonald's, Sara Blakely/Spanx, Nike/Phil Knight, Sam Walton/Walmart, Airbnb, Dyson, Instagram, IKEA/Kamprad, Patagonia/Chouinard, Canva/Melanie Perkins, WhatsApp/Brian Acton, Zoom/Eric Yuan, Nvidia/Jensen Huang (Denny's), Starbucks/Howard Schultz (242 pitch, 217 ret), Chobani/Hamdi Ulukaya (Kraft fabrikası, %10 hisse), HP/Hewlett & Packard ($538 garaj), Dell/Michael Dell ($1,000 yurt odası, 27 yaşında Fortune 500), Slack/Stewart Butterfield (Glitch oyunu, Salesforce $27.7B), Mailchimp/Ben Chestnut (bootstrapped, Intuit $12B), Shopify/Tobi Lütke (Snowdevil snowboard mağazası, 2025 GMV $378B), Dropbox/Drew Houston (unutulan USB, Jobs teklifini reddetti), Ben & Jerry's/Ben Cohen & Jerry Greenfield ($5 Penn State kursu, 1978 benzin istasyonu $12K, Unilever $326M), Hershey/Milton Hershey (1876 Philadelphia + New York başarısızlıkları, Lancaster Caramel 1900 $1M), LEGO/Ole Kirk Kristiansen (1932 ahşap oyuncak, 1942 fabrika yangını, 1958 tuğla patenti), Under Armour/Kevin Plank (1996 büyükannenin bodrumu, ilk yıl $17K, FY2026 ≈$5B), Nintendo/Fusajiro Yamauchi (1889 Kyoto hanafuda kartları, 1983 Family Computer), Yankee Candle/Mike Kittredge (1969 boya kalemi mumu, annesine Noel hediyesi, 1998 $500M), Barbie-Mattel/Ruth Handler (1945 Mattel, kızı Barbara, 1959 Toy Fair $3), Play-Doh/Kutol-McVicker-Kay Zufall (duvar kâğıdı temizleyicisi, 1956 oyuncak, 34¢ vs $1.50), Slinky/Richard & Betty James (1943 düşen yay, 1945 Gimbels 400 adet 90 dk, $1), WD-40 (1953 San Diego üç kişilik lab, 40. formül, 1958 raflarda), Bubble Wrap-Sealed Air/Fielding & Chavannes (1957 duvar kâğıdı, sera yalıtımı, IBM 1401), Kleenex/Kimberly-Clark (WWI Cellucotton gaz maskesi filtresi, 1924 soğuk krem temizleyici, sonra mendil), Monopoly-Parker Brothers/Lizzie Magie & Charles Darrow (1904 Landlord's Game patenti, 1935 Darrow satışı, Magie $500), Post-it-3M/Spencer Silver & Art Fry (1968 zayıf yapıştırıcı, 1974 ilahi kitabı ayracı, 1977 Press 'n Peel testi, 1980 ülke çapı), Velcro/George de Mestral (1940'lar köpek ve pıtrak, mikroskopta kancalar, naylon ≈8 yıl, velours+crochet), Rudolph-Montgomery Ward/Robert L. May (1939 ücretsiz kitapçık, 2.4M kopya, 1947 telif May'e, Johnny Marks şarkısı 1949 Gene Autry), Super Soaker-Larami/Lonnie Johnson (1982 ısı pompası, banyo, 1990 Power Drencher, ≈2 yılda $200M), Listerine/Joseph Lawrence & Jordan Lambert (1879 cerrahi antiseptik, Joseph Lister adı, 1895 dişçiler, 1914 reçetesiz gargara), Wrigley/William Wrigley Jr. (1891 $32, sabun → kabartma tozu → sakız, 2008 Mars $23B), Samsung/Lee Byung-chul (1938 kuru balık ve noodle ticareti, 1969 elektronik), Band-Aid-Johnson & Johnson/Earle Dickson (1920 eşinin kesikleri, 1921 18 inçlik şerit, yılda 4B+), Jacuzzi/Candido & Roy Jacuzzi (pervane ve su pompası şirketi, artritli oğul Ken için küvet pompası, 1968 jetli küvet), Gatorade/Robert Cade (1965 Florida Gators, idrar sorusu, eşinin limon önerisi, 2015'e kadar $1B+ telif), Nutella/Pietro & Michele Ferrero (1946 kakao kıtlığı, dilimlenen fındık kalıbı, 1964 yeni ad), Michelin/André & Édouard Michelin (1900 bedava sürücü rehberi, lastik satışı, 1926 restoran yıldızı), Frisbee-Wham-O/Fred Morrison (1930'lar 5¢ kek kalıbı 25¢'e, 1957 Pluto Platter, Frisbie Pie Company), Liquid Paper-Gillette/Bette Nesmith Graham (1950'ler Dallas banka sekreteri, Mistake Out, yanlış imza, $47.5M).
Kullanılmış finans fikirleri: bileşik faiz ($100/ay, $5/gün, penny doubled, Rule of 72), enflasyon (×2), 50/30/20, acil durum fonu, DCA, kredi kartı faizi, %4 kuralı, %1 ücret, 401(k) eşleşmesi, FICO, %30 kira, zammın yarısı, 72 ay araba kredisi, IRA'ya 10 yıl geç başlamak (2026 limiti $7,500), HSA'yı yatırım hesabı gibi kullanmak (2026 limiti $4,400), Sosyal Güvenlik 62 vs 70 yaşında başvuru (%70 vs %124), 30 vs 15 yıllık mortgage toplam faizi ($300K, %6,5 varsayımsal: $383K vs $170K), aktif fonlar vs S&P 500 (SPIVA Year-End 2025: 15 yıl %90, 20 yıl %93), vergi iadesi = faizsiz borç (IRS 2026 ort. iade $3,276 ≈ $273/ay, W-4 stopajı), 2027 401(k) limiti artışı ($25,500, +$1,000 → 30 yılda ≈$94K varsayımsal %7; 2027 50+ catch-up $8,500, IRA $7,500 sabit), düşük faizli tasarruf hesabı (FDIC ulusal ort. %0,38, Ekim 2026; $10K'da $38 vs varsayımsal %4'te $400), 2027 standart kesinti (IRS Rev. Proc. 2026-35: bekâr $16,600, hane reisi $24,925, evli ortak $33,200), Sosyal Güvenlik 2027 COLA (%3,6; ort. emekli aylığı $2,095→$2,170), Medicare Part B 2027 primi ($209.40/ay, +$6.50; muafiyet $292), Şükran Günü yemeği maliyeti (AFBF 2026: 10 kişi $58.63, +%6, 2022 rekoru $64.05), Şükran Günü haftasonu alışverişi (NRF 2026: ≈183M alışverişçi, Black Friday 126M, Cyber Monday 66.1M, %48 indirim için; önce bütçe), itemize etmeyenlere bağış kesintisi (2026'dan itibaren $1,000 / evli ortak $2,000 nakit; GivingTuesday), sağlık FSA'sı yıl sonu "use it or lose it" (2026 limiti $3,400, en çok $680 devir veya ek süre), RMD kaçırma cezası (73 yaş, 31 Aralık, %25 → zamanında düzeltilirse %10; $20K'da $5,000 vs $2,000), yıllık hediye vergisi istisnası (2027: $20,000/kişi, 2026 $19,000; evli çift $40K; aşınca Form 709), sermaye zararı kesintisi / tax-loss harvesting (yılda $3,000, fazlası devreder; %22 dilimde ≈$660 varsayımsal; 31 Ara, wash sale), Saver's Match (2027'den itibaren ilk $2,000'ın %50'si, en çok $1,000 devlet katkısı; bekâr $35,500'de biter; Form 8880-A), %0 uzun vadeli sermaye kazancı oranı 2027 (evli ortak $102,100, bekâr $51,050 vergilendirilebilir gelir; 2026 $98,900/$49,450), Sosyal Güvenlik kazanç testi 2027 (FRA öncesi $25,560, $1/$2; FRA yılı $67,920, $1/$3; varsayımsal $35,560 → $5,000 kesinti, FRA'da geri hesaplanır), Sosyal Güvenlik vergi tavanı 2027 ($192,300, 2026 $184,500; azami vergi $11,922.60, +$483.60), Trump Accounts $1,000 pilot katkısı (2025–2028 doğumlu, Form 4547, otomatik değil; varsayımsal %7, 18 yıl ≈ $3.4K), bahşişte vergi yok kesintisi (2025–2028, yılda en çok $25,000; $150K/$300K üstünde azalır; FICA sürer; varsayımsal $10K, %12 dilim ≈ $1,200), 65+ senior deduction (2025–2028, $6,000/kişi, evli $12,000; $75K/$150K üstü %6 azalır; varsayımsal %12 dilim ≈ $720), araba kredisi faizi kesintisi (2025–2028, yılda en çok $10,000, yeni ve ABD montajlı araç; $100K/$200K üstü azalır; varsayımsal $40K %7, %22 dilim ≈ $568), fazla mesai vergisi kesintisi (2025–2028, yılda en çok $12,500 / evli $25,000, sadece yarım ücret primi; $150K/$300K üstü azalır; FICA sürer; varsayımsal $20/saat 5 saat/hafta → $2,600, %12 dilim ≈ $312), SALT kesinti tavanı (OBBBA: $10K → 2025 $40,000, 2026 $40,400, yılda +%1, 2027 $40,804; sadece itemize; $505K üstü azalır; 2030'da $10K; varsayımsal $25K, %24 dilim ≈ $3,600), 529'dan Roth IRA'ya aktarım (ömür boyu $35,000, 15 yıl kuralı, 5 yıl katkı kuralı, yıllık IRA limiti $7,500; varsayımsal $35K %7 40 yıl ≈ $524K), kullanılmayan hediye kartları (Bankrate 2024: %43, ort. $244, ≈$27B; 5 yıl geçerlilik, 12 ay sonra ücret), unutulan abonelikler (C+R 2022: tahmin $86, gerçek $219/ay, %42 unutmuş; CNET 2026: ≈$252/yıl boşa), sahipsiz para / unclaimed property (NAUPA: ≈1/7 kişi, FY2026'da $6.1B+ iade, MissingMoney.com), talep edilmeyen EITC (≈1/5; 2026 azami $8,231, çocuksuz $664; 2023 için son gün 15 Nisan 2027), IRS Free File (uygunların ≈%3'ü kullanıyor; 2026 vergi yılı AGI sınırı $95,000; NATP ort. ücret $236), iş mil kesintisi 2027 (76.5¢/mil; 2026 72.5¢ ve 76¢; 10,000 mil → $7,650), iki IRA yılının çakışması (1 Oca–15 Nis 2027: 2026 + 2027 = $15,000; 50+ $17,200), Child Tax Credit 2027 ($2,300/çocuk, iade edilebilir $1,800; 2026 $2,200; $200K/$400K üstü azalır), 1099-NEC eşiği ve yan gelir ($600→$2,000, 2026 ödemeleri; net $400+ beyanname; $1,500 kâr ≈ $212 SE vergisi).

**Yeni konu ekleyince bu tabloya satır ekle.**

---

## 5. Senaryo ve kanca kuralları

- Süre **19–23 sn** (`mk.py` dışına çıkarsa hata verir). 4 sahne: `hook → stat/bars → stat/bars → cta`.
- Her sahnede tek bir fikir; `say` metni 1–2 kısa cümle. Sahne süresi = ses süresi + 0,7 sn.
- **Kanca (hook):** ilk sahne 2–3 sn; sayı, soru ya da şaşırtıcı iddia. Başlık ≤ ~7 kelime.
  Örnekler: "He failed 5,126 times", "13 employees. $1 billion.", "Got a raise? Do this first.", "A tiny 1% fee can cost you $187K".
- Ekrandaki büyük rakam ile konuşmadaki rakam aynı olmalı.
- **CTA:** tek satır ders + "Follow for more money math" (finans) / "Follow for more money tips" / "Follow for more founder stories" (hikâye).
- Rakamlar konuşmada okunacak gibi yazılır ("nineteen forty three", "fifteen hundred"); TTS "$1,500" gibi biçimleri bazen yanlış okur.
- "Guaranteed", "you will get rich" gibi vaatler yok.

## 6. Ses

- Kokoro v1.0 (ONNX), ses **`am_michael`**, dil `en-us`, hız 1.0, 24 kHz.
- Her sahne ayrı TTS; sesler sahne başlangıçlarına yerleştirilip birleştirilir.
- Kokoro kelime zamanı vermez; altyazı zamanlaması kelime uzunluğuna göre orantılı dağıtılır.
- Müzik yok.

## 7. Görsel stil ve grafikler

- 1080×1920, 30 fps.
- Arka plan: koyu zemin üstünde bulanık renkli lekeler (mavi, mor, yeşil, turuncu, kırmızı), yavaşça kayar. Renk düzeni video adından türetilir (her video farklı, ama tekrar render'da aynı).
- Üstte sarı (#FFD228) ilerleme çubuğu.
- Font: Poppins Bold (başlık/rakam/altyazı), Poppins Medium (alt metin).
- Altyazı: y≈1450'de, 4 kelimelik gruplar, sahne sınırını aşmaz; okunan kelime **sarı**, geçmişler **beyaz**, gelecekler **gri**; siyah kontur.
- Sahne tipleri (spec alanları `tools/mk.py` başında ve `tools/specs/TEMPLATE.json`'da):
  - `hook`: büyük sarı başlık + alt satır.
  - `stat`: dev sarı rakam (`count` verilirse 0'dan sayar) + açıklama.
  - `bars`: çubuk grafik; `hl` = sarı vurgulanacak çubuk (asıl mesaj olan çubuk), diğerleri mavi. Çubuk sayısı 2–5; etiketler kısa ("On-time pay", "Debt owed").
  - `cta`: beyaz başlık + alt satır.
- Yazılar otomatik küçülür; sığmazsa `mk.py` "TEXT DOES NOT FIT" der.

## 8. Render

```bash
. .venv/bin/activate
python3 tools/mk.py tools/specs/spec_<ad>.json -o out
```
Çıktı: `out/vidNEW7_<ad>.mp4` (H.264 CRF 20 + AAC 160k, faststart), `out/stills_<ad>/still_<n>_<tip>.png` (her sahnenin %80'inden bir kare), `out/sheet_<ad>.png` (yan yana özet).
Çıkış kodu: 0 = tamam, 2 = kontrol hatası (süre veya sığmayan yazı).

## 9. Kare kontrolü (yüklemeden önce zorunlu)

`out/sheet_<ad>.png` dosyasına **bakılır**:
- Hiçbir yazı kenara taşmıyor / kesilmiyor, satırlar üst üste binmiyor.
- Rakamlar ve etiketler doğru, yazım hatası yok.
- Grafik doğru çubuğu vurguluyor; çubuk etiketleri okunuyor.
- Altyazı başka sahnenin kelimelerini göstermiyor.
- Süre 19–23 sn (`ffprobe -v error -show_entries format=duration -of csv=p=0 out/vidNEW7_<ad>.mp4`).
Sorun varsa metni kısalt / font sığdır, yeniden render et.

## 10. Başlık, açıklama, hashtag

- **Başlık** (İngilizce, ≤ ~60 karakter, merak uyandıran): "He Started IKEA at 17", "What Really Builds Your Credit Score?", "A 1% Fee Can Cost You $187,000".
- **Açıklama**: 1–2 cümlelik olgu özeti (rakamlar + yıl) → finans videosunda `Educational only, not financial advice.` → **3 hashtag**, sonda bir boşluk:
  1. konuya özel (`#ikea`, `#401k`, `#creditscore`, `#jamesdyson`)
  2. orta hacimli niş (`#personalfinance`, `#entrepreneur`, `#startup`, `#savingmoney`)
  3. `#shorts`
  Çok genel etiketlerden kaçın (`#money`, `#millionaire`). Hashtag yazımını kontrol et (eski hata: `#rulof72`).
- Hipotetik hesaplarda açıklamada "hypothetical" geçsin; plan/oran değişkense "plans vary".

`videos/YYYY-MM-DD/meta.json` (onay ve yükleme için):
```json
[
  {"file": "vidNEW7_raisehalf.mp4", "title": "...", "description": "... #savingmoney #personalfinance #shorts ",
   "schedule_istanbul": "2026-11-13 20:00", "sources": ["https://..."]},
  {"file": "...", "title": "...", "description": "...", "schedule_istanbul": "2026-11-14 01:00", "sources": ["..."]}
]
```

## 11. Studio yükleme (yalnızca kullanıcı onayından sonra, ayrı adım)

Yükleme yerleşik tarayıcıyla (Claude masaüstü uygulaması) yapılır:
1. **Doğru hesap/kanal:** tarayıcı çoğu zaman başka hesapta kalır (Studio 403 "izniniz yok" verir). `youtube.com/account` → `#avatar-btn` → "Hesap değiştir" (İngilizce arayüzde "Switch account") → **Millioner_lifestyle**. Pencere dar ise genişliği 1280 yap. Gizli panelde sayfa geç yüklenir; 5 sn bekleyip tekrar dene. Başka bir sohbet/kanal aynı anda yükleme yapıyorsa bekle.
2. `https://studio.youtube.com/channel/UCRiUNFDXh38P3qsO2DO9lfQ/videos/upload?d=ud`
3. Dosyayı GitHub'dan ver (dosya seçme penceresi gerekmez):
   ```js
   const url='https://raw.githubusercontent.com/spR1nt23/millioner-videos/main/videos/<TARIH>/<DOSYA>.mp4';
   const b=await (await fetch(url,{cache:'no-store'})).blob();
   const inp=document.querySelector('ytcp-uploads-file-picker input[type=file]');
   const dt=new DataTransfer(); dt.items.add(new File([b],'<DOSYA>.mp4',{type:'video/mp4'}));
   inp.files=dt.files; inp.dispatchEvent(new Event('change',{bubbles:true}));
   ```
   Videolar tek tek; yükleme bitmeden sayfadan ayrılma; Escape'e basma.
4. Başlık ve açıklama kutusuna tıkla → Ctrl+A → yaz (meta.json'dan).
5. Kitle: **"Hayır, çocuklara özel değil"** (`tp-yt-paper-radio-button[name=VIDEO_MADE_FOR_KIDS_NOT_MFK]`).
6. `#next-button` ×3 → Görünürlük → **Planlayın** (`#second-container-expand-button`).
7. **Tarih:** takvim kutusuna tıkla, günü takvimden seç.
   **Saat:** yazarak değişmez. `#time-of-day-container input` için focus+click → 1,5 sn bekle → listedeki `tp-yt-paper-item` ("20:00" / "01:00") tıkla → input değerini kontrol et. Saat dilimi İstanbul (GMT+3).
8. `#done-button` (Planla) → "Video planlandı … tarihinde" görülmeli.
9. Sonda Shorts listesinde hepsi **Planlandı**, açıklamalar dolu, tarih/saat doğru.
- Oynatma listesi kullanılmıyor. Ücretli tanıtım yok. Yapay zekâ ile değiştirilmiş içerik sorusu: varsayılan.
- Doğrulanmamış kanalda günlük yükleme sınırı düşüktür (Studio → Ayarlar → Kanal → Özellik uygunluğu ile telefon doğrulaması önerilir).
- Silme, kanal ayarı değiştirme, hemen herkese açık yayınlama gibi geri alınamaz işler **kullanıcıya sorulmadan yapılmaz.**

## 12. Notlar / durum

- 13 Kas 2026 itibarıyla 9–12 Kas videoları 0–2 izlenmede; YouTube dağıtım yapmıyor. Denenebilecekler: ilk 1 sn'de soru soran daha sert kancalar, 10–15 sn'lik daha kısa videolar, tekrar eden seri formatı ("Founder at 17" vb.). Değişiklik kullanıcıyla konuşularak yapılır.
- Eski çıktı adı kuralı `vidNEW7_<ad>.mp4` korunuyor.
