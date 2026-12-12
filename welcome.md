---
title: "Welcome"
permalink: /welcome/
placeholder: true
noindex: true
sitemap: false
---
{% include tty/placeholder.html text="A short thank-you for confirming the subscription and what to expect: about one letter every two weeks while travelling (D12, D29)." %}

## Where to begin

- [Start here]({{ '/start-here/' | relative_url }}): what this site is and how we work.
{%- assign first = site.posts | where_exp: "p", "p.preview != true" | last %}
{%- if first %}
- [{{ first.title | escape }}]({{ first.url | relative_url }}): our first article.
{%- else %}
- {% include tty/placeholder.html text="Link to the first article. It appears here automatically once an article is published." %}
{%- endif %}

## If you did not mean to subscribe

Every letter has a one-click unsubscribe link at the bottom. See our [Privacy]({{ '/privacy/' | relative_url }}) page.
