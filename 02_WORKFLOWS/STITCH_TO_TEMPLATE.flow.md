# Stitch to Template Workflow

This workflow enables the automated creation of a template based on a Stitch design.

## Step 1: Design Ingestion
1. **Analyze Stitch Project:** Use `design-md` skill to read the provided Stitch URL or Project ID.
2. **Synthesize Design System:** Generate a `DESIGN.md` file in `04_ACTIVE_PROJECTS/[project-name]`.
   - Extract Color Palette.
   - Extract Typography Rules.
   - Extract Component Styling (Radii, Shadows).
   - Capture the "Atmosphere" description.

## Step 2: Factory Reconnaissance
1. **Activate Agent:** `template-maestro`
2. **Context Loading:**
   - Load `00_CORE_SYSTEM` (Standard rules).
   - Load `04_ACTIVE_PROJECTS/[project-name]/DESIGN.md` (Specific design overrides).

## Step 3: Design Reconciliation
1. **Override Spatial Mode:** The `DESIGN.md` atmosphere description replaces the standard "Spatial Mode" selection.
2. **Map Tokens:**
   - Stitch Colors -> Tailwind Config.
   - Stitch Fonts -> Next.js Font Config.
   - Stitch Radii -> Tailwind Border Radius.

## Step 4: Execution
1. **Scaffold Project:** Standard Next.js setup.
2. **Inject Design Tokens:** Apply the Synthesized Design System to `tailwind.config.ts`.
3. **Build Components:** Create components that match the visual descriptions in `DESIGN.md`.

## Step 5: Verification
1. **Visual Check:** Does the output match the "Vibe" described in `DESIGN.md`?
2. **Marketplace Check:** Ensure technical requirements (SEO, Performance) are still met effectively.
