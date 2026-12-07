# tugab.github.io

![License](https://img.shields.io/github/license/svetlyobg/tugab.github.io)
![GitHub repo size](https://img.shields.io/github/repo-size/svetlyobg/tugab.github.io)
![GitHub top language](https://img.shields.io/github/languages/top/svetlyobg/tugab.github.io)
![GitHub language count](https://img.shields.io/github/languages/count/svetlyobg/tugab.github.io)
![GitHub pull requests](https://img.shields.io/github/issues-pr/svetlyobg/tugab.github.io)
![GitHub issues](https://img.shields.io/github/issues/svetlyobg/tugab.github.io)
![Twitter Follow](https://img.shields.io/twitter/follow/svkosev?style=social)

[Български](#български) · [English](#english)

---

## Български

Статичен HTML сайт с учебния план и помощни материали за магистърската програма **„Компютърни системи и технологии" (КСТ)** в Технически университет – Габрово.

### Съдържание

- **Начална страница (`index.html`)** — входна страница с връзка към списъка с дисциплините.
- **Учебен план (`syllabus.html`)** — пълен списък на задължителните, избираемите дисциплини, проектите и практиката за трите семестъра, както и връзки към указания и правила за разработване и форматиране на дипломна работа.
- **Материали за 3-ти семестър:**
  - `3-semester/PKS/PKS.html` — *Проектиране на компютърни системи* (преподаватели и връзка към лекции).
  - `3-semester/SII/SII.html` — *Системи с изкуствен интелект* (преподавател и бележка за изпита).

### Структура на проекта

```text
tugab.github.io/
├── 3-semester/
│   ├── PKS/
│   │   └── PKS.html
│   └── SII/
│       └── SII.html
├── .gitignore
├── CLAUDE.md
├── index.html
├── LICENSE
├── README.md
└── syllabus.html
```

### Изисквания

Всеки модерен уеб браузър. Няма външни зависимости или процес на компилиране.

### Употреба

Отворете `index.html` директно в браузър или стартирайте локален HTTP сървър в папката на хранилището:

```bash
python -m http.server 8000
```

След това отворете `http://localhost:8000` в браузъра, за да разгледате страниците.

### Забележки

Част от външните връзки в `syllabus.html` (PDF документи от `kst.tugab.bg` и ръководството на UMass) и в `3-semester/PKS/PKS.html` (Google Drive) са към външни ресурси от 2017 г. и може вече да не са активни или да са преместени.

### Лиценз

Този проект се разпространява под лиценз **MIT** — вижте файла [LICENSE](LICENSE).

---

## English

A static HTML site containing the curriculum overview and study resources for the MSc program in **Computer Systems and Technologies (CSE / КСТ)** at the Technical University of Gabrovo.

### What's Included

- **Landing page (`index.html`)** — entry page linking to the course syllabus.
- **Curriculum (`syllabus.html`)** — complete list of compulsory courses, electives, projects, and internship across all 3 semesters, plus links to thesis formatting and TU-Gabrovo KST graduation guidelines.
- **3rd-semester course pages:**
  - `3-semester/PKS/PKS.html` — *Computer Systems Design* (lecturers and link to lecture materials).
  - `3-semester/SII/SII.html` — *Artificial Intelligence Systems* (lecturer info and exam note).

### Project Structure

```text
tugab.github.io/
├── 3-semester/
│   ├── PKS/
│   │   └── PKS.html
│   └── SII/
│       └── SII.html
├── .gitignore
├── CLAUDE.md
├── index.html
├── LICENSE
├── README.md
└── syllabus.html
```

### Requirements

Any modern web browser. No external dependencies or build step required.

### Usage

Open `index.html` directly in a browser, or serve the repository locally with a static HTTP server:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser to view the site.

### Notes

Some external links in `syllabus.html` (PDF documents on `kst.tugab.bg` and the UMass formatting guide) and `3-semester/PKS/PKS.html` (Google Drive folder) point to third-party resources from 2017 and may have moved or become unavailable.

### License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE).
