---
layout: archive
title: ""
permalink: /publications/
author_profile: true
---

{% include base_path %}

  {% assign sorted_pubs = site.publications | sort: "order" %}
  {% for post in sorted_pubs %}
    {% include archive-single.html %}
  {% endfor %}
  
  


