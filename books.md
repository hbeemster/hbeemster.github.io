---
layout: page
title: Books
permalink: /books/
---

# 42 Books
This is a list of books that I liked reading. I will update it from time to time but restrain it to 42 books only!

{% for book in site.books %}
- [{{ book.title }}]({{ book.url }}) by {{ book.authors | join: ", " }}
{% endfor %}
