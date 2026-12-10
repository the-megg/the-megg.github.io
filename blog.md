---
layout: default
title: Blog
permalink: /blog/
---

# Blog

{% if site.posts.size > 0 %}
<ul class="postlist">
{% for post in site.posts %}
  <li><a href="{{ post.url | relative_url }}">{{ post.title }}</a><br><span class="meta">{{ post.date | date: "%-d %B %Y" }}</span><p>{{ post.excerpt | strip_html | truncatewords: 30 }}</p></li>
{% endfor %}
</ul>
{% else %}
<p class="empty-state">No posts published yet. Check back for notes and lessons from my work.</p>
{% endif %}
