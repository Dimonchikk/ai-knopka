<div align="center">

<img src="assets/icon-512.png" width="160" alt="ШІ-кнопка">

# ШІ-кнопка

**Siri — на пенсію → ChatGPT і Claude на кнопці iPhone.**<br>
Одна кнопка — і в тебе готова команда, що відкриває голосову розмову з ChatGPT або Claude.<br>
Ставиш її на кнопку дії чи постукування ззаду — і говориш із ШІ за секунду.<br>
Українською, безкоштовно, без реклами, з відкритим кодом.

[![Pages](https://img.shields.io/github/deployments/Dimonchikk/ai-knopka/github-pages?label=Pages&logo=github)](https://dimonchikk.github.io/ai-knopka/)
[![License](https://img.shields.io/badge/License-MIT-4c1)](LICENSE)
[![iOS](https://img.shields.io/badge/iOS-17%2B-0a84ff?logo=apple&logoColor=white)](#-вимоги)
[![ChatGPT](https://img.shields.io/badge/ChatGPT-✓-10a37f)](#)
[![Claude](https://img.shields.io/badge/Claude-✓-d97757)](#)
[![Мова](https://img.shields.io/badge/Мова-українська-ffd500?labelColor=0057b7)](#)

### [🚀 Відкрити сайт](https://dimonchikk.github.io/ai-knopka/) · [Як це працює](#-як-це-працює) · [Налаштування](#-налаштування-кнопки) · [Для розробника](#-для-розробника)

</div>

---

## ✨ Як це працює

1. **Відкрий сайт на iPhone** у Safari і вибери помічника — ChatGPT, Claude або обидва.
2. **Встанови застосунок** з App Store (кнопка прямо на сайті) і увійди в акаунт.
3. **Натисни «Додати»** — відкриються «Команди» з готовою командою, лишається підтвердити.
4. **Постав команду на кнопку** — інструкція тут же, на сайті.

## 🎛 Налаштування кнопки

| Спосіб | Де | Для яких iPhone |
|---|---|---|
| **Кнопка дії** | Параметри → Кнопка дії → Швидка команда | 15 Pro і новіші |
| **Постукування ззаду** | Параметри → Доступність → Дотик → Постукування ззаду | iPhone 8 і новіші |

> [!NOTE]
> Apple не дозволяє замінити «Привіт, Siri» чи бічну кнопку на сторонній застосунок, а сайт не може сам змінити налаштування iPhone. Тому останній крок — 10 секунд вручну.

## 📱 Вимоги

- iPhone з iOS 17 або новішою
- Застосунок [ChatGPT](https://apps.apple.com/app/id6448311069) та/або [Claude](https://apps.apple.com/app/id6473753684)
- Safari (команди додаються тільки з нього)

## 🛠 Для розробника

Увесь сайт — один файл `index.html` без залежностей, хоститься на GitHub Pages.

Посилання на команди задаються вгорі скрипта:

```js
const LINKS = {
  gpt:    "https://www.icloud.com/shortcuts/…",
  claude: "https://www.icloud.com/shortcuts/…"
};
```

Щоб отримати посилання: **Команди → ⋯ на команді → Поширити → Скопіювати посилання iCloud**.

```
ai-knopka/
├── index.html      # сайт
├── assets/         # іконки
├── LICENSE
└── README.md
```

## 📄 Ліцензія

[MIT](LICENSE) © 2026 Dimonchikk

<div align="center">
<sub>Не пов'язано з Apple, OpenAI чи Anthropic. Зроблено в Україні 🇺🇦</sub>
</div>
