---
permalink: /blog/
layout: page
title: Blog
description: "Short, accessible articles by Dr. Paul Saves on frugal and explainable AI, surrogate modeling, and complex systems."
---

{% for post in site.posts %}
<article class="mb-4 pb-3 border-bottom">
  <h2 class="h5 font-weight-bold mb-1"><a href="{{ post.url | relative_url }}" class="text-primary">{{ post.title }}</a></h2>
  <p class="small text-secondary mb-2">{{ post.date | date: "%B %-d, %Y" }}</p>
  <p class="mb-0">{{ post.description }}</p>
</article>
{% endfor %}
