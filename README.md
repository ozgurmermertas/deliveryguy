# DeliveryGuy — Moto Kurye 50cc

Tarayıcıda çalışan, üçüncü şahıs kameralı 3D kurye oyunu (Three.js). Bir Türk sahil şehrinde scooter'la yemek siparişi taşıyorsun.

## Nasıl oynanır

Oyun `scooter.glb` modelini yüklediği için bir web sunucusu üzerinden açılmalı: GitHub Pages'i aç ya da klasörde `npx serve` / `python -m http.server` çalıştırıp tarayıcıdan gir. Model yüklenemezse oyun basit kutu modelli scooter'la açılır. Three.js CDN'den yüklenir.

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

## Modeller
- `scooter.glb` — ilk motor (50cc teslimat scooter'ı)
- `apt_modules.glb` — Blender'da yapılmış modüler apartman parçaları (zemin kat konut/dükkân, iki tip kat, düz ve kiremit çatı). Oyun her apartmanı kat sayısına göre bu parçaları üst üste dizerek kurar ve sıva/vurgu rengini değiştirir.
- `kurye_karakter.glb` — Blender'da yapılmış karakter parçaları (yüzlü kafa, bıyık, kısa/uzun saç, kurye montu, sade gömlek, kollar, bacaklar, açık yüzlü kask). Hem kurye hem yayalar bu parçalardan kurulur.
- `sehir_modelleri.glb` — Blender'da yapılmış 46 şehir modeli: apartman/ev/dükkân içleri, evler, arabalar, trafik ışıkları, park ve sokak eşyaları, ağaçlar.
- `sehir-modelleri.b64.txt` — aynı modellerin oyunun yüklediği sıkıştırılmış hâli.

## Son eklenenler
- Gündüz-gece döngüsü, yanan pencereler, sokak lambaları ve farlar
- Geri sayımlı trafik ışıkları
- Sürtünmeli çarpışma fiziği, devrilen koni/koli/çöp poşetleri
- Bahşiş yalnızca teslimat süresine göre hesaplanır

Sigara sağlığa zararlıdır.
