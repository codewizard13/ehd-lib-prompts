<!-- 🔗 Custom Stylesheet -->
<link rel="stylesheet" href="./_css/main.css">

<!-- 🖼️ Site Logo -->

![Site Logo](/_pix/logos/logo-ehd-lib-prompts-h32.png)

# Prompt Library: ehd-lib-prompts 🧠

> A single, version-controlled archive of my AI prompts, organized so I can find a close match, copy it, and tweak it like a template instead of starting from scratch.

---

## Quick Info 📋

| Attribute         | Details                                             |
| ----------------- | --------------------------------------------------- |
| **Repository**    | `ehd-lib-prompts`                                   |
| **Type**          | Personal Library / Prompt Archive                   |
| **Owner**         | Eric L. Hepperle                                    |
| **Purpose**       | Backup, manage, and reuse prompts from one location |
| **Format**        | Markdown (`.md`) prompt files with front matter     |
| **Primary Use**   | Template-based prompt creation                      |
| **Status**        | 🚧 Scaffold – migration in progress                 |
| **Date Created**  | 2026-12-14                                          |
| **Last Updated**  | 2026-12-15                                          |
| **Total Prompts** | TBD                                                 |

---

## Overview 🎯

Over time, my prompts have ended up scattered across hundreds of folders, repos, and drives. That makes them hard to find, easy to lose, and slow to reuse.

**`ehd-lib-prompts`** consolidates them into one searchable library. Each prompt is stored as a standalone file with consistent metadata, so I can:

- **Back up** every prompt in a safe, versioned location
- **Find** a similar prompt quickly by category or tag
- **Reuse** it as a template and modify only what changes
- **Track** how a prompt evolves over time through Git history

---

## Core Goals 💼

1. **Single Source of Truth** – One repo instead of many scattered locations
2. **Template-First Workflow** – Start from a proven prompt, then adapt it
3. **Consistent Structure** – Same file format and metadata for every prompt
4. **Easy Discovery** – Categories, tags, and an index for fast lookup
5. **Version History** – Use Git to see what changed and why
6. **Portability** – Plain-text files that work with any AI tool

---

## Getting Started 🚀

### Prerequisites

- Git installed
- A GitHub account with access to this repo
- A text editor (e.g., Visual Studio Code)

### How to Use This Library

- **Location:** Prompts live in [prompts/](/prompts/), grouped by category
- **Templates:** Start from [\_templates/](/_templates/) when writing a new prompt
- **Index:** Browse the [Prompt Catalog](#prompt-catalog-📖) below to find a close match
- **Workflow:** Find → Copy → Modify → Save as new file → Commit

### Quick Workflow

```bash
git clone [https://github.com/](https://github.com/)[your-username]/ehd-lib-prompts.git
cd ehd-lib-prompts
cp prompts/[category]/[similar-prompt].md prompts/[category]/[new-prompt].md
```

### Prompt Writing Tips

- Search the catalog before writing a new prompt from scratch
- Keep one prompt per file with a clear, descriptive name
- Use `[PLACEHOLDERS]` for the parts that change each time
- Record the intended model/tool and any known quirks
- Commit small and often, with meaningful messages

---

## 🏷️ Tags

`Prompts` `Prompt Engineering` `Templates` `AI Workflows` `Archive` `Backup` `Documentation` `Productivity` `Reusable Assets` `Markdown` `Version Control` `Personal Library`

---

## Technologies & Tools 🛠️

<img align="left" alt="Markdown" title="Markdown" width="26px" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/markdown/markdown-original.svg" style="padding-right:10px;" />
<img align="left" alt="Git" title="Git" width="26px" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/git/git-original.svg" style="padding-right:10px;" />
<img align="left" alt="GitHub" title="GitHub" width="26px" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/github/github-original.svg" style="padding-right:10px;" />
<img align="left" alt="VS Code" title="VS Code" width="26px" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vscode/vscode-original.svg" style="padding-right:10px;" />

<br><br>

**Format:** Markdown, YAML front matter  
**Version Control:** Git / GitHub  
**Editor:** Visual Studio Code  
**Target AI Tools:** [List tools, e.g., TBD]

---

## Repository Structure 📂

> Proposed layout. Adjust once the real contents are migrated.

```text
├───prompts
│   ├───coding
│   ├───writing
│   ├───research
│   ├───documentation
│   ├───web_design
│   ├───automation
│   └───misc
├───_templates
│   ├───prompt_template.md
│   └───system_prompt_template.md
├───_css
├───_pix
│   ├───logos
│   └───screenshots
├───_ref
│   ├───naming_conventions.md
│   ├───tag_list.md
│   └───prompt_patterns
├───_tools
├───_imports
├───_uns-prompts // unsorted prompt files
└───_archive

```

---

## Prompt File Format 🧩

Each prompt file starts with front matter so it can be indexed and searched consistently.

```markdown
---

title: "[Prompt Title]"
category: "[category]"
tags: [tag1, tag2]
model: "[target model/tool]"
version: 1.0
created: YYYY-MM-DD
updated: YYYY-MM-DD
source: "[original location / project]"
status: draft | active | deprecated

---

## Purpose

[What this prompt is for]

## Prompt

[The full prompt text with [PLACEHOLDERS]]

## Variables

| Placeholder | Description | Example |
| ----------- | ----------- | ------- |
| [NAME]      | TBD         | TBD     |

## Notes

[Tips, known issues, sample outputs]
```

### Naming Convention

`category__short-description__v1.md`, for example `documentation__readme-scaffold__v1.md`

---

## Prompt Catalog 📖

### Coding

| Prompt                                             | Description | Model | Status |
| -------------------------------------------------- | ----------- | ----- | ------ |
| [Example Prompt](prompts/coding/example-prompt.md) | TBD         | TBD   | —      |

### Writing

| Prompt                                              | Description | Model | Status |
| --------------------------------------------------- | ----------- | ----- | ------ |
| [Example Prompt](prompts/writing/example-prompt.md) | TBD         | TBD   | —      |

### Research

| Prompt                                               | Description | Model | Status |
| ---------------------------------------------------- | ----------- | ----- | ------ |
| [Example Prompt](prompts/research/example-prompt.md) | TBD         | TBD   | —      |

### Documentation

| Prompt                                                    | Description | Model | Status |
| --------------------------------------------------------- | ----------- | ----- | ------ |
| [Example Prompt](prompts/documentation/example-prompt.md) | TBD         | TBD   | —      |

**Total: TBD Prompts | Last Catalog Update: TBD**

---

## Migration Plan 🔄

Prompts are being consolidated from multiple locations:

| Source Location     | Type    | Status |
| ------------------- | ------- | ------ |
| [Local folders]     | Files   | —      |
| [Other repos]       | Git     | —      |
| [External drives]   | Files   | —      |
| [Cloud drives]      | Files   | —      |
| [AI chat histories] | Exports | —      |

---

## External Resources 🌍

- [GitHub Docs](https://docs.github.com)
- [Markdown Guide](https://www.markdownguide.org)
- [Prompt engineering guides – TBD]
- [Model provider documentation – TBD]

---

## Acknowledgements 🙏

Thanks to the tools and communities that make prompt work easier: [list TBD].

---

## Caveats ⚠️

- Prompts may behave differently across models and versions; note the target model in each file
- Remove API keys, personal data, and client details before committing
- If the repo is public, review each prompt for sensitive content first
- Some prompts may depend on external context or files not stored here
- Catalog tables are maintained by hand and may lag behind the folder contents

---

## License 📝

This repository contains personal prompts and notes created by Eric L. Hepperle.  
License: [TBD – e.g., All Rights Reserved / MIT / CC BY 4.0]

---

## Contributors

Maintained by: **Eric L. Hepperle**  
Project: `ehd-lib-prompts`

---

## Prompt Status Tracking 📋

Mark each prompt's status as:

- **Active** – Tested and ready to reuse
- **Draft** – Work in progress
- **Deprecated** – Replaced or no longer useful
- **—** – Not yet reviewed

---

## Notes for Future Updates

- [ ] Create folder structure and category folders
- [ ] Add `_templates/prompt_template.md`
- [ ] Inventory all source folders, repos, and drives
- [ ] Migrate prompts in batches by source
- [ ] Add front matter to every migrated prompt
- [ ] Define the final tag list and naming conventions
- [ ] Build an auto-generated catalog/index script
- [ ] Decide on public vs. private visibility and license
- [ ] Remove duplicates and mark deprecated prompts



---


## Notes to be integrated in future updates
- `_uns-prompts/` is the initial landing place for prompts being migrated from somewhere else
- `_templates/` is where prompt templates/scaffolds are. These are starter prompt files, sort of fill-in-the blank