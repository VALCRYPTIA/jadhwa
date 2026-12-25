# جذوة 1.1.0 — الإصدار المستقر المؤهل
25 ديسمبر 2026 · CPU FP64 · Linux x86-64 · MIT

بناءً على اعتماد ترقية المرشح 1.1.0-rc.1، يقتصر الاستقرار المعلن على نطاق CPU وعقود التشغيل المؤهلة فيه. لا تعديل على مصدر برهان أو بيانات أو اختبارات المرشح بعد التأهيل؛ الترقية هنا تغير وصف النسخة ورقمها والتوثيق فقط. وحدات GPU/TPU/NPU غير المؤهلة تبقى في الفرع التجريبي. لا ادعاء توافق شامل مع PyTorch.

- [دليل البناء والاستخدام المفصل للمرشح الذي اجتاز التأهيل](release-1.1.0-rc.1.md): كل أوامر البناء والواجهة العامة نفسها مع النسخة المستقرة. الفقرات التي تشير إلى حالة انتظار الترقية تاريخية.
- [سجل التأهيل المستقل](release-1.1.0-rc.1-tests.json): 105 برامج اختبار ناجحة وحالة رفض فيض متوقعة؛ سبعة فحوص فرعية لإعادة الاستعادة والتطابق، واجهة الإدخال والتدفق العامة ظلت مؤهلة.
- [السقف التشغيلي](operating-envelope.md): 4,259,840 معاملًا، 2,048 صفًا فعليًا، 128 تكرارًا صريحًا، 262,144 صفًا منطقيًا، 1,116,691,496,960 معامل×صف منطقي؛ بوابة W/B ≤7e-18.
- [الأداء](operating-efficiency.md): من 902 إلى 246 ثانية في نفس خط العمل المؤهل؛ انخفاض أقصى RSS للعامل من 77,772 إلى 43,736 KiB. واجهة الإنتاج في المرشح أعادت الحمل الكامل في 246 ثانية وكل 4,356 ملفًا مطابقة بالبايت. أقصى فرق الوزن أمام مرجع PyTorch الموسع 6.938893903907228e-18.
- الإصدار ليس تريليون عمليات ضرب فعلية، وليس دعمًا عامًا للمسرعات أو منافسة شاملة. أرقام الخطوة الدافئة والتحميل والملفات والذاكرة يجب أن تبقى منفصلة.

**English:** 1.1.0 promotes the qualified CPU FP64 release candidate without changing its tested implementation. See the [candidate setup and usage](release-1.1.0-rc.1.md), [qualification evidence](release-1.1.0-rc.1-tests.json), and [fixed operating contract](operating-envelope.md). The logical trillion figure is repeated-batch work, not physical execution count or unique rows. No unqualified accelerator functionality is promoted. MIT license preserved.
