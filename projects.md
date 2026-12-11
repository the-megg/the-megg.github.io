---
layout: default
title: Projects
permalink: /projects/
---

# Projects

Selected projects, with notes on the problem, implementation, and tools used.

{% for p in site.data.projects %}
<div class="entry">
  <h3>{{ p.name }}</h3>
  <p class="context">{{ p.context }}</p>
  <p>{{ p.summary }}</p>
  <p class="tags">{{ p.tech | join: ", " }}</p>
  {% if p.github != "" or p.demo != "" or p.publication != "" %}
  <p class="go">
    {% if p.github != "" %}<a href="{{ p.github }}">Code</a>{% endif %}
    {% if p.demo != "" %}<a href="{{ p.demo }}">Demo</a>{% endif %}
    {% if p.publication != "" %}<a href="{{ p.publication }}">Publication</a>{% endif %}
  </p>
  {% endif %}
</div>
{% endfor %}
{% unless site.data.projects.size > 0 %}
<p class="empty-state">Projects are being added. In the meantime, you can find my code on <a href="https://github.com/{{ site.github }}">GitHub</a>.</p>
{% endunless %}
