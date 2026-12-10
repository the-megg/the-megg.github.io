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

## Explore

<div class="home-grid">
  <a class="home-card" href="{{ '/about/' | relative_url }}">
    <h3>About</h3>
    <p>My background and direction.</p>
  </a>
  <a class="home-card" href="{{ '/projects/' | relative_url }}">
    <h3>Projects</h3>
    <p>Things I’ve built and what I learned.</p>
  </a>
  <a class="home-card" href="{{ '/coursework/' | relative_url }}">
    <h3>Coursework</h3>
    <p>Selected topics and practical work.</p>
  </a>
  <a class="home-card" href="{{ '/blog/' | relative_url }}">
    <h3>Writing</h3>
    <p>Notes and lessons from what I explore.</p>
  </a>
</div>

## Latest posts

{% if site.posts.size > 0 %}
<ul class="postlist">
{% for post in site.posts limit:3 %}
  <li><a href="{{ post.url | relative_url }}">{{ post.title }}</a><br><span class="meta">{{ post.date | date: "%-d %B %Y" }}</span></li>
{% endfor %}
</ul>
{% else %}
<p class="empty-state">No posts published yet. <a href="{{ '/blog/' | relative_url }}">Visit the writing page</a>.</p>
{% endif %}

## Get in touch

<p class="contact-links">
  {% if site.email %}<a href="mailto:{{ site.email }}">Email</a>{% endif %}
  <a href="https://github.com/{{ site.github }}">GitHub</a>
  <a href="https://www.linkedin.com/in/{{ site.linkedin }}">LinkedIn</a>
</p>
