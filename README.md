<p align="center">
  <img src="branding/icon.png" width="180" alt="NoctaTube logo">
</p>

<h1 align="center">NoctaTube</h1>

<p align="center">
  <b>Твой YouTube. Без рекламы. Без лишнего шума. Ночная сборка на базе ReVanced.</b>
</p>

<p align="center">
  <a href="https://github.com/Frasick/NoctaTube/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/Frasick/NoctaTube?style=for-the-badge&color=8b5cf6&label=Release"></a>
  <img alt="Android" src="https://img.shields.io/badge/Android-8.0%2B-22d3ee?style=for-the-badge&logo=android&logoColor=white">
  <img alt="arm64-v8a" src="https://img.shields.io/badge/ABI-arm64--v8a-ec4899?style=for-the-badge">
  <img alt="ReVanced" src="https://img.shields.io/badge/Powered%20by-ReVanced-7c3aed?style=for-the-badge">
</p>

---

## 🌙 Что такое NoctaTube?

**NoctaTube** — модифицированная сборка YouTube для Android на базе патчей **ReVanced**. Оригинальный YouTube пропатчен, переименован в **NoctaTube**, получил собственную иконку (неоновая луна + кнопка Play) и набор полезных функций: без рекламы, с SponsorBlock, дизлайками, фоновым воспроизведением и обходом блокировки картинок.

> Это неофициальная модификация. Она не связана с Google, YouTube или ReVanced.

## ✨ Что внутри

| Функция | Что делает |
| --- | --- |
| 🚫 **Без рекламы** | Убирает баннеры, рекламу в ленте и видео-рекламу |
| ⏭️ **SponsorBlock** | Автоматически пропускает спонсорские вставки, интро, аутро, самопиар |
| 👎 **Return YouTube Dislike** | Возвращает дизлайки под видео |
| 🎧 **Фоновое воспроизведение** | Звук играет при выключенном экране и в свёрнутом приложении |
| 🌍 **Обход блокировки картинок** | Аватарки и картинки сообществ через резервный домен, включён по умолчанию |
| 📡 **Spoof video streams** | Альтернативные клиенты видеопотока |
| 🎨 **Фирменный стиль NoctaTube** | Своё название, неоновая иконка и замена надписей YouTube на NoctaTube в интерфейсе |
| ⚙️ **Патчи ReVanced** | Свайпы яркости/громкости, скорость и качество по умолчанию, зацикливание, тема и другое |

<details>
<summary>Какие патчи включены явно</summary>

- Hide ads
- Video ads
- SponsorBlock
- Return YouTube Dislike
- Bypass image region restrictions
- Bypass URL redirects
- Spoof video streams
- Remove background playback restrictions
- Custom branding (App name = NoctaTube, Custom icon)

Остальные совместимые патчи ReVanced включаются по умолчанию.

</details>

## 📥 Скачать

Все сборки лежат в **[Releases](https://github.com/Frasick/NoctaTube/releases/latest)**.

В каждом релизе:

- **NoctaTube-<версия>.apk** — сам мод
- **GmsCore.apk** — нужен для входа в Google-аккаунт
- **NoctaTube-icon.png** — иконка проекта

## 📖 Установка — туториал для пользователей

### Шаг 1. Скачай оба файла

1. Открой страницу **[последнего релиза](https://github.com/Frasick/NoctaTube/releases/latest)**.
2. Скачай **GmsCore.apk**.
3. Скачай **NoctaTube-<версия>.apk**.

### Шаг 2. Установи GmsCore.apk

1. Открой скачанный **GmsCore.apk**.
2. Если Android спросит — разреши установку из неизвестных источников.
3. Нажми **Установить**.

> GmsCore — это микро-реализация Google-сервисов. Без него NoctaTube не сможет войти в Google-аккаунт.

### Шаг 3. Установи NoctaTube

1. Открой **NoctaTube-<версия>.apk**.
2. Разреши установку, если попросит.
3. Нажми **Установить**.
4. Если раньше уже стояла другая сборка с пакетом **app.revanced.android.youtube** — сначала удали её.

### Шаг 4. Войди в аккаунт

1. Запусти **NoctaTube**.
2. Нажми на иконку профиля → **Войти**.
3. Если система предложит выбрать способ входа — выбери вход через **MicroG / GmsCore**.

### Шаг 5. Настрой под себя

Настройки патчей находятся здесь:

**Профиль → Настройки → ReVanced**

Там можно настроить SponsorBlock, качество по умолчанию, тему, свайпы и другие функции.

### Как обновляться

1. Скачай новый APK из нового релиза.
2. Установи его поверх старого — подпись не меняется, данные и аккаунт сохранятся.
3. **Не обновляй NoctaTube через Google Play.**

## ❓ Частые проблемы

<details>
<summary><b>Приложение не устанавливается</b></summary>

- Проверь, что Android **8.0 или новее**.
- Сборка только под **arm64-v8a** (почти все современные телефоны).
- Удали старую сборку с пакетом **app.revanced.android.youtube**, если она была установлена с другой подписью.
</details>

<details>
<summary><b>Не получается войти в Google-аккаунт</b></summary>

- Убедись, что установлен **GmsCore.apk**.
- При входе выбирай вариант через **MicroG / GmsCore**, а не системный браузер.
- Если не помогает — очисти данные NoctaTube и попробуй снова.
</details>

<details>
<summary><b>Реклама всё ещё появляется</b></summary>

- Проверь, что установлена именно последняя версия NoctaTube.
- Перезапусти приложение.
- В настройках ReVanced проверь, что нужные патчи включены.
</details>

<details>
<summary><b>YouTube тормозит или не грузит видео в РФ</b></summary>

Обход блокировки картинок (аватарки и изображения сообществ) включён по умолчанию и меняет домен на yt4.ggpht.com. Превью видео (i.ytimg.com), замедление и блокировку YouTube на уровне оператора или провайдера APK обойти не может — для этого нужны VPN, ByeDPI/zapret или прокси.
</details>

## 🛠 Для разработчиков: как собрать самому

Сборка полностью автоматическая и запускается в GitHub Actions:

**Actions → Build NoctaTube → Run workflow**

Workflow сам:

1. рендерит иконку из `branding/icon.svg` в нужные размеры;
2. скачивает ReVanced CLI, патчи и GmsCore;
3. определяет совместимую версию YouTube;
4. скачивает YouTube APK через apkeep (APKPure) и при необходимости склеивает split-части через APKEditor;
5. применяет патчи, переименовывает приложение в NoctaTube, ставит свою иконку;
6. подписывает APK стабильным ключом из `keystore/noctatube.keystore`;
7. публикует APK, GmsCore и иконку в Releases.

### Параметры запуска

| Параметр | По умолчанию | Описание |
| --- | --- | --- |
| `youtube_version` | `20.26.46` | Версия YouTube для патчинга |
| `apk_url` | пусто | Прямая ссылка на APK/XAPK, если APKPure не сработал |
| `patches_url` | `https://api.revanced.app/v5/patches.rvp` | Ссылка на патчи ReVanced |
| `cli_version` | `v6.0.0` | Версия ReVanced CLI |
| `app_name` | `NoctaTube` | Название приложения |
| `release_tag` | авто | Тег релиза |

### Структура репозитория

```
.github/workflows/build.yml   # сборка, подпись и публикация релиза
branding/icon.svg             # исходник иконки
branding/icon.png             # PNG-иконка (генерируется workflow)
keystore/noctatube.keystore   # ключ подписи (BKS, создан ReVanced CLI)
```

## 🙏 Благодарности

- [ReVanced](https://github.com/ReVanced) — CLI, патчи и GmsCore
- [ReVanced Patches (GitLab mirror)](https://gitlab.com/ReVanced/revanced-patches)
- [APKEditor](https://github.com/REAndroid/APKEditor)
- [apkeep](https://github.com/EFForg/apkeep)

## ⚠️ Дисклеймер

Проект создан для личного использования и распространения «как есть». Это неофициальная модификация YouTube. Все права на YouTube принадлежат Google LLC. Автор репозитория не несёт ответственности за использование сборки.
