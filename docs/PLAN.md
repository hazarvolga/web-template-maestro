# Stitch Design Integration Plan

## Goal
Enable the **Template Factory** to accept "Stitch" designs (via `design-md` skill) as a primary source for template creation. This allows users to import a visual design directly into the factory workflow, bypassing generic "Spatial Mode" selection if desired.

## User Review Required
- **New Workflow:** `/create-from-stitch`
- **Agent Awareness:** Update `Template Maestro` to prioritize imported designs.

## Proposed Changes

### 1. New Workflow: Stitch to Template
- **File:** `02_WORKFLOWS/STITCH_TO_TEMPLATE.flow.md`
- **Steps:**
  1.  **Ingest:** Use `design-md` skill to analyze Stitch project URL/ID.
  2.  **Synthesize:** Create a project-specific `DESIGN.md`.
  3.  **Map:** Convert Stitch tokens (colors, radii, type) into factory constraints.
  4.  **Execute:** Trigger `template-maestro` with the imported context.

### 2. Agent Update: Template Maestro
- **File:** `01_AGENT_DEFINITION/TEMPLATE_MAESTRO.agent.md`
- **Change:** Add logic: "If `DESIGN.md` is provided from Stitch, use it as the source of truth."

### 3. Skill Configuration
- **Action:** Ensure `design-md` skill is accessible to the agent.

## Verification
- Verify the new workflow appears.
- Check that the agent instruction explicitly handles imported designs.
