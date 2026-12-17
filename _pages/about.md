---
layout: hl
permalink: /
title: "About"
profile: true
redirect_from:
  - /about/
  - /about.html
---

- I am a British Academy Postdoctoral Fellow at the [Faculty of Economics](https://www.econ.cam.ac.uk/) of the University of Cambridge. I am also a researcher at the [Centre for Inclusive Trade Policy](https://citp.ac.uk/) and at the [Department of Economics](https://feb.kuleuven.be/research/economics) of KU Leuven, where I obtained my PhD in Economics.
- I am an international economist who borrows tools from spatial economics, industrial organisation and macroeconomics to study the causes and consequences of market integration.
- My research has been supported by the [Research Foundation Flanders (FWO)](https://www.fwo.be/en/), the [Centre for Inclusive Trade Policy (ESRC)](https://citp.ac.uk/), the [British Academy](https://www.thebritishacademy.ac.uk/) and the [Keynes Fund](https://www.keynesfund.econ.cam.ac.uk/).

## News

<ul class="news">
{% for item in site.data.news %}
  <li><span class="news-date">{{ item.date }}</span><span>{{ item.text }}</span></li>
{% endfor %}
</ul>
