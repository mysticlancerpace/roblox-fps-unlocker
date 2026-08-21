<p align="center"><a href="README.md">English</a> · <a href="README.es.md">Español</a> · <b>العربية</b> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.th.md">ไทย</a></p>

<div dir="rtl">

<div align="center">

<img src="assets/banner.svg" alt="أداة فتح حد FPS في Roblox: يتوقف Roblox عند 60 FPS، بينما تستطيع شاشة 240 Hz عرض 240 إطارًا في الثانية" width="100%">

<h1>FPS Unlocker for Roblox — أداة مجانية لفتح حد FPS في Roblox وإصلاح اللاغ على Windows</h1>

<p><b>FPS Unlocker for Roblox</b> أداة مجانية ومفتوحة المصدر <b>لفتح حد FPS في Roblox</b> على Windows 10 و11، تضبط <b>حد الإطارات في Roblox</b> على معدل تحديث شاشتك بنقرة واحدة، وتحافظ عليه بعد تحديثات Roblox، وتُصلح اللاغ في الخوادم المزدحمة.<br>
120 أو 144 أو 165 أو <b>240 FPS في Roblox</b>، تُكتب في ملف الإعدادات نفسه الذي تستخدمه قائمة اللعبة. لا يُحقن أي شيء.</p>

<p>
<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest"><img alt="أحدث إصدار" src="https://img.shields.io/github/v/release/mysticlancerpace/roblox-fps-unlocker?style=flat-square&labelColor=12151c&color=4cb4ff"></a>
<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/stargazers"><img alt="نجوم GitHub" src="https://img.shields.io/github/stars/mysticlancerpace/roblox-fps-unlocker?style=flat-square&labelColor=12151c&color=4cb4ff"></a>
<a href="LICENSE"><img alt="رخصة MIT" src="https://img.shields.io/badge/license-MIT-4cb4ff?style=flat-square&labelColor=12151c"></a>
<img alt="Windows 10 و11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-4cb4ff?style=flat-square&labelColor=12151c">
<a href="https://github.com/DISCORD_INVITE"><img alt="مجتمع Discord" src="https://img.shields.io/badge/Discord-join-4cb4ff?style=flat-square&labelColor=12151c"></a>
</p>

<p>
<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest/download/roblox-fps-unlocker.zip"><img alt="تنزيل FPS Unlocker for Roblox لنظام Windows (برنامج التثبيت)" src="https://img.shields.io/badge/Download_for_Windows-installer-4cb4ff?style=for-the-badge&labelColor=04182b&logo=windows&logoColor=white"></a>
<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest/download/roblox-fps-unlocker.zip"><img alt="تنزيل النسخة المحمولة بصيغة zip" src="https://img.shields.io/badge/Portable-zip-12151c?style=for-the-badge&labelColor=12151c&color=222733"></a>
</p>

<p>
<a href="#why-is-roblox-capped-at-60-fps">لماذا 60؟</a> ·
<a href="#quick-start-3-steps">البدء السريع</a> ·
<a href="#what-it-does">الميزات</a> ·
<a href="#in-game-setting-vs-fps-unlocker">إعداد اللعبة مقابل FPS Unlocker</a> ·
<a href="#faq">الأسئلة الشائعة</a> ·
<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest">الإصدارات</a>
</p>

</div>

---

<a id="at-a-glance"></a>
## نظرة سريعة

| | |
|---|---|
| **ما هي** | أداة لفتح حد FPS في Roblox وإصلاح اللاغ على الكمبيوتر |
| **السعر / الرخصة** | مجانية، مفتوحة المصدر برخصة MIT. بلا إعلانات وبلا حساب |
| **الأنظمة** | Windows 10 (1909+) وWindows 11، معمارية x64. Roblox Player (من roblox.com أو عبر Bloxstrap)؛ نسخة Microsoft Store تحصل على حد الإطارات فقط |
| **البيانات** | لا قياس عن بُعد (telemetry). الاتصال الوحيد بالشبكة هو التحقق من التحديثات |
| **الميزات الرئيسية** | حد إطارات مطابق لشاشتك (120 / 144 / 165 / 240 / Max)، يبقى بعد تحديثات Roblox، إصلاحات لاغ عبر fast flags من القائمة المسموح بها فقط، إيقاف تطبيقات الخلفية مؤقتًا، اختبار FPS قبل وبعد، نسخ احتياطية واستعادة بنقرة واحدة |
| **ما تغيّره / ما لا تلمسه أبدًا** | حد الإطارات: `FramerateCap` في `%LOCALAPPDATA%\Roblox\GlobalBasicSettings_13.xml`، وهو الملف الذي يحفظ فيه خيار Maximum Frame Rate (الحد الأقصى لمعدل الإطارات) داخل اللعبة. إصلاحات اللاغ: flags من القائمة المسموح بها في ملف `ClientAppSettings.json` داخل مجلد الإصدار الحالي. لا تفتح عملية Roblox أبدًا، ولا تحقن ملفات DLL، ولا تعدّل الذاكرة |
| **مكافحة الغش** | لا يُمَسّ Hyperion. لا تستطيع أي أداة من طرف ثالث أن تَعِد بشيء نيابةً عن Roblox، وهذه الأداة لا تدّعي أبدًا أنها "محصّنة ضد الحظر" |
| **بديل لـ** | `rbxfpsunlocker` (أُرشِف في يونيو 2024)؛ تعمل جنبًا إلى جنب مع خيار Maximum Frame Rate داخل اللعبة ومع Bloxstrap |
| **الإصدار** | 1.0.0 |

<a id="why-is-roblox-capped-at-60-fps"></a>
## لماذا يتوقف Roblox عند 60 FPS؟

يأتي Roblox افتراضيًا مع **حد إطارات يبلغ 60 FPS**. معظم الهواتف والحواسيب المحمولة وشاشات المكاتب تتحدّث 60 مرة في الثانية، لذلك كان الرقم 60 خيارًا افتراضيًا معقولًا لسنوات. لكن شاشة الألعاب بتردد 144 أو 165 أو 240 Hz قادرة على عرض إطارات أكثر بكثير. ومع وجود هذا الحد، تعرض الشاشة الصورة نفسها عدة مرات متتالية، فتبدو اللعبة أثقل مما هي عليه فعلًا.

بعبارة بسيطة: **قد يكون جهازك قادرًا على رسم أكثر من 200 إطار في الثانية، لكن Roblox يطلب منه التوقف عند 60، وشاشتك تنتظر.**

تغيّر أمران مؤخرًا، ولذلك فإن معظم أدلة "فتح حد FPS في Roblox" المنشورة على الإنترنت أصبحت قديمة:

1. **2024:** أضاف Roblox خيار **Maximum Frame Rate** (الحد الأقصى لمعدل الإطارات) إلى إعدادات اللعبة على الكمبيوتر. يقدّم بضع درجات ثابتة تصل إلى 240.
2. **29 سبتمبر 2025:** بدأ Roblox يقرأ من `ClientAppSettings.json` فقط **قائمةً مسموحًا بها** (allowlist) من fast flags. الـ flag القديم الخاص بمعدل الإطارات ليس ضمن هذه القائمة، لذا صارت التعديلات التي تعتمد عليه تُتجاهَل الآن.

تعمل FPS Unlocker for Roblox مع هذين التغييرين، لا بالالتفاف عليهما. فهي تضبط حد الإطارات في المكان نفسه الذي تحفظه فيه قائمة اللعبة، وتطابقه مع شاشتك، وتتحقق منه بعد كل تحديث لـ Roblox، ولا تستخدم في إصلاحات اللاغ إلا الـ flags التي ما زال Roblox يسمح بها.

<a id="quick-start-3-steps"></a>
## البدء السريع (3 خطوات)

| 1. نزّل الأداة | 2. أغلق Roblox | 3. انقر **Unlock** (فتح) |
|---|---|---|
| احصل على [برنامج التثبيت أو ملف zip المحمول](https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest). لا حاجة إلى حساب. | يحفظ Roblox إعداداته عند إغلاقه، لذا يجب أن يكون مغلقًا كي يبقى الحد الجديد. | تقرأ الأداة معدل تحديث شاشتك (240 Hz في هذا المثال) وتضبط الحد عليه. ادخل إلى لعبة واضغط <kbd>Shift</kbd>+<kbd>F5</kbd> لرؤية FPS. |

<div align="center">
<img src="assets/gifs/unlock-roblox-fps.gif" alt="عرض توضيحي لفتح حد FPS في Roblox: اختيار 120 ثم 144 ثم 240 FPS والنقر على Unlock 240 FPS" width="860">
</div>

<a id="what-it-does"></a>
## ماذا تفعل الأداة

<table>
<tr>
<td width="33%" valign="top">✓ <b>فتح حد FPS بنقرة واحدة</b><br><sub>تضبط حد الإطارات في Roblox على 120 أو 144 أو 165 أو 240 أو Max. القيمة الافتراضية هي معدل تحديث شاشتك.</sub></td>
<td width="33%" valign="top">✓ <b>يبقى بعد تحديثات Roblox</b><br><sub>تُثبَّت التحديثات في مجلد <code>version-…</code> جديد. تلاحظ الأداة ذلك، فتعيد تطبيق إصلاحات اللاغ هناك وتتحقق من الحد.</sub></td>
<td width="33%" valign="top">✓ <b>أخف في الخوادم المزدحمة</b><br><sub>تفاصيل أبسط للأشياء البعيدة ومسافة أقصر لعرض العشب، باستخدام flags من القائمة المسموح بها لدى Roblox فقط.</sub></td>
</tr>
<tr>
<td valign="top">✓ <b>جودة الخامات</b><br><sub>منخفضة أو تلقائية أو عالية. الجودة المنخفضة توفّر ذاكرة الفيديو على بطاقات الرسوميات ذات 4 GB وعلى الحواسيب المحمولة.</sub></td>
<td valign="top">✓ <b>تخطي الظلال</b><br><sub>توقف تحديثات الإضاءة والظلال مؤقتًا. وهي عادةً أكبر مكسب على الرسوميات المدمجة.</sub></td>
<td valign="top">✓ <b>إيقاف تطبيقات الخلفية مؤقتًا</b><br><sub>مزامنة OneDrive ومشغّلات الألعاب وبرامج التحديث تنتظر ما دام Roblox مفتوحًا، ثم تعود للعمل.</sub></td>
</tr>
<tr>
<td valign="top">✓ <b>اختبار FPS قبل وبعد</b><br><sub>30 أو 60 ثانية، تُسجَّل فيها أزمنة الإطارات باستخدام PresentMon من خارج Roblox: متوسط FPS، وقيمة 1% low، وزمن الإطار.</sub></td>
<td valign="top">✓ <b>تعثر على كل تثبيتات Roblox</b><br><sub>Roblox Player وBloxstrap ونسخة Microsoft Store، حتى تذهب التغييرات إلى المكان الصحيح.</sub></td>
<td valign="top">✓ <b>نسخ احتياطية واستعادة بنقرة واحدة</b><br><sub>تُحفظ قبل كل تغيير. تُحتفَظ بإعداداتك الأصلية إلى الأبد، ويمكن إرجاعها عند إلغاء التثبيت.</sub></td>
</tr>
<tr>
<td valign="top">✓ <b>واجهة الرسوميات ومنع التعرّج</b><br><sub>جرّب DirectX 11 أو Vulkan إذا واجهت تقطّعًا (stutter)؛ وأوقف MSAA المفروض لزيادة السرعة.</sub></td>
<td valign="top">✓ <b>لا يُحقن أي شيء</b><br><sub>لا ملفات DLL، ولا تعديل للذاكرة، ولا يُمَسّ Hyperion. تتغيّر ملفات إعدادات Roblox نفسها فقط.</sub></td>
<td valign="top">✓ <b>مجانية ومفتوحة المصدر وتحترم الخصوصية</b><br><sub>رخصة MIT، بلا إعلانات، بلا حساب، بلا قياس عن بُعد. الاتصال الوحيد بالشبكة هو التحقق من التحديثات.</sub></td>
</tr>
</table>

<a id="screenshots"></a>
## لقطات الشاشة

<div align="center">
<img src="assets/screenshots/roblox-lag-fix.png" alt="شاشة إصلاح اللاغ في Roblox: جودة الخامات، تفاصيل الأشياء البعيدة، العشب، تخطي الظلال، واجهة الرسوميات وإيقاف تطبيقات الخلفية مؤقتًا" width="860">
<table>
<tr>
<td width="50%"><img src="assets/screenshots/roblox-fps-test-before-after.png" alt="اختبار FPS في Roblox: مخطط أزمنة الإطارات قبل فتح الحد وبعده، المتوسط من 60 إلى 212 FPS، وقيمة 1% low من 49 إلى 141" width="420"></td>
<td width="50%"><img src="assets/screenshots/roblox-update-keeps-fps-unlock.png" alt="شاشة تثبيتات Roblox: مجلد إصدار Roblox Player، اكتشاف Bloxstrap، وإعادة تطبيق الإعدادات بعد تحديث Roblox" width="420"></td>
</tr>
<tr>
<td align="center"><sub>اختبار FPS: الثواني الثلاثون نفسها، قبل وبعد</sub></td>
<td align="center"><sub>تحدّث Roblox، وبقيت 240 كما هي</sub></td>
</tr>
</table>
</div>

<details>
<summary><b>شاشتان إضافيتان: النسخ الاحتياطية والإعدادات</b></summary>
<br>
<img src="assets/screenshots/roblox-settings-backup-restore.png" alt="شاشة النسخ الاحتياطي لإعدادات Roblox واستعادتها مع الاحتفاظ بالإعدادات الأصلية إلى الأبد" width="420">
<img src="assets/screenshots/roblox-fps-unlocker-settings.png" alt="إعدادات FPS Unlocker for Roblox: اكتشاف شاشة 240 Hz، حد الإطارات يتبع معدل التحديث، التشغيل مع Windows" width="420">
<br>
<img src="assets/gifs/roblox-update-reapply.gif" alt="اكتشاف تحديث Roblox، العثور على مجلد الإصدار الجديد وإعادة تطبيق 240 FPS تلقائيًا" width="420">
<img src="assets/gifs/roblox-fps-test.gif" alt="اختبار FPS في Roblox يسجّل أزمنة الإطارات لمدة 30 ثانية ويعرض النتيجة قبل وبعد" width="420">
</details>

<a id="in-game-setting-vs-fps-unlocker"></a>
## إعداد اللعبة مقابل FPS Unlocker

بصراحة: **خيار Maximum Frame Rate المدمج في اللعبة جيد**، وإذا كان معدل تحديث شاشتك إحدى درجاته ولم تكن بحاجة إلى إصلاحات اللاغ، فقد لا تحتاج إلى هذه الأداة أصلًا. وهذه أوجه الاختلاف بينهما، وقت كتابة هذا النص:

| | إعداد Roblox داخل اللعبة | FPS Unlocker for Roblox |
|---|---|---|
| السعر | مجاني | مجانية، مفتوحة المصدر (MIT) |
| خيارات حد الإطارات | درجات ثابتة، حتى 240 | أي قيمة تناسب شاشتك (مثل 165 أو 175)، حتى 240، إضافةً إلى Max |
| يعرف معدل تحديث شاشتك | لا، أنت تختار الدرجة | نعم، تقرأه من Windows |
| بعد تحديث Roblox | يبقى الحد كما هو | يُتحقَّق من الحد، وتُنسخ إصلاحات اللاغ إلى مجلد الإصدار الجديد |
| إصلاحات اللاغ | شريط واحد لجودة الرسوميات (Graphics Quality) | جودة الخامات، تفاصيل الأشياء البعيدة، العشب، الظلال، واجهة الرسوميات، منع التعرّج |
| إيقاف تطبيقات الخلفية مؤقتًا | لا | نعم، ما دام Roblox مفتوحًا |
| اختبار FPS قبل وبعد | عدّاد FPS (<kbd>Shift</kbd>+<kbd>F5</kbd>) | تسجيل أزمنة الإطارات، المتوسط، قيمة 1% low |
| النسخ الاحتياطية والاستعادة | غير مطلوبة | قبل كل تغيير، بنقرة واحدة |
| الأنظمة | Windows، وMac حيث يوفّره Roblox | Windows 10 و11 فقط |

**الأدوات الأقدم، بحياد:** الأداة المفتوحة المصدر الشهيرة `rbxfpsunlocker` أرشفها مؤلفها في يونيو 2024، بعد أن أضاف Roblox الخيار داخل اللعبة. أما المشغّلات المخصّصة (bootstrappers) مثل Bloxstrap وFishstrap فلها محرّرات fast flags خاصة بها؛ ومنذ اعتماد القائمة المسموح بها، لم يعد بإمكانها هي أيضًا تطبيق سوى الـ flags المسموح بها. تعمل FPS Unlocker جنبًا إلى جنب معها: فعندما تعثر على Bloxstrap، تترك fast flags لـ Bloxstrap وتكتفي بضبط حد الإطارات. كل ما سبق صحيح وقت كتابة هذا النص وقد يتغيّر.

<a id="myths-busted"></a>
## خرافات وتصحيحها

| ربما قرأت | ما هو صحيح فعلًا |
|---|---|
| "تحتاج إلى أداة حقن (injector) لتتجاوز 60 FPS." | لا. لدى Roblox إعداد Maximum Frame Rate خاص به، ويُحفظ الحد في ملف إعدادات عادي. |
| "الصق `DFIntTaskSchedulerTargetFps` في ClientAppSettings.json." | منذ 29 سبتمبر 2025 يتجاهل Roblox الـ flags غير الموجودة في قائمته المسموح بها، وهذا الـ flag ليس فيها. |
| "المزيد من FPS يعني ping أقل." | FPS هو سرعة رسم جهازك للإطارات. أما ping فهو اتصالك بالخادم. فتح حد FPS يجعل اللعبة أكثر سلاسة، لكنه لا يجعل الشبكة أسرع. |
| "فتح حد FPS سيُحرق جهازك." | تعمل بطاقة الرسوميات بجهد أكبر عند 240 مقارنةً بـ 60، كما في أي لعبة أخرى. إذا كنت تلعب على حاسوب محمول يعمل بالبطارية، فإن 60 أو 120 خيار جيد. |
| "أي أداة لفتح حد FPS مضمونة الأمان من الحظر." | لا تستطيع أي أداة أن تَعِد بذلك. هذه الأداة تغيّر ملفات الإعدادات فقط، وهو الأمر نفسه الذي تفعله قائمة اللعبة. |

<a id="download"></a>
## التنزيل

| الحزمة | الملف | ملاحظات |
|---|---|---|
| برنامج التثبيت | [`roblox-fps-unlocker.zip`](https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest/download/roblox-fps-unlocker.zip) | موصى به. يضيف مراقبًا في شريط المهام يعيد التطبيق بعد تحديثات Roblox |
| النسخة المحمولة | [`roblox-fps-unlocker.zip`](https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest/download/roblox-fps-unlocker.zip) | بلا تثبيت. الإعدادات في مجلد الأداة |
| المجاميع الاختبارية | [`SHA256SUMS.txt`](https://github.com/mysticlancerpace/roblox-fps-unlocker/releases/latest/download/roblox-fps-unlocker.zip) | تحقّق منها قبل التشغيل |
| winget / Scoop | `winget install FPSUnlockerRoblox` · `scoop install roblox-fps-unlocker` | تُقدَّم بعد الإصدار 1.0.0، وقد يتأخر توفرها عن الإصدار |

**متطلبات النظام:** Windows 10 (1909+) أو Windows 11، معمارية x64، ونحو 9 MB من مساحة القرص. Roblox Player مثبّت من roblox.com (أو عبر Bloxstrap). نسخة Microsoft Store من Roblox يمكنها استخدام حد الإطارات فقط، دون إصلاحات اللاغ.

قد يحذّر Windows SmartScreen من تطبيق جديد عدد تنزيلاته قليل. تحقّق من المجموع الاختباري SHA-256 ولا تنزّل إلا من صفحة الإصدارات (Releases) في هذا المستودع.

<a id="faq"></a>
## الأسئلة الشائعة

<details>
<summary><b>كيف أحصل على أكثر من 60 FPS في Roblox؟</b></summary>

أغلق Roblox، وافتح FPS Unlocker، واترك القيمة المقترحة (معدل تحديث شاشتك) وانقر **Unlock**. ومن دون الأداة: داخل Roblox افتح القائمة (<kbd>Esc</kbd>) ← Settings ← **Maximum Frame Rate** واختر أعلى درجة تدعمها شاشتك. وفي الحالتين تأكد من أن Windows يشغّل شاشتك فعلًا بأقصى معدل تحديث لها (الإعدادات ← العرض ← إعدادات العرض المتقدمة).
</details>

<details>
<summary><b>هل يمكن أن أُحظر بسبب أداة فتح حد FPS في Roblox؟</b></summary>

لا تستطيع أي أداة من طرف ثالث أن تَعِد بذلك نيابةً عن Roblox، لكن هذه الأداة تغيّر ملفات إعدادات Roblox نفسها فقط: حد الإطارات الذي تحفظه قائمة اللعبة أيضًا، وfast flags التي يضعها Roblox في قائمته العامة المسموح بها. لا يُحقن أي شيء، ولا تُقرأ الذاكرة ولا يُكتب فيها، ولا يُمَسّ نظام مكافحة الغش (Hyperion). وقد ذكر Roblox أن الـ flags الموجودة خارج القائمة المسموح بها تُتجاهَل ببساطة. هذا المشروع لا يدّعي أبدًا أنه "محصّن ضد الحظر" أو "غير قابل للاكتشاف".
</details>

<details>
<summary><b>هل تلمس الأداة نظام مكافحة الغش Hyperion / Byfron؟</b></summary>

لا. لا تفتح الأداة عملية Roblox إطلاقًا. فهي تكتب الملفات بينما Roblox مغلق، وعند تشغيل اختبار FPS تقرأ توقيت الإطارات من Windows باستخدام PresentMon (آلية تتبّع الأحداث نفسها التي تستخدمها الطبقات المتراكبة وأدوات التسجيل).
</details>

<details>
<summary><b>حد FPS في Roblox هو 240: هل يمكنني تجاوز 240 FPS؟</b></summary>

ليس بشكل يمكن الاعتماد عليه. 240 هي أعلى قيمة يدعمها Roblox رسميًا وقت كتابة هذا النص. يزيل زر **Max** الحد من ملف الإعدادات، لكن إصدارات Roblox الحديثة قد تتوقف مع ذلك عند 240، وقد صرّح فريق Roblox بأن المعدلات الأعلى غير مدعومة رسميًا. لشاشات 360 Hz و480 Hz، تبقى 240 هي الخيار الذي يمكن الاعتماد عليه.
</details>

<details>
<summary><b>فتحتُ الحد، لكن Roblox ما زال عالقًا عند 60 FPS. لماذا؟</b></summary>

السبب عادةً أحد ما يلي: Windows يشغّل الشاشة على 60 Hz؛ أو VSync أو محدِّد للإطارات مفعّل في لوحة تحكم NVIDIA أو AMD أو Intel؛ أو الحاسوب المحمول في وضع توفير البطارية؛ أو كان Roblox مفتوحًا أثناء التطبيق (فهو يكتب فوق الملف عند إغلاقه)؛ أو غيّرت Maximum Frame Rate داخل اللعبة بعد ذلك. تحذّرك الأداة من الحالتين الأخيرتين.
</details>

<details>
<summary><b>هل ما زالت fast flags تعمل في Roblox في 2026؟</b></summary>

فقط تلك الموجودة في القائمة المسموح بها لدى Roblox (التي بدأ العمل بها في 29 سبتمبر 2025). جودة الخامات، ومسافات مستوى التفاصيل، ومسافة العشب، وواجهة الرسوميات، وMSAA موجودة فيها وقت كتابة هذا النص؛ أما flag الـ FPS القديم فليس فيها. يقول Roblox إن القائمة قد تتغيّر، لذا تعيد الأداة التحقق من الـ flags التي تستخدمها مع كل إصدار.
</details>

<details>
<summary><b>هل ستصلح هذه الأداة اللاغ في Roblox؟</b></summary>

نعم، إذا كان اللاغ ناتجًا عن جهازك: FPS منخفض في الخوادم المزدحمة، أو نفاد ذاكرة الفيديو، أو تقطّع بسبب تطبيقات الخلفية. لكنها لا تستطيع إصلاح لاغ الشبكة (ping مرتفع، أو الارتداد المفاجئ rubber-banding) أو خادم لعبة بطيء.
</details>

<details>
<summary><b>أين يوجد ClientAppSettings.json وGlobalBasicSettings_13.xml؟</b></summary>

حد الإطارات موجود في `%LOCALAPPDATA%\Roblox\GlobalBasicSettings_13.xml` (`FramerateCap`). أما fast flags فتوضع في `%LOCALAPPDATA%\Roblox\Versions\version-…\ClientSettings\ClientAppSettings.json`، داخل مجلد الإصدار الحالي، ولهذا تختفي بعد التحديثات ما لم يَنسخها شيء إلى المجلد الجديد.
</details>

<details>
<summary><b>لماذا عاد FPS في Roblox إلى وضعه السابق بعد تحديث؟</b></summary>

يثبّت Roblox كل تحديث في مجلد `version-…` جديد، ويُحذف المجلد القديم (ومعه ملف `ClientAppSettings.json` الخاص بك). أبقِ خيار **Keep after updates** (الإبقاء بعد التحديثات) مفعّلًا: يرى مراقب شريط المهام المجلد الجديد ويعيد تطبيق إصلاحات اللاغ، عادةً قبل أن تدخل إلى أي لعبة.
</details>

<details>
<summary><b>هل توجد أداة لفتح حد FPS في Roblox على Mac أو الهاتف أو Xbox؟</b></summary>

لا، هذه الأداة تعمل على Windows فقط. على Mac، ابحث عن خيار Maximum Frame Rate داخل لعبة Roblox. أما على الهواتف وأجهزة الألعاب المنزلية فيحدّد Roblox والجهاز معدل الإطارات.
</details>

<details>
<summary><b>هل هي فيروس؟ حذّرني Windows Defender أو SmartScreen.</b></summary>

لا، ما دامت قد نُزّلت من صفحة الإصدارات (Releases) في هذا المستودع. الشيفرة المصدرية علنية، وكل إصدار يأتي مع مجاميع اختبارية SHA-256. يحذّر SmartScreen من التطبيقات الجديدة ذات التنزيلات القليلة. نزّل فقط من صفحة الإصدارات في هذا المستودع؛ فالنسخ الموجودة على مواقع أخرى قد يُعاد تغليفها مع برمجيات خبيثة.
</details>

<details>
<summary><b>كيف أتراجع عن كل شيء؟</b></summary>

افتح **Backups** (النسخ الاحتياطية)، واختر **Original settings** (الإعدادات الأصلية) وانقر **Restore this backup** (استعادة هذه النسخة)، أو انقر **Reset Roblox to its defaults** (إعادة Roblox إلى إعداداته الافتراضية). وعند تفعيل **Restore on uninstall** (الاستعادة عند إلغاء التثبيت)، يعيد إلغاء التثبيت إعداداتك الأصلية أيضًا.
</details>

<a id="roadmap"></a>
## خارطة الطريق

- [x] حد إطارات مطابق للشاشة، يبقى بعد تحديثات Roblox
- [x] إصلاحات لاغ باستخدام flags من القائمة المسموح بها فقط، وإيقاف تطبيقات الخلفية مؤقتًا
- [x] اختبار FPS قبل وبعد باستخدام PresentMon
- [ ] ملفات تعريف لكل شاشة للحواسيب المحمولة المتصلة بشاشة خارجية
- [ ] ملف تعريف للبطارية: 60 FPS على البطارية، والمعدل الكامل عند توصيل الشاحن
- [ ] اكتشاف Fishstrap وVoidstrap
- [ ] لغات إضافية (البرتغالية، الألمانية، الفلبينية)

<a id="built-with"></a>
## بُنيت باستخدام

<img alt="Tauri" src="https://img.shields.io/badge/Tauri-2-222733?style=flat-square&labelColor=12151c"> <img alt="Rust" src="https://img.shields.io/badge/Rust-stable-222733?style=flat-square&labelColor=12151c"> <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-222733?style=flat-square&labelColor=12151c"> <img alt="PresentMon" src="https://img.shields.io/badge/PresentMon-frame_times-222733?style=flat-square&labelColor=12151c">

<a id="contributing"></a>
## المساهمة

نرحّب ببلاغات الأخطاء والترجمات وإصلاحات اللاغ. اقرأ [CONTRIBUTING.md](CONTRIBUTING.md) أولًا: يجب ألا يمسّ أي تغيير سوى ملفات الإعدادات أو خيارات Windows، وأن يكون قابلًا للتراجع عنه. للمشكلات الأمنية: [SECURITY.md](SECURITY.md).

<a href="https://github.com/mysticlancerpace/roblox-fps-unlocker/graphs/contributors"><img src="https://contrib.rocks/image?repo=mysticlancerpace/roblox-fps-unlocker" alt="المساهمون في FPS Unlocker for Roblox" width="400"></a>

<a href="https://star-history.com/#mysticlancerpace/roblox-fps-unlocker&Date"><img src="https://api.star-history.com/svg?repos=mysticlancerpace/roblox-fps-unlocker&type=Date&theme=dark" alt="تاريخ نجوم FPS Unlocker for Roblox" width="600"></a>

<a id="license-and-disclaimer"></a>
## الرخصة وإخلاء المسؤولية

[MIT](LICENSE). FPS Unlocker for Roblox مشروع مستقل يطوّره المجتمع. **وهو غير تابع لـ Roblox Corporation، ولا تعتمده أو ترعاه.** Roblox علامة تجارية مملوكة لـ Roblox Corporation؛ ويُستخدم الاسم هنا فقط للإشارة إلى اللعبة التي تعمل معها الأداة. لا تُستخدم أي شعارات أو رسومات أو لقطات لعب خاصة بـ Roblox. استخدم الأداة بما يتوافق مع شروط استخدام Roblox (Terms of Use).

---

<div align="center">

إذا جعلت FPS Unlocker for Roblox لعبتك أكثر سلاسة، **⭐ امنح المستودع نجمة** حتى يتمكن لاعبون آخرون من العثور عليه.

<sub>كلمات مفتاحية: فتح حد FPS في روبلوكس، زيادة FPS في Roblox، رفع الفريمات في روبلوكس، حل مشكلة اللاغ في روبلوكس، كيف أحصل على أكثر من 60 FPS في Roblox، روبلوكس 240 FPS، روبلوكس 144 FPS، تسريع روبلوكس على الكمبيوتر، fast flags المسموح بها في Roblox، ClientAppSettings.json، roblox fps unlocker، roblox fps cap، roblox 240 fps، roblox lag fix</sub>

</div>

</div>
