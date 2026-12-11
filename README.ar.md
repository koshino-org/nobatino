**Read the documentation in your language:**

- 🇬🇧 [English](README.en.md)
- 🇮🇷 [فارسی](README.fa.md)

# 🌰 نوبتينو | Nobatino

> تطبيق جوّال لحجز المواعيد في صالونات الحلاقة والتجميل، تم تطويره باستخدام React Native وExpo.

<div align="center">
  <img src="assets/screenshots/nobatino-booking-app-koshino.webp" alt="نوبتينو – تطبيق حجز المواعيد عبر الإنترنت لصالونات الحلاقة والتجميل، تطوير Koshino" width="400" />
</div>

![React Native](https://img.shields.io/badge/React_Native-0.74-61DAFB?logo=react)
![Expo](https://img.shields.io/badge/Expo-SDK_51-000020?logo=expo)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript)
![License](https://img.shields.io/badge/license-MIT-green)

## 📱 نبذة عن المشروع

نوبتينو هو تطبيق جوّال حديث يتيح حجز المواعيد عبر الإنترنت في صالونات الحلاقة والتجميل.

تم تصميم هذا المشروع وتطويره مع التركيز على **البنية المعمارية النظيفة (Clean Architecture)**، و**الدعم الكامل للاتجاه من اليمين إلى اليسار (RTL)**، و**تجربة مستخدم سلسة**.

## ✨ المميزات

- 🔐 تسجيل الدخول باستخدام رقم الهاتف ورمز التحقق لمرة واحدة (OTP).
- 🛍 عرض الخدمات باستخدام بطاقات متجاوبة.
- 👤 اختيار الحلاق مع عرض التقييمات والتخصصات.
- 📅 اختيار التاريخ والوقت باستخدام التقويم الفارسي (جلالي).
- ✅ تأكيد الحجز وتسجيل الموعد مع رسوم متحركة سلسة.
- 📋 إدارة المواعيد مع إمكانية التصفية حسب المواعيد القادمة والسابقة وجميع المواعيد.
- 🌙 الوضع الداكن التلقائي واليدوي.
- 📱 تصميم متجاوب بالكامل للهواتف والأجهزة اللوحية.
- 🇮🇷 دعم كامل للاتجاه من اليمين إلى اليسار (RTL) باستخدام خط Vazirmatn.
- ♿ دعم إمكانية الوصول وفقاً للمعايير الحديثة.

## 🏗 البنية المعمارية

```text
src/
├── app/              # التنقل وموفّرات السياق (Providers)
├── core/             # السمة، حقن التبعيات، الإعدادات والأدوات
├── shared/           # المكونات المشتركة والخطافات (Hooks)
├── infrastructure/   # طبقتا HTTP والتخزين
└── features/         # وحدات المجال وفق بنية قائمة على الميزات
    ├── auth/
    ├── services/
    ├── booking/
    ├── appointments/
    └── profile/
```

### مبادئ التصميم

- **Feature-Based Architecture** — كل ميزة مستقلة ومنفصلة عن بقية الميزات.
- **Dependency Inversion** — تعتمد المستودعات (Repositories) على الواجهات بدلاً من الاعتماد على التطبيقات الفعلية.
- **SOLID Principles** — تطبيق مبادئ SOLID في جميع طبقات التطبيق.
- **Design Patterns** — استخدام أنماط Repository وStrategy وFactory وAdapter وCompound Components.

## 🛠 التقنيات المستخدمة

| الطبقة | التقنية |
|---|---|
| إطار العمل | React Native + Expo |
| لغة البرمجة | TypeScript (strict) |
| إدارة الحالة | Zustand + TanStack Query |
| التنقل | React Navigation v6 |
| النماذج | React Hook Form + Zod |
| الرسوم المتحركة | Reanimated 3 |
| الخط | Vazirmatn |
| التقويم | react-native-ui-datepicker (Jalali) |
| الاختبارات | Jest + React Native Testing Library |
| جودة الكود | ESLint + Prettier + TypeScript strict |

## 🚀 التثبيت والتشغيل

```bash
# تثبيت الحزم
npm install

# تشغيل خادم التطوير
npx expo start

# امسح رمز QR باستخدام تطبيق Expo Go على هاتفك
```

## 📸 لقطات الشاشة

<div align="center">
  <img src="assets/screenshots/nobatino-booking-app-koshino.webp" alt="لقطة شاشة من تطبيق نوبتينو" width="250" />
  <img src="assets/screenshots/nobatino-booking-app-koshino1.webp" alt="لقطة شاشة من تطبيق نوبتينو" width="250" />
  <img src="assets/screenshots/nobatino-booking-app-koshino2.webp" alt="لقطة شاشة من تطبيق نوبتينو" width="250" />
  <img src="assets/screenshots/nobatino-booking-app-koshino3.webp" alt="لقطة شاشة من تطبيق نوبتينو" width="250" />
  <img src="assets/screenshots/nobatino-booking-app-koshino4.webp" alt="لقطة شاشة من تطبيق نوبتينو" width="250" />
</div>

## 🧪 الاختبارات وجودة الكود

```bash
# التحقق من الأنواع
npm run typecheck

# فحص جودة الكود
npm run lint

# تنسيق الكود تلقائياً
npm run format
```

## 📄 الترخيص

MIT © 2024