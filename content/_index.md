---
title: "Yizao Tang's Page"
---

# About Me {#about-me}

I'm a first-year PhD student in the [School of Intelligence Science and Technology](https://sist.pku.edu.cn/) at [Peking University](https://www.pku.edu.cn/). As an undergraduate at Peking University, I worked in the [Visual Computing and Learning Lab](https://vcl.pku.edu.cn/) under the guidance of Prof. [Baoquan Chen](https://cfcs.pku.edu.cn/baoquan/) and Prof. [Mengyu Chu](https://rachelcmy.github.io/).

My research focuses on physically based simulation in computer graphics. I develop methods for simulating fluid flow and interactions between water and granular materials such as sand. I've also worked on generating synchronized video from multiple cameras for real-time driving simulation.


# 🔥 News {#news}
- *2026/12* &nbsp;🎉🎉 Our paper [SimDFKs](https://xjr01.github.io/SimDFKs/) has been accepted to ICLR 2027.
- *2025/08* &nbsp;🎉🎉 Our paper has been conditionally accepted to SIGGRAPH Asia 2025.

# 📝 Publications {#publications}
*(\*: joint 1st authors, †: corresponding authors)*
<div class="publication">
    <div class="teaser">
        <img src="{{< teaser "SimDFKs.jpg" >}}" alt="SimDFKs simulations of vortices, smoke, and flow around obstacles">
    </div>
    <div class="details">
        <p class="title"><a href="https://xjr01.github.io/SimDFKs/" target="_blank"><strong>SimDFKs: Divergence-Free Kernels as Spatial Representations for Flow Simulations</strong></a></p>
        <p class="authors">Jingrui Xing<sup>*</sup>, <b>Yizao Tang</b><sup>*</sup>, Xingyu Ni<sup>†</sup>, Mengyu Chu<sup>†</sup>, Baoquan Chen<sup>†</sup></p>
        <p class="venue">International Conference on Learning Representations (ICLR 2027)</p>
        <p class="links">
            <a href="https://xjr01.github.io/SimDFKs/" target="_blank">Project</a>
            <a href="./pdf/SimDFKs.pdf" target="_blank">PDF</a>
            <a href="https://xjr01.github.io/SimDFKs/#demos" target="_blank">Videos</a>
        </p>
    </div>
</div>
<div class="publication">
    <div class="teaser">
        <img src="{{< teaser "DriveForge.png" "1020x480 TopLeft" "992x464 BottomRight" >}}" alt="DriveForge original and novel camera viewpoints on two vehicles">
    </div>
    <div class="details">
        <p class="title"><a href="https://arxiv.org/abs/2612.03708" target="_blank"><strong>DriveForge: An Open Foundation for Multi-Camera Driving Video Synthesis and Real-Time Simulation</strong></a></p>
        <p class="authors">Tianle Chen, <b>Yizao Tang</b>, Junhao Wang, Suzhe Xu, Yiyang Tian, Qiyu Dai, Mengyu Chu, Pengshuai Wang, Baoquan Chen, Wenzheng Chen<sup>†</sup></p>
        <p class="venue">arXiv preprint arXiv:2612.03708, 2026.</p>
        <p class="links">
            <a href="https://linghaictl.github.io/DriveForge/" target="_blank">Project</a>
            <a href="./pdf/DriveForge.pdf" target="_blank">PDF</a>
            <a href="https://github.com/linghaiCTL/DriveForge" target="_blank">Code</a>
            <a href="https://huggingface.co/Magnefic/DriveForge" target="_blank">Models</a>
        </p>
    </div>
</div>
<div class="publication"> 
    <div class="teaser"> 
        <img src="./img/representative.jpg" alt="Project Teaser">
    </div> 
    <div class="details"> 
        <p class="title"> <a href="https://arxiv.org/abs/2504.00745" target="_blank"><strong>The Granule-In-Cell Method for Simulating Sand–Water Mixtures</strong></a> </p> 
        <p class="authors"> <b>Yizao Tang</b><sup>*</sup>, Yuechen Zhu<sup>*</sup>, Xingyu Ni<sup>†</sup>, Baoquan Chen<sup>†</sup></p>
        <p class="venue"> ACM Transactions on Graphics (TOG) 44, 6, Article 265. December 2025. (SIGGRAPH Asia 2025)</p> 
        <p class="links"> 
            <a href="https://doi.org/10.1145/3763279" target="_blank">DOI</a>
            <a href="./img/_SIGA_25_Revsion__Sand_Water_Coupling.pdf" target="_blank">PDF</a>
            <a href="https://www.youtube.com/watch?v=HLCx-NnaQhM" target="_blank">YouTube</a>
            <a href="https://www.bilibili.com/video/BV1C1JZziECX/" target="_blank">bilibili</a>
        </p> 
        </div> 
</div>
<style> 
    .publication { display: flex; gap: 1.5em; padding: 1em; background: #f9f9f9; border-radius: 8px; }
    .dark-mode .publication { background: var(--background-color-light); }
    .teaser { flex: 0 0 200px; }
    .teaser img { display: block; width: 100%; border: 1px solid var(--border-color); border-radius: 4px; }
    .details { flex: 1; line-height: 1.3; }
    .publication p { margin: 0; }
    .publication p + p { margin-top: 0.6em; }
    @media (max-width: 640px), (min-width: 846px) and (max-width: 980px) {
        .publication { flex-direction: column; gap: 0.8em; }
        .teaser { flex: none; width: min(100%, 300px); }
    }
    .links {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
        } 
    .links a {
            display: inline-block;
            padding: 5px 5px;
            text-decoration: none;
            border-radius: 8px;
            font-weight: 600;
            transition: all 0.3s ease;
            text-align: center;
            min-width: 50px;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            font-size: 0.8em;
        }
    .links a:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 12px rgba(0, 0, 0, 0.15);
        }
    /* .links a:hover { text-decoration: underline; }  */
</style>

# 🎖 Honors and Awards {#honors-and-awards}
-  *2019/11* &nbsp; Silver Medal in 33th Chinese Chemistry Olympiad (CChO)

# 📖 Education {#educations}
- *2026.09 - Present* &nbsp;**PhD Student** &nbsp;\|&nbsp; [School of Intelligence Science and Technology, Peking University](https://sist.pku.edu.cn/), China
- *2023.09 - 2026.07* &nbsp;**Undergraduate in Information and Computing Science** &nbsp;\|&nbsp; [School of EECS, Peking University](https://eecs.pku.edu.cn/), China &nbsp;\|&nbsp; Supervisor: Prof. [Baoquan Chen](https://cfcs.pku.edu.cn/baoquan/)
- *2021.09 - 2023.07*  &nbsp;**Undergraduate in Geochemistry** &nbsp;\|&nbsp; [School of Earth and Space Sciences, Peking University](https://sess.pku.edu.cn/), China.

<!-- # 💬 Invited Talks {#invited-talks}
- *2021.06*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2021.03*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  \| [\[video\]](https://github.com/) -->

<!-- # 💻 Internships {#internships}
- *2019.05 - 2020.02*, [Lorem](https://github.com/), China. -->
