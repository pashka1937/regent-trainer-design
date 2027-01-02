# Тренажёр для регента — дизайн-образец

Макеты Android-приложения «Тренажёр для регента»: библиотека песнопений, многодорожечный плеер по партиям, запись голоса, обучение и кабинет регента.

Репозиторий служит образцом интерфейса и дизайн-системы. Это не код приложения: здесь лежат экспорт макетов из Stitch (HTML-разметка и превью экранов), экспорт экранов из Figma (PNG), описание дизайн-системы и техническое задание.

## Что внутри

```
design/
  design-system.md        дизайн-система: палитра, типографика, отступы, токены
  screens/<номер>/        экран: code.html (разметка) и screen.png (превью)
  figma/mobile/           экраны приложения из Figma, PNG 2x
  figma/admin/            экраны панели админа из Figma, PNG 2x
  figma/README.md         индекс экранов Figma с идентификаторами узлов
  assets/                 логотип, лок-ап и архив логотипа
docs/
  TZ-trenazher-regenta-v1.3.md   техническое задание v1.3
```

## Экраны

| № | Экран | Превью |
|---|---|---|
| 1 | Вход и регистрация | <img src="design/screens/1/screen.png" width="160"> |
| 2.1 | Библиотека песнопений | <img src="design/screens/2._1/screen.png" width="160"> |
| 2.2 | Библиотека, второй вариант | <img src="design/screens/2._2/screen.png" width="160"> |
| 2.3 | Библиотека: состояния списка | <img src="design/screens/2._3/screen.png" width="160"> |
| 3 | О песнопении | <img src="design/screens/3/screen.png" width="160"> |
| 4.1 | Многодорожечный плеер: Херувимская № 7 | <img src="design/screens/4._1/screen.png" width="160"> |
| 4.2 | Плеер, второй вариант | <img src="design/screens/4._2/screen.png" width="160"> |
| 5 | Ноты песнопения | <img src="design/screens/5/screen.png" width="160"> |
| 6 | Запись и сведение партий | <img src="design/screens/6/screen.png" width="160"> |
| 7.1 | Ектении: тренировка | <img src="design/screens/7._1/screen.png" width="160"> |
| 7.2 | Ектении, второй вариант | <img src="design/screens/7._2/screen.png" width="160"> |
| 8 | Обучение | <img src="design/screens/8/screen.png" width="160"> |
| 9 | Группы | <img src="design/screens/9/screen.png" width="160"> |
| 10 | Задания | <img src="design/screens/10/screen.png" width="160"> |
| 11 | Кабинет учителя | <img src="design/screens/11/screen.png" width="160"> |
| 12 | Профиль | <img src="design/screens/12/screen.png" width="160"> |
| 13 | Уведомления | <img src="design/screens/13/screen.png" width="160"> |
| 14 | Настройки | <img src="design/screens/14/screen.png" width="160"> |
| 15 | Системные состояния | <img src="design/screens/15/screen.png" width="160"> |
| 16 | Стайл-гайд | <img src="design/screens/16/screen.png" width="160"> |
| — | Логотип регента | <img src="design/screens/asset-logo/screen.png" width="160"> |
| — | Иконка приложения 1024 px | <img src="design/screens/asset-icon-1024/screen.png" width="160"> |

## Дизайн-система

Спокойная, благоговейная и академичная система на Material Design 3 с эстетикой знаменного распева. Полное описание — в [design/design-system.md](design/design-system.md).

Ключевые цвета:

- Фон: пергамент `#FAF6EE`, тёмная тема `#1C1716`.
- Основной: глубокий бордовый `#7A1F2B`.
- Акцент: античное золото `#B8892B`.
- Партии: сопрано `#C0576B`, альт `#D08A3C`, тенор `#4C7F8C`, бас `#5A4B8A`.

Типографика: PT Serif для заголовков, Inter для текста и подписей.

## Как смотреть

- Превью: открыть `screen.png` нужного экрана.
- Живая разметка: открыть `code.html` в браузере — Tailwind-классы подключаются из сети, поэтому нужен интернет.
- Дизайн-система и токены: `design/design-system.md`.

## Происхождение

Макеты сгенерированы в Google Stitch и выгружены как статический HTML. Папки экранов сохраняют исходную нумерацию Stitch, поэтому имена вида `2._1` и `4._2` — это не опечатка.

Техническое задание в `docs/` — рабочая версия v1.3, по ней ведётся разработка приложения в отдельном репозитории.
