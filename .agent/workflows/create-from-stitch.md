---
description: Create a premium template using a Stitch design as the visual source.
---

# Create from Stitch Workflow

This workflow imports a visual design from Stitch and converts it into a marketplace-ready Next.js template.

1. **Ingest Design:**
   - Use `design-md` skill to analyze the provided Stitch Project URL/ID.
   - Generate a local `DESIGN.md` file capturing the design system.

2. **Activate Template Maestro:**
   - Run the agent with the imported `DESIGN.md` as the primary visual context.

3. **Reconcile & Map:**
   - Map Stitch colors/fonts/shapes to Tailwind configuration.
   - Override generic "Spatial Mode" with the specific Stitch atmosphere.

4. **Execute Build:**
   - Scaffold Next.js project.
   - Implement components matching the imported design philosophy.
   - Ensure all `MARKETPLACE_REQUIREMENTS` are still met.

**Trigger:**
`/create-from-stitch [Stitch Project URL or ID]`
