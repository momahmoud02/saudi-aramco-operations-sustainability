<div align="center">

# Saudi Aramco Operations & Sustainability

### From wellhead to margin, in six pages.

**A Power BI-style interactive dashboard on a simulated oil and gas operations dataset: production, maintenance, HSE, emissions and financials, 2022 to 2025.**

</div>

<p align="center">
  <img src="assets/01-home.png" alt="Home page of the Saudi Aramco Operations and Sustainability dashboard with five KPI cards, monthly production against target and production share by asset" width="92%" />
</p>

<p align="center">
  <a href="https://momahmoud02.github.io/aramco/"><strong>▶ Open the live dashboard</strong></a><br />
  <sub>Runs in the browser, no install. Simulated data, as noted below.</sub>
</p>

---

## About the project

This is an independent portfolio project. It takes one Excel workbook with a star-schema style structure and turns it into a connected story: how much was produced against plan, how reliable the assets were, how safe the operation was, what it emitted, and what the modeled financials look like.

The report has six pages, five synchronized filters (Year, Quarter, Region, Asset type, Asset), DAX-style measures, click-to-filter charts and animated visuals, in the Power BI look.

> **Data note:** The dataset is **simulated**. It is not company-reported data and the figures are not real Saudi Aramco figures. Saudi Aramco is named only as business context. Revenue is a modeled estimate, not volume multiplied by a market price.

> **Trademark note:** Company names and logos belong to their owners. They appear here only to give a personal portfolio sample a recognisable context. There is no affiliation with or endorsement by the company.

## Report at a glance

| | |
| :--- | :--- |
| **Report pages** | 6 (Home, Production, Maintenance, HSE, Environment, Financials) |
| **Filters** | 5, synchronized across pages |
| **Assets** | 12 |
| **Period** | 2022 to 2025 (monthly) |
| **Source tables** | DimDate, DimAsset, FactProduction, FactMaintenance, FactHSE, FactEnvironment, FactFinancials, DataDictionary |
| **Data type** | Simulated |

## What the dashboard shows

| Page | Question it answers |
| :--- | :--- |
| **Home** | How did production, plan attainment, uptime, revenue and margin look overall? |
| **Production** | Where is output coming from and how close is it to the plan? |
| **Maintenance** | How much work was done, what did it cost, and how much was corrective? |
| **HSE** | How many events, how severe, and where do they concentrate? |
| **Environment** | What are the emissions and resource-use totals, by year and by asset? |
| **Financials** | How do modeled revenue, cost and contribution compare by year and asset? |

## Key numbers from the data

| Metric | Value |
| :--- | :--- |
| Oil produced | 3,858.3 MMbbl against a 4,043.5 MMbbl plan |
| Plan attainment | 95.4% (about 185 MMbbl below plan) |
| Yearly oil output | 903.5, 946.9, 985.3 and 1,022.6 MMbbl for 2022 to 2025 |
| Yearly attainment | 95.2%, 95.7%, 95.4% and 95.5%, so no year reached 100% |
| Average uptime | 96.6% |
| Modeled revenue | SAR 283.6 B |
| Contribution margin | 74.5% (SAR 211.2 B), nearly flat across assets |
| Operating cost | SAR 66.2 B, 23.3% of revenue |
| Logistics cost | SAR 6.2 B, 2.2% of revenue |
| Maintenance | 2,600 work orders, 491 open or in progress, 36% corrective |
| HSE | 420 events, 95 serious, 53% near misses |
| Largest asset | Ghawar North, 28.2% of oil output |

What stands out in this simulated data: output grew every year, uptime stayed high and the margin was stable. Plan attainment stayed near 95% in every year. One point of attainment is about 40 MMbbl. Ghawar North is the largest asset and also the one with the highest maintenance cost and downtime hours in the dataset. Moving its work from corrective to preventive is a reasonable place to look first.

## Method

1. **Read and check the workbook.** Row counts, keys and totals were checked against the source tables before any visual was built.
2. **Handle cost-only assets.** Four assets (Abqaiq, Jubail, Yanbu and Ras Tanura) carry cost but no oil or revenue. Averaging across all 12 would show misleading zeros, so margin is calculated on revenue assets only. When a filter returns no data, the dashboard says so instead of showing an empty page.
3. **Define the measures.** Plan attainment, uptime, contribution margin, near-miss share, emissions per unit and similar ratios are defined once and reused on every page.
4. **Connect the filters.** Year, Quarter, Region, Asset type and Asset filter every page, and charts cross-filter when clicked.
5. **Reconcile.** Each KPI was compared with the source workbook in several filter states, and Home values were compared with the detail pages.

## Pages

| Home | Production |
| :---: | :---: |
| ![Home](assets/01-home.png) | ![Production](assets/02-production.png) |

| Maintenance | HSE |
| :---: | :---: |
| ![Maintenance](assets/03-maintenance.png) | ![HSE](assets/04-hse.png) |

| Environment | Financials |
| :---: | :---: |
| ![Environment](assets/05-environment.png) | ![Financials](assets/06-financials.png) |

## Repository contents

| File / folder | Purpose |
| :--- | :--- |
| [`assets/`](assets/) | Screenshots of the six pages at 1920 x 1080. |
| `README.md` | This file. |

---

## الملخص بالعربي

مشروع داشبورد بشكل Power BI على داتا **محاكاة** (مش أرقام حقيقية) لعمليات واستدامة شركة نفط، من 2022 لـ 2025، على 12 أصل.

- **٦ صفحات:** الرئيسية، الإنتاج، الصيانة، السلامة (HSE)، البيئة، الماليات.
- **٥ فلاتر** شغالة على كل الصفحات: السنة، الربع، المنطقة، نوع الأصل، الأصل.
- **أهم الأرقام في الداتا:** إنتاج 3,858.3 مليون برميل مقابل خطة 4,043.5 (تحقيق الخطة 95.4%)، جاهزية تشغيل 96.6%، وهامش مساهمة مقدّر 74.5%.
- **الملاحظة الأهم:** الإنتاج زاد كل سنة، لكن تحقيق الخطة فضل حوالي 95% في كل السنين. وأكبر أصل (Ghawar North) هو كمان الأعلى في تكلفة الصيانة وساعات التوقف.
- **مشكلة اتحلّت:** 4 أصول عليها تكلفة بس من غير إيراد، فحسبت الهامش على الأصول اللي ليها إيراد بس عشان الأصفار ما تضللش الأرقام.

الداتا محاكاة، وأرامكو مذكورة كسياق شغل بس، من غير أي ارتباط بالشركة.
