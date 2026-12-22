<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# ملفات مؤقتة

**ملفات وأدلة مؤقتة**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

**العربية** · [English](docs/en/README.md)

</div>

<div dir="rtl">

تنشئ الحزمة ملفات وأدلة بأسماء لا يمكن تخمينها وليست مستعملة، في الدليل المؤقت للنظام أو في دليل يختاره البرنامج.

## الميزات

- أسماء من بادئة و64 بتا عشوائيا من النظام
- لا يفتح مسار موجود ولا يعاد استعماله
- تعاد الملفات مفتوحة جاهزة للكتابة

## التثبيت

باستعمال [سوباكس](https://github.com/sultan-language/supax)، من دليل المشروع:

<div dir="ltr">

```sh
supax add tempfile
```

</div>

## الوحدات

| الوحدة | الاسم الإنجليزي | المحتوى |
|---|---|---|
| `ملفات_مؤقتة.مؤقت` | `tempfile.temporary` | إنشاء الملفات والأدلة المؤقتة |

## ملاحظات

- لا يحذف شيء تلقائيا، والبرنامج يزيل ما أنشأه.

## الترخيص

[MIT](LICENSE)

</div>
