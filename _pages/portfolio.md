---
layout: archive
title: "Personal projects"
permalink: /projects/
author_profile: true
---

{% include base_path %}


{% assign projects = site.projects | sort: "order" | reverse %}
{% for post in projects %}
  {% unless post.display == false or post.hidden == true%}
    {% include archive-single.html %}
  {% endunless %}
 {% endfor %}

