---
layout: page
title: Todas as conversas
permalink: /posts/
---

{% for post in site.posts %}
- {{ post.date | date: "%d/%m/%Y" }} · [{{ post.title }}]({{ post.url | relative_url }}){% if post.resumo %} — {{ post.resumo }}{% endif %}
{% endfor %}
