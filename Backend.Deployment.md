## 1. Установка зависимостей

### 1.1 Клонирование проекта и установка зависимостей:

```
git clone https://github.com/djakuzi/team-bot.git
cd team-bot
npm install
```

## 2. Настройка переменных окружения

### 2.1 Создание файла .env в корне проекта и заполнение его по [шаблону](https://github.com/djakuzi/team-bot/blob/main/template-env). Можно посмотреть пример ниже:

```.env
#BOT
BOT_TOKEN = "8344519659:AAFtcJtUY-I6UvhuJ5jZmHgTSV-4fI_Kjhw234423"
# NODE
NODE_MODE = 'dev'
NODE_PORT = '6666'

#DATABASE
DATABASE_URL="file:./dev.db"

#TIMEZONE
TZ = Europe/Moscow

#AI
AI_API_TOKEN = 'sk-or-v1-a6cf49f02d0ceb4feac5793e4aaf7dfd9330930efb5e7c8e1bbcb11ae7ccf99a4332423423'
AI_MODELS = deepseek/deepseek-r1-0528:free,openai/gpt-oss-120b:free,qwen/qwen3-235b-a22b-thinking-2507,google/gemma-3n-e4b-it:free;
```

* NODE_MODE = ```'dev' || 'prod'```
* BOT_TOKEN  - токен вашего телеграм бота -> [Инструкция создания токена](https://docs.radist.online/docs/our-products/radist-web/connections/telegram-bot/instructions-for-creating-and-configuring-a-bot-in-botfather)
* AI_API_TOKEN - Создайте аккаунт на [openRouter](https://openrouter.ai) и создайте [токен](https://openrouter.ai/settings/keys)
* AI_MODELS - [список моделей](https://openrouter.ai/models)


## 3. Инициализация базы данных через Prisma

### 3.1. Генерация Prisma Client

```
npx prisma generate
```

### 3.2. Инициализация базы 

```
npx prisma migrate dev --name init

```

### 3.3. Заполнение базы начальными данными (seed)

```
npx ts-node prisma/seed.ts

```

## 4. Запуск

### 4.1. В режиме разработки с автообновлением

```
npm run start:dev
```

### 4.2. В продакшн режиме

```
npm run build
npm run start:prod
```

### 4.3. Заполнение базы начальными данными (seed)

```
npm run prisma:seed
```

