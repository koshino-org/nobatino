**Read the documentation in your language:**

- 🇮🇷 [فارسی](README.fa.md)
- 🇸🇦 [العربية](README.ar.md)

# 🌰 Nobatino | نوبتینو

> A mobile appointment booking application for barbershops and beauty salons, built with React Native and Expo.

<div align="center">
  <img src="assets/screenshots/nobatino-booking-app-koshino.webp" alt="Nobatino – Online appointment booking app  for barbershops and beauty salons, developed by Koshino" width="400" />
</div>



## 📱 About the Project

Nobatino is a modern mobile application for booking appointments online at barbershops and beauty salons.

The project is designed and developed with a strong focus on **clean architecture**, **full RTL support**, and a **smooth user experience**.

## ✨ Features

- 🔐 Phone number authentication with OTP
- 🛍 Service listings with responsive cards
- 👤 Barber selection with ratings and specialties
- 📅 Date and time selection using the Persian (Jalali) calendar
- ✅ Appointment confirmation and booking with smooth animations
- 📋 Appointment management with upcoming, past, and all filters
- 🌙 Automatic and manual dark mode
- 📱 Fully responsive design for mobile devices and tablets
- 🇮🇷 Full RTL support with Vazirmatn font
- ♿ Accessibility support following modern standards

## 🏗 Architecture

```text
src/
├── app/              # Navigation and Providers
├── core/             # Theme, DI, configuration, utilities
├── shared/           # Shared components and hooks
├── infrastructure/   # HTTP and Storage layers
└── features/         # Feature-based domain modules
    ├── auth/
    ├── services/
    ├── booking/
    ├── appointments/
    └── profile/
```

### Design Principles

- **Feature-Based Architecture** — Each feature is independent and self-contained.
- **Dependency Inversion** — Repositories depend on interfaces rather than implementations.
- **SOLID Principles** — Applied throughout the application layers.
- **Design Patterns** — Repository, Strategy, Factory, Adapter, and Compound Components.

## 🛠 Tech Stack

| Layer            | Technology                            |
| ---------------- | ------------------------------------- |
| Framework        | React Native + Expo                   |
| Language         | TypeScript (strict)                   |
| State Management | Zustand + TanStack Query              |
| Navigation       | React Navigation v6                   |
| Forms            | React Hook Form + Zod                 |
| Animations       | Reanimated 3                          |
| Font             | Vazirmatn                             |
| Calendar         | react-native-ui-datepicker (Jalali)   |
| Testing          | Jest + React Native Testing Library   |
| Code Quality     | ESLint + Prettier + TypeScript strict |

## 🚀 Installation & Setup

```bash
# Install dependencies
npm install

# Start the development server
npx expo start

# Scan the QR code using Expo Go on your phone
```

## 📸 Screenshots

\<div align="center">   \<img src="assets/screenshots/nobatino-booking-app-koshino.webp" alt="Nobatino app screenshot" width="250" />   \<img src="assets/screenshots/nobatino-booking-app-koshino1.webp" alt="Nobatino app screenshot" width="250" />   \<img src="assets/screenshots/nobatino-booking-app-koshino2.webp" alt="Nobatino app screenshot" width="250" />   \<img src="assets/screenshots/nobatino-booking-app-koshino3.webp" alt="Nobatino app screenshot" width="250" />   \<img src="assets/screenshots/nobatino-booking-app-koshino4.webp" alt="Nobatino app screenshot" width="250" /> \</div>

## 🧪 Testing & Code Quality

```bash
# Type checking
npm run typecheck

# Linting
npm run lint

# Automatic code formatting
npm run format
```

## 📄 License

MIT © 2024
