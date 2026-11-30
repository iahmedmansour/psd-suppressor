# Changelog

## v1.11.3 · Stable

A stable release: the cleanup works exactly as in v1.11.2. This version only fixes how the panel looks.

### Design fixes
- **No more flickering in Arabic:** opening **Clean mode** (or any section) no longer makes the panel grow and shrink again and again.
- **Option cards fit the panel:** long Arabic titles now wrap onto two lines, so the icon keeps its shape and the switch always stays inside the card.
- **Cleaner mixed text:** English Photoshop names inside Arabic lines (Smart Objects, Text Layers...) are no longer split across two lines, and "@2x" reads correctly.
- **Aligned link buttons:** the Behance, Instagram, Facebook and WhatsApp icons now sit centered next to their names, in English and Arabic.

### No change to the cleanup
The cleanup engine, licensing and updates are exactly the same as v1.11.2. Your activation stays.

### Update
Download `PSD-Suppressor.ccx` below, double-click it and confirm the install.

---

## الجديد في الإصدار 1.11.3 · مستقر

إصدار مستقر: يعمل التنظيف تمامًا كما في الإصدار 1.11.2، وهذا الإصدار يصلح شكل الواجهة فقط.

### إصلاحات التصميم
- **لا مزيد من الاهتزاز في الواجهة العربية:** فتح قسم «وضع التنظيف» (أو أي قسم آخر) لم يعد يجعل الواجهة تكبر وتصغر باستمرار.
- **بطاقات الخيارات تناسب الواجهة:** أصبحت العناوين العربية الطويلة تنتقل إلى سطر ثانٍ، فتبقى الأيقونة بشكلها ويبقى المفتاح داخل البطاقة دائمًا.
- **نص مختلط أوضح:** أسماء فوتوشوب الإنجليزية داخل الأسطر العربية (Smart Objects وText Layers...) لم تعد تنقسم على سطرين، وتظهر «@2x» بشكل صحيح.
- **أزرار روابط متناسقة:** أصبحت أيقونات Behance وInstagram وFacebook وWhatsApp في منتصف الزر بجوار أسمائها، بالعربية والإنجليزية.

### لا تغيير في التنظيف
محرك التنظيف والتفعيل والتحديثات كما هي تمامًا في الإصدار 1.11.2، ويبقى تفعيلك كما هو.

### التحديث
حمّل `PSD-Suppressor.ccx` من الأسفل، ثم انقر عليه مرتين ووافق على التثبيت.

## v1.11.2

### Fixes
- **Trimming now works in files with artboards.** Images that stick out past their artboard are trimmed to the artboard's edges. Before, the plugin could wrongly think the trim changed the design and skip it.
- **Smarter design check in artboard files:** each artboard is checked inside its own edges.
- **Layers with a mask are trimmed too:** the part outside the artboard (even past the file edge) is removed and the mask is kept exactly as it was.
- **Hidden text is deleted too:** text that is hidden, or inside a hidden group, shows nothing, so it goes like any hidden layer. Visible text is never deleted.
- **Locked layers:** hidden layers that were fully locked (or inside a locked group) were not deleted and could turn visible. They are now unlocked, deleted and checked.
- **Locks stay as they were:** the plugin only unlocks the layers it changes and locks them back one by one. It never locks a whole group, so layers that were not locked stay unlocked.
- **Cleaner History:** the covered-layer check is one History step, so you can always go back to before the cleanup.

- **Real Photoshop names in Arabic:** the Arabic interface now uses Smart Object, Mask, Layer, Artboard, Canvas, Group, History and Cache as Photoshop calls them.

### Design
- **New, cleaner logo:** both shapes now have the same thickness and corners, with no gap at the top.
- **Easier to read:** the text in the panel is a little bigger, in English and Arabic, especially the section titles.
- **Arabic text displays correctly:** Arabic lines that include Photoshop names (Layers, Smart Objects, Canvas...) used to show in the wrong order inside Photoshop. They now read right to left as they should, and "الـ" stays attached to the word after it.
- **New header:** the logo, name and "By @iahmedmansour" are now one sharp image in English and Arabic.
- **Your subscription in one click:** press the **Trial** or **Licensed** badge to activate, or to see your subscription details and Activation ID.

### Update
Download `PSD-Suppressor.ccx` below, double-click it and confirm the install. Your activation stays.

---

## الجديد في الإصدار 1.11.2

### إصلاحات
- **القص يعمل الآن في الملفات التي تحتوي على لوحات عمل.** تُقص الصور الخارجة عن لوحة العمل على حدودها. في السابق كانت الأداة قد تظن خطأً أن القص يغيّر التصميم فتتخطاه.
- **فحص أدق للتصميم في ملفات لوحات العمل:** تُفحص كل لوحة عمل داخل حدودها.
- **تُقص الطبقات ذات الأقنعة أيضًا:** يُحذف الجزء الخارج عن لوحة العمل (حتى ما يتجاوز حدود الملف) ويبقى القناع كما هو تمامًا.
- **تُحذف النصوص المخفية أيضًا:** النص المخفي أو الموجود داخل مجموعة مخفية لا يظهر، فيُحذف كأي طبقة مخفية. ولا تُحذف النصوص الظاهرة أبدًا.
- **الطبقات المقفلة:** كانت الطبقات المخفية المقفلة بالكامل (أو داخل مجموعة مقفلة) لا تُحذف وقد تظهر، والآن يُفك قفلها وتُحذف ويُتحقق من حذفها.
- **يبقى القفل كما كان:** تفك الأداة قفل الطبقات التي تغيّرها فقط وتعيده لكل طبقة على حدة، ولا تقفل مجموعة كاملة أبدًا.
- **سجل أنظف:** فحص الطبقات المحجوبة خطوة واحدة في History، فيمكنك دائمًا الرجوع إلى ما قبل التنظيف.

- **أسماء فوتوشوب الحقيقية في الواجهة العربية:** أصبحت الواجهة تستخدم Smart Object وMask وLayer وArtboard وCanvas وGroup وHistory وCache كما يسميها فوتوشوب.

### التصميم
- **شعار جديد أنظف:** أصبح للشكلين نفس السُمك والزوايا، دون أي فراغ في الأعلى.
- **قراءة أسهل:** كُبّر خط الواجهة قليلًا بالعربية والإنجليزية، وخاصة عناوين الأقسام.
- **العربية تظهر بشكل صحيح:** كانت الأسطر العربية التي تحتوي على أسماء فوتوشوب (Layers وSmart Objects وCanvas...) تظهر بترتيب خاطئ داخل فوتوشوب، وأصبحت الآن تُقرأ من اليمين إلى اليسار كما ينبغي، مع بقاء «الـ» ملاصقة للكلمة التي بعدها.
- **ترويسة جديدة:** الشعار والاسم و«By @iahmedmansour» أصبحت صورة واحدة واضحة بالعربية والإنجليزية.
- **اشتراكك بضغطة:** اضغط على علامة **تجربة** أو **مُفعّل** للتفعيل، أو لعرض تفاصيل اشتراكك ورقم التفعيل.

### التحديث
حمّل `PSD-Suppressor.ccx` من الأسفل، ثم انقر عليه مرتين ووافق على التثبيت. يبقى تفعيلك كما هو.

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
