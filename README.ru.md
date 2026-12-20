<!-- Improved compatibility of back to top link: See: https://github.com/othneildrew/Best-README-Template/pull/73 -->

<span id="readme-top"></span>

<!-- ! --- REPO SHIELDS --->
<!-- ! ---------------- --->

<div align="center">

[![Contributors][contributors-shield]][contributors-url] [![Forks][forks-shield]][forks-url] [![Stargazers][stars-shield]][stars-url] [![Issues][issues-shield]][issues-url] [![License][license-shield]][license-url]

![GitHub Last Commit][last-commit-shield] ![GitHub Repo Size][repo-size-shield]

[![English](https://img.shields.io/badge/English-indigo?style=for-the-badge)](README.md) [![Русский](https://img.shields.io/badge/Русский-purple?style=for-the-badge)](README.ru.md)

</div>

<!-- ! --- REPO HEADER --->
<!-- ! --------------- --->

<br />
<div align="center">
  <h1 align="center">Space Tourism Website</h1>

  <p align="center">
    🚀 Многостраничный адаптивный сайт для компании космического туризма с вкладками и пагинацией.
    <br />
    <br />
    <img src="docs/assets/00__repo_cover.png" alt="Обложка репозитория" width="100%" />
    <hr />
    <b><a href="https://aleethey.github.io/Space-Tourism-Website/">Демо</a></b>
    &middot;
    <b><a href="https://github.com/aLeeTheY/Space-Tourism-Website/issues/new?labels=bug">Сообщить об ошибке</a></b>
    <hr />
  </p>
</div>

<!-- ! --- TABLE OF CONTENTS --->
<!-- ! --------------------- --->

<details>
  <summary>📦 Содержание</summary>
  <ol>
    <li>
      <a href="#about-the-project">ℹ️ О проекте</a>
      <ul>
        <li><a href="#design">🎨 Дизайн</a></li>
        <li>
          <a href="#showcase">🎬 Демонстрация работы</a>
          <ul>
            <li><a href="#website-walkthrough">🖥️📱 Обзор интерфейса (Desktop + Mobile)</a></li>
            <li><a href="#responsive-design-demo">📐 Демонстрация адаптивности (DevTools Stretch Test)</a></li>
          </ul>
        </li>
        <li><a href="#key-features">✨ Ключевые особенности</a></li>
        <li><a href="#built-with">🧰 Используемые технологии</a></li>
        <li><a href="#project-structure">📂 Структура проекта</a></li>
        <li><a href="#supported-browsers">🌐 Поддерживаемые браузеры</a></li>
      </ul>
    </li>
    <li>
      <a href="#quick-start">🚀 Начало работы</a>
      <ul>
        <li><a href="#prerequisites">📋 Предварительные требования</a></li>
        <li><a href="#installation">📥 Установка зависимостей</a></li>
        <li><a href="#build-launch">⚙️ Сборка и запуск</a></li>
      </ul>
    </li>
    <li><a href="#usage">💡 Использование</a></li>
    <li><a href="#development-challenges">🧠 Сложности при разработке</a></li>
    <li><a href="#key-skills">📈 Полученные навыки</a></li>
    <li><a href="#license">📄 Лицензия</a></li>
    <li><a href="#contact">🤝 Контакты</a></li>
    <li><a href="#acknowledgments">💖 Благодарности</a></li>
  </ol>
</details>

<!-- ! --- ABOUT THE PROJECT --->
<!-- ! --------------------- --->

## ℹ️ О проекте <span id="about-the-project"></span>

Многостраничный адаптивный сайт, созданный на SCSS и TypeScript, без сторонних UI-фреймворков и CMS. Вёрстка выполнена по методологии БЭМ, стили организованы с использованием модифицированного [паттерна 7-1](https://openclassrooms.edu/en/courses/5625786-produce-maintainable-css-with-sass/5723581-use-the-7-1-pattern-for-a-manageable-codebase), а адаптивность реализована через медиа-запросы SCSS. Логика переключения вкладок и пагинации написана на TypeScript без использования внешних библиотек.

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- DESIGN --->
<!-- ! ---------- --->

### 🎨 Дизайн <a id="design"></a>

Визуальная составляющая базируется на макете [**Space Tourism**](https://www.frontendmentor.io/challenges/space-tourism-multipage-website-gRWj1URZ3) от платформы [**Frontend Mentor**](https://www.frontendmentor.io/).

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- DEMO / SHOWCASE --->
<!-- ! ------------------- --->

### 🎬 Демонстрация работы <span id="showcase"></span>

Видеодемонстрация проекта представлена ниже _(нажмите на любое изображение для перехода к live-демо)_:

<div align="center">

#### 🖥️📱 Обзор интерфейса (Desktop + Mobile) <span id="website-walkthrough"></span>

[![Обзор интерфейса][01-website-walkthrough]](https://aleethey.github.io/Space-Tourism-Website/)

<p align="right">(<a href="#readme-top">наверх</a>)</p>

#### 📐 Демонстрация адаптивности (DevTools Stretch Test) <span id="responsive-design-demo"></span>

[![Демонстрация адаптивности][02-responsive-design-demo]](https://aleethey.github.io/Space-Tourism-Website/)

<p align="right">(<a href="#readme-top">наверх</a>)</p>

</div>

<!-- ! --- KEY FEATURES --->
<!-- ! ---------------- --->

### ✨ Ключевые особенности <span id="key-features"></span>

- 🖥️ **Адаптивный дизайн:** интерфейс корректно отображается на десктопных, планшетных и мобильных устройствах.
- 🎯 **Pixel Perfect:** строгое соответствие вёрстки исходному дизайн-макету.
- ✨ **Интерактивные элементы:** на некоторых страницах с помощью TypeScript реализованы переключение вкладок и пагинация.
- 🧩 **Методология БЭМ:** применение системы именования `Block-Element-Modifier` при вёрстке.
- ⚡ **Оптимизация загрузки:** использование изображений формата `.webp`.
- 🌐 **Кроссбраузерный CSS:** Autoprefixer на основе списка браузеров из `.browserslistrc` автоматически добавляет вендорные префиксы, обеспечивая одинаковое отображение стилей в целевых браузерах.

#### ⚡ Google Lighthouse Benchmark <a id="google-lighthouse-benchmark"></a>

Ниже представлены результаты тестирования в бенчмарке **Google Lighthouse** для десктопной и мобильной версий:

<div align="center">

|                                  🖥️ Desktop Version                                  |                                 📱 Mobile Version                                 |
| :----------------------------------------------------------------------------------: | :-------------------------------------------------------------------------------: |
| ![Lighthouse Desktop: 100/100/96/100](docs/assets/benchmark/lighthouse__desktop.png) | ![Lighthouse Mobile: 99/100/96/100](docs/assets/benchmark/lighthouse__mobile.png) |

</div>

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- BUILT WITH --->
<!-- ! -------------- --->

### 🧰 Используемые технологии <span id="built-with"></span>

_Для удобства вся информация разбита по категориям._

<!-- <details>
<summary>🧩 Архитектура и паттерны</summary>

- [![MVVM][MVVM-logo]][MVVM-url] <sup>— архитектурный шаблон для разделения интерфейса и логики (Model-View-ViewModel)</sup>
- [![MVVM Command Pattern][MVVMCommandPattern-logo]][MVVMCommandPattern-url] <sup>— поведенческий паттерн для инкапсуляции действий приложения в команды</sup>

</details> -->

<details>
<summary>🎨 Фронтенд</summary>

- [![HTML][HTML-logo]][HTML-url] <sup>— язык разметки для структурирования контента</sup>
- [![Sass][Sass-logo]][Sass-url] <sup>— CSS-препроцессор для стилей</sup>
- [![TypeScript][TypeScript-logo]][TypeScript-url] <sup>— статически типизированный язык для разработки клиентской логики</sup>

</details>

<!-- <details>
<summary>⚙️ Backend (бизнес-логика)</summary>

- [![C#][C#-logo]][C#-url] <sup>— основной язык разработки приложения</sup>
- [![.NET Framework 4.8][DNF48-logo]][DNF48-url] <sup>— платформа выполнения приложения</sup>
- [![Entity Framework][EntityFramework-logo]][EntityFramework-url] <sup>— ORM для работы с базой данных через объекты C#</sup>
- [![NLog][NLog-logo]][NLog-url] <sup>— библиотека для логирования событий приложения</sup>

</details>

<details>
<summary>💾 База данных</summary>

- [![SQLite][SQLite-logo]][SQLite-url] <sup>— легковесная встраиваемая реляционная база данных</sup>

</details> -->

<details>
<summary>📦 Сборка</summary>

- [![Node.js][NodeJS-logo]][NodeJS-url] <sup>— программная среда для выполнения JavaScript-кода</sup>
  - [![npm][npm-logo]][npm-url] <sup>— менеджер пакетов и зависимостей</sup>
- [![PostCSS][PostCSS-logo]][PostCSS-url] <sup>— постобработка и оптимизация CSS-стилей</sup>
  - [![Autoprefixer][Autoprefixer-logo]][Autoprefixer-url] <sup>— плагин PostCSS для автоматического добавления вендорных префиксов на основе Browserslist</sup>
  - [![Browserslist][Browserslist-logo]][Browserslist-url] <sup>— список целевых браузеров и их минимальных версий</sup>
- [![esbuild][esbuild-logo]][esbuild-url] <sup>— сборщик и минификатор JavaScript / TypeScript</sup>

</details>

<details>
<summary>📝 Стиль кода и форматирование</summary>

- [![EditorConfig][EditorConfig-logo]][EditorConfig-url] <sup>— единый стиль кода для различных редакторов</sup>
- [![Prettier][Prettier-logo]][Prettier-url] <sup>— автоматическое форматирование кода</sup>

</details>

<details>
<summary>🌿 Контроль версий и хостинг репозитория</summary>

- [![Git][Git-logo]][Git-url] <sup>— система контроля версий</sup>
- [![GitHub][GitHub-logo]][GitHub-url] <sup>— платформа для хранения кода и публикации релизов</sup>
- [![GitHub Pages][GithubPages-logo]][GithubPages-url] <sup>— статический хостинг для демонстрационной версии сайта</sup>

</details>

<details>
<summary>🖥️ Инструменты разработки</summary>

- [![Figma][Figma-logo]][Figma-url] <sup>— инструмент для работы с дизайн-макетами</sup>
- [![Visual Studio Code][VSCode-logo]][VSCode-url] <sup>— редактор кода</sup>

</details>

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- PROJECT STRUCTURE --->
<!-- ! --------------------- --->

### 📂 Структура проекта <span id="project-structure"></span>

Основные каталоги и файлы проекта:

```text
Space-Tourism-Website/
│
├── .vscode/
│   ├── settings.json
│   └── tasks.json                            # Файл расширения `spencerwmiles.vscode-task-buttons`
│
├── docs/                                     # Проектная документация
│   └── assets/
│       ├── benchmark/
│       │   ├── lighthouse__desktop.png
│       │   └── lighthouse__mobile.png
│       │
│       ├── 00__repo_cover.png
│       ├── 01__website_walkthrough.gif
│       ├── 02__responsive_design_demo.gif
│       └── commands.txt
│
├── public/                                   # Папка для публичных (и компилируемых) файлов проекта
│   ├── assets/                               # Изображения и статические ресурсы
│   │
│   ├── apple-touch-icon.png
│   ├── crew.html
│   ├── destination.html
│   ├── favicon-96x96.png
│   ├── favicon.ico
│   ├── favicon.svg
│   ├── index.html
│   ├── robots.txt
│   ├── site.webmanifest
│   ├── sitemap.xml
│   ├── technology.html
│   ├── web-app-manifest-192x192.png
│   └── web-app-manifest-512x512.png
│
├── src/
│   ├── scss/                                 # Исходные SCSS-файлы
│   └── ts/                                   # Исходные TypeScript-файлы
│
├── .browserslistrc
├── .editorconfig
├── .gitignore
├── LICENSE
├── package-lock.json
├── package.json                              # Конфигурация проекта и зависимости
├── prettier.config.mts
├── README.md
├── README.ru.md
└── tsconfig.json                             # Настройки TypeScript
```

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- SUPPORTED BROWSERS --->
<!-- ! ---------------------- --->

### 🌐 Поддерживаемые браузеры <a id="supported-browsers"></a>

Сайт проверен на корректность отображения в следующих браузерах:

- [![Google Chrome][GoogleChrome-logo]][GoogleChrome-url]
- [![Microsoft Edge][MicrosoftEdge-logo]][MicrosoftEdge-url]
- [![Yandex][Yandex-logo]][Yandex-url]
- [![Firefox][Firefox-logo]][Firefox-url]
- [![Opera][Opera-logo]][Opera-url]

> [!IMPORTANT]
> Проверено в последних стабильных версиях указанных выше браузеров на момент релиза **[1.2.0](https://github.com/aLeeTheY/Space-Tourism-Website/releases/tag/1.2.0)**.
>
> **Дата последней проверки: 5 июня 2026**

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- QUICK START --->
<!-- ! --------------- --->

## 🚀 Начало работы <span id="quick-start"></span>

_Следуйте приведённым ниже инструкциям для сборки и запуска проекта на локальном сервере._

### 📋 Предварительные требования <a id="prerequisites"></a>

1. Установите [Node.js][NodeJS-url].

2. Скачайте данный репозиторий в виде ZIP-архива или клонируйте его с помощью [Git][Git-url] и перейдите в каталог проекта:

```powershell
git clone https://github.com/aLeeTheY/Space-Tourism-Website
cd Space-Tourism-Website/
```

### 📥 Установка зависимостей <a id="installation"></a>

Находясь в каталоге проекта установите все необходимые зависимости:

```sh
npm install
```

### ⚙️ Сборка и запуск <a id="build-launch"></a>

Вы можете собрать проект, выполнив одну из следующих команд:

```sh
# сборка в development конфигурации
npm run build:debug

# сборка в production конфигурации
npm run build:release
```

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- USAGE --->
<!-- ! --------- --->

## 💡 Использование <span id="usage"></span>

После завершения этапа "[**Начало работы**](#quick-start)" вы можете открыть сайт, запустив файл `index.html` из папки `public/` в своём браузере.

Также вы можете просмотреть сайт на локальном сервере, выполнив следующую команду:

```sh
npm run serve
```

После запуска сервера сайт автоматически откроется в браузере по умолчанию.

### Доступные команды

В проекте используются следующие команды `npm`:

<div align="center">

|         Команда          |                                                            Описание                                                            |
| :----------------------: | :----------------------------------------------------------------------------------------------------------------------------: |
|     `npm run clean`      |                                 Удалить папки со скомпилированными файлами CSS и JS (`rimraf`)                                 |
|    `npm run build:ts`    |                       Скомпилировать несжатые файлы JavaScript через `esbuild` (с генерацией sourcemap)                        |
|  `npm run build:ts:min`  |                                     Скомпилировать сжатые файлы JavaScript через `esbuild`                                     |
|   `npm run build:scss`   | Скомпилировать несжатые файлы CSS через `sass`, затем обработать с помощью `PostCSS` и `Autoprefixer` (с генерацией sourcemap) |
| `npm run build:scss:min` |              Скомпилировать сжатые файлы CSS через `sass`, затем обработать с помощью `PostCSS` и `Autoprefixer`               |
|   `npm run watch:scss`   |                      Отслеживать изменения SCSS-файлов и пересобирать несжатые файлы CSS через `chokidar`                      |
|    `npm run watch:ts`    |                   Отслеживать изменения TS-файлов и пересобирать несжатые файлы JavaScript через `chokidar`                    |
|     `npm run watch`      |                        Запустить процессы отслеживания изменений SCSS и TS параллельно (`npm-run-all`)                         |
|  `npm run build:debug`   |                                   Очистить выходные папки и собрать несжатые файлы CSS и JS                                    |
| `npm run build:release`  |                                    Очистить выходные папки и собрать сжатые файлы CSS и JS                                     |
|     `npm run serve`      |                      Запустить локальный сервер `BrowserSync` с отслеживанием изменений в папке `public/`                      |
|     `npm run start`      |                  Выполнить сборку `build:release` и запустить локальный сервер с автоматической перезагрузкой                  |

</div>

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- DEVELOPMENT CHALLENGES --->
<!-- ! -------------------------- --->

## 🧠 Сложности при разработке <span id="development-challenges"></span>

- **Размещение контента для вкладок и пагинации:** переключение блоков на JavaScript требует, чтобы весь контент уже был в HTML-документе. Поэтому все блоки были размечены заранее, переключение выполняется через JavaScript.
- **Дублирование параметров текста:** без единой точки управления размеры, межстрочный интервал и начертание пришлось бы прописывать в каждом компоненте. Поэтому общие свойства были вынесены в SCSS-миксины и переиспользованы в стилях компонентов.
- **Удержание структуры при большом объёме файлов:** в процессе вёрстки накапливается много файлов, классов и DOM-элементов — держать в голове все связи между компонентами и их медиа-запросами становится физически тяжело, что требует от исполнителя предельной концентрации внимания при внесении изменений, иначе есть риск допустить ошибку.
- **Отключение автоопределения на iOS:** мета-тег `format-detection` (`telephone=no, date=no, address=no, email=no`) отключает автоматическое распознавание телефонов, дат, адресов и e-mail, из-за которого iOS превращал их в кликабельные ссылки с системной стилизацией.
- **Залипание `:hover` на сенсорных экранах:** на сенсорных экранах состояние `:hover` не сбрасывается после касания — поэтому стили наведения были ограничены медиа-запросом `@media (hover: hover)`.

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- KEY SKILLS --->
<!-- ! -------------- --->

## 📈 Полученные навыки <span id="key-skills"></span>

- **Адаптивная вёрстка:** получены навыки работы с медиа-запросами CSS.
- **Паттерн 7-1:** освоен принцип организации структуры папок со стилями для удобства поддержки проекта.
- **Методология БЭМ:** изучение принципов БЭМ и применение их на практике.
- **Интерактивные компоненты на TypeScript:** переключение вкладок и пагинация реализованы на TypeScript без использования сторонних библиотек.
- **Оптимизация загрузки страниц:** изображения в формате `.webp`, минификация файлов CSS и JavaScript (при сборке `production` конфигурации).

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- LICENSE --->
<!-- ! ----------- --->

## 📄 Лицензия <span id="license"></span>

Copyright © 2025–2026 [aLeeTheY](https://github.com/aLeeTheY)

Проект распространяется по лицензии [**MIT**](https://mit-license.org/).<br />Смотрите файл [`LICENSE`][license-url] для получения подробной информации.

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- CONTACT --->
<!-- ! ----------- --->

## 🤝 Контакты <span id="contact"></span>

<!-- [![GitHub][GitHub-logo]](https://github.com/aLeeTheY)
[![Telegram][Telegram-logo]](https://t.me/aLeeTheY)
[![Gmail][Gmail-logo]](mailto:aleethey@gmail.com) -->

GitHub: [aLeeTheY](https://github.com/aLeeTheY) <br/> Telegram: [@aLeeTheY](https://t.me/aLeeTheY) <br/> Email: [aleethey@gmail.com](mailto:aleethey@gmail.com)

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- ACKNOWLEDGMENTS --->
<!-- ! ------------------- --->

## 💖 Благодарности <span id="acknowledgments"></span>

[aLeeTheY](https://github.com/aLeeTheY) выражает благодарность разработчикам и сообществам следующих проектов:

- [Frontend Mentor](https://www.frontendmentor.io/) (за дизайн-макет **[Space Tourism](https://www.frontendmentor.io/challenges/space-tourism-multipage-website-gRWj1URZ3)**)
- [Figma](https://www.figma.com/)
- [Visual Studio Code](https://code.visualstudio.com/)
- [Sass](https://sass-lang.com/)
- [TypeScript](https://www.typescriptlang.org/)
- [Node.js](https://nodejs.org/)
- [Npm](https://www.npmjs.com/)
- [PostCSS](https://postcss.org/)
- [autoprefixer](https://github.com/postcss/autoprefixer)
- [browserslist](https://github.com/browserslist/browserslist)
- [EditorConfig](https://editorconfig.org/)
- [Prettier](https://prettier.io/)
- [Browsersync](https://browsersync.io/)
- [Git](https://git-scm.com/)
- [GitHub](https://github.com/)
- [Shields.io](https://shields.io/)
- [Custom Icon Badges](https://github.com/DenverCoder1/custom-icon-badges)
- [Chocolatey](https://chocolatey.org/)
- [FFmpeg](https://www.ffmpeg.org/)
- [gifsicle](https://github.com/kohler/gifsicle)
- [ezgif.com](https://ezgif.com/)
- [Chrome DevTools](https://developer.chrome.com/docs/devtools)
- [Lighthouse](https://developer.chrome.com/docs/lighthouse/overview)

Без этих инструментов разработка данного проекта была бы **невозможна**.

<p align="right">(<a href="#readme-top">наверх</a>)</p>

<!-- ! --- MARKDOWN LINKS --->
<!-- ! ------------------ --->

<!-- * shields --->

[contributors-shield]: https://img.shields.io/github/contributors/aLeeTheY/Space-Tourism-Website.svg?style=for-the-badge
[contributors-url]: https://github.com/aLeeTheY/Space-Tourism-Website/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/aLeeTheY/Space-Tourism-Website.svg?style=for-the-badge
[forks-url]: https://github.com/aLeeTheY/Space-Tourism-Website/network/members
[stars-shield]: https://img.shields.io/github/stars/aLeeTheY/Space-Tourism-Website.svg?style=for-the-badge
[stars-url]: https://github.com/aLeeTheY/Space-Tourism-Website/stargazers
[issues-shield]: https://img.shields.io/github/issues/aLeeTheY/Space-Tourism-Website.svg?style=for-the-badge
[issues-url]: https://github.com/aLeeTheY/Space-Tourism-Website/issues
[last-commit-shield]: https://img.shields.io/github/last-commit/aLeeTheY/Space-Tourism-Website?style=for-the-badge
[repo-size-shield]: https://img.shields.io/github/repo-size/aLeeTheY/Space-Tourism-Website?style=for-the-badge
[license-shield]: https://img.shields.io/github/license/aLeeTheY/Space-Tourism-Website.svg?style=for-the-badge
[license-url]: https://github.com/aLeeTheY/Space-Tourism-Website/blob/master/LICENSE

<!-- * technologies | main --->

[HTML-logo]: https://img.shields.io/badge/HTML-%23E34F26.svg?logo=html5&logoColor=white&style=for-the-badge
[HTML-url]: https://html.spec.whatwg.org/
[Sass-logo]: https://img.shields.io/badge/Sass-C69?logo=sass&logoColor=fff&style=for-the-badge
[Sass-url]: https://sass-lang.com/
[TypeScript-logo]: https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=fff&style=for-the-badge
[TypeScript-url]: https://www.typescriptlang.org/

<!-- * technologies | build --->

[NodeJS-logo]: https://img.shields.io/badge/Node.js-6DA55F?logo=node.js&logoColor=white&style=for-the-badge
[NodeJS-url]: https://nodejs.org/
[npm-logo]: https://img.shields.io/badge/npm-CB3837?logo=npm&logoColor=fff&style=for-the-badge
[npm-url]: https://www.npmjs.com/
[PostCSS-logo]: https://img.shields.io/badge/PostCSS-%23DD3A0A.svg?style=for-the-badge&logo=postcss&logoColor=white
[PostCSS-url]: https://postcss.org/
[Autoprefixer-logo]: https://img.shields.io/badge/Autoprefixer-DD3A0A?style=for-the-badge&logo=autoprefixer&logoColor=white
[Autoprefixer-url]: https://github.com/postcss/autoprefixer
[Browserslist-logo]: https://custom-icon-badges.demolab.com/badge/browserslist-1d1d1d?logo=browserslist&style=for-the-badge
[Browserslist-url]: https://github.com/browserslist/browserslist
[esbuild-logo]: https://img.shields.io/badge/esbuild-%23FFCF00.svg?style=for-the-badge&logo=esbuild&logoColor=black
[esbuild-url]: https://esbuild.github.io/

<!-- * technologies | url only --->

<!-- [Python-url]: https://www.python.org/ -->

<!-- * architecture & patterns --->

<!-- [MVVM-logo]: https://custom-icon-badges.demolab.com/badge/MVVM-1f1f1f?&style=for-the-badge&logoColor=white
[MVVM-url]: https://learn.microsoft.com/en-us/dotnet/architecture/maui/mvvm
[MVVMCommandPattern-logo]: https://custom-icon-badges.demolab.com/badge/MVVM%20Command%20Pattern-1f1f1f?&style=for-the-badge&logoColor=white
[MVVMCommandPattern-url]: https://learn.microsoft.com/en-us/archive/msdn-magazine/2013/may/mvvm-commands-relaycommands-and-eventtocommand -->

<!-- * linters & code format --->

[EditorConfig-logo]: https://custom-icon-badges.demolab.com/badge/EditorConfig-010101?logo=editorconfig&style=for-the-badge
[EditorConfig-url]: https://editorconfig.org/

<!-- [ESLint-logo]: https://img.shields.io/badge/ESLint-4B3263?style=for-the-badge&logo=eslint&logoColor=white
[ESLint-url]: https://eslint.org/
[Stylelint-logo]: https://custom-icon-badges.demolab.com/badge/Stylelint-1b1b1d?logo=stylelint&style=for-the-badge
[Stylelint-url]: https://stylelint.io/ -->

[Prettier-logo]: https://img.shields.io/badge/prettier-F7B93E.svg?style=for-the-badge&logo=prettier&logoColor=black
[Prettier-url]: https://prettier.io/

<!-- [Commitlint-logo]: https://custom-icon-badges.demolab.com/badge/Commitlint-1b1b1f?logo=commitlint&style=for-the-badge
[Commitlint-url]: https://commitlint.js.org/
[LintStaged-logo]: https://custom-icon-badges.demolab.com/badge/Lint--Staged-ffffff?logo=lintstaged&style=for-the-badge
[LintStaged-url]: https://github.com/lint-staged/lint-staged
[Husky-logo]: https://custom-icon-badges.demolab.com/badge/Husky-607d8b?logo=husky-vscode&style=for-the-badge
[Husky-url]: https://typicode.github.io/husky/ -->

<!-- [esbuild-logo]: https://img.shields.io/badge/esbuild-%23FFCF00.svg?style=for-the-badge&logo=esbuild&logoColor=black
[esbuild-url]: https://esbuild.github.io/ -->

<!-- [Playwright-logo]: https://custom-icon-badges.demolab.com/badge/Playwright-242526?logo=playwright&style=for-the-badge
[Playwright-url]: https://playwright.dev/ -->

<!-- * cli tools --->

<!-- [ffmpeg-logo]: https://shields.io/badge/FFmpeg-%23171717.svg?logo=ffmpeg&style=for-the-badge&labelColor=171717&logoColor=5cb85c
[ffmpeg-url]: https://ffmpeg.org/
[FoundryToolsCLI-logo]: https://custom-icon-badges.demolab.com/badge/Foundry%20Tools%20CLI-000000?logo=foundry-tools-cli&style=for-the-badge
[FoundryToolsCLI-url]: https://github.com/ftCLI/FoundryTools-CLI -->

<!-- * ide & workspace --->

[VSCode-logo]: https://custom-icon-badges.demolab.com/badge/Visual%20Studio%20Code-0d1014?logo=vscode&logoColor=white&style=for-the-badge
[VSCode-url]: https://code.visualstudio.com/
[Figma-logo]: https://img.shields.io/badge/figma-%23F24E1E.svg?style=for-the-badge&logo=figma&logoColor=white
[Figma-url]: https://www.figma.com/

<!-- * version control --->

[Git-logo]: https://img.shields.io/badge/git-F05033?style=for-the-badge&logo=git&logoColor=white
[Git-url]: https://git-scm.com/
[GitHub-logo]: https://img.shields.io/badge/github-121011?style=for-the-badge&logo=github&logoColor=white
[GitHub-url]: https://github.com/
[GithubPages-logo]: https://img.shields.io/badge/github%20pages-121013?style=for-the-badge&logo=github&logoColor=white
[GithubPages-url]: https://pages.github.com/

<!-- * browsers --->

[Opera-logo]: https://img.shields.io/badge/Opera-FF1B2D?logo=Opera&logoColor=white&style=for-the-badge
[Opera-url]: https://www.opera.com/
[GoogleChrome-logo]: https://img.shields.io/badge/Google%20Chrome-4285F4?logo=GoogleChrome&logoColor=white&style=for-the-badge
[GoogleChrome-url]: https://www.google.com/chrome/
[MicrosoftEdge-logo]: https://custom-icon-badges.demolab.com/badge/Microsoft%20Edge-2771D8?logo=edge-white&logoColor=white&style=for-the-badge
[MicrosoftEdge-url]: https://www.microsoft.com/en-us/edge/
[Firefox-logo]: https://img.shields.io/badge/Firefox-FF7139?logo=firefoxbrowser&logoColor=white&style=for-the-badge
[Firefox-url]: https://www.firefox.com/
[Yandex-logo]: https://custom-icon-badges.demolab.com/badge/Yandex%20Browser-F03911?logo=yandex-browser&style=for-the-badge
[Yandex-url]: https://browser.yandex.com/

<!-- * contacts --->

<!-- [GitHub-logo]: https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white
[Telegram-logo]: https://img.shields.io/badge/Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white
[Gmail-logo]: https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white -->

<!-- ! --- MARKDOWN ASSETS --->
<!-- ! ------------------- --->

[01-website-walkthrough]: docs/assets/01__website_walkthrough.gif
[02-responsive-design-demo]: docs/assets/02__responsive_design_demo.gif
