# Weekly Operations Report

## Run Summary

- run ID: `daily_tr_52095872514`
- started: 2026-12-27T10:36:56.358718+00:00
- completed: 2026-12-27T10:42:14.505174+00:00
- duration: 318.15s
- institutions checked: Garanti BBVA, İş Bankası, Yapı Kredi, QNB, DenizBank, TEB, ING, Enpara, Alternatif Bank, Şekerbank, Fibabanka, Anadolubank, Odeabank, Türk Ticaret Bankası, BKM, TROY, TCMB, BDDK, Türkiye Bankalar Birligi, TODEB, Rekabet Kurumu, Webrazzi, FinTech Istanbul
- effective extraction start date: 2026-11-12
- final status: Kısmi Başarılı
- backup: `data/run_backups/daily_tr_52095872514`
- snapshot: `data/snapshots/2026-12-27/daily_tr_52095872514`

## New This Run

- new developments: 0
- new Claude summaries: 0
- new strategic/BD queue items: 0
- new management-awareness items: 0
- new archived items: 0
- new clusters: 0
- revised existing items: 0

## Source Health

- Garanti BBVA | Garanti BBVA Kurumsal communication / press releases | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- İş Bankası | İş Bankası Duyurular | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- Yapı Kredi | Yapı Kredi KOBİ Kampanyaları | Hatalı | HTTP - | error | aday 0 | hata: ('Connection aborted.', RemoteDisconnected('Remote end closed connection without response'))
- Yapı Kredi | Yapı Kredi Basın Bültenleri | Hatalı | HTTP - | error | aday 0 | hata: ('Connection aborted.', RemoteDisconnected('Remote end closed connection without response'))
- BKM | BKM Ödeme Çözümleri / TechPOS | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- BKM | BKM TROY | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- Rekabet Kurumu | Rekabet Kurumu Güncel | Uzun Süredir Güncellenmedi | HTTP 200.0 | unchanged | aday ölçülmedi
- Rekabet Kurumu | Rekabet Kurumu Mastercard and Visa investigation | Uzun Süredir Güncellenmedi | HTTP 200.0 | unchanged | aday ölçülmedi
- TCMB | TCMB Duyurular | Uzun Süredir Güncellenmedi | HTTP 200.0 | unchanged | aday ölçülmedi
- BDDK | BDDK Duyurular | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- Türkiye Bankalar Birligi | Türkiye Bankalar Birligi Duyurular | Sağlıklı | HTTP 200.0 | changed | aday 34
- TODEB | TODEB Duyurular | Uyarı | HTTP - | error | aday 0 | hata: HTTPSConnectionPool(host='www.todeb.org.tr', port=443): Max retries exceeded with url: / (Caused by ConnectTimeoutError(<HTTPSConnection(host='www.todeb.org.tr', port=443) at 0x7fc213f27390>, 'Connection to www.todeb.org.tr timed out. (connect timeout=20)'))
- Webrazzi | Webrazzi Fintech | Sağlıklı | HTTP 200.0 | changed | aday 4
- FinTech Istanbul | FinTech Istanbul | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- QNB | QNB Kampanyalar | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- QNB | QNB Card KOBİ Ticari Kredi Kartı Kampanyaları | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- QNB | QNB KOBİ POS Çözümleri | Uzun Süredir Güncellenmedi | HTTP 200.0 | unchanged | aday ölçülmedi
- QNB | QNB POS | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- QNB | QNB Yazar Kasa POS | Uzun Süredir Güncellenmedi | HTTP 200.0 | unchanged | aday ölçülmedi
- QNB | QNB KOBİ Kredileri | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- QNB | QNB KOBİ Rahat | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- QNB | QNB KOBİ Ticari Kredi Kartları | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- ING | ING Basın Bültenleri 2026 | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- Odeabank | Odeabank Basın Bültenleri | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- Enpara | Enpara Şirketim Kampanyalar | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- Alternatif Bank | Alternatif Bank Basın Bültenleri ve Duyurular | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- Şekerbank | Şekerbank Basın Odası | Hatalı | HTTP - | error | aday 0 | hata: HTTPSConnectionPool(host='www.sekerbank.com.tr', port=443): Read timed out. (read timeout=20)
- Fibabanka | Fibabanka Güncel Özel Kampanyalar | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- Anadolubank | Anadolubank Basın Bültenleri ve Röportajlar | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- Türk Ticaret Bankası | Türk Ticaret Bankası Haberler | Hatalı | HTTP 512.0 | error | aday 0 | hata: 512 Server Error: Unknown Code for url: https://www.turkticaretbankasi.com.tr/icerikler/haberler

## Rejections

- duplicates: 9
- old items: 20
- undated items: 8
- campaign-end-date-only items: 0
- non-developments: 0
- static/noise pages: 0

## LLM Usage

- provider: anthropic
- model: claude-haiku-4-5-20251001
- API key found: True
- eligible items: 0
- calls made: 0
- parse failures: 0
- rewrite calls: 0
- input character estimate: 0
- output character estimate: 0

## Analyst Workload

- items newly entering review: 0
- management-awareness items: 0
- revised items needing review: 0
- clusters needing review: 0
- expected analyst workload count: 0

## Alerts

- Aday link hacmi önceki başarılı koşuların 3 katından fazla.

## Operational Notes

- Ek operasyon notu yok.

## Recommended Next Action

Yeni gelişme bulunmadı; işlem gerekmiyor. Başarısız kaynaklar kaynak sağlığı ekranından kontrol edilmeli.
