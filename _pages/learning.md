---
layout: archive
title: "Learning"
permalink: /learning/
author_profile: true
archive_class: learning-archive
title_icon: lightbulb
---

<nav class="archive-jumps" aria-label="Learning topics">
  <span aria-hidden="true">Topics</span>
  {% for section in site.data.learning %}
    <a href="#{{ section.id }}" data-ss-opts='{"excludeWithin":[".archive-jumps"]}'>{{ section.title | escape }}</a>
  {% endfor %}
</nav>

<div class="learning-directory">
  {% for section in site.data.learning %}
    <section class="learning-section{% unless section.groups.first.title %} learning-section--compact{% endunless %}" aria-labelledby="{{ section.id }}">
      <h2 id="{{ section.id }}">{{ section.title | escape }}</h2>
      {% for group in section.groups %}
        <div class="learning-group">
          {% if group.title %}<h3 id="{{ group.id }}">{{ group.title | escape }}</h3>{% endif %}
          <ul class="resource-links{% if group.format %} resource-links--{{ group.format }}{% endif %}" role="list">
            {% for resource in group.links %}
              <li>
                <a href="{{ resource.url | escape }}">{{ resource.name | escape }}</a>
                {% if resource.talks %}
                  <a class="resource-talks" href="{{ resource.talks | escape }}" aria-label="{{ resource.name | escape }} talks">Talks</a>
                {% endif %}
                {% if resource.note %}<span class="resource-note">{{ resource.note | escape }}</span>{% endif %}
              </li>
            {% endfor %}
          </ul>
        </div>
      {% endfor %}
    </section>
  {% endfor %}
</div>
