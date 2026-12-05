---
layout: default
title: About
permalink: /about/
---

# About

Two or three sentences on who you are and what you are interested in. Write it the way you would explain it to a curious classmate.

## Where I'm heading

What you intend to do next: the kind of problems you want to work on, the roles or research you are aiming for, and what you want to learn along the way.

## What I've done so far

<ol class="timeline">
{% for item in site.data.timeline %}
  <li>
    <span class="when">{{ item.when }}</span><br>
    <span class="what">{{ item.what }}</span>
    <p>{{ item.detail }}</p>
  </li>
{% endfor %}
</ol>
