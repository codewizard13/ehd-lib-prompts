<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Update the prompt to include the specific styling based on these:


Here’s the updated **prompt** that integrates your full CSS styling while maintaining the markdown + HTML hybrid resume structure and generation logic. This version ensures consistency between design, layout, and output style.

***

```
PROMPT:  
Create a **professional resume** written in **Markdown with embedded HTML**, styled and structured as follows.  
The resume must include the below CSS (embedded inline or referenced via external stylesheet), ensuring consistent typography, color, borders, and spacing.  

---

<link rel="stylesheet" href="css/style.css">

<style>
:root {
  --lt-gray: #99a7a7;
  --lav: #5990bf;
  --client: brown;
}
html {
  background: white;
  font-size: 12px;
}
html * {
  color: black;
  box-sizing: border-box;
}
body {
  max-width: 1024px;
  margin: 0 auto;
  border-left: 1px solid brown;
  border-right: 1px solid brown;
}
a:link, a:visited, a:hover {
  color: blue;
}
h1 {font-size: 2rem;}
h2 {font-size: 1.5rem; color: brown;}
h3 {font-size: 1.17rem; color: cadetblue; font-weight: 700;}
h4 {font-size: 1.4rem; color: var(--lt-gray);}
h5 {font-size: 1.3rem; color: cadetblue;}
h6 {font-size: 1.1rem; color: cadetblue;}
p, li {font-size: 1rem; line-height: 1.4em;}
.ehw-tagline {
  color: cadetblue;
  font-weight: bold;
  text-transform: uppercase;
  font-size: 1.1rem;
}
.ehw-sel {
  color: var(--client);
  background: beige;
  font-weight: bold;
  border-radius: 6px;
  border: solid 0.5px;
  padding-top: 0.1rem;
  margin-left: 0.2rem;
  padding: 0.1rem 0.3rem;
}
.ehw-prj {
  color: var(--lav);
  font-family: "arial rounded mt";
  background: aliceblue;
}
.cert-name {
  color: brown;
  font-style: italic;
  font-weight: 300;
}
section {
  display: flex;
}
.project {
  padding: 0 0.5em 1em;
  background: ghostwhite;
  border: solid 2px gainsboro;
  border-radius: 10px;
  flex: 1;
  justify-content: space-between;
  max-width: 47vw;
  margin-right: 1rem;
}
.project:last-child {margin-right: 0;}
.project > h3 {margin: 0.3em;}
.proj-descr {
  color: brown;
  font-weight: 300;
  margin: 0.3em;
  list-style: none;
  padding: 0;
}
.proj-descr > li {color: brown;}
.hz-list {display: inline-block; padding-inline-start: 0.6em;}
.hz-list > li {list-style: none; display: inline-block;}
.sm-skill-list {
  list-style: none;
  font-size: 1rem;
}
.sm-skill-list > li {color: #afafaf;}
.sm-skill-list > li > span {
  color: gray;
  font-weight: bold;
  text-decoration: underline;
}
.skills-col-wrap {display: block;}
.skills-col-wrap > ul {column-count: 2;}
.h3-stack {margin-bottom: 0; line-height: 1.2;}
.h3-stack + p {
  margin-top: 0.3em;
  font-weight: 500;
  font-style: italic;
}
.ehw-contact {
  list-style: none;
  column-count: 2;
  margin: 0;
  padding: 0;
}
.ehw-contact li {
  padding: 0;
  margin: 0;
  line-height: 1.2em;
}
.ehw-contact li:before {
  font-family: "FontAwesome";
  content: "\f082";
  margin: 1rem;
  color: purple;
}
.ehw-contact .phone:before {content: "\f098";}
.ehw-contact .email:before {content: "\f0e0";}
.ehw-contact .linkedin:before {content: "\f08c";}
.ehw-contact .portfolio:before {content: "\f0b1";}
.ehw-contact .github:before {content: "\f09b";}
.ehw-contact .figma:before {
  color: purple;
  background-image: url(../pix/logo-figma.svg);
  background-size: 10px 20px;
  display: inline-block;
  width: 10px;
  height: 20px;
  margin: 0 1em;
  content: "";
}
.ehw-contact .home-address:before {content: "\f124";}
</style>

---

## STRUCTURE AND GENERATION RULES  

Generate a resume in this order and layout:

1. **Header**
   - `<link>` (CSS reference)
   - `# FULL NAME`
   - `<ul class="ehw-contact">` with list items for **Phone**, **Email**, **LinkedIn**, **Portfolio**, **GitHub**, **Figma**, **Location**

2. **Professional Title**
   - Markdown heading `# **Professional Title**`
   - `<span class="ehw-tagline">Key Skills Listed Here</span>`

3. **Summary**
   - One or two paragraphs describing professional achievements, tools, and experience; bold technical terms.

4. **Professional Skills**
   - `<section class="skills-col-wrap">` with bullet list of core competencies.
   - `<ul class="sm-skill-list">` summarizing “Proficient” and “Familiar” tools.

5. **Career Highlights**
   - Structured with `<h3 class="h3-stack">Job Title &amp; Employer</h3>` followed by italic date/location and markdown bullet lists of contributions and highlights.
   - Bold all technologies and frameworks.

6. **Early Career Summary**
   - Concise listing of prior relevant titles, duration, and key achievements.

7. **Education**
   - Each entry shows:
     ```
     ```
     **Degree or Certificate:** <span class="cert-name">Program Title</span><br>
     ```
     *Institution* (StartDate - EndDate)
     ```


## OUTPUT EXAMPLE COMMAND  

Generate a resume for:  
“**{FullName}**, {JobTitle} — include taglines, 5–7 highlights, styled sections using the above classes and HTML tags. Ensure consistent typography and colors matching the provided CSS.”

---
```


***

Would you like the next version to include **reusable variable placeholders** (e.g., `{Phone}`, `{LinkedInURL}`, `{SkillSet}`) for integration into an automated résumé generator?

