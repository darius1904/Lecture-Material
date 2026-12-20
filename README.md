# Simulation Software Engineering Lecture Material

![markdownlint](https://github.com/Simulation-Software-Engineering/lecture-materials/actions/workflows/markdownlint.yml/badge.svg)
[![PDFs](https://github.com/Simulation-Software-Engineering/lecture-materials/actions/workflows/create-pdfs-from-markdown.yml/badge.svg)](https://github.com/Simulation-Software-Engineering/Lecture-Material/actions/workflows/create-pdfs-from-markdown.yml)
[![CC BY 4.0][cc-by-shield]][cc-by]

This fork collects course notes and exercises on developing, testing, and sharing simulation software. Start with the [local timetable](timetable.md) for the course sequence or choose a chapter below.

The [upstream course](https://github.com/Simulation-Software-Engineering/Lecture-Material) changes each semester. This copy also includes the [winter 2024–25 schedule](00_organization/wt2425/timetable.md). See the [contribution guide](CONTRIBUTING.md) before proposing edits.

## List of Chapters

1. [Version Control](01_version_control)
2. [Virtualization and Containers](02_virtualization_and_containers)
3. [Building and Packaging](03_building_and_packaging)
4. [Documentation](04_documentation)
5. [Testing and CI](05_testing_and_ci)
6. [Miscellaneous](06_miscellaneous)

## Linting

The markdown files can be checked using [markdownlint](https://github.com/markdownlint/markdownlint/). Once the linter is installed, run it locally from the root of this repository using

```sh
mdl .
```

It will automatically read the markdownlint configuration of this repository. The linter is configured in the files `.mdl.rb` and `.mdlrc`. The majority of the configuration is done in `.mdl.rb`.

## Third-Party Content

In several parts of the material, we use content from

> Irving, Hertweck, Johnston, Ostblom, Wickham, and Wilson: [Research Software Engineering with Python](https://third-bit.com/py-rse), 2021,

a book, which we also recommend to recap Git/Bash/Python basics.

## License

This work is licensed under a
[Creative Commons Attribution 4.0 International License][cc-by].

[![CC BY 4.0][cc-by-image]][cc-by]

[cc-by]: http://creativecommons.org/licenses/by/4.0/
[cc-by-image]: https://i.creativecommons.org/l/by/4.0/88x31.png
[cc-by-shield]: https://img.shields.io/badge/License-CC%20BY%204.0-blue.svg
