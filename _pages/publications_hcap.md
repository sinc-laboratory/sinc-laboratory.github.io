---
layout: single
title: "Human-Centered Audio Production Tools"
permalink: /publications/human-centered-audio-production-tools
taxonomy: Human-Centered Audio Production Tools
classes: wide2
---

<section class="taxonomy__section">
{% for post in site.publications reversed %}
  {% if post.categories contains page.taxonomy %}
      <div class="entries-{{ page.entries_layout | default: 'list' }}">
          <p class="archive__item-excerpt" itemprop="description">
            {% if post.paperurl %}<a href="{{ post.paperurl }}"><i class="fas fa-fw fa-file-pdf" aria-hidden="true"></i></a>{% endif %}
            <a href="{{ post.permalink }}">
            {{ post.citation }} </a>
          </p>
      </div>
  {% endif %}
{% endfor %}
</section>