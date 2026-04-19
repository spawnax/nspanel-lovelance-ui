# NSPanel Lovelance UI

<a href="https://paypal.me/joBr99" target="_blank"><img src="https://img.shields.io/static/v1?logo=paypal&label=&message=donate&color=slategrey"></a>

Русскоязычный форк проекта NSPanel Lovelace UI для тех случаев, когда старый AppDaemon backend уже не дружит с актуальными версиями Home Assistant и AppDaemon.

## О форке

Этот репозиторий используется как рабочая ветка совместимости для старого backend-кода NSPanel.

- Основная ветка с исправлениями: `spawnax-ha-compat`
- База для неё: `gerard33-patch-2`
- Причина: именно в этой ветке есть актуальная структура с `apps/nspanel-lovelace-ui/`, где находится используемый AppDaemon backend

Если нужен рабочий код с исправлениями, ориентируйтесь именно на `spawnax-ha-compat`.

## Что исправлено

- Добавлена совместимость с новым способом получения прогноза погоды через `weather/get_forecasts`
- Сохранён fallback на старые атрибуты погоды там, где это ещё возможно
- Исправлена работа с `entity.attributes` в AppDaemon, когда атрибуты приходят как словарь, а не как объект
- Исправлена обработка `rgb_color`, `brightness`, `supported_color_modes`, `color_temp`, `min_mireds` и `max_mireds`
- Исправлена генерация данных для страниц сущностей, термостата и медиаплеера
- Исправлена detail-страница штор `popupShutter`, которая раньше могла не отрисовываться из-за недостижимой ветки кода

## Какие ошибки это закрывает

После этих правок должны уходить типовые падения старого backend-кода, например:

- `AttributeError: 'dict' object has no attribute 'forecast'`
- `AttributeError: 'dict' object has no attribute 'rgb_color'`
- ошибки рендера screensaver с погодой
- ошибки открытия detail-страниц света, штор и некоторых карточек

## Когда этот форк нужен

Этот форк полезен, если у вас уже развернут старый вариант NSPanel Lovelace UI на AppDaemon, и после обновления Home Assistant или AppDaemon начали ломаться:

- screensaver с погодой
- popup карточки света
- карточки сущностей
- экраны термостата и медиаплеера

Идея форка простая: не переписывать проект целиком, а вернуть старому backend рабочее состояние на современных версиях Home Assistant.

## Быстрый старт

1. Возьмите ветку `spawnax-ha-compat`.
2. Скопируйте содержимое `apps/nspanel-lovelace-ui/` в каталог приложений AppDaemon.
3. Настройте `apps.yaml` под свои MQTT topics, экран и сущности Home Assistant.
4. Проверьте, что `weatherEntity` указывает на реальную weather-сущность.
5. Перезапустите AppDaemon.

## Структура репозитория

- `apps/nspanel-lovelace-ui/` — основной AppDaemon backend
- `appdaemon/` — пример конфигурации AppDaemon
- `tasmota/` — Berry driver и связанные файлы для Tasmota
- `HMI/` — проект Nextion и собранные артефакты экрана

## Важно

- В репозиторий включены только универсальные исправления кода
- Локальные правки `apps.yaml`, завязанные на ваши `entity_id`, сюда не добавляются
- Название репозитория `Lovelance` сохранено как в исходном форке, хотя это историческая опечатка
