---
author: "Marcin M"
title: "HTML Basics: Elements, Attributes and Page Structure"
date: 2021-12-10T07:21:11Z
lastmod: 2026-12-08T10:00:00+01:00
description: "A beginner's tour of HTML: what an element is, the parts of a tag, how attributes work, nesting rules, empty elements, and the anatomy of a complete HTML document."
summary: "The essentials of HTML in one page â€” elements and tags, attributes, correct nesting, empty elements like <img>, and the boilerplate that makes up a full HTML document."
aliases: []
draft: false
categories: ["Html"]
tags: ["html", "basics", "web"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/Html/cover.png"
  alt: "HTML basics"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/Html.md"
---

**HTML (HyperText Markup Language)** is the code that structures a web page and its content â€” paragraphs, bulleted lists, images, data tables, and so on. It isn't a programming language; it's a *markup* language that tells the browser what each piece of content *is*. This is a quick tour of the essentials.

## So what is HTML?

HTML is made of a series of **elements**. You wrap parts of your content in elements to give them meaning or change how they behave â€” a word can become a link, text can be emphasised, an image can be embedded. Take a plain line of text:

`My cat is very grumpy`

To mark it up as a paragraph, you enclose it in paragraph tags:

```html
<p>My cat is very grumpy</p>
```

## Anatomy of an HTML element

An element is built from a few parts:

1. **The opening tag** â€” the element's name (here, `p`) wrapped in angle brackets: `<p>`. It marks where the element begins.
2. **The content** â€” what goes between the tags; here, the text `My cat is very grumpy`.
3. **The closing tag** â€” the same as the opening tag but with a leading slash: `</p>`. It marks where the element ends. Forgetting it is a classic beginner mistake and leads to odd results.
4. **The element** â€” the opening tag, content and closing tag together.

### Attributes

Elements can carry **attributes** â€” extra information that doesn't appear in the content itself:

```html
<p class="editor-note">My cat is very grumpy</p>
```

Here `class` is the attribute **name** and `editor-note` is its **value**. The `class` attribute gives the element a (non-unique) label you can target with CSS or JavaScript.

An attribute should have:

1. A space between it and the element name (or the previous attribute).
2. The attribute name, followed by an equals sign.
3. The value wrapped in quotation marks.

> **Note:** Values without ASCII whitespace or the characters `" ' \` = < >` can technically be left unquoted, but quoting every value keeps your markup consistent and readable.

## Nesting elements

You can put elements inside other elements â€” this is called **nesting**. To strongly emphasise just the word "very":

```html
<p>My cat is <strong>very</strong> grumpy.</p>
```

Elements must nest cleanly: whatever you open last, you close first. Since `<p>` opened before `<strong>`, you close `<strong>` before `<p>`. This is **wrong**:

```html
<p>My cat is <strong>very grumpy.</p></strong>
```

When tags overlap like that, the browser guesses what you meant â€” and the result is often not what you wanted.

## Empty elements

Some elements have no content and are called **empty** (or void) elements. The image element is the classic example:

```html
<img src="images/firefox-icon.png" alt="My test image">
```

It has attributes but no closing `</img>` tag and nothing inside it â€” an image doesn't wrap content, it embeds a file at that spot. (The `alt` text describes the image for screen readers and for when it fails to load.)

## Anatomy of an HTML document

Individual elements aren't much use alone. Here's how they combine into a complete page â€” the boilerplate you'll start almost every HTML file with:

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>My test page</title>
  </head>
  <body>
    <img src="images/firefox-icon.png" alt="My test image">
  </body>
</html>
```

What each line does:

- `<!DOCTYPE html>` â€” the **doctype**, a required preamble. Historically it linked to a ruleset; today it just ensures the browser renders in standards mode.
- `<html></html>` â€” the **root element**. It wraps everything else on the page.
- `<head></head>` â€” a container for things that *aren't* visible content: the character set, page description and keywords for search engines, links to CSS, and so on.
- `<meta charset="utf-8">` â€” sets the document's character encoding to UTF-8, which covers virtually every written language. Always set it.
- `<title></title>` â€” the page title shown in the browser tab and used when you bookmark the page.
- `<body></body>` â€” all the content you want visitors to see: text, images, video, and everything else.

## Summary

- HTML **structures** content; it's a markup language, not a programming language.
- An **element** = opening tag + content + closing tag; **attributes** add extra info.
- Nest elements cleanly (last opened, first closed), and remember **empty** elements like `<img>` have no closing tag.
- Every page is built from the `<!DOCTYPE html>` / `<html>` / `<head>` / `<body>` skeleton.

> This introduction follows the structure of MDN's *Getting started with the web* guide, which is published under [CC BY-SA 2.5](https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Attrib_copyright_license).
