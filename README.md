# Pingsme Vietnam Flight Fare Index & Tet 2027 Benchmark (Open Data · CC BY 4.0)

[![Live Dataset](https://img.shields.io/badge/Live_Dataset-pingsme.com-ff385c)](https://pingsme.com/en/fare-index)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-emerald)](https://creativecommons.org/licenses/by/4.0/)
[![Telegram Radar](https://img.shields.io/badge/Telegram_Bot-@Pingsmecombot-26A5E4)](https://t.me/Pingsmecombot)

Open airfare benchmark and free embeddable flight widgets maintained by **[Pingsme.com](https://pingsme.com)** — tracking **109 domestic & international routes** across **87+ airlines** departing Vietnam (`SGN`, `HAN`, `DAD`) and Asia-Pacific, refreshed every 30 minutes at the edge.

---

## 🔗 Live Dashboards, Open Feeds & Passenger Tools

| Resource | Vietnamese (`vi`) | English (`en`) |
| :--- | :--- | :--- |
| **Homepage & AI Flight Radar** | [pingsme.com/vi](https://pingsme.com/vi) | [pingsme.com/en](https://pingsme.com/en) |
| **Flight Fare Index & Tet 2027 Report** | [pingsme.com/vi/fare-index](https://pingsme.com/vi/fare-index) | [pingsme.com/en/fare-index](https://pingsme.com/en/fare-index) |
| **Tet 2027 Holiday Airfare Benchmark** | [pingsme.com/vi/fare-index#tet-2027](https://pingsme.com/vi/fare-index#tet-2027) | [pingsme.com/en/fare-index#tet-2027](https://pingsme.com/en/fare-index#tet-2027) |
| **Up to €600 Flight Delay Calculator** | [pingsme.com/vi/flight-compensation](https://pingsme.com/vi/flight-compensation) | [pingsme.com/en/flight-compensation](https://pingsme.com/en/flight-compensation) |
| **Live Deals Hub & 5G Travel eSIMs** | [pingsme.com/vi/deals](https://pingsme.com/vi/deals) | [pingsme.com/en/deals](https://pingsme.com/en/deals) |
| **45 Destination Guides** | [pingsme.com/vi/destinations](https://pingsme.com/vi/destinations) | [pingsme.com/en/destinations](https://pingsme.com/en/destinations) |
| **Bilingual Telegram Bot (EN + VI)** | [@Pingsmecombot](https://t.me/Pingsmecombot) | [@Pingsmecombot](https://t.me/Pingsmecombot) |

### Machine-Readable Endpoints
- **Live CSV Export (100 routes):** `https://pingsme.com/api/v1/deals?format=csv&limit=100`
- **Live JSON API:** `https://pingsme.com/api/v1/deals?limit=100`
- **LLM & AI Search Context (`llms.txt`):** `https://pingsme.com/llms.txt` and `https://pingsme.com/llms-full.txt`

---

## 🧩 Free Embeddable Widgets for Travel Bloggers & Journalists

Zero JavaScript, zero tracking cookies, `<4 KB` Edge-cached HTML (`frame-ancestors *`).

### 1. Live Flight Deals / Tet 2027 Airfare Widget
Customize departure hub (`ALL`, `SGN`, `HAN`, `DAD`), language (`vi` / `en`), theme (`light` / `dark`), and dataset (`mode=tet` for Tet 2027) at **[pingsme.com/vi/fare-index#embed](https://pingsme.com/vi/fare-index#embed)**:

```html
<iframe src="https://pingsme.com/embed/deals?from=SGN&lang=vi&limit=5&theme=light" title="Vé máy bay giá rẻ hôm nay – Pingsme.com" width="100%" height="382" style="border:0;max-width:480px;border-radius:16px" loading="lazy"></iframe>
<p style="font-size:12px;margin:6px 0 0">Giá vé máy bay cập nhật mỗi 30 phút bởi <a href="https://pingsme.com/vi/fare-index">Pingsme.com – Chỉ số giá vé máy bay</a></p>
```

### 2. Up to €600 Flight Delay & Cancellation Compensation Widget
Embeddable interactive tier estimator (EU EC 261 / UK261 + Vietnam CAAV rules) — builder at **[pingsme.com/vi/flight-compensation#embed](https://pingsme.com/vi/flight-compensation#embed)**:

```html
<iframe src="https://pingsme.com/embed/compensation?lang=vi&theme=light" title="Công cụ tính bồi thường trễ chuyến bay – Pingsme.com" width="100%" height="260" style="border:0;max-width:480px;border-radius:16px" loading="lazy"></iframe>
<p style="font-size:12px;margin:6px 0 0">Công cụ ước tính quyền lợi hành khách hàng không bởi <a href="https://pingsme.com/vi/flight-compensation">Pingsme.com – Tính bồi thường trễ/huỷ chuyến bay tới €600</a></p>
```

---

## 📜 Citation & License (CC BY 4.0)

All datasets, CSV exports, and benchmark tables are licensed under **[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)**.

> **Suggested citation:**
> Pingsme.com (2027). *Pingsme Flight Fare Index & Tet 2027 Airfare Benchmark*. Retrieved from https://pingsme.com/en/fare-index

For custom press extracts (Tet 2027, summer peak, route-level series), contact `support@pingsme.com`.
