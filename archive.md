---
title: "Archive"
permalink: /archive/
description: "Every article, newest first."
---
{%- assign posts = site.posts | where_exp: "p", "p.preview != true" -%}
{%- if posts.size == 0 %}
No articles have been published yet.
{%- else %}
{%- assign by_year = posts | group_by_exp: "p", "p.date | date: '%Y'" %}
{%- for y in by_year %}
<h2>{{ y.name }}</h2>
<ul class="tty-archive">
{%- for p in y.items %}
  <li><a href="{{ p.url | relative_url }}">{{ p.title | escape }}</a> <span class="tty-meta">{% if site.data.sections[p.section] %}{{ site.data.sections[p.section].name | escape }} · {% endif %}<time datetime="{{ p.date | date_to_xmlschema }}">{{ p.date | date: "%-d %B %Y" }}</time></span></li>
{%- endfor %}
</ul>
{%- endfor %}
{%- endif %}
