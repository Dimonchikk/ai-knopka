<div align="center">

<img src="assets/icon-512.png" width="160" alt="ШІ-кнопка">

# ШІ-кнопка

**Siri — на пенсію → ChatGPT і Claude на кнопці iPhone.**<br>
Скопіював → вставив → голосовий ChatGPT або Claude на кнопці дії iPhone.<br>
Без ручного створення команд — 10 секунд, і говориш із ШІ.<br>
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

1. **Відкрий сайт на iPhone** і вибери помічника — ChatGPT, Claude або обидва.
2. **Встанови застосунок** з App Store (кнопка прямо на сайті) і увійди в акаунт.
3. **Натисни «Скопіювати»** — у буфері опиниться назва застосунку.
4. **Встав у пошук:** Параметри → Кнопка дії → Елементи керування → 🔍 → «Вставити» → голосовий режим.

## 🎛 Налаштування кнопки

| Спосіб | Де | Для яких iPhone |
|---|---|---|
| **Кнопка дії** | Параметри → Кнопка дії → Елементи керування → встав у пошук | 15 Pro і новіші |
| **Постукування ззаду** | Команди → ＋ → встав у пошук дій → потім Параметри → Доступність → Дотик → Постукування ззаду | iPhone 8 і новіші |

> [!NOTE]
> Apple не дозволяє замінити «Привіт, Siri» чи бічну кнопку на сторонній застосунок, а сайт не може сам змінити налаштування iPhone. Тому останній крок — 10 секунд вручну.

## 📱 Вимоги

- iPhone з iOS 17 або новішою
- Застосунок [ChatGPT](https://apps.apple.com/app/id6448311069) та/або [Claude](https://apps.apple.com/app/id6473753684)

## 🛠 Для розробника

Увесь сайт — один файл `index.html` без залежностей, хоститься на GitHub Pages.

Кнопки «Скопіювати» беруть текст з атрибута `data-copy`, тож додати нового помічника — це скопіювати блок `<section class="ai">` і змінити назву.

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
