---
layout: archive
title: "Publications"
title_icon: book-open
archive_class: publication-archive
permalink: /publications/
author_profile: true
---
{% assign author = site.data.authors[page.author] | default: site.author %}
{% assign data = site.data.publications %}
{% assign journals = data.items | where: "type", "journal" | sort: "year" | reverse %}
{% assign conferences = data.items | where: "type", "conference" | sort: "year" | reverse %}

<div class="pub-index">
  <div class="pub-summary">
    {% if data.profile %}
    <dl class="pub-metrics" aria-label="Google Scholar metrics">
      <div><dt>Citations</dt><dd>{{ data.profile.citations | default: "—" }}</dd></div>
      <div><dt>h-index</dt><dd>{{ data.profile.h_index | default: "—" }}</dd></div>
      <div><dt>i10-index</dt><dd>{{ data.profile.i10_index | default: "—" }}</dd></div>
    </dl>
    {% endif %}
    {% if author.googlescholar or data.updated_at %}
    <div class="pub-source">
      {% if author.googlescholar %}<a href="{{ author.googlescholar | escape }}">Google Scholar <span aria-hidden="true">↗</span></a>{% endif %}
      {% if data.updated_at %}<span>Updated <time datetime="{{ data.updated_at | date: '%Y-%m-%d' }}">{{ data.updated_at | date: "%-d %b %Y" }}</time></span>{% endif %}
    </div>
    {% endif %}
  </div>

  {% if journals.size > 0 and conferences.size > 0 %}
  <div class="pub-filter" role="group" aria-label="Filter publications by type" hidden>
    <button type="button" data-filter="all" aria-pressed="true" aria-controls="pub-journal pub-conference">All <span>{{ journals.size | plus: conferences.size }}</span></button>
    <button type="button" data-filter="journal" aria-pressed="false" aria-controls="pub-journal pub-conference">Journals <span>{{ journals.size }}</span></button>
    <button type="button" data-filter="conference" aria-pressed="false" aria-controls="pub-journal pub-conference">Conferences <span>{{ conferences.size }}</span></button>
  </div>
  {% endif %}

  {% if journals.size > 0 %}{% include publication-group.html kind="journal" title="Journal Articles" papers=journals %}{% endif %}
  {% if conferences.size > 0 %}{% include publication-group.html kind="conference" title="Conference Papers" papers=conferences %}{% endif %}
</div>

<script>
  (function () {
    const filters = document.querySelector(".pub-filter");
    if (!filters) return;

    const buttons = filters.querySelectorAll("button");
    const groups = document.querySelectorAll(".pub-block");
    buttons.forEach(function (button) {
      button.addEventListener("click", function () {
        const type = button.dataset.filter;
        buttons.forEach(function (option) {
          option.setAttribute("aria-pressed", String(option === button));
        });
        groups.forEach(function (group) {
          group.hidden = type !== "all" && group.dataset.block !== type;
        });
      });
    });
    filters.hidden = false;
  })();
</script>
