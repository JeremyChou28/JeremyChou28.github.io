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

I’m currently a fifth-year Ph.D. candidate at [DIRC Research Center](https://dirc.sjtu.edu.cn/#/), [Shanghai Jiao Tong University](https://www.sjtu.edu.cn/), where I have the honor to be supervised by [Prof. Xinbing Wang](https://www.cs.sjtu.edu.cn/~wang-xb/) and [Prof. Guanjie Zheng](https://jhc.sjtu.edu.cn/~gjzheng/). I am currently working closely with Postdoctoral researcher [Bin Lu](https://robinlu1209.github.io/).

I received my B.Eng. with honors from Chongxin College at [Shandong University](https://www.sdu.edu.cn) in 2022, supervised by [Prof. Hongchao Zhou](https://faculty.sdu.edu.cn/zhouhongchao/zh_CN/) and [Prof. Hailiang Xiong](https://faculty.sdu.edu.cn/xionghailiang).

My research interests include **Time Series Analysis**, **Spatio-temporal Data Mining** and **AI for GeoScience**.
I’m currently focus on **sparsity problems (irregularity and missingness)** in multivariate time series and urban spatio-temporal data. Building on this, I am dedicated to developing multimodal foundation models capable of tackling complex time series and spatio-temporal data mining tasks in the era of LLMs.
What's more, I am collaborating with [Prof. Kun Zhang](https://sese.sjtu.edu.cn/faculty/view/27) to explore the applications of AI in molecular annotation of Emerging Pollutants.

<!-- I am looking for collaborations and am also open to **interested undergraduate interns**. Please feel free to contact me! -->

<!-- My research interest includes neural machine translation and computer vision.  -->

<!-- I have published more than 100 papers at the top international AI conferences with total <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'>google scholar citations <strong><span id='total_cit'>260000+</span></strong></a> (You can also use google scholar badge <a href='https://scholar.google.com/citations?user=DhtAFkwAAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>). -->

<!-- # 🔥 News

- _2022.02_: &nbsp;🎉🎉 Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.
- _2022.02_: &nbsp;🎉🎉 Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. -->

# 📝 Publications

- <span class='paper-badge'>CIKM 2026</span> **Quality Heterogeneity Matters: Adaptive Harmonization for Multi-Sensor Time Series Forecasting**<br>
  _<u><b>Jianping Zhou</b></u>, Bin Lu, Haoyang Yue, Yimian Hu, Gu Tang, Ze Zhao, Zijun Di, Xinbing Wang_<br>
  _ACM International Conference on Information and Knowledge Management_, 2026 (CCF-B)<br>
  <span class='paper-asset'><a href="https://dl.acm.org/doi/10.1145/3799682.3840935">Page</a></span> <span class='paper-asset'><a href="https://dl.acm.org/doi/epdf/10.1145/3799682.3840935">PDF</a></span>

- <span class='paper-badge'>KDD 2026</span> **OceanVerse: Evaluable 4D Ocean Element Reconstruction Dataset under Realistic Sparsity**<br>
  _Bin Lu, Jingjing Shen, Ze Zhao, <u><b>Jianping Zhou</b></u>, Haonan Qi, Luyu Han, Xiaoying Gan, Meng Jin, Lei Zhou, Luoyi Fu, Xinbing Wang, Chenghu Zhou_<br>
  _ACM SIGKDD International Conference on Knowledge Discovery and Data Mining_, 2026 (CCF-A)<br>
  <span class='paper-asset'><a href="https://dl.acm.org/doi/10.1145/3770855.3817534">Page</a></span> <span class='paper-asset'><a href="https://dl.acm.org/doi/epdf/10.1145/3770855.3817534">PDF</a></span>
  <span class='paper-asset'><a href="https://github.com/jingwei-sjtu/OceanVerse">Code</a></span>

- <span class='paper-badge'>TKDE 2026</span> **TRACK: Temporal Decoupled Kriging for Inductive Spatio-temporal Graph**<br>
  _<u><b>Jianping Zhou</b></u>, Weida Wang, Bin Lu, Guanjie Zheng, Lei Bai, Xinbing Wang, Chenghu Zhou_<br>
  _IEEE Transactions on Knowledge and Data Engineering_, 2026 (CCF-A)<br>
  <span class='paper-asset'><a href="https://ieeexplore.ieee.org/document/11434965/">Page</a></span> <span class='paper-asset'><a href="https://github.com/JeremyChou28/TRACK">Code</a></span>

- <span class='paper-badge'>WWW 2026</span> **TargetMR: Learning Modality Target for Multimodal Recommendation**<br>
  _Gu Tang, Jinghe Wang, Bo Jiang, Ze Zhao, <u><b>Jianping Zhou</b></u>, Xiaoying Gan, Luoyi Fu, Xinbing Wang, Chenghu Zhou_<br>
  _The ACM Web Conference_, 2026 (CCF-A)<br>
  <span class='paper-asset'><a href="https://dl.acm.org/doi/abs/10.1145/3774904.3792466">Page</a></span> <span class='paper-asset'><a href="https://dl.acm.org/doi/pdf/10.1145/3774904.3792466">PDF</a></span> <span class='paper-asset'><a href="https://github.com/gutang-97/TargetMR/">Code</a></span>

- <span class='paper-badge'>DASFAA 2026</span> **HEADS: Temporal Observation Density Boosts Irregular Multivariate Time Series Forecasting**<br>
  _Yimian Hu, <u><b>Jianping Zhou</b></u>, Bin Lu, Guanjie Zheng, Luoyi Fu, Xinbing Wang, Chenghu Zhou_<br>
  _The 31st International Conference on Database Systems for Advanced Applications_, 2026 (CCF-B)<br>
  <span class='paper-asset'><a href="https://link.springer.com/chapter/10.1007/978-981-92-0372-7_14">Page</a></span> <span class='paper-asset'><a href="https://github.com/MatthewHu0723/HEADS">Code</a></span>

- <span class='paper-badge'>TKDD 2025</span> **MagiNet: Mask-Aware Graph Imputation Network for Incomplete Traffic Data**<br>
  _<u><b>Jianping Zhou</b></u>, Bin Lu, Zhanyu Liu, Siyu Pan, Xuejun Feng, Hua Wei,
  Guanjie Zheng, Xinbing Wang, Chenghu Zhou_<br>
  _ACM Transactions on Knowledge Discovery from Data_, 2025 (CCF-B)<br>
  <span class='paper-asset'><a href="https://dl.acm.org/doi/10.1145/3743141">Page</a></span> <span class='paper-asset'><a href="https://dl.acm.org/doi/epdf/10.1145/3743141">PDF</a></span> <span class='paper-asset'><a href="https://github.com/JeremyChou28/MagiNet">Code</a></span>

- <span class='paper-badge'>CIKM 2024</span> **MTSCI: A Conditional Diffusion Model for Multivariate Time Series Consistent Imputation**<br>
  _<u><b>Jianping Zhou</b></u>, Junhao Li, Guanjie Zheng, Xinbing Wang, Chenghu Zhou_<br>
  _ACM International Conference on Information and Knowledge Management_, 2024 (CCF-B)<br>
  <span class='paper-asset'><a href="https://dl.acm.org/doi/10.1145/3627673.3679532">Page</a></span> <span class='paper-asset'><a href="https://dl.acm.org/doi/epdf/10.1145/3627673.3679532">PDF</a></span> <span class='paper-asset'><a href="https://github.com/JeremyChou28/MTSCI">Code</a></span>

- <span class='paper-badge'>SData 2024</span> **Sm-Nd Isotope Data Compilation from Geoscientific Literature Using an Automated Tabular Extraction Method**<br>
  _Zhixin Guo, Tao Wang, Chaoyang Wang, <u><b>Jianping Zhou</b></u>, Guanjie Zheng, Xinbing Wang, Chenghu Zhou_<br>
  _Scientific data_, 2024 (Nature 子刊)<br>
  <span class='paper-asset'><a href="https://www.nature.com/articles/s41597-024-04229-5">Page</a></span> <span class='paper-asset'><a href="https://arxiv.org/pdf/2403.18306">PDF</a></span> <span class='paper-asset'><a href="https://github.com/sjtugzx/tabularDataCollection">Code</a></span>

- <span class='paper-badge'>ICASSP 2024</span> **Towards Controlled Table-to-Text Generation with Scientific Reasoning**<br>
  _Zhixin Guo, <u><b>Jianping Zhou</b></u>, Jiexing Qi, Mingxuan Yan, Ziwei He, Guanjie Zheng, Zhouhan Lin, Xinbing Wang, Chenghu Zhou_<br>
  _IEEE International Conference on Acoustics, Speech and Signal Processing_, 2024 (CCF-B)<br>
  <span class='paper-asset'><a href="https://ieeexplore.ieee.org/document/10446479/">Page</a></span> <span class='paper-asset'><a href="https://github.com/sjtugzx/CTRLSciTab">Code</a></span>

- <span class='paper-badge'>ICPR 2024</span> **SWave: Improving Vocoder Efficiency by Straightening the Waveform Generation Path**<br>
  _Pan Liu, <u><b>Jianping Zhou</b></u>, Xiaohua Tian, Zhouhan Lin_<br>
  _IEEE International Conference on Pattern Recognition_, 2024 (交大 A 类)<br>
  <span class='paper-asset'><a href="https://swave-demo.github.io/">Page</a></span> <span class='paper-asset'><a href="https://link.springer.com/chapter/10.1007/978-3-031-78172-8_26">PDF</a></span> <span class='paper-asset'><a href="https://github.com/swave-demo/swave">Code</a></span>

- <span class='paper-badge'>TASLP 2024</span> **Adapting Knowledge for Few-shot Table-to-Text Generation**<br>
  _Zhixin Guo, Minyxuan Yan, Jiexing Qi, <u><b>Jianping Zhou</b></u>, Ziwei He, Guanjie Zheng, Xinbing Wang, Chenghu Zhou_<br>
  _IEEE/ACM Transactions on Audio, Speech and Language Processing_, 2024 (CCF-B)<br>
  <span class='paper-asset'><a href="https://ieeexplore.ieee.org/document/10602781">Page</a></span> <span class='paper-asset'><a href="https://github.com/sjtugzx/akg">Code</a></span>

- <span class='paper-prebadge'>arXiv 2024</span> **GeoViz: A Multi-View Visualization Platform for Spatio-temporal Knowledge Graph**<br>
  _<u><b>Jianping Zhou</b></u>, Junhao Li, Guanjie Zheng, Yunqiang Zhu, Xinbing Wang, Chenghu Zhou_<br>
  _arXiv (preprint)_, 2024<br>
  <span class='paper-asset'><a href="https://arxiv.org/abs/2405.03697">Page</a></span> <span class='paper-asset'><a href="https://arxiv.org/pdf/2405.03697">PDF</a></span> <span class='paper-asset'><a href="https://github.com/JeremyChou28/GeoViz">Code</a></span> <span class='paper-asset'><a href="https://www.youtube.com/watch?v=o31xlMEmcl4">Video</a></span>

- <span class='paper-prebadge'>arXiv 2024</span> **AceMap: Knowledge Discovery through Academic Graph**<br>
  _Xinbing Wang, <u><b>Jianping Zhou</b></u>, et al._<br> _arXiv (preprint)_, 2024<br>
  <span class='paper-asset'><a href="https://www.acemap.info/">Page</a></span> <span class='paper-asset'><a href="https://arxiv.org/pdf/2403.02576">PDF</a></span> <span class='paper-asset'><a href="https://github.com/Acemap">Code</a></span>

# 🚀 Projects

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">beta</div><img src='images/geoknowledgefusion.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Knowledge Fusion: An Advanced Platform for Efficient Multimodal Data Integration from Geoscience Literature](https://knowledgefusion.acemap.info/#/index)

- DDE Knowledge Fusion is a one-stop multimodal knowledge fusion system for geoscientific literature, supporting the table extraction and table fusion from geoscience literature, as well as the extraction of knowledge tuples from text to construct knowledge graphs. We have completed the fusion of global Sm-Nd isotope tabular data and the construction of a global knowledge graph of debris flow. This project is supported by [Deep-time Digital Earth (DDE) International Big Science Program](https://deep-time.org/).

- <span class='paper-badge'>Remote Sensing 2024</span> **GeoKnowledgeFusion: A Platform for Multimodal Data Compilation from Geoscience Literature** (SCI Q2)<br>
  <span class='paper-asset'><a href="https://www.mdpi.com/2072-4292/16/9/1484">Page</a></span> <span class='paper-asset'><a href="https://www.mdpi.com/2072-4292/16/9/1484/pdf">PDF</a></span> <span class='paper-asset'><a href="https://github.com/sjtugzx/GeoKnowledgeFusion">Code</a></span>

- <span class='paper-badge'>EGU 2024</span> **Accelerating Geoscience Research: An Advanced Platform for Efficient Multimodal Data Integration from Geoscience Literature** (清华 A 类)<br>
  <span class='paper-asset'><a href="https://meetingorganizer.copernicus.org/EGU24/EGU24-13715.html">Page</a></span> <span class='paper-asset'><a href="https://jeremychou28.github.io/files/EGU2024-poster.pdf">Poster</a></span>

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">beta</div><img src='images/cgran.jpg' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Molecular Annotation for Emerging Pollutants](https://cgran.acemap.info/#/)

- C-GRAN (Community-Guided Recursive Annotation Network) is an open, network-based framework for the systematic discovery and annotation of emerging structural analogs in complex environmental samples. Designed for non-target screening (NTS) using tandem mass spectrometry (MS/MS), C-GRAN integrates molecular networking with sample-wise co-occurrence analysis to uncover structurally or functionally related compounds beyond spectral similarity constraints. Starting from high-confidence seed annotations, candidate compounds are expanded through a recursive database search strategy, incorporating exact-mass-based matching. Each candidate is ranked based on structural similarity to known analogs, fragment match quality, and occurrence correlation. By iteratively propagating annotations across molecular networks, C-GRAN enables high-coverage identification of structurally diverse compounds—especially those missed by traditional spectral-based tools.

</div>
</div>

<!-- <div class='paper-box'><div class='paper-box-image'><div><div class="badge">beta</div><img src='images/geoviz.png' alt="sym" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Geoviz: Spatio-temporal knowledge graph visualizations platform](https://mdkg.acemap.cn/#/index)

- GeoViz is a one-stop Spatio-temporal knowledge graph (STKG) visualization platform. We developed three customized visualization views for STKG: **knowledge tree**, **knowledge network** and **knowledge map**. This project is supported by the [National key research and development plan](http://www.igsnrr.cas.cn/news/zhxw/202303/t20230303_6688038.html) and [Deep-time Digital Earth (DDE) International Big Science Program](https://deep-time.org/).

</div>
</div> -->

<!-- **Kaiming He**, Xiangyu Zhang, Shaoqing Ren, Jian Sun -->

<!-- [**Project**](https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DhtAFkwAAAAJ&citation_for_view=DhtAFkwAAAAJ:ALROH1vI_8AC) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong> -->

# 💻 Internships

- _2024.02 - 2025.08_, AI for Science Intern, Shanghai AI Laboratory, supervised by [Lei Bai](http://leibai.site/) research scientist.
- _2021.09 - 2021.12_, MindSpore Excellent Developer, [Huawei MindSpore](https://www.mindspore.cn/), China. [\[Certificate\]](https://www.mindspore.cn/community/developer)
- _2020.06 - 2020.09_, Hardware Engineer Intern, [Xilinx](https://xupsh.github.io/camp/), China.

# 📖 Teaching

- Teaching Assistant, Communication Theory (EST3306), Shanghai Jiao Tong University. (Fall 2023, Fall 2024)

# 📑 Academic Services

- Conference Reviewer: ICML'27, AAAI'27, ACMMM'26, KDD'26, ICLR'26, ICLR'25, IJCAI'25, KDD'25
- Journal Reviewer: TKDD'26, TITS'25, TKDE'25, TITS'25, TKDD'24

# 🎖 Honors and Awards

<!-- - _2020.12_, _2021.12_ National Scholarship in China (top 1%)
- _2021.12_ President's Award of Shandong University (top 1%) [\[news\]](https://mp.weixin.qq.com/s/kg9RxqXPaxizK5F9qemySg)
- _2021.12_ Outstanding Student of Shandong Province (top 1%)
- _2020.12_ Outstanding Student Leader of Shandong Province (top 1%)
- _2019.10_ First Prize of the 11th College Student Mathematics Competition
- _2020.12_ First Prize of the 14th International Contest of innovAtionN [\[news\]](https://www.view.sdu.edu.cn/info/1003/144886.htm) -->

- Academic Scholarship for Doctoral Students at Shanghai Jiao Tong University, Five Consecutive Years (_2022, 2023, 2024, 2025, 2026_)
- Honorary Bachelor's Degree, Shandong University, _2022_
- Outstanding Student of Universities in Shandong Province, Department of Education of Shandong Province, _2022_
- Outstanding Student Leader of Universities in Shandong Province, Department of Education of Shandong Province, _2021_
- Shandong University President's Scholarship (35 winners university-wide), Shandong University[\[news\]](https://mp.weixin.qq.com/s/kg9RxqXPaxizK5F9qemySg), _2021_
- National Scholarship for Undergraduate Students, Ministry of Education of the PRC, Two Consecutive Years (_2020, 2021_)
- Top 10 Class Monitors of Shandong University (10 winners university-wide), Shandong University, _2020_
- First-Class Academic Scholarship, Shandong University, Three Consecutive Years (_2019, 2020, 2021_)
- Merit Student (Sanhao Student) of Shandong University, Three Consecutive Years (_2019, 2020, 2021_)
- Outstanding Communist Youth League Member, Shandong University, Three Consecutive Years (_2019, 2020, 2021_)
- The 14th iCAN International Contest of Innovation and Entrepreneurship, National First Prize, Innovation and Entrepreneurship Education Steering Committee of the Ministry of Education[\[news\]](https://www.view.sdu.edu.cn/info/1003/144886.htm), _2020_
- The 11th Chinese Mathematics Competitions (CMC), National First Prize, Chinese Mathematical Society, _2019_

# 📫 Contact

Location: Room 441, Building 1, No. 800 Dongchuan Road, Minhang District, Shanghai, China, 200240

Email: jianpingzhou0927@gmail.com

<div class="visitor-stats" data-pageview-offset="4000" data-visitor-offset="1010">
  <script defer src="https://cdn.busuanzi.cc/busuanzi/3.6.9/busuanzi.min.js"></script>

  <div class="visitor-stats__numbers" aria-label="Website visit counters">
    <span>Total visits: <strong id="visitor_stats_pv">Loading...</strong></span>
    <span>Total visitors: <strong id="visitor_stats_uv">Loading...</strong></span>
  </div>
  <span class="visitor-stats__raw" id="busuanzi_site_pv" aria-hidden="true"></span>
  <span class="visitor-stats__raw" id="busuanzi_site_uv" aria-hidden="true"></span>

  <div class="visitor-stats__map" aria-label="Visitor location map">
    <script id="_waujp8">var _wau = _wau || []; _wau.push(["map", "jz28site26", "jp8", "500", "250", "dashmap", "cross-pink"]);</script>
    <script async src="https://waust.at/m.js"></script>
  </div>

  <script>
    (function () {
      var container = document.querySelector(".visitor-stats");
      if (!container) return;

      var counters = [
        {
          rawId: "busuanzi_site_pv",
          outputId: "visitor_stats_pv",
          offset: Number(container.getAttribute("data-pageview-offset")) || 0
        },
        {
          rawId: "busuanzi_site_uv",
          outputId: "visitor_stats_uv",
          offset: Number(container.getAttribute("data-visitor-offset")) || 0
        }
      ];

      function parseCount(text) {
        var digits = String(text || "").replace(/[^\d]/g, "");
        return digits ? Number(digits) : null;
      }

      function renderCount(value) {
        return value.toLocaleString("en-US");
      }

      function updateCounters() {
        counters.forEach(function (counter) {
          var raw = document.getElementById(counter.rawId);
          var output = document.getElementById(counter.outputId);
          if (!raw || !output) return;

          var rawValue = parseCount(raw.textContent);
          if (rawValue === null) return;

          output.textContent = renderCount(rawValue + counter.offset);
        });
      }

      var observer = new MutationObserver(updateCounters);
      counters.forEach(function (counter) {
        var raw = document.getElementById(counter.rawId);
        if (raw) observer.observe(raw, { childList: true, characterData: true, subtree: true });
      });

      updateCounters();
      window.addEventListener("load", updateCounters);
    })();
  </script>
</div>
