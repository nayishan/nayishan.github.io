---
layout: default
---
<h1>{{ site.title | escape }} <span lang="zh">{{ site.chinese_name | escape }}</span></h1>

I work on PostgreSQL internals and AI infrastructure. I study how transactions, storage, and write-ahead logging interact during checkpoints and crash recovery.

## Articles

{% for post in site.posts %}
<article>
<small>{{ post.date | date: "%b %-d, %Y" }}</small>
<h3><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h3>
{{ post.excerpt }}
</article>
{% endfor %}

## Projects

[**Umbra ↗**]({{ site.umbra }}) · PostgreSQL storage manager prototype

Exploring how physical page remapping can reduce WAL volume while preserving a recovery baseline.
