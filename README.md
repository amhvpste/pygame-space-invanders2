Коротко, зрозуміло, підкреслює, що це навчальний проєкт і підтримує як pygame, так і pygame-ce.

✨ Можливості

Рух корабля гравця ліворуч/праворуч

Постріли та знищення ворогів

Колізії кулі з ворогами

Рядки інопланетян, що рухаються та спускаються

Рахунок, найкращий результат (high score)

Звукові ефекти та прості спрайти

Пауза гри та екран «Game Over»

Код організовано у стилі «початкового шаблону», щоб було легко розширювати: додавати рівні, різні типи ворогів, меню тощо.

🎮 Керування

← / → або A / D — рух корабля

Space — постріл

P — пауза

Esc — вихід із гри

🧱 Структура проєкту (рекомендована)
space-invaders-pygame-ce-tutorial/
├─ assets/
│  ├─ images/
│  └─ sounds/
├─ src/
│  ├─ settings.py
│  ├─ sprites.py      # Player, Enemy, Bullet
│  ├─ game.py         # Game loop, states
│  └─ utils.py        # helpers
├─ main.py            # entry-point
├─ requirements.txt
└─ README.md
🛠️ Вимоги

Python 3.10+

pygame або pygame‑ce (рекомендовано pygame-ce — активніше підтримується)

Установка
# створити та активувати віртуальне середовище (опційно)
python -m venv .venv
# Windows
.venv\\Scripts\\activate
# macOS / Linux
source .venv/bin/activate


# Встановити залежності (варіант 1: pygame-ce)
pip install pygame-ce


# або (варіант 2: класичний pygame)
pip install pygame

Якщо в репозиторії є requirements.txt, просто виконайте:

pip install -r requirements.txt
▶️ Запуск
python main.py
🧪 Перевірка встановлення
import pygame
print(pygame.version.ver)

Якщо бачите номер версії без помилок — все ок ✅

📚 Навчальне відео

🎥 YouTube туторіал: https://youtu.be/PFMoo_dvhyw
Відео крок‑за‑кроком показує створення вікна гри, спрайтів, обробку подій, колізій і звуку.

Також можете глянути першоджерело автора уроку (канал/сайт) у розділі «Credits» нижче.

🐞 Типові проблеми

Вікно не відкривається / помилки SDL — оновіть драйвери відео, перевірте pip show pygame.

Звук не грає — перевірте наявність файлів у assets/sounds і гучність системи.

Немає кирилиці — використовуйте шрифт, що підтримує кирилицю, або замініть font файл у assets.

🤝 Як зробити свій форк

Зробіть Fork репозиторію

Клонуйте його локально: git clone ...

Створіть гілку: git checkout -b feature/my-change

Редагуйте код, додайте тести (за можливості)

Зробіть PR із коротким описом змін і скріншотом

📄 Ліцензія

MIT License. Ви можете вільно використовувати й модифікувати код з посиланням на авторів.

🙌 Credits

Оригінальний урок: “Python Space Invaders Game with Pygame” — https://youtu.be/PFMoo_dvhyw

Автор каналу / сайт:

YouTube: https://www.youtube.com/channel/UC3ivOTE5EgpmF2DHLBmWIWg

Website: http://www.educ8s.tv

Дякуємо авторам за натхнення! Цей репозиторій — навчальна реалізація з коментарями та невеликими покращеннями структури.

🇬🇧 Quick Start (EN)
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install pygame-ce  # or: pip install pygame
python main.py

Controls: Arrow keys / A,D to move, Space to shoot, P to pause, Esc to quit.