<div align="center">

  # 🛵 Courier Delivery

  > Мобильное приложение для курьеров — управляй заказами, отслеживай маршруты и анализируй заработок

  ![Platform](https://img.shields.io/badge/Platform-iOS%20%7C%20Android-02569B?style=for-the-badge&logo=flutter&logoColor=white)
  ![Language](https://img.shields.io/badge/Dart%20%2F%20Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
  ![Database](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
  ![Architecture](https://img.shields.io/badge/Clean%20Architecture-6C3483?style=for-the-badge)

</div>

---

## 📱 Screenshots

<div align="center">

<table>
  <tr>
    <td align="center">
      <img src="screenshots/Onboarding.png" width="190" alt="Онбординг"/>
      <br/><b>Онбординг</b>
      <br/><sub>Вход и демо-режим</sub>
    </td>
    <td align="center">
      <img src="screenshots/home.png" width="190" alt="Список заказов"/>
      <br/><b>Заказы</b>
      <br/><sub>Будущие и доставленные</sub>
    </td>
    <td align="center">
      <img src="screenshots/ordered.png" width="190" alt="Детали заказа"/>
      <br/><b>Детали заказа</b>
      <br/><sub>Карта, маршрут, состав</sub>
    </td>
    <td align="center">
      <img src="screenshots/static.png" width="190" alt="Аналитика"/>
      <br/><b>Аналитика</b>
      <br/><sub>График заработка по дням</sub>
    </td>
  </tr>
</table>

</div>

---

## ✨ Возможности

**📋 Список заказов** — разделение на «Будущие» и «Доставленные», статусы оплаты, сумма смены

**🗺 Детали заказа** — интерактивная карта с точкой доставки, маршрут, имя заказчика, состав и способ оплаты

**✅ Подтверждение доставки** — кнопка «Заказ доставлен» с обновлением статуса в реальном времени

**📊 Аналитика** — барчарт заработка по дням, история заказов за любой месяц

**📞 Связь с оператором** — быстрый звонок прямо из приложения

**🧪 Демо-режим** — возможность попробовать приложение без авторизации

---

## 🏗 Архитектура

Проект построен по принципам **Clean Architecture** с разделением на слои:

```
lib/
├── core/
│   ├── error/              # Обработка ошибок
│   ├── platform/           # Платформенные абстракции
│   └── usecases/           # Базовые usecase'ы
├── feature/
│   ├── data/
│   │   ├── datasource/     # Supabase / Local источники данных
│   │   ├── models/         # DTO модели
│   │   └── repositories/   # Реализации репозиториев
│   ├── domain/
│   │   ├── entities/       # Бизнес-сущности
│   │   ├── repositories/   # Абстракции репозиториев
│   │   └── usecases/       # Бизнес-логика
│   └── presentation/
│       ├── cubit/          # Управление состоянием
│       ├── pages/          # Экраны
│       └── widgets/        # UI компоненты
└── main.dart
```

---

## 🛠 Tech Stack

| Слой | Технологии |
|------|-----------|
| **Language** | Dart / Flutter |
| **State Management** | Cubit (flutter_bloc) |
| **DI** | get_it |
| **Architecture** | Clean Architecture (UseCase, Repository pattern) |
| **Database** | Supabase |
| **Maps** | Flutter Map |
| **Platform** | iOS & Android |

---

## 🚀 Установка и запуск

```bash
# Клонируй репозиторий
git clone https://github.com/a4ifka/courier-delivery.git
cd courier-delivery

# Установи зависимости
flutter pub get

# Запусти
flutter run
```

Добавь конфигурацию Supabase:

```dart
  await Supabase.initialize(
    url: 'URL',
    anonKey:
        'API_KEY',
  );
```

---

## 📦 Ключевые зависимости

```yaml
dependencies:
  flutter_bloc:         # Cubit для управления состоянием
  get_it:               # Dependency Injection
  supabase_flutter:     # База данных
  flutter_map:          # Карты и маршруты
```

---

<div align="center">

Made with 🛵 by [a4ifka](https://github.com/a4ifka) & [Epl-Grey](https://github.com/Epl-Grey)

</div>