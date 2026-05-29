# analys-sa-b24-leads

## Краткое описание

Функция собирает лиды направления SA из Bitrix24 и сохраняет их в MySQL для дальнейшей аналитики и контроля воронки.

## Назначение

Загружает данные о доступных к покупке лидах в MySQL

## Параметры функции

- ID функции: `d4elagtvmrr2o8jqmk2j`
- Каталог Yandex Cloud: `sl`
- Статус: `ACTIVE`
- Runtime: `nodejs18`
- Entry point: `index.handler`
- Версий в экспорте: `4`
- HTTP URL: `https://functions.yandexcloud.net/d4elagtvmrr2o8jqmk2j`

## Триггеры

- `sa-upload-mysql` (`a1s2rpgp540a96h7u8ch`), статус: `ACTIVE`, cron: `*/5 5-17 * * ?`

## Переменные окружения

Значения не хранятся в sanitized-экспорте. Реальные значения находятся только в raw/, эту папку нельзя коммитить в GitHub.

- Нет переменных окружения в последней версии по данным экспорта.

Пример .env:

```dotenv
# Нет переменных окружения в последней версии по данным экспорта.
```

## Локальный запуск

```powershell
cd .\yc-export-author-gilach\sanitized\functions\analys-sa-b24-leads
# Положи исходники функции в эту папку: index.js, package.json и остальные файлы.
# Создай .env по примеру выше и event.json с тестовым событием.
npm install
node -e "require('dotenv').config(); const event=require('./event.json'); const mod=require('./index'); Promise.resolve(mod.handler(event, {})).then(r=>console.log(JSON.stringify(r,null,2))).catch(e=>{console.error(e);process.exit(1)})"
```

Если проект использует ESM (`"type": "module"` в `package.json`), замени команду запуска на динамический `import()`.

Минимальный event.json для ручной проверки:

```json
{}
```

## Деплой новой версии

Перед деплоем проверь, что в папке лежат исходники функции и файл с зависимостями (`package.json` для Node.js или `requirements.txt` для Python).

```powershell
yc serverless function version create --function-id d4elagtvmrr2o8jqmk2j --runtime nodejs18 --entrypoint index.handler --source-path . --execution-timeout 60s
```

Если функции нужны переменные окружения, передавай их через `--environment` или настрой через консоль/секреты. Не коммить реальные токены, пароли, webhook URL и сертификаты в GitHub.

## Файлы экспорта

- `function.json` - описание функции.
- `versions.json` - версии функции с замаскированными значениями переменных окружения.