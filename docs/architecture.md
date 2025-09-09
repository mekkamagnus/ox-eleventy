# Architecture Document: ox-eleventy

## 1. System Architecture Overview

### 1.1 Core Design Philosophy
ox-eleventy follows the established Org mode exporter pattern, specifically modeling the architecture of ox-html while adapting it for Eleventy static site generation. The system is designed to be:

- **Standards-compliant**: Follows Org mode exporter conventions
- **Modular**: Separates concerns into distinct functional layers
- **Extensible**: Allows customization through filters and derived backends
- **Performant**: Efficient processing with minimal overhead

### 1.2 Architectural Layers

```
┌─────────────────────────────────────────┐
│           User Interface Layer          │
│  ┌─────────────┐  ┌─────────────────┐  │
│  │ Export      │  │ Org Publishing  │  │
│  │ Dispatcher  │  │ System          │  │
│  └─────────────┘  └─────────────────┘  │
└─────────────────────────────────────────┘
┌─────────────────────────────────────────┐
│          Configuration Layer             │
│  ┌─────────────┐  ┌─────────────────┐  │
│  │ Export      │  │ Eleventy-       │  │
│  │ Options     │  │ Specific        │  │
│  └─────────────┘  │ Configuration   │  │
│                   └─────────────────┘  │
└─────────────────────────────────────────┘
┌─────────────────────────────────────────┐
│             Export Engine                │
│  ┌─────────────┐  ┌─────────────────┐  │
│  │ Backend     │  │ Filter          │  │
│  │ Definition  │  │ System          │  │
│  └─────────────┘  └─────────────────┘  │
└─────────────────────────────────────────┘
┌─────────────────────────────────────────┐
│           Transcoder Layer               │
│  ┌─────────────┐  ┌─────────────────┐  │
│  │ Element     │  │ Front Matter    │  │
│  │ Processors  │  │ Generator       │  │
│  └─────────────┘  └─────────────────┘  │
└─────────────────────────────────────────┘
```

## 2. Core Components

### 2.1 Backend Definition (`org-export-define-backend`)

The heart of ox-eleventy is the backend definition that maps Org mode elements to their Markdown equivalents:

```elisp
(org-export-define-backend 'eleventy
  '((bold . org-eleventy-bold)
    (italic . org-eleventy-italic)
    (headline . org-eleventy-headline)
    (link . org-eleventy-link)
    (src-block . org-eleventy-src-block)
    (paragraph . org-eleventy-paragraph)
    (plain-text . org-eleventy-plain-text)
    ;; ... additional transcoders
    )
  :filters-alist '((filter-paragraph . org-eleventy-filter-paragraph)
                  (filter-headline . org-eleventy-filter-headline)
                  (filter-final-output . org-eleventy-filter-final-output))
  :options-alist '((:eleventy-layout "ELEVENTY_LAYOUT" nil nil)
                   (:eleventy-permalink "ELEVENTY_PERMALINK" nil nil)
                   (:eleventy-date "ELEVENTY_DATE" nil nil)
                   (:eleventy-tags "ELEVENTY_TAGS" nil nil)
                   (:eleventy-categories "ELEVENTY_CATEGORIES" nil nil)
                   (:eleventy-description "ELEVENTY_DESCRIPTION" nil nil)
                   ;; ... additional options
                   ))
```

### 2.2 Export Process Flow

Following the ox-html workflow pattern:

```
1. Document Parsing
   ├─ Parse Org syntax into AST
   ├─ Extract metadata from #+KEYWORDS
   ├─ Identify all document elements
   └─ Build element hierarchy

2. Configuration Resolution
   ├─ Global variables (org-eleventy-*)
   ├─ File-level keywords (#+ELEVENTY_*)
   ├─ Subtree properties (:EXPORT_ELEVENTY_*)
   └─ Inline options (#+OPTIONS)

3. Filter Application
   ├─ Pre-processing filters
   ├─ Element-specific filters
   └─ Post-processing filters

4. Element Transcoding
   ├─ Process each Org element
   ├─ Apply corresponding transcoder
   ├─ Generate Markdown output
   └─ Handle special cases

5. Output Generation
   ├─ Generate front matter
   ├─ Combine transcoded content
   ├─ Apply templates
   └─ Write final output
```

### 2.3 Front Matter Generation

A key differentiator from ox-html is the comprehensive front matter system that supports Eleventy's requirements:

#### Essential Front Matter Fields
```yaml
---
title: "Page Title"        # Required for most templates
layout: "default"          # Required for template rendering
---
```

#### Common Optional Fields
```yaml
---
title: "Page Title"
description: "Brief description"
author: "Author Name" 
date: "2024-01-01"
tags: ["tag1", "tag2", "tag3"]
categories: ["category1", "category2"]
layout: "default"
permalink: "/custom-url/"
draft: false
featured: true
---
```

#### Eleventy-Specific Fields
```yaml
---
# Collections
tags: ["post"]              # Creates collections automatically
collections: ["articles"]

# Template integration
layout: "layouts/post.njk"
permalink: "/posts/{{ title | slug }}/"

# Computed data
eleventyComputed:
  permalink: "/posts/{{ title | slug }}/"
  readingTime: "5 min read"

# Processing control
templateEngineOverride: "md,liquid"
eleventyExcludeFromCollections: false
---
```

#### Front Matter Generation Implementation
```elisp
(defun org-eleventy--generate-front-matter (info)
  "Generate Eleventy-compatible front matter from INFO."
  (let* ((title (org-export-data (plist-get info :title) info))
         (date (org-export-data (plist-get info :date) info))
         (author (org-export-data (plist-get info :author) info))
         (description (org-export-data (plist-get info :description) info))
         (layout (org-eleventy--get-layout info))
         (permalink (org-eleventy--get-permalink info))
         (tags (org-eleventy--get-tags info))
         (categories (org-eleventy--get-categories info))
         (draft (plist-get info :eleventy-draft))
         (featured (plist-get info :eleventy-featured)))
    (concat "---\n"
            (format "title: %s\n" (org-eleventy--yaml-escape title))
            (format "date: %s\n" (org-eleventy--format-date date))
            (format "author: %s\n" (org-eleventy--yaml-escape author))
            (when description
              (format "description: %s\n" (org-eleventy--yaml-escape description)))
            (format "layout: %s\n" layout)
            (when permalink
              (format "permalink: %s\n" permalink))
            (when tags
              (format "tags: [%s]\n" 
                      (org-eleventy--yaml-array tags)))
            (when categories
              (format "categories: [%s]\n" 
                      (org-eleventy--yaml-array categories)))
            (when draft
              (format "draft: %s\n" (if draft "true" "false")))
            (when featured
              (format "featured: %s\n" (if featured "true" "false")))
            "---\n\n")))
```

#### Data Type Handling
```elisp
;; Support for various data types in front matter
(defun org-eleventy--yaml-escape (string)
  "Escape STRING for YAML compatibility."
  (when string
    (replace-regexp-in-string "\"" "\\\"" string)))

(defun org-eleventy--yaml-array (list)
  "Convert LIST to YAML array format."
  (when list
    (format "\"%s\"" (mapconcat #'identity list "\", \""))))
```
```

## 3. Component Details

### 3.1 Transcoder Functions

Each transcoder follows the standard Org mode pattern:

```elisp
(defun org-eleventy-headline (headline contents info)
  "Transcode HEADLINE element into Markdown.
CONTENTS is the contents of the headline.  INFO is a plist
holding export options."
  (let* ((level (org-export-get-relative-level headline info))
         (title (org-export-data (org-element-property :title headline) info))
         (anchor (org-eleventy--generate-anchor title)))
    (concat (make-string level ?#)
            " "
            title
            (when (org-export-with-tags info)
              (format " %s" 
                      (org-make-tag-string 
                       (org-export-get-tags headline info))))
            "\n")))
```

### 3.2 Filter System

Filters provide extensibility points:

```elisp
(defun org-eleventy-filter-paragraph (paragraph contents info)
  "Filter PARAGRAPH element with CONTENTS and INFO."
  ;; Custom paragraph processing logic
  contents)

(defun org-eleventy-filter-final-output (output info)
  "Filter final OUTPUT with INFO."
  ;; Final output processing
  output)
```

### 3.3 Configuration System

Multi-level configuration following Org mode conventions:

```elisp
(defgroup org-eleventy nil
  "Options specific to Eleventy export backend."
  :group 'org-export)

(defcustom org-eleventy-default-layout "default"
  "Default layout for Eleventy exports."
  :type 'string
  :group 'org-eleventy)

(defcustom org-eleventy-date-format "%Y-%m-%d"
  "Format string for dates in front matter."
  :type 'string
  :group 'org-eleventy)
```

## 4. Integration Architecture

### 4.1 Export Dispatcher Integration

```elisp
;;;###autoload
(defun org-eleventy-export-as-markdown ()
  "Export current buffer as Eleventy-compatible Markdown."
  (interactive)
  (org-export-to-buffer 'eleventy "*Org Eleventy Export*"))

;;;###autoload
(defun org-eleventy-export-to-markdown (&optional async subtreep visible-only)
  "Export current buffer as Eleventy Markdown file.
When optional argument ASYNC is non-nil, the process is done
asynchronously.  When SUBTREEP is non-nil, export current
subtree.  When VISIBLE-ONLY is non-nil, export only visible parts."
  (interactive)
  (org-export-to-file 'eleventy 
                      (org-export-output-file-name ".md" subtreep)
                      async subtreep visible-only))
```

### 4.2 Org Publishing Integration

```elisp
;;;###autoload
(defun org-eleventy-publish-to-markdown (plist filename pub-dir)
  "Publish an Org file to Eleventy Markdown.
PLIST is the property list for the given project.
FILENAME is the filename of the Org file to be published.
PUB-DIR is the publishing directory."
  (org-publish-org-to 'eleventy filename ".md" plist pub-dir))
```

## 5. Data Flow and Processing

### 5.1 Information Flow

```
Org Document → Parser → AST → Export Engine → Transcoders → Filters → Output
     ↓                                                                      ↑
Configuration → Options Resolver → Communication Channel → Template Engine
```

### 5.2 Communication Channel

The communication channel (plist) carries export information:

```elisp
;; Key information in communication channel
(:title "Document Title"
 :author "Author Name"
 :date "2024-01-01"
 :eleventy-layout "post"
 :eleventy-tags '("emacs" "org-mode")
 :headline-levels 4
 :with-toc t
 :with-tags t
 ;; ... additional properties
 )
```

## 6. Error Handling and Validation

### 6.1 Error Handling Strategy

```elisp
(defun org-eleventy--validate-configuration (info)
  "Validate export configuration in INFO.
Signal error for invalid configuration."
  (let ((layout (plist-get info :eleventy-layout)))
    (when (and layout (string-empty-p (string-trim layout)))
      (error "Invalid layout specification: %s" layout))))

(defun org-eleventy--safe-export (export-fn)
  "Safely execute EXPORT-FN with error handling."
  (condition-case err
      (funcall export-fn)
    (error
     (message "Export failed: %s" (error-message-string err))
     nil)))
```

### 6.2 Validation Points

- **Configuration validation**: Ensure valid front matter
- **Syntax validation**: Check for unsupported features
- **Output validation**: Verify generated Markdown
- **Path validation**: Ensure output directories exist

## 7. Performance Considerations

### 7.1 Optimization Strategies

- **Lazy processing**: Process elements only when needed
- **Caching**: Cache frequently computed values
- **Batch operations**: Process similar elements together
- **Memory management**: Clean up temporary data structures

### 7.2 Performance Metrics

- Export time: < 2 seconds for typical documents
- Memory usage: < 50MB for standard documents
- File size support: Up to 100KB without degradation

## 8. Extensibility and Customization

### 8.1 Derived Backends

```elisp
(org-export-define-derived-backend 'my-eleventy 'eleventy
  :translate-alist '((headline . my-eleventy-custom-headline))
  :options-alist '((:my-custom-option nil nil "MY_OPTION")))
```

### 8.2 Custom Filters

```elisp
(add-to-list 'org-export-filter-headline-functions 
             'my-custom-headline-filter)

(defun my-custom-headline-filter (headline contents info)
  "Custom headline filter."
  ;; Custom processing logic
  contents)
```

### 8.3 Template System

```elisp
(defcustom org-eleventy-template-functions nil
  "List of functions to customize export templates."
  :type 'hook
  :group 'org-eleventy)
```

## 9. Testing Architecture

### 9.1 Test Structure

```
tests/
├── unit/                    # Unit tests
│   ├── transcoders.el
│   ├── front-matter.el
│   └── filters.el
├── integration/             # Integration tests
│   ├── export-workflow.el
│   └── eleventy-compat.el
└── performance/             # Performance tests
    └── benchmark.el
```

### 9.2 Test Strategy

- **Unit tests**: Individual function testing
- **Integration tests**: End-to-end export workflow
- **Performance tests**: Benchmarking and profiling
- **Regression tests**: Ensure bug fixes don't reoccur

## 10. Future Extensions

### 10.1 Planned Enhancements

- **Multi-format support**: HTML, JSON, other Eleventy formats
- **Advanced front matter**: Support for Eleventy data files
- **Template integration**: Direct Eleventy template processing
- **Live preview**: Real-time export preview

### 10.2 Architecture Considerations

- Maintain backward compatibility
- Support multiple Eleventy versions
- Enable plugin architecture
- Provide comprehensive API documentation