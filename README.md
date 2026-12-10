<div align="center">

<img src="assets/icon-512.png" width="160" alt="ШІ-кнопка">

# ШІ-кнопка

**Siri — на пенсію → ChatGPT і Claude на кнопці iPhone.**<br>
Натиснув «Встановити» → прив'язав до кнопки дії → говориш із ChatGPT або Claude.<br>
Готові швидкі команди — нічого не треба збирати вручну.<br>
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
3. **Натисни «Встановити швидку команду»** → «Додати швидку команду».
4. **Прив'яжи:** Параметри → Кнопка дії → Швидка команда → «Claude голос» / «ChatGPT голос».

| Команда | Що робить |
|---|---|
| **ChatGPT голос** | Відкриває голосову розмову з ChatGPT |
| **Claude голос** | Відкриває голосову розмову з Claude |
| **Клод** | «Привіт, Siri, Клод» → питаєш → Claude відповідає голосом Siri |

Запасний спосіб (без команди): «Скопіювати» → Параметри → Кнопка дії → Елементи керування → 🔍 → «Вставити».

## 🎛 Налаштування кнопки

| Спосіб | Де | Для яких iPhone |
|---|---|---|
| **Кнопка дії** | Параметри → Кнопка дії → Швидка команда → вибери команду | 15 Pro і новіші |
| **Постукування ззаду** | Параметри → Доступність → Дотик → Постукування ззаду → Двічі → вибери команду | iPhone 8 і новіші |
| **Siri** | «Привіт, Siri, Клод» | будь-який з iOS 17 |

> [!NOTE]
> Apple не дозволяє замінити «Привіт, Siri» чи бічну кнопку на сторонній застосунок, а сайт не може сам змінити налаштування iPhone. Тому останній крок — прив'язати команду до кнопки, 10 секунд.

## 📱 Вимоги

- iPhone з iOS 17 або новішою
- Застосунок [ChatGPT](https://apps.apple.com/app/id6448311069) та/або [Claude](https://apps.apple.com/app/id6473753684)

## 🛠 Для розробника

Увесь сайт — один файл `index.html` без залежностей, хоститься на GitHub Pages.

### Як оновити посилання на команди

Усі iCloud-посилання лежать в одному місці — на початку `<script>` в `index.html`:

```js
const LINKS = {
  gptVoice:    '',  // «ChatGPT голос»
  claudeVoice: '',  // «Claude голос»
  claudeSiri:  '',  // «Клод» (через Siri)
};
```

1. На iPhone: **Команди** → затисни команду → **Поширити** → **Скопіювати посилання iCloud**.
2. Встав посилання (`https://www.icloud.com/shortcuts/…`) у потрібне поле.
3. Поки поле порожнє, кнопка на сайті сіра з написом «Скоро».

Кнопки «Встановити» беруть ключ з атрибута `data-link`, а «Скопіювати» — текст з `data-copy`. Щоб додати нового помічника, скопіюй блок `<section class="ai">` і додай ключ у `LINKS`.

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
