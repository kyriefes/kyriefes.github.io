---
layout: page
profile: true
description: Wenhui Ou (Erwin) — Ph.D. Candidate at HKUST Optical Wireless Lab and LPU Architecture Designer Intern at RIVAI, researching AI accelerator architecture, efficient AI inference, and hardware-software co-design.
---
# Wenhui Ou

<p class="profile-kicker">Erwin · 欧文辉 &nbsp; / &nbsp; Ph.D. Candidate, HKUST</p>

<img src="/images/portrait.jpg" class="floatpic" width="256" height="245" alt="Portrait of Wenhui Ou">

<p class="research-statement">Efficient AI systems, from token-level algorithms to dedicated silicon — and onto real hardware.</p>

I am a Ph.D. candidate in the **[Optical Wireless Lab](https://yuegroup.hkust.edu.hk/home)** at **The Hong Kong University of Science and Technology (HKUST)**, advised by **[Prof. C. Patrick Yue](https://yuegroup.hkust.edu.hk/coach-and-assistant-coaches)**. Currently, I am also working as an **LPU Architecture Designer** intern at **[RIVAI (睿思芯科)](https://rivai-ic.com.cn/overview)**.

Prior to HKUST, I received my M.Eng. from **Huazhong University of Science and Technology (HUST)** and B.Eng. from **Central South University (CSU)**, and had the pleasure of working on efficient AI algorithms and hardware–software co-design under the guidance of **[Assoc. Prof. Zheng Wang](https://scholar.google.com/citations?user=j-zijKAAAAAJ&hl=en)** (School of Integrated Circuits, Nanjing University).

I care deeply about turning algorithmic insights into practical, synthesizable hardware and real FPGA prototypes. My recent open-source work **[MergeASR](https://github.com/kyriefes/MergeASR)** accelerates **OpenAI Whisper** with cache-based token merging, shipping a PyTorch offline runner, standalone SystemVerilog RTL, and an end-to-end Xilinx Alveo U55C FPGA demo.

If you are interested in any aspect of my work, I am always open to research discussions and collaborations. Feel free to reach out to me at — **wouab [at] connect.ust.hk**

<ul class="affiliations" aria-label="Academic and industry affiliations">
  <li>
    <a class="affiliation-logo" href="https://yuegroup.hkust.edu.hk/home" aria-label="HKUST Optical Wireless Lab"><img src="/images/homepage/hkust.png" width="285" height="96" alt="HKUST logo"></a>
    <strong>HKUST</strong>
    <span>Current · Ph.D. Candidate</span>
  </li>
  <li>
    <a class="affiliation-logo" href="https://rivai-ic.com.cn/overview" aria-label="RIVAI official website"><img src="/images/homepage/rivai.png" width="303" height="124" alt="RiVAI logo"></a>
    <strong>RiVAI (睿思芯科)</strong>
    <span>Current · LPU Architecture Designer</span>
  </li>
  <li>
    <a class="affiliation-logo" href="https://english.hust.edu.cn/" aria-label="HUST official website"><img src="/images/homepage/hust.png" width="1024" height="323" alt="HUST logo"></a>
    <strong>HUST</strong>
    <span>Previous · M.Eng. (2021–2024)</span>
  </li>
</ul>

---

<nav class="section-nav" aria-label="On this page"><a href="#research-interests">Research</a><a href="#news-and-updates">News</a><a href="/publications/">Publications</a><a href="#academic-service">Service</a><a href="#selected-projects">Projects</a></nav>

## Research Interests

Three questions run through my work:

- **How can we eliminate token-level redundancy in real-time speech foundation models?** Hardware–software co-designed token merging for OpenAI Whisper and streaming ASR — [MergeASR](https://github.com/kyriefes/MergeASR) ([arXiv](https://arxiv.org/abs/2611.39333)).
- **What should dedicated silicon look like for emerging AI and 3D rendering workloads?** Fine-grained contribution-aware and reconfigurable accelerators for workloads that general-purpose hardware handles poorly — [FLICKER](https://doi.org/10.23919/DATE69613.2026.11539442) (real-time 3D Gaussian Splatting), [PDR-KAN](https://doi.org/10.1109/ISCAS56072.2025.11043217) (reconfigurable KAN/MLP).
- **How do we design low-latency, plug-and-play co-processors for modern NPUs?** Precision-configurable nonlinear units and low-latency mixed-precision buffering — [COMPACT](https://doi.org/10.23919/DATE56975.2023.10137019), [JCAD'24](https://doi.org/10.3724/SP.J.1089.2024.19959), [ISCAS'24](https://doi.org/10.1109/ISCAS58744.2024.10558641).

---

## News and Updates

A compact research log: ⚙️ **efficient AI / hardware**, 🚀 **open source**, and 🎓 **milestones**.

<div class="news-recent" markdown="1">

- 🚀 **Dec 2026**: **MergeASR** is now publicly released on GitHub alongside our preprint—bringing lightweight cache-based token merging to **OpenAI Whisper** with standalone SystemVerilog RTL (**1.42% user LUTs, 3 DSPs** on Alveo U55C) and **54.0%–72.5%** measured FPGA latency reduction with exact transcript match. [[Preprint](https://arxiv.org/abs/2611.39333)] [[Code & FPGA Demo](https://github.com/kyriefes/MergeASR)]
- 🎓 **2026**: Joined **[RIVAI (睿思芯科)](https://rivai-ic.com.cn/overview)** as an **LPU Architecture Designer** intern.
- ⚙️ **2026**: First-author paper **FLICKER** (fine-grained contribution-aware accelerator for real-time 3D Gaussian Splatting) was published at **DATE 2026**, achieving up to **1.5× speedup** and **2.6× energy efficiency** over prior specialized accelerators. [[Paper](https://doi.org/10.23919/DATE69613.2026.11539442)]
- ⚙️ **2026**: Three co-authored papers—**Endocaver**, **DiffVAGS**, and **Text-Prior-Driven Feature Interaction**—were published at **ICASSP 2026**. [[Endocaver](https://doi.org/10.1109/ICASSP55912.2026.11461918)] [[DiffVAGS](https://doi.org/10.1109/ICASSP55912.2026.11460399)] [[Open-Vocab Detection](https://doi.org/10.1109/ICASSP55912.2026.11460713)]
- ⚙️ **2025**: First-author paper **PDR-KAN** (pipeline-driven reconfigurable KAN/MLP accelerator with FPGA prototype) was published at **ISCAS 2025**. [[Paper](https://doi.org/10.1109/ISCAS56072.2025.11043217)]

</div>

<details class="news-archive">
<summary>Earlier updates · 2025 – 2023</summary>

<div class="news-panel" role="region" aria-label="Earlier news and updates" tabindex="0" markdown="1">

### 2025

- ⚙️ **2025**: Co-authored **RT-Focuser** (real-time lightweight edge image deblurring) was published at **ICTA 2025**. [[Paper](https://doi.org/10.1109/ICTA68203.2025.11329854)]

### 2024

- 🎓 **Sep 2024**: Started my Ph.D. journey in Electronic and Computer Engineering at **HKUST** (Optical Wireless Lab).
- ⚙️ **2024**: First-author journal paper on multi-mode high-precision nonlinear activation co-processors was published in **JCAD 2024**. [[Paper](https://doi.org/10.3724/SP.J.1089.2024.19959)]
- ⚙️ **2024**: Co-authored **MulTAP and FQPipe** (low-latency buffering for mixed-precision NPU accelerators) was published at **ISCAS 2024**. [[Paper](https://doi.org/10.1109/ISCAS58744.2024.10558641)]

### 2023

- ⚙️ **2023**: First-author paper **COMPACT** (precision-adjustable nonlinear activation co-processor) was published at **DATE 2023**. [[Paper](https://doi.org/10.23919/DATE56975.2023.10137019)]

</div>
</details>

---

## Academic Service

### Journal Reviewing

- **IEEE Transactions on Multimedia (TMM)** — Reviewer
- **IEEE Transactions on Circuits and Systems II: Express Briefs (TCAS-II)** — Reviewer

---

## Selected Projects

Hardware–software co-design projects spanning AI accelerator microarchitecture, RTL design, and FPGA prototyping.

<div class="project-grid">
  <section class="project-card" aria-labelledby="project-mergeasr">
    <a class="project-visual" href="/images/homepage/u55c_board.jpg" aria-label="View Xilinx Alveo U55C hardware testbench"><img src="/images/homepage/u55c_board.jpg" width="642" height="437" alt="Xilinx Alveo U55C FPGA testbench running MergeASR at 130 MHz" loading="lazy"></a>
    <p class="project-caption">On-board Xilinx Alveo U55C testbench running MergeASR at 130 MHz</p>
    <p class="project-category">ASR acceleration &amp; HW–SW co-design</p>
    <h3 id="project-mergeasr"><a href="https://github.com/kyriefes/MergeASR">MergeASR</a></h3>
    <p>Cache-based dynamic token merging for OpenAI Whisper, delivering up to 1.50× 28nm speedup (27.9% encoder energy reduction) and 54.0%–72.5% latency reduction on Xilinx Alveo U55C with only 1.42% user LUTs and 3 DSPs.</p>
    <div class="project-links"><a href="https://github.com/kyriefes/MergeASR" aria-label="MergeASR on GitHub">GitHub ↗</a><a class="project-paper" href="https://arxiv.org/abs/2611.39333" aria-label="MergeASR preprint">Preprint ↗</a></div>
  </section>
  <section class="project-card" aria-labelledby="project-flicker">
    <a class="project-visual" href="/images/homepage/flicker.png" aria-label="View FLICKER architecture figure"><img src="/images/homepage/flicker.png" width="794" height="433" alt="FLICKER hardware architecture with contribution-aware test unit and rendering core" loading="lazy"></a>
    <p class="project-caption">Overall hardware architecture of FLICKER (DATE'26)</p>
    <p class="project-category">3D Gaussian Splatting accelerator</p>
    <h3 id="project-flicker"><a href="https://doi.org/10.23919/DATE69613.2026.11539442">FLICKER</a></h3>
    <p>Fine-grained contribution-aware accelerator for real-time edge 3DGS rendering, achieving up to 1.5× speedup, 2.6× energy efficiency, and 14% area reduction vs. prior specialized accelerators in TSMC 28nm.</p>
    <div class="project-links"><a class="project-paper" href="https://doi.org/10.23919/DATE69613.2026.11539442" aria-label="FLICKER DATE 2026 paper">DATE'26 Paper ↗</a></div>
  </section>
  <section class="project-card" aria-labelledby="project-pdrkan">
    <a class="project-visual" href="/images/homepage/pdrkan.png" aria-label="View PDR-KAN architecture figure"><img src="/images/homepage/pdrkan.png" width="730" height="425" alt="PDR-KAN reconfigurable KAN/MLP hardware architecture" loading="lazy"></a>
    <p class="project-caption">Overall hardware architecture of PDR-KAN (ISCAS'25)</p>
    <p class="project-category">Reconfigurable AI accelerator</p>
    <h3 id="project-pdrkan"><a href="https://doi.org/10.1109/ISCAS56072.2025.11043217">PDR-KAN</a></h3>
    <p>Pipeline-driven reconfigurable KAN/MLP accelerator featuring switchable dataflows, pipelined B-spline units, and cross-mode sparsity support, achieving 4.45× KAN speedup and 15.92× energy efficiency on FPGA.</p>
    <div class="project-links"><a class="project-paper" href="https://doi.org/10.1109/ISCAS56072.2025.11043217" aria-label="PDR-KAN ISCAS 2025 paper">ISCAS'25 Paper ↗</a></div>
  </section>
  <section class="project-card" aria-labelledby="project-compact">
    <a class="project-visual" href="/images/homepage/compact.png" aria-label="View COMPACT SoC architecture figure"><img src="/images/homepage/compact.png" width="653" height="415" alt="COMPACT System-on-Chip architecture integrating TPU and nonlinear co-processor" loading="lazy"></a>
    <p class="project-caption">System-on-Chip integration of COMPACT with TPU (DATE'23)</p>
    <p class="project-category">NPU nonlinear co-processor</p>
    <h3 id="project-compact"><a href="https://doi.org/10.23919/DATE56975.2023.10137019">COMPACT</a></h3>
    <p>Multi-mode, precision-adjustable SIMD vector co-processor with shared exp/log kernels for nonlinear activations, reducing absolute error by 26% and cutting latency by 30%–46% on FPGA.</p>
    <div class="project-links"><a class="project-paper" href="https://doi.org/10.23919/DATE56975.2023.10137019" aria-label="COMPACT DATE 2023 paper">DATE'23 Paper ↗</a></div>
  </section>
</div>

---

<p class="personal-note"><em>“Live a full life.”</em></p>
