# QuantumSim learning interface

Use this document for every UI change. The references in docs/design-references are MIT-licensed analyses from VoltAgent/awesome-design-md, not official brand specifications.

## Applied references
- Mintlify documentation: persistent section navigation, bounded reading columns, restrained active states.
- Vercel interface: neutral surfaces, 4/8px spacing, crisp borders and compact controls. Do not copy marketing gradients or branding.
- Distill (https://distill.pub/2016/augmented-rnns/): keep evidence and figures adjacent to the explanation.
- Bartosz Ciechanowski (https://ciechanow.ski/): direct manipulation, explicit scientific assumptions and purposeful animation.

## Visual contract
White canvas #fff, navigation #f7f8fa, ink #172033, secondary #556070, border #e2e6ec, blue accent #2458a6. Orbital signs remain teal and amber with text labels. IBM Plex Sans for UI/headings, Instrument Serif only for years and equations, Plex Mono for scientific labels. Body 16–17px/1.8, H1 48px/1.1, H2 32px/1.2, H3 24px/1.3. Controls 6px radius; panels 10px. No slogans, giant decorative text or unrelated simulation modules.

Desktop: 200px persistent course navigation and a 1120px maximum content width. History: year rail, 60ch text and separate portrait column. Equation: stepper. Atom: grouped controls and interactive viewer. Below 1100px navigation becomes horizontal; below 700px prose and media stack. Minimum mobile controls 44px.

## Motion
Locally vendored Motion handles 400ms/12px timeline reveals and 180ms/8px equation transitions. A line fills with reading progress. The actual sampled orbital rotates only its camera, with a pause control. Honor reduced motion and pause offscreen/hidden. Never imply camera rotation is electron motion. Never hijack scrolling or hide text until animation runs.

## Maintenance
Read this file first. Consult only relevant sections of reference analyses, preserving attribution. Verify keyboard tabs, image dimensions, mobile overflow, sidebar active state, motion pause and physics tests. GitHub Pages serves this static project from main/root with .nojekyll; relative asset paths support /QuantumSim/.
