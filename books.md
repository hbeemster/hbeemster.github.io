---
layout: page
title: Books
permalink: /books/
---

# 42 Books
This is a list of books that I liked reading. I will update it from time to time but restrain it to 42 books only!

{% assign categories = site.books | sort_natural: "title" | group_by_exp: "book", "book.tags | first" | sort: "name" %}
{% for category in categories %}
{% assign words = category.name | split: "-" %}{% capture heading %}{% for word in words %}{{ word | capitalize }}{% unless forloop.last %} {% endunless %}{% endfor %}{% endcapture %}
## {{ heading }}
{% for book in category.items %}
- [{{ book.title }}]({{ book.url }}) by {{ book.authors | join: ", " }}
{% endfor %}
{% endfor %}
