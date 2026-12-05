---
layout: default
title: Home
---

<section class="hero">
  <img src="{{ site.photo | relative_url }}" alt="Photo of {{ site.author }}">
  <div class="text">
    <h1>{{ site.author }}</h1>
    <p class="lead">{{ site.tagline }}</p>
  </div>
</section>

## What I'm doing now

<div class="now" markdown="1">
<span class="muted">Updated December 2026</span>

- Studying: what you are learning this term
- Building: the project you are working on
- Reading or exploring: a paper, a topic, a tool
</div>

## Latest posts

<ul class="postlist">
{% for post in site.posts limit:3 %}
  <li><a href="{{ post.url | relative_url }}">{{ post.title }}</a><br><span class="meta">{{ post.date | date: "%-d %B %Y" }}</span></li>
{% endfor %}
</ul>

More about me on the [About]({{ '/about/' | relative_url }}) page, or browse my [projects]({{ '/projects/' | relative_url }}).
