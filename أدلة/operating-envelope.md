# الحد التشغيلي المعتمد لجذوة / Accepted operating envelope
قرار 25 ديسمبر 2026: تثبيت الحد التشغيلي للمسار الحالي على نتيجة [جولة التريليون](trillion-repeated-flow.md)، لا رفع السعة تلقائيًا. يسري على فرع محرك التنفيذ الموحد التجريبي؛ لا يغيّر الإصدار المستقر أو خريطة دعم العتاد.

| العقد | الحد |
|---|---:|
| شكل الطبقة الكثيفة المدعومة في المسار المجزأ | 64 → 65,536 |
| الأوزان والانحيازات الكلية | 4,259,840 |
| الصفوف الأساسية الفعلية المخزنة | 2,048 |
| مضاعف التكرار الصريح | 128 |
| الصفوف المنطقية | 262,144 |
| معامل×صف منطقي في تحديث واحد | 1,116,691,496,960 |
| معامل×صف للحمل الأساسي | 8,724,152,320 |
| أقصى فرق مطلق W وB أمام مرجع مستقل FP64 | ≤ 7×10⁻¹⁸ |
| فرق الخسارة قبل التحديث في بوابة التأهيل | ≤ 10⁻¹² |

**محددات العقد:** SGD/MSE على CPU، FP64، مع التكرار الصريح الدقيق للدفعة نفسها وعدم خفض الدقة. المسار العادي لا يتجاوز 2,048 صفًا؛ عامل التكرار محصور في القوى المسموح بها حتى 128. لا يجوز تفسير 262,144 صفًا منطقيًا كصفوف مستقلة أو عدد العمليات المادية المنفذة بواسطة جذوة. تعقيد البيانات المختلفة لا يزول بهذا التمثيل. ليس هذا حدًا مؤهلاً لجميع الشبكات أو المسرعات.

**بوابة التأهيل المستمرة:** لا رفع للحد بمجرد تغيير الثوابت؛ يلزم اجتياز استعادة نموذج وختمه، تحديث كامل ببوابة W/B والخسارة أمام مرجع مستقل، إعادة اختبار مسار الدفعة العادي وحالات الرفض، نشر صارم وفحص زمن التنفيذ والذاكرة. أي إخفاق يبقي العقد المؤهل السابق دون توسعة. الهدف التالي تحسين التكلفة التشغيلية داخل هذا السقف. في الاختبار المؤهل الحالي كان زمن خط الملفات 902 ثانية، وزمن مرجع PyTorch الموسع 182.678 ثانية؛ لا ادعاء تفوق السرعة. القياس السابق ليس SLA عامًا.

**English:** The current experimental repeated-batch CPU FP64 SGD/MSE path is capped at 4,259,840 parameters, 2,048 physical base rows, 128× exact explicit repetition, 262,144 logical rows, and 1,116,691,496,960 logical parameter-row products per update. Ordinary non-repeated flow retains its 2,048-row limit. Qualification requires maximum absolute W and B error ≤ 7e-18 and pre-update loss difference ≤ 1e-12 against an independent FP64 reference, strict checkpoint and publication validation, regression tests, and measured runtime and memory. No automatic capacity increase, claim of distinct rows, trillion physical Jadhwa products, or universal accelerator/network qualification. Existing stable release is unchanged.

دليل الاعتماد / Qualification evidence: [raw results](trillion-repeated-flow.json), [full report](trillion-repeated-flow.md), tested commit [e8ff0cfe](https://github.com/VALCRYPTIA/jadhwa/commit/e8ff0cfe962259f2b3eb3a33ff95a995e38fbabf).

**ترقية 1.1.0 / Stable promotion:** اعتُمد العقد نفسه في الإصدار 1.1.0 لنطاق CPU FP64 دون أي توسعة أو تغيير حسابي. See [release qualification](release-1.1.0.md).
