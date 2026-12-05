---
layout: default
title: Coursework
permalink: /coursework/
---

# Coursework

What I studied, what I made, and what stuck.

{% for c in site.data.courses %}
<div class="entry">
  <h3>{{ c.name }}</h3>
  <p class="tags">{{ c.term }}</p>
  <p>{{ c.topics }}</p>
  <p><strong>Built:</strong> {{ c.built }}</p>
  <p><strong>Learned:</strong> {{ c.learned }}</p>
</div>
{% endfor %}
