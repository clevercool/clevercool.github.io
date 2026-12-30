---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<style>
.comment{
    background: white;
    color: #BD2A2E;
    font-size: 12px;
    padding: 1px 5px 1px 5px;
    border-radius: 0px;
    float: left;
    font-weight: bold;
}
.contact-box{
    background: #FFF6F6;
    border: 1px solid #BD2A2E;
    border-left: 5px solid #BD2A2E;
    border-radius: 4px;
    padding: 10px 14px;
    margin: 0 0 1.2em 0;
    font-size: 15px;
    line-height: 1.6;
}
.contact-box a{
    font-weight: bold;
    word-break: break-word;
}
.job-market-box{
    background: #EEF4FB;
    border: 1px solid #1F5FBF;
    border-left: 5px solid #012169;
    border-radius: 6px;
    padding: 12px 16px;
    margin: 1.2em 0 1.4em 0;
    line-height: 1.7;
}
.job-market-tag{
    display: inline-block;
    background: #012169;
    color: #fff;
    font-size: 0.8em;
    font-weight: 700;
    letter-spacing: 0.03em;
    padding: 1px 9px;
    border-radius: 4px;
    margin-right: 0.5em;
}
/* Publication list: number | venue tag | text, all aligned */
.pub{
    position: relative;
    padding-left: 12.6em;
}
.pub-no{
    position: absolute;
    left: 0;
    width: 2.3em;
    text-align: right;
    font-weight: 700;
}
.pub-tag{
    position: absolute;
    left: 2.8em;
    top: 0.25em;
    width: 9.2em;
    box-sizing: border-box;
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: #EEF4FB;
    border-left: 4px solid #012169;
    padding: 0 0.55em 0 0.5em;
    line-height: 1.6;
    white-space: nowrap;
}
.pub-tag b, .pub-tag span{
    font-size: 0.8em;
}
.pub-tag b{ color: #012169; }
.pub-tag span{ color: #1F5FBF; font-variant-numeric: tabular-nums; }
@media (max-width: 767px){
    .pub{ padding-left: 0; padding-top: 2em; }
    .pub-no{ top: 0; width: auto; }
}
</style>

<span class='anchor' id='about-me'></span>

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<!-- 
<div class="contact-box">
📮 <b>Contact:</b> <a href="mailto:congguo.ai@gmail.com">congguo.ai@gmail.com</a> — please use this address for all correspondence. My previous institutional email is no longer in use.
</div> -->

I am a Visiting Research Scientist in the [AI and Systems Co-Design](https://aisystemcodesign.github.io/) group at **Meta** (Menlo Park, CA). Previously, I was a Postdoctoral Associate in the Department of Electrical and Computer Engineering at Duke University, working with [Prof. Yiran Chen](https://ece.duke.edu/people/yiran-chen/) and [Prof. Hai (Helen) Li](https://ece.duke.edu/people/hai-helen-li/). I received my Ph.D. in Computer Science from Shanghai Jiao Tong University in 2023, supervised by [Prof. Jingwen Leng](https://www.cs.sjtu.edu.cn/~leng-jw/).

I have authored 46 peer-reviewed publications, 24 as first or corresponding author, including 21 papers at HPCA, ISCA, ASPLOS, and MICRO (14 as first or corresponding author). My work has received Best Paper nominations at HPCA 2026 and ASPLOS 2026, and an IEEE Micro Top Picks Honorable Mention for 2022.
An up-to-date publication and citation record is available on my [Google Scholar](https://scholar.google.com/citations?user=r3IEwrgAAAAJ) <a href='https://scholar.google.com/citations?user=r3IEwrgAAAAJ'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=citations"></a>.

{% comment %} Job-market callout, hidden 2026-12-29; remove the comment tags to show it again.
<div class="job-market-box">
<span class="job-market-tag">🎓 On the Job Market</span>
I am on the <b>2026–2027 academic job market</b>, seeking tenure-track faculty positions in <b>computer architecture, AI systems, and hardware–software co-design</b>.
</div>
{% endcomment %}

# 🔬 My Research

My research advances **hardware–software co-design for efficient AI systems**, addressing two gaps between AI models and hardware: the **<span style="color:#C77C12;">scaling gap</span>**, as models outgrow hardware's compute and memory, and the **<span style="color:#1F5FBF;">structural gap</span>**, as token-by-token decoding underuses massively parallel hardware.

<div style="margin:0.8em 0 1em;">
{% include research_overview.svg %}
</div>
<p style="font-size:0.78em;line-height:1.5;color:#475569;margin:-0.4em 0 1em;"><b>Growth per 2 years</b> (compound average): LLM parameters, BERT-Large (340M, 2018) to Kimi K2 (1T, 2025); compute and memory, NVIDIA V100 (2017) to B300 (2025), per-GPU peak compute and HBM capacity.<br><b>&lt;1% compute utilization</b> (small batch sizes): autoregressive decoding, where each step streams the full model and KV cache through memory (<a href="https://arxiv.org/abs/2306.06000">Jin et al., NeurIPS 2023</a>).</p>

<p><b><span style="display:inline-block;width:1.25em;height:1.25em;line-height:1.25em;vertical-align:0.1em;border-radius:50%;background:#C77C12;color:#fff;font-size:0.68em;font-weight:700;text-align:center;margin-right:0.3em;">1</span><span style="color:#C77C12;">Compression-aware architecture</span> — addressing the <span style="color:#C77C12;">scaling gap</span>.</b></p>
<ul>
<li><b>Sparsity:</b> Exploit sparsity to reduce computation and data movement.
<details style="margin:0.3em 0 0.6em;">
<summary style="cursor:pointer;font-weight:700;color:#012169;font-size:0.92em;margin:0.2em 0;">Sparsity Timeline</summary>
{% include research_sparsity.svg %}
</details>
</li>
<li><b>Quantization:</b> Match low-bit representations to efficient arithmetic and lookup-based execution.
<details style="margin:0.3em 0 0.6em;">
<summary style="cursor:pointer;font-weight:700;color:#012169;font-size:0.92em;margin:0.2em 0;">Quantization Generations</summary>
{% include research_quant.svg %}
</details>
</li>
</ul>

<p><b><span style="display:inline-block;width:1.25em;height:1.25em;line-height:1.25em;vertical-align:0.1em;border-radius:50%;background:#1F5FBF;color:#fff;font-size:0.68em;font-weight:700;text-align:center;margin-right:0.3em;">2</span><span style="color:#1F5FBF;">Co-design for memory-bound LLM decoding</span> — addressing the <span style="color:#1F5FBF;">structural gap</span>.</b></p>
<ul>
<li><b>Top-down:</b> Expand useful parallelism through serving systems, compilers, kernels, and parallel decoding.</li>
<li><b>Bottom-up:</b> Design hardware around the workload's compute and memory demands, toward unified prefill–decode architectures for agentic serving.
<details style="margin:0.3em 0 0.6em;">
<summary style="cursor:pointer;font-weight:700;color:#012169;font-size:0.92em;margin:0.2em 0;">Co-Design for Memory-Bound LLM Decoding and Agentic Serving</summary>
{% include research_util.svg %}
</details>
</li>
</ul>

# 🔥 News
- *2026.12*: &nbsp;🎉 *Proteus* (saturation-aware elastic decoding for diffusion LLM serving) was accepted to **ASPLOS 2027**.
- *2026.11*: &nbsp;🎤 Gave an invited talk, "New Architectural Opportunities for LLM Quantization," at the **ICCAD 2026** Workshop on Memory-Centric Computing for LLM Inference, San Jose, CA. [[Slides]](/files/CongGuo_New_Architectural_Opportunities_for_LLM_Quantization.pdf)
- *2026.11*: &nbsp;🏆 With 8 HPCA papers, I will be inducted into the **HPCA Hall of Fame** at **HPCA 2027**.
- *2026.11*: &nbsp;🎉🎉🎉 Three papers were accepted to **HPCA 2027**: *Duet* (harmonizing compute and memory demands for LLM decoding), *DyCache* (adaptive context-state cache for dynamic sparse LLM inference), and *Emulating Tensor-Core Numerics for Reproducible Low-Bit LLM Inference*.
- *2026.08*: &nbsp;🎉 Joined [**Meta**](https://aisystemcodesign.github.io/) as a Visiting Research Scientist (Menlo Park, CA)!
- *2026.07*: &nbsp;🎉 *Vortex* (bridging extreme compression and efficient LLM inference) was accepted to **ASPLOS 2027**.
- *2026.07*: &nbsp;🏛️ Serving as **Publicity Co-Chair** for [HPCA 2027](https://conf.researchr.org/committee/hpca-2027/hpca-2027-organizing-committee).
- *2026.07*: &nbsp;🎉 *Gossamer* (constant-budget KV cache compression for reasoning LLMs) was accepted to **MICRO 2026**.
- *2026.03*: &nbsp;🎉 *EVA* (vector quantization architecture for LLM decoding) was accepted to **ISCA 2026**.

<details markdown="1">
<summary style="cursor:pointer;font-weight:700;color:#012169;margin:0.4em 0;">Earlier News</summary>

- *2026.03*: &nbsp;🔥 Our ASPLOS 2026 paper (*M2XFP*) was **nominated** for Best Paper.
- *2026.02*: &nbsp;🎉🎉 Two papers were accepted to **DAC 2026**: *FlashFPS* and *eLLM*.
- *2026.01*: &nbsp;🎉 *DPad* (efficient diffusion language models with suffix dropout) was accepted to **ICLR 2026**.
- *2026.01*: &nbsp;🔥 Our HPCA 2026 paper (*Focus*) was **nominated** for Best Paper (one of four nominees, 4/119 accepted).
- *2025.11*: &nbsp;🎉🎉 Two papers were accepted to **HPCA 2026**: *Focus* (streaming concentration for vision-language models) and *FractalCloud* (large-scale point cloud processing).
- *2025.10*: &nbsp;🎉 Nominated for the **2025 Outstanding Postdoc Award at Duke University**.
- *2025.09*: &nbsp;🎉 *Platinum* (LUT-based accelerator for low-bit matrix multiplication) was accepted to **ASP-DAC 2026**.
- *2025.03*: &nbsp;🎉🎉🎉 Three papers were accepted to **ISCA 2025**: *Transitive Array*, *Phi*, and *Ecco*.
- *2024.11*: &nbsp;🎉🎉🎉 Three papers were accepted to **HPCA 2025**: *Prosperity*, *VQ-LLM*, and *MANT*.
- *2024.03*: &nbsp;🎉 I received the [**2023 Shanghai Jiao Tong University Outstanding Doctoral Dissertation Award**](https://www.gs.sjtu.edu.cn/yxbslw?year_id=187#anchor)  
  (15 recipients university-wide, <1% per year; 2023年度上海交通大学优秀博士学位论文，全校共15人).
- *2023.11*: &nbsp;🎉🎉 Two papers were accepted to **ASPLOS 2024**: *GMLake* and *JUNO*.

</details>

# 💻 Experience

- *2026.08 - Now*, Visiting Research Scientist, AI and Systems Co-Design, [Meta](https://aisystemcodesign.github.io/), Menlo Park, CA.
- *2023.12 - 2026.08*, Postdoctoral Associate, Department of Electrical and Computer Engineering, Duke University, Durham, NC.
- *2023.04 - 2023.09*, Research Intern, Ant Group, Beijing.
- *2021.06 - 2023.12*, Research Intern, Shanghai Qi Zhi Institute, Shanghai.
- *2020.06 - 2021.05*, Research Intern, Microsoft Research Asia, Beijing.
- *2019.05 - 2019.12*, Research Intern, NVIDIA, Shanghai.
  
<!-- - Project 1: Design a Dual-side Sparse Tensor Core to support dual-side sparse matrix multiplication. Published in ISCA 2021.
- Project 2: Design a low-precision cache compression approach for accelerating DNN training and inference. Published in
ICCD 2022.
- Project 3: Design a new adaptive numerical data type for low-bit DNN quantization. Published in Micro 2022.
- Project 4: Design an on-the-fly data-free quantization method to significantly improve the model accuracy and accelerate the quantization processing. Published in ICLR 2022. -->
  
  
<!-- - Intern: NVIDIA (Shanghai) May 2019 - Dec. 2019
  - Design a structured sparse pruning method according to the characteristics of the neural network;
  - Efficiently implements the structured pruning method on the GPU Tensor Core to accelerate the inference stage of the neural network. Published in SC 2020. -->
  
  
# 📝 Publications 



## First-Author and Corresponding-Author Publications
<small>*: Corresponding Author; =: Equal Contribution</small>


<span class="pub-no">[1]</span> <span class="pub-tag"><b>HPCA</b> <span>2027</span></span> **Cong Guo**=\*, Xuanzeng Song=, Bowen Duan, Haoxuan Shan, Chiyue Wei, Yuzhe Fu, Adnan Aziz, Hai Li, Yiran Chen; Duet: Harmonizing Compute and Memory Demands for LLM Decoding. In IEEE International Symposium on High-Performance Computer Architecture (HPCA), 2027.
{: .pub}

<span class="pub-no">[2]</span> <span class="pub-tag"><b>ASPLOS</b> <span>2027</span></span> Haoxuan Shan=, **Cong Guo**=\*, Bowen Duan, Chiyue Wei, Feng Cheng, Yuzhe Fu, Yintao He, Hai Li, Yiran Chen; [Vortex: Bridging Extreme Compression and Efficient LLM Inference](https://arxiv.org/abs/2609.12208). In ACM International Conference on Architectural Support for Programming Languages and Operating Systems (ASPLOS), 2027.
[![](https://img.shields.io/github/stars/shanhx2000/Vortex?style=social&label=Code+Stars)](https://github.com/shanhx2000/Vortex)
{: .pub}

<span class="pub-no">[3]</span> <span class="pub-tag"><b>ASPLOS</b> <span>2027</span></span> Chiyue Wei=, **Cong Guo**=\*, Bowen Duan, Junyao Zhang, Haoxuan Shan, Yifei Wang, Yangjie Zhou, Yitu Wang, Aravind Sukumaran Rajam, Joel Coburn, Chunqiang Tang, Hai Li, Danyang Zhuo, Yiran Chen; [Proteus: Saturation-Aware Elastic Decoding for Diffusion LLM Serving](https://arxiv.org/abs/2605.24832). In ACM International Conference on Architectural Support for Programming Languages and Operating Systems (ASPLOS), 2027.
{: .pub}


<span class="pub-no">[4]</span> <span class="pub-tag"><b>MICRO</b> <span>2026</span></span> Feng Cheng, **Cong Guo**\*, Junyao Zhang, Haoxuan Shan, Chiyue Wei, Hong Wang, Hai Li, Yiran Chen; Gossamer: A Utility-Driven Architecture for Constant-Budget KV Cache Compression in Reasoning LLMs. In IEEE/ACM International Symposium on Microarchitecture (MICRO), 2026.
{: .pub}


<span class="pub-no">[5]</span> <span class="pub-tag"><b>ISCA</b> <span>2026</span></span> Bowen Duan=, **Cong Guo**=\*, Chiyue Wei, Haoxuan Shan, Yuzhe Fu, Xinhua Chen, Yifan Xu, Ziyue Zhang, Changchun Zhou, Hai Li, Yiran Chen; [EVA: Accelerating LLM Decoding via an Efficient Vector Quantization Architecture](https://arxiv.org/abs/2605.24144). In ACM/IEEE International Symposium on Computer Architecture (ISCA), 2026.
[![](https://img.shields.io/github/stars/dbw6/Eva?style=social&label=Code+Stars)](https://github.com/dbw6/Eva)
{: .pub}

<span class="pub-no">[6]</span> <span class="pub-tag"><b>ICLR</b> <span>2026</span></span> Xinhua Chen=, Sitao Huang=, **Cong Guo**=\*, Chiyue Wei, Yintao He, Jianyi Zhang, Hai Li, Yiran Chen; [DPad: Efficient Diffusion Language Models with Suffix Dropout](https://arxiv.org/abs/2508.14148). In International Conference on Learning Representations (ICLR), 2026.
[![](https://img.shields.io/github/stars/Crys-Chen/DPad?style=social&label=Code+Stars)](https://github.com/Crys-Chen/DPad)
{: .pub}

<span class="pub-no">[7]</span> <span class="pub-tag"><b>HPCA</b> <span>2026</span></span> Chiyue Wei=, **Cong Guo**=\*, Junyao Zhang, Haoxuan Shan, Yifan Xu, Ziyue Zhang, Yudong Liu, Qinsi Wang, Changchun Zhou, Hai Li, Yiran Chen; [Focus: A Streaming Concentration Architecture for Efficient Vision-Language Models](https://arxiv.org/abs/2512.14661). In IEEE International Symposium on High-Performance Computer Architecture (HPCA), 2026.
[![](https://img.shields.io/github/stars/dubcyfor3/Focus?style=social&label=Code+Stars)](https://github.com/dubcyfor3/Focus) <span style="color:red">(Best Paper Nomination)</span> 
{: .pub}

<span class="pub-no">[8]</span> <span class="pub-tag"><b>HPCA</b> <span>2026</span></span> Yuzhe Fu, Changchun Zhou\*, Hancheng Ye, Bowen Duan, Qiyu Huang, Chiyue Wei, **Cong Guo**\*, Hai Li, Yiran Chen; [FractalCloud: A Fractal-Inspired Architecture for Efficient Large-Scale Point Cloud Processing](https://arxiv.org/abs/2511.07665). In IEEE International Symposium on High-Performance Computer Architecture (HPCA), 2026.
[![](https://img.shields.io/github/stars/Yuzhe-Fu/FractalCloud?style=social&label=Code+Stars)](https://github.com/Yuzhe-Fu/FractalCloud)
{: .pub}

<span class="pub-no">[9]</span> <span class="pub-tag"><b>ASP-DAC</b> <span>2026</span></span> Haoxuan Shan, **Cong Guo**\*, Chiyue Wei, Feng Cheng, Junyao Zhang, Hai Li, Yiran Chen; [Platinum: Path-Adaptable LUT-Based Accelerator Tailored for Low-Bit Weight Matrix Multiplication](https://arxiv.org/abs/2511.21910). In Asia and South Pacific Design Automation Conference (ASP-DAC), 2026.
{: .pub}

<span class="pub-no">[10]</span> <span class="pub-tag"><b>DAC</b> <span>2026</span></span> Yuzhe Fu, Hancheng Ye, **Cong Guo**\*, Junyao Zhang, Qinsi Wang, Yueqian Lin, Changchun Zhou, Hai Li, Yiran Chen; [FlashFPS: Efficient Farthest Point Sampling for Large-Scale Point Clouds via Pruning and Caching](https://arxiv.org/abs/2604.17720). In ACM/IEEE Design Automation Conference (DAC), 2026.
[![](https://img.shields.io/github/stars/Yuzhe-Fu/FlashFPS?style=social&label=Code+Stars)](https://github.com/Yuzhe-Fu/FlashFPS)
{: .pub}

<span class="pub-no">[11]</span> <span class="pub-tag"><b>DAC</b> <span>2026</span></span> Jiale Xu=, Yi Xiong=, Rui Zhang=, **Cong Guo**\*, Zihan Liu, Yangjie Zhou, Weiming Hu, Hao Wu, Boyu Li, Junping Zhao\*, Minyi Guo, Zongwei Zhu\*, Xuehai Zhou, Jingwen Leng; [eLLM: Elastic Memory Management Framework for Efficient LLM Serving](https://arxiv.org/abs/2506.15155). In ACM/IEEE Design Automation Conference (DAC), 2026.
{: .pub}

<span class="pub-no">[12]</span> <span class="pub-tag"><b>ISCA</b> <span>2025</span></span> **Cong Guo**\*, Chiyue Wei, Jiaming Tang, Bowen Duan, Song Han, Hai Li, Yiran Chen; [Transitive Array: An Efficient GEMM Accelerator with Result Reuse](https://arxiv.org/abs/2504.16339). In ACM/IEEE International Symposium on Computer Architecture (ISCA), 2025.
{: .pub}

<span class="pub-no">[13]</span> <span class="pub-tag"><b>ISCA</b> <span>2025</span></span> Chiyue Wei, Bowen Duan, **Cong Guo**\*, Jingyang Zhang, Qingyue Song, Hai Li, Yiran Chen; [Phi: Leveraging Pattern-based Hierarchical Sparsity for High-Efficiency Spiking Neural Networks](https://arxiv.org/abs/2505.10909). In ACM/IEEE International Symposium on Computer Architecture (ISCA), 2025.
{: .pub}

<span class="pub-no">[14]</span> <span class="pub-tag"><b>ISCA</b> <span>2025</span></span> Feng Cheng, **Cong Guo**\*, Chiyue Wei, Junyao Zhang, Changchun Zhou, Edward Hanson, Jiaqi Zhang, Xiaoxiao Liu, Hai Li, Yiran Chen; [Ecco: Improving Memory Bandwidth and Capacity for LLMs via Entropy-aware Cache Compression](https://arxiv.org/abs/2505.06901). In ACM/IEEE International Symposium on Computer Architecture (ISCA), 2025.
{: .pub}

<span class="pub-no">[15]</span> <span class="pub-tag"><b>HPCA</b> <span>2025</span></span> Chiyue Wei, **Cong Guo**\*, Feng Cheng, Shiyu Li, Hao Frank Yang, Hai Li, Yiran Chen; [Prosperity: Accelerating Spiking Neural Networks via Product Sparsity](https://arxiv.org/abs/2503.03379). In IEEE International Symposium on High-Performance Computer Architecture (HPCA), 2025.
[![](https://img.shields.io/github/stars/dubcyfor3/Prosperity?style=social&label=Code+Stars)](https://github.com/dubcyfor3/Prosperity)
{: .pub}

<span class="pub-no">[16]</span> <span class="pub-tag"><b>IEEE CAS-M</b> <span>2025</span></span> **Cong Guo**, Feng Cheng, Zhixu Du, James Kiessling, Jonathan Ku, Shiyu Li, Ziru Li, Mingyuan Ma, Tergel Molom-Ochir, Benjamin Morris, Haoxuan Shan, Jingwei Sun, Yitu Wang, Chiyue Wei, Xueying Wu, Yuhao Wu, Hao Frank Yang, Jingyang Zhang, Junyao Zhang, Qilin Zheng, Guanglei Zhou, Hai Li, Yiran Chen; [A Survey: Collaborative Hardware and Software Design in the Era of Large Language Models](https://ieeexplore.ieee.org/abstract/document/10876858). In IEEE Circuits and Systems Magazine (CAS-M), 2025. 
{: .pub}

<span class="pub-no">[17]</span> <span class="pub-tag"><b>ASPLOS</b> <span>2024</span></span> **Cong Guo**=, Rui Zhang=, Jiale Xu, Jingwen Leng, Zihan Liu, Ziyu Huang, Minyi Guo, Hao Wu, Shouren Zhao, Junping Zhao, Ke Zhang; [GMLake: Efficient and Transparent GPU Memory Defragmentation for Large-scale DNN Training with Virtual Memory Stitching](https://arxiv.org/abs/2401.08156). In ACM International Conference on Architectural Support for Programming Languages and Operating Systems (ASPLOS), 2024. 
{: .pub}

<span class="pub-no">[18]</span> <span class="pub-tag"><b>IEEE TC</b> <span>2024</span></span> **Cong Guo**, Fengchen Xue, Jingwen Leng, Yuxian Qiu, Yue Guan, Weihao Cui, Quan Chen, Minyi Guo; [Accelerating Sparse DNNs Based on Tiled GEMM](https://arxiv.org/abs/2402.10876). In IEEE Transactions on Computers (TC), 2024.
{: .pub}

<span class="pub-no">[19]</span> <span class="pub-tag"><b>ISCA</b> <span>2023</span></span> **Cong Guo**=, Jiaming Tang=, Weiming Hu, Jingwen Leng, Chen Zhang, Fan Yang, Yunxin Liu, Minyi Guo, Yuhao Zhu; [OliVe: Accelerating Large Language Models via Hardware-Friendly Outlier-Victim Pair Quantization](https://arxiv.org/abs/2304.07493). In ACM/IEEE International Symposium on Computer Architecture (ISCA), 2023. 
[![](https://img.shields.io/github/stars/clevercool/ANT-Quantization?style=social&label=Code+Stars)](https://github.com/clevercool/ANT-Quantization)
{: .pub}

<span class="pub-no">[20]</span> <span class="pub-tag"><b>MICRO</b> <span>2022</span></span> **Cong Guo**, Chen Zhang, Jingwen Leng, Zihan Liu, Fan Yang, Yunxin Liu, Minyi Guo, Yuhao Zhu; [ANT: Exploiting Adaptive Numerical Data Type for Low-bit Deep Neural Network Quantization](https://arxiv.org/abs/2208.14286). In IEEE/ACM International Symposium on Microarchitecture (MICRO), 2022. [![](https://img.shields.io/github/stars/clevercool/ANT-Quantization?style=social&label=Code+Stars)](https://github.com/clevercool/ANT-Quantization) <span style="color:red">(2022 IEEE Micro Top Picks Honorable Mention)</span> 
{: .pub}

<span class="pub-no">[21]</span> <span class="pub-tag"><b>ICLR</b> <span>2022</span></span> **Cong Guo**, Yuxian Qiu, Jingwen Leng, Xiaotian Gao, Chen Zhang, Yunxin Liu, Fan Yang, Yuhao Zhu, Minyi Guo; [SQuant: On-the-Fly Data-Free Quantization via Diagonal Hessian Approximation](https://arxiv.org/abs/2202.07471). In International Conference on Learning Representations (ICLR), 2022. [![](https://img.shields.io/github/stars/clevercool/SQuant?style=social&label=Code+Stars)](https://github.com/clevercool/SQuant)
{: .pub}

<span class="pub-no">[22]</span> <span class="pub-tag"><b>ICCD</b> <span>2022</span></span> **Cong Guo**, Yuxian Qiu, Jingwen Leng, Chen Zhang, Ying Cao, Quanlu Zhang, Yunxin Liu, Fan Yang, Minyi Guo; [Nesting Forward Automatic Differentiation for Memory-Efficient Deep Neural Network Training](https://arxiv.org/abs/2209.10778). In IEEE International Conference on Computer Design (ICCD), 2022. 
{: .pub}

<span class="pub-no">[23]</span> <span class="pub-tag"><b>SC</b> <span>2020</span></span> **Cong Guo**, Bo Yang Hsueh, Jingwen Leng, Yuxian Qiu, Yue Guan, Zehuan Wang, Xiaoying Jia, Xipeng Li, Minyi Guo, Yuhao Zhu; [Accelerating Sparse DNN Models without Hardware-Support via Tile-Wise Sparsity](https://arxiv.org/abs/2008.13006). In International Conference for High Performance Computing, Networking, Storage and Analysis (SC), 2020.  [![](https://img.shields.io/github/stars/clevercool/TileSparsity?style=social&label=Code+Stars)](https://github.com/clevercool/TileSparsity)
{: .pub}

<span class="pub-no">[24]</span> <span class="pub-tag"><b>DAC</b> <span>2020</span></span> **Cong Guo**, Yangjie Zhou, Jingwen Leng, Yuhao Zhu, Zidong Du, Quan Chen, Chao Li, Bin Yao, Minyi Guo; [Balancing Efficiency and Flexibility for DNN Acceleration via Temporal GPU-Systolic Array Integration](https://arxiv.org/abs/2002.08326). In ACM/IEEE Design Automation Conference (DAC), 2020.
{: .pub}

## Collaborative Publications

<span class="pub-no">[25]</span> <span class="pub-tag"><b>HPCA</b> <span>2027</span></span> Baijun Zhou, Yintao He, Chenyi Wang, **Cong Guo**, Feng Cheng, Hai Li, Yiran Chen; DyCache: An Adaptive Context-State Cache for Dynamic Sparse LLM Inference. In IEEE International Symposium on High-Performance Computer Architecture (HPCA), 2027.
{: .pub}

<span class="pub-no">[26]</span> <span class="pub-tag"><b>HPCA</b> <span>2027</span></span> Weiming Hu, Zihan Zhang, Zihan Liu, Yangjie Zhou, Yu Feng, Shixuan Sun, Haoyan Zhang, **Cong Guo**, Jinyang Liu, Ning Liu, Jing Yang, Yun Lin, Jin Song Dong, Minyi Guo, Jingwen Leng; Emulating Tensor-Core Numerics for Reproducible Low-Bit LLM Inference. In IEEE International Symposium on High-Performance Computer Architecture (HPCA), 2027.
{: .pub}

<span class="pub-no">[27]</span> <span class="pub-tag"><b>PPoPP</b> <span>2027</span></span> Yangjie Zhou, Yilu Huang, Xing Ma, Zihan Liu, Weiming Hu, Yibo Liu, Weihao Cui, **Cong Guo**, Jingwen Leng, Yun Lin, Yu Feng, Ning Liu, Minyi Guo, Jin Song Dong; EvoDLM: A Denoising-State-Aware Framework for High-Performance Diffusion Language Models. In ACM SIGPLAN Annual Symposium on Principles and Practice of Parallel Programming (PPoPP), 2027.
{: .pub}

<span class="pub-no">[28]</span> <span class="pub-tag"><b>IEEE TC</b></span> Yitu Wang, Minxue Tang, Hanqiu Chen, Shiyu Li, Yiqu Liu, Qilin Zheng, **Cong Guo**, Jingwei Sun, Andrew Chang, Cong (Callie) Hao, Hai Li, Yiran Chen; FedRepre: An Efficient and Scalable Federated Learning Framework with Client Representative Mechanism and Specialized Server Architecture. In IEEE Transactions on Computers (TC), to appear.
{: .pub}

<span class="pub-no">[29]</span> <span class="pub-tag"><b>ASPLOS</b> <span>2026</span></span> Weiming Hu, Zihan Zhang, Haoyan Zhang, Chen Zhang, **Cong Guo**, Yu Feng, Tianchi Hu, Guanglin Li, Guipeng Hu, Junsong Wang, Jingwen Leng; [M2XFP: A Metadata-Augmented Microscaling Data Format for Efficient Low-bit Quantization](https://arxiv.org/abs/2601.19213). In ACM International Conference on Architectural Support for Programming Languages and Operating Systems (ASPLOS), 2026. <span style="color:red">(Best Paper Nomination)</span>
{: .pub}

<span class="pub-no">[30]</span> <span class="pub-tag"><b>GLSVLSI</b> <span>2026</span></span> Haoxuan Shan, Chiyue Wei, **Cong Guo**, Yuzhe Fu, Tian Liang, Hai Li, Yiran Chen; Frame Skipping Architecture for Video-Language Model Acceleration. In Great Lakes Symposium on VLSI (GLSVLSI), 2026.
{: .pub}

<span class="pub-no">[31]</span> <span class="pub-tag"><b>IEEE TCAS-I</b> <span>2026</span></span> Tergel Molom-Ochir, Benjamin F. Morris, Mark Horton, Chiyue Wei, **Cong Guo**, Brady Taylor, Peter Liu, Shan X. Wang, Deliang Fan, Hai Li, Yiran Chen; CAMformer: Binary Associative Memory Is All You Need. In IEEE Transactions on Circuits and Systems I: Regular Papers (TCAS-I), 2026.
{: .pub}

<span class="pub-no">[32]</span> <span class="pub-tag"><b>IEEE TCAD</b> <span>2026</span></span> Yangjie Zhou, Zhihui Zhang, Shuwen Lu, **Cong Guo**, Jingwen Leng, Feng Zhang, Yufei Ma, Yun Liang, Minyi Guo; [A Full-Stack Framework for GNN Acceleration via Partition-Compiler-Architecture Co-Design](https://ieeexplore.ieee.org/document/11165431). In IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems (TCAD), 2026.
{: .pub}

<span class="pub-no">[33]</span> <span class="pub-tag"><b>SC</b> <span>2025</span></span> Yangjie Zhou, Honglin Zhu, Qian Qiu, Weihao Cui, Zihan Liu, Peng Chen, Mohamed Wahib, **Cong Guo**, Siyuan Feng, Jintao Meng, Haidong Lan, Jingwen Leng, Yun Lin, Jin Song Dong, Wenxi Zhu, Minwen Deng; [A Sample-Free Compilation Framework for Efficient Dynamic Tensor Computation](https://dl.acm.org/doi/10.1145/3712285.3759779). In International Conference for High Performance Computing, Networking, Storage and Analysis (SC), 2025.
{: .pub}

<span class="pub-no">[34]</span> <span class="pub-tag"><b>HPCA</b> <span>2025</span></span> Zihan Liu, Xinhao Luo, Junxian Guo, Wentao Ni, Yangjie Zhou, Yue Guan, **Cong Guo**, Weihao Cui, Yu Feng, Minyi Guo, Yuhao Zhu, Minjia Zhang, Chen Jin, Jingwen Leng; [VQ-LLM: High-performance Code Generation for Vector Quantization Augmented LLM Inference](https://arxiv.org/abs/2503.02236). In IEEE International Symposium on High-Performance Computer Architecture (HPCA), 2025. 
{: .pub}

<span class="pub-no">[35]</span> <span class="pub-tag"><b>HPCA</b> <span>2025</span></span> Weiming Hu, Haoyan Zhang, **Cong Guo**, Yu Feng, Renyang Guan, Zhendong Hua, Zihan Liu, Yue Guan, Minyi Guo, Jingwen Leng; [MANT: Efficient Low-bit Group Quantization for LLMs via Mathematically Adaptive Numerical Type](https://arxiv.org/abs/2502.18755). In IEEE International Symposium on High-Performance Computer Architecture (HPCA), 2025.
{: .pub}

<span class="pub-no">[36]</span> <span class="pub-tag"><b>ICCV</b> <span>2025</span></span> Linshen Liu, Boyan Su, Junyue Jiang, Guanlin Wu, **Cong Guo**, Ceyu Xu, Hao Frank Yang; [Towards Accurate and Efficient 3D Object Detection for Autonomous Driving: A Mixture of Experts Computing System on Edge](https://arxiv.org/abs/2507.04123). In IEEE/CVF International Conference on Computer Vision (ICCV), 2025.
{: .pub}

<span class="pub-no">[37]</span> <span class="pub-tag"><b>ACM TACO</b> <span>2025</span></span> Zihan Liu, Wentao Ni, Jingwen Leng, Yu Feng, **Cong Guo**, Quan Chen, Chao Li, Minyi Guo, Yufei Ma, Feng Zhang, Yun Liang; JUNO++: Optimizing ANNS and Enabling Efficient Sparse Attention in LLM via Ray Tracing Core. In ACM Transactions on Architecture and Code Optimization (TACO), 2025.
{: .pub}

<span class="pub-no">[38]</span> <span class="pub-tag"><b>IEEE D&amp;T</b> <span>2025</span></span> Yiran Chen, **Cong Guo**, Yintao He, Mingyuan Ma, Tergel Molom-Ochir, Nicky Ramos, Haoxuan Shan, Chiyue Wei, Hai Li; Circuits to Systems: Co-Designing Efficient AI Hardware. In IEEE Design & Test (D&T), 2025.
{: .pub}

<span class="pub-no">[39]</span> <span class="pub-tag"><b>AISE</b> <span>2025</span></span> Haoxuan Shan, Chiyue Wei, Xiaoxuan Yang, **Cong Guo**, Hai Li, Yiran Chen; Neuromorphic Computing in the Era of Large Models. In Artificial Intelligence Science and Engineering, 2025.
{: .pub}

<span class="pub-no">[40]</span> <span class="pub-tag"><b>IEEE TC</b> <span>2025</span></span> Chen Zhang, Yang Wang, Zhiqiang Xie, **Cong Guo**, Yunxin Liu, Jingwen Leng, Zhigang Ji, Yuan Xie, Ru Huang; [DSTC: Dual-Side Sparse Tensor Core for DNNs Acceleration on Modern GPU Architectures](https://ieeexplore.ieee.org/abstract/document/10709841). In IEEE Transactions on Computers (TC), 2025.
{: .pub}

<span class="pub-no">[41]</span> <span class="pub-tag"><b>ASPLOS</b> <span>2024</span></span> Zihan Liu, Wentao Ni, Jingwen Leng, Yu Feng, **Cong Guo**, Quan Chen, Chao Li, Minyi Guo, Yuhao Zhu; [JUNO: Optimizing High-Dimensional Approximate Nearest Neighbour Search with Sparsity-Aware Algorithm and Ray-Tracing Core Mapping](https://arxiv.org/abs/2312.01712). In ACM International Conference on Architectural Support for Programming Languages and Operating Systems (ASPLOS), 2024. 
{: .pub}

<span class="pub-no">[42]</span> <span class="pub-tag"><b>CF</b> <span>2023</span></span> Yangjie Zhou, Yaoxu Song, Jingwen Leng, Zihan Liu, Weihao Cui, Zhendong Zhang, **Cong Guo**, Quan Chen, Li Li, Minyi Guo; [AdaptGear: Accelerating GNN Training via Adaptive Subgraph-Level Kernels on GPUs](https://arxiv.org/abs/2305.17408). In ACM International Conference on Computing Frontiers (CF), 2023. 
{: .pub}

<span class="pub-no">[43]</span> <span class="pub-tag"><b>MSN</b> <span>2022</span></span> Mustafa Tarik Sanic, **Cong Guo**, Jingwen Leng, Minyi Guo, Weiyin Ma; [Towards Reliable AI Applications via Algorithm-Based Fault Tolerance on NVDLA](https://www.computer.org/csdl/proceedings-article/msn/2022/645700a736/1LUtObKmgko). In International Conference on Mobility, Sensing and Networking (MSN), 2022. <span style="color:red">(Best Paper Award)</span>
{: .pub}

<span class="pub-no">[44]</span> <span class="pub-tag"><b>IISWC</b> <span>2021</span></span> Yangjie Zhou, Mengtian Yang, **Cong Guo**, Jingwen Leng, Yun Liang, Quan Chen, Minyi Guo, Yuhao Zhu; [Characterizing and Demystifying the Implicit Convolution Algorithm on Commercial Matrix-Multiplication Accelerators](https://arxiv.org/abs/2110.03901). In IEEE International Symposium on Workload Characterization (IISWC), 2021.
{: .pub}

<span class="pub-no">[45]</span> <span class="pub-tag"><b>ISCA</b> <span>2021</span></span> Yang Wang, Chen Zhang, Zhiqiang Xie, **Cong Guo**, Yunxin Liu, Jingwen Leng; [Dual-side Sparse Tensor Core](https://arxiv.org/abs/2105.09564). In ACM/IEEE International Symposium on Computer Architecture (ISCA), 2021. 
{: .pub}

<span class="pub-no">[46]</span> <span class="pub-tag"><b>CVPR</b> <span>2019</span></span> Yuxian Qiu, Jingwen Leng, **Cong Guo**, Quan Chen, Chao Li, Minyi Guo, Yuhao Zhu; [Adversarial Defense Through Network Profiling Based Path Extraction](https://openaccess.thecvf.com/content_CVPR_2019/html/Qiu_Adversarial_Defense_Through_Network_Profiling_Based_Path_Extraction_CVPR_2019_paper.html). In IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR), 2019.
{: .pub}

<!-- [**Project**](https://scholar.google.com/citations?view_op=view_citation&hl=zh-CN&user=DhtAFkwAAAAJ&citation_for_view=DhtAFkwAAAAJ:ALROH1vI_8AC) <strong><span class='show_paper_citations' data='DhtAFkwAAAAJ:ALROH1vI_8AC'></span></strong>
- Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
</div>
</div>

- [Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet](https://github.com), A, B, C, **CVPR 2020** -->

# 🏆 Honors and Awards
- *2026.03* **ASPLOS 2026 Best Paper Nomination**
- *2026.01* **HPCA 2026 Best Paper Nomination** (4 nominees among 119 accepted papers)
- *2025.10* Nominee for the 2025 Outstanding Postdoctoral Award (24 nominees university-wide), Duke University 
<!-- - *2024.05* [OlympusMons Awards 2023](https://e.huawei.com/en/topic/storage/olympus-mons-awards-2023) -->
- *2024.03* [**Outstanding Doctoral Dissertation Award**](https://www.gs.sjtu.edu.cn/yxbslw?year_id=187#anchor) (Top 1%), Shanghai Jiao Tong University
- *2024.03* Outstanding Doctoral Graduate, Shanghai Jiao Tong University
- *2023.07* [**IEEE Micro Top Picks from 2022 Computer Architecture Conferences Honorable Mention**](https://www.computer.org/csdl/magazine/mi/2023/04/10167515/1OjMSZbXMas)
- *2022.12* **MSN 2022 Best Paper Award**, International Conference on Mobility, Sensing and Networking
- *2022.08* Excellent Ph.D. Scholarship of Yang Yuanqing Education Fund (Top 3 of 500+), Shanghai Jiao Tong University
- *2020.11* Ph.D. National Scholarship (Top 8 of 500+), Ministry of Education (China)
- *2020.07* DAC 2020 Richard Newton Young Student Fellow, Design Automation Conference

# 💬 Invited Talks
- *2026.11*, "New Architectural Opportunities for LLM Quantization." ICCAD 2026 Workshop on Memory-Centric Computing for LLM Inference, San Jose, CA. [[Slides]](/files/CongGuo_New_Architectural_Opportunities_for_LLM_Quantization.pdf)
- *2026.11*, "Where Quantization Architecture Goes Next: Co-Designing Data Types and Hardware for LLM Inference." MTIA TED Talk, Meta, Menlo Park, CA.
- *2026.09*, "Where Quantization Architecture Goes Next: Co-Designing Data Types and Hardware for LLM Inference." AI and Systems Co-Design Organization, Meta, Menlo Park, CA.
- *2025.04*, "Unlocking New Opportunities in Quantization and Sparsity Co-Design for Large Language Models." Athena Seminar Series, NSF AI Institute for Edge Computing Leveraging Next Generation Networks (Athena), Duke University, Durham, NC.
- *2025.03*, "Unlocking New Opportunities in Quantization and Sparsity Co-Design for Large Language Models." Computer Science Seminar, North Carolina State University, Raleigh, NC.
- *2024.04*, "Accelerating Sparse DNNs with Structured Sparsity." ASPLOS 2024 Tutorial: *Amanda: Unified Instrumentation Framework for Deep Neural Networks*, La Jolla, CA.
- *2023.08*, "Challenges and Opportunities of Large Language Model Quantization for Computer Architecture." Forum for Outstanding Young Scholars and Ph.D. Students in Computer Architecture, CCF ACA 2023, Nanchang, China.
- *2020.07*, "Balancing Efficiency and Flexibility for DNN Acceleration via Temporal GPU-Systolic Array Integration." DAC Young Fellows Program, 57th Design Automation Conference (DAC 2020), Virtual.

# 🧑‍🏫 Teaching and Mentoring

**Research Mentoring**

Since 2022, as a senior Ph.D. student at Shanghai Jiao Tong University and then as a postdoc at Duke University, I have been the day-to-day research mentor for **16 students, including 6 Ph.D. students**. Together we have published **20 papers, 14 of them at ISCA, MICRO, HPCA, and ASPLOS**. Former mentees have gone on to Ph.D. programs at MIT, Princeton, Tsinghua, SJTU, and Duke, and to industry positions at Google and Moonshot AI.

**Teaching**
- *2024.04*, Tutorial Speaker, ASPLOS 2024 Tutorial: *Amanda: Unified Instrumentation Framework for Deep Neural Networks*, La Jolla, CA.
- *2019 Spring*, Teaching Assistant, [Embedded System Principle and Practice](https://www.cs.sjtu.edu.cn/~leng-jw/teach/spring2019.html), Shanghai Jiao Tong University (Instructor: Prof. Jingwen Leng).
- *2018 Summer*, Teaching Assistant, [Introduction to Computing](http://epcc.sjtu.edu.cn/en/schedule/446), summer course taught by Prof. Yale N. Patt (UT Austin) at Shanghai Jiao Tong University.
- *2018 Spring*, Teaching Assistant, [Embedded System Principle and Practice](https://www.cs.sjtu.edu.cn/~leng-jw/teach/spring2018.html), Shanghai Jiao Tong University (Instructor: Prof. Jingwen Leng).

# 👔 Academic Service

**Journal Reviewer**
- ACM Transactions on Embedded Computing Systems (**TECS**)
- ACM Transactions on Architecture and Code Optimization (**TACO**)
- IEEE Computer Architecture Letters (**CAL**)
- IEEE Transactions on Computers (**TC**)
- IEEE Transactions on Circuits and Systems for Video Technology (**TCSVT**)
- IEEE Transactions on Circuits and Systems for Artificial Intelligence (**TCASAI**)
- IEEE Transactions on Very Large Scale Integration (VLSI) Systems (**TVLSI**)
- Journal of Systems Architecture (**JSA**)
- Science China Information Sciences (**SCIS**)

**Conference Service**
- [Publicity Co-Chair](https://conf.researchr.org/committee/hpca-2027/hpca-2027-organizing-committee), **HPCA 2027**
- Technical Program Committee (**TPC**) Member, **ISCA 2027**
- Technical Program Committee (**TPC**) Member, **DAC 2027**
- Technical Program Committee (**TPC**) Member, **ISPASS 2027**
- Technical Program Committee (**TPC**) Member, **DATE 2027**
- Technical Program Committee (**TPC**) Member, **MICRO 2026**
- Technical Program Committee (**TPC**) Member, **DAC 2026**
- Session Chair, **ISCA 2026**
- Session Chair, **DAC 2026**
- Reviewer, **HPCA 2027**
- Reviewer, **MLSys 2027**
- Reviewer, **AAAI 2027**
- Reviewer, **ISCAS 2027**
- Reviewer, **NeurIPS 2026**
- Reviewer, **ISCAS 2026**
- Reviewer, **ICCV 2025**


# 📖 Education
- *2020.09 - 2023.09*, Ph.D. in Computer Science, Department of Computer Science and Engineering, Shanghai Jiao Tong University. Dissertation: *Software–Hardware Co-Design for Tiny Artificial Intelligence* (Outstanding Doctoral Dissertation Award).
- *2017.09 - 2020.03*, M.E. in Computer Technology, Department of Computer Science and Engineering, Shanghai Jiao Tong University.
- *2012.09 - 2016.06*, B.S. in Computer Science, College of Computer Science and Software Engineering, Shenzhen University.

