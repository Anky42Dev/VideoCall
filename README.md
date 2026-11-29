# Face to Face

Видеозвонок один на один на WebRTC. WebSocket используется только для обмена `offer`, `answer` и ICE-кандидатами; видео и звук передаются напрямую между браузерами.

Проект также доступен как desktop-приложение **Face to Face** для Windows. Автор и издатель: **Aiperi_42**.

## Локальный запуск

Доступ к камере работает только в безопасном контексте (`https` или `localhost`), поэтому откройте проект через локальный сервер:

```bash
python3 -m http.server 8080
```

Затем откройте `http://localhost:8080` в двух окнах браузера и разрешите доступ к камере и микрофону.

## Electron

Для запуска desktop-версии:

```bash
npm install
npm start
```

Для сборки 64-битного Windows-установщика NSIS:

```bash
npm install
npm run dist:win
```

Готовый файл `Face-to-Face-Setup-1.0.0.exe` появится в каталоге `release`. При изменении desktop-файлов GitHub Actions автоматически пересобирает установщик и публикует его в релизе `v1.0.0`.

## GitHub Pages

Публикация выполняется автоматически через GitHub Actions после каждого push в ветку `main`. Workflow также можно запустить вручную на вкладке **Actions → Deploy to GitHub Pages → Run workflow**.

Сайт доступен по адресу `https://anky42dev.github.io/VideoCall/`.
