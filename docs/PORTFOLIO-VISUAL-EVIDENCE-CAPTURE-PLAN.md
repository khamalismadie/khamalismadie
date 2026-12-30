# Portfolio Visual & Evidence Capture Plan

> Capture assets from the current, reproducible build. This is an execution checklist, not a claim that screenshots, recordings, or tests have already been produced.

## Portfolio-wide asset standard

### Screenshots
- Capture at 1440×900 desktop and 390×844 mobile where the interface supports both.
- Use a clean browser profile and realistic demo data with no personal information, API keys, tokens, private repository names, or customer data.
- Capture the product itself, not only a landing page or code editor.
- Keep screenshots unaltered except for cropping and compression. Do not fabricate UI states or metrics.
- Use descriptive filenames: `project-01-overview-desktop.webp`, `project-02-feature-mobile.webp`, etc.
- Add meaningful alt text and a short caption explaining what the image proves.

### Demo recordings
- Target 45–75 seconds per project.
- Start with the user problem, show one complete workflow, then end with the technical differentiator.
- Hide browser bookmarks, account identifiers, environment variables, terminal secrets, and unrelated tabs.
- Record only behavior that works in the build being shown.
- Include captions or a short transcript for accessibility.

### Evidence bundle
For each project, collect:
1. Two or three screenshots of implemented functionality.
2. One short demo recording.
3. Repository and relevant documentation links.
4. A short validation note: exact command, date, and observed result.
5. A status note distinguishing shipped, experimental, planned, and production-deployed work.

---

## 1. Ideabank

**Documented product scope:** visual mindmap, idea connections and relationship types, AI expand/connect/summarize, search, tags, and export. The README marks the MVP, V1, and V2 feature groups complete; authentication and collaboration are planned.

### Capture list
- [ ] **Hero:** mindmap workspace with a meaningful sample idea tree and visible connections.
- [ ] **Interaction:** create an idea, connect it to another idea, and show the relationship in the graph.
- [ ] **AI workflow:** show one AI expand, connect, or summarize action using safe sample content. If the live AI provider is unavailable, do not imply a real model response; label mock mode clearly.
- [ ] **Organization:** show search or tag filtering.
- [ ] **Export:** show an actual export result if the current build supports it.

### Demo sequence (about 60 seconds)
1. Introduce the problem of disconnected notes.
2. Create a root idea and two related concepts.
3. Connect concepts and open one idea's details.
4. Demonstrate one verified AI or organization feature.
5. Close with the graph and explain the stack: Next.js, React Flow, TypeScript, Prisma, PostgreSQL.

### Validation to record
Run the repository's documented checks in a clean environment. Record the exact commands and actual pass/fail results; do not copy status from an old run.

---

## 2. Component Atlas

**Documented product scope:** repository scanning, interactive dependency graph, component search, dependency highlighting, component details, and background scanning. Re-render heatmap, bundle-size analysis, and AI recommendations are explicitly marked “coming soon” in the README.

### Capture list
- [ ] **Hero:** completed scan rendered as an interactive dependency graph.
- [ ] **Interaction:** select a component and show connected ancestors/descendants.
- [ ] **Details:** show component file path, props, export type, line count, imports, and imported-by data if available in the current build.
- [ ] **Search:** find a component by name or path.
- [ ] **API evidence:** optional screenshot of the FastAPI docs or a successful scan request, with private tokens hidden.

### Demo sequence (about 50 seconds)
1. Explain the difficulty of understanding component relationships in a React repository.
2. Start or open a completed scan.
3. Search for a component.
4. Select a graph node and inspect connected dependencies.
5. Open component details.
6. Close with the architecture: Next.js, D3.js, FastAPI, and TypeScript parser.

### Accuracy guardrail
Do not show or describe re-render heatmaps, bundle-size analysis, or AI optimization recommendations as implemented until they are completed and demonstrable. If they appear in mockups, label them as planned concepts.

---

## 3. Tiny Planet Factory

**Documented release distinction:** repository README states that `main` is v0.21.0 and not deployed, while the production site remains v0.16.0. Keep these separate in all portfolio materials.

### Capture list
- [ ] **Production proof:** capture the live production build and label it v0.16.0.
- [ ] **Development proof:** separately capture the current `main` build and label it v0.21.0 (development, not deployed).
- [ ] **Core interaction:** show planet rotation, zoom, and placing an object.
- [ ] **Ecosystem:** show a visible state change after placing an object or advancing the simulation.
- [ ] **Variety:** capture two or three distinct planet environments using documented QA parameters.
- [ ] **Performance / QA:** show a real QA report or performance overlay only when the run is reproducible and the result is current.

### Demo sequence (about 60–75 seconds)
1. Start with the planet in its initial state.
2. Rotate and zoom the planet.
3. Select and place an object.
4. Show the ecosystem indicators and a resulting simulation change.
5. Briefly show a second planet environment.
6. Explain deterministic simulation, procedural generation, and performance/QA constraints.

### Accuracy guardrails
- Label production and development footage separately.
- Do not imply v0.21.0 is live on the production URL.
- Do not publish a performance number without recording device, browser, build, test command, and actual output.
- Do not present local or unreleased feature waves as production functionality.

---

## 4. Suggested portfolio page layout

1. **Hero:** “I design and build reliable web products, from user flows to full-stack implementation.”
2. **Primary CTA:** “Discuss a project” linking to the portfolio contact method.
3. **Selected work:** Ideabank, Component Atlas, Tiny Planet Factory.
4. **Each project card:** one strong screenshot, one-line outcome, role, stack, status, and links to demo/repository.
5. **Case-study page:** problem → contribution → approach → evidence → limitations / current status.
6. **Services:** SaaS feature development, UX/UI + frontend implementation, bug fixing/stabilization, practical AI integration.
7. **Contact:** Upwork and email.

## 5. Publishing gate

Do not publish a project card until:
- [ ] The screenshot and demo match a build that can be identified.
- [ ] The user's personal contribution is stated accurately.
- [ ] All links work.
- [ ] Planned features are not presented as shipped.
- [ ] Any client or third-party material has explicit publication permission.
- [ ] The page has been checked on desktop and mobile.

**Client work:** Lumina Wallet remains excluded from public case studies until the client permission, exact scope, and approved disclosure details are confirmed.
