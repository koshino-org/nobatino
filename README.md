**Read the documentation in your language:**

- 🇬🇧 [English](README.en.md)
- 🇸🇦 [العربية](README.ar.md)

# 🌰 نوبتینو | Nobatino

> اپلیکیشن رزرو آنلاین نوبت آرایشگاه و سالن زیبایی، توسعه‌یافته با React Native و Expo

<div align="center">
  <img src="assets/screenshots/nobatino-booking-app-koshino.webp" alt="اپلیکیشن نوبتینو – رزرو آنلاین نوبت آرایشگاه و سالن زیبایی، توسعه‌یافته توسط Koshino" width="400" />
</div>

![React Native](https://img.shields.io/badge/React_Native-0.74-61DAFB?logo=react)
![Expo](https://img.shields.io/badge/Expo-SDK_51-000020?logo=expo)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript)
![License](https://img.shields.io/badge/license-MIT-green)

## 📱 درباره‌ی پروژه

نوبتینو یک اپلیکیشن موبایل مدرن برای رزرو آنلاین نوبت آرایشگاه و سالن‌های زیبایی است.

این پروژه با تمرکز بر **معماری تمیز (Clean Architecture)**، **پشتیبانی کامل از راست‌به‌چپ (RTL)** و **تجربه‌ی کاربری روان** طراحی و پیاده‌سازی شده است.

## ✨ امکانات

- 🔐 ورود با شماره موبایل و کد تأیید یک‌بارمصرف (OTP)
- 🛍 نمایش فهرست خدمات با کارت‌های واکنش‌گرا
- 👤 انتخاب آرایشگر بر اساس امتیاز و تخصص
- 📅 انتخاب تاریخ و ساعت با استفاده از تقویم شمسی
- ✅ تأیید و ثبت نوبت همراه با انیمیشن‌های روان
- 📋 مدیریت نوبت‌ها با فیلترهای آینده، گذشته و همه
- 🌙 حالت تاریک خودکار و دستی
- 📱 طراحی واکنش‌گرا برای موبایل و تبلت
- 🇮🇷 پشتیبانی کامل از RTL با فونت وزیرمتن
- ♿ پشتیبانی از قابلیت‌های دسترس‌پذیری (Accessibility)

## 🏗 معماری پروژه

```text
src/
├── app/              # ناوبری و Providerها
├── core/             # تم، تزریق وابستگی، تنظیمات و ابزارهای عمومی
├── shared/           # کامپوننت‌ها و Hookهای مشترک
├── infrastructure/   # لایه‌های ارتباط با سرور و ذخیره‌سازی
└── features/         # ماژول‌های مستقل مبتنی بر Feature
    ├── auth/
    ├── services/
    ├── booking/
    ├── appointments/
    └── profile/
```

### اصول طراحی

- **Feature-Based Architecture:** هر قابلیت در یک ماژول مستقل و خودکفا پیاده‌سازی شده است.
- **Dependency Inversion:** ریپازیتوری‌ها به قراردادها (Interface) وابسته هستند، نه به پیاده‌سازی‌ها.
- **SOLID Principles:** اصول SOLID در لایه‌های مختلف پروژه رعایت شده‌اند.
- **Design Patterns:** استفاده از الگوهای Repository، Strategy، Factory، Adapter و Compound Components.

## 🛠 پشته‌ی فناوری

| لایه | تکنولوژی |
|---|---|
| فریم‌ورک | React Native + Expo |
| زبان برنامه‌نویسی | TypeScript (Strict) |
| مدیریت وضعیت و داده | Zustand + TanStack Query |
| ناوبری | React Navigation v6 |
| مدیریت فرم | React Hook Form + Zod |
| انیمیشن | Reanimated 3 |
| فونت | Vazirmatn |
| تقویم | react-native-ui-datepicker (Jalali) |
| تست | Jest + React Native Testing Library |
| کیفیت کد | ESLint + Prettier + TypeScript Strict |

## 🚀 نصب و اجرا

ابتدا وابستگی‌های پروژه را نصب کنید:

```bash
npm install
```

سپس سرور توسعه را اجرا کنید:

```bash
npx expo start
```

در نهایت، با استفاده از اپلیکیشن Expo Go روی گوشی خود، کد QR نمایش‌داده‌شده را اسکن کنید.

## 📸 تصاویر اپلیکیشن

<div align="center">
  <img src="assets/screenshots/nobatino-booking-app-koshino.webp" alt="تصویر اپلیکیشن نوبتینو" width="250" />
  <img src="assets/screenshots/nobatino-booking-app-koshino1.webp" alt="تصویر اپلیکیشن نوبتینو" width="250" />
  <img src="assets/screenshots/nobatino-booking-app-koshino2.webp" alt="تصویر اپلیکیشن نوبتینو" width="250" />
  <img src="assets/screenshots/nobatino-booking-app-koshino3.webp" alt="تصویر اپلیکیشن نوبتینو" width="250" />
  <img src="assets/screenshots/nobatino-booking-app-koshino4.webp" alt="تصویر اپلیکیشن نوبتینو" width="250" />
</div>

## 🧪 بررسی و کیفیت کد

بررسی صحت تایپ‌ها:

```bash
npm run typecheck
```

بررسی کیفیت کد:

```bash
npm run lint
```

قالب‌بندی خودکار کدها:

```bash
npm run format
```

## 📄 مجوز استفاده

این پروژه تحت مجوز **MIT** منتشر شده است.

MIT © ۱۴۰۳