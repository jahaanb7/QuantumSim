# Research and application

The full https://github.com/VoltAgent/awesome-design-md repository was downloaded. Its README describes DESIGN.md as a project-level design specification consumed by coding agents. Selected Mintlify and Vercel analyses and their MIT license are preserved here; the tailored root DESIGN.md is the implementation contract.

We researched https://vercel.com/design/guidelines, https://distill.pub/2016/augmented-rnns/, https://ciechanow.ski/, and https://explorabl.es/. Applied patterns: stable navigation, restrained hierarchy, inline explanatory media, direct manipulation, keyboard access and reduced-motion support. We did not copy branding, proprietary code or promotional page layouts.

Motion 12.23.24 supplies transitions; the existing Three.js renderer and Canvas fallback handle analytic orbital samples. No new dependency is needed for deployment. This remains an atomic learning guide, not a generic marketing portfolio.

GitHub Pages: select main and /(root) in Settings → Pages → Deploy from a branch. .nojekyll bypasses Jekyll. All browser assets use relative URLs. The build and tests can also be run with npm run build and npm test.
