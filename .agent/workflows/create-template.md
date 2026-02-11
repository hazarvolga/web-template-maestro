---
description: Create a premium Next.js template using the Template Maestro system.
---

# Create Template Workflow

This workflow automates the creation of a new, market-ready Next.js template.

1. **Analyze Request:**
   Understand the user's desired niche (e.g., "Corporate", "Portfolio", "SaaS").

2. **Activate Template Maestro:**
   Run the `template-maestro` agent to handle the design and code generation.

3. **Define Strategy:**
   - **Market:** ThemeForest / TemplateMonster
   - **Spatial Mode:** Select based on the request (Soft/Broken/Dense).
   - **Design Intelligence:** Enforce "Anti-AI" patterns.

4. **Execute Design Phase:**
   - Create `tailwind.config.ts` with a custom, premium color palette.
   - Define typography tokens.
   - Plan the component library.

5. **Execute Implementation Phase:**
   - Scaffold the Next.js project structure.
   - Implement core components.
   - Build the requested pages.

6. **Verify and Document:**
   - Check against `MARKETPLACE_REQUIREMENTS.md`.
   - Generate `README.md` with installation instructions.

**Trigger:**
`/create-template [niche] [style-preference]`
