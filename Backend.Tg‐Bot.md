## 1. Cтруктура 

```pgsql
bot
├── bot.module.ts
├── bot.service.ts
├── bot.update.ts
├── commands.const.ts
├── filter
├── guards
├── middleware
├── modules
├── services
├── types
├── updates
└── utils

```


## 2. Корневые файлы
- ```bot.module.ts``` — главный модуль бота. Он объединяет все подмодули, сервисы и обновления, настраивает зависимости. Отсюда начинается загрузка бота в приложении NestJS.
- ```bot.service.ts``` — основной сервис, который инициализирует бота, содержит общие методы, которые могут использовать разные модули (например, отправка сообщений, логирование).
- ```bot.update.ts``` — глобальный обработчик событий Telegram, который слушает базовые события (например, /start, добавление бота в чат, изменение статуса бота) и вызывает соответствующую логику.
- ```commands.const.ts``` — единый источник правды для всех команд, которые бот понимает. Помогает избежать дублирования и ошибок в строках команд.

## 3. Filter — обработка исключений

- ```filter/exceptions.filter.ts``` — глобальный ловец исключений, возникающих при обработке обновлений (update).

## 4. Ауентификация

Проверка на использование бота находится в middleware/connectedChat.middleware.ts

## 5. Структура модуля (пример модуля tone):


```pgsql
.
├── botTone.module.ts
├── botTone.scheme.ts
├── constant
│   ├── actions.const.ts
│   ├── commands.const.ts
│   └── handlers.const.ts
├── listener
│   ├── botTone.listener.ts
│   └── handlers
│       └── toneUpdatedByTime.handler.ts
├── scene
│   ├── addToneMode.scene.ts
│   └── setToneTime.scene.ts
└── updates
    ├── action
    │   ├── buildMenuTone.action.ts
    │   ├── getCurrentToneMode.action.ts
    │   ├── getToneTime.action.ts
    │   ├── setToneMode.action.ts
    │   ├── setToneRandom.action.ts
    │   └── setTone_.action.ts
    ├── action.updates.ts
    ├── commands.update.ts
    ├── handlers
    │   ├── cancelAddTone.handler.ts
    │   └── cancelChangeTimeUpdatedTone.handler.ts
    └── on.update.ts
```

- module.ts — регистрирует сервисы, обработчики, слушателей и сцены в рамках NestJS.
- scheme.ts — описание структуры данных, с которыми работает модуль (например, формат меню, формат напоминаний).
- constant/ — все константы по командам, callback действиям, описаниям для удобства и для предотвращения ошибок.
- updates/ — хендлеры для команд, callback’ов, inline-действий.
- listener/ — слушатели внутренних событий, которые могут запускать фоновую логику (например, при наступлении определённого времени или по триггеру).
- scene/ — сценарии для многошагового взаимодействия (например, пошаговая настройка напоминания с выбором времени, даты и текста).
- handlers/ — функции, реализующие конкретные действия, вызванные обновлениями или событиями.

## 6. Особенности

### 6.1 Использование библиотеки telegraf-calendar-telegram

Расширение для добавления календаря с выбором дат.
Используется в calendar.service.ts.
 
Есть краткая типизация этой библиотеки в ```src/types/telegraf-calendar-telegram.d.ts```. Так как сама библиотека не типизирована. 

Желательно перенести(заменить) логику библиотеки и типизировать в ```src/core/libs```. 


