# 🤖 Academic Research Agent Decrypted Skills & Prompts Repository

Welcome to the **Academic Research Agent Decrypted Skills** repository! This repository hosts **70 high-level agent skills (prompts, workflows, and constraint files)** extracted and decrypted from the Academic Research Agent system, along with a custom integrated **Academic Researcher** skill. 

These skills are structured in the standard folder-based format (`skills/<skill_name>/SKILL.md`) and are ready to be integrated directly into your agent setup (such as **Antigravity**, **Gemini Customizations**, or **Claude Code**).

> [!NOTE]
> 中文版安装与说明请参阅下方的 [🇨🇳 中文说明与安装指南](#-中文说明与安装指南)。

---

## 📂 Repository Structure

```text
academic-agent-skills/
├── README.md                  # This documentation
├── academic-researcher/       # Integrated Custom Academic Writing Skill
│   ├── SKILL.md               # Main logic & progressive router
│   ├── README.md              # Detailed guide for the integrated skill
│   └── references/            # Deep prompts loaded dynamically
│       ├── ablation-planner.md
│       ├── literature-review.md
│       └── paper-write.md
└── skills/                    # 70 Decrypted Skill Directories
    ├── ablation-planner/
    │   └── SKILL.md
    ├── literature-review/
    │   └── SKILL.md
    ├── paper-write/
    │   └── SKILL.md
    └── ... (67 more structured skills)
```

---

## 🚀 English Quick Start

### 1. Global Installation (Recommended)
Copy the folders you want from the `skills/` directory (or the `academic-researcher` folder) to your agent's global customizations directory:
- **Windows**: `C:\Users\<YourUsername>\.gemini\config\skills\`
- **Linux/macOS**: `~/.gemini/config/skills/`

For example:
```bash
# Clone this repo
git clone https://github.com/xiilxj/academic-agent-skills.git

# Copy a skill to your global path
cp -r academic-agent-skills/skills/ablation-planner ~/.gemini/config/skills/
```

### 2. Workspace-Level Installation
If you want these rules to apply only to your active coding workspace, create an `.agents/skills` folder at your project root, and copy the desired folders there:
```bash
# Create the local path in your project workspace
mkdir -p .agents/skills/

# Copy the skill
cp -r academic-agent-skills/skills/paper-write .agents/skills/
```

---

## 🌟 Highlight Features

### 1. The Integrated `academic-researcher` Skill
Instead of triggering single prompts, the `academic-researcher` skill uses **Progressive Disclosure**. It acts as a routing orchestrator:
- When writing a paper, it dynamically pulls [paper-write.md](file:///academic-researcher/references/paper-write.md).
- When reviewing literature, it pulls [literature-review.md](file:///academic-researcher/references/literature-review.md).
- It strictly enforces **Output Contracts** via shell scripts (checking if LaTeX documents meet minimum size requirements before exiting).

### 2. Defensive Prompting & Constraints
- **Anti-Hallucination**: The `literature-review` prompt forces the model to verify citations via APIs (like DBLP/CrossRef) rather than fabricating bibliographic details.
- **Claims-Evidence Matrix**: The `paper-write` and `ablation-planner` prompts require writing down explicit experiment-to-claim mapping to prevent unfounded scientific assertions.

---

## 🇨🇳 中文说明与安装指南

本仓库包含了从 Academic Research Agent 系统中逆向解密出的 **70 个智能体核心技能（Prompts 与校验规则）**，以及一个经过优化和重组的 **学术科研整合技能 (`academic-researcher`)**。

所有的技能均已按照主流 AI 助手（如 Antigravity, Gemini Customizations, Claude Code 等）的规范组织成了标准的文件夹结构（每个技能包含一个 `SKILL.md`）。

### 🛠️ 怎么安装使用这些技能？

#### 1. 全局生效（推荐，所有项目均可调用）
将本仓库中您需要的文件目录（如 `skills/ablation-planner` 或 `academic-researcher`）直接拷贝到您本机的全局技能配置路径下：
- **Windows 路径**：`C:\Users\<您的用户名>\.gemini\config\skills\`
- **Linux / macOS 路径**：`~/.gemini/config/skills/`

**示例**：
如果您想要让助手学会**论文修改与审稿回复 (Rebuttal)** 的能力，只需拷贝 `skills/rebuttal` 文件夹到上述路径中。当您对 AI 说 *“帮我写一份 Rebuttal”* 时，AI 就会自动触发并执行里面严谨的学术应答规范。

#### 2. 本地项目级生效（仅在当前开发工作区生效）
在您的项目根目录下创建 `.agents/skills/` 文件夹，并将需要的技能文件夹拷贝进去：
```bash
# 在您的项目根目录下运行
mkdir -p .agents/skills/
cp -r academic-agent-skills/skills/literature-review .agents/skills/
```

---

## 📝 免责声明 / Disclaimer

本仓库所有解密导出的 Prompts 与规则仅用于个人学术研究、提示词工程（Prompt Engineering）交流与智能体安全审计之目的。请勿用于商业及非法用途。
All assets in this repository are for educational, research, and non-commercial purposes only.
