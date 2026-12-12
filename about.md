---
title: "About"
permalink: /about/
placeholder: true
sitemap: false
---
{% include tty/placeholder.html text="Who is behind The Travelling Years and why it exists (D06)." %}

## Who we are

{% include tty/placeholder.html text="The founder, in a few sentences (D06)." %}

## What we cover

{% include tty/placeholder.html text="The three sections and the Field Notes series (D07)." %}

## Contact {#contact}

{% if site.contact_email contains "@" -%}
Write to us at <a href="mailto:{{ site.contact_email }}">{{ site.contact_email }}</a>. We read every message.
{%- else -%}
{% include tty/placeholder.html text="Public contact email. Add it as contact_email in _config.yml and it will appear here automatically." %}
{%- endif %}

To report an error, see our [Corrections Policy]({{ '/corrections/' | relative_url }}).
