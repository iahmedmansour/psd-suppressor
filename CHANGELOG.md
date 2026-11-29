# Changelog

## v1.11.1

### New
- **Run & Save button.** It cleans the file, then opens the save window with the name ready: your file name + `_optimized.psd`. The open file stays as it is. **Run** still cleans without saving.

### Fixes
- **Hidden layers no longer show up after cleanup.** Deleting a group used to leave the layers inside it behind, so they could appear in the design. Now everything inside is removed with the group.
- **Layers inside a hidden group are deleted too,** even if their own eye is on, because they don't show.
- **Smart Objects are converted reliably,** keeping their mask, layer style, opacity and clipping. Any that can't be converted safely stay as they are and are listed in the details.
- **Masks are never removed.** The "Apply layer masks" option was removed.
- **Every layer keeps its visibility, opacity, blend mode and locks** exactly as before.
- **Design check:** every step is compared with how the file looked before. If a step would change anything visible, only that step is undone and the rest of the cleanup stays.
- **The update badge is shorter** ("Update") so it never covers the plugin name.
- **Your activation now survives updates.** If you updated to 1.11.0 and the plugin went back to Trial, paste your key once more and it will stay.

### Update
Download `PSD-Suppressor.ccx` below, double-click it and confirm the install.

---

## الجديد في الإصدار 1.11.1

### إضافات
- **زر «تشغيل وحفظ».** ينظّف الملف ثم يفتح نافذة الحفظ والاسم جاهز: اسم ملفك متبوعًا بـ `_optimized.psd`، ويبقى الملف المفتوح كما هو. أما زر **تشغيل** فينظّف دون حفظ.

### إصلاحات
- **لم تعد الطبقات المخفية تظهر بعد التنظيف.** كان حذف المجموعة يترك الطبقات التي بداخلها فتظهر في التصميم، والآن تُحذف معها.
- **تُحذف الطبقات الموجودة داخل مجموعة مخفية** حتى لو كانت عينها مفتوحة، لأنها لا تظهر.
- **تحويل الكائنات الذكية أصبح أدق،** مع الحفاظ على القناع والتأثيرات والشفافية وقناع القص. وما لا يمكن تحويله بأمان يبقى كما هو ويُذكر في التفاصيل.
- **لا يُحذف أي قناع.** أُزيل خيار «تطبيق أقنعة الطبقات».
- **تبقى لكل طبقة حالة ظهورها وشفافيتها ونمط المزج والقفل** كما كانت تمامًا.
- **فحص التصميم:** تُقارَن كل خطوة بشكل الملف السابق، وإن كانت ستغيّر أي شيء ظاهر يُتراجع عن تلك الخطوة وحدها ويبقى باقي التنظيف.
- **علامة التحديث أصبحت أقصر** («تحديث») حتى لا تغطي اسم الأداة.
- **يبقى التفعيل بعد التحديثات.** إن عادت الأداة إلى وضع التجربة بعد تحديث 1.11.0، الصق مفتاحك مرة أخرى وسيبقى.

### التحديث
حمّل `PSD-Suppressor.ccx` من الأسفل، ثم انقر عليه مرتين ووافق على التثبيت.

## v1.11.0

### New
- **One Run button at the top.** It cleans the open file right away, with no save window. Save the file yourself when you're happy with it.
- **Safe clean switch** in the new **Clean mode** section. On = Safe preset, off = Deep Clean. Deep Clean is the default.
- **Collapsible sections.** Tap a section to open it; opening another closes the first. Each section shows how many options are on (like 3/4).
- **Full Arabic interface in Modern Standard Arabic.**
- **WhatsApp button** in the About card.

### Fixes
- **Clipping masks are protected.** A clipped layer and the layer it clips to are never deleted or trimmed. Before, deleting a hidden or empty base shape made the image clipped into it show at full size.
- **Deep Clean no longer skips Smart Objects that contain text,** so it saves more space. Text layers themselves are still never deleted.
- **No more `_optimized_optimized.psd` names,** because Run no longer saves a copy by itself.
- **Arabic layout:** the header stays on one line, the sentence order and the final period are correct, and the counters read right to left with clearer labels.
- **Switches and rounded corners** now draw cleanly inside Photoshop.
- **Minimum panel width** so the header never overlaps.

### Update
Download `PSD-Suppressor.ccx` below, double-click it and confirm the install. Your license stays active.

---

## الجديد في الإصدار 1.11.0

### إضافات
- **زر تشغيل واحد في الأعلى:** ينظّف الملف المفتوح مباشرة دون نافذة حفظ، واحفظ الملف بنفسك متى شئت.
- **مفتاح "تنظيف آمن"** في قسم **وضع التنظيف**: عند التفعيل يطبّق الإعداد الآمن، وعند الإيقاف يعمل التنظيف العميق، وهو الافتراضي.
- **أقسام قابلة للطي:** يُفتح قسم واحد في كل مرة، ويظهر بجانب كل قسم عدد الخيارات المفعّلة.
- **واجهة عربية كاملة بالفصحى.**
- **زر واتساب** في بطاقة النبذة.

### إصلاحات
- **حماية أقنعة القص (Clipping Mask):** لا تُحذف ولا تُقص الطبقة المقصوصة ولا الطبقة التي تُقص عليها. في السابق كان حذف شكل أساسي مخفي أو فارغ يُظهر الصورة المقصوصة بحجمها الكامل.
- **التنظيف العميق لم يعد يتخطى الكائنات الذكية التي تحتوي على نصوص،** فيوفّر مساحة أكبر، وتبقى طبقات النصوص نفسها محمية من الحذف.
- **انتهت مشكلة الأسماء المكررة** مثل `_optimized_optimized.psd`، لأن التشغيل لم يعد يحفظ نسخة تلقائيًا.
- **تحسين الواجهة العربية:** العنوان في سطر واحد، وترتيب الجمل والنقطة في مكانها الصحيح، والأرقام من اليمين إلى اليسار بتسميات أوضح.
- **المفاتيح والحواف المستديرة** تظهر بشكل سليم داخل فوتوشوب.
- **حد أدنى لعرض اللوحة** حتى لا يتداخل العنوان.

### التحديث
حمّل `PSD-Suppressor.ccx` من الأسفل، ثم انقر عليه مرتين ووافق على التثبيت. يبقى ترخيصك مفعّلًا.

## v1.10.0

First public release: Safe and Deep Clean presets, preview, trial and activation, update check.
