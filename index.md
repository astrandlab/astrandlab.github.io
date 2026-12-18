---
layout: splash
title: "Neuroengineering team"
permalink: /
header:
  overlay_color: "#008B8B"
  overlay_filter: "0.3"
  overlay_image: /assets/header.jpg
  caption: ""
intro:
  - text: >
      bla bla.
---

# Healthy Brain to Happy Life!

<img src="/assets/images/Team_2025.JPG" alt="Healthy Brain Image" style="display:block; width:70%; margin:20px auto; border-radius:4px;">

Our research focuses on improving health through enhancing brain function. Our mission is to enable brain-machine communication, promote brain plasticity and, provide targeted and beneficial neurotechnology. 

## News

<ul style="list-style:none; padding-left:0;">
{% for post in site.posts limit:5 %}
  <li style="margin-bottom:12px;">
    <strong>{{ post.date | date: "%-d %B %Y" }}</strong> –
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    {% if post.excerpt %}<div style="font-size:14px; color:#57606a;">{{ post.excerpt | strip_html | truncatewords: 30 }}</div>{% endif %}
  </li>
{% endfor %}
</ul>
