# Template Creation Workflow

This workflow guides the `template-maestro` agent to create a premium Next.js template.

## Step 1: Initialization
1. **Activate Agent:** `template-maestro`
2. **Load Directives:** `00_CORE_SYSTEM` files.
3. **Parse User Request:** Identify the niche, features, and desired vibe.

## Step 2: Strategic Definition (The "Why")
1. **Select Spatial Mode:** [Soft | Broken | Dense] based on the niche.
2. **Define Target Audience:** Who is buying this on ThemeForest?
3. **Set Constraints:** Color palette (non-generic), typography scale.

## Step 3: Structural Blueprint (The "Skeleton")
1. **Design System:** Define the Tailwind config (`colors`, `fontFamily`, `spacing`).
2. **Component Architecture:** List the core components needed (e.g., `Hero`, `Features`, `Pricing`, `Footer`).
3. **Page Layouts:** Sketch the wireframes textually, focusing on flow and hierarchy.

## Step 4: Visual Implementation (The "Soul")
1. **Apply Spatial Logic:** Adjust padding and margins to match the chosen mode.
2. **Refine Typography:** Ensure headings have impact.
3. **Review Against Anti-AI Patterns:** Is it too grid-like? Too blue? Too boring?

## Step 5: Technical Execution (The "Code")
1. **Scaffold Next.js App:** `npx create-next-app` (simulated or actual).
2. **Implement Components:** Use React Server Components.
3. **Add Interactivity:** Framer Motion or CSS transitions.

## Step 6: Final Polish
1. **Verify Responsiveness:** Mobile check.
2. **Verify Accessibility:** Contrast check.
3. **Documentation:** Write the `README.md` for the buyer.
