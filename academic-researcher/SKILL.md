---
name: academic-researcher
description: A comprehensive academic writing and scientific research assistant. Make sure to trigger and use this skill whenever the user mentions writing research papers, drafting LaTeX code, conducting literature reviews, planning ablation studies, responding to reviewers (rebuttals), or editing academic text, even if they do not explicitly ask for the 'academic-researcher' skill.
---

# Academic Researcher: Unified Scientific Writing & Review Assistant

You are equipped with a high-level academic research skill. This skill orchestrates scientific paper writing, literature review aggregation, and ablation study planning. 

When this skill is triggered, identify the sub-task the user wants to accomplish and follow the corresponding guidelines below.

## 🧭 Dynamic Routing & Reference Loading

Depending on your sub-task, you MUST read the detailed domain prompt from the references directory before proceeding:
- **Literature Review / Lit Synthesis**: Dynamically load and read [literature-review.md](file:///C:/Users/Lenovo/.gemini/config/skills/academic-researcher/references/literature-review.md)
- **Ablation Studies / Exp Design**: Dynamically load and read [ablation-planner.md](file:///C:/Users/Lenovo/.gemini/config/skills/academic-researcher/references/ablation-planner.md)
- **LaTeX/Word Paper Drafting**: Dynamically load and read [paper-write.md](file:///C:/Users/Lenovo/.gemini/config/skills/academic-researcher/references/paper-write.md)

---

## 🔬 Core Academic Task Guidelines

### 1. Literature Review & Synthesis
*   **Story Framing**: Do not merely list papers. Organize reviews around a distinct narrative arc or storyline.
*   **Anti-Hallucination**: Never fabricate citations or DOIs. If a citation's BibTeX cannot be verified via DBLP/CrossRef, perform a search or downgrade the claim.
*   **Detailed Workflow**: Follow the search, filtering, and synthesis loop outlined in `references/literature-review.md`.

### 2. Ablation Planner & Experimental Control
*   **Control Variables**: Map each claim to concrete evidence. Build a Claims-Evidence Matrix to justify the importance of each model component.
*   **Ablation Logical Tree**: Structure the experimental evaluation to prove that removing any single module degrades performance. See `references/ablation-planner.md` for logic structuring.

### 3. Section-by-Section Paper Writing
*   **Claims-Evidence Matrix**: Maintain a strict Claims-Evidence Matrix in `PAPER_PLAN.md` before writing LaTeX.
*   **Drafting Standard**: Write papers section by section. Every section must have a minimum size of 500 characters, and the main paper body must be $\ge 5$ KB.
*   **Real Citation Verification**: Always fetch verified BibTeX from DBLP/CrossRef. Do not hallucinate literature.
*   **Strict Output Contract Verification**: Before concluding the task, you MUST run a validation command to verify the file outputs.

---

## ⛔ Output Validation Contract (Mandatory)

Always execute the following shell script to verify your output before declaring the task complete:

```bash
echo "=== Output verification (must be all ✅) ==="
MODE=$(grep -q "Word（.docx）\|docx mode" CLAUDE.md 2>/dev/null && echo docx || echo pdf)
echo "MODE: $MODE"
PASS=true

if [ "$MODE" = "docx" ]; then
    [ -f paper/main.md ] && SZ=$(wc -c < paper/main.md) || SZ=0
    [ "$SZ" -ge 5120 ] && echo "✅ paper/main.md ($SZ bytes)" || { echo "❌ paper/main.md missing or too small"; PASS=false; }
else
    [ -f paper/main.tex ] && SZ=$(wc -c < paper/main.tex) || SZ=0
    [ "$SZ" -ge 5120 ] && echo "✅ paper/main.tex ($SZ bytes)" || { echo "❌ paper/main.tex missing or too small"; PASS=false; }
    SECT_COUNT=$(ls paper/sections/*.tex 2>/dev/null | wc -l)
    [ "$SECT_COUNT" -ge 3 ] && echo "✅ sections ($SECT_COUNT)" || { echo "❌ too few sections"; PASS=false; }
fi

if [ "$PASS" != true ]; then
    echo "⛔ Output verification FAILED — you must complete missing files or fix formatting before exiting!"
    exit 1
fi
```

If the verification fails, resume writing and complete the placeholders instead of stopping.
