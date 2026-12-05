---
layout: default
title: Blog
permalink: /blog/
---

# Blog

<ul class="postlist">
{% for post in site.posts %}
  <li><a href="{{ post.url | relative_url }}">{{ post.title }}</a><br><span class="meta">{{ post.date | date: "%-d %B %Y" }}</span><p>{{ post.excerpt | strip_html | truncatewords: 30 }}</p></li>
{% endfor %}
</ul>
