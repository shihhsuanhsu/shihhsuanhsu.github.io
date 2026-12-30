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

I am an Economics Ph.D. candidate at
<a href="https://liberalarts.utexas.edu/economics/faculty/sh54947" class="hidden-links">The University of Texas at Austin</a>.

Please email me at [daniel.sh.hsu@gmail.com](mailto:daniel.sh.hsu@gmail.com)
(or [shih-hsuan.hsu@austin.utexas.edu](mailto:shih-hsuan.hsu@austin.utexas.edu))
for any inquiries or to request my CV.


<h1>{{ site.title | escape }}</h1>
<p class="profile-affiliation">I’m a Ph.D. candidate in economics at
    <a href="https://liberalarts.utexas.edu/economics/faculty/sh54947">The University of Texas at Austin</a>.
    This website is still under construction.
    Please reach out using the contact information below for any inquires or to request my CV.
</p>
<ul class="profile-contact">
    <li>
        <span class="contact-label">Personal email</span>
        <a href="mailto:{{ site.author.email }}">{{ site.author.email }}</a>
    </li>
    <li>
        <span class="contact-label">University email</span>
        <a href="mailto:{{ site.author.work_email }}">{{ site.author.work_email }}</a>
    </li>
</ul>


## Research {#research}

{% assign research_page = site.pages | where: "path", "research.md" | first %}
{{ research_page.content | markdownify }}
