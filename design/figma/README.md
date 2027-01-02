# Макеты Figma

Экранные макеты «Тренажёра для регента» из Figma-файла
[regent-trainer](https://www.figma.com/design/ZOBEkcxfINnaBjrQq1a57B/regent-trainer)
(`ZOBEkcxfINnaBjrQq1a57B`, страница `Page 1`), выгруженные 2 января 2027 года
через Figma REST API.

Экспорт нужен как эталон вёрстки: по этим файлам сверяются цвета, отступы,
шрифты и состояния экранов при доработке приложения и панели админа. Картинки
хранятся прямо в репозитории (без Git LFS), поэтому открываются без
дополнительных действий.

Формат: PNG, масштаб 2x, размер кадра 390 px по ширине.

```
design/figma/
  mobile/   20 экранов приложения
  admin/    20 экранов панели суперадмина
```

## Приложение

| Экран в Figma | Файл | Узел |
| --- | --- | --- |
| 1. Вход и регистрация | [`mobile/1-vhod-i-registraciya.png`](mobile/1-vhod-i-registraciya.png) | `1:2` |
| 5. Просмотр нот | [`mobile/5-prosmotr-not.png`](mobile/5-prosmotr-not.png) | `1:41` |
| 6. Запись и сведение | [`mobile/6-zapis-i-svedenie.png`](mobile/6-zapis-i-svedenie.png) | `1:176` |
| 2. Библиотека | [`mobile/2-biblioteka.png`](mobile/2-biblioteka.png) | `1:251` |
| 7. Тренажёр ектений | [`mobile/7-trenazher-ekteniy.png`](mobile/7-trenazher-ekteniy.png) | `1:388` |
| 11. Режим учителя | [`mobile/11-rezhim-uchitelya.png`](mobile/11-rezhim-uchitelya.png) | `1:498` |
| 12. Профиль | [`mobile/12-profil.png`](mobile/12-profil.png) | `1:609` |
| 13. Уведомления | [`mobile/13-uvedomleniya.png`](mobile/13-uvedomleniya.png) | `1:720` |
| 14. Настройки | [`mobile/14-nastroyki.png`](mobile/14-nastroyki.png) | `1:764` |
| 15. Системные состояния | [`mobile/15-sistemnye-sostoyaniya.png`](mobile/15-sistemnye-sostoyaniya.png) | `1:805` |
| 2в. Библиотека (состояния) | [`mobile/2v-biblioteka-sostoyaniya.png`](mobile/2v-biblioteka-sostoyaniya.png) | `1:855` |
| 4. Многодорожечный плеер | [`mobile/4-mnogodorozhechnyy-pleer.png`](mobile/4-mnogodorozhechnyy-pleer.png) | `1:945` |
| 10. Задания | [`mobile/10-zadaniya.png`](mobile/10-zadaniya.png) | `1:1104` |
| 8. Обучение пению | [`mobile/8-obuchenie-peniyu.png`](mobile/8-obuchenie-peniyu.png) | `1:1188` |
| 3. О песнопении | [`mobile/3-o-pesnopenii.png`](mobile/3-o-pesnopenii.png) | `1:1280` |
| 9. Группы | [`mobile/9-gruppy.png`](mobile/9-gruppy.png) | `1:1387` |
| 2б. Библиотека (тёмная) | [`mobile/2b-biblioteka-temnaya.png`](mobile/2b-biblioteka-temnaya.png) | `1:1499` |
| 7б. Ектении (тёмная) | [`mobile/7b-ektenii-temnaya.png`](mobile/7b-ektenii-temnaya.png) | `1:1618` |
| 16. Стайл-гайд | [`mobile/16-stayl-gayd.png`](mobile/16-stayl-gayd.png) | `1:1724` |
| 4б. Плеер (тёмная) | [`mobile/4b-pleer-temnaya.png`](mobile/4b-pleer-temnaya.png) | `1:1821` |

## Панель админа

| Экран в Figma | Файл | Узел |
| --- | --- | --- |
| Админ 4в. Заявки (меню навигации) | [`admin/admin-4v-zayavki-menyu-navigacii.png`](admin/admin-4v-zayavki-menyu-navigacii.png) | `18:3` |
| Админ 4д. Заявки (состояния) | [`admin/admin-4d-zayavki-sostoyaniya.png`](admin/admin-4d-zayavki-sostoyaniya.png) | `18:105` |
| Админ 6. Решение по заявке | [`admin/admin-6-reshenie-po-zayavke.png`](admin/admin-6-reshenie-po-zayavke.png) | `18:174` |
| Админ 16. Настройки | [`admin/admin-16-nastroyki.png`](admin/admin-16-nastroyki.png) | `18:220` |
| Админ 7. Учителя | [`admin/admin-7-uchitelya.png`](admin/admin-7-uchitelya.png) | `18:255` |
| Админ 10. Группы | [`admin/admin-10-gruppy.png`](admin/admin-10-gruppy.png) | `18:319` |
| Админ 4. Заявки | [`admin/admin-4-zayavki.png`](admin/admin-4-zayavki.png) | `18:418` |
| Админ 5. Карточка заявки | [`admin/admin-5-kartochka-zayavki.png`](admin/admin-5-kartochka-zayavki.png) | `18:526` |
| Админ 13. Журнал | [`admin/admin-13-zhurnal.png`](admin/admin-13-zhurnal.png) | `18:575` |
| Админ 8. Пользователи | [`admin/admin-8-polzovateli.png`](admin/admin-8-polzovateli.png) | `18:625` |
| Админ 9. Блокировка пользователя | [`admin/admin-9-blokirovka-polzovatelya.png`](admin/admin-9-blokirovka-polzovatelya.png) | `18:725` |
| Админ 11. Жалобы | [`admin/admin-11-zhaloby.png`](admin/admin-11-zhaloby.png) | `18:780` |
| Админ 3. Настройка 2FA | [`admin/admin-3-nastroyka-2fa.png`](admin/admin-3-nastroyka-2fa.png) | `18:872` |
| Админ 1. Вход (шаг 1) | [`admin/admin-1-vhod-shag-1.png`](admin/admin-1-vhod-shag-1.png) | `18:963` |
| Админ 2. Вход (код 2FA) | [`admin/admin-2-vhod-kod-2fa.png`](admin/admin-2-vhod-kod-2fa.png) | `18:1017` |
| Админ 18. Стайл-гайд | [`admin/admin-18-stayl-gayd.png`](admin/admin-18-stayl-gayd.png) | `18:1072` |
| Админ 12. Карточка жалобы | [`admin/admin-12-kartochka-zhaloby.png`](admin/admin-12-kartochka-zhaloby.png) | `18:1149` |
| Админ 15. Сводка | [`admin/admin-15-svodka.png`](admin/admin-15-svodka.png) | `18:1220` |
| Админ 14. Демо-контент | [`admin/admin-14-demo-kontent.png`](admin/admin-14-demo-kontent.png) | `18:1282` |
| Админ 17. Системные состояния | [`admin/admin-17-sistemnye-sostoyaniya.png`](admin/admin-17-sistemnye-sostoyaniya.png) | `18:1358` |

## Как обновить

1. Запросить структуру файла: `GET https://api.figma.com/v1/files/ZOBEkcxfINnaBjrQq1a57B?depth=2`.
2. Отрендерить кадры: `GET https://api.figma.com/v1/images/ZOBEkcxfINnaBjrQq1a57B?ids=<id через запятую>&format=png&scale=2`.
3. Скачать файлы по подписанным ссылкам из ответа и разложить по папкам.

Два растровых слоя страницы (`image 1`, `image 2`) в экспорт не входят: это
подложки-референсы, а не экраны.
