**Read the documentation in your language:**

- 🇬🇧 [English](README.en.md)
- 🇸🇦 [العربية](README.ar.md)

🌰 نوبتینو | Nobatino

اپلیکیشن رزرو آنلاین نوبت آرایشگاه و سالن زیبایی، توسعه‌یافته با React Native و Expo

<div align="center">   <img src="assets/screenshots/nobatino-booking-app-koshino.webp" alt="اپلیکیشن نوبتینو – رزرو آنلاین نوبت آرایشگاه و سالن زیبایی با React Native – ساخته‌شده توسط Koshino" width="400" /> </div>






📱 درباره پروژه

نوبتینو یک اپلیکیشن موبایل مدرن برای رزرو آنلاین نوبت آرایشگاه‌ها و سالن‌های زیبایی است.

این پروژه با تمرکز بر معماری تمیز (Clean Architecture)، پشتیبانی کامل از راست‌چین (RTL) و تجربه کاربری روان طراحی و پیاده‌سازی شده است.

✨ امکانات

🔐 ورود با شماره موبایل و کد تأیید یک‌بارمصرف (OTP)

🛍 نمایش خدمات در قالب کارت‌های ریسپانسیو

👤 انتخاب آرایشگر بر اساس امتیاز و تخصص

📅 انتخاب تاریخ و ساعت با استفاده از تقویم شمسی

✅ تأیید و ثبت نوبت همراه با انیمیشن‌های روان

📋 مدیریت نوبت‌ها با فیلترهای آینده، گذشته و همه

🌙 پشتیبانی از حالت تاریک خودکار و دستی

📱 طراحی ریسپانسیو برای موبایل و تبلت

🇮🇷 پشتیبانی کامل از RTL با فونت وزیرمتن

♿ رعایت اصول دسترس‌پذیری (Accessibility)

🏗 معماری پروژه

src/
├── app/              # ناوبری و Providerها
├── core/             # تم، تزریق وابستگی، تنظیمات و ابزارهای عمومی
├── shared/           # کامپوننت‌ها و Hookهای مشترک
├── infrastructure/   # لایه ارتباطات HTTP و ذخیره‌سازی
└── features/         # ماژول‌های مستقل مبتنی بر Feature
    ├── auth/
    ├── services/
    ├── booking/
    ├── appointments/
    └── profile/

اصول طراحی

Feature-Based Architecture: هر قابلیت در یک ماژول مستقل و خودکفا پیاده‌سازی شده است.

Dependency Inversion: ریپازیتوری‌ها به Interface وابسته هستند، نه به پیاده‌سازی‌ها.

SOLID Principles: اصول SOLID در لایه‌های مختلف پروژه رعایت شده‌اند.

Design Patterns: استفاده از الگوهای Repository، Strategy، Factory، Adapter و Compound Components.

🛠 استک فنی

لایه

تکنولوژی

Framework

React Native + Expo

زبان برنامه‌نویسی

TypeScript (Strict)

مدیریت وضعیت و داده

Zustand + TanStack Query

ناوبری

React Navigation v6

مدیریت فرم و اعتبارسنجی

React Hook Form + Zod

انیمیشن

Reanimated 3

فونت

Vazirmatn

تقویم

react-native-ui-datepicker (Jalali)

تست

Jest + React Native Testing Library

کیفیت کد

ESLint + Prettier + TypeScript Strict

🚀 نصب و اجرا

ابتدا وابستگی‌های پروژه را نصب کنید:

npm install

سپس سرور توسعه را اجرا کنید:

npx expo start

در نهایت، کد QR نمایش‌داده‌شده را با اپلیکیشن Expo Go روی گوشی اسکن کنید.

📸 اسکرین‌شات‌ها

<div align="center">
  <img src="assets/screenshots/nobatino-booking-app-koshino.webp" alt="اسکرین‌شات اپلیکیشن نوبتینو" width="250" />
  <img src="assets/screenshots/nobatino-booking-app-koshino1.webp" alt="اسکرین‌شات اپلیکیشن نوبتینو" width="250" />
  <img src="assets/screenshots/nobatino-booking-app-koshino2.webp" alt="اسکرین‌شات اپلیکیشن نوبتینو" width="250" />
  <img src="assets/screenshots/nobatino-booking-app-koshino3.webp" alt="اسکرین‌شات اپلیکیشن نوبتینو" width="250" />
  <img src="assets/screenshots/nobatino-booking-app-koshino4.webp" alt="اسکرین‌شات اپلیکیشن نوبتینو" width="250" />
</div>

🧪 تست و کیفیت کد

بررسی صحت تایپ‌ها:

npm run typecheck

بررسی کیفیت کد:

npm run lint

فرمت خودکار کدها:

npm run format

📄 مجوز استفاده

این پروژه تحت مجوز MIT منتشر شده است.

MIT © ۱۴۰۳