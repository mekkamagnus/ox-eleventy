# ox-eleventy User Documentation

## Quick Start

ox-eleventy enables you to write content in Org mode and export it to Eleventy-compatible Markdown with proper front matter.

### Installation

Add to your Emacs configuration:

```elisp
;; Using use-package
(use-package ox-eleventy
  :ensure t
  :after org)

;; Manual installation
(add-to-list 'load-path "/path/to/ox-eleventy")
(require 'ox-eleventy)
```

### Basic Usage

1. Write your content in Org mode
2. Use `C-c C-e` to open the export dispatcher
3. Select `e` for Eleventy export
4. Choose your export option

## Front Matter Configuration

### Essential Front Matter

Every Eleventy page needs at minimum:

```org
#+TITLE: My Page Title
#+ELEVENTY_LAYOUT: default
```

This generates:
```yaml
---
title: My Page Title
layout: default
---
```

### Common Front Matter Fields

```org
#+TITLE: My Blog Post
#+AUTHOR: Your Name
#+DATE: 2024-01-01
#+DESCRIPTION: A brief description of this post
#+ELEVENTY_LAYOUT: post
#+ELEVENTY_PERMALINK: /blog/my-post/
#+ELEVENTY_TAGS: emacs, org-mode, eleventy
#+ELEVENTY_CATEGORIES: tutorials, web-development
```

### Advanced Front Matter

```org
#+TITLE: Advanced Post
#+ELEVENTY_LAYOUT: post
#+ELEVENTY_DRAFT: t
#+ELEVENTY_FEATURED: t
#+ELEVENTY_COLLECTIONS: articles, featured
```

## Front Matter Field Reference

### Basic Fields
| Org Keyword | Front Matter | Description |
|-------------|--------------|-------------|
| `#+TITLE:` | `title:` | Page title (required) |
| `#+AUTHOR:` | `author:` | Author name |
| `#+DATE:` | `date:` | Publication date |
| `#+DESCRIPTION:` | `description:` | Meta description |

### Eleventy-Specific Fields
| Org Keyword | Front Matter | Description |
|-------------|--------------|-------------|
| `#+ELEVENTY_LAYOUT:` | `layout:` | Template layout (required) |
| `#+ELEVENTY_PERMALINK:` | `permalink:` | URL pattern |
| `#+ELEVENTY_TAGS:` | `tags:` | Tags array |
| `#+ELEVENTY_CATEGORIES:` | `categories:` | Categories array |
| `#+ELEVENTY_DRAFT:` | `draft:` | Draft status (t/nil) |
| `#+ELEVENTY_FEATURED:` | `featured:` | Featured status (t/nil) |

### Content Organization
| Org Keyword | Front Matter | Description |
|-------------|--------------|-------------|
| `#+ELEVENTY_COLLECTIONS:` | `collections:` | Collection membership |
| `#+ELEVENTY_ORDER:` | `order:` | Numeric sorting |
| `#+ELEVENTY_READING_TIME:` | `readingTime:` | Estimated reading time |
| `#+ELEVENTY_DIFFICULTY:` | `difficulty:` | Content difficulty level |

## Export Options

### Export Commands

- `C-c C-e e e` - Export to Eleventy Markdown buffer
- `C-c C-e e E` - Export to Eleventy Markdown file
- `C-c C-e e b` - Export subtree only
- `C-c C-e e a` - Export asynchronously

### Configuration Options

```elisp
;; Default layout
(setq org-eleventy-default-layout "default")

;; Date format for front matter
(setq org-eleventy-date-format "%Y-%m-%d")

;; Auto-slug titles for permalinks
(setq org-eleventy-auto-slug t)

;; Default tags and categories
(setq org-eleventy-default-tags '("blog"))
(setq org-eleventy-default-categories '("articles"))
```

## Content Examples

### Blog Post

```org
#+TITLE: Getting Started with ox-eleventy
#+AUTHOR: Jane Doe
#+DATE: 2024-01-15
#+DESCRIPTION: Learn how to use ox-eleventy for your Eleventy site
#+ELEVENTY_LAYOUT: post
#+ELEVENTY_PERMALINK: /blog/getting-started-with-ox-eleventy/
#+ELEVENTY_TAGS: emacs, org-mode, eleventy, tutorial
#+ELEVENTY_CATEGORIES: tutorials, web-development
#+ELEVENTY_FEATURED: t

* Introduction

This is a comprehensive guide to using ox-eleventy with your Eleventy static site.

* Features

- **Seamless Org mode integration**
- **Automatic front matter generation**
- **Eleventy-compatible output**
- **Flexible configuration options**

* Code Blocks

Support for syntax-highlighted code blocks:

#+begin_src javascript
function hello() {
  console.log("Hello from ox-eleventy!");
}
#+end_src

* Conclusion

Start writing in Org mode and build beautiful sites with Eleventy!
```

### Documentation Page

```org
#+TITLE: Installation Guide
#+DESCRIPTION: How to install and configure ox-eleventy
#+ELEVENTY_LAYOUT: docs
#+ELEVENTY_ORDER: 2
#+ELEVENTY_CATEGORIES: documentation

* Prerequisites

- Emacs 26.1 or later
- Org mode 9.0 or later

* Installation

** Using package.el

M-x package-install RET ox-eleventy RET

** Manual Installation

Download the package and add to your load path:

#+begin_src emacs-lisp
(add-to-list 'load-path "/path/to/ox-eleventy")
(require 'ox-eleventy)
#+end_src

* Configuration

Add basic configuration to your Emacs init file:

#+begin_src emacs-lisp
(setq org-eleventy-default-layout "docs")
(setq org-eleventy-date-format "%Y-%m-%d")
#+end_src
```

### Project Page

```org
#+TITLE: Portfolio Website Redesign
#+DESCRIPTION: Complete redesign of a corporate portfolio website
#+AUTHOR: Design Team
#+DATE: 2024-01-10
#+ELEVENTY_LAYOUT: project
#+ELEVENTY_TAGS: portfolio, web-design, case-study
#+ELEVENTY_CATEGORIES: projects
#+ELEVENTY_FEATURED: t
#+ELEVENTY_CLIENT: Tech Company Inc.
#+ELEVENTY_TECHNOLOGIES: Eleventy, Tailwind CSS, JavaScript

* Project Overview

Redesign of a corporate portfolio website to improve user experience and showcase company capabilities.

* Technologies Used

- **Eleventy**: Static site generator
- **Tailwind CSS**: Utility-first CSS framework
- **JavaScript**: Interactive components
- **Netlify**: Hosting and deployment

* Results

- 40% increase in user engagement
- Improved mobile experience
- Faster load times
- Better SEO rankings
```

## Org Mode Syntax Support

### Text Formatting

| Org Syntax | Markdown Output |
|------------|-----------------|
| `*bold*` | `**bold**` |
| `/italic/` | `*italic*` |
| `_underline_` | `<u>underline</u>` |
| `=verbatim=` | `` `verbatim` `` |
| `~code~` | `` `code` `` |

### Headings

```org
* Level 1 Heading
** Level 2 Heading
*** Level 3 Heading
```

### Lists

```org
- Unordered list item
- Another item
  - Nested item
  - Another nested item

1. Ordered list item
2. Another item
   1. Nested ordered item
   2. Another nested item
```

### Links

```org
[[https://example.com][External Link]]
[[file:local-file.org][Local File]]
[[#custom-anchor][Internal Link]]
```

### Images

```org
[[/images/photo.jpg][Photo Caption]]
```

### Tables

```org
| Name  | Age | Occupation    |
|-------|-----|---------------|
| Alice | 28  | Developer     |
| Bob   | 32  | Designer      |
```

### Footnotes

```org
This is a statement[fn:1].

[fn:1] This is the footnote content.
```

## Integration with Eleventy

### Collections

ox-eleventy automatically creates Eleventy collections from tags:

```org
#+ELEVENTY_TAGS: post, tutorial
```

This makes your content available in `collections.post` and `collections.tutorial` in your Eleventy templates.

### Template Variables

The following variables are available in your Eleventy templates:

```liquid
<!-- Basic front matter -->
{{ title }}
{{ author }}
{{ date }}
{{ description }}

<!-- Eleventy-specific -->
{{ layout }}
{{ permalink }}
{{ tags }}
{{ categories }}

<!-- Content -->
{{ content }}
```

### Example Template

```liquid
<!-- _includes/layouts/post.njk -->
---
layout: default
---

<article class="post">
  <header>
    <h1>{{ title }}</h1>
    <div class="meta">
      <span>{{ date | date: "%B %d, %Y" }}</span>
      <span>By {{ author }}</span>
    </div>
    {% if tags %}
    <div class="tags">
      {% for tag in tags %}
        <span class="tag">{{ tag }}</span>
      {% endfor %}
    </div>
    {% endif %}
  </header>
  
  <div class="content">
    {{ content | safe }}
  </div>
</article>
```

## Troubleshooting

### Common Issues

**Export fails with "Invalid layout" error**
- Ensure the layout file exists in `_includes/layouts/`
- Check the layout name spelling

**Front matter not generated**
- Verify you have `#+TITLE:` and `#+ELEVENTY_LAYOUT:`
- Check for syntax errors in Org keywords

**Tags not working**
- Ensure tags are comma-separated: `#+ELEVENTY_TAGS: emacs, org-mode`
- Verify your Eleventy configuration handles collections

**Date format issues**
- Use ISO format: `#+DATE: 2024-01-01`
- Configure custom format: `(setq org-eleventy-date-format "%Y-%m-%d")`

### Debug Mode

Enable debug logging:

```elisp
(setq org-eleventy-debug t)
```

## Advanced Features

### Custom Filters

Add custom export filters:

```elisp
(defun my-eleventy-filter (text backend info)
  "Custom filter for ox-eleventy."
  ;; Your custom processing
  text)

(add-to-list 'org-export-filter-final-output-functions 
             'my-eleventy-filter)
```

### Derived Backends

Create custom backends:

```elisp
(org-export-define-derived-backend 'my-eleventy 'eleventy
  :translate-alist '((paragraph . my-eleventy-paragraph)))
```

### Publishing Integration

Use with Org publishing:

```elisp
(setq org-publish-project-alist
      '(("eleventy-site"
         :base-directory "./content"
         :base-extension "org"
         :publishing-directory "./output"
         :publishing-function org-eleventy-publish-to-markdown
         :headline-levels 4)))
```

## Contributing

We welcome contributions! Please see the main README.md for contribution guidelines.

## License

This project is licensed under the MIT License.