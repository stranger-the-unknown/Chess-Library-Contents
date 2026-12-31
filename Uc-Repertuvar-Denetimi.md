# Üç repertuvar aynı tahtada
**31 Aralık 2026 · Chess Library 11.7.0**

Beyazla ilk tercihin **1.c4**. Siyahla **1.e4 c5**, **1.d4 Nf6**, **1.c4 Nf6** ve **1.Nf3 Nf6** üzerinden başla. Aynı piyon yapısını tanımak yardımcı olur. Hamle sırasını değiştirirken özellikle d4 ve e4 sürüşlerinin mümkün olup olmadığını yeniden kontrol et.

## Neyi çalışmalı?

1. Önce aşağıdaki beş ortak soru konumunu tahtada kur. Siyahın cevabını kendin bul, sonra iki kitaptaki açıklamayı karşılaştır.
2. Siyahla karşılaştığın yan yollar için ek kitabın 1–2. derslerini Sicilya, 3–4. derslerini 1.d4, 5–6. derslerini 1.c4, 7–8. derslerini 1.Nf3 ile birlikte kullan. Son iki ders beyazla 1.c4 sonrasındaki sapmalar için.
3. Son bölümdeki kısa örnekleri oynadığın partilere göre seç. Örneğin 1.c4 g6 2.Nf3 c5 ile 1.c4 c5 2.Nf3 g6 aynı konuma ulaşır. İki sırada da 3.d4 cxd4 fikrini birlikte çalış.

| Kod | Kitap | Ders | Soru | Yarım hamle |
|---|---|---:|---:|---:|
| S | Sicilya | 116 | 1.607 | 14.362 |
| K | Şah Hint · Merkezden Şaha | 93 | 5.704 | 26.430 |
| E | İngiliz · Bir Tempo Fazlası | 96 | 3.091 | 49.461 |
| X | Üç Repertuvar · İkinci Hamlede | 10 | 64 | 528 |
| **Toplam** | | **315** | **10.466** | **90.781** |

Kodun yanındaki sayı kitabın başından itibaren ders sırasını gösterir. E81, İngiliz kitabındaki siyah ekinin başlangıcıdır. Aynı konum birden fazla derste bulunabilir. Tablolardaki adresler örnek bir eşleşme verir. Bir ders konuma farklı hamle sırasıyla ulaşabilir.

## Aynı konumda iki ayrı cevap

Üç ana kitapta 78.245 farklı konum saptandı. Bunların 535’i yalnız İngiliz ve Şah Hint, 139’u yalnız İngiliz ve Sicilya, 2’si üç kitap arasında ortak. Karşılaştırmada taşların konumu, sıra, rok hakları ve yasal geçerken alma olanağı dikkate alındı. Hamle sayacı dikkate alınmadı.

Ortak 24 soru konumunun 19'unda cevap kümeleri aynı. İkisinde kısmen örtüşüyor, üçünde tamamen ayrılıyor. Aşağıdaki beş durumda ilk çalışma için tek bir tercih belirledim. Bu tercihleri yaparken dersin amacını ve sonraki hamleleri birlikte değerlendirdim. Özgün derslerdeki alternatifler korundu.

### 1. d6 piyonunun görevi · K43 ve E82

`1.d4 Nf6 2.c4 g6 3.Nc3 Bg7 4.g3 O-O 5.Bg2 d6 6.Nf3 Nbd7 7.O-O e5 8.dxe5`

İlk tercih **8...dxe5**. d6 karesi boşalır, d hattındaki baskının niteliği değişir. K43’teki **8...Nxe5** de oynanabilir. Bu defa d7 atı yoldan çekildiğinden 9.Nxe5 dxe5 10.Qxd8 Rxd8 ile vezirsiz oyunu ayrıca incele. Hemen piyonla alırsan d7’deki at vezir yolunu hâlâ kapatır.

### 2. Merkezi ne zaman açmalı? · K43–45, E82 ve E92

`1.d4 Nf6 2.c4 g6 3.Nc3 Bg7 4.g3 O-O 5.Bg2 d6 6.Nf3 Nbd7 7.O-O e5 8.h3 c6 9.e4`

**9...exd4 10.Nxd4 Re8** ile başla. e4 piyonu e hattında hedef olur. **9...a5** b4 genişlemesini sınırlar. **9...Qb6** seçiyorsan 10.c5 sürüşünü de hesapla. Vezirin konumu, aynı sürüşün tempo kazanıp kazanmadığını değiştirir.

### 3. Alan mı, taş etkinliği mi? · K43 ve E92

`1.d4 Nf6 2.c4 g6 3.Nc3 Bg7 4.g3 O-O 5.Bg2 d6 6.Nf3 Nbd7 7.O-O e5 8.h3 c6 9.e4 exd4 10.Nxd4 Re8 11.Re1 Nc5 12.Bf4`

İlk turda **12...a5** ile b4’ü denetle. **12...Ne6** seçeneğinde 13.Nxe6 Bxe6 14.Bxd6 Bxc4 dizisini tahtada oyna. d6 piyonunun düşmesiyle hesabı bitirirsen c4’teki karşılığı kaçırırsın.

### 4. Hata alıştırması · K82 ve E92

`1.d4 Nf6 2.c4 g6 3.Nc3 Bg7 4.g3 O-O 5.Bg2 d6 6.Nf3 Nbd7 7.O-O e5 8.Be3 Re8 9.dxe5`

**9...dxe5** oyna. K82’deki **9...Nxe5?!** bir hata deneyi. 10.Nxe5 Rxe5 11.Qd2 Re8 12.Rad1 sonrasında d6 piyonu hedef olur. İlk örnekten önemli fark, siyah kalenin e8’e gelmiş olması. At değişiminden sonra kaleyle geri almanın maliyetini gör.

### 5. Panno’ya iki yol · K83 ve E83

`1.c4 Nf6 2.g3 g6 3.Bg2 Bg7 4.Nf3 O-O 5.O-O`

Pratik tercih **5...d6**. 6.Nc3 Nc6 ile **5...Nc6 6.Nc3 d6** aynı tahtayı verir. 7.d4 a6 ile Panno düzenine geçebilirsin. Beyaz arada farklı bir hamle yaparsa bu eşleşmeyi yeniden kontrol et.

## Örnek oyunlarla çapraz kontrol

Soru dışında da aynı konuma farklı devamlar eklenebiliyor. Aşağıdaki 17 durumda kitapta görülen hamleleri, çalışma rolünden ayırarak oku. Özellikle Sicilya örneğinde beyazın seçimi rakibin olası hamlesidir. Bu, 1.c4 ile başlayan beyaz repertuvarını değiştirmez.

| Başlangıç | Ders ve hamle | Çalışma notu |
|---|---|---|
| 1.e4 | S1–116 ve E85 1...c5, K49–50 1...d6 | Siyahla 1...c5. Şah Hint'teki başka girişler hamle sırasını anlatır. |
| 1.e4 c5 | S1 2.d4, S19 2.f4, S22 2.Qf3, S22 2.a3, S23 2.d3, S23 2.b3, E1 2.Nf3, E2 2.Nc3, E35 2.Nf3 | Beyazın seçeneklerini rakip hazırlığı olarak incele. |
| 1.e4 c5 2.Nc3 d6 3.g3 Nc6 4.Bg2 g6 5.d3 Bg7 | S17 6.Be3, E2 6.f4 | Beyazın seçeneklerini rakip hazırlığı olarak incele. |
| 1.e4 c5 2.Nc3 d6 3.g3 Nc6 4.Bg2 g6 5.d3 Bg7 6.f4 Nf6 7.Nf3 O-O 8.O-O Rb8 9.h3 b5 10.a3 a5 11.Be3 | S16 11...b4, E96 11...Nd7 | S16’daki ...b4 ile atı kovmayı ve ...Nd7 ile gelişimi karşılaştır. |
| 1.e4 c5 2.Nc3 Nc6 | S18 3.Nf3, S77 3.d3, E2 3.g3 | Beyazın seçeneklerini rakip hazırlığı olarak incele. |
| 1.e4 c5 2.Nc3 Nc6 3.g3 g6 | S78 4.Nge2, E2 4.Bg2 | Beyazın seçeneklerini rakip hazırlığı olarak incele. |
| 1.e4 c5 2.Nc3 d6 3.g3 Nc6 4.Bg2 g6 5.d3 Bg7 6.f4 e6 7.Nf3 Nge7 8.O-O O-O 9.Be3 b5 10.Nxb5 Rb8 11.c4 a6 12.Nc3 Rxb2 13.Qc1 Rb7 14.Qd2 | S18 14...Qa5, E90 14...Nd4, E96 14...Nd4 | S18’deki ...Qa5 ile ...Nd4 arasındaki farkı taş değişiminden sonra değerlendir. |
| 1.d4 Nf6 2.c4 g6 3.Nc3 Bg7 4.e4 d6 5.Nf3 O-O 6.Be2 e5 7.Be3 | K39 7...exd4, K72 7...exd4, K72 7...Ng4, K86 7...Ng4, E81 7...Qe7 | Merkezde almanın ve önce atı oynatmanın sonuçlarını karşılaştır. |
| 1.d4 Nf6 2.c4 g6 3.Nc3 Bg7 4.e4 d6 5.Be2 O-O 6.Be3 | K39 6...Ng4, K39 6...e5, K39 6...c5, K86 6...c5, E81 6...a5, E82 6...a5 | Öncelik 6...c5. 6...Ng4?? 7.Bxg4 Bxg4 8.Qxg4 ile taş kaybını tahtada gör. |
| 1.d4 Nf6 2.c4 g6 3.Nf3 Bg7 4.g3 O-O 5.Bg2 d6 6.O-O Nc6 7.Nc3 e5 8.d5 Ne7 9.e4 | K42 9...a5, E82 9...h6 | ...a5 ile b4’e, ...h6 ile g5’e müdahale ediyorsun. |
| 1.d4 Nf6 2.c4 g6 3.Nc3 Bg7 4.g3 O-O 5.Bg2 d6 6.Nf3 Nbd7 7.O-O e5 8.d5 Nc5 9.b4 Nfe4 10.Nxe4 Nxe4 11.Bb2 a5 12.a3 f5 13.c5 | K42 13...Nf6, E81 13...axb4 | Kanatta alırsan hangi hat açılıyor? Atı geri getirirsen hangi kare korunuyor? |
| 1.d4 Nf6 2.c4 g6 3.Nc3 Bg7 4.g3 O-O 5.Bg2 d6 6.Nf3 Nbd7 7.O-O e5 8.e4 c6 9.Re1 exd4 10.Nxd4 Ng4 11.Rf1 | K43 11...Qa5, E92 11...Nc5, E95 11...Nc5 | Vezir baskısıyla atın c5’e gelmesinin hedeflerini karşılaştır. |
| 1.d4 Nf6 2.Nf3 g6 3.g3 Bg7 4.Bg2 O-O 5.O-O d6 6.Re1 Nbd7 7.e4 e5 8.d5 Nc5 9.Nc3 a5 10.a3 Bd7 11.Bd2 c6 12.Bg5 | K59 12...Qc7, E83 12...h6 | ...h6 ile g5’teki fili sorgulamak mı, ...Qc7 ile merkezi desteklemek mi? |
| 1.d4 Nf6 2.c4 g6 3.Nf3 Bg7 4.e3 O-O 5.Be2 | K60 5...c5, E82 5...d6 | ...c5 ile merkeze hemen dokunmayı ve ...d6 hazırlığını karşılaştır. |
| 1.d4 Nf6 2.c4 g6 3.Nc3 Bg7 4.Nf3 O-O 5.e3 d6 6.Be2 | K60 6...Nbd7, E82 6...Bf5, E88 6...e5 | Filin c8’den çıkış yoluna ve ...e5 zamanlamasına bak. |
| 1.d4 Nf6 2.c4 g6 3.Nf3 Bg7 4.g3 O-O 5.Bg2 d6 6.O-O Nc6 7.Nc3 a6 8.d5 Na5 9.Nd2 | K83 9...c5, E93 9...e6, E96 9...e6 | ...c5 ve ...e6 planlarını karşılaştırırken b4’ü hesapla. |
| 1.c4 | K7 1...g6, E81 1...Nf6, E82 1...Nf6 | İki gelişim sırasının aynı konuma ulaşıp ulaşmadığını izle. |

## İlk hamle başvuru tabloları

Beyazın 20 yasal ilk hamlesine siyah, 1.c4’e karşı siyahın 20 yasal ilk hamlesine beyaz için birer cevap var. Dört ana girişte beyazın yasal ikinci hamleleri sırasıyla 30, 28, 22 ve 22 seçenek veriyor. Bunların 56’sı için ek kitapta doğrudan devam hazırlandı. Böylece bu dört girişte 102 seçeneğin tamamına karşı oynanabilir bir cevap bulunuyor. Bunlar ilk karar için yol gösterir. Her olası üçüncü hamleye karşı tam bir ders olduğu anlamına gelmez.

### Siyahla ilk cevap

| Rakip | Cevabın | Ders |
|---|---|---|
| 1.a3 | **1...Nf6** | E88 |
| 1.b3 | **1...e5** | E86 |
| 1.c3 | **1...Nf6** | E88 |
| 1.d3 | **1...Nf6** | E85 |
| 1.e3 | **1...Nf6** | E88 |
| 1.f3 | **1...d5** | E88 |
| 1.g3 | **1...Nf6** | E85 |
| 1.h3 | **1...Nf6** | E88 |
| 1.a4 | **1...Nf6** | E88 |
| 1.b4 | **1...e5** | E87 |
| 1.c4 | **1...Nf6** | E81 |
| 1.d4 | **1...Nf6** | K1 |
| 1.e4 | **1...c5** | S1 |
| 1.f4 | **1...Nf6** | E86 |
| 1.g4 | **1...d5** | E88 |
| 1.h4 | **1...Nf6** | E88 |
| 1.Na3 | **1...Nf6** | E88 |
| 1.Nc3 | **1...c5** | E87 |
| 1.Nf3 | **1...Nf6** | E83 |
| 1.Nh3 | **1...Nf6** | E88 |

### Beyazla 1.c4 sonrası

| Rakip | Cevabın | Ders |
|---|---|---|
| 1...a6 | **2.Nc3** | E79 |
| 1...b6 | **2.Nc3** | E75 |
| 1...c6 | **2.Nf3** | E63 |
| 1...d6 | **2.Nc3** | E37 |
| 1...e6 | **2.g3** | E53 |
| 1...f6 | **2.d4** | E80 |
| 1...g6 | **2.g3** | E16 |
| 1...h6 | **2.d4** | E80 |
| 1...a5 | **2.Nc3** | E79 |
| 1...b5 | **2.cxb5** | E77 |
| 1...c5 | **2.Nc3** | E23 |
| 1...d5 | **2.cxd5** | E74 |
| 1...e5 | **2.Nc3** | E1 |
| 1...f5 | **2.g3** | E70 |
| 1...g5 | **2.d4** | E78 |
| 1...h5 | **2.d4** | E80 |
| 1...Na6 | **2.d4** | E80 |
| 1...Nc6 | **2.Nc3** | E76 |
| 1...Nf6 | **2.g3** | E3 |
| 1...Nh6 | **2.d4** | E80 |

### 1.e4 c5

| Rakip | Cevabın | Ders |
|---|---|---|
| 2.a3 | **2...e6** | S22 |
| 2.b3 | **2...Nc6** | S23 |
| 2.c3 | **2...d5** | S1 |
| 2.d3 | **2...Nc6** | S23 |
| 2.f3 | **2...d5** | X1 |
| 2.g3 | **2...Nc6** | S23 |
| 2.h3 | **2...d6** | X1 |
| 2.e5 | **2...Nc6** | X1 |
| 2.a4 | **2...Nc6** | X1 |
| 2.b4 | **2...cxb4** | S21 |
| 2.c4 | **2...Nc6** | X1 |
| 2.d4 | **2...cxd4** | S10 |
| 2.f4 | **2...d5** | S19 |
| 2.g4 | **2...d5** | X1 |
| 2.h4 | **2...Nc6** | X1 |
| 2.Na3 | **2...Nc6** | X1 |
| 2.Nc3 | **2...d6** | S16 |
| 2.Ne2 | **2...d6** | S24 |
| 2.Nf3 | **2...d6** | S2 |
| 2.Nh3 | **2...Nc6** | X1 |
| 2.Be2 | **2...Nc6** | X2 |
| 2.Bd3 | **2...Nc6** | X2 |
| 2.Bc4 | **2...e6** | S20 |
| 2.Bb5 | **2...a6** | X2 |
| 2.Ba6 | **2...Nxa6** | X2 |
| 2.Qe2 | **2...Nc6** | X2 |
| 2.Qf3 | **2...Nc6** | S22 |
| 2.Qg4 | **2...Nf6** | X2 |
| 2.Qh5 | **2...Nc6** | S22 |
| 2.Ke2 | **2...Nf6** | X2 |

### 1.d4 Nf6

| Rakip | Cevabın | Ders |
|---|---|---|
| 2.a3 | **2...g6** | E88 |
| 2.b3 | **2...g6** | X3 |
| 2.c3 | **2...g6** | E88 |
| 2.e3 | **2...g6** | E88 |
| 2.f3 | **2...d5** | X3 |
| 2.g3 | **2...g6** | K59 |
| 2.h3 | **2...d5** | X3 |
| 2.d5 | **2...e6** | X3 |
| 2.a4 | **2...g6** | E88 |
| 2.b4 | **2...d5** | X3 |
| 2.c4 | **2...g6** | K1 |
| 2.e4 | **2...Nxe4** | X3 |
| 2.f4 | **2...d5** | X3 |
| 2.g4 | **2...Nxg4** | X3 |
| 2.h4 | **2...d5** | E88 |
| 2.Nd2 | **2...g6** | K92 |
| 2.Na3 | **2...d5** | X4 |
| 2.Nc3 | **2...g6** | K48 |
| 2.Nf3 | **2...g6** | K47 |
| 2.Nh3 | **2...d5** | E88 |
| 2.Bd2 | **2...g6** | X4 |
| 2.Be3 | **2...g6** | X4 |
| 2.Bf4 | **2...g6** | K46 |
| 2.Bg5 | **2...g6** | K51 |
| 2.Bh6 | **2...gxh6** | X4 |
| 2.Qd2 | **2...d5** | X4 |
| 2.Qd3 | **2...d5** | X4 |
| 2.Kd2 | **2...c5** | X4 |

### 1.c4 Nf6

| Rakip | Cevabın | Ders |
|---|---|---|
| 2.a3 | **2...c5** | X5 |
| 2.b3 | **2...g6** | E82 |
| 2.d3 | **2...g6** | E82 |
| 2.e3 | **2...g6** | E82 |
| 2.f3 | **2...e5** | X5 |
| 2.g3 | **2...g6** | E3 |
| 2.h3 | **2...e5** | X5 |
| 2.c5 | **2...e5** | X5 |
| 2.a4 | **2...e5** | X5 |
| 2.b4 | **2...d5** | E82 |
| 2.d4 | **2...g6** | E42 |
| 2.e4 | **2...Nxe4** | E82 |
| 2.f4 | **2...g6** | X5 |
| 2.g4 | **2...Nxg4** | X5 |
| 2.h4 | **2...e5** | X5 |
| 2.Na3 | **2...g6** | E88 |
| 2.Nc3 | **2...g6** | E18 |
| 2.Nf3 | **2...g6** | E83 |
| 2.Nh3 | **2...e5** | X5 |
| 2.Qc2 | **2...e5** | X6 |
| 2.Qb3 | **2...c5** | X6 |
| 2.Qa4 | **2...c5** | X6 |

### 1.Nf3 Nf6

| Rakip | Cevabın | Ders |
|---|---|---|
| 2.a3 | **2...g6** | X7 |
| 2.b3 | **2...g6** | E84 |
| 2.c3 | **2...g6** | X7 |
| 2.d3 | **2...g6** | E84 |
| 2.e3 | **2...g6** | E84 |
| 2.g3 | **2...g6** | E45 |
| 2.h3 | **2...d5** | X7 |
| 2.a4 | **2...c5** | X7 |
| 2.b4 | **2...d5** | E84 |
| 2.c4 | **2...g6** | E83 |
| 2.d4 | **2...g6** | E83 |
| 2.e4 | **2...Nxe4** | E84 |
| 2.g4 | **2...Nxg4** | X7 |
| 2.h4 | **2...d5** | X7 |
| 2.Na3 | **2...c5** | X7 |
| 2.Nc3 | **2...d5** | E84 |
| 2.Ng1 | **2...e5** | X8 |
| 2.Nd4 | **2...e5** | X8 |
| 2.Nh4 | **2...e5** | X8 |
| 2.Ne5 | **2...d6** | X8 |
| 2.Ng5 | **2...e5** | X8 |
| 2.Rg1 | **2...d5** | X8 |

## Sonraki çalışma listesi

İlk 1–6 yarım hamleden seçilen 136 konumda yerel Stockfish ile üçer aday incelendi. 28.000 düğümlük ilk taramada çoklu varyant çıktısından alınan adaylar arama sırasında değişebilir. Bu liste kesin bir güç sıralaması veya oynanma sıklığı ölçümü değildir.

408 yolun 214’ü doğrudan, 31’i başka bir hamle sırasıyla kitaplara bağlandı. Kalan 163 yolun 10’u ek kitapla karşılandı. Aşağıdaki **153 yol, 152 farklı konuma** çıkıyor. Bunlar için 60.000 düğümlük kısa motor aramasından örnek devamlar alındı ve hamlelerin yasallığı kontrol edildi. Bu örnekler yalnız raporda yer alıyor. Her satır yeni bir ders gerektirmiyor. Bazı konumlar repertuvarda seçmediğin bir ara hamleye bağlı olabilir.

Önce kendi maçında karşılaştığın satırı bul. Çalışma tahtasında soldaki son hamleye gelince sağ sütunu kapatıp bir aday seç. Sonra öneriyi ayrı varyant olarak oyna ve konumu tanıdığın bir yapıya bağlayıp bağlayamadığını kontrol et.

| No | Hamle sırası | Kısa aday devam |
|---:|---|---|
| 1 | 1.c4 g6 2.Nf3 c5 | 3.d4 cxd4 |
| 2 | 1.c4 g6 2.Nf3 d6 | 3.d4 Bg7 4.Nc3 c5 |
| 3 | 1.c4 c5 2.g3 Nc6 | 3.Bg2 g6 |
| 4 | 1.c4 c5 2.Nf3 g6 | 3.d4 cxd4 |
| 5 | 1.c4 c5 2.Nf3 e6 | 3.g3 Nf6 4.Bg2 d5 |
| 6 | 1.c4 e6 2.g3 a5 | 3.d4 Nf6 4.Bg2 d5 |
| 7 | 1.c4 c6 2.Nf3 a6 | 3.g3 Nf6 |
| 8 | 1.c4 e6 2.Nc3 Nf6 | 3.e4 c5 |
| 9 | 1.c4 e6 2.Nc3 e5 | 3.Nf3 Nc6 |
| 10 | 1.c4 e6 2.Nc3 d5 | 3.d4 Nf6 4.Bg5 Be7 |
| 11 | 1.c4 b6 2.Nc3 c5 | 3.e3 e6 4.d4 cxd4 |
| 12 | 1.c4 c5 2.d4 cxd4 | 3.Qxd4 Nf6 4.Nc3 Nc6 |
| 13 | 1.c4 c5 2.d4 e6 | 3.d5 Nf6 |
| 14 | 1.c4 c5 2.d4 d6 | 3.d5 g6 4.e4 Nf6 |
| 15 | 1.c4 g5 2.Nc3 c5 | 3.d4 Bg7 4.dxc5 Bxc3+ |
| 16 | 1.c4 g5 2.Nc3 h6 | 3.d4 d6 4.h4 g4 |
| 17 | 1.c4 a5 2.Nc3 Nc6 | 3.d4 e5 4.d5 Nb8 |
| 18 | 1.c4 a5 2.Nc3 c5 | 3.Nf3 Nc6 |
| 19 | 1.c4 h6 2.d4 e6 | 3.Nc3 d5 |
| 20 | 1.c4 h6 2.d4 c5 | 3.d5 d6 4.e4 g6 |
| 21 | 1.c4 h6 2.d4 c6 | 3.e4 d5 |
| 22 | 1.c4 f6 2.d4 f5 | 3.Bg5 d6 4.e3 |
| 23 | 1.c4 f6 2.d4 d6 | 3.Nc3 e5 4.Nf3 c5 |
| 24 | 1.c4 Na6 2.d4 d6 | 3.Nc3 Nf6 |
| 25 | 1.c4 Na6 2.d4 g6 | 3.Nc3 Nf6 |
| 26 | 1.c4 Na6 2.d4 Nf6 | 3.Nc3 d6 4.e4 g6 |
| 27 | 1.c4 Nh6 2.d4 d6 | 3.Nf3 g6 4.Nc3 Bg7 |
| 28 | 1.e4 c5 2.d4 cxd4 3.Ne2 | 3...Nf6 4.Qxd4 |
| 29 | 1.e4 c5 2.c3 d5 3.d4 | 3...dxe4 4.dxc5 Qxd1+ 5.Kxd1 |
| 30 | 1.e4 c5 2.Nc3 d6 3.d4 | 3...cxd4 4.Qxd4 |
| 31 | 1.e4 c5 2.Nc3 Nc6 3.Be2 | 3...g6 4.Nf3 Bg7 5.O-O |
| 32 | 1.e4 c5 2.Bc4 e6 3.Nc3 | 3...a6 4.a4 Nf6 5.Qe2 |
| 33 | 1.e4 c5 2.Qh5 Nc6 3.Qe2 | 3...g6 4.Nf3 |
| 34 | 1.e4 c5 2.Qh5 Nc6 3.Nc3 | 3...e6 4.Qd1 |
| 35 | 1.e4 c5 2.Ne2 d6 3.c4 | 3...e5 4.d3 Nc6 5.Nbc3 |
| 36 | 1.e4 c5 2.Nf3 Nc6 3.Bb5 | 3...g6 4.O-O |
| 37 | 1.d4 Nf6 2.Bf4 g6 3.h4 | 3...Bg7 4.Nc3 |
| 38 | 1.d4 Nf6 2.Nc3 g6 3.f3 | 3...d5 4.e4 dxe4 5.fxe4 |
| 39 | 1.d4 Nf6 2.Bg5 g6 3.e3 | 3...Bg7 4.c3 a5 5.Nf3 |
| 40 | 1.d4 Nf6 2.Bg5 g6 3.Nd2 | 3...d5 4.c3 |
| 41 | 1.d4 Nf6 2.Bg5 Ne4 3.Bc1 | 3...d5 4.Nd2 |
| 42 | 1.d4 Nf6 2.Bg5 Ne4 3.Be3 | 3...d5 4.Nf3 c5 5.dxc5 |
| 43 | 1.d4 Nf6 2.Bg5 d5 3.g3 | 3...c5 4.Bxf6 |
| 44 | 1.d4 Nf6 2.Bg5 d5 3.c4 | 3...Ne4 4.Bd2 e5 5.e3 |
| 45 | 1.d4 Nf6 2.Bg5 d5 3.Nf3 | 3...Ne4 4.Bh4 |
| 46 | 1.Nf3 Nf6 2.g3 g6 3.e3 | 3...c5 4.c4 Bg7 5.Bg2 |
| 47 | 1.d4 Nf6 2.c4 d6 3.Nf3 | 3...g6 4.Nc3 |
| 48 | 1.d4 Nf6 2.c4 d6 3.Qa4+ | 3...Bd7 4.Qb3 |
| 49 | 1.d4 Nf6 2.Nd2 g6 3.e4 | 3...Bg7 4.Ngf3 O-O 5.Bd3 |
| 50 | 1.d4 Nf6 2.Nd2 g6 3.c4 | 3...d6 4.e4 |
| 51 | 1.c4 Nf6 2.b4 d5 3.cxd5 | 3...Nxd5 4.a3 a5 5.b5 |
| 52 | 1.c4 Nf6 2.b4 d5 3.e3 | 3...e5 4.cxd5 |
| 53 | 1.c4 Nf6 2.e4 Nxe4 3.Nf3 | 3...c5 4.d4 |
| 54 | 1.c4 Nf6 2.e4 Nxe4 3.g3 | 3...e6 4.Bg2 |
| 55 | 1.c4 Nf6 2.d3 g6 3.e3 | 3...Bg7 4.d4 d5 5.cxd5 |
| 56 | 1.c4 Nf6 2.b3 g6 3.d4 | 3...Bg7 4.Bb2 d5 5.e3 |
| 57 | 1.c4 Nf6 2.b3 g6 3.Nf3 | 3...Bg7 4.Bb2 |
| 58 | 1.Nf3 Nf6 2.b4 d5 3.g3 | 3...Nbd7 4.d4 e6 5.c3 |
| 59 | 1.Nf3 Nf6 2.b4 d5 3.c3 | 3...e6 4.d4 Bd6 5.g3 |
| 60 | 1.Nf3 Nf6 2.e4 Nxe4 3.a3 | 3...g6 4.c4 |
| 61 | 1.Nf3 Nf6 2.e4 Nxe4 3.Bd3 | 3...d5 4.O-O |
| 62 | 1.Nf3 Nf6 2.e3 g6 3.c3 | 3...Bg7 4.d4 d5 5.b3 |
| 63 | 1.Nf3 Nf6 2.e3 g6 3.d3 | 3...Bg7 4.Be2 O-O 5.b3 |
| 64 | 1.Nf3 Nf6 2.e3 g6 3.h3 | 3...Bg7 4.d4 |
| 65 | 1.Nf3 Nf6 2.d3 g6 3.d4 | 3...Bg7 4.c3 |
| 66 | 1.Nf3 Nf6 2.d3 g6 3.Nc3 | 3...Bg7 4.e4 |
| 67 | 1.Nf3 Nf6 2.Nc3 d5 3.e3 | 3...e6 4.d4 c5 5.g3 |
| 68 | 1.Nf3 Nf6 2.Nc3 d5 3.a3 | 3...c5 4.e3 |
| 69 | 1.Nf3 Nf6 2.b3 g6 3.Nc3 | 3...Bg7 4.e3 c5 5.Be2 |
| 70 | 1.Nf3 Nf6 2.b3 g6 3.d4 | 3...c5 4.dxc5 Qa5+ 5.Nbd2 |
| 71 | 1.c4 Nf6 2.Nf3 g6 3.g3 c6 | 4.b3 Bg7 |
| 72 | 1.c4 Nf6 2.Nf3 g6 3.g3 d6 | 4.d4 Bg7 |
| 73 | 1.c4 g6 2.g3 Bg7 3.Bg2 c6 | 4.Nc3 Nf6 5.e4 c5 |
| 74 | 1.c4 e5 2.Nc3 Nc6 3.g3 Nge7 | 4.Bg2 g6 |
| 75 | 1.c4 Nf6 2.g3 g6 3.Bg2 e5 | 4.Nf3 d6 5.Nc3 Bg7 |
| 76 | 1.c4 e5 2.Nc3 c6 3.Nf3 Qe7 | 4.e4 d6 5.d4 Nd7 |
| 77 | 1.c4 g6 2.Nc3 Nf6 3.g3 c6 | 4.e4 c5 |
| 78 | 1.c4 Nf6 2.g3 c5 3.Nc3 d6 | 4.Nf3 e5 |
| 79 | 1.c4 c5 2.Nc3 Nc6 3.g3 h6 | 4.Bg2 Nf6 |
| 80 | 1.c4 c5 2.g3 g6 3.Bg2 Nc6 | 4.Nc3 Bg7 |
| 81 | 1.c4 c5 2.g3 g6 3.Bg2 d6 | 4.Nf3 Nc6 |
| 82 | 1.c4 Nf6 2.Nf3 c5 3.Nc3 Nc6 | 4.d4 cxd4 |
| 83 | 1.c4 Nf6 2.g3 d5 3.cxd5 g6 | 4.e4 c6 |
| 84 | 1.c4 Nf6 2.g3 e6 3.Bg2 c6 | 4.e4 d5 |
| 85 | 1.c4 Nf6 2.g3 e6 3.Bg2 e5 | 4.Nf3 Nc6 |
| 86 | 1.c4 e6 2.g3 d5 3.Bg2 a6 | 4.b3 dxc4 |
| 87 | 1.c4 e6 2.g3 d5 3.Bg2 Be7 | 4.d4 Nf6 |
| 88 | 1.c4 c6 2.Nf3 d5 3.g3 g6 | 4.d4 Bg7 |
| 89 | 1.c4 f5 2.g3 Nf6 3.Bg2 e5 | 4.Nh3 c6 5.Nc3 Be7 |
| 90 | 1.c4 f5 2.g3 Nf6 3.Bg2 Nc6 | 4.d4 e5 5.dxe5 Nxe5 |
| 91 | 1.c4 d5 2.cxd5 Qxd5 3.Nc3 Qd7 | 4.Nf3 c5 5.e4 Nc6 |
| 92 | 1.c4 b6 2.Nc3 Bb7 3.e4 Nc6 | 4.d4 e5 |
| 93 | 1.c4 b5 2.cxb5 a6 3.Nc3 d5 | 4.d4 axb5 5.Nxb5 Ba6 |
| 94 | 1.c4 b5 2.cxb5 a6 3.e3 g6 | 4.d4 Nf6 5.a3 axb5 |
| 95 | 1.e4 c5 2.d4 cxd4 3.c3 dxc3 4.Bd3 | 4...cxb2 5.Bxb2 d6 6.e5 |
| 96 | 1.e4 c5 2.d4 cxd4 3.c3 dxc3 4.b4 | 4...e5 5.a3 |
| 97 | 1.e4 c5 2.c3 d5 3.exd5 Qxd5 4.Na3 | 4...Nc6 5.Nf3 Bg4 6.Be2 |
| 98 | 1.e4 c5 2.d4 cxd4 3.Nf3 d6 4.Be2 | 4...e5 5.c3 |
| 99 | 1.e4 c5 2.c3 d5 3.e5 Bf5 4.Nf3 | 4...e6 5.d4 Nc6 6.Be2 |
| 100 | 1.e4 c5 2.c3 d5 3.e5 Bf5 4.Be2 | 4...d4 5.d3 |
| 101 | 1.e4 c5 2.Nf3 d6 3.Bb5+ Bd7 4.Bc4 | 4...Nf6 5.d3 |
| 102 | 1.e4 c5 2.Nf3 d6 3.c3 Nf6 4.Qa4+ | 4...Bd7 5.Qc2 |
| 103 | 1.e4 c5 2.Nf3 d6 3.c3 Nf6 4.Qb3 | 4...Qc7 5.Be2 Nc6 6.Qc2 |
| 104 | 1.e4 c5 2.Nc3 d6 3.g3 Nc6 4.d3 | 4...e6 5.Nf3 Be7 6.Bg2 |
| 105 | 1.e4 c5 2.Nc3 Nc6 3.g3 g6 4.d3 | 4...Bg7 5.Bg2 |
| 106 | 1.e4 c5 2.Nc3 Nc6 3.f4 g6 4.d3 | 4...Nf6 5.Nf3 |
| 107 | 1.e4 c5 2.Nc3 Nc6 3.f4 g6 4.Bb5 | 4...Nd4 5.Bc4 d5 6.Nxd5 |
| 108 | 1.e4 c5 2.Bc4 e6 3.d3 Nc6 4.Nf3 | 4...d5 5.exd5 exd5 6.Bb3 |
| 109 | 1.e4 c5 2.Bc4 e6 3.d3 Nc6 4.Bb3 | 4...d5 5.c3 |
| 110 | 1.e4 c5 2.b4 cxb4 3.a3 d5 4.e5 | 4...Nc6 5.d4 |
| 111 | 1.e4 c5 2.b4 cxb4 3.a3 d5 4.axb4 | 4...dxe4 5.Bb5+ Bd7 6.Qe2 |
| 112 | 1.e4 c5 2.Qh5 Nc6 3.Bc4 e6 4.c3 | 4...Nf6 5.Qe2 Nxe4 6.Qxe4 |
| 113 | 1.e4 c5 2.Qh5 Nc6 3.Bc4 e6 4.Qd1 | 4...Nf6 5.Nc3 d5 6.Bb5 |
| 114 | 1.e4 c5 2.g3 Nc6 3.Bg2 g6 4.Nf3 | 4...Bg7 5.c3 e5 6.d3 |
| 115 | 1.e4 c5 2.Ne2 d6 3.d4 cxd4 4.Qxd4 | 4...Nc6 5.Qd1 |
| 116 | 1.e4 c5 2.Ne2 d6 3.d4 cxd4 4.Na3 | 4...e5 5.c3 Nf6 6.cxd4 |
| 117 | 1.e4 c5 2.Nf3 d6 3.Nc3 Nf6 4.h3 | 4...Nc6 5.d4 cxd4 6.Nxd4 |
| 118 | 1.e4 c5 2.Nc3 Nc6 3.Nge2 g6 4.d3 | 4...Bg7 5.g3 |
| 119 | 1.e4 c5 2.Nc3 Nc6 3.Bb5 Nd4 4.Nge2 | 4...a6 5.Bc4 |
| 120 | 1.e4 c5 2.Nc3 Nc6 3.Bb5 Nd4 4.Bd3 | 4...g6 5.Nf3 |
| 121 | 1.e4 c5 2.Nf3 d6 3.Bc4 Nf6 4.Ng5 | 4...e6 5.d3 Be7 6.Nf3 |
| 122 | 1.e4 c5 2.Nf3 d6 3.d3 Nc6 4.d4 | 4...cxd4 5.Nxd4 |
| 123 | 1.e4 c5 2.Nf3 d6 3.d3 Nc6 4.c3 | 4...Nf6 5.g3 g6 6.Bg2 |
| 124 | 1.e4 c5 2.Nf3 d6 3.d3 Nc6 4.Be3 | 4...Nf6 5.Nc3 |
| 125 | 1.e4 c5 2.Nf3 d6 3.g3 Nc6 4.d4 | 4...cxd4 5.Nxd4 g6 6.Bg2 |
| 126 | 1.e4 c5 2.Nf3 d6 3.g3 Nc6 4.c3 | 4...Nf6 5.d3 g6 6.Bg2 |
| 127 | 1.e4 c5 2.d4 cxd4 3.Qxd4 Nc6 4.Qd1 | 4...Nf6 5.Nc3 |
| 128 | 1.e4 c5 2.d4 cxd4 3.Qxd4 Nc6 4.Qa4 | 4...Nf6 5.Nf3 e5 6.Nc3 |
| 129 | 1.e4 c5 2.c3 d5 3.d3 Nc6 4.exd5 | 4...Qxd5 5.Nf3 |
| 130 | 1.e4 c5 2.Nc3 Nc6 3.Bc4 e6 4.Nge2 | 4...a6 5.a4 |
| 131 | 1.e4 c5 2.Nc3 Nc6 3.Bc4 e6 4.Nh3 | 4...Nf6 5.d3 d5 6.Bb3 |
| 132 | 1.e4 c5 2.Nf3 Nc6 3.d4 cxd4 4.Bb5 | 4...Qa5+ 5.c3 Qxb5 6.a4 |
| 133 | 1.e4 c5 2.Nf3 Nc6 3.d4 cxd4 4.Be2 | 4...Nf6 5.O-O Nxe4 6.Nxd4 |
| 134 | 1.d4 Nf6 2.c4 g6 3.Nf3 Bg7 4.Qd3 | 4...c5 5.d5 b5 6.e4 |
| 135 | 1.d4 Nf6 2.c4 g6 3.Nf3 Bg7 4.Qc2 | 4...d6 5.Nc3 O-O 6.e4 |
| 136 | 1.d4 Nf6 2.Nf3 g6 3.g3 Bg7 4.Nc3 | 4...d5 5.Bg2 O-O 6.O-O |
| 137 | 1.d4 Nf6 2.Nf3 g6 3.Bf4 Bg7 4.Nbd2 | 4...c5 5.dxc5 |
| 138 | 1.d4 Nf6 2.Bf4 g6 3.e3 Bg7 4.Bc4 | 4...c5 5.Nf3 |
| 139 | 1.d4 Nf6 2.Bf4 g6 3.e3 Bg7 4.a4 | 4...c5 5.Nf3 |
| 140 | 1.d4 Nf6 2.Bf4 g6 3.e3 Bg7 4.c3 | 4...d6 5.h3 |
| 141 | 1.d4 Nf6 2.Bf4 g6 3.Nc3 d5 4.Nf3 | 4...Bg7 5.e3 |
| 142 | 1.d4 Nf6 2.Bf4 g6 3.Nc3 d5 4.h4 | 4...Bg7 5.e3 c6 6.Be2 |
| 143 | 1.d4 Nf6 2.Nf3 g6 3.Bg5 Bg7 4.c3 | 4...c5 5.e3 Qb6 6.Qb3 |
| 144 | 1.d4 Nf6 2.Nf3 g6 3.e3 Bg7 4.a3 | 4...O-O 5.c4 |
| 145 | 1.d4 Nf6 2.c4 g6 3.f3 Bg7 4.a3 | 4...d5 5.cxd5 |
| 146 | 1.d4 Nf6 2.c4 g6 3.f4 Bg7 4.e3 | 4...c5 5.d5 |
| 147 | 1.d4 Nf6 2.c4 g6 3.e4 Nxe4 4.h3 | 4...Bg7 5.Nf3 |
| 148 | 1.c4 Nf6 2.Nf3 g6 3.g3 Bg7 4.a3 | 4...c5 5.Bg2 |
| 149 | 1.d4 Nf6 2.Nf3 g6 3.Nbd2 Bg7 4.c4 | 4...d6 5.e3 O-O 6.Nb1 |
| 150 | 1.d4 Nf6 2.Nf3 g6 3.Nbd2 Bg7 4.g3 | 4...d5 5.Bg2 O-O 6.O-O |
| 151 | 1.c4 Nf6 2.g3 e6 3.Bg2 d5 4.a3 | 4...c6 5.cxd5 |
| 152 | 1.Nf3 Nf6 2.b3 g6 3.Bb2 Bg7 4.h3 | 4...c5 5.e3 |
| 153 | 1.Nf3 Nf6 2.b3 g6 3.Bb2 Bg7 4.a3 | 4...c5 5.c4 |
