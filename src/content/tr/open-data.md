---
title: Açık cami verisi
description: Nuur Salah'a gömülü, ODbL 1.0 lisanslı OpenStreetMap cami verisi.
updated: 2026-12-08
---

Nuur Salah'ın "Camii Bul" özelliği, cihazda saklanan cami verisinde arama yapar. Bu veri OpenStreetMap'ten türetilmiş bir veritabanıdır; herkes aynı lisansla kullanabilsin diye burada yayımlıyoruz.

## Lisans ve atıf

OpenStreetMap'ten alınan bilgileri içerir, © **OpenStreetMap contributors**, [Açık Veritabanı Lisansı (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/) ile sunulur. Ayrıca bkz. [openstreetmap.org/copyright](https://www.openstreetmap.org/copyright). Lisans metni indirmenin içindedir.

## İndirme

- Dosya: [nuur-camii-verisi-2026-12-08.zip](https://github.com/linaaryel98-jpg/nuur-salah-open-data/releases/download/open-data-2026-12-08/nuur-camii-verisi-2026-12-08.zip) (10,6 MB, GitHub Releases üzerinde)
- SHA-256: `6ac203b6d769b041a064c3b09c0bb5b69d9de697be21a5bb7c89dff7a8c50b4f`
- Veri tarihi: 8 Aralık 2026. 308.049 kayıt (cami ve mescitler: düğümler ile yol ve ilişkilerin merkez noktaları).
- README, lisans ve üretim betiklerinin bulunduğu depo: [github.com/linaaryel98-jpg/nuur-salah-open-data](https://github.com/linaaryel98-jpg/nuur-salah-open-data)

## Arşivde neler var

- `m_*.bin`: uygulamaya gömülü dosyaların aynısı (10° × 10° hücreler, içinde gzip sıkıştırılmış 1° × 1° kareler).
- `records.jsonl.gz`: tüm kayıtlar okunabilir biçimde (kimlik, enlem, boylam, ad, dillere göre adlar, adres).
- `README-ODbL.txt`, `ODbL-1.0.txt`, `VERSION.txt`, `SHA256SUMS`.
- `tool/`: bölge dosyalarını indiren ve dosyaları üreten betikler; veritabanı yeniden üretilebilir.

## Veri nasıl üretildi

Bölgesel dosyalar [Geofabrik](https://download.geofabrik.de/) üzerinden indirildi (6–7 Aralık 2026 sürümleri) ve `amenity=place_of_worship` + `religion=muslim` ya da `building=mosque` etiketli nesnelere süzüldü. Türkçe, İngilizce, Almanca, Fransızca, Arapça ve Japonca adlar ile sokak adresi varsa korunur. Yol ve ilişkilerde üyelerinin sınırlayıcı kutu merkezi saklanır. Koordinatlar 5 ondalığa yuvarlanır. Aynı normalize ada sahip ve 25 m içindeki kayıtlar (çoğunlukla aynı caminin düğüm ve bina kaydı) tek kayıt yapılır: 310.123 ham kayıttan 2.074'ü birleştirildi; farklı adlı ve adsız kayıtlar korunur. Başka kaynaktan veri eklenmemiştir.

## Yeniden kullanım koşulları

Bu veritabanını kopyalayabilir, dağıtabilir ve uyarlayabilirsiniz; şartıyla (1) "© OpenStreetMap contributors" atfı yaparsınız, (2) verinin ODbL altında olduğunu belirtir ve lisans bildirimini korursunuz, (3) uyarlanmış bir veritabanı yayımlarsanız onu da ODbL ile sunarsınız. Veriden ürettiğiniz haritalar gibi eserler ODbL'ye tabi değildir ancak atıf gerekir. Veri hiçbir garanti olmadan sunulur; eksik ya da güncel olmayabilir. Nuur Salah'ın kendi kaynak kodu, tasarımı ve diğer içerikleri bu indirmenin parçası değildir.

Bir kaydı düzeltmek için [openstreetmap.org](https://www.openstreetmap.org/) üzerinde düzenleyin; düzeltmeler bu paketin sonraki sürümüne yansır. Sorularınız için: info@nuursalah.com.
