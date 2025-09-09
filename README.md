# ox-eleventy

An Org mode exporter for the Eleventy static site generator.

## Overview

ox-eleventy is an Emacs Lisp package that enables you to write content in Org mode and export it to formats compatible with Eleventy (11ty), a simple static site generator. This bridge allows you to leverage Org mode's powerful editing capabilities while building modern static websites.

## Features

- Export Org mode files to Eleventy-compatible formats
- Support for Org mode syntax, including:
  - Headings and document structure
  - Lists and tables
  - Code blocks with syntax highlighting
  - Links and images
  - Footnotes and citations
- Customizable export options
- Integration with Eleventy's data cascade

## Installation

Add ox-eleventy to your Emacs configuration:

```elisp
;; Using use-package
(use-package ox-eleventy
  :ensure t
  :after org)

;; Manual installation
(add-to-list 'load-path "/path/to/ox-eleventy")
(require 'ox-eleventy)
```

## Usage

### Basic Export

1. Open an Org mode file
2. Use `C-c C-e` (`org-export-dispatch`)
3. Select the Eleventy export option

### Configuration

Configure export options in your Org files:

```org
#+ELEVENTY_LAYOUT: default
#+ELEVENTY_PERMALINK: /posts/{{ title | slug }}/
#+ELEVENTY_DATE: 2024-01-01
#+ELEVENTY_TAGS: emacs, org-mode, eleventy
```

### Eleventy Integration

1. Place your exported files in your Eleventy input directory
2. Configure Eleventy to process the exported files
3. Build your site with Eleventy

## Example Org File

```org
#+TITLE: My Blog Post
#+AUTHOR: Your Name
#+DATE: 2024-01-01
#+ELEVENTY_LAYOUT: post
#+ELEVENTY_TAGS: emacs, org-mode

* Introduction

This is a blog post written in Org mode and exported for Eleventy.

* Features

- **Bold text** and *italic text*
- [[https://example.com][Links]]
- Code blocks:

#+begin_src javascript
function hello() {
  console.log("Hello from Org mode!");
}
#+end_src

* Conclusion

Export seamlessly to Eleventy and build your static site.
```

## Contributing

Contributions are welcome! Please feel free to submit issues and pull requests.

## License

This project is licensed under the MIT License.