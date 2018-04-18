# Changing the Reading Order

The reading order is the sequence in which files are arranged when viewing the book. The reading order can be set by updating `YAML` files on a per-build basis. This allows you to have content structured differently for Epubs than for Web builds, for example.

File names are included in the `YAML` in the desired reading order. You can also nest content, like sub-chapters in a book. 

**Figures** are are the only exception in how they are handled by `b-ber`. Since `b-ber` creates figures pages during the build step, you only need to include a `figures-titlepage` entry in the `YAML` files to indicate where you'd like the figures to be placed. Find more detailed information below.

## YAML Entries and the Reading Order

`b-ber` makes a number of YAML files for you when starting a new project. Each file controls the reading order for each of the different output formats:

- `_project/epub.yml`
- `_project/mobi.yml`
- `_project/pdf.yml`
- `_project/sample.yml`
- `_project/web.yml`

When you add or remove Markdown files to your project, `b-ber` will automatically update the YAML files to keep everything in sync.

## Setting the Desired Reading Order

The reading order of the book will follow the order of the files listed in the YAML file.

**Note**:   
Do not include the file extension when listing items here manually.

```yaml
- Cover
- Chapter-One
- Chapter-Two
```


## Setting the Reading Order of Figures

`b-ber` creates figures pages during the build process. Each `figure` directive it encounters will be added to a list of illustrations. You can set the order of the list of illustrations by adding the `figures-titlepage` property to the `<type>.yml` files.

```yaml
- Cover
- Chapter-One
- Chapter-Two
- figures-titlepage
- Epilog
```

It is not possible to change the order of the figures as they appear in the figures section, however, `b-ber` guarantees that they will be included in the same order as they are encountered in the project's Markdown files.


## Hiding Content from the Table of Contents

`b-ber` creates a table of contents with each project. To hide entries from the table of contents, add `in_toc: false` to that entry.

**Note**:   
This does not remove the file from the project. It only prevents it from being listed in the table of contents.

```yaml
- Cover:
    in_toc: false # Will not appear in the table of contents
- Chapter-One
- Chapter-Two
```

## Naming Entries in the Table of Contents

Add a name to a chapter in the table of contents by editing that Markdown file's frontmatter. No changes need to be made to the `<type>.yml` files.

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

Chapters can be infinitely nested ∞

```yaml
- part-1
- section:
    - chapter-1-1
    - section:
        - chapter-1-1-1
        - section:
            - chapter-1-1-1-1
```


## Epub: Creating Non-Linear Content

Epub 3.0 allows non-linear, or "hidden" pages. Assign `linear: false` to the file name to create this effect.

**Note**:   
This does not remove the files from the project. It only hides them in the final output.

```yaml
- chapter-1
- hidden-page:
    linear: false
- chapter-2
- chapter-3
```

You can also combine this the `in_toc` property discussed above.

```yaml
- chapter-1
- hidden-page:
    linear: false
    in_toc: false
- chapter-2
- chapter-3
```
