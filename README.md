# DeliveryGuy — Moto Kurye 50cc

Tarayıcıda çalışan, üçüncü şahıs kameralı 3D kurye oyunu (Three.js). Bir Türk sahil şehrinde scooter'la yemek siparişi taşıyorsun.

## Nasıl oynanır

Oyun model ve doku dosyalarını yüklediği için bir web sunucusu üzerinden açılmalı: GitHub Pages'i aç ya da klasörde `npx serve` / `python -m http.server` çalıştırıp tarayıcıdan gir. WebGL 2 destekleyen güncel bir Chrome, Edge veya Firefox gerekir. Three.js CDN'den yüklenir.

Grafik ayarı (Düşük / Orta / Yüksek) başlangıç ekranında ve mola menüsünde (P). Elle seçilmezse oyun takıldığında kendiliğinden düşer.

## Özellikler

- Başlangıç motoru gerçek 3D model: mat siyah teslimat scooter'ı (`scooter.glb`, oyun için 70 bin üçgene sadeleştirildi)

- Sokak adları ve kapı numaraları olan şehir, apartmanlar, müstakil evler, parklar, Saat Kulesi meydanı, Kordon ve feribot
- Lezzet Durağı'ndan paketi al, doğru adrese ve daireye teslim et
- Müşteri notları (zile basmayın, kapıya bırakın…) ve bazen yanlış adres
- Telefon: sipariş bildirimleri, müşteriyi arama, mesajlar
- Trafik ışıkları, çift şerit, laf atan şoförler, kırılabilen dikiz aynaları
- Güneşli / bulutlu / yağmurlu hava
- Benzin ve Kordon Petrol benzinliği
- Hız Moto & Giyim: yeni motorlar, parçalar, mont, kask ve motor rengi
- Mini harita ve büyük harita

## Kontroller

| Tuş | İşlev |
| --- | --- |
| Fare | Kamerayı çevir (ekrana tıkla), tekerlek: yakınlaştır |
| W A S D | Sür / yürü |
| Boşluk | Fren |
| Shift | Koş |
| F | Motora bin / in |
| E | Kapıdan gir, paketi al, teslim et, benzin al, alışveriş |
| T | Telefon |
| M | Büyük harita |
| C | Sigara yak / söndür |
| H | Korna |
| B | Benzin bidonu |
| 1–4 | Kapıda: zil, kapı, ara, kapıya bırak |
| P | Duraklat |
| N | Ses |

## Dosyalar
- `index.html`: oyunun tamamı
- `scooter.glb`: ilk motor (50cc teslimat scooter'ı)
- `deliveryguy_tum_modeller.blend`: oyundaki diğer bütün modeller, Blender'da açılıp düzenlenebilir. Apartman parçaları, evler, dükkânlar, benzinlik, Hız Moto, motosikletler, arabalar, karakterler, ağaçlar, park ve sokak eşyaları, feribot
- `modeller.b64.txt`: aynı modellerin oyunun yüklediği sıkıştırılmış hâli
- `doku_renk.jpg`, `doku_yukseklik.jpg`: 24 yüzey dokusu (sıva, tuğla, kiremit, asfalt, kaldırım, ahşap, çim…) ve kabartmaları
- `doku_yaprak.webp`: yaprak, çimen ve çiçek kartları
- `sesler/`: oyundaki bütün sesler. Bir sesi değiştirmek için aynı isimle yeni dosya koymak yeterli
- `yazi.css`: oyunun yazı tipleri (Bungee ve Saira Condensed, SIL Open Font License 1.1)

## Son eklenenler
- Parlaklık ve ses ayarı (başlangıç ve mola ekranında)
- Sipariş ve mesajlar telefonun üstünde bildirim olarak çıkar
- Yeni yazı tipleri, yumuşak motor altı neonu
- 45 yeni ses dosyası: motor, korna, zil, kapı, yağmur, çarpma, ayak sesi…
- Dokulu, gerçekçi malzemeler: her yüzeyin kendi dokusu ve kabartması var
- Yeni ışık sistemi: gökyüzü yansıması, köşelerde ortam gölgesi, gece ışık parlaması, motor farı, yağmurda ıslak yol ve su birikintileri
- Yeniden yapılan modeller: benzinlik, Hız Moto (dışı ve içi), Lezzet Durağı cephesi, üç büyük motosiklet, dört araba tipi, kurye ve yayalar, vitrinler, apartman kapıları, feribot
- Tepeler ve yamaç ormanı, dalgalı deniz, hareketli bulutlar, çimen, reklam panoları, büfe
- Grafik kalitesi ve fare hassasiyeti ayarı, kuş ve cırcır böceği sesleri
- Gündüz-gece döngüsü, yanan pencereler, sokak lambaları ve farlar
- Geri sayımlı trafik ışıkları
- Sürtünmeli çarpışma fiziği, devrilen koni/koli/çöp poşetleri
- Bahşiş yalnızca teslimat süresine göre hesaplanır

Sigara sağlığa zararlıdır.
