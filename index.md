---
layout: page
title: "Home"
class: home
---

<div class="columns" markdown="1">

<div class="intro" markdown="1">

# Hi, I'm Aniketh Girish

<!-- <p class="hiring-note"><b>I'm open to full-time opportunities in the next 6~12 months, feel free to <a href="mailto:agirish@duckduckgo.com">contact me</a> if you think I'd be a fit!</b></p> -->

I work on privacy at [DuckDuckGo](https://duckduckgo.com/). I completed my Ph.D. *Cum Laude* at IMDEA Networks Institute in 2025, advised by [Dr. Narseo Vallina-Rodriguez](https://networks.imdea.org/team/imdea-networks-team/people/narseo-vallina-rodriguez/), and was most recently a Postdoctoral Researcher there.

On the research side, my interests span across (1) empirical privacy measurement and auditing of platforms, apps, and AI systems, (2) AI safety — evaluation, moderation, and privacy risks in AI models and web agents, and (3) regulatory compliance. I have published in top peer-reviewed venues (e.g., PETS, IMC, USENIX Security). I received the USENIX Security 2026 Distinguished Paper Award, the USENIX Internet Defense Prize 2026, and the CNIL-Inria Privacy Protection Prize 2026 for exposing covert web-to-app tracking via localhost on Android. Our work on tracking in AI assistants received the PETS 2027 Andreas Pfitzmann Best Student Paper Award, and our analysis of Android AppFunctions was runner-up. <!-- and the Best Poster Award at the TMA'22 Ph.D. school for my novel approach to IoT testing. -->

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

My measurement-driven research has led to concrete technical impact across platforms and ecosystems. It directly influenced platform practices — Google introduced a local-network permission in Android 16 and a localhost permission in Android 17 as a direct result of my work — and prompted privacy redesigns by major IoT vendors (e.g., Philips, Apple, TP-Link, Google) the removal of dozens of privacy-invasive apps and SDKs from the Google Play Store, and two $2,000 bug bounties from Google for exposing covert local-network scans and canvas fingerprinting via embedded WebViews. Chrome, Firefox, and DuckDuckGo deployed browser-level mitigations, while uBlock Origin and AdGuard adopted tracking protections based on our findings. The work advanced and expedited deployment of the W3C Local Network Access (LNA) standard.

At the policy and enforcement level, the Spanish Prime Minister cited our research to announce a parliamentary investigation into Meta, before which our team testified. U.S. Congress members cited the research in a formal inquiry to Meta leadership. Class action lawsuits were filed in the U.S., Canada, and Germany. Our disclosures to European regulators (EDPS, AEPD, CNIL, EDPB, UK CMA) prompted enforcement discussions. The work has been covered by 100+ international media outlets including the Washington Post, Wired, Ars Technica, El Pa&iacute;s, and Sky News, and engaged by civil society organizations (EFF, Privacy International). It received the USENIX Security 2026 Distinguished Paper Award, the USENIX Internet Defense Prize 2026, and the CNIL-Inria Privacy Protection Prize 2026.

More details are enclosed in my [CV]({{ "/assets/Aniketh_CV.pdf" | relative_url }}).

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
