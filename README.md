# Phonessaas — نظام إدارة محلات الموبايل

واجهة عربية RTL: عملاء، أجهزة وIMEI، مخزون، مبيعات، خزينة، صيانة، وترخيص.
React + Vite + TypeScript، والبيانات محفوظة في المتصفح.

## التشغيل

```bash
npm install
npm run dev          # http://localhost:5173
```

- `npm run build` بيبني نسخة الإنتاج في `dist/`، و`npm run preview` لمعاينتها.
- `dist/` فيه نسخة مبنية جاهزة للفتح مباشرة.

## البيانات

- البيانات محفوظة في متصفح الجهاز؛ خد نسخة احتياطية من إعدادات البرنامج قبل أي تحديث أو نقل جهاز.

## هيكل المشروع

- `src/components` — الشاشات: Dashboard، Customers، Inventory، IMEIManager، Finance، MaintenanceBoard، LicenseActivation، MasterAdmin
- `src/App.tsx` — التوجيه والوضع العام
- `public/brochure.html` — بروشور تعريفي

## ملاحظات

- مفيش متغيرات بيئة ولا سيرفر.
- شاشة الترخيص (`LicenseActivation`) بتتحكم في مدة الاستخدام، و`MasterAdmin` لإدارة الترخيص.
