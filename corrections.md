---
title: "Corrections Policy"
permalink: /corrections/
placeholder: true
sitemap: false
---
{% include tty/placeholder.html text="Introduction: how we handle errors (D10)." %}

## How to report an error

{% include tty/placeholder.html text="How readers can tell us about a mistake, with the contact address (D10)." %}

See [Contact]({{ '/about/#contact' | relative_url }}).

## How we correct

{% include tty/placeholder.html text="Corrections, updates and when each is used; how they look on an article (D10)." %}

## Corrections log

{%- assign corrected = site.posts | where_exp: "p", "p.corrections.size > 0" -%}
{% if corrected.size > 0 %}
{% for p in corrected %}
- [{{ p.title | escape }}]({{ p.url | relative_url }}): {% for c in p.corrections %}{{ c.date | date: "%-d %B %Y" }}{% unless forloop.last %}, {% endunless %}{% endfor %}
{% endfor %}
{% else %}
No corrections have been published.
{% endif %}
