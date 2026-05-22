---
layout: default
title: "Craft"
---

<section class="post-hero">
  <p class="label post-hero-category">Category</p>
  <h1 class="post-hero-title">Craft</h1>
  <p class="post-hero-meta">Techniques, tools, and the details of making</p>
</section>

<section class="posts-section">
  <div class="section-header">
    <span class="label gold">All craft entries</span>
  </div>
  <div class="posts-grid">
    {% for post in site.posts %}
      {% if post.category == "Craft" %}
      <article class="post-card">
        <p class="label post-card-category">{{ post.category }}</p>
        <h2 class="post-card-title">{{ post.title }}</h2>
        <p class="post-card-excerpt">{{ post.excerpt | strip_html | truncate: 120 }}</p>
        <div class="post-card-footer">
          <span class="post-card-date">{{ post.date | date: "%b %d, %Y" }}</span>
          <a href="{{ post.url | relative_url }}" class="post-card-read">Read →</a>
        </div>
      </article>
      {% endif %}
    {% endfor %}
  </div>
</section>
