---
author: "Marcin M"
title: "The History of PHP: From PHP/FI to the Web's Workhorse"
date: 2022-03-10T20:50:29Z
lastmod: 2026-12-08T10:00:00+01:00
description: "How PHP began: Rasmus Lerdorf's 1994 CGI scripts, the 'Personal Home Page / Forms Interpreter' (PHP/FI), its 1995 public release, and an example of the early PHP/FI syntax."
summary: "A short history of PHP â€” from Rasmus Lerdorf's 1994 C-based CGI scripts to the 1995 release of PHP/FI, the Perl-flavoured interpreter that seeded the language that would run much of the web."
aliases: []
draft: false
categories: ["PHP"]
tags: ["php", "history", "web"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/Php/cover.png"
  alt: "The history of PHP"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/Php.md"
---

PHP's development began in **1994**, when **Rasmus Lerdorf** wrote several Common Gateway Interface (CGI) programs in C to maintain his personal homepage. He extended them to handle web forms and talk to databases, and called the result the **"Personal Home Page / Forms Interpreter"** â€” PHP/FI.

PHP/FI could be used to build simple, dynamic web applications. To speed up bug reports and improve the code, Lerdorf announced the release of **PHP Tools version 1.0** on the Usenet group [comp.infosystems.www.authoring.cgi](https://groups.google.com/g/comp.infosystems.www.authoring.cgi) on **8 June 1995**. That release already had much of what PHP does today: Perl-like variables, form handling, and the ability to embed code in HTML. The syntax resembled Perl, but was simpler, more limited, and less consistent.

## Example: early PHP/FI code

The original syntax looked quite different from modern PHP â€” closer to a set of HTML-style directives:

```php
<!--include /text/header.html-->

<!--getenv HTTP_USER_AGENT-->
<!--ifsubstr $exec_result Mozilla-->
Hey, you are using Netscape!<p>
<!--endif-->

<!--sql database select * from table where user='$username'-->
<!--ifless $numentries 1-->
Sorry, that record does not exist<p>
<!--endif exit-->
Welcome <!--$user-->!<p>
You have <!--$index:0--> credits left in your account.<p>

<!--include /text/footer.html-->
```

From this modest form-and-template interpreter, PHP grew â€” through the PHP 3 rewrite and the Zend Engine behind PHP 4 â€” into one of the most widely deployed languages on the web.
