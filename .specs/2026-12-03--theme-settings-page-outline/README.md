# Document Theme Settings Groups in the Studio Page Outline

- Status: completed
- Owner: @hieuht09
- Issue: https://github.com/Weaverse/docs/issues/196
- Branch: `docs/theme-settings-page-outline`
- Base: `main`
- Created: 2026-12-03
- Last Updated: 2026-12-03

## Summary

Add a Hydrogen guide and a Next.js guide that explain how a theme lists theme settings groups in the Studio Page Outline: declaring `outline`, marking elements with `getThemeElementProps`, and reacting to the selection with `useStudioSelection`. Link the guide from Styling & Theming and describe the new Outline areas in the Studio interface tour.

## Original Requirement

<!-- The following is the issue body, preserved verbatim. -->

## Summary

Themes can add theme settings groups (Header, Footer, Newsletter Popup…) to the Studio Page Outline, but the docs only mention the `outline` field in one sentence (`development-guide/styling-theming.mdx:162`). Nothing explains how to declare it, mark elements with `getThemeElementProps`, or react to the selection with `useStudioSelection`.

## Context

- `outline`: `@weaverse/schema` 0.20.0, `@weaverse/hydrogen` 5.24.1. `useStudioSelection`: 6.1.2+ (Hydrogen), 6.1.3+ (`/next`).
- Both Hydrogen and Next.js themes import `getThemeElementProps` from `@weaverse/schema` and declare it as a direct dependency; neither `@weaverse/hydrogen/react-router` nor `/next` re-exports it. Adding the re-export is an SDK change, not part of this issue.
- Pilot is the reference: `outline` in `app/weaverse/schema.server.ts:47`, markers in `app/components/layout/header.tsx:232` and `mobile-menu.tsx:38`, popup in `app/components/root/newsletter-popup.tsx:49`, `withWeaverse` in `app/root.tsx:140`.

## Tasks

- [ ] Add a guide in `development-guide/` (register it in `docs.json`): declaring `outline` (areas and their order, group name matching), marking elements (all rendered instances, including desktop and mobile variants, slug rule, no marker = no highlight), a `useStudioSelection()` popup recipe (root `Layout` wrapped with `withWeaverse`), and troubleshooting
- [ ] `nextjs/`: the Next.js equivalent (`useStudioSelection` and the providers from `@weaverse/hydrogen/next`, `getThemeElementProps` from `@weaverse/schema`, store from `WeaverseNextRootProvider` or `WeaverseNextProvider`), linking to the Hydrogen guide for shared rules
- [ ] Link the guide from `styling-theming.mdx:162`; describe the Header, Footer and Content areas in `studio-guide/interface-tour`

## Acceptance Criteria

- [ ] A theme developer can add a group to the Outline, mark its elements and open a popup on selection by following the guide, on Hydrogen and Next.js
- [ ] `mint broken-links` reports no new broken links

## References

Weaverse/pilot#211, Weaverse/builder#2673, Weaverse/builder#3283
