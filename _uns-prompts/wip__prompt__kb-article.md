Create a wiki-style kb in the given template format with the given source content with these requirements (this one should be a guide based on the given case study -- include all the topics covered):

12/29/25 Requirements:

- CONTENT: If 'CONTEXT' section exists below, use it. Otherwise Use the full previous chat as the context.
- Ensure everything is validated as accurate against today's date
- Do not use any JavaScript in the resulting markdown document -- only markdown, inline CSS, and HTML are allowed
- Create a working TOC that is collapsible and doesn't use any JavaScript (is there a native HTML tag as of today that does this?)
- Indent the TOC appropriately
- All bullets must be hyphen bullets only
- Reorganize content for better logical flow
- Ensure  the first instance of every plugin, theme name, proper name, website name in body text is hyperlinked and bolded
- Expand the Overview/intro section -- use bolding of key concepts to draw readers eye
- Wherever a required image is missing use placeholder url from placehold.co (placeholder.com is obsolete) instead (except preserve the site logo image as-is)
- Create a robust references section categorized by topic with each bullet under a given subtopic having an appropriate hyperlink and optional text description
- Assume every detail or piece of information is critical, organize it logically and seamlessly into the resulting doc. Do not exclude anything, but ensure everything is deduplicated

Template format:

<!-- 🔗 Custom Stylesheet -->
<link rel="stylesheet" href="../../_css/main.css">
<!-- 🖼️ Site Logo -->
![Site Logo](/_pix/logos/logo-ehw-kb.svg){height=32}

<!-- 📝 Title -->

# HOW-TO: 📘 TOPIC: Title_Case_Title

**Version:** 1.0

> Optimized for: VSCode on Windows 11 + Git Bash (SSH)

<!-- 🧭 Navigation -->

### 🏚️ Home | 📁 [CATEGORY <SOP, HOW-TO, etc.

<!-- 👤 Metadata -->
| **Author**: | Eric L. Hepperle |
| :-- | :-- |
| **Date Created**: | YYYY-MM-DD |
| **Date Updated**: | -- |
| **AI Assistant**: | (if applicable, else blank) |


---

<!-- SECTION: Tags for short related (1-3 word phrase per tag) concepts (long titled articles belong in the References / See Also section above) -->
<section id="sec-tags">


## Tags:


- Topic2
- Topic2
- Topic3



</section>

---

<!-- 🔍 Content Section Heading -->

## 📌 Overview

// ADD_CONTENT

---

<!-- 📚 References (Optional) -->

## 📚 References / See Also

- Placeholder 1
- Placeholder 2

---

## ✅ Revision History

| Version | Date | Author | Changes Made |
| :-- | :-- | :-- | :-- |
| 1.00 | YYYY-MM-DD | Eric L. Hepperle | Initial draft created |
| 1.01 | -- | -- | -- |

etc...

---