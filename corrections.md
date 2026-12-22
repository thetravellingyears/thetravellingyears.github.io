---
title: "Corrections Policy"
permalink: /corrections/
placeholder: false
sitemap: true
---

## Our commitment

Accuracy is central to the journalism of The Travelling Years. Despite careful research and verification, errors can occur.

When a factual error is confirmed, we correct it and explain substantive changes to readers.

This policy describes how we handle corrections, updates, clarifications and requests for reconsideration.

## Reporting an error

Readers can report possible inaccuracies, missing context or outdated information through our [Contact page]({{ '/about/#contact' | relative_url }}).

Please include the article title or link, a description of the issue and, where possible, supporting information or sources.

Reports will be assessed by the editor, with priority given to issues that could affect readers' safety, travel arrangements, finances or legal obligations.

We cannot guarantee an individual response to every message.

## Corrections

When information was inaccurate at the time of publication, we treat the change as a correction.

Confirmed factual errors are corrected as soon as reasonably possible.

Potentially serious errors involving immigration requirements, safety, financial consequences or other significant practical risks receive priority attention. We aim to assess these reports within two working days of becoming aware of them.

If an important claim cannot be verified immediately, we may add a temporary notice explaining that the information is under review.

Substantive corrections include a dated note explaining the original error and the change made.

We do not quietly change substantive facts without a note.

Minor spelling, grammar or formatting changes that do not alter factual meaning may be made without a formal notice. Changes to factual figures, dates or regulatory requirements are not treated as minor editorial corrections.

## Updates

Travel information can change after publication, particularly immigration rules, transport services, insurance conditions and prices.

An update reflects information that was accurate when published but has subsequently changed.

A correction addresses information that was inaccurate at the time of publication, including an incorrect description or prediction of a future regulatory change.

When the distinction is uncertain, we examine the original claim and the evidence available at the time of publication.

Material updates are dated and described in the article.

An update does not imply that every fact in the article has been checked again. We distinguish targeted updates from comprehensive reviews.

## Clarifications

A clarification may be necessary when a statement is factually correct but incomplete, ambiguous or potentially misleading.

Significant clarifications are dated and identified in the affected article.

## Corrections to the newsletter

If a substantive error appears in a newsletter already sent to subscribers, we correct the online version where applicable.

Serious errors that could materially affect readers' decisions will also be addressed through an appropriate follow-up communication when necessary.

Other substantive corrections will be mentioned in the next newsletter edition.

## Corrections log

Substantive corrections are documented in the affected articles and listed in the public corrections log on this page.

Each entry identifies the affected article and the date of the correction. The correction note in the article explains what changed.

{%- assign corrected = site.posts | where_exp: "p", "p.corrections.size > 0" -%}
{% if corrected.size > 0 %}
{% for p in corrected %}
- [{{ p.title | escape }}]({{ p.url | relative_url }}): {% for c in p.corrections %}{{ c.date | date: "%-d %B %Y" }}{% unless forloop.last %}, {% endunless %}{% endfor %}
{% endfor %}
{% else %}
No corrections have been published.
{% endif %}

## Requests for reconsideration

Readers who disagree with a correction decision, or believe an error has not been adequately addressed, may request a second review through our [Contact page]({{ '/about/#contact' | relative_url }}).

The editor will reconsider the issue in light of any additional evidence provided.

As a small independent publication, The Travelling Years does not currently have a separate editorial review board. Final editorial responsibility rests with its founder and editor.

## Editorial responsibility

**Jorge Luis Alonso G.** is the founder and editor of The Travelling Years and is responsible for decisions concerning corrections, updates and clarifications.

Substantive changes to this policy will be dated and documented.

*Version 1.0 — 21 December 2026*
