# DROPZONE — full-stack Case Battle (виртуальная валюта)

## Что входит
- Node.js + Express API
- PostgreSQL и схема базы
- Регистрация/вход: bcrypt-хеш пароля + JWT
- Серверное открытие кейсов и списание баланса в транзакции
- Создание и присоединение к битвам
- Выбор предметов и победителя только на сервере
- Socket.IO-события для обновления списка битв
- Адаптивный фронтенд, раздаётся Express из `public/`

## Запуск локально
Нужны Node.js 20+ и Docker Desktop (или установленный PostgreSQL).

1. Распакуй архив и открой папку проекта в терминале.
2. Установи зависимости:
   ```bash
   npm install
   ```
3. Создай `.env` из примера:
   ```bash
   cp .env.example .env
   ```
   В `.env` обязательно замени `JWT_SECRET` на случайную строку длиной минимум 32 символа.
4. Запусти PostgreSQL:
   ```bash
   docker compose up -d
   ```
5. Создай таблицы:
   ```bash
   npm run db:init
   ```
6. Запусти сайт:
   ```bash
   npm start
   ```
7. Открой http://localhost:3000

Для разработки с автоперезапуском: `npm run dev`.

## Проверка
- Создай два аккаунта в разных браузерах/профилях.
- На первом создай битву.
- На втором присоединись к ней.
- Баланс и результаты рассчитывает сервер; обновление списка битв идёт через Socket.IO.

## Важные ограничения текущей версии
- Это учебный MVP, не production-ready сервис.
- Нет деплоя в интернет, домена, HTTPS и резервных копий.
- Нет восстановления пароля, подтверждения email, rate limiting и панели модератора.
- Битва сейчас завершается сразу при присоединении второго игрока, без визуальной покадровой рулетки.
- Реализация использует только виртуальные монеты: нет оплаты, вывода, обмена или денежной стоимости предметов.
- Для публичного запуска нужны аудит безопасности, rate limiting, CSRF/Origin-политика, журналирование, мониторинг и тесты конкурентных запросов.

## Переменные окружения
`PORT`, `DATABASE_URL`, `JWT_SECRET`, `CLIENT_ORIGIN`.


## Обновлённые возможности DROPZONE
- Каталог из 8 кейсов с категориями и поиском.
- Страница каждого кейса: содержимое, сортировка по цене, серверный результат открытия и визуальная рулетка.
- Ежедневный бонус +100 виртуальных монет (один раз в день на аккаунт).
- Апгрейд предмета с серверным расчётом шанса.
- Контракты из 3–5 предметов.
- Розыгрыши и регистрация участников.
- Демо-турниры и регистрация участников.
- Профиль и история предметов.
- Адаптивная навигация и обновлённый тёмный интерфейс.

## Обновление уже установленной локальной версии
1. Останови сервер в окне PowerShell: `Ctrl+C` (если спросит подтверждение, введи `Y` и Enter).
2. Сделай резервную копию своей папки `cases`.
3. Распакуй новую версию проекта поверх старой с заменой файлов, сохранив свой `.env` и папку `node_modules`.
4. В PowerShell в папке проекта выполни:
   ```powershell
   npm.cmd run db:init
   npm.cmd start
   ```
5. Открой `http://localhost:3000` и обнови страницу сочетанием `Ctrl+F5`.

Существующие пользователи и баланс сохраняются, поскольку база PostgreSQL остаётся в Docker volume. SQL-миграция использует `CREATE TABLE IF NOT EXISTS`.

## Примечание
Турниры и розыгрыши в этой сборке — демонстрационные регистрации, без автоматического определения победителей и выдачи призов. Реальные деньги, пополнение, вывод и торговля отсутствуют.


## Продажа предметов
- В профиле появился инвентарь с кнопкой «Продать» у каждого предмета.
- При продаже сервер блокирует запись предмета, удаляет её и атомарно начисляет полную `item_value` на баланс.
- Повторно продать один и тот же предмет нельзя: после первой продажи запись удаляется.
- Продажи сохраняются в таблице `item_sales` и отображаются в истории.

## v9-based skin creator update

This build intentionally starts from the stable v9 project. It does not import the experimental CS2 catalog from v10-v12 and does not bulk-add skins.

The item creator now accepts a skin name, virtual price, HTTPS image URL, and rarity. Rarity is shown as a colored strip under the item card (consumer gray, industrial light blue, mil-spec blue, restricted purple, classified pink, covert red, contraband gold). Image URL and rarity are stored with custom catalog items, copied into custom case entries, and preserved when an item is opened into inventory, upgraded, contracted, or sold. Existing items without images continue to use their emoji fallback.

For an existing v9 installation, stop the server, replace project files while keeping `.env` and `node_modules`, then run:

```powershell
npm.cmd run db:init
npm.cmd start
```

The database initializer applies additive `ALTER TABLE ... ADD COLUMN IF NOT EXISTS` migrations; it does not drop existing users, balances, inventory, or cases.

## Admin panel (v9)

To grant administrator access to an existing account, add this line to `.env`:

```env
ADMIN_USERNAME=your_existing_login
```

Use the exact username of your existing account, then restart the server. The account does not need to be recreated. No database reset is needed for this update; the existing account and database are preserved.

The admin panel includes player lookup and virtual-balance adjustments, case/item management, case odds editing, and global case-odds editing. The case page supports opening one or three cases in a single transaction. Each awarded item can be sold immediately from the result screen for its virtual value.
