# toolchain — النسخ الموحّدة لكل التطبيقات

هذا المستودع هو المصدر الوحيد لنسخ الأدوات المستخدمة في مكعب وFast وFast Tokens، محليًا وعلى GitHub وفي Codex السحابي والسيرفرات.

- الملف الوحيد: `versions.json` — أرقام دقيقة فقط، ممنوع `latest`.
- كل تطبيق يربطه كـ submodule في مجلد `toolchain/`، وكل الفحوصات والسكربتات تقرأ منه.
- الترقية: PR هنا يغيّر الرقم فقط، بموافقة أمجد، وبعد التجربة على بيئة التجربة. بعدها كل تطبيق يحدّث الـ submodule.
- إذا بيئة طلعت مختلفة: نصلّح البيئة، مش الفحوصات.

## For agents (Codex / Claude)
Read versions only from `versions.json`. Never hard-code a version or use `latest` in any app, workflow, Dockerfile, script or Codex environment. Upgrades happen only here, with Amjad's approval.
