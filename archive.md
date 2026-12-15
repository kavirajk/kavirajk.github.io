---
layout: default
title: Writing
permalink: /archive/
---
{% assign by_year = site.posts | group_by_exp: "post", "post.date | date: '%Y'" %}
{% for year in by_year %}
<h2 class="section">{{ year.name }}</h2>
{% include post-list.html posts=year.items %}
{% endfor %}
