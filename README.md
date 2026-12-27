
<div align="center">

# 👋 Привет! Я Ольга Дегтярева

**Fullstack Developer (Java Spring Boot + React + Android)**

[![Telegram](https://img.shields.io/badge/Telegram-@Olga_O_DEG-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/Olga_O_DEG)
[![GitHub](https://img.shields.io/badge/GitHub-degtuareva-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/degtuareva)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-8A2BE2?style=flat-square&logo=githubpages&logoColor=white)](https://degtuareva.github.io/portfolio/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Olga_Degtyareva-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/olga-degtyareva-455471370/)

---

### 💻 Технологии

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![Room](https://img.shields.io/badge/Room-3DDC84?style=flat-square&logo=sqlite&logoColor=white)
![Hilt](https://img.shields.io/badge/Hilt-3DDC84?style=flat-square&logo=dagger&logoColor=white)
![Retrofit](https://img.shields.io/badge/Retrofit-48B983?style=flat-square&logo=square&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![OpenAI](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram_Bot_API-26A5E4?style=flat-square&logo=telegram&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>

---

## 🌟 Обо мне

Fullstack-разработчик с фокусом на **Java Spring Boot**, **React** и **Android**.

Разрабатываю REST API, веб-приложения, Telegram-ботов и нативные Android-приложения: от проектирования структуры базы данных и backend-логики до создания интерфейсов, тестирования, контейнеризации и CI/CD.

Имею практический опыт разработки pet-проектов на Java 21, Spring Boot, PostgreSQL, React и Android (Java), включая Telegram-бота с Mini App, интеграцией OpenAI GPT-4o-mini и FCM push-уведомлениями.

---

## 🔥 Мои проекты

### 💳 Credit Telegram Bot + Mini App

![Backend CI](https://github.com/degtuareva/credit-telegram-bot/actions/workflows/backend.yml/badge.svg)

**Java 21, Spring Boot, PostgreSQL, React, Telegram Bot API, Docker, FCM**

Telegram-бот и Telegram Mini App для расчёта графиков погашения кредита, сравнения кредитных предложений, сохранения истории расчётов и просмотра менеджерской аналитики.

**Что реализовано:**

- Пошаговый диалог с пользователем в Telegram.
- Расчёт графиков погашения кредита.
- Сравнение кредитных предложений.
- Сохранение истории расчётов в PostgreSQL.
- Менеджерская аналитика.
- Telegram Mini App на React.
- Взаимодействие Mini App с REST API на Spring Boot.
- Общая бизнес-логика расчётов и общее хранилище данных для бота и Mini App.
- Авторизация: Telegram initData (Mini App) и JWT (Android/веб).
- FCM push-уведомления и автоматические напоминания (`ReminderScheduler`).
- CI/CD на GitHub Actions (тесты + сборка JAR).

**Архитектура:**

```text
Telegram Bot / React Mini App / Android App
            ↓
   Spring Boot REST API
            ↓
        PostgreSQL   
        
 ```   
 
[📂 Исходный код](https://github.com/degtuareva/credit-telegram-bot)

📱 Credit Calculator Android

![Android CI](https://github.com/degtuareva/My_First_Android_Launcher/actions/workflows/android.yml/badge.svg)

Java, Android Studio, Retrofit, Room, Hilt, Material Design 3, FCM

Нативное Android-приложение для расчёта кредитов, просмотра истории и досрочного погашения. Является частью экосистемы Credit Telegram Bot и использует общий REST API.

Что реализовано:

Расчёт аннуитетных и дифференцированных платежей с валидацией ввода.

Детальная таблица графика платежей (RecyclerView) + график остатка долга (MPAndroidChart).

Локальная база данных для истории расчётов (Room/SQLite).

Синхронизация истории с сервером через REST API (Retrofit).

Экран досрочного погашения с расчётом экономии.

Авторизация пользователей (JWT) и сохранение токена.

Push-уведомления (FCM) и автоматические напоминания.

Внедрение зависимостей через Hilt (Dagger).

Биометрия (BiometricPrompt) для защиты входа в Историю.

Экспорт истории в CSV и PDF (с графиком).

Полная поддержка тёмной темы (Material Design 3).

Single Activity Architecture + Fragment'ы.

CI/CD на GitHub Actions (тесты + сборка APK).

Архитектура:

```text
Android App (Java)
      ↓
  Retrofit (REST)
      ↓
Spring Boot Backend
      ↓
   PostgreSQL   
 ```

[📂 Исходный код](https://github.com/degtuareva/My_First_Android_Launcher)

👤 User Service
Java 21, Spring Boot, Spring Security, JWT, PostgreSQL, Docker

Сервис пользователей с REST API, регистрацией, авторизацией и JWT-аутентификацией.

Разработала REST API для управления пользователями.

Реализовала регистрацию, авторизацию и JWT-аутентификацию.

Использовала Spring Data JPA / Hibernate для работы с PostgreSQL.

Написала unit- и интеграционные тесты на JUnit 5 и Mockito.

Контейнеризовала приложение с помощью Docker.

[📂 Исходный код](https://github.com/degtuareva/user-service)

💬 Message Service
Java 21, Spring Boot, PostgreSQL, Docker

Сервис для обмена сообщениями с REST API и хранением данных в PostgreSQL.

Разработала REST API для обмена сообщениями.

Реализовала сохранение и получение данных из PostgreSQL.

Настроила Docker-контейнеризацию сервиса.

Протестировала основные сценарии работы API.


[📂 Исходный код](https://github.com/degtuareva/message-service)

🤖 AI Tutor
React, Java 21, Spring Boot, OpenAI GPT-4o-mini

Веб-приложение-репетитор с React-интерфейсом, Spring Boot backend и интеграцией OpenAI GPT-4o-mini.

Разработала React-интерфейс веб-приложения.

Создала backend на Spring Boot с REST API.

Интегрировала OpenAI GPT-4o-mini.

Реализовала обработку пользовательских запросов и ошибок API.

Протестировала сценарии взаимодействия frontend и backend.


[📂 Исходный код](https://github.com/degtuareva/java-ai-tutor)

🤖 Telegram GPT Bot
Java, OpenAI GPT-4o-mini, Telegram Bot API

Telegram-бот с интеграцией OpenAI GPT-4o-mini.

Разработала Telegram-бота на Java.

Интегрировала OpenAI GPT-4o-mini.

Реализовала обработку пользовательских запросов.

Добавила обработку ошибок и некорректного ввода.


[📂 Исходный код](https://github.com/degtuareva/java-bot-homework-1)

🧮 Credit Calculator
Java

Консольное приложение для расчёта кредитных платежей, которое стало основой для развития Credit Telegram Bot + Mini App.

[📂 Исходный код](https://github.com/degtuareva/creditCalculator)


[📂 Исходный код](https://github.com/degtuareva/creditCalculator)

---

### 🎮 Другие проекты

| Проект | Описание | Ссылка |
|---|---|---|
| GAME | Игра на JavaScript | [Демо](https://degtuareva.github.io/GAME/) |
| Pizza Constructor | Интерактивный конструктор пиццы на JavaScript | [GitHub](https://github.com/degtuareva/pizza) |

---

## 🛠️ Навыки

### Backend и API

- Java 21
- Spring Boot
- Spring Security
- JWT-аутентификация
- REST API
- JSON
- Hibernate / JPA
- Spring Data JPA
- Валидация данных
- Обработка ошибок
- Swagger / OpenAPI
- Telegram Bot API
- OpenAI API

### Базы данных

- PostgreSQL
- SQL
- Проектирование таблиц и связей
- CRUD-операции
- Проверка данных SQL-запросами

### Мобильная разработка

- Android (Java)
- Android Studio
- XML Layouts
- Material Design 3
- RecyclerView
- Room (SQLite)
- Retrofit
- Hilt (Dagger)
- FCM (Firebase Cloud Messaging)
- BiometricPrompt
- MPAndroidChart
- SharedPreferences
- AlarmManager

### Frontend

- React
- JavaScript
- HTML5
- CSS3
- Работа с формами
- Обработка состояний
- Запросы к REST API
- Telegram Mini App

### Тестирование

- JUnit 5
- Mockito
- Интеграционные тесты
- Функциональное тестирование собственных приложений
- Тестирование REST API через Postman
- Unit-тесты для ViewModel (JUnit, Mockito, InstantTaskExecutorRule)

### Инструменты и DevOps

- Docker
- Docker Compose
- Git
- GitHub
- GitLab
- Maven
- Gradle
- IntelliJ IDEA
- Android Studio
- Visual Studio Code
- Postman
- Swagger / OpenAPI

---

## 📫 Контакты

- Telegram: [@Olga_O_DEG](https://t.me/Olga_O_DEG)
- Email: olga.olegovna.603@list.ru
- LinkedIn: [Olga Degtyareva](https://www.linkedin.com/in/olga-degtyareva-455471370/)
- Портфолио: https://degtuareva.github.io/portfolio/

</div>
