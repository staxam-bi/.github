# Security & Confidential Data Policy

## Reporting a Security Vulnerability or Privacy Concern

**Do NOT open a public GitHub issue or discussion for security vulnerabilities, privacy exposures, or sensitive report problems.**

Report security issues privately by emailing:

- **Email:** `support@staxam.com`
- **Subject prefix suggestion:** `[Security]` followed by the product name and version (for example: `[Security] Rankora 1.0.0.1`)

Please include:
1. Product name and version (e.g., `STAXAM - Rankora 1.0.0.1`) and installation source (`AppSource`).
2. Host environment (`Power BI Desktop` or `Power BI Service`) and version/browser details.
3. Minimal reproduction steps using **synthetic or invented data**.
4. Description of the potential security or privacy impact.

**Never send** passwords, access keys, tokens, tenant IDs, confidential `.pbix` files, or personal/customer data.

---

## Rankora Data & Privacy Boundary Summary

Per the published [STAXAM - Rankora Privacy Policy](https://staxam.com/products/rankora/privacy/) (last updated 19 November 2026):

- Rankora processes report data locally inside the Power BI visual frame (`Desktop` or browser).
- STAXAM does not receive, collect, or store report data, selections, settings, usage, or device information through Rankora.
- Rankora has no accounts, sign-in, license checks, analytics, telemetry, cookies, or browser storage, and declares an empty privileges list.
- SVG icons set by report authors have scripts, event handlers, and external references stripped before rendering (in `1.0.0.0` and `1.0.0.1`).
- **Version difference (`1.0.0.0` vs `1.0.0.1`):** In `1.0.0.0`, an author-supplied web address in the background image setting caused the browser to request that image. Version `1.0.0.1` removed the background image upload control, draws only embedded (`data:` or `blob:`) images, and ignores web addresses in background image and colour settings.
- Official Privacy Policies:
  - [Rankora Privacy Policy (EN)](https://staxam.com/products/rankora/privacy/) · [سياسة خصوصية Rankora (AR)](https://staxam.com/ar/products/rankora/privacy/)
  - [STAXAM Website Privacy Policy (EN)](https://staxam.com/privacy/) · [سياسة خصوصية الموقع (AR)](https://staxam.com/ar/privacy/)

---

## الإبلاغ الأمني والبيانات السرّية (العربية)

**لا تفتح بلاغًا عامًا (Issue) أو نقاشًا عامًا لأي ثغرة أمنية أو مسألة خصوصية أو بيانات تقارير حسّاسة.**

أرسل البلاغات الأمنية بشكل خاص إلى: **`support@staxam.com`** مع توضيح اسم المنتج والإصدار وخطوات إعادة المشكلة باستخدام **بيانات افتراضية فقط**، ودون إرسال كلمات مرور أو مفاتيح وصول أو ملفات `PBIX` سرّية أو بيانات شخصية أو معرّفات مستأجر.
