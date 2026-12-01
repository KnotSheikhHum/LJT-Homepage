---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

<style>.author__avatar { display: none; }</style>

Education
======
* Ph.D. in Computer Science (2024-Present), Hong Kong University of Science and Technology; HKUST NLP Group. PhD supervisor: Professor Junxian He.
* B.Eng. (2020-2024), Shanghai Jiao Tong University; graduated in June 2024. Professor Junxian He previously advised me during undergraduate studies at SJTU.
* Zhiyuan Honor Scholarship, Shanghai Jiao Tong University.

Research Experience
======
* February 2025 - Present: Research Intern, MINIMAX.
* June 2024 - September 2024: Research Intern, Tencent WXG. Advisor: Zifei Shan.
* June 2023 - December 2023: Research Intern, Shanghai AI Lab. Advisor: Prof. Yu Cheng.

Skills
======
* Natural language processing
* Machine learning
* LLM reasoning and reinforcement learning
* Hallucination in vision-language models (VLM)
* LLM truthfulness and interpretability

Publications
======

{% assign sorted_publications = site.publications | sort: "order" %}
{% for post in sorted_publications %}
  {% include archive-single.html %}
{% endfor %}

Contact
======
* Email: [jliugi@connect.ust.hk](mailto:jliugi@connect.ust.hk)
* GitHub: [Vicent0205](https://github.com/Vicent0205)
* Google Scholar: [profile](https://scholar.google.com/citations?hl=en&user=tbK9jl4AAAAJ&view_op=list_works&sortby=pubdate)
* X (Twitter): [@junteng88716710](https://x.com/junteng88716710)
