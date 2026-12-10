---
layout: default
title: Coursework
permalink: /coursework/
---

# Coursework

Selected coursework across computer science, machine learning, and biomedical signal processing.

{% for c in site.data.courses %}
<div class="entry">
  <h3>{{ c.name }}</h3>
  <ul class="course-list">
  {% for course in c.courses %}
    <li>{{ course }}</li>
  {% endfor %}
  </ul>
</div>
{% endfor %}
{% unless site.data.courses.size > 0 %}
<p class="empty-state">Coursework highlights will be added here.</p>
{% endunless %}
