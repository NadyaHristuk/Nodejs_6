# Node.js — Practical Course Materials

[English](#english) · [Українська](#українська)

## English

### About the repository

This repository contains teaching materials and hands-on examples I prepared while teaching the practical component of an online Node.js course at GoIT in 2019. I uploaded the completed lesson materials to GitHub as they were prepared so students could access them during the course. It was designed to help students connect backend development concepts with working code, moving from Node.js fundamentals to web APIs and database integration.

Rather than a single application, the repository is a collection of lesson notes, demonstrations, practical examples and reference materials.

### My role

**Node.js practical course instructor — GoIT, 2019**

- Prepared and organised materials for practical lessons.
- Selected, adapted and modified code examples from online resources to fit the students' learning needs and the topics being taught.
- Explained backend development concepts through hands-on demonstrations and guided practice.

My contribution is the preparation, adaptation and delivery of the practical course materials. Some examples and reference materials originate from third-party sources; I do not claim sole authorship of all the code or content.

### Course content

| Section | Topics |
| --- | --- |
| [Pre-course](Pre-course/) | Preparatory modules and supporting materials |
| [Lesson 1](lesson_1/) | Node.js fundamentals, npm, modules, asynchronous code, file system and simple HTTP servers |
| [Lesson 2](lesson_2/) | HTTP, REST APIs, CORS, file handling, streams and introductory Express examples |
| [Lesson 3](lesson_3/) | Express routing, middleware, HTTP requests, database connections, models and controllers |
| [Lesson 4](lesson_4/) | MongoDB, Mongoose, database integration, update/delete operations and refactoring |

### Technologies

JavaScript · Node.js · npm · Express.js · REST APIs · MongoDB · Mongoose · Git

### Using the examples

Each lesson contains its own examples and supporting notes. Start with the relevant lesson README and inspect the individual project's `package.json` where available. Projects with a lockfile can be installed using `npm ci`. Database examples may require a local or configured MongoDB instance.

These are historical teaching materials, not a production-ready application. Dependency maintenance is carried out incrementally; the [dependency validation workflow](.github/workflows/dependency-validation.yml) checks changed npm projects, including installation, audit regressions, JavaScript syntax and available test/build scripts.

## Українська

### Про репозиторій

Цей репозиторій містить навчальні матеріали та практичні приклади, які я підготувала під час викладання практичної частини онлайн-курсу з Node.js у GoIT у 2019 році. Готові матеріали занять я одразу публікувала на GitHub, щоб студенти мали доступ до них під час курсу. Метою було допомогти студентам поєднати теоретичні знання з практикою серверної розробки — від основ Node.js до створення веб-API та інтеграції з базами даних.

Це не окремий застосунок, а добірка матеріалів до занять, демонстраційних прикладів, практичних завдань і довідкових матеріалів.

### Моя роль

**Викладачка практичної частини курсу з Node.js — GoIT, 2019**

- Готувала й систематизувала матеріали для практичних занять.
- Добирала, адаптувала та доопрацьовувала приклади коду з онлайн-джерел відповідно до тем занять і навчальних потреб студентів.
- Пояснювала концепції серверної розробки за допомогою демонстрацій і практичної роботи.

Мій внесок полягає в підготовці, адаптації та викладанні практичних матеріалів курсу. Частина прикладів і довідкових матеріалів походить зі сторонніх джерел; я не претендую на одноосібне авторство всього коду чи вмісту.

### Зміст курсу

| Розділ | Теми |
| --- | --- |
| [Підготовчі матеріали](Pre-course/) | Вступні модулі та допоміжні матеріали |
| [Заняття 1](lesson_1/) | Основи Node.js, npm, модулі, асинхронний код, файлова система та прості HTTP-сервери |
| [Заняття 2](lesson_2/) | HTTP, REST API, CORS, робота з файлами, потоки та вступні приклади Express |
| [Заняття 3](lesson_3/) | Маршрутизація Express, middleware, HTTP-запити, підключення до баз даних, моделі та контролери |
| [Заняття 4](lesson_4/) | MongoDB, Mongoose, інтеграція з базами даних, оновлення й видалення даних та рефакторинг |

### Технології

JavaScript · Node.js · npm · Express.js · REST API · MongoDB · Mongoose · Git

### Робота з прикладами

Кожне заняття містить власні приклади та супровідні матеріали. Почніть з README відповідного заняття й перегляньте `package.json` окремого проєкту, якщо він наявний. Для проєктів із lock-файлом залежності можна встановити командою `npm ci`. Приклади роботи з базами даних можуть потребувати локального або налаштованого екземпляра MongoDB.

Це архівні навчальні матеріали, а не готовий до промислової експлуатації застосунок. Залежності оновлюються поступово; [процес перевірки залежностей](.github/workflows/dependency-validation.yml) перевіряє змінені npm-проєкти, зокрема встановлення залежностей, відсутність нових проблем аудиту, синтаксис JavaScript та наявні сценарії тестування і збирання.
