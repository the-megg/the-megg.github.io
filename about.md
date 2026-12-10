---
layout: default
title: About
permalink: /about/
---

# About

I’m a machine learning engineer and researcher pursuing an M.Sc. in Machine Learning at the University of Tübingen. My experience spans biomedical AI—from speech-based Alzheimer’s detection and ovarian tumor segmentation to production computer vision for embedded automotive systems.

## Research interests

- **Medical AI and biomedical signal processing:** neurological disorder diagnosis, medical imaging, cancer detection, and biosignal analysis.
- **Multimodal AI:** connecting speech, vision, and text.
- **Edge AI and autonomous systems:** real-time computer vision, sensor fusion, and hardware-efficient deep learning.

## Background

{% if site.data.timeline.size > 0 %}
<ol class="timeline">
{% for item in site.data.timeline %}
  <li>
    <span class="when">{{ item.when }}</span><br>
    <span class="what">{{ item.what }}</span>
    <p>{{ item.detail }}</p>
  </li>
{% endfor %}
</ol>
{% else %}
<p class="empty-state">Education and experience milestones will be added here.</p>
{% endif %}
