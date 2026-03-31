# Dirhami 💰

> A cross-platform personal expense tracker built with Flutter.

![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?style=flat&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-6DB33F?style=flat&logo=spring-boot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat&logo=postgresql&logoColor=white)

---

## 📋 Overview

Dirhami (درهمي) is a personal finance app that helps you track daily expenses, manage budgets by category, and visualize your spending habits through monthly charts — available on both Android and iOS from a single codebase.

---

## ✨ Features

- 💸 Log expenses with category, amount, date and notes
- 🗂️ Custom budget per category (food, transport, bills, etc.)
- 📊 Monthly summary charts (bar & pie)
- 🔄 Cross-device sync via REST API backend
- 💾 Local persistence (offline-first with sync on reconnect)
- 🌙 Dark / light theme
- 🌍 Multi-currency support (MAD, EUR, USD)

---

## 🏗️ Architecture

```
dirhami/
├── mobile/                       # Flutter application
│   └── lib/
│       ├── core/                 # Theme, constants, DI, routing
│       ├── data/
│       │   ├── local/            # SQLite / Hive local storage
│       │   └── remote/           # REST API client (Dio)
│       ├── domain/               # Models, repository interfaces
│       └── features/
│           ├── expenses/         # Add / list / edit expenses
│           ├── budgets/          # Budget setup per category
│           ├── analytics/        # Charts & monthly summaries
│           └── settings/         # Currency, theme, account
└── backend/                      # Spring Boot REST API
    └── src/main/java/com/dirhami/
        ├── domain/               # Entities
        ├── application/          # Use cases
        ├── infrastructure/       # JPA repos
        └── api/                  # REST controllers
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Mobile | Flutter 3, Dart, Riverpod (state management) |
| Local storage | Hive / SQLite |
| HTTP client | Dio |
| Charts | fl_chart |
| Backend | Java 17, Spring Boot 3 |
| Database | PostgreSQL |
| Auth | JWT |
| DevOps | Docker, GitHub Actions |

---

## 🚀 Getting Started

### Prerequisites

- Flutter SDK 3.x
- Dart SDK 3.x
- Java 17+ (for backend)
- Docker (optional)

### Run the mobile app

```bash
git clone https://github.com/Zakaria-Ar/dirhami.git
cd dirhami/mobile
flutter pub get
flutter run
```

### Run the backend

```bash
cd dirhami/backend
./mvnw spring-boot:run
```

Or with Docker:

```bash
docker-compose up --build
```

---

## 📱 Screenshots

> Coming soon

---

## 🗺️ Roadmap

- [ ] Expense logging (CRUD)
- [ ] Category budgets
- [ ] Local persistence (Hive)
- [ ] Monthly chart views (fl_chart)
- [ ] REST backend (Spring Boot)
- [ ] JWT auth + cross-device sync
- [ ] Dark / light theme
- [ ] Multi-currency support
- [ ] Export to CSV/PDF
- [ ] CI/CD with GitHub Actions

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.
