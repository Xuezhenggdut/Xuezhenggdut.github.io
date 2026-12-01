---
permalink: /
title: "About me"
title_icon: user-circle
excerpt: "About me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---
<div class="home-hero">
  <p class="home-lead">
    Zheng Xue received the Ph.D. degree in Information and Communication Engineering from Guangdong University of Technology (GDUT), Guangzhou, China, in 2024.
    He is currently a Postdoctoral Researcher at GDUT, working with <a href="https://yzw.gdut.edu.cn/info/1088/1333.htm"><span class="name-nowrap">Prof. Yi Fang</span></a> and <a href="https://teacher.gdut.edu.cn/hanguojun"><span class="name-nowrap">Prof. Guojun Han</span></a>.
  </p>
  <p class="home-focus"><strong>Research Interests:</strong> Vehicular Networks, Edge Intelligence, Cooperative Perception, and Agent Networks.</p>
</div>

{% include home-section-heading.html id="-education" icon="graduation-cap" title="Education" %}

<div class="edu-grid">
  <article class="edu-card">
    <img class="edu-logo" src="{{ '/images/logos/gdut-logo.svg' | relative_url }}" width="62" height="62" alt="Guangdong University of Technology logo">
    <div class="edu-body">
      <p class="edu-degree">Ph.D., Information and Communication Engineering</p>
      <p class="edu-school">School of Information Engineering, Guangdong University of Technology</p>
      <p class="edu-meta"><span>2021.09 - 2024.06</span> <span>Guangzhou, China</span></p>
    </div>
  </article>
  <article class="edu-card">
    <img class="edu-logo" src="{{ '/images/logos/gdut-logo.svg' | relative_url }}" width="62" height="62" alt="Guangdong University of Technology logo">
    <div class="edu-body">
      <p class="edu-degree">B.Eng., Electronic and Communication Engineering</p>
      <p class="edu-school">School of Information Engineering, Guangdong University of Technology</p>
      <p class="edu-meta"><span>2018.09 - 2021.06</span> <span>Guangzhou, China</span></p>
    </div>
  </article>
  <article class="edu-card">
    <img class="edu-logo" src="{{ '/images/logos/cqjtu-logo.svg' | relative_url }}" width="62" height="62" alt="Chongqing Jiaotong University logo">
    <div class="edu-body">
      <p class="edu-degree">Bachelor, Automotive Service Engineering</p>
      <p class="edu-school">College of Traffic and Transportation, Chongqing Jiaotong University</p>
      <p class="edu-meta"><span>2014.09 - 2018.06</span> <span>Chongqing, China</span></p>
    </div>
  </article>
</div>

{% include home-section-heading.html id="-selected-publications" icon="book-open" title="Selected Publications" %}

{% assign ranked_journals = site.data.publications.items | where: "type", "journal" | sort: "cited_by" | reverse %}
<div class="selected-pub-list">
  {% for pub in ranked_journals %}
  {% if forloop.index > 4 and pub.featured != true %}{% continue %}{% endif %}
  <article class="selected-pub-item{% if pub.figure %} selected-pub-item--illustrated{% endif %}">
    {% if pub.figure %}
    <a class="selected-pub-figure" href="{{ pub.figure | relative_url | escape }}" aria-label="View full-size figure for {{ pub.title | escape }}">
      <img src="{{ pub.figure | relative_url | escape }}" alt="{{ pub.figure_alt | default: pub.title | escape }}" width="320" height="200" loading="lazy" decoding="async">
    </a>
    {% endif %}
    <div class="selected-pub-content">
      <h3 class="selected-pub-title"><a href="{{ pub.paper_url | default: pub.scholar_url | escape }}" target="_blank" rel="noopener noreferrer">{{ pub.title | escape }}</a></h3>
      <p class="selected-pub-authors">
        {%- assign authors = pub.authors | split: ',' -%}
        {%- for author in authors -%}
          {%- assign name = author | strip -%}
          {%- if name == 'Z Xue' or name == 'Zheng Xue' -%}
            <strong>{{ name | escape }}</strong>
          {%- else -%}
            {{ name | escape }}
          {%- endif -%}
          {%- unless forloop.last %}, {% endunless -%}
        {%- endfor -%}
      </p>
      <p class="selected-pub-venue"><em>{{ pub.venue | escape }}</em>, {{ pub.year }}</p>
      <a class="selected-pub-citations" href="{{ pub.scholar_url | escape }}" target="_blank" rel="noopener noreferrer">Cited by <strong>{{ pub.cited_by }}</strong></a>
    </div>
  </article>
  {% endfor %}
</div>

<p class="selected-pub-more"><a href="{{ '/publications/' | relative_url }}">Full publication list <span aria-hidden="true">→</span></a></p>

{% if site.data.grants.size > 0 %}
<section aria-labelledby="grants">
  {% include home-section-heading.html id="grants" icon="file-text" title="Grants" %}
  <ul>
    {% for grant in site.data.grants %}
    <li>
      <strong>{{ grant.program | escape }}</strong><br>
      {{ grant.title | escape }}
      {% if grant.principal_investigator %}<br>Principal Investigator (PI): {{ grant.principal_investigator | escape }}{% endif %}
    </li>
    {% endfor %}
  </ul>
</section>
{% endif %}

{% include home-section-heading.html id="-projects" icon="graph" title="Projects" %}

- Performance Fairness and Isolation Algorithms for Multi-Tenant Enterprise SSDs
- Low-Latency Multi-Channel High-Definition Video Transmission System
  <!-- ![System Diagram](/images/FPGA.png "System Diagram") -->
- [V2X Cooperative Perception System](https://github.com/Xuezhenggdut/V2X_cooperative_perception_system)
- [Research on Resource Allocation and Collaborative Perception Technologies in Vehicular Edge Computing](http://xuezhenggdut.github.io/files/doctoral_thesis.pdf)
- [Research on Data Transmission and Caching Strategies in Vehicular Networks](http://xuezhenggdut.github.io/files/master_thesis.pdf)

{% include home-section-heading.html id="-open-source" icon="github" title="Open Source" %}

- [Paper with code for communication and network](https://github.com/Xuezhenggdut/Paper_with_code_for_communication_and_network) ![GitHub Repo stars](https://img.shields.io/github/stars/Xuezhenggdut/Paper_with_code_for_communication_and_network.svg?style=flat-square&cacheSeconds=3600)
- [learn how to research](https://github.com/Xuezhenggdut/learn_how_to_research) ![GitHub Repo stars](https://img.shields.io/github/stars/Xuezhenggdut/learn_how_to_research?style=flat-square)
- [Security in Vehicular Networks and Autonomous Driving](https://github.com/Internet-of-Vehicles-Code/Security_in_Vehicular_Networks_and_Autonomous_Driving) ![GitHub Repo stars](https://img.shields.io/github/stars/Internet-of-Vehicles-Code/Security_in_Vehicular_Networks_and_Autonomous_Driving?style=flat-square)

{% include home-section-heading.html id="-visitor-map" icon="globe-hemisphere-east" title="Visitor Map" %}

<div class="visitor-map">
  <a href="https://info.flagcounter.com/EfVl" target="_blank" rel="noopener noreferrer">
    <img class="visitor-map-image" src="https://s05.flagcounter.com/map/EfVl/size_m/txt_4D5357/border_FFFFFF/pageviews_1/viewers_0/flags_0/" alt="World map of visitor countries, provided by Flag Counter" width="600" height="291" decoding="async">
  </a>
  <p class="visitor-map-status" role="status" hidden>
    The visitor map is temporarily unavailable.
    <button class="visitor-map-retry" type="button">Retry</button>
  </p>
  <p class="visitor-map-caption"><a href="https://info.flagcounter.com/EfVl" target="_blank" rel="noopener noreferrer">View visitor statistics</a> &middot; Since October 13, 2026</p>
</div>
<script src="{{ '/assets/js/visitor-map.js' | relative_url }}" defer></script>
