# أجواء العالم — World Weather 🌦️

تطبيق أندرويد احترافي لأحوال الطقس في **كل دول العالم**: ابحث عن أي مدينة،
أو حدّد موقعك بـGPS، أو المس أي نقطة على خريطة العالم لترى طقسها — بالعربية
والإنجليزية، بخلفيات حية تتغير مع الطقس والنهار والليل، وتوقعات ساعية
و14 يوماً، وجودة هواء، ورادار مطر، والتاريخين الميلادي والهجري.

A professional Android weather app for **every country on Earth**: search any
city, use GPS, or tap anywhere on the world map — in Arabic and English, with
living animated skies, hourly and 14-day forecasts, air quality, rain radar,
and both Gregorian and Hijri dates.

## التنزيل / Download

نزّل ملف `world-weather.apk` من أحدث إصدار (Releases) وثبّته. التطبيق يفحص
التحديثات عند كل فتح ويحدّث نفسه إجبارياً عند توفر نسخة أحدث.

Download `world-weather.apk` from the latest Release and install it. The app
checks for updates on launch and updates itself when a newer version exists.

## صيغة بصمة التحديث / Update fingerprint format

عند نشر إصدار جديد: الوسم `vX.Y.Z` وأصل واحد اسمه بالضبط
`world-weather.apk`. يتحقق التطبيق من بصمة SHA-256 للملف المنزَّل قبل
التثبيت، ويأخذها من أول مصدر متاح:

1. حقل `digest` الذي يعطيه GitHub تلقائياً لكل أصل: `sha256:<hex>`.
2. أو سطر في ملاحظات الإصدار بصيغة: `SHA-256: <64 حرفاً سداسياً>`.

إن وُجدت بصمة ولم تطابق الملف، رفض التطبيق التثبيت وطلب إعادة التنزيل.

For each release: tag `vX.Y.Z` with a single asset named exactly
`world-weather.apk`. Before installing, the app verifies the file's SHA-256
from GitHub's asset `digest` (`sha256:<hex>`), or from a
`SHA-256: <64 hex chars>` line in the release notes. A mismatch blocks
installation.

## مصادر البيانات / Data sources

- الطقس وجودة الهواء والبحث الجغرافي: [Open-Meteo](https://open-meteo.com) (CC BY 4.0)
- الخريطة: © OpenStreetMap contributors (ODbL) — أسماء الأماكن: Nominatim
- صور القمر الصناعي: Esri World Imagery — رادار المطر: RainViewer

## المصمم / Designer

**صُمم وطُوّر بواسطة دحمون ثامر** — الإدريسية، ولاية الجلفة، الجزائر.
موظف في قطاع التربية — متوسطة عبد الحميد بن باديس، بلدية القديد، ولاية الجلفة.
الهاتف: 0665179511

**Designed & developed by Dahmoun Thameur** — Idrissia, Djelfa, Algeria.
Education sector employee — Abdelhamid Ben Badis Middle School, Guedid, Djelfa.
Phone: 0665179511
