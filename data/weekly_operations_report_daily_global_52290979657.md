# Weekly Operations Report

## Run Summary

- run ID: `daily_global_52290979657`
- started: 2026-12-28T12:09:11.948530+00:00
- completed: 2026-12-28T12:14:05.498167+00:00
- duration: 293.55s
- institutions checked: Visa, Mastercard, Stripe, Square, PayPal, Shopify, Airwallex, Checkout.com, Wise, Payments Dive, The Paypers
- effective extraction start date: 2026-11-13
- final status: Kısmi Başarılı
- backup: `data/run_backups/daily_global_52290979657`
- snapshot: `data/snapshots/2026-12-28/daily_global_52290979657`

## New This Run

- new developments: 0
- new Claude summaries: 2
- new strategic/BD queue items: 1
- new management-awareness items: 0
- new archived items: 1
- new clusters: 8
- revised existing items: 0

## Source Health

- Visa | Visa Small Business / Visa & Main | Uyarı | HTTP 520.0 | error | aday 0 | hata: 520 Server Error: <none> for url: https://usa.visa.com/about-visa/newsroom/press-releases.releaseId.22121.html
- Stripe | Stripe Newsroom | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- Visa | Visa Global Newsroom | Uyarı | HTTP - | error | aday 0 | hata: HTTPSConnectionPool(host='usa.visa.com', port=443): Read timed out. (read timeout=20)
- Square | Square Newsroom | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- PayPal | PayPal Newsroom | Hatalı | HTTP 403.0 | error | aday 0 | hata: 403 Client Error: Forbidden for url: https://newsroom.paypal-corp.com/news
- Shopify | Shopify Newsroom | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- Airwallex | Airwallex Newsroom | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- Checkout.com | Checkout.com Newsroom | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- Wise | Wise Newsroom Releases | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- Payments Dive | Payments Dive Technology | Sağlıklı | HTTP 200.0 | changed | aday 2
- The Paypers | The Paypers Payments News | Sağlıklı | HTTP 200.0 | changed | aday 1

## Rejections

- duplicates: 2
- old items: 1
- undated items: 0
- campaign-end-date-only items: 0
- non-developments: 0
- static/noise pages: 0

## LLM Usage

- provider: anthropic
- model: claude-haiku-4-5-20251001
- API key found: True
- eligible items: 2
- calls made: 2
- parse failures: 0
- rewrite calls: 0
- input character estimate: 39660
- output character estimate: 2800

## Analyst Workload

- items newly entering review: 1
- management-awareness items: 0
- revised items needing review: 0
- clusters needing review: 1
- expected analyst workload count: 2

## Alerts

- Duplicate oranı %60 üzerinde.
- Review queue hacmi önceki başarılı koşuların 3 katından fazla.
- LLM çağrı hacmi önceki başarılı koşuların 3 katından fazla.

## Operational Notes

- Mastercard: resmi güncel içerikler otomatik erişime kapalı; manuel kanıt kuyruğu 0, verified aday 0, sonraki erişim kontrolü 2026-07-29.

## Recommended Next Action

2 yeni madde analist incelemesi bekliyor. Başarısız kaynaklar kaynak sağlığı ekranından kontrol edilmeli.
