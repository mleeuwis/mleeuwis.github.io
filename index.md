---
title: Home
layout: home
---

<div style="display: flex; flex-wrap: wrap; align-items: center; gap: 1.5rem;">

  <div style="flex: 0 0 300px; text-align: center;">
    <img src="{{ '/assets/images/home-image-robot.jpg' | relative_url }}"
         alt="Balance experiment figure"
         style="max-width: 100%; height: auto; border-radius: 8px;">
  </div>
  
  <div style="flex: 1 1 300px;">
    <p>
      I'm a PhD student working with Patrick Forbes at the Sensorimotor Neuroscience and Biorobotics Lab in Erasmus MC (Rotterdam), and a Visiting Researcher in Jean-Sébastien Blouin's Sensorimotor Physiology lab at the University of British Columbia (Vancouver).
    </p>
    <p>
      My work focuses on human movement and learning through the lens of 
      <a href="{{ '/projects/conditioning/' | relative_url }}">robotics</a>, 
      <a href="{{ '/projects/energy-expenditure-standing-gait/' | relative_url }}">biomechanics</a>, 
      and <a href="{{ '/projects/inversions/' | relative_url }}">neuroscience</a>.
      Before doing my PhD I studied Mechanical Engineering at TU Delft, where I worked with Heike Vallery and Katie Poggensee to design a 
      <a href="{{ '/projects/wheelchair-ziggy/' | relative_url }}">wheelchair</a>
      that could be pushed from the side.
    </p>
    <p>
      To find out more about what I'm working on, check out the <a href="{{ '/projects/' | relative_url }}">Projects page</a>.
    </p>
  </div>
</div>

<br>

---

## News
{% assign items = site.news | sort: "date" | reverse %}
{% if items and items.size > 0 %}
<ul class="news-list">
{% for item in items limit:5 %}
  <li>
    <strong>{{ item.date | date: "%Y-%m-%d" }}</strong> —
    {% if item.link %}
      <a href="{{ item.link }}" target="_blank">{{ item.title }}</a>
    {% else %}
      {{ item.title }}
    {% endif %}
  </li>
{% endfor %}
</ul>
<p><a href="{{ "/news/" | relative_url }}">See all news →</a></p>
{% else %}
<p><em>No news yet. Add files in `_news/` using `YYYY-MM-DD-title.md`</em></p>
{% endif %}


---

## Featured Projects
{% assign projs = site.projects | sort: "date" | reverse %}
<div class="projects-list">
{% for p in projs limit:3 %}
  <article class="project-row project-row-small">
    <a class="project-thumb" href="{{ p.url | relative_url }}">
      <img src="{{ p.image | relative_url }}" alt="{{ p.image_alt | default: p.title }}">
    </a>
    <div class="project-text">
      <h3 class="project-title"><a href="{{ p.url | relative_url }}">{{ p.title }}</a></h3>
      <p>{{ p.summary | default: p.excerpt | strip_html | truncate: 180 }}</p>
    </div>
  </article>
{% endfor %}
</div>
<p><a href="{{ "/projects/" | relative_url }}">See all projects →</a></p>

---

<!-- ## Recent Blog Posts
{% if site.posts and site.posts.size > 0 %}
{% for post in site.posts limit:3 %}
- **[{{ post.title }}]({{ post.url | relative_url }})**  
  <small>{{ post.date | date: "%b %-d, %Y" }}</small> - {{ post.excerpt | strip_html | truncate: 140 }}
{% endfor %}
<p><a href="{{ "/blog/" | relative_url }}">More posts →</a></p>
{% else %}
_ No posts yet. Add Markdown files in `_posts/` named `YYYY-MM-DD-title.md`. _
{% endif %} -->

## Contact

- **Email:** m.leeuwis@erasmusmc.nl 
- **Office:** Erasmus MC, Rotterdam - Ee-1459 
- **Affiliation:** [Sensorimotor Neuroscience and Biorobotics Lab](https://neuro.nl/research/forbes), Department of Neuroscience, Erasmus MC, University Medical Center Rotterdam, Rotterdam 3015 GD, The Netherlands ([staff page](https://neuro.nl/person/Matto-Leeuwis))


<!--
---

## Web presence

- [Google Scholar](https://scholar.google.com/citations?user=ta6pSAsAAAAJ&hl=en)  
- [ORCID](https://orcid.org/0009-0009-8728-0589)  
- [ResearchGate](https://www.researchgate.net/profile/Matto-Leeuwis)  
- [GitHub](https://github.com/mleeuwis)  
- [LinkedIn](https://www.linkedin.com/in/matto-leeuwis/)  
- [Department website](https://neuro.nl/research/forbes)
- [Erasmus MC staff page](https://neuro.nl/person/Matto-Leeuwis)
- [CV](/cv/)
-->