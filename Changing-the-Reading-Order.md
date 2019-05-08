# Changing the Reading Order

The reading order is the sequence in which files are arranged when viewing the book. The reading order can be set by updating `YAML` files by build type. This allows content to be structured differently for outputted formats. 

File names are included in the `YAML` in the desired reading order. You can also nest content. 

The only exception to this is the **Figures** section. Since **b-ber** creates figures pages during the build step, you only need to include a `figures-titlepage` entry in the `YAML` files to indicate where you'd like the figures section to be placed. Find more detailed information below.

## YAML Entries and the Reading Order

**b-ber** makes a number of YAML files for you when starting a new project. Each file controls the reading order for each of the different output formats:

- `_project/epub.yml`
- `_project/mobi.yml`
- `_project/pdf.yml`
- `_project/sample.yml`
- `_project/web.yml`

When you add or remove Markdown files to your project, **b-ber** will automatically update the YAML files to keep everything in sync.

## Setting the Desired Reading Order

The reading order of the book will follow the order of the files listed in the YAML file.

**Note**: Do not include the file extension when listing items here manually.

```yaml
- Cover
- Chapter-One
- Chapter-Two
```

## Setting the Reading Order of Figures

**b-ber** creates figures pages during the build process. Each `figure` directive it encounters will be added to a list of illustrations. You can set the order of the list of illustrations by adding the `figures-titlepage` property to the `<type>.yml` files.

```yaml
- Cover
- Chapter-One
- Chapter-Two
- figures-titlepage
- Colophon
```

It is not possible to change the order of the figures as they appear in the figures section. **b-ber** guarantees that they will be included in the same order as they are sequenced in the project's Markdown files.

## Hiding Content from the Table of Contents

**b-ber** creates a table of contents with each project. To hide entries from the table of contents, add `in_toc: false` to that entry.

**Note**: This does not remove the file from the project. It only prevents it from being listed in the table of contents.

```yaml
- Cover:
    in_toc: false # Will not appear in the table of contents
- Chapter-One
- Chapter-Two
```

## Naming Entries in the Table of Contents

Add a name to a chapter in the table of contents by editing that Markdown file's front matter. No changes need to be made to the `<type>.yml` files.

```md
---
title: Chapter One
---

# Chapter One
```

## Nesting Entries

Nest chapters by wrapping them in a `section`:

__`epub.yml`__

```yaml
- part-1
- section:
    - chapter-1-1
    - chapter-1-2
- part-2
- section:
    - chapter-2-1
    - chapter-2-2
```

Chapters can be nested to any depth:

```yaml
- part-1
- section:
    - chapter-1-1
    - section:
        - chapter-1-1-1
        - section:
            - chapter-1-1-1-1
```


## EPUB: Creating Non-Linear Content

EPUB 3.0 allows non-linear pages, which means they are hidden from the table of contents in the reading application. To create non-linear pages, assign `linear: false` to the file name. This does not remove the files from the project; it only hides them in the final output in the TOC.

```yaml
- chapter-1
- hidden-page:
    linear: false
- chapter-2
- chapter-3
```

The `in_toc` and `linear` properties can also be combined.

```yaml
- chapter-1
- hidden-page:
    linear: false
    in_toc: false
- chapter-2
- chapter-3
```
