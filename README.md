# 🧠 Cursor Infinite Memory (Neon Edition)

**Ваш Cursor AI тепер пам'ятає все. Назавжди.**

Цей репозиторій — це **Воркспейс-Шаблон (Starter Kit)** для розробки проектів з використанням зовнішньої пам'яті на базі Neon (Serverless PostgreSQL).

Створено для україномовного ком'юніті розробників. 🇺🇦

---

## 🎯 Що це дає?

**Проблема:** Cursor AI не пам'ятає попередні розмови. Кожна нова сесія — це "чистий аркуш".

**Рішення:** Зовнішня база даних (Neon PostgreSQL) зберігає всю історію та знання про ваші проекти. AI може шукати в минулих сесіях, знати про ваші рішення, та використовувати накопичений контекст.

---

## 🚀 Швидкий старт (4 кроки)

### Крок 1: Клонування репозиторію

```bash
git clone https://github.com/LLITPuX/Cursor_workspace.git "C:\Cursor workspace"
cd "C:\Cursor workspace"
```

### Крок 2: Налаштування Neon

1. Створіть акаунт на [Neon](https://console.neon.tech)
2. Створіть новий проект
3. Виконайте SQL скрипт [`migrations/init.sql`](migrations/init.sql) в консолі Neon
4. Збережіть connection string (знадобиться для наступного кроку)

📖 **Детальний гайд:** [`docs/setup-guide/01-neon-setup.md`](docs/setup-guide/01-neon-setup.md)

### Крок 3: Налаштування Cursor + MCP

1. Відкрийте Cursor Settings → Tools & MCP
2. Додайте Neon MCP сервер з connection string
3. Перевірте що сервер активний

📖 **Детальний гайд:** [`docs/setup-guide/02-cursor-setup.md`](docs/setup-guide/02-cursor-setup.md)

### Крок 4: Створення User Rule

1. Відкрийте Cursor Settings → Rules and Commands → User Rules
2. Натисніть "+ Add Rule"
3. Скопіюйте весь вміст з [`docs/user-rules-source/user-rules-complete.md`](docs/user-rules-source/user-rules-complete.md)
4. Вставте в поле правила та збережіть

📖 **Детальний гайд:** [`docs/setup-guide/03-user-rules-setup.md`](docs/setup-guide/03-user-rules-setup.md)

**Готово!** Тепер Cursor AI буде використовувати пам'ять для всіх ваших проектів.

---

## 📁 Структура воркспейсу

```
C:\Cursor workspace\ (Цей репозиторій)
├── docs/
│   ├── user-rules-source/     # 📋 Джерело для User Rules
│   ├── project-rules-templates/ # 📁 Шаблони для Project Rules
│   ├── setup-guide/           # 🛠️ Покрокові гайди
│   └── memory-system/         # 📚 Технічна документація (для AI)
├── migrations/                # 🛠 SQL скрипти для БД
│
├── Io/                        # 🔒 Ваш приватний проект A (ігнорується git)
├── MyStartup/                 # 🔒 Ваш приватний проект B (ігнорується git)
└── README.md
```

### Як це працює?

1. **Глобальні правила (User Rules):** Застосовуються до всіх проектів автоматично. Містять протокол пам'яті, мову спілкування, технічні стандарти.

2. **Локальні правила (Project Rules):** Додаються для конкретного проекту. Містять технічний стек, архітектурні рішення, конвенції коду.

3. **Ізоляція проектів:** Кожен вкладений проект:
   - Є окремим Git-репозиторієм
   - Має **власну гілку (Branch)** у базі даних Neon
   - Не змішує свої факти з іншими проектами

---

## 🆕 Створення нового проекту

Після налаштування воркспейсу, створення нового проекту — це 3 кроки:

1. **Створіть папку проекту:**
   ```bash
   mkdir MyNewProject
   cd MyNewProject
   git init
   ```

2. **Створіть гілку пам'яті:**
   Попросіть AI: *"Створи нову гілку в Neon для проекту MyNewProject"*

3. **Додайте Project Rules (опціонально):**
   Використайте шаблони з [`docs/project-rules-templates/`](docs/project-rules-templates/)

📖 **Детальний гайд:** [`docs/setup-guide/04-first-project.md`](docs/setup-guide/04-first-project.md)

---

## 📂 Документація

### Для користувача

- **Швидкий старт:** Цей README
- **Налаштування Neon:** [`docs/setup-guide/01-neon-setup.md`](docs/setup-guide/01-neon-setup.md)
- **Налаштування Cursor:** [`docs/setup-guide/02-cursor-setup.md`](docs/setup-guide/02-cursor-setup.md)
- **Створення User Rule:** [`docs/setup-guide/03-user-rules-setup.md`](docs/setup-guide/03-user-rules-setup.md)
- **Перший проект:** [`docs/setup-guide/04-first-project.md`](docs/setup-guide/04-first-project.md)
- **Шаблони Project Rules:** [`docs/project-rules-templates/`](docs/project-rules-templates/)

### Для AI (технічна документація)

- **Концепція пам'яті:** [`docs/memory-system/concept.md`](docs/memory-system/concept.md)
- **Протокол пам'яті:** [`docs/memory-system/rules/memory-protocol.md`](docs/memory-system/rules/memory-protocol.md)
- **Roadmap:** [`docs/memory-system/roadmap.md`](docs/memory-system/roadmap.md)

---

## 🛠 Технології

- **Neon (PostgreSQL)** + **pgvector** — база даних для пам'яті
- **MCP (Model Context Protocol)** — інтеграція з Cursor AI

---

## ❓ FAQ

### Чому User Rules, а не Project Rules?

**User Rules** — це глобальні правила, які працюють завжди, незалежно від проекту. Вони містять:
- Мову спілкування
- Протокол пам'яті (обов'язковий пошук в Neon перед кожною відповіддю)
- Технічне середовище (Windows, PowerShell)

**Project Rules** — це локальні правила для конкретного проекту. Вони містять:
- Технічний стек (Python, TypeScript, тощо)
- Архітектурні рішення
- Конвенції коду

### Чи можу я використовувати цей воркспейс для кількох проектів?

Так! Кожен проект має свою гілку в Neon, тому дані не змішуються. Просто створюйте нові папки в корені воркспейсу.

### Що робити якщо AI "забув" про попередні сесії?

Перевірте:
1. Чи налаштований Neon MCP в Cursor Settings
2. Чи додано User Rule з протоколом пам'яті
3. Попросіть AI: "Перевір базу даних Neon на наявність інформації про [тема]"

### Чи можна використовувати без Neon?

Ні. Система пам'яті побудована на Neon PostgreSQL. Це безкоштовно для початкового використання.

---

## 🤝 Внесок

Цей шаблон — Open Source (`MIT`). Ваші приватні проекти всередині нього залишаються вашими.

---

## 📝 Ліцензія

MIT License


