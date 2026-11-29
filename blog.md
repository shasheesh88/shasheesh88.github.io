---
layout: single
title: "Blog"
permalink: /blog/
author_profile: false
---

> This is where I think in public.

---

## About This Section

This space contains my written reflections — ideas, observations, lessons, and questions that feel worth recording.

Some posts will be technical.  
Some will be philosophical.  
Some will simply be notes to my future self.

I don't write to publish.  
I write to understand.

---

## Writings & Reflections

<div class="blog-entries">
  {% if site.posts.size > 0 %}
    {% for post in site.posts %}
      <article class="blog-card">
        <div class="blog-card__meta">
          <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%B %d, %Y" }}</time>
          {% if post.categories.size > 0 %}
            <span class="blog-card__category">{{ post.categories | join: ', ' }}</span>
          {% endif %}
        </div>
        <h3 class="blog-card__title">
          <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
        </h3>
        <p class="blog-card__excerpt">
          {{ post.excerpt | strip_html | truncate: 180 }}
        </p>
        <a href="{{ post.url | relative_url }}" class="blog-card__read-more">Read reflection →</a>
      </article>
    {% endfor %}
  {% else %}
    <p class="text-muted">No posts published yet.</p>
  {% endif %}
</div>

