# Roadmap: Astro 6.1 to 7.x Migration

This document outlines the planned steps for migrating the site from Astro 6.1 to Astro 7.x in the future, once the current content updates are published and settled.

## Objectives
- Upgrade core `astro` and `@astrojs/*` integrations to latest stable 7.x releases.
- Verify compatibility with Tailwind CSS v4 and Three.js (`^0.169.0`).
- Ensure all static routes and multi-language fallback behaviors continue to build correctly.

## Steps
1. **Dependency Upgrade**:
   - Bump `astro` and ecosystem packages (`@astrojs/mdx`, `@astrojs/react`, `@astrojs/rss`, `@astrojs/sitemap`, `@astrojs/check`) to v7.
   - Update `package.json` and run `npm install`.
2. **Build & Type Check Validation**:
   - Run `npm run build` (`astro check && astro build`).
   - Inspect build output for deprecation warnings or breaking changes in Astro 7 routing/content collections APIs.
3. **Smoke Testing**:
   - Test development server (`npm run dev`) and production preview (`npm run preview`).
   - Verify multilingual routing and optional translation fallbacks (ensuring missing translations in ES/FI continue to gracefully fallback to EN without breaking builds).
4. **Deployment Verification**:
   - Test GitHub Actions workflow build with Astro 7.
