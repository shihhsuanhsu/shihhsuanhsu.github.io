---
#
# By default, content added below the "---" mark will appear in the home page
# between the top bar and the list of recent posts.
# To change the home page layout, edit the _layouts/home.html file.
# See: https://jekyllrb.com/docs/themes/#overriding-theme-defaults
#
layout: page
title: About
hide_title: true
permalink: /
---

<h1 class="home-title">{{ site.title | escape }}</h1>
<p class="profile-affiliation">I’m a Ph.D. candidate in economics at
    <a class="hidden-links" href="https://liberalarts.utexas.edu/economics/faculty/sh54947">The University of Texas at Austin</a>.
    This website is still under construction.
    Please use the contact information below if you have any questions or would like to request my CV.
</p>
<ul class="profile-contact">
    <li>
        <span class="contact-label">Preferred email:</span>
        <a href="mailto:{{ site.author.email }}">{{ site.author.email }}</a>
    </li>
    <li>
        <span class="contact-label">University email:</span>
        <a href="mailto:{{ site.author.work_email }}">{{ site.author.work_email }}</a>
    </li>
</ul>


## Research {#research}

{% assign research_page = site.pages | where: "path", "research.md" | first %}
{{ research_page.content | markdownify }}
