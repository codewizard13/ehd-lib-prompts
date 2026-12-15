# Prompt: Generate Visual Web Design Specification Sheet

Create a comprehensive, visual specification document for [WEBSITE NAME/URL] that graphic learners can quickly scan and developers can use to rebuild the site exactly.

## Required Format & Structure

### 1. ASCII Site Map (Top of Document)
- Show visual layout hierarchy using boxes and text
- Include all major sections from header to footer
- Use simple characters: ┌─┐│└┘ for boxes

### 2. Color Palette Section
- List all colors with hex codes
- Use emoji/symbols to visually represent each color (🟣🔵⚪⬛)
- Group into: Primary Colors, Neutral Colors, Accent Colors
- Show where each color is used

### 3. Spacing Scale
- Display as visual diagram with boxes
- Show all spacing values (padding, margins, gaps)
- Include grid gaps and section spacing

### 4. Responsive Breakpoints
- Show desktop → mobile transformations visually
- Use arrows to indicate what changes
- List specific pixel breakpoints and what adjusts

### 5. Component Specifications
For each major component (Header, Hero, Cards, Gallery, CTA, Footer):

**Include:**
- ASCII visual structure diagram
- Container specifications (background, padding, positioning)
- Text hierarchy (sizes, weights, colors)
- Layout system (grid/flex specifications)
- Interactive states (default → hover with arrows)
- Exact measurements and styling details

**Visual Format:**
```
Component Name
═════════════
[ASCII diagram of component]

Specifications:
├─ Property: value
├─ Property: value
└─ Property: value
```

### 6. Typography System
- Font stack
- Size scale (all font sizes used)
- Text color mapping (which colors for which elements)
- Display as table or chart format

### 7. Interactive Effects Table
Create comparison table:
```
Element | Default State | Hover State | Transition
```

### 8. Grid Systems
- Visualize grid patterns with boxes
- Show `minmax()` values and auto-fit/fill behavior
- Illustrate responsive column adjustments

### 9. Layout Measurements
- Show container max-widths
- Padding/margin patterns
- Use box diagrams with measurements labeled

### 10. Content Inventory
- List all navigation items
- Count of each content type (projects, images, sections)
- Organize as checklist or numbered list

### 11. Implementation Checklist
Break into categories:
- [ ] Structure elements
- [ ] Styling requirements
- [ ] Interactive behaviors
- [ ] Responsive features
- [ ] Content to include

### 12. Key Concepts Box
Explain important technical decisions:
- Why certain values were chosen
- How grid systems work
- Performance considerations

### 13. Suggested Enhancements
List features not yet implemented but worth considering

## Critical Requirements

**Must Include:**
- ✅ Every color used (with hex codes)
- ✅ Every font size used (with breakpoint variations)
- ✅ All spacing values (padding, margin, gaps)
- ✅ Grid specifications (minmax values, gaps, columns)
- ✅ Hover/interaction states for ALL interactive elements
- ✅ Exact transition timings
- ✅ Border radius values
- ✅ Shadow specifications (with rgba values)
- ✅ Z-index values where applicable
- ✅ Image dimensions and object-fit properties
- ✅ Responsive breakpoints and what changes

**Visual Guidelines:**
- Use emojis/icons for quick visual scanning (🎨📏🎯✨)
- Create ASCII diagrams for layouts and components
- Use boxes, borders, and visual separators
- Show before/after states with arrows (→)
- Use tables for comparisons
- Include visual color indicators
- Add visual hierarchy with borders: ═══ ─── ···

**Organization:**
- Start with big picture (site map, colors, spacing)
- Progress to detailed components
- End with checklists and concepts
- Each section should be scannable in <10 seconds
- Use consistent formatting throughout

**Tone:**
- Technical but clear
- Precise measurements (not "large" but "2rem")
- No ambiguity (specify exact values)
- Include units (px, rem, %, vh, etc.)

## Analysis Instructions

1. **Fetch the website** (if URL provided) or analyze the design (if description provided)
2. **Identify all components** from top to bottom
3. **Extract all styling details**: colors, fonts, spacing, borders, shadows
4. **Document grid/layout systems** used
5. **Capture interaction states** (hover, active, focus)
6. **Note responsive behavior** at different breakpoints
7. **Create visual diagrams** for each major section
8. **Organize into scannable sections** with consistent formatting

## Output Format

Create a markdown document with:
- Clear section headers with emojis
- ASCII art diagrams
- Code blocks for technical specs
- Tables for comparisons
- Checklists for implementation
- Visual hierarchies with text borders

The final document should enable someone to:
1. Understand the site structure in 2 minutes by scanning
2. Rebuild the site exactly without seeing the original
3. Reference specific values quickly without searching

## Example Section Format

```markdown
## 🎨 COMPONENT NAME

### Visual Structure
[ASCII diagram here]

### Specifications

**Container:**
- 📦 Property: value
- 🎨 Property: value
- 📏 Property: value

**Element Details:**
├─ Subcomponent: specifications
├─ Subcomponent: specifications
└─ Subcomponent: specifications

### Interactive States
Default:          Hover:
[diagram]    →    [diagram]
```

---

**Remember:** The goal is to create a document that visual/graphic learners can scan quickly while containing every detail needed for exact recreation. Balance visual clarity with technical precision.