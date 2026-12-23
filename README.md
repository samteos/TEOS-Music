<p align="center"><img src="teos-logo.svg" alt="TEOS" width="82"></p>
<h1 align="center">TEOS MUSIC</h1>
<p align="center">Windows 10 и 11 · x64 · версия 0.5.7</p>
<p align="center"><a href="https://github.com/samteos/TEOS-Music/releases/download/v0.5.7/TEOS-Music-0.5.7-Windows-x64-Setup.zip"><b>Скачать установщик в ZIP</b></a> · <a href="./TEOS-Music-0.5.5-source.zip">Исходный код 0.5.5</a></p>

Музыкальный плеер с коллекцией VK, локальной библиотекой, эквалайзером и мини-плеером поверх окон. Поддерживает Яндекс Музыку, SoundCloud, YouTube Music и импорт плейлистов Spotify.

![Главное окно TEOS MUSIC](teos-main.png)

## Установка

1. Скачайте ZIP по ссылке выше.
2. Распакуйте ZIP и запустите **TEOS MUSIC Setup.exe**. Установщик без цифровой подписи. Для работы нужен Microsoft Edge WebView2 Runtime.
3. Для подключения VK выберите **VK Музыка → Настроить → Войти через окно VK**. Позже это можно сделать в настройках на вкладке «Сервисы».

## Мини-плеер

Нажмите кнопку с маленьким окном рядом с шестерёнкой. В мини-плеере можно открыть очередь, переключать треки и включить игровой режим.

![Мини-плеер](teos-mini.png)

## Discord Rich Presence

Откройте настольный Discord и включите **Настройки → Discord RPC** в плеере. Оставьте поле Application ID пустым, чтобы использовать встроенный ID TEOS MUSIC. Для другого приложения Discord можно указать собственный ID.

## Данные и сборка

Не передавайте другим людям локальную базу и резервные копии плеера. В них могут храниться данные входа. Для профилей и рейтингов используется сервис Awase. Синхронизация профиля включается отдельно и передаёт этому сервису токен SoundCloud для авторизации, профиль и данные прослушивания. Для VK она не нужна.

[Архив исходников 0.5.5](./TEOS-Music-0.5.5-source.zip) содержит проект Tauri, исходники Rust и React, иконки и инструкцию README.ru.md. В Windows с Node.js, npm, Rust, C++ Build Tools и Windows SDK выполните из папки проекта

```powershell
npm ci
npm run tauri build
```

Некоммерческая версия на основе [Awase от Mono-no-Awares](https://github.com/Mono-no-Awares/Awase). [Лицензия](LICENSE) · [Уведомления автора](NOTICE)
