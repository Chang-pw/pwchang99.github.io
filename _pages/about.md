---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

# Welcome! 

I am currently a graduate student at the [School of Data Science](https://sds.fudan.edu.cn/), [Fudan University](https://www.fudan.edu.cn/en/), and a member of the [Knowledge Works Research Lab](https://kw.fudan.edu.cn/).


My research interests primarily focus on large language models (LLM), including but not limited to reinforcement learning, data selection, post-training and agent-based systems. I have contributed to several research papers in these areas. **I hope to continue exploring research with curiosity, dedication, and an open mind.**

Besides research, I live with eight cats at home. Two of them are my own cats: Pidan, a Siamese cat, and Christmas, a Chinese Li Hua cat. I will also share occasional updates and news about my cats here.

<p align="center">
  <img src="{{ '/images/cats.png' | relative_url }}" alt="Eight cats at home" style="max-width: 100%; height: auto;">
</p>

<!-- You can find my CV here: [Ming Zhan's Curriculum Vitae](../assets/CV_Ming.pdf). If you are interested in my work, please feel free to drop me an [email](mailto:zhanming1208@gmail.com). -->

<!--I have published more than 100 papers at the top international AI conferences with total <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'>google scholar citations <strong><span id='total_cit'>260000+</span></strong></a> (You can also use google scholar badge <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>).-->

<!--插入图片语法为：![Alt](../images/tiktok.png width=200 height=100)-->

# 🔥 News
- *2026.12*: &nbsp; Our paper entitled **"Output Language Selection in Multilingual Prompts: A Triad Benchmark"** was accepted to **AAAI 2027**.
- *2026.09*: &nbsp; Our paper entitled **"SALT: When More Rollouts Don't Help in Group-Based Policy Optimization and How to Make Them Matter"** was accepted to **NIPS 2026**.
- *2026.07*: &nbsp; Our paper entitled **"PIQUE: Planning and Invoking Questions via Unified Exploration"** was accepted to **ACM MM 2026**.
- *2026.04*: &nbsp; Our paper entitled **"What Makes an Ideal Quote? Recommending “Unexpected yet Rational” Quotations via Novelty"** was accepted to **ACL 2026 Oral**.
- *2026.04*: &nbsp; Our paper entitled **"Instructions are All You Need: Self-supervised Reinforcement Learning for Instruction Following"** was accepted to **ACL 2026**.
- *2026.04*: &nbsp; Our paper entitled **"ChemAmp: Amplified Chemistry Tools via Composable Agents"** was accepted to **ACL 2026 Findings**.
- *2026.02*: &nbsp; Our paper entitled **"GeoRK2: Geometry-Guided Runge–Kutta Integration for Diffusion Transformer Acceleration"** was accepted to **CVPR 2026 Highlight**.
- *2026.01*: &nbsp; Our paper entitled **"SPICE: Submodular Penalized Information-Conflict Selection for Efficient Large Language Model Training"** was accepted to **ICLR 2026**.
- *2025.08*: &nbsp;🎉🎉 We welcomed **Pidan**, the most mischievous Siamese cat, into our home.
- *2024.12*: &nbsp;🎉🎉 We adopted **Christmas**, the most handsome Chinese Li Hua cat.
- *2024.09*: &nbsp;I started my graduate studies at **Fudan University**.
- *2020.09*: &nbsp;I started my undergraduate studies at **Xiamen University**.
- *2001.09*: &nbsp;I started my journey in **life**.


# 📝 Publications 
- [What Makes an Ideal Quote? Recommending "Unexpected yet Rational" Quotations via Novelty](https://arxiv.org/abs/2602.22220)  
  **Powei Chang**, Jin Xiao, Guanglei Yue, Qianyu He, Yanghua Xiao, Deqing Yang, Jiaqing Liang  
  *ACL 2026 Oral*

- [Instructions are all you need: Self-supervised Reinforcement Learning for Instruction Following](https://arxiv.org/abs/2510.14420)  
  Qingyu Ren<sup>&#42;</sup>, Qianyu He<sup>&#42;</sup>, **Powei Chang**, Jie Zeng, Zeye Sun, Fei Yu, Jiaqing Liang, Yanghua Xiao  
  *ACL 2026*

- [ChemAmp: Amplified Chemistry Tools via Composable Agents](https://arxiv.org/abs/2505.21569)  
  Zhucong Li<sup>&#42;</sup>, **Powei Chang**<sup>&#42;</sup>, Jin Xiao, Zhijian Zhou, Qianyu He, Jiaqing Liang, Fenglei Cao, Xu Yinghui, Yuan Qi  
  *ACL 2026 Findings*

- [GeoRK2: Geometry-Guided Runge-Kutta Integration for Diffusion Transformer Acceleration](https://openaccess.thecvf.com/content/CVPR2026/html/Sun_GeoRK2_Geometry-Guided_Runge-Kutta_Integration_for_Diffusion_Transformer_Acceleration_CVPR_2026_paper.html)  
  Chaoqun Sun<sup>&#42;</sup>, Zongjing Fu<sup>&#42;</sup>, **Powei Chang**, Jinpeng Zhang, Jianxiang Xiang, Yukang Gao, Chenyu Wang  
  *CVPR 2026 Highlight*

- [SPICE: Submodular Penalized Information-Conflict Selection for Efficient Large Language Model Training](https://arxiv.org/abs/2601.23155)  
  **Powei Chang**<sup>&#42;</sup>, Jinpeng Zhang<sup>&#42;</sup>, Bowen Chen, Chenyu Wang, Chenlu Guo, Yixing Zhang, Yukang Gao, JianXiang Xiang, Yue Gao, Chaoqun Sun, Yiyi Chen, Dongying Kong  
  *ICLR 2026*

- [SALT: When More Rollouts Don't Help in Group-Based Policy Optimization and How to Make Them Matter](https://arxiv.org/abs/2606.05800)  
  **Powei Chang**<sup>&#42;</sup>, Jinpeng Zhang<sup>&#42;</sup>, Chaoqun Sun, MiniWell Tsao, Lianrui Li, Jianxiang Xiang, Chenyu Wang, Yukang Gao, Dongying Kong  
  *NIPS 2026*

- [PIQUE: Planning and Invoking Questions via Unified Exploration](https://dl.acm.org/doi/10.1145/3767308.3836076)           
  Lianrui Li, Bowen Chen, Jinpeng Zhang, **Powei Chang**, Chaoqun Sun, MiniWell Tsao, Yue Gao, Yixing Zhang, Ruiwen Kang, Yifeng Ding, Yiyi Chen, Yu Zhao, Dongying Kong       
  *ACM MM 2026*

- [QUILL: Quotation Generation Enhancement of Large Language Models](https://arxiv.org/pdf/2411.03675)  
  Jin Xiao, **Powei Chang**, Qianyu He, Jiaqing Liang, Feng Wei, Jinglei Chen, Zujie Liang, Deqing Yang, Yanghua Xiao  
  *arXiv preprint*

<!-- # 🎖 Honors and Awards
- *2024.06* Beijing Outstanding Graduate (Top 1%)
- *2023.10* China National Scholarship (Top 1%)
- *2021-2023* Outstanding Graduate Student at the School Level (Top 5%)
- *2022.10* Postgraduate First-Class Scholarship (Top 10%) -->

# 📖 Educations
<!-- - *2021.09 - 2024.07*, Master of Engineering in Control Engineering, North China University of Technology, Beijing, China -->
  <!-- - Supervised by [Dr. Jingjing Fan](https://lwss.ncut.edu.cn/TutorServlet?action=queryDs&teacherid=qq2scN_gHl_@_byvOok@JA==) -->
<!-- - *2017.09 - 2021.07*, Bachelor of Engineering in Software Engineering, Zhuhai College of Jilin University, Zhuhai, China -->
  <!-- - Supervised by [Prof. Yanchun Liang](https://ccst.jlu.edu.cn/info/1196/17215.htm) -->
- *2024.09 - 2027.06*, Master of Science in Statistics, School of Data Science, Fudan University, Shanghai, China
  - Supervised by [Prof. Jiaqing Liang](https://kw.fudan.edu.cn/people/liangjiaqing/)
- *2020.09 - 2024.06*, Bachelor of Economics in Public Finance and Taxation, School of Economics, Xiamen University, Xiamen, China
  - Xiamen University is, in my heart, the most beautiful university :)



<!--
# 💬 Invited Talks
- *2021.06*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2021.03*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  \| [\[video\]](https://github.com/)
-->

<!-- # 💻 Internships
- 🎓During My Master's Research Program
<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ByteDance</div><img src='../images/corpo2.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[DouBao - Large Language Model (LLM) Product](https://www.doubao.com/chat/)

**Department · China Content Quality and DataRocks · Mathematical Logic | Sequence · Data Science**
- Advised by Mr. Zhaojian Li
- Jun. 2023 - Jan. 2024
</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Workstation of Mao Ming, Academician, CAS</div><img src='../images/corpo1.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Jiangsu Shengyu Intelligent Equipment Technology Co., Ltd. ](https://baike.baidu.com/item/%E6%99%BA%E8%83%BD%E6%97%A0%E4%BA%BA%E8%A3%85%E5%A4%87%E4%BA%A7%E4%B8%9A%E5%88%9B%E6%96%B0%E4%B8%AD%E5%BF%83/61692750)

**Sequence · Research and Development Engineer**
- Advised by Dr. Jingjing Fan
- Jul. 2022 - May. 2023
</div>
</div> -->

------

<p align="center">
  <i>If you need anything, please contact my cat butlers: @Pidan and @Christmas.</i>
</p>

