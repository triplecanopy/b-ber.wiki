# Table of Contents

**b-ber** makes a number of YAML files for you when starting a new project which refer to the different output formats:

- `_project/epub.yml`
- `_project/mobi.yml`
- `_project/pdf.yml`
- `_project/sample.yml`
- `_project/web.yml`

The table of contents for each build type is be created with the information in the corresponding YAML file. The separate YAML files allow for different book structures across different platforms.

When you add or remove Markdown files to your project, **b-ber** will automatically update the YAML files to keep everything in sync.

## Reading Order

The reading order of the book will follow the order of the files listed in the YAML file.

```yaml
- cover.xhtml
- titlepage.xhtml
- Chapter-One.xhtml
- Chapter-Two.xhtml
```

## Adding and Removing TOC Items

To hide entries from the TOC, add `in_toc: false` to that entry.

**Note**: This does not remove the file from the project. It only prevents it from being listed in the table of contents.

```yaml
- cover.xhtml:
    in_toc: false
- titlepage.xhtml
- Chapter-One.xhtml
- Chapter-Two.xhtml
```

## Naming TOC Entries

Add a name to a chapter in the TOC by editing that Markdown file's frontmatter. No changes need to be made to the `<type>.yml` files.

```md
---
title: Chapter One
---

# Chapter One
```

## Nesting TOC Items

Nest chapters by wrapping them in a `section`:

__`epub.yml`__

```yaml
- part-1.xhtml
- section:
    - chapter-1-1.xhtml
    - chapter-1-2.xhtml
- part-2.xhtml
- section:
    - chapter-2-1.xhtml
    - chapter-2-2.xhtml
```

__part-1.md__
```
---
title: Part 1
---
```

__chapter-1-1.md__
```
---
title: Chapter 1.1
---
```

__Output__

Chapters can be infinitely nested ∞

```yaml
- part-1.xhtml
- section:
    - chapter-1-1.xhtml
    - section:
        - chapter-1-1-1.xhtml
        - section:
            - chapter-1-1-1-1.xhtml
```


## Epub: Creating Non-Linear Content

Epub 3.0 allows non-linear, or "hidden" pages. Assign `linear: false` to the file name to create this effect.

**Note**: This does not remove the files from the project. It only hides them in the final output.

```yaml
- chapter-1.xhtml
- hidden-page.xhtml:
    linear: false
- chapter-2.xhtml
- chapter-3.xhtml
```
