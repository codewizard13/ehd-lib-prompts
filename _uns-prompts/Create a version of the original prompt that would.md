<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Create a version of the original prompt that would output this simplified / tightened pr

Here’s a revised version of your **prompt template** that would produce the *tightened and bolded* PR message like the one above. It keeps your structure but clarifies tone, length, and formatting expectations so outputs are concise, visually scannable, and focused on key value:

***

## Simplified / Tightened Pull Request Prompt Template

**Instruction:**
Generate a **clear, concise, and reviewer-friendly pull request message** in **markdown**, following the structure and formatting rules below. The goal is to convey purpose and impact efficiently — tighten prose by roughly **50%** compared to typical verbose documentation PRs. Emphasize key elements with **bold** text for readability.

***

# Title

- Use an **imperative, ≤70-character summary** that concisely describes the change and its scope.
- Combine key modules, actions, and impact (e.g., `docs,refactor(products,property): unify taxonomy & add property index`).

***

# Description

- Begin with **one short paragraph** (2–3 sentences) summarizing the purpose, impact, and key outcomes.
- Use **bolding** to emphasize areas such as newly added sections, major improvements, or safety/security relevance.
- Follow with **4–5 concise bullets** summarizing major changes, keeping verbs strong and direct (Added, Removed, Updated, Refactored).

***

### Feature or Logical Section 1

*(Files: comma-separated list of related files in backticks)*

- Use 2–4 compact bullets describing main functional or structural changes.
- Focus on the *effect* or *purpose* of changes, not exhaustive file details.
- Combine related cleanups or structural updates under one bullet when appropriate.

***

### Feature or Logical Section 2

*(Files: related files)*

- Follow the same principles: short, powerful bullets that highlight the changes' intent.

***

### Additional Features or Sections

*(Files: related files)*

- Include only if there are distinct logical changes or added modules.
- Maintain the same concise, action-driven bullet format.

***

**Related Issues:**

- Use proper closing syntax (e.g., `Closes #123`) to link relevant issues.

***

⚠️ **Notes \& Caveats:**

- List **only 3–5 concise points** focusing on testing, merge order, or known limitations.
- Keep phrasing neutral, factual, and task-oriented (e.g., “Docs-only change,” “Verify renamed paths post-merge,” etc.).

***

**Tone Guidelines:**

- Write in a **tight, documentation-review tone** suited for senior reviewers.
- Avoid redundancy; focus on structural clarity, bold emphasis, and immediate scannability.
- Target 35–50% shorter output vs. a detailed changelog PR.

***

Would you like me to adapt this prompt further for **automated reuse** in a Git commit hook or **manual authoring** template (e.g., prefilled PR form for GitHub)?

