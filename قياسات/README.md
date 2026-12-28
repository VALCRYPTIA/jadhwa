# قياسات جذوة | Jadhwa benchmarks

تضم هذه الدار برامج القياس المستقلة، دون تعديل لأكوادها. شغّلها في مجلد بناء مؤقت مسطح مع نفس وحدات المكتبة والبذرة المثبتة والوسائط الخاصة بعقد كل قياس. لا تستدل بزمن تشغيل واحد على تفوق شامل؛ ارجع إلى [الأدلة](../أدلة/) و[السجل التاريخي](../توثيق/RELEASE_HISTORY.md).

من جذر المستودع، بعد تحديد مترجم برهان المثبت:

```sh
work=$(mktemp -d)
cp ./*.برهان "$work/"
cp اختبارات/*.برهان "$work/"
cp قياسات/*.برهان "$work/"
cp -R اعتماديات "$work/"
```

**English:** Standalone benchmark programs retain their original source and names. Stage them in an isolated flat build directory, as above, and use the pinned compiler and arguments for the relevant documented measurement. Historical evidence retains its original release-relative paths. See [tests](../اختبارات/README.md).
