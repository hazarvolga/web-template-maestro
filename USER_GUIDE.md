# Template Factory User Guide 🏭

Welcome to your **Avant-Garde Template Factory**. This workspace is configured to reject generic AI designs and produce premium, marketplace-ready Next.js templates.

## 🧠 The Core Philosophy
This system is not just a code generator; it is an **Editorial Design Engine**.
- **Anti-AI:** It actively avoids "safe," generic SaaS patterns (bento grids, blue gradients, standard sidebars).
- **Spatial:** It thinks in "modes" (Soft, Broken, Dense) rather than "pages."
- **Commercial:** It targets ThemeForest/TemplateMonster quality standards.

---

## 🛠️ Workflows

### 1. `/create-template` (The "Clean Slate" Method)
Use this when you have a niche in mind but want the factory to handle the creative direction.

**How it works:**
1. You provide a niche and target audience.
2. The system selects a **Spatial Mode**.
3. It builds a design system (colors, type, spacing) from scratch.
4. It scaffolds the Next.js app and components.

### 2. `/create-from-stitch` (The "Import" Method)
Use this when you have a specific visual vibe in a Stitch project that you want to clone.

**How it works:**
1. You provide a Stitch Project URL.
2. The system **analyzes** the Stitch design (colors, radii, atmosphere).
3. It **overrides** the factory's default modes with your specific design.
4. It builds a template that looks exactly like your Stitch idea but is structured for marketplace sales.

---

## 📋 Example Prompts

### For `/create-template`

**The "High-End Agency" Request:**
```
/create-template
Niche: Digital Creative Agency
Target: Awwwards-style portfolio for high-ticket agencies.
Vibe: Unexpected, bold typography, extreme asymmetry.
Spatial Mode: Broken Organic
Commercial Feature: Case Study CMS integration.
```

**The "SaaS Disrupter" Request:**
```
/create-template
Niche: AI Analytics Dashboard
Target: Enterprise FinTech.
Vibe: Dense but breathable, monospace data, dark mode only.
Spatial Mode: Dense Organic
Forbidden: No standard left-sidebars. Use a command palette navigation.
Commercial Feature: Data visualization library included.
```

**The "Lifestyle Brand" Request:**
```
/create-template
Niche: Sustainable Skincare E-commerce
Target: luxury wellness brands.
Vibe: Soft, pastel, rounded, lots of white space.
Spatial Mode: Soft Organic
Commercial Feature: Shopify integration ready.
```

### For `/create-from-stitch`

**The "Vision realized" Request:**
```
/create-from-stitch
URL: https://stitch.withgoogle.com/project/123456...
Context: This is a neo-brutalist blog template.
Market: ThemeForest Blog Category.
Requirement: Make sure the typography scale matches the Stitch project exactly.
```

---

## 🚫 What to Avoid (The "Anti-Patterns")

The system will fight you if you ask for:
- "A standard dashboard with a sidebar."
- "A clean blue corporate website."
- "A simple card grid layout."

**Instead, ask for:**
- "A command-center interface with HUD elements."
- "A typographic-led corporate identity with deep forest greens."
- "A masonry layout with overlapping tiles."
