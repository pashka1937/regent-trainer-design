---
name: "Тренажёр для регента"
description: "Спокойная, благоговейная и академичная дизайн-система для Android-приложения обучения церковному пению по партиям, с опорой на Material Design 3 и эстетику знаменного распева."
---

## Overview

«Тренажёр для регента» — мобильное Android-приложение (Material Design 3, портретный экран) для певчих церковного хора, регентов, диаконов, студентов и преподавателей духовных и музыкальных учебных заведений. Дизайн-система сочетает академическую ясность и тёплую рукописную эстетику: фон цвета состаренного пергамента, глубокий бордовый цвет для ключевых действий и античное золото для акцентов и партитурных ориентиров.

Тон интерфейса — спокойный, уважительный, вдумчивый. Элементы знаменной нотации (тонкие золотистые разделители, едва заметные орнаментальные знаки в пустых состояниях) используются предельно дозированно и никогда не перегружают рабочий экран.

## Colors

Палитра построена на тёплом пергаменте (`#FAF6EE`), глубоком бордовом (`#7A1F2B`) и античном золоте (`#B8892B`), с полной поддержкой тёмной темы на тех же оттенках (`#1C1716`, `#262020`, `#E3A0A8`, `#E0B65A`). Четыре хоровые партии имеют собственные неизменные цвета во всех списках, плеерах и графиках.

- **Primary:** Глубокий бордовый для основных кнопок, активной навигации и линии голоса пользователя.
- **Secondary / Accent:** Античное золото для эталонных линий интонирования, значков «Демо», камертона и тонких разделителей.
- **Voice Parts:** Сопрано (`#C0576B`), Альт (`#D08A3C`), Тенор (`#4C7F8C`), Бас (`#5A4B8A`).

```yaml
colors:
  success: "#3E7D4F"
  on-success: "#FFFFFF"
  success-container: "#E5F2E8"
  on-success-container: "#1D4B2A"
  warning: "#C98A1B"
  on-warning: "#1C1716"
  warning-container: "#FAF0DC"
  on-warning-container: "#573905"
  error: "#B3261E"
  on-error: "#FFFFFF"
  error-container: "#F9E3E2"
  on-error-container: "#690005"
  soprano: "#C0576B"
  alto: "#D08A3C"
  tenor: "#4C7F8C"
  bass: "#5A4B8A"
  light:
    primary: "#7A1F2B"
    on-primary: "#FFFFFF"
    primary-container: "#F7E8EA"
    on-primary-container: "#5C131D"
    secondary: "#B8892B"
    on-secondary: "#1C1716"
    secondary-container: "#F5ECD8"
    on-secondary-container: "#4A3408"
    background: "#FAF6EE"
    on-background: "#2B2220"
    surface: "#FFFFFF"
    on-surface: "#2B2220"
    surface-variant: "#F4EFE4"
    on-surface-variant: "#6F625B"
    outline: "#E6DCC8"
  dark:
    primary: "#E3A0A8"
    on-primary: "#4A0E17"
    primary-container: "#5C1A23"
    on-primary-container: "#FFDADA"
    secondary: "#E0B65A"
    on-secondary: "#271900"
    secondary-container: "#4A360B"
    on-secondary-container: "#FFDEA9"
    background: "#1C1716"
    on-background: "#F5EFE6"
    surface: "#262020"
    on-surface: "#F5EFE6"
    surface-variant: "#322B2A"
    on-surface-variant: "#C2B5AE"
    outline: "#3D3431"
```

## Typography

Заголовки используют антикву **PT Serif** с полной поддержкой кириллицы для благородного книжного звучания. Основной текст, элементы управления, подписи и таймеры используют **Inter** с чёткой читаемостью на мобильных экранах и табличными цифрами (`tabular-nums`) для длительности, темпа и статистики. Шкала размеров строго следует 28 / 22 / 18 / 16 / 14 / 12 px.

```yaml
typography:
  display-sm:
    fontFamily: "PT Serif"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "PT Serif"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "PT Serif"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
```

## Layout & Spacing

Мобильная сетка строится на шаге **8 dp** (допускается полушаг 4 dp для внутренних отступов мелких чипов и иконок). Внешние боковые поля экрана — **16 px**, зазоры между карточками — **12 px** или **16 px**. Минимальная область нажатия для всех кнопок, переключателей, дорожек и вкладок нижней навигации — **48 × 48 dp**.

```yaml
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  xxl: 32px
  touch-target: 48px
```

## Elevation & Depth

Интерфейс преимущественно плоский, с мягкими тенями (не более 2 dp) и чёткими границами в 1 dp (`#E6DCC8` в светлой теме, `#3D3431` в тёмной). Разделители тонкие, с едва заметным золотистым или пергаментным оттенком. Никаких тяжёлых теней, неонового свечения и размытия фона.

## Shapes

Карточки имеют скругление **16 px**, кнопки и поля ввода — **12 px**, чипы и статусные бейджи — **9999px** (пилюля), плавающая кнопка действия (FAB) — **28 px** (полностью круглая или мягко-квадратная).

```yaml
rounded:
  sm: 8px
  md: 12px
  lg: 16px
  fab: 28px
  full: 9999px
```

## Motion & Micro-interaction

Анимации сдержанные и тактильные: быстрый отклик при нажатии кнопок (100 ms), плавное переключение вкладок и раскрытие карточек (200 ms). Никаких циклических декоративных пульсаций, кроме индикатора активной записи с микрофона.

```yaml
motion:
  state-change:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Тон:** Спокойный, уважительный, без геймифицированного сленга и восклицательных знаков.
- **Язык:** Исключительно русский (кириллица) во всех заголовках, кнопках, статусах, ошибках и тестовых данных.
- **Терминология:** Единообразные названия: «Песнопение», «Партия», «Глас», «Ектения», «Камертон», «Соло», «Выкл.».
- **Мягкая обратная связь:** В тренажёре ектений и уроках оценки подаются в поддерживающем ключе («Попадание в тон», «Удержание строя»), без жёстких экзаменационных формулировок.
- **Состояния ошибок:** Краткое объяснение и кнопка действия («Повторить»).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
