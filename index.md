---
layout: default
---
<h1>{{ site.title | escape }} <span lang="zh">{{ site.chinese_name | escape }}</span></h1>

I work on PostgreSQL internals and AI infrastructure.

## Articles

<div class="filters" role="group" aria-label="Filter articles" hidden>
  <button type="button" data-filter="all" aria-pressed="true">All</button>
  <button type="button" data-filter="knowledge" aria-pressed="false">Knowledge</button>
  <button type="button" data-filter="life" aria-pressed="false">Life</button>
</div>

{% for post in site.posts %}
<article data-category="{{ post.category | escape }}">
<small>{{ post.date | date: "%b %-d, %Y" }}</small>
<h3><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h3>
{{ post.excerpt }}
</article>
{% endfor %}

<script>
  const filters = document.querySelector('.filters');
  const articles = document.querySelectorAll('article[data-category]');
  for (const button of filters.children) {
    button.addEventListener('click', () => {
      const selected = button.dataset.filter;
      for (const item of filters.children) {
        item.setAttribute('aria-pressed', item === button);
      }
      for (const article of articles) {
        article.hidden = selected !== 'all' && article.dataset.category !== selected;
      }
    });
  }
  filters.hidden = false;
</script>

## Projects

[**Umbra ↗**]({{ site.umbra }}) · PostgreSQL storage manager prototype

Exploring how physical page remapping can reduce WAL volume while preserving a recovery baseline.
