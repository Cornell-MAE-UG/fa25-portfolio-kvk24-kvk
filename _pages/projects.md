---
layout: default
title: Katherine Krishtopa - Portfolio
permalink: /projects/
---

<div class="gallery-container">
<div class="project-gallery">
    {% comment %} Projects appear in this order. Any project not listed here goes at the end. {% endcomment %}
    {% assign project_order = "torque-wrench,Fluid-Mechanical-Dissection,System-Dynamics,SLF_Project,heat_transfer_device,actuator-problem" | split: "," %}
    {% for name in project_order %}
      {% for project in site.projects %}
      {% assign slug = project.url | split: "/" | last %}
      {% if slug == name %}
      <div class="gallery-item">
        <a href="{{ project.url | relative_url }}">
          <img src="{{ project.image | relative_url }}" alt="{{ project.title }}"{% if project.image_position %} style="object-position: {{ project.image_position }};"{% endif %} />
          <p>{{ project.title}}</p>
        </a>
      </div>
      {% endif %}
      {% endfor %}
    {% endfor %}
    {% for project in site.projects %}
      {% assign slug = project.url | split: "/" | last %}
      {% unless project_order contains slug %}
      <div class="gallery-item">
        <a href="{{ project.url | relative_url }}">
          <img src="{{ project.image | relative_url }}" alt="{{ project.title }}"{% if project.image_position %} style="object-position: {{ project.image_position }};"{% endif %} />
          <p>{{ project.title}}</p>
        </a>
      </div>
      {% endunless %}
    {% endfor %}
</div>
</div>
