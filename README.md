# أجواء العالم — World Weather 🌦️

تطبيق أندرويد احترافي لأحوال الطقس في **كل دول العالم** بالعربية
والإنجليزية والفرنسية: ابحث عن دولة أو ولاية أو دائرة أو بلدية أو قرية
أو مدينة، أو حدّد موقعك بـGPS، أو المس أي نقطة على خريطة العالم لترى
طقسها — بخلفيات فوتوغرافية واقعية حسب حالة الطقس والوقت، وأصوات جو أصلية اختيارية تتبع شدة
المطر والرياح والثلج والرعد، وتوقعات ساعية و14 يوماً، وجودة هواء،
ورادار مطر متحرك، والقمر ومواقيت الصلاة، والتاريخين الميلادي والهجري.

A professional Android weather app for **every country on Earth** in
Arabic, English and French: search a country, province, district,
municipality, village or city, use GPS, or tap anywhere on the world
map — with realistic photographic backgrounds by weather and time, optional original weather
sounds that follow rain/wind/snow/thunder intensity, hourly and 14-day
forecasts, air quality, animated rain radar, moon phase and prayer
times, and both Gregorian and Hijri dates.

## الجديد في v1.4.0 — الحزمة العالمية / New in v1.4.0 — Global bundle

- **المطر بالدقيقة** في «الطقس» قبل الساعات القادمة: «يبدأ المطر بعد X
  دقيقة / يتوقف في HH:MM / لا مطر في الساعتين القادمتين» مع منحنى
  للساعتين من بيانات Open-Meteo كل 15 دقيقة (`minutely_15`) واستكمال
  خطي بين النقاط. صدقاً: النماذج الدقيقة 15 دقيقة تغطي أمريكا الشمالية
  وأجزاء من أوروبا الوسطى، وخارجها تُستكمل القيم من التوقعات الساعية،
  فالدقة تقريبية لا راداراً لحظياً.
- **طبقات الخريطة** في «الخريطة» بشريط أزرار: قمر صناعي (صورة أرض Esri،
  ليست غيوماً حية)، رادار مطر RainViewer الماضي المتحرك، وغيوم متوقعة
  وحرارة ملوّنة ورياح بأسهم وعواصف رعدية متوقعة من شبكة نقاط توقعات
  Open-Meteo حول مركز الخريطة. ليست صواعق حية — والواجهة تقول ذلك —
  لأن قمر RainViewer الصناعي العام توقف/قُيّد من 2026-01-01. لمس أي
  نقطة وGPS والبحث باقية.
- **تنبيهاتي** في «المزيد ← الإشعارات ← تنبيهاتي»: قواعدك أنت (حرارة
  أقل/أكثر من قيمة، احتمال مطر فوق نسبة، رياح فوق سرعة، مطر متوقع قبل
  وقت خروجك) تُفحص مع إشعارات الخلفية دون تكرار للقاعدة في اليوم نفسه.
  محسوبة من التوقعات، ليست تحذيرات رسمية.
- **مؤشرات الحياة** في «الطقس»: قيادة ورياضة وجري وزراعة وري وبحر وصيد
  بدرجة وسبب من البيانات الحقيقية. البحر من Open-Meteo Marine (ارتفاع
  الموج وفترته وحرارة الماء) حيث يتوفر، وبعيداً عن الساحل يُقال بصدق
  إنه غير متاح. لا نصائح طبية.
- **طقس الطريق والسفر** في «مدني»: انطلاق ووجهة من البحث/المفضلة، نقاط
  على الخط المستقيم بينهما (تقدير لا مسار طرق فعلي) بطقس كل نقطة ووقت
  وصول من مدة رحلة تختارها، ومدن رحلة بفروق توقيتها عن مدينتك.
- **الأذان والقبلة**: تنبيه عند كل صلاة تفعّله لكل صلاة أو الكل من
  «المزيد ← الأذان والقبلة» (وبطاقة القمر والصلاة في «الطقس»)، بصوت
  تنبيه هادئ **أصلي مولّد لهذا التطبيق** (لا تسجيل أذان محمي) أو صوت
  إشعار الهاتف، وإعادة جدولة عند فتح التطبيق وبعد إقلاع الهاتف. بوصلة
  قبلة حية بحساسات الهاتف مع درجة اتجاه رقمية من مدينتك، ورسالة صادقة
  عند غياب الحساس. المواقيت حسابية وقد تختلف دقيقة عن الرسمية.
- **نشرة صوتية ومثل هذا اليوم** في «الطقس»: زر «استمع لنشرة اليوم» يقرأ
  ملخص مدينتك بلغة الواجهة بمحرك صوت هاتفك (إن توفرت لغته عليه) مع
  إيقاف، وبطاقة «مثل هذا اليوم» من أرشيف Open-Meteo التاريخي: العام
  الماضي ومقارنة اليوم به وبمتوسط سنوات متاحة، مخزّنة مؤقتاً.
- كل ميزات v1.3.0 باقية، ثلاث لغات، حقوق المصمم وصورته كما هي، تحديث
  إجباري GitHub.

- **Minute rain** on Weather: starts-in / stops-at / no rain in two
  hours from Open-Meteo 15-minute data with linear interpolation;
  outside fine-model regions values are interpolated from hourly data,
  so timing is approximate, not live radar.
- **Map layers**: Esri land imagery (not live clouds), past RainViewer
  rain radar, and forecast clouds / coloured temperature / wind arrows /
  forecast thunderstorms from an Open-Meteo grid — not live lightning.
- **My alerts** (More → Notifications): your own rules, checked in the
  background once per rule per day; computed, not official warnings.
- **Life indices**: driving, sport, farming and sea/fishing scores with
  reasons; sea from Open-Meteo Marine where available, honestly marked
  unavailable inland. No medical advice.
- **Road & travel weather** in My Cities: straight-line points (an
  estimate, not a real road route) with arrival weather and city clocks.
- **Adhan & Qibla**: per-prayer alerts with an original calm sound made
  for this app (no protected recording) or the phone notification sound,
  rescheduled on open and after boot; live Qibla compass from phone
  sensors with a numeric bearing. Prayer times are calculated.
- **Voice bulletin & on-this-day**: spoken summary via your phone's TTS
  voice, and last-year/average comparison from the Open-Meteo Archive.

## السابق في v1.3.0 — تصميم واقعي احترافي / New in v1.3.0 — Realistic professional design

- **واجهة واقعية افتراضية**: خلفية فوتوغرافية كاملة الشاشة تتغير حسب
  الحالة والوقت (صافي نهار/ليل، غائم، مطر، ثلج، ضباب، عاصفة، غروب قرب
  الشروق/الغروب) مع تعتيم متدرج ومطر/ثلج خفيف واقعي فوق الصورة، بلا
  شخصيات ولا رسوم كرتونية. المناظر الحية من v1.2.0 بقيت خياراً اختيارياً
  من «المزيد ← المظهر والخلفيات ← المناظر الحية».
- **تنظيم مثل التطبيقات العالمية**: شريط علوي نظيف (بحث، موقعي، صوت،
  قائمة)، بطل مدينة بحرارة ضخمة رشيقة والتاريخين، «الساعات القادمة»
  ولمس ساعة يحدّث البطل والخلفية مع «عودة لالآن»، «14 يوماً» بصفوف
  مرتبة ولمس يوم يعرض تفاصيله، شبكة تفاصيل عمودين (UV ورياح ببوصلة
  ورطوبة ومحسوسة وهطول ورؤية وضغط وشروق/غروب بقوس وجودة هواء وغيوم)،
  قمر وصلاة، نصائح، وبطاقة خريطة/رادار. اسحب أفقياً على البطل أو المس
  النقاط للتنقل بين مدنك المفضلة.
- تنقل سفلي ثابت: **الطقس / مدني / الخريطة / المزيد**. «مدني» بطاقات
  فوتوغرافية مرتبة، و«المزيد» إعدادات مجمعة: اللغة والوحدات،
  الإشعارات، الودجت والخلفية الحية وحرارة الشريط، المنبه، الصوت،
  المظهر والخلفيات، عن المصمم.
- صوت الجو **صامت افتراضياً** في التصميم الاحترافي؛ فعّله من زر الصوت
  أعلى «الطقس» أو «المزيد ← صوت الجو». شاشة بداية وودجتات وخلفية حية
  بمظهر فوتوغرافي واقعي.
- كل ميزات v1.2.0 باقية: بحث دولة/ولاية/دائرة/بلدية/قرية وصوتي، GPS،
  خريطة وقمر صناعي ورادار متحرك، مدني، قمر وصلاة، ثيمات، نصائح،
  مشاركة، إشعارات وملخص صباحي، ودجتات، منبه، حرارة شريط، ثلاث لغات،
  حقوق المصمم وصورته، تحديث إجباري GitHub.

- **Realistic default UI**: full-screen photographic backgrounds by
  condition and time (clear day/night, cloudy, rain, snow, fog, thunder,
  sunset near sunrise/sunset) with an elegant gradient and subtle
  rain/snow. The v1.2.0 living landscapes remain optional under
  More → Appearance & backgrounds → Living scenes.
- Organized like global weather apps: clean top bar, hero city with a
  large slim temperature and both dates, tappable next-hours and 14-day
  forecast, two-column details grid, moon/prayer, tips, map/radar card,
  city page dots, and fixed Weather / My Cities / Map / More navigation.
- Weather sound is **silent by default**; enable it from Home or More.
  Splash, widgets and live wallpaper are photographic/realistic.

## السابق في v1.2.0 — النافذة الحية / New in v1.2.0 — Living window

- **نافذة حية كاملة** في الرئيسية: مشهد مرسوم متحرك أصلي يعكس طقس
  مدينتك الحقيقي — شمس وقمر بموضعهما وطور القمر، مطر بشدته وبركه،
  ثلج، ضباب، برق، قوس قزح، نجوم ويراعات ليلاً وطيور نهاراً، وناس
  بمظلات عند المطر وسيارات وطائرات وأغنام وجمل حسب المنظر. المس
  الشخصيات والسيارات والطيور لتفاعلات مرحة.
- **تمرير الوقت بإصبعك** على المشهد أو بالشريط أسفله عبر الساعات حتى
  14 يوماً، مع زر تشغيل وزر «الآن»، ومنحنى حرارة اليوم وشريط أيام
  قابل للمس.
- **مناظر حية أصلية** من زر المنظر على المشهد أو من «المزيد»: قرية،
  مدينة، شاطئ وبحر، مطار، وادٍ وريف، صحراء جزائرية، مدينتي بمعلمها،
  وصورتي — اختر صورة من المعرض فيعيش الطقس فوقها. الفصول تتبع موقع
  المدينة (مع نصف الكرة الجنوبي) ويمكن فرض فصل يدوياً للتجربة.
- **خلفية حية** من «المزيد ← تعيين الخلفية الحية»: سماء وطقس مدينتك
  على الشاشة الرئيسية وشاشة القفل.
- **حرارة دائمة** في شريط الحالة/الإشعارات و**منبه طقس** بأصوات طبيعة
  أصلية (طيور، مطر، رياح) من «المزيد»، و**ودجتات إضافية**: ساعة وطقس،
  اليوم، الأسبوع، 14 يوماً — إلى جانب الصغير والكبير.
- أصوات المشهد: طيور في الصافي نهاراً وصراصير ليلاً، ومطر ورياح وثلج
  ورعد بشدتها — زر الكتم أعلى الرئيسية.

- **Living window** on Home: an original animated scene mirroring your
  city's real weather — sun/moon position and moon phase, rain with
  puddles, snow, fog, lightning, rainbow, stars and fireflies, people
  with umbrellas, cars, planes, sheep and a camel. Tap characters.
- **Scrub time with your finger** across hours up to 14 days, with play
  and “Now”, a temperature curve and a tappable 14-day strip.
- **Original landscapes** (scene button or More): village, city, beach,
  airport, valley, Algerian desert, your city landmark, and your own
  photo with weather over it. Seasons follow the city's hemisphere.
- **Live wallpaper**, optional **persistent temperature** notification,
  a **weather alarm** with original nature sounds, and extra widgets:
  clock & weather, today, week and 14 days.

## الميزات / Features (v1.1.0)

- **ودجت الشاشة الرئيسية** بحجمين: اضغط مطوّلاً على الشاشة الرئيسية ←
  «ودجت» ← «أجواء العالم» واسحبه. يتحدث وحده ولمسه يفتح التطبيق.
- **إشعارات ذكية** من «المزيد»: ملخص صباحي بوقت تختاره، وتنبيهات
  مطر/عواصف/حرارة شديدة/صقيع/رياح قوية محسوبة من التوقعات (ليست
  تحذيرات رسمية)، كل نوع بمفتاحه.
- **شاشة «مدني»**: مدنك المفضلة بطاقات حية بساعتها المحلية.
- **القمر ومواقيت الصلاة** في الرئيسية: طور القمر وإضاءته، ومواقيت
  حسابية (فجر 18°، عشاء 17°، عصر قياسي) بعدّ تنازلي للصلاة القادمة.
- **ثيمات خلفية** من «المزيد»: حيّ حسب الطقس، فجر ذهبي، ليل نجمي،
  بحري، صحراوي جزائري، أخضر وزاري.
- **رادار مطر متحرك** على الخريطة بتشغيل وشريط زمني.
- **نصائح اليوم**: لباس، قيادة، رياضة، سقي، تجفيف غسيل — من البيانات.
- **بطاقة مشاركة** فنية بصورة طقس مدينتك وحقوق المصمم (زر المشاركة
  بجانب نجمة المفضلة في الرئيسية).
- **بحث صوتي** بالعربية والإنجليزية والفرنسية (زر الميكروفون في البحث)
  وبحث مكتوب يجد الدولة والولاية والدائرة والبلدية والقرية مع نوع كل
  نتيجة وتسلسلها.
- **صوت الجو**: زر مكبر الصوت في أعلى «الطقس» (صامت افتراضياً في
  v1.3.0، ويتوقف عند مغادرة التطبيق).
- شريط تنقل سفلي: الطقس / مدني / الخريطة / المزيد، وشاشة بداية
  جميلة، وتحديث إجباري تلقائي من GitHub.

## التنزيل / Download

نزّل ملف `world-weather.apk` من أحدث إصدار (Releases) وثبّته. التطبيق يفحص
التحديثات عند كل فتح وعند العودة إليه ويحدّث نفسه إجبارياً عند توفر
نسخة أحدث.

Download `world-weather.apk` from the latest Release and install it. The
app checks for updates on launch and on resume and updates itself when a
newer version exists.

## صيغة بصمة التحديث / Update fingerprint format

عند نشر إصدار جديد: الوسم `vX.Y.Z` وأصل واحد اسمه بالضبط
`world-weather.apk`. يتحقق التطبيق من بصمة SHA-256 للملف المنزَّل قبل
التثبيت، ويأخذها من أول مصدر متاح:

1. حقل `digest` الذي يعطيه GitHub تلقائياً لكل أصل: `sha256:<hex>`.
2. أو سطر في ملاحظات الإصدار بصيغة: `SHA-256: <64 حرفاً سداسياً>`.

إن وُجدت بصمة ولم تطابق الملف، رفض التطبيق التثبيت وطلب إعادة التنزيل.

For each release: tag `vX.Y.Z` with a single asset named exactly
`world-weather.apk`. Before installing, the app verifies the file's
SHA-256 from GitHub's asset `digest` (`sha256:<hex>`), or from a
`SHA-256: <64 hex chars>` line in the release notes. A mismatch blocks
installation.

## مصادر البيانات / Data sources

- الطقس والمطر كل 15 دقيقة وشبكة طبقات الخريطة والبحر والأرشيف التاريخي وجودة الهواء والبحث الجغرافي: [Open-Meteo](https://open-meteo.com) (CC BY 4.0) — بيانات البحر تقريبية قرب الساحل وليست للملاحة، والأرشيف إعادة تحليل تاريخية.
- بحث الأماكن الصغيرة (بلديات وقرى) وأسماء الأماكن: Nominatim /
  © OpenStreetMap contributors (ODbL) — تغطية القرى حسب ما هو مرسوم
  في OpenStreetMap، فقد تغيب قرية غير مرسومة فيه.
- الخريطة: © OpenStreetMap contributors (ODbL) — صور القمر الصناعي:
  Esri World Imagery — رادار المطر: RainViewer
- أصوات الجو وصوت تنبيه الصلاة الهادئ والخلفيات والمعالم: أصلية مولّدة ومرسومة لهذا التطبيق، لا تسجيلات محمية. النشرة الصوتية بمحرك صوت الهاتف وبوصلة القبلة بحساساته.

## المصمم / Designer

**صُمم وطُوّر بواسطة دحمون ثامر** — الإدريسية، ولاية الجلفة، الجزائر.
موظف في قطاع التربية — متوسطة عبد الحميد بن باديس، بلدية القديد، ولاية الجلفة.
الهاتف: 0665179511

**Designed & developed by Dahmoun Thameur** — Idrissia, Djelfa, Algeria.
Education sector employee — Abdelhamid Ben Badis Middle School, Guedid, Djelfa.
Phone: 0665179511
