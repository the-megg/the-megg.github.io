---
layout: default
title: Projects
permalink: /projects/
---

# Projects

{% for p in site.data.projects %}
<div class="entry">
  <h3>{{ p.name }}</h3>
  <p>{{ p.summary }}</p>
  <p class="tags">{{ p.tech | join: ", " }}</p>
  <p class="go">
    {% if p.github != "" %}<a href="{{ p.github }}">Code</a>{% endif %}
    {% if p.demo != "" %}<a href="{{ p.demo }}">Demo</a>{% endif %}
  </p>
</div>
{% endfor %}
