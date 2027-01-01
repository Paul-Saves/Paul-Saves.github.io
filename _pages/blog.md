---
permalink: /blog/
layout: page
title: Blog
description: "Short, accessible articles by Dr. Paul Saves on mathematics, epistemology, open science, and complex systems."
---

{% assign sections = "Mathematics|Complex Systems|Epistemology and Open Science" | split: "|" %}
<p class="mb-4">
{% for section in sections %}  <a href="#{{ section | slugify }}" class="btn btn-sm btn-outline-secondary mr-2 mb-2">{{ section }}</a>
{% endfor %}  <a href="{{ '/feed.xml' | relative_url }}" class="btn btn-sm btn-outline-secondary mr-2 mb-2"><i class="fas fa-rss mr-1"></i> RSS</a>
</p>

{% assign featured_posts = site.posts | where: "featured", true %}
{% if featured_posts.size > 0 %}
<section class="mb-5">
{% for post in featured_posts %}
<article class="card border-0 bg-light shadow-sm" style="border-left: 4px solid var(--ieee-blue) !important;">
  <div class="card-body py-3">
    <p class="x-small text-uppercase text-primary font-weight-bold mb-1" style="letter-spacing: 0.5px;">Start Here &middot; Personal note</p>
    <h2 class="h5 font-weight-bold mb-1"><a href="{{ post.url | relative_url }}" class="text-dark text-underline-hover">{{ post.title }}</a></h2>
    <p class="small text-secondary mb-2">{{ post.description }}</p>
    <a href="{{ post.url | relative_url }}" class="small font-weight-bold text-primary">Read the note &rarr;</a>
  </div>
</article>
{% endfor %}
</section>
{% endif %}

{% for section in sections %}
{% assign section_posts = site.posts | where: "section", section %}
<section class="mb-5">
<h2 id="{{ section | slugify }}" class="h4 font-weight-bold mb-3">{{ section }}</h2>
{% for post in section_posts %}
{% unless post.featured %}
<article class="mb-4 pb-3 border-bottom">
  <h3 class="h5 font-weight-bold mb-1"><a href="{{ post.url | relative_url }}" class="text-primary">{{ post.title }}</a></h3>
  <p class="small text-secondary mb-2">{% if post.about_work %}{{ post.about_work }}{% else %}{{ post.date | date: "%B %-d, %Y" }}{% endif %}</p>
  <p class="mb-0">{{ post.description }}</p>
</article>
{% endunless %}
{% endfor %}
</section>
{% endfor %}
