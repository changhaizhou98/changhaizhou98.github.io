---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
  - /homepage/
  - /zhouchanghai/
  - /zhouchanghai/about/
  - /zhouchanghai/about.html
  - /zhouchanghai/homepage/
  - /changhaizhou/
  - /changhaizhou/about/
  - /changhaizhou/about.html
  - /changhaizhou/homepage/
---

<div class="academic-home">
  <section id="about" class="home-section">
    <h1><span aria-hidden="true">👋</span> About Me</h1>

    <p>
      I am <strong>Changhai Zhou (周昌海)</strong>, a PhD student in the
      <a href="https://cs.fudan.edu.cn/" target="_blank" rel="noopener">College of Computer Science and Artificial Intelligence</a>
      at <a href="https://www.fudan.edu.cn/" target="_blank" rel="noopener">Fudan University</a>.
      I entered the combined Master's–PhD program in 2023.
      I have hands-on experience across the <strong>full stack of trillion-parameter (T-scale) foundation models</strong>,
      spanning <strong>pre-training, mid-training, and post-training</strong>. Earlier, my work focused on
      <strong>model architecture</strong>, while more recently I have focused on <strong>training efficiency</strong>
      and <strong>data-driven</strong> foundation model scaling.
    </p>

    <p>
      I have interned with Baidu's ERNIE team, Meituan's LongCat team, and ByteDance's foundation model team,
      participating in the end-to-end training and iteration of trillion-parameter foundation models across
      pre-training, mid-training, and post-training. At Fudan University, my academic research covers
      parameter-efficient fine-tuning (PEFT), model compression, adaptive inference, and multi-tenant LLM serving.
    </p>

    <p lang="zh-CN">
      我是<strong>周昌海（Changhai Zhou）</strong>，复旦大学计算与智能创新学院 2023 级硕博连读生。我曾先后在百度文心（ERNIE）、美团 LongCat 与字节跳动基础大模型团队实习。我深度参与过万亿参数（T 级）基础大模型从<strong>预训练（Pre-training）、中训练（Mid-training）到后训练（Post-training）</strong>的模型全栈研发：早期主要做<strong>模型结构</strong>相关工作，近期更关注<strong>训练效率（Training Efficiency）</strong>与<strong>数据驱动（Data-Driven）</strong>方向。此外，在校期间的学术研究主要围绕参数高效微调（PEFT）、模型压缩与推理服务展开。
    </p>
  </section>

  <section id="news" class="home-section">
    <h1><span aria-hidden="true">📢</span> News</h1>

    <ul class="news-list">
      <li class="news-award">
        <span class="news-icon" aria-hidden="true">🏆</span>
        <span class="news-date">2026</span>
        <span class="news-text">I received the National Scholarship for Doctoral Students (博士研究生国家奖学金).</span>
      </li>
      <li>
        <span class="news-date">2026-04-30</span>
        <span class="news-text">AutoQRA was accepted to ICML 2026.</span>
      </li>
      <li>
        <span class="news-date">2026-04-04</span>
        <span class="news-text">Deputy, QR-Adaptor, and CoRE were accepted to ACL 2026.</span>
      </li>
      <li>
        <span class="news-date">2026-01-25</span>
        <span class="news-text">Large Language Model Compression with Global Rank and Sparsity Optimization was accepted to ICLR 2026.</span>
      </li>
      <li>
        <span class="news-date">2025-05-01</span>
        <span class="news-text">BSLoRA was accepted to ICML 2025.</span>
      </li>
      <li>
        <span class="news-date">2025-03-14</span>
        <span class="news-text">Enhancing Object Coherence in Layout-to-Image Synthesis was accepted to ICME 2025.</span>
      </li>
      <li>
        <span class="news-date">2025-01-22</span>
        <span class="news-text">RankAdaptor and QPruner were accepted to NAACL 2025.</span>
      </li>
      <li>
        <span class="news-date">2024-12-09</span>
        <span class="news-text">Dynamic Operator Optimization for Efficient Multi-Tenant LoRA Model Serving was accepted to AAAI 2025.</span>
      </li>
    </ul>
  </section>

  <section id="research-notes" class="home-section">
    <h1><span aria-hidden="true">📝</span> Notes</h1>

    <a class="note-index-row" href="{{ '/notes/damage-clock-negative-result/' | relative_url }}">
      <span class="note-index-date">2026-06-16</span>
      <span class="note-index-main">
        <strong>When a Better Clock Is Not a Better Sampler</strong>
        <span>A fixed-checkpoint consistency-model diagnostic where a post-hoc damage clock loses to the native skip rule.</span>
      </span>
      <span class="note-index-visual">
        <img src="{{ '/notes/damage-clock-negative-result/figures/fig_result_delta_revised.svg' | relative_url }}" alt="FID delta plot for the damage-clock diagnostic">
      </span>
    </a>
  </section>

  <section id="publications" class="home-section">
    <h1><span aria-hidden="true">📚</span> Publications</h1>

    <div class="publication-group">
      <h2>Post-training、模型发布与训练服务</h2>

      <div class="publication-list">
        <article class="publication-item">
          <img class="publication-thumb" src="{{ '/images/papers/scaling-peft-main.png' | relative_url }}" alt="Main figure for PEFT scaling">
          <div class="publication-body">
            <h3>On the Scaling of PEFT: Towards Million Personal Models of Trillion Parameters</h3>
            <p class="publication-authors">MindLab</p>
            <p class="pub-meta">Thesis / Core Contributor</p>
            <p class="pub-rank">
              <a href="https://huggingface.co/papers/2606.02437" target="_blank" rel="noopener">Ranked #2 on Hugging Face Daily Papers</a>
            </p>
            <p>
              面向 post-training 从单模型训练走向共享基座 + 海量个人 adapter 的趋势，提出 PEFT 的 Scale Up /
              Scale Down / Scale Out 视角；结合 1T base、百万 adapter 管理与 LoRA RL 实践，将 adapter 定位为个性化模型的持久状态与训练服务接口。
            </p>
            <p class="pub-buttons">
              <a href="https://arxiv.org/abs/2606.02437" target="_blank" rel="noopener">arXiv</a>
            </p>
          </div>
        </article>

        <article class="publication-item">
          <img class="publication-thumb" src="{{ '/images/papers/longstraw-main.png' | relative_url }}" alt="LongStraw execution path">
          <div class="publication-body">
            <h3>LongStraw: Long-Context RL Beyond 2M Tokens under a Fixed GPU Budget</h3>
            <p class="publication-authors"><strong>Changhai Zhou</strong>, Kieran Liu, Yuhua Zhou, Qian Qiao, Jun Gao, Harry Zhang, Irvine Lu, Nolan Ho, Lucian Li, Andrew Lei, Cleon Cheng, Steven Chiang, Yihang Zeng, Di Zhang, Rio Yang, Kaijie Chen, Andrew Chen, Pony Ma, Weizhong Zhang, Cheng Jin</p>
            <p class="pub-meta">Technical Report / 一作</p>
            <p class="pub-rank">
              <a href="https://huggingface.co/papers/2607.14952" target="_blank" rel="noopener">Ranked #1 on Hugging Face Daily Papers</a>
            </p>
            <p>
              面向百万 token 长上下文 RL 后训练在固定 GPU 预算下的显存瓶颈，LongStraw 对共享 prompt 进行一次无梯度 prefill，仅保留后续 response 所需的模型状态，并逐条重放 response 与累积梯度；在 Qwen3.6-27B 和 GLM-5.2 上验证 2M token 级执行路径。
            </p>
            <p class="pub-buttons">
              <a href="https://arxiv.org/abs/2607.14952" target="_blank" rel="noopener">arXiv</a>
              <a href="https://arxiv.org/pdf/2607.14952" target="_blank" rel="noopener">PDF</a>
            </p>
          </div>
        </article>

        <article class="publication-item">
          <img class="publication-thumb" src="{{ '/images/papers/macaron-v1-main.png' | relative_url }}" alt="Official Macaron-V1 benchmark across chat, agent, coding, and GenUI tasks">
          <div class="publication-body">
            <h3>Introducing Macaron-V1</h3>
            <p class="publication-authors">MindLab</p>
            <p class="pub-meta">Model Release / Core Contributor</p>
            <p>
              Macaron-V1 正式发布包含 748B Venti 与 35B Tall 两个变体，延续 Mixture-of-LoRA，以 L0 router 在
              Chat、Agent、Coding、GenUI 四类专家间选择；Venti 基于 GLM-5.2，Tall 基于 Qwen3.6-35B-A3B，并通过
              MinT + MindForge 对齐 production harness 下的工具使用、Coding 和 GenUI 工作流。
            </p>
            <p class="pub-buttons">
              <a href="https://macaron.im/mindlab/research/introducing-macaron-v1" target="_blank" rel="noopener">Project</a>
              <a href="https://huggingface.co/mindlab-research/Macaron-V1-Venti" target="_blank" rel="noopener">Venti</a>
              <a href="https://huggingface.co/mindlab-research/Macaron-V1-Tall" target="_blank" rel="noopener">Tall</a>
            </p>
          </div>
        </article>

        <article class="publication-item">
          <img class="publication-thumb" src="{{ '/images/papers/macaron-v1-preview-main.png' | relative_url }}" alt="Overview figure for Macaron-V1-Preview">
          <div class="publication-body">
            <h3>Macaron-V1-Preview: A 749B Personal Agent Model with Mixture of LoRA</h3>
            <p class="publication-authors">MindLab</p>
            <p class="pub-meta">Model Release / Core Contributor</p>
            <p>
              参与 Macaron-V1-Preview，面向 Agent 原生优化的 749B 开源模型；通过 MinT 与 Mix-of-LoRA 实现高效训推，引入
              R3 与 Harness Context Protocol 解决 RL、Agent 任务训练及 auto-research 中的训推/训服不一致，使模型在真实
              harness 上优化；在生活类 Agent 与 Openclaw 类 Agent 任务上超越 GPT-5.4 和 Claude Opus 4.7，并在 Coding
              Agent 类任务上取得开源模型 SOTA。
            </p>
            <p class="pub-buttons">
              <a href="https://macaron.im/mindlab/research/macaron-v1-preview" target="_blank" rel="noopener">Project</a>
            </p>
          </div>
        </article>

        <article class="publication-item">
          <img class="publication-thumb" src="{{ '/images/papers/mint-main.png' | relative_url }}" alt="Main figure for MinT infrastructure">
          <div class="publication-body">
            <h3>MinT: Managed Infrastructure for Training and Serving Millions of LLMs</h3>
            <p class="publication-authors">MindLab</p>
            <p class="pub-meta">Technical Report / Core Contributor</p>
            <p class="pub-rank">
              <a href="https://huggingface.co/papers/2605.13779" target="_blank" rel="noopener">Ranked #1 on Hugging Face Daily Papers</a>
            </p>
            <p>
              针对百万级 LoRA 从训练、版本、导出到上线的生命周期管理挑战，设计 shared-base + adapter revision 的托管基础设施；通过
              adapter-only handoff 与一致的训练/推理路径降低发版、回滚和服务成本。
            </p>
            <p class="pub-buttons">
              <a href="https://arxiv.org/abs/2605.13779" target="_blank" rel="noopener">arXiv</a>
            </p>
          </div>
        </article>

        <article class="publication-item">
          <img class="publication-thumb" src="{{ '/images/papers/minite-main.png' | relative_url }}" alt="Main figure for miniTE NVFP4 reinforcement learning">
          <div class="publication-body">
            <h3>miniTE: Diagnosing and Bridging the Execution Gap in Native NVFP4 Reinforcement Learning</h3>
            <p class="publication-authors">Zhen Li, Mingfa Feng, Yiming Zhang, Yang Yu, <strong>Changhai Zhou</strong>, Pengxiang Li, Dongkuan Wu, Congkai Xie, Hongxia Yang</p>
            <p class="pub-meta">Technical Report / Core Contributor</p>
            <p>
              面向大模型强化学习（RL）中原生 NVFP4 低比特训练与采样引擎跨引擎数值执行不一致导致的训练失稳问题，提出结合执行诊断、跨引擎数值对齐与高效原生 W4A4 GEMM 的轻量框架 miniTE；在 Qwen3-30B-A3B 长程 RL 上逼近 BF16 评测质量，并在单节点 B300 上实现相比 BF16 与 TE NVFP4 分别 1.39× 与 1.47× 的完整 learner 更新吞吐。
            </p>
            <p class="pub-buttons">
              <a href="https://arxiv.org/abs/2610.23928" target="_blank" rel="noopener">arXiv</a>
            </p>
          </div>
        </article>

        <article class="publication-item">
          <img class="publication-thumb" src="{{ '/images/papers/hse-main.png' | relative_url }}" alt="Main figure for Hierarchical Skill Evolution for Coding Agents">
          <div class="publication-body">
            <h3>Hierarchical Skill Evolution for Coding Agents</h3>
            <p class="publication-authors">Jun Gao, Yun Peng, <strong>Changhai Zhou</strong>, Yuhan Zhu, Xiangyu Zeng, Shiyang Zhang, Yuhua Zhou, Luozheng Qin, Qian Qiao, Xiaoteng Ma, Baian Chen, Weiyi Shang, Zhen Ming Jack Jiang, Lizhi Liao, Xiaoxue Ren</p>
            <p class="pub-meta">Technical Report / Core Contributor</p>
            <p>
              针对 Coding Agent 执行轨迹高度耦合特定代码仓库与任务上下文、难以直接提炼跨环境可迁移技能的问题，提出分层技能演化框架（HSE）；从原始代码轨迹中递进蒸馏过程化技能表示并持续演化复用，在不修改底层模型参数的前提下提升 Coding Agent 的跨仓库泛化效率。
            </p>
            <p class="pub-buttons">
              <a href="https://arxiv.org/abs/2610.35616" target="_blank" rel="noopener">arXiv</a>
              <a href="https://github.com/jungao1106/SKILL_EVO" target="_blank" rel="noopener">Code</a>
            </p>
          </div>
        </article>
      </div>
    </div>

    <div class="publication-group">
      <h2>LLM Serving 与推理加速</h2>

      <div class="publication-list">
        <article class="publication-item">
          <img class="publication-thumb" src="{{ '/images/papers/positions-not-facts-main.png' | relative_url }}" alt="Main figure for Positions Are Not Facts: The Mismatch Between KV Caches and Memory">
          <div class="publication-body">
            <h3>Positions Are Not Facts: The Mismatch Between KV Caches and Memory</h3>
            <p class="publication-authors"><strong>Changhai Zhou</strong>, Yuhua Zhou, Shiyang Zhang, Jun Gao, Zhen Li, Hua Wu, Hanchao Yu, Haifeng Wang</p>
            <p class="pub-meta">Technical Report / 一作</p>
            <p>
              针对长上下文与多轮交互中事实更新时直接掩码（masking）KV cache 旧位置与真实记忆更新之间的语义错位问题，系统对比整条记录掩码、被替换值掩码与删除重算三类机制；揭示位置掩码虽能增强新值偏好但会破坏跨位置绑定的完整上下文信息与历史可追溯性，阐明 KV cache 位置操作与事实级记忆更新之间的本质差异。
            </p>
            <p class="pub-buttons">
              <a href="https://arxiv.org/abs/2609.33759" target="_blank" rel="noopener">arXiv</a>
            </p>
          </div>
        </article>
        <article class="publication-item">
          <img class="publication-thumb" src="{{ '/images/papers/dynamic-operator-optimization-main.png' | relative_url }}" alt="Main figure for Dynamic Operator Optimization">
          <div class="publication-body">
            <h3>Dynamic Operator Optimization for Efficient Multi-Tenant LoRA Model Serving</h3>
            <p class="publication-authors"><strong>Changhai Zhou</strong>, Yuhua Zhou, Shiyang Zhang, Yibin Wang, Zekai Liu</p>
            <p class="pub-meta">AAAI 2025 / CCF-A / 一作</p>
            <p>
              针对多租户 LoRA serving 中 batch 形态、rank 组合和硬件特性动态变化导致 kernel 难以手工选择的问题，提出分层搜索空间与
              cost-model-guided evolutionary search，将 SGMV operator 从经验调参转化为可搜索、可迁移的系统优化问题。
            </p>
            <p class="pub-buttons">
              <a href="https://ojs.aaai.org/index.php/AAAI/article/view/34453" target="_blank" rel="noopener">Paper</a>
            </p>
          </div>
        </article>

        <article class="publication-item publication-item--text-only">
          <div class="publication-body">
            <h3>Making Activation Sparsity Executable in Grouped Low-Bit LLMs</h3>
            <p class="publication-authors"><strong>Changhai Zhou</strong> et al.</p>
            <p class="pub-meta">Preprint / 一作</p>
            <p>
              针对分组低比特 LLM 中激活稀疏理论可省算、实际难加速的落差，提出 group-aligned sparse decoding，结合校准式稀疏规划、在线残差选择与融合低比特算子，把稀疏性落到端到端 decode 吞吐提升。
            </p>
          </div>
        </article>

        <article class="publication-item publication-item--text-only">
          <div class="publication-body">
            <h3>Deputy: Accelerating Large Language Model Inference with Dynamic Low-Rank Substitution</h3>
            <p class="publication-authors">Yuhua Zhou*, Shichao Weng*, <strong>Changhai Zhou</strong>*, Yuhan Wu, Qian Qiao, Jun Gao, Fei Yang†, Aimin Pan†</p>
            <p class="pub-meta">ACL 2026 / CCF-A</p>
            <p>
              面向 token 级计算冗余和固定近似策略难以兼顾质量/速度的问题，提出动态低秩替代推理框架，让 attention/FFN 在 full /
              low-rank / skip 路径间自适应切换，并以 hybrid KV cache 支撑低开销决策。
            </p>
          </div>
        </article>
      </div>
    </div>

    <div class="publication-group">
      <h2>模型压缩与参数高效适配</h2>

      <div class="publication-list">
        <article class="publication-item">
          <img class="publication-thumb" src="{{ '/images/papers/llm-compression-global-rank-sparsity-main.png' | relative_url }}" alt="Main figure for Large Language Model Compression with Global Rank and Sparsity Optimization">
          <div class="publication-body">
            <h3>Large Language Model Compression with Global Rank and Sparsity Optimization</h3>
            <p class="publication-authors"><strong>Changhai Zhou</strong>, Qian Qiao, Yuhua Zhou, Yuxin Wu, Shichao Weng, Weizhong Zhang, Cheng Jin</p>
            <p class="pub-meta">ICLR 2026 / CCF-A / 一作</p>
            <p>
              针对 LLM 压缩中低秩与稀疏常被独立分配、忽略跨层冗余与二者交互的问题，提出 RPCA + Bernoulli global allocation
              两阶段框架；在全局预算下联合分配 rank 与 sparsity，兼顾可解释性与可落地性，为训练无关压缩提供更系统的层级分配范式。
            </p>
            <p class="pub-buttons">
              <a href="https://arxiv.org/abs/2505.03801" target="_blank" rel="noopener">arXiv</a>
            </p>
          </div>
        </article>

        <article class="publication-item">
          <img class="publication-thumb" src="{{ '/images/papers/qr-adaptor-mixed-precision-main.png' | relative_url }}" alt="Main figure for QR-Adaptor">
          <div class="publication-body">
            <h3>Balancing Fidelity and Plasticity: Aligning Mixed-Precision Fine-Tuning with Linguistic Hierarchies</h3>
            <p class="publication-authors"><strong>Changhai Zhou</strong>, Shiyang Zhang, Yuhua Zhou, Qian Qiao, Jun Gao, Shichao Weng, Weizhong Zhang, Cheng Jin</p>
            <p class="pub-meta">ACL 2026 / CCF-A / 一作</p>
            <p>
              针对 4-bit 微调中量化 fidelity 与 LoRA plasticity 相互耦合但常被分开调参的问题，提出 QR-Adaptor；从语言层级出发联合分配
              frozen weight bit-width 与 adapter rank，在固定显存预算下逼近 16-bit LoRA 基线，为低精度 PEFT 提供结构化分配依据。
            </p>
            <p class="pub-buttons">
              <a href="https://arxiv.org/abs/2505.03802" target="_blank" rel="noopener">arXiv</a>
            </p>
          </div>
        </article>

        <article class="publication-item">
          <img class="publication-thumb" src="{{ '/images/papers/autoqra-main.png' | relative_url }}" alt="Main figure for AutoQRA">
          <div class="publication-body">
            <h3>AutoQRA: Joint Optimization of Mixed-Precision Quantization and Low-rank Adapters for Efficient LLM Fine-Tuning</h3>
            <p class="publication-authors"><strong>Changhai Zhou</strong>, Shiyang Zhang, Yuhua Zhou, Qian Qiao, Jun Gao, Cheng Jin, Kaizhou Qin, Weizhong Zhang</p>
            <p class="pub-meta">ICML 2026 / CCF-A / 一作</p>
            <p>
              面对混合精度量化和 LoRA rank 组合空间巨大、人工规则难覆盖模型/任务差异的挑战，将每层 bit-width 与 rank 建模为联合离散搜索；用多保真进化搜索和信赖域贝叶斯优化降低搜索成本，给出自动化高效微调方案，减少从经验调参到部署可用之间的试错成本。
            </p>
            <p class="pub-buttons">
              <a href="https://arxiv.org/abs/2602.22268" target="_blank" rel="noopener">arXiv</a>
            </p>
          </div>
        </article>

        <article class="publication-item">
          <img class="publication-thumb" src="{{ '/images/papers/rankadaptor-main.png' | relative_url }}" alt="Main figure for RankAdaptor">
          <div class="publication-body">
            <h3>RankAdaptor: Hierarchical Dynamic Low-Rank Adaptation for Structural Pruned LLMs</h3>
            <p class="publication-authors"><strong>Changhai Zhou</strong>, Shijie Han, Lining Yang, Yuhua Zhou, Xu Cheng, Yibin Wang, Hongguang Li</p>
            <p class="pub-meta">NAACL 2025 / CCF-B / 一作</p>
            <p>
              针对结构化剪枝后 LLM 各层容量受损不均、统一 rank 难以恢复性能的问题，提出分层动态 rank 分配和性能建模；在离线元学习与在线增量更新之间折中，把剪枝后的恢复微调从均匀补偿推进到按层诊断和按需适配。
            </p>
            <p class="pub-buttons">
              <a href="https://arxiv.org/abs/2406.15734" target="_blank" rel="noopener">arXiv</a>
            </p>
          </div>
        </article>

        <article class="publication-item">
          <img class="publication-thumb" src="{{ '/images/papers/qpruner-main.png' | relative_url }}" alt="Main figure for QPruner">
          <div class="publication-body">
            <h3>QPruner: Probabilistic Decision Quantization for Structured Pruning in Large Language Models</h3>
            <p class="publication-authors"><strong>Changhai Zhou</strong>, Yuhua Zhou, Shijie Han, Qian Qiao, Hongguang Li</p>
            <p class="pub-meta">NAACL 2025 / CCF-B / 一作</p>
            <p>
              针对结构化剪枝进一步叠加量化时精度损失难预测的问题，将 layer-wise mixed precision 与 Bayesian refinement
              结合；把剪枝后模型的位宽分配从启发式选择转化为概率决策，使压缩率、显存和精度之间的取舍更可控，也更适合跨模型迁移。
            </p>
            <p class="pub-buttons">
              <a href="https://arxiv.org/abs/2412.11629" target="_blank" rel="noopener">arXiv</a>
            </p>
          </div>
        </article>

        <article class="publication-item">
          <img class="publication-thumb" src="{{ '/images/papers/bslora-main.png' | relative_url }}" alt="Main figure for BSLoRA">
          <div class="publication-body">
            <h3>BSLoRA: Enhancing the Parameter Efficiency of LoRA with Intra-Layer and Inter-Layer Sharing</h3>
            <p class="publication-authors">Yuhua Zhou*, Ruifeng Li*, <strong>Changhai Zhou</strong>, Fei Yang, Aimin Pan</p>
            <p class="pub-meta">ICML 2025 / CCF-A / 二作</p>
            <p>
              针对 LoRA 参数效率仍受层内/层间重复表达限制的问题，引入 intra-layer 与 inter-layer sharing 机制；在尽量保持适配能力的同时复用低秩参数，说明 adapter 本身也存在可压缩结构，为 LoRA 结构设计提供轻量改造方向。
            </p>
            <p class="pub-buttons">
              <a href="https://proceedings.mlr.press/v267/zhou25k.html" target="_blank" rel="noopener">PMLR</a>
            </p>
          </div>
        </article>

        <article class="publication-item publication-item--text-only">
          <div class="publication-body">
            <h3>LaRA: Layer-wise Rank Allocation for Efficient Fine-Tuning of Pruned Large Language Models</h3>
            <p class="publication-authors">Yuhua Zhou, <strong>Changhai Zhou</strong>, Shiyang Zhang, Fei Yang, Yi Zhang, Aimin Pan</p>
            <p class="pub-meta">IP&amp;M / 一区 top / 二作</p>
            <p>
              面向剪枝 LLM 微调预算有限、各层恢复需求差异大的问题，提出 layer-wise rank allocation；将有限 LoRA 参数投向更关键层，帮助剪枝模型在训练成本受限时更有效恢复能力，也为后续剪枝模型的 rank 分配研究提供早期实证依据。
            </p>
            <p class="pub-buttons">
              <a href="https://doi.org/10.1016/j.ipm.2025.104538" target="_blank" rel="noopener">DOI</a>
            </p>
          </div>
        </article>
      </div>
    </div>

    <div class="publication-group">
      <h2>多模态理解与生成</h2>

      <div class="publication-list">
        <article class="publication-item">
          <img class="publication-thumb" src="{{ '/images/papers/mjev-spatial-main.png' | relative_url }}" alt="Main figure for MJev-Spatial">
          <div class="publication-body">
            <h3>MJev-Spatial: System One Spatial Intelligence via Native Attention Matching</h3>
            <p class="publication-authors">Luozheng Qin*, Yuhan Zhu*, <strong>Changhai Zhou</strong>*†, Qian Qiao, Jun Gao, Yuhua Zhou, Harry Zhang, Xiangyu Zeng, Yuxuan Liu, Yuxin Lu, Kaijie Chen, Andrew Chen†, Pony Ma†</p>
            <p class="pub-meta">Technical Report / 共一・通讯</p>
            <p class="pub-rank">
              <a href="https://huggingface.co/papers/2610.22276" target="_blank" rel="noopener">Ranked #2 on Hugging Face Daily Papers</a>
            </p>
            <p>
              面向空间智能中选择题、数值估计与 2D 指点三类决策任务被自回归 VLM 低效逐 token 生成的问题，提出 System 1 多模态空间决策模型 MJev-Spatial；直接复用主干最后一层 full-attention 的原生预训练 Q/K 投影对候选集或由粗到细区间/网格打分，单次前向即可完成零答案 token 决策；结合教师强制多阶段单次前向训练与长度感知全局动态负载均衡将训练吞吐提升 30.8%，基于 12.3M 空间问答数据训练的 4B 模型在 12 项空间评测中取得 65.64% 最高总分（7/12 第一），推理速度较最快自回归基线与原模型分别提升 2.5× 与 5.6×。
            </p>
            <p class="pub-buttons">
              <a href="https://arxiv.org/abs/2610.22276" target="_blank" rel="noopener">arXiv</a>
              <a href="https://github.com/Fr0zenCrane/MJev-Spatial" target="_blank" rel="noopener">Code</a>
              <a href="https://huggingface.co/mindlab-research/MJev-Spatial-4B" target="_blank" rel="noopener">Model</a>
            </p>
          </div>
        </article>

        <article class="publication-item">
          <img class="publication-thumb" src="{{ '/images/papers/onestreamer-main.png' | relative_url }}" alt="Main figure for OneStreamer">
          <div class="publication-body">
            <h3>OneStreamer: Unifying Perception, Memory, and Proactive Response in Streaming Video Interaction</h3>
            <p class="publication-authors">Xiangyu Zeng*, Yuandong Yang*, Zhiqiu Zhang*, Yuhan Zhu*, Xinhao Li*, Qingyi Si*, Dingyu Yao, Changlian Ma, Haoran Chen, Xinyu Chen, Yansong Shi, Junhao Zhou, Yifei Li, Jun Zhang, Chuanyu Qin, Chenxu Yang, Xinlei Yu, Kun Ouyang, Yuchen Shao, Qianshan Wei, <strong>Changhai Zhou</strong>, Jun Gao, Jiaqi Wang, Limin Wang†</p>
            <p class="pub-meta">Technical Report / Core Contributor</p>
            <p class="pub-rank">
              <a href="https://huggingface.co/papers/2610.01762" target="_blank" rel="noopener">Ranked #2 on Hugging Face Daily Papers</a>
            </p>
            <p>
              针对流式视频交互中模型需在未知未来查询前留存高价值事实证据并及时主动响应的挑战，提出将无查询证据记录与任务响应统一到共享主动生成过程的 OneStreamer；结合主动分层字幕记忆（PHCM）、仅监督 27.5% 状态 token 的主动状态转移学习（PSTL）以及构建百万级流式视频交互数据集 OneStreamer-1M，4B 模型在全部 8 项流式视频理解基准上取得最优表现。
            </p>
            <p class="pub-buttons">
              <a href="https://mcg-nju.github.io/OneStreamer" target="_blank" rel="noopener">Project</a>
              <a href="https://arxiv.org/abs/2610.01762" target="_blank" rel="noopener">arXiv</a>
            </p>
          </div>
        </article>

        <article class="publication-item">
          <img class="publication-thumb" src="{{ '/images/papers/timelens2-main.png' | relative_url }}" alt="Main figure for TimeLens2">
          <div class="publication-body">
            <h3>TimeLens2: Generalist Video Temporal Grounding with Multimodal LLMs</h3>
            <p class="publication-authors">Yuhan Zhu*, Changlian Ma*, Xiangyu Zeng*, Xinhao Li*, Zhiqiu Zhang*, Songze Li, Jun Zhang, Tianxiang Jiang, Yuandong Yang, Ziang Yan, Zikang Wang, Xinyu Chen, Haoran Chen, Shaowei Zhang, <strong>Changhai Zhou</strong>, Limin Wang†</p>
            <p class="pub-meta">Technical Report / Core Contributor</p>
            <p class="pub-rank">
              <a href="https://huggingface.co/papers/2607.17423" target="_blank" rel="noopener">Ranked #3 on Hugging Face Daily Papers</a>
            </p>
            <p>
              面向通用视频时序定位（Video Temporal Grounding）中变基数证据区间集合预测与传统单遍标注、脆弱区间匹配奖励失配的问题，构建六阶段可验证多区间数据管线 TimeLens2-93K，并提出基于合并区间支撑集精确一维 Wasserstein 距离与 tIoU 互补的免匹配时序强化学习奖励；2B/4B/8B 模型在 7 个主流基准上较 Qwen3-VL 基座提升 13.0–18.1 mIoU，4B 与 8B 变体超越最高 397B 参数量的开源模型取得 SOTA。
            </p>
            <p class="pub-buttons">
              <a href="https://mcg-nju.github.io/TimeLens2" target="_blank" rel="noopener">Project</a>
              <a href="https://arxiv.org/abs/2607.17423" target="_blank" rel="noopener">arXiv</a>
              <a href="https://github.com/MCG-NJU/TimeLens2" target="_blank" rel="noopener">Code</a>
              <a href="https://huggingface.co/collections/MCG-NJU/timelens2" target="_blank" rel="noopener">Models &amp; Data</a>
            </p>
          </div>
        </article>

        <article class="publication-item">
          <img class="publication-thumb" src="{{ '/images/papers/glyphatlas-main.png' | relative_url }}" alt="Main figure for GlyphAtlas">
          <div class="publication-body">
            <h3>GlyphAtlas: Disentangling Stroke Detail from Layout for Scene Text Synthesis</h3>
            <p class="publication-authors">Luozheng Qin*, <strong>Changhai Zhou</strong>*, Yiyi Zhou†</p>
            <p class="pub-meta">Technical Report / 共一</p>
            <p>
              针对场景文字合成中传统字形图将字形分辨率与目标区域尺寸强绑定、导致小字与密集复杂文字笔画失真的问题，提出解耦空间布局锚点与高分辨率独立字形图集（Glyph Atlas）的生成框架 GlyphAtlas；通过图集锚定注意力（Atlas-Anchored Attention）按区域检索精细笔画并结合掩码加权流匹配训练，在小字、密集排版及零样本跨语种场景文字生成上取得领先表现。
            </p>
            <p class="pub-buttons">
              <a href="https://fr0zencrane.github.io/project-glyphatlas/" target="_blank" rel="noopener">Project</a>
              <a href="https://arxiv.org/abs/2611.20192" target="_blank" rel="noopener">arXiv</a>
              <a href="https://github.com/Fr0zenCrane/GlyphAtlas" target="_blank" rel="noopener">Code</a>
              <a href="https://huggingface.co/Fr0zencr4nE/GlyphAtlas" target="_blank" rel="noopener">Model</a>
              <a href="https://huggingface.co/datasets/Fr0zencr4nE/GlyphAtlas-Data-1.5M" target="_blank" rel="noopener">Dataset</a>
            </p>
          </div>
        </article>

        <article class="publication-item">
          <img class="publication-thumb" src="{{ '/images/papers/soulx-flashhead-main.png' | relative_url }}" alt="Main figure for SoulX-FlashHead">
          <div class="publication-body">
            <h3>SoulX-FlashHead: Oracle-guided Generation of Infinite Real-time Streaming Talking Heads</h3>
            <p class="publication-authors">Tan Yu, Qian Qiao, Le Shen, Ke Zhou, Jincheng Hu, Dian Sheng, Bo Hu, Haoming Qin, Jun Gao, <strong>Changhai Zhou</strong>, Shunshun Yin, Siyuan Liu</p>
            <p class="pub-meta">Technical Report / Core Contributor</p>
            <p>
              面向长时实时数字人生成中音频驱动、身份一致性与长序列漂移难以兼顾的问题，参与 1.3B streaming talking-head
              模型；结合 streaming-aware spatiotemporal pre-training、audio context caching 与 oracle-guided distillation，把多模态生成从离线短片段推进到低延迟连续交互场景。
            </p>
            <p class="pub-buttons">
              <a href="https://arxiv.org/abs/2602.07449" target="_blank" rel="noopener">arXiv</a>
            </p>
          </div>
        </article>

        <article class="publication-item">
          <img class="publication-thumb" src="{{ '/images/papers/object-coherence-main.png' | relative_url }}" alt="Main figure for Enhancing Object Coherence in Layout-to-Image Synthesis">
          <div class="publication-body">
            <h3>Enhancing Object Coherence in Layout-to-Image Synthesis</h3>
            <p class="publication-authors">Yibin Wang, <strong>Changhai Zhou</strong>, Honghui Xu</p>
            <p class="pub-meta">ICME 2025 / CCF-B / 二作</p>
            <p>
              针对 layout-to-image 中对象语义错配、局部形变和物理关系不一致的问题，结合全局语义融合与自相似一致性注意力；让布局约束更稳定地传递到扩散生成过程，提升可控多模态生成的对象一致性，服务于更可编辑、更可靠的视觉内容生成。
            </p>
            <p class="pub-buttons">
              <a href="https://arxiv.org/abs/2311.10522" target="_blank" rel="noopener">arXiv</a>
            </p>
          </div>
        </article>
      </div>
    </div>

    <div class="publication-group">
      <h2>评测与代码推理</h2>

      <div class="publication-list">
        <article class="publication-item">
          <img class="publication-thumb" src="{{ '/images/papers/core-benchmark-main.png' | relative_url }}" alt="Main figure for CoRE code reasoning benchmark">
          <div class="publication-body">
            <h3>CoRE: A Fine-Grained Code Reasoning Benchmark Beyond Output Prediction</h3>
            <p class="publication-authors">Jun Gao, Yun Peng, Qian Qiao, <strong>Changhai Zhou</strong>, Yuhua Zhou, Shiyang Zhang, Shichao Weng, Zhenchang Xing, Xiaoxue Ren</p>
            <p class="pub-meta">ACL 2026 / CCF-A</p>
            <p>
              针对代码推理评测过度依赖最终输出、难以区分真实推理与表面执行的问题，构建细粒度 benchmark；从实现不变性和过程透明性刻画模型行为，把评测从答案正确性推进到推理过程诊断，为代码 LLM 的训练迭代提供更可解释的信号。
            </p>
            <p class="pub-buttons">
              <a href="https://arxiv.org/abs/2604.25399" target="_blank" rel="noopener">arXiv</a>
            </p>
          </div>
        </article>
      </div>
    </div>
  </section>

  <section id="contact" class="home-section">
    <h1><span aria-hidden="true">✉️</span> Contact</h1>

    <p>
      Feel free to reach out by <a href="mailto:{{ site.author.email }}">email</a>. You can also find my publication
      list on <a href="{{ site.author.googlescholar }}" target="_blank" rel="noopener">Google Scholar</a> and code on
      <a href="https://github.com/changhaizhou98" target="_blank" rel="noopener">GitHub</a>.
    </p>
  </section>
</div>
