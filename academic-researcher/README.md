# 学术科研智能体技能使用指南 (academic-researcher README)

本指南旨在详细介绍全局部署的自定义技能 `academic-researcher` 的架构、核心能力以及如何高效地在日常科研中调用该技能。

---

## 📂 技能安装与目录结构

该技能已成功全局安装在 Antigravity 系统的配置路径下，并在 Obsidian Vault 中建立了镜像备份：
- **全局生效路径**：`C:\Users\Lenovo\.gemini\config\skills\academic-researcher\`
- **Obsidian 镜像**：`D:\griddycode-master\vault-czx\03-资源\Academic Agent-Skills\academic-researcher\`

### 目录文件结构
```
academic-researcher/
├── SKILL.md                 # 技能主逻辑文件（包含触发词定义与动态参考路由）
├── README.md                # 本使用说明文档
└── references/              # 三大核心科研子模块（原始精细 Prompt 规则体）
    ├── paper-write.md       # 学术论文撰写与 LaTeX 结构校验控制规范
    ├── literature-review.md # 无幻觉文献检索与故事线叙述规范
    └── ablation-planner.md  # 严谨消融实验控制变量设计规范
```

---

## 🌟 四大核心科研场景与使用示例

### 1. 论文撰写与 LaTeX 自动校验 (Paper Write)
- **核心逻辑**：强制要求在论文撰写前生成 `PAPER_PLAN.md` 并在其中声明 **Claims-Evidence 矩阵**。写完后会自动在终端运行 shell 脚本进行物理大小核对（单章 $\ge 500$ 字符，整篇 $\ge 5$ KB），不通过则拒绝结项并重写。
- **触发词推荐**：
  - *“帮我把这些实验数据写成 ICLR 的 LaTeX 论文格式。”*
  - *“根据这个大纲，用 LaTeX 帮我撰写 Introduction 章节。”*
  - *“帮我起草一篇 Word（.docx）格式的学术论文。”*

### 2. 无幻觉叙事性文献综述 (Literature Review)
- **核心逻辑**：引入多层引文校验链。当发现引文信息不全或涉嫌编造时，强制通过 DBLP/CrossRef API 检索，否则降级引用或剔除。此外，综述强调基于故事线（Storyline）叙述，而非流水账式的文献堆砌。
- **触发词推荐**：
  - *“帮我写一篇关于‘基于大语言模型的逆向工程分析’的文献综述。”*
  - *“我想调研一下 X 领域的最新进展，帮我整理相关文献并撰写综述。”*

### 3. 消融实验设计与控制 (Ablation Planner)
- **核心逻辑**：为您的系统设计严格的控制变量矩阵。通过去除、替换模块来推导系统的局部贡献，为论文的 Evaluation（评估）部分提供最坚实的逻辑保障。
- **触发词推荐**：
  - *“我提出了一个新的三阶段检测框架，帮我规划一下消融实验。”*
  - *“如何设计消融实验才能证明我加入的注意力机制在模型中是有效的？”*

### 4. 论文修改与审稿意见回复 (Rebuttal / Paper Refinement)
- **核心逻辑**：采用严谨、得体但论证有力的学术辩驳句式。针对审稿人的负面评价，帮您快速起草逐条对应的 Response 稿件，并提供补充实验的逻辑指导。
- **触发词推荐**：
  - *“收到审稿意见说实验对比不足，帮我写一封 Rebuttal 辩驳信。”*
  - *“润色一下这段论文，使其符合 Nature 级别期刊的表达习惯。”*

---

## ⛔ 自动化输出契约（Output Contract）说明

在执行“写论文”任务时，该技能将隐式激活**输出校验逻辑**。如果您要求哈基mi生成论文，哈基mi在对话结束前**必须**自动运行以下校验逻辑，确保生成的文档没有缩水：

| 校验项 | PDF (LaTeX) 模式标准 | Word (.docx) 模式标准 | 校验失败后果 |
| :--- | :--- | :--- | :--- |
| **主文档文件** | `paper/main.tex` 须存在且 $\ge 5$ KB | `paper/main.md` 须存在且 $\ge 5$ KB | 提示校验失败，哈基mi 必须拒绝结项并重新生成缺失部分 |
| **章节结构** | `paper/sections/` 目录下子文件 $\ge 3$ 个 | 无需拆分章节文件 | 同上 |

---

## 关联笔记
- [[Academic Agent_Skills_Index]]
- [[项目理解报告_Academic Agent智能体技能逆向分析_2026-07-14_1515_Antigravity_Gemini3.5flash]]
- [[Walkthrough交付报告_Academic Agent智能体技能逆向分析_2026-07-14_1515_Antigravity_Gemini3.5flash]]
