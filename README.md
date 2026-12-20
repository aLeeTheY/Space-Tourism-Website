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
    🚀 Multi-page responsive website for a space tourism company with tabs and pagination.
    <br />
    <br />
    <img src="docs/assets/00__repo_cover.png" alt="Repository Cover" width="100%" />
    <hr />
    <b><a href="https://aleethey.github.io/Space-Tourism-Website/">Live Demo</a></b>
    &middot;
    <b><a href="https://github.com/aLeeTheY/Space-Tourism-Website/issues/new?labels=bug">Report Bug</a></b>
    <hr />
  </p>
</div>

<!-- ! --- TABLE OF CONTENTS --->
<!-- ! --------------------- --->

<details>
  <summary>📦 Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">ℹ️ About the Project</a>
      <ul>
        <li><a href="#design">🎨 Design</a></li>
        <li>
          <a href="#showcase">🎬 Showcase</a>
          <ul>
            <li><a href="#website-walkthrough">🖥️📱 Website Walkthrough (Desktop + Mobile)</a></li>
            <li><a href="#responsive-design-demo">📐 Responsive Design Demo (DevTools Stretch Test)</a></li>
          </ul>
        </li>
        <li><a href="#key-features">✨ Key Features</a></li>
        <li><a href="#built-with">🧰 Built With</a></li>
        <li><a href="#project-structure">📂 Project Structure</a></li>
        <li><a href="#supported-browsers">🌐 Supported Browsers</a></li>
      </ul>
    </li>
    <li>
      <a href="#quick-start">🚀 Quick Start</a>
      <ul>
        <li><a href="#prerequisites">📋 Prerequisites</a></li>
        <li><a href="#installation">📥 Installation</a></li>
        <li><a href="#build-launch">⚙️ Build & Launch</a></li>
      </ul>
    </li>
    <li><a href="#usage">💡 Usage</a></li>
    <li><a href="#development-challenges">🧠 Development Challenges</a></li>
    <li><a href="#key-skills">📈 Key Skills</a></li>
    <li><a href="#license">📄 License</a></li>
    <li><a href="#contact">🤝 Contact</a></li>
    <li><a href="#acknowledgments">💖 Acknowledgments</a></li>
  </ol>
</details>

<!-- ! --- ABOUT THE PROJECT --->
<!-- ! --------------------- --->

## ℹ️ About the Project <span id="about-the-project"></span>

A multi-page responsive website built with SCSS and TypeScript, without third-party UI frameworks or CMS. The layout follows BEM methodology, styles are organized using a customized [7-1 pattern](https://openclassrooms.edu/en/courses/5625786-produce-maintainable-css-with-sass/5723581-use-the-7-1-pattern-for-a-manageable-codebase), and responsiveness is implemented via SCSS media queries. The tab switching and pagination logic is written in TypeScript without external libraries.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- DESIGN --->
<!-- ! ---------- --->

### 🎨 Design <a id="design"></a>

The visual part is based on the [**Space Tourism**](https://www.frontendmentor.io/challenges/space-tourism-multipage-website-gRWj1URZ3) layout by [**Frontend Mentor**](https://www.frontendmentor.io/).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- DEMO / SHOWCASE --->
<!-- ! ------------------- --->

### 🎬 Showcase <span id="showcase"></span>

A video demonstration of the project is presented below _(click any image to open the live demo)_:

<div align="center">

#### 🖥️📱 Website Walkthrough (Desktop + Mobile) <span id="website-walkthrough"></span>

[![Website Walkthrough][01-website-walkthrough]](https://aleethey.github.io/Space-Tourism-Website/)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

#### 📐 Responsive Design Demo (DevTools Stretch Test) <span id="responsive-design-demo"></span>

[![Responsive Design Demo][02-responsive-design-demo]](https://aleethey.github.io/Space-Tourism-Website/)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

</div>

<!-- ! --- KEY FEATURES --->
<!-- ! ---------------- --->

### ✨ Key Features <span id="key-features"></span>

- 🖥️ **Responsive Design:** the interface renders correctly on desktop, tablet, and mobile devices.
- 🎯 **Pixel Perfect:** strict adherence of the layout to the original design mockup.
- ✨ **Interactive Elements:** tab switching and pagination implemented with TypeScript on specific pages.
- 🧩 **BEM Methodology:** application of the `Block-Element-Modifier` naming convention during layout development.
- ⚡ **Load Optimization:** usage of `.webp` image format.
- 🌐 **Cross-browser CSS:** Autoprefixer automatically adds vendor prefixes based on the target browser list from `.browserslistrc`, ensuring consistent style rendering across target browsers.

#### ⚡ Google Lighthouse Benchmark <a id="google-lighthouse-benchmark"></a>

Below are the **Google Lighthouse** benchmark results for the desktop and mobile versions:

<div align="center">

|                                  🖥️ Desktop Version                                  |                                 📱 Mobile Version                                 |
| :----------------------------------------------------------------------------------: | :-------------------------------------------------------------------------------: |
| ![Lighthouse Desktop: 100/100/96/100](docs/assets/benchmark/lighthouse__desktop.png) | ![Lighthouse Mobile: 99/100/96/100](docs/assets/benchmark/lighthouse__mobile.png) |

</div>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- BUILT WITH --->
<!-- ! -------------- --->

### 🧰 Built With <span id="built-with"></span>

_For convenience, all information is divided into categories._

<details>
<summary>🎨 Frontend</summary>

- [![HTML][HTML-logo]][HTML-url] <sup>— markup language for structuring content</sup>
- [![Sass][Sass-logo]][Sass-url] <sup>— CSS preprocessor for styles</sup>
- [![TypeScript][TypeScript-logo]][TypeScript-url] <sup>— statically typed language for client-side logic development</sup>

</details>

<details>
<summary>📦 Build</summary>

- [![Node.js][NodeJS-logo]][NodeJS-url] <sup>— runtime environment for JavaScript</sup>
  - [![npm][npm-logo]][npm-url] <sup>— JavaScript package manager and dependency management</sup>
- [![PostCSS][PostCSS-logo]][PostCSS-url] <sup>— CSS post-processing and optimization</sup>
  - [![Autoprefixer][Autoprefixer-logo]][Autoprefixer-url] <sup>— PostCSS plugin for automatic vendor prefixing based on Browserslist</sup>
  - [![Browserslist][Browserslist-logo]][Browserslist-url] <sup>— declaring the list of target browsers and their minimum versions</sup>
- [![esbuild][esbuild-logo]][esbuild-url] <sup>— bundler and minifier for JavaScript / TypeScript</sup>

</details>

<details>
<summary>📝 Code Style & Formatting</summary>

- [![EditorConfig][EditorConfig-logo]][EditorConfig-url] <sup>— unified code style across different editors</sup>
- [![Prettier][Prettier-logo]][Prettier-url] <sup>— automatic code formatting</sup>

</details>

<details>
<summary>🌿 Version Control & Repository Hosting</summary>

- [![Git][Git-logo]][Git-url] <sup>— distributed version control system</sup>
- [![GitHub][GitHub-logo]][GitHub-url] <sup>— platform for hosting source code and publishing releases</sup>
- [![GitHub Pages][GithubPages-logo]][GithubPages-url] <sup>— static hosting for the live demo version of the website</sup>

</details>

<details>
<summary>🖥️ Development Tools</summary>

- [![Figma][Figma-logo]][Figma-url] <sup>— UI/UX layout design tool</sup>
- [![Visual Studio Code][VSCode-logo]][VSCode-url] <sup>— code editor</sup>

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- PROJECT STRUCTURE --->
<!-- ! --------------------- --->

### 📂 Project Structure <span id="project-structure"></span>

Main directories and project files:

```text
Space-Tourism-Website/
│
├── .vscode/
│   ├── settings.json
│   └── tasks.json                            # Extension file for `spencerwmiles.vscode-task-buttons`
│
├── docs/                                     # Project documentation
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
├── public/                                   # Public (and compiled) project files
│   ├── assets/                               # Images and static resources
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
│   ├── scss/                                 # Source SCSS files
│   └── ts/                                   # Source TypeScript files
│
├── .browserslistrc
├── .editorconfig
├── .gitignore
├── LICENSE
├── package-lock.json
├── package.json                              # Project configuration and dependencies
├── prettier.config.mts
├── README.md
├── README.ru.md
└── tsconfig.json                             # TypeScript configuration
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- SUPPORTED BROWSERS --->
<!-- ! ---------------------- --->

### 🌐 Supported Browsers <a id="supported-browsers"></a>

The website has been tested for correct rendering in the following browsers:

- [![Google Chrome][GoogleChrome-logo]][GoogleChrome-url]
- [![Microsoft Edge][MicrosoftEdge-logo]][MicrosoftEdge-url]
- [![Yandex][Yandex-logo]][Yandex-url]
- [![Firefox][Firefox-logo]][Firefox-url]
- [![Opera][Opera-logo]][Opera-url]

> [!IMPORTANT]
> Verified in the latest stable versions of the browsers listed above at the time of release **[1.2.0](https://github.com/aLeeTheY/Space-Tourism-Website/releases/tag/1.2.0)**.
>
> **Last verified: June 5, 2026**

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- QUICK START --->
<!-- ! --------------- --->

## 🚀 Quick Start <span id="quick-start"></span>

_Follow the instructions below to build and run the project on a local server._

### 📋 Prerequisites <a id="prerequisites"></a>

1. Install [Node.js][NodeJS-url].

2. Download this repository as a ZIP archive or clone it using [Git][Git-url] and navigate to the project directory:

```powershell
git clone https://github.com/aLeeTheY/Space-Tourism-Website
cd Space-Tourism-Website/
```

### 📥 Installation <a id="installation"></a>

While in the project directory, install all the necessary dependencies:

```sh
npm install
```

### ⚙️ Build & Launch <a id="build-launch"></a>

You can build the project by running one of the following commands:

```sh
# build in development configuration
npm run build:debug

# build in production configuration
npm run build:release
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- USAGE --->
<!-- ! --------- --->

## 💡 Usage <span id="usage"></span>

After completing the "[**Quick Start**](#quick-start)" step, you can open the website by launching the `index.html` file from the `public/` folder in your browser.

Also, you can run the website on a local server using the following command:

```sh
npm run serve
```

Once the server starts, the website will automatically open in your default browser.

### Available Commands

The following `npm` commands are used in the project:

<div align="center">

|         Command          |                                                   Description                                                   |
| :----------------------: | :-------------------------------------------------------------------------------------------------------------: |
|     `npm run clean`      |                            Remove folders with compiled CSS and JS files (`rimraf`)                             |
|    `npm run build:ts`    |                  Compile unminified JavaScript files via `esbuild` (with sourcemap generation)                  |
|  `npm run build:ts:min`  |                                 Compile minified JavaScript files via `esbuild`                                 |
|   `npm run build:scss`   | Compile uncompressed CSS via `sass`, then process with `PostCSS` and `Autoprefixer` (with sourcemap generation) |
| `npm run build:scss:min` |                Compile compressed CSS via `sass`, then process with `PostCSS` and `Autoprefixer`                |
|   `npm run watch:scss`   |                  Watch for SCSS file changes and recompile unminified CSS files via `chokidar`                  |
|    `npm run watch:ts`    |               Watch for TS file changes and recompile unminified JavaScript files via `chokidar`                |
|     `npm run watch`      |                       Run SCSS and TS file watching processes in parallel (`npm-run-all`)                       |
|  `npm run build:debug`   |                          Clean output folders and compile unminified CSS and JS files                           |
| `npm run build:release`  |                           Clean output folders and compile minified CSS and JS files                            |
|     `npm run serve`      |                   Start local `BrowserSync` server with file watching in the `public/` folder                   |
|     `npm run start`      |                        Run `build:release` and start local server with automatic reload                         |

</div>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- DEVELOPMENT CHALLENGES --->
<!-- ! -------------------------- --->

## 🧠 Development Challenges <span id="development-challenges"></span>

- **Content placement for tabs and pagination:** switching blocks via JavaScript requires all content to be already present in the HTML document. Therefore, all blocks were marked up in advance, and the switching is handled by JavaScript.
- **Text parameter duplication:** without a single point of control, sizes, line heights, and font weights would have to be declared in every component. Therefore, common properties were extracted into SCSS mixins and reused across component styles.
- **Maintaining structure with a large volume of files:** as development progresses, a lot of files, classes, and DOM elements accumulate — keeping track of all connections between components and their media queries becomes physically difficult, requiring extreme concentration when making changes, otherwise there is a risk of making a mistake.
- **Disabling iOS auto-detection:** the `format-detection` meta tag (`telephone=no, date=no, address=no, email=no`) disables the automatic recognition of phone numbers, dates, addresses, and emails, which iOS turned into clickable links with system styling.
- **Sticky `:hover` on touch screens:** on touch screens, the `:hover` state does not reset after a tap — therefore, hover styles were restricted via a `@media (hover: hover)` media query.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- KEY SKILLS --->
<!-- ! -------------- --->

## 📈 Key Skills <span id="key-skills"></span>

- **Responsive Layout:** acquired skills in working with CSS media queries.
- **7-1 Pattern:** mastered the principle of organizing folder structure for styles to facilitate project maintenance.
- **BEM Methodology:** studied BEM principles and applied them in practice.
- **Interactive Components in TypeScript:** implemented tab switching and pagination in TypeScript without using third-party libraries.
- **Page Load Optimization:** applied `.webp` image format and minification of CSS and JavaScript files (during `production` configuration build).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- LICENSE --->
<!-- ! ----------- --->

## 📄 License <span id="license"></span>

Copyright © 2025–2026 [aLeeTheY](https://github.com/aLeeTheY)

The project is distributed under the [**MIT**](https://mit-license.org/) license.<br />See the [`LICENSE`][license-url] file for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- CONTACT --->
<!-- ! ----------- --->

## 🤝 Contact <span id="contact"></span>

<!-- [![GitHub][GitHub-logo]](https://github.com/aLeeTheY)
[![Telegram][Telegram-logo]](https://t.me/aLeeTheY)
[![Gmail][Gmail-logo]](mailto:aleethey@gmail.com) -->

GitHub: [aLeeTheY](https://github.com/aLeeTheY) <br/> Telegram: [@aLeeTheY](https://t.me/aLeeTheY) <br/> Email: [aleethey@gmail.com](mailto:aleethey@gmail.com)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ! --- ACKNOWLEDGMENTS --->
<!-- ! ------------------- --->

## 💖 Acknowledgments <span id="acknowledgments"></span>

[aLeeTheY](https://github.com/aLeeTheY) thanks the developers and communities behind the following projects:

- [Frontend Mentor](https://www.frontendmentor.io/) (for the **[Space Tourism](https://www.frontendmentor.io/challenges/space-tourism-multipage-website-gRWj1URZ3)** design layout)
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

Without these tools, the development of this project would have been **impossible**.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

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
