# examination-advanced

Documents about the examination for the iSAQB® CPSA® Advanced Level (CPSA-A), in English and German.

This repository is public. Never add real examination tasks, reports or guidance for examiners.

## Documents

| Document | Source | Published so far |
|---|---|---|
| Examination rules, version 1.1, 28 December 2026 | [docs/examination-rules.adoc](docs/examination-rules.adoc) | PDF: [English](existing-docs/examination-rules-en.pdf), [German](existing-docs/examination-rules-de.pdf) |
| Sample task "BigSpender" (information system), version 1.6, 28 December 2026 | [docs/sample-task-bigspender.adoc](docs/sample-task-bigspender.adoc) | PDF: [English](existing-docs/sample-task-bigspender-en.pdf), [German](existing-docs/sample-task-bigspender-de.pdf) |

The AsciiDoc files were made from the PDF files. The [changelog](CHANGELOG.md) lists all changes since then.

## Folders

| Folder | Content |
|---|---|
| `docs/` | One AsciiDoc file per document. It includes the chapters from the folder with the same name. |
| `docs/images/` | Logos and the diagrams of the sample task, one picture per language |
| `docs/config/` | Settings for the build |
| `existing-docs/` | The PDF files as published on isaqb.org. Never edit them. |
| `license-copyright/` | iSAQB's licence text, a Git submodule |

## Change a text

Each chapter file holds both languages: German between `tag::DE[]` and `end::DE[]`, English between `tag::EN[]` and `end::EN[]`. Always change both. Write one sentence per line, then a change is easy to review.

When the content of a document changes:

1. Give it a new version number and date, in both languages, at the top of its main file and in the table above.
2. Describe the change in [CHANGELOG.md](CHANGELOG.md).
3. Name the document, its new version and the change in the commit message. Use one commit per document.

## Build

You need Docker. Clone with `git clone --recursive`, or run `git submodule update --init` afterwards.

```console
./curriculum-build.sh            # all documents, PDF and HTML, English and German
./curriculum-build.sh pdf DE     # only PDF, only German
```

On Windows, use `curriculum-build.bat`. The results are in `build/`. The build is the same as in [examination-expert](https://github.com/isaqb-org/examination-expert), and `build.config` lists the documents. GitHub builds every pull request. A tag such as `2027.1-rev0` creates a release and publishes the documents.

## Related repositories

- [examination-foundation](https://github.com/isaqb-org/examination-foundation): Foundation Level
- [examination-expert](https://github.com/isaqb-org/examination-expert): Expert Level

## Copyright

© International Software Architecture Qualification Board e. V. (iSAQB® e. V.). These documents are protected by copyright, see [license-copyright](https://github.com/isaqb-org/license-copyright).
