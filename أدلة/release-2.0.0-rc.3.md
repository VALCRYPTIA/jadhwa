# 2.0.0-rc.3 — مرشح تشغيل الاستدلال المتدفق | Operational streaming inference candidate

**ليس إصدارًا مستقرًا شاملًا.** Linux x86-64 CPU FP64، تنفيذ محلي فقط. main يبقى 1.2.0. لا اعتماد GPU/TPU/NPU، تدريب نموذج متصل بمليارات المعاملات، أو تحقق بوابة التدريب متعددة الخطوات 7e-18.

- [إعادة البناء النظيفة](clean-rebuild-stream-session.md): المراجع العامة المثبتة، 11 بذرة مطابقة SHA256؛ 16 اختبار RC2 وثلاث ثنائيات متطابقة. البذرة الافتراضية للملف المتدفق هي stage33 d2fc262563d35a66911a416929657d991d5da45a86b5ef0c99b38c84afdc2455.
- [16M مستقل](stream-16m-serving.md): 128 MiB من الأوزان الفعلية، 4033 طبقة، صف واحد للطلب؛ [دفعات 4M×8](stream-batch.md): 33,554,432 معامل×صف، ليست عدد معاملات مستقل.
- [الجلسة](clean-rebuild-stream-session.md): واجهة_خدمة_جلسة_متدفقة.برهان وواجهة_عميل_جلسة_متدفقة.برهان، حتى 8 طلبات و8 صفوف ضمن حارس 95M؛ لا إخراج جزئي في الوضع الصارم. اختبارات 17 معاملًا فعلية و11 رفضًا.
- [المقارنة المتكافئة](stream-peer-comparison.md): 30 تشغيلًا على 4M×8 مع PyTorch وJAX وTensorFlow وNumPy؛ لا تفوق عام. [تحقق خام اختياري](stream-raw-check.md): stage36 مرشح بذرته 40c8adfd77f8b03e83ffa6d3a299b17a7ce4dd1bf2a8ffa3e2c9cd1ac24cd162، تطابق ورفض مثبتان، أداء 4/6 جولات فقط؛ ليس افتراضيًا.
- **مسار العينة:** انسخ ملفات الاختبار ذات imports الجذرية إلى جذر شجرة بناء منفصلة، ترجم اختبار_عينة_جلسة_متدفقة.برهان (stage33)، وشغله داخل مجلد فارغ مخصص لا يحوي model.fp64. يخرج رأس الشكل والختم وصفين. ترجم خدمة الجلسة والعميل بالبذرة نفسها. أرسل للرأس format = JADHWA-CLASSIFIER-STREAM-BATCH-SESSION-FP64-V1، requests وrow_budget، ثم رأس id/rows وhex لكل طلب. العميل يستقبل سياق seal/outputs/row_budget/request_rows/lines/all_or_nothing، نص الرد الكامل ثم EOF. configured ليس تأهيل الملف، والاحتمال لا يرسل إلا بعد مطابقة ختم كل بايت.
- المسار التكاملي يضم PR#4–#7. هذا فرع إصدار مرشح قابل لإعادة البناء، ليس وسم GitHub Release أو شهادة إنتاج عامة.

**English:** CPU-only FP64 sealed local streaming. The default stage33 build is independently reproduced from public pinned sources; the optional integer raw-validation profile is separate. Start with the session fixture and service/client above. Distinguish independent physical coefficients from parameter×row work, process RSS from host page cache, and inference parity from the unresolved training gate. See the linked reports for exact scope, seed hashes and procedures.
