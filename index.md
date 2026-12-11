---
layout: page
title: "Home"
class: home
---

<div class="columns" markdown="1">

<div class="intro" markdown="1">

# Hi, I'm Aniketh Girish

<!-- <p class="hiring-note"><b>I'm open to full-time opportunities in the next 6~12 months, feel free to <a href="mailto:agirish@duckduckgo.com">contact me</a> if you think I'd be a fit!</b></p> -->

I work on privacy at [DuckDuckGo](https://duckduckgo.com/). I completed my Ph.D. *Cum Laude* at IMDEA Networks Institute in 2025, advised by [Dr. Narseo Vallina-Rodriguez](https://networks.imdea.org/team/imdea-networks-team/people/narseo-vallina-rodriguez/).

My research uses empirical measurement to expose how consumer technologies collect and share personal data without their users' knowledge, across mobile apps, the web, smart-home devices, and agentic AI, in which agents holding delegated user authority invoke functionality across systems and across the isolation boundaries that platform security models rely on. I publish in top-tier peer-reviewed venues in security, privacy, and Internet measurement (e.g., USENIX Security, PETS, ACM IMC). My research has been recognized by the academic community with the USENIX Security Distinguished Paper Award, the USENIX Internet Defense Prize, and the PETS Andreas Pfitzmann Best Student Paper Award, and by regulators with the CNIL-Inria Privacy Protection Prize.

During my Ph.D., I was a visiting researcher at Northeastern University's Cybersecurity and Privacy Institute with Prof. David Choffnes. Earlier, I held research positions at the Rochester Institute of Technology (USA), IIJ Innovation Institute (Japan), and Ben-Gurion University (Israel), and was a two-time Google Summer of Code contributor to KDE and GNU Wget.

</div>

<div class="me" markdown="1">
<picture>
  <img
    src='/images/aniketh2.jpg'
    alt='Aniketh Girish'/>
</picture>

{:.no-list}
* <a href="mailto:{{ site.email }}">{{ site.email }}</a>
</div>

</div>

<div class="impact-banner" markdown="1">

My findings have led to platform-level changes in operating systems, browsers, and device ecosystems. Android introduced a local-network permission and then a localhost permission in consecutive releases in response to my work. Chrome, Firefox, and DuckDuckGo deployed browser-level mitigations, uBlock Origin and AdGuard added tracking protections, and my work accelerated standardization at the W3C and informed privacy discussions at the IETF. More than 20 IoT vendors redesigned their device identifiers, and Google removed dozens of privacy-invasive apps and SDKs from the Play Store.

At the policy and enforcement level, my findings have informed regulatory, legislative, and legal proceedings in Europe and North America. [Spain's Prime Minister](https://www.lamoncloa.gob.es/lang/en/presidente/news/paginas/2025/20251119-metafuture-4th-edition.aspx) cited my research when announcing a parliamentary investigation into Meta under the Digital Services Act, before which we testified, and [members of the U.S. House of Representatives](https://schakowsky.house.gov/sites/evo-subsites/schakowsky.house.gov/files/evo-media-document/letter-to-meta-concerning-violation-of-android-privacy-protections.pdf) cited it in a formal oversight inquiry. My work has triggered class-action lawsuits in the United States, Canada, and Germany, and has received international media coverage from more than 100 outlets.

The full record is on the [Impact]({{ "/impact/" | relative_url }}) page and in my [CV]({{ "/assets/Aniketh_CV.pdf" | relative_url }}).

</div>


## Featured Publications

<div class="featured-publications">
  {% for pub in site.data.publications %}
    {% if pub.highlight %}
      {% capture pub_url %}{% if pub.pdf %}{{ pub.pdf }}{% elsif pub.link %}{{ pub.link }}{% else %}{{ "/publications/" | relative_url }}#{{ pub.id }}{% endif %}{% endcapture %}
      <div class="publication">
        <a href="{{ pub_url | strip }}" class="pub-title">{{ pub.title }}</a>
        <div class="authors">{% for author in pub.authors %}<span{% if author == "Aniketh Girish" %} class="me"{% endif %}>{{ author }}</span>{% if pub.co_first_authors contains author %}<sup>*</sup>{% endif %}{% unless forloop.last %}, {% endunless %}{% endfor %}{% if pub.co_first_authors %} <span class="co-first-note">(<sup>*</sup>co-first)</span>{% endif %}</div>
        <div class="pub-meta">
          <span class="venue">{% if pub.venue_short %}{{ pub.venue_short }}{% else %}{{ pub.venue_tags | first }}{% endif %} {{ pub.year }}</span>
          {% if pub.awards %}<span class="award"><i class="fas fa-award" aria-hidden="true"></i> {{ pub.awards | join: " &middot; " }}</span>{% endif %}
        </div>
        {% if pub.impact %}<div class="impact"><span class="impact-label">Impact:</span> {{ pub.impact }}{% if pub.impact_topic %} <a href="{{ "/impact/" | relative_url }}#{{ pub.impact_topic }}">Full impact&nbsp;&rarr;</a>{% endif %}</div>{% endif %}
      </div>
    {% endif %}
  {% endfor %}
</div>

<a href="{{ "/publications/" | relative_url }}" class="button">
  <i class="fas fa-chevron-circle-right"></i>
  Show All Publications
</a>

## Featured Projects

<div class="featured-projects">
  {% for project in site.data.projects %}
    {% if project.highlight == true %}
      <div class="fp-card">
        <div class="fp-card-top">
          <span class="fp-title">{{ project.title }}</span>
          {% if project.tags %}
          <div class="fp-tags">{% for tag in project.tags %}<span>{{ tag }}</span>{% endfor %}</div>
          {% endif %}
        </div>
        <p class="fp-desc">{{ project.description | strip_html | truncate: 140 }}</p>
        <div class="fp-links">
          {% if project.url %}<a href="{{ project.url }}"><i class="fas fa-link"></i> Site</a>{% endif %}
          {% if project.code %}<a href="{{ project.code }}"><i class="fab fa-github"></i> Code</a>{% endif %}
          {% if project.paper %}<a href="{{ project.paper }}"><i class="far fa-file-pdf"></i> Paper</a>{% endif %}
        </div>
      </div>
    {% endif %}
  {% endfor %}
</div>
<a href="{{ "/projects/" | relative_url }}" class="button">
  <i class="fas fa-chevron-circle-right"></i>
  Show All Projects
</a>


<div class="news" markdown="1">

## News

<ul>
{% for news in site.data.news limit:8 %}
  {% include news.html news=news %}
{% endfor %}
</ul>

<details class="news-more">
<summary>Show older news</summary>
<ul>
{% for news in site.data.news offset:8 %}
  {% include news.html news=news %}
{% endfor %}
</ul>
</details>

</div>
