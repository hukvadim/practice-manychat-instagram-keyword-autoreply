# AGENTS.md — Автовідповідь в Instagram, коли пишуть «ціна»

Завдання DevGuide: https://devguide.com.ua/practice/manychat-instagram-keyword-autoreply · starter v1.0.0 · категорія: automation

1. Спільні правила DevGuide (робота, перевірка, паспорт рішення, прев'ю, здача) — прочитай на початку,
   перед перевіркою і перед здачею:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.md
   Якщо адреса недоступна: веди PROGRESS.md, наприкінці створи devguide/solution.json і
   devguide/media/preview.webp (справжній скриншот), не записуй секретів і приватних даних.
2. Вимоги цього завдання — README.md.
3. Перевірки для `checks` у devguide/solution.json (id → що перевірити):

- `keywords`: Ключові слова спрацьовують з різними регістрами й пунктуацією.
- `comments`: Коментар запускає лише один дозволений приватний крок, без повторів.
- `consent`: Подальша відповідь йде після дії користувача, в межах дозволеного вікна.
- `prices`: Шість цін і локальна кнопка запису відповідають джерелу.
- `handoff`: Невідомий текст передається людині, без вигаданого часу відповіді.
- `proof`: Усі контрольні події пройдено локально, справжніх повідомлень немає.

Паспорт: `task.slug` = `manychat-instagram-keyword-autoreply`, `task.version` = `1.0.0`.
