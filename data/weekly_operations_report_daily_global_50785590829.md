# Weekly Operations Report

## Run Summary

- run ID: `daily_global_50785590829`
- started: 2026-12-21T11:07:47.083359+00:00
- completed: 2026-12-21T11:11:32.035518+00:00
- duration: 224.95s
- institutions checked: Visa, Mastercard, Stripe, Square, PayPal, Shopify, Airwallex, Checkout.com, Wise, Payments Dive, The Paypers
- effective extraction start date: 2026-11-06
- final status: Kısmi Başarılı
- backup: `data/run_backups/daily_global_50785590829`
- snapshot: `data/snapshots/2026-12-21/daily_global_50785590829`

## New This Run

- new developments: 2
- new Claude summaries: 2
- new strategic/BD queue items: 0
- new management-awareness items: 0
- new archived items: 2
- new clusters: 9
- revised existing items: 0

## Source Health

- Visa | Visa Small Business / Visa & Main | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- Stripe | Stripe Newsroom | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- Visa | Visa Global Newsroom | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- Square | Square Newsroom | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- PayPal | PayPal Newsroom | Hatalı | HTTP 403.0 | error | aday 0 | hata: 403 Client Error: Forbidden for url: https://newsroom.paypal-corp.com/news
- Shopify | Shopify Newsroom | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- Airwallex | Airwallex Newsroom | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- Checkout.com | Checkout.com Newsroom | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- Wise | Wise Newsroom Releases | Sağlıklı | HTTP 200.0 | unchanged | aday ölçülmedi
- Payments Dive | Payments Dive Technology | Sağlıklı | HTTP 200.0 | changed | aday 2
- The Paypers | The Paypers Payments News | Sağlıklı | HTTP 200.0 | changed | aday 6

## Rejections

- duplicates: 5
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
- input character estimate: 38182
- output character estimate: 2800

## Analyst Workload

- items newly entering review: 0
- management-awareness items: 0
- revised items needing review: 0
- clusters needing review: 1
- expected analyst workload count: 1

## Alerts

- Duplicate oranı %60 üzerinde.
- Arşiv oranı %90 üzerinde; kaynak gürültüsü artmış olabilir.
- LLM çağrı hacmi önceki başarılı koşuların 3 katından fazla.

## Operational Notes

- Mastercard: resmi güncel içerikler otomatik erişime kapalı; manuel kanıt kuyruğu 0, verified aday 0, sonraki erişim kontrolü 2026-07-29.

## Recommended Next Action

1 yeni madde analist incelemesi bekliyor. Başarısız kaynaklar kaynak sağlığı ekranından kontrol edilmeli.
