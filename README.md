# Modex MH Agent Decrypted Skills

This repository contains the decrypted agent skills (prompts, rules, and workflows) extracted from the Modex MH Agent system.

## 📂 Repository Structure

- `skills/`: Contains the **70 structured skill packages** (each package is a folder containing a `SKILL.md` file). Ready to be copied directly into your agent's customizations path.
- `academic-researcher/`: An integrated custom skill combining paper-write, literature-review, and ablation-planner into a single, unified workflow with progressive reference loading.

## 🚀 How to Install a Skill

To install any of these skills into your own agent environment:
1. Simply copy the desired skill folder from the `skills/` directory (e.g., `skills/ablation-planner`) into your AI assistant's skills directory:
   - *Global active path*: `C:\Users\[YourUsername]\.gemini\config\skills\`
   - *Project-specific path*: `.agents/skills/`
2. Restart or reload your AI assistant.
