---
layout: page
title: Disassemblies
icon: fas fa-microchip
order: 2
---

Reverse engineering projects I'm currently working on.

## Harvest Moon GB

[GitHub repository](https://github.com/H0smax/HMGB-Disassembly)

### Blog posts

{% assign hmgb_posts = site.categories['Harvest Moon GB'] %}

{% if hmgb_posts.size > 0 %}
<ul>
{% for post in hmgb_posts %}
  <li>
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    <br>
    <small>{{ post.date | date: "%d %b %Y" }}</small>
  </li>
{% endfor %}
</ul>
{% else %}
*No entries published yet for this project.*
{% endif %}