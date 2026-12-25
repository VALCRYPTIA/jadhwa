# سجل الإصدارات | Changelog

## 1.1.0 — 2026-12-25 (qualified CPU stable)

- تثبيت اعتماد مصفوفة MIT بالنسخة العامة المؤهلة داخل الشجرة، دون حساب أو مستودع خاص (Vendor exact pinned public MIT dependency).
- واجهتا رسم خفيفتان لتجنب حد حجم الشيفرة في المترجم المحمول، مع وحدات الاشتقاق والتدريب والتجزئة الاختيارية (Lightweight graph imports, optional modules).
- واجهات عامة للبيانات الملفية FP64 والتدفق العادي والتكرار الصريح؛ لا مولد بيانات اصطناعية داخل واجهة التشغيل (Public file-backed ingest, training, resume, audit and strict publication).
- دمج انتقائي للوظائف المؤهلة على CPU فقط، وإبقاء خفض GPU/TPU/NPU التجريبي خارج المرشح (Selective promotion, unqualified accelerator export left experimental).
- اعتماد السقف التشغيلي للتريليون المنطقي وبوابة 7e-18، وخط عمل 902→246 ثانية في قياس التحسين السابق مع تطابق الوجهة (Fixed operating envelope, qualified efficiency).
- حفظ الواجهات السابقة دون إزالة مسارات أو تغيير صيغ حفظها. ترقية مرشح الإصدار المؤهل دون تعديل الشيفرة المختبرة. نطاق الاستقرار CPU FP64 فقط.

[دليل الإصدار | Release qualification](أدلة/release-1.1.0.md)

## 1.0.0 — 2026-12-25

- مدخلان موحدان: محمول وأصلي، مع إبقاء كل الواجهات السابقة (Unified portable and native imports).
- تثبيت حدود جلسة التدريب عند التحضير؛ منع توسعة حدود العمل ضمنيًا من تحديث المترجم (Preserve per-session admission limits).
- المسارات المقيسة للضرب الدفعي والتدريب FP64 والحفظ والاستعادة و×99 محفوظة؛ واجهة JSON مستقلة (Existing numerical, training and checkpoint paths retained).
- مرجع تشغيل ثابت وبصمات بناء عامة، واختبارات قبول وحدود دعم موثقة (Pinned public build and release gates).
- تجربة مخزن التدرج المتكرر التي تراجعت سرعتها لم تُدمج (Rejected workspace-pool experiment remains isolated).

[التفاصيل والأدلة | Details and evidence](أدلة/release-1.0.0.md)
