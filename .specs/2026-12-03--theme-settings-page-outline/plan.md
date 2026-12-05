# Theme Settings in the Page Outline Documentation Plan

## Outcome and Scope

A theme developer can follow one guide per framework to list theme settings groups in the Studio Page Outline, mark the elements those groups style, and open a popup or drawer while its group is selected.

Only these files are in scope:

- `development-guide/theme-settings-outline.mdx` (new): Hydrogen guide.
- `nextjs/theme-settings-outline.mdx` (new): Next.js guide, linking to the Hydrogen guide for the shared rules.
- `docs.json`: register both pages, after Styling & Theming and after Connect Weaverse Studio.
- `development-guide/styling-theming.mdx`: link the guide where `outline` is mentioned.
- `studio-guide/interface-tour.mdx`: describe the theme areas of the Page Outline for merchants.
- `.specs/2026-12-03--theme-settings-page-outline/README.md` and `plan.md`.

## Source Findings

- `@weaverse/schema` 0.20.0 adds `ThemeOutline`, `getThemeElementId` and `getThemeElementProps`; `@weaverse/hydrogen` 5.24.1 adds `outline?: ThemeOutline` to the theme schema. Studio lists the groups from release 2026.11.22.
- `useStudioSelection()` reads the selection from `@weaverse/hydrogen/react-router` from 6.1.2 (`withWeaverse` provides the store) and from `@weaverse/hydrogen/next` from 6.1.3 (`WeaverseNextRootProvider` or `WeaverseNextProvider` provide it).
- `@weaverse/hydrogen` 6.8.0 re-exports `getThemeElementProps` from `@weaverse/hydrogen/react-router` and `@weaverse/hydrogen/next`, so the guides import it from the framework entry. Earlier versions export it from `@weaverse/schema` only.
- Studio rules (Builder spec `2026-10-26-theme-settings-page-outline.md`): `header` then `aside` above the page sections, every other key below in declaration order; group names matched case-insensitively after trimming; unknown names and repeated groups are skipped with a console warning; the first visible marked element is highlighted; a group without a marker stays editable.
- Pilot declares `header`, `footer` and `popups-and-newsletter`, marks the header, the mobile menu, the announcement bar, the footer and the newsletter popup, and opens the popup while its group is selected.

Source snapshots inspected: SDK `v6.6.1` and `v6.8.0`, Pilot `6697844`, Forward `6981a3b`, Builder `507a56fc7`.

## Implementation Sequence

1. Write the Hydrogen guide: requirements, declaring `outline`, areas table, matching rules, marking elements, slug rule, reacting to the selection with a popup recipe, troubleshooting.
2. Write the Next.js guide with the framework differences and a client-component recipe.
3. Register both pages in `docs.json`, link the guide from Styling & Theming, and update the interface tour.
4. Verify, record results here, and mark the spec completed.

## Verification

- Run the popup recipe from each guide in a Studio session: on a Hydrogen theme and on a Next.js theme.
- Typecheck the snippets against the published packages.
- `mint validate`, `mint broken-links`, and render both pages with `mint dev`.
- `git diff --check`.

## Risks and Out of Scope

Documentation only: no Builder spec, theme, navigation redesign or changelog changes.

## Verification Results

- Hydrogen: the popup recipe, copied verbatim into a Pilot checkout on `@weaverse/hydrogen` 6.6.1, opens in Studio while Newsletter Popup is selected and closes when another group or a section is selected; it does not render on the storefront. Pilot's outline renders as documented, including the "Popups and newsletter" label. Typecheck passes.
- Next.js: the popup recipe, copied verbatim into a Forward checkout on `@weaverse/hydrogen` 6.6.1, behaves the same. Outline order, repeated and unknown group warnings, Outline and preview selection, groups without a marker, mobile header and menu instances, and a Server Component marker were checked in Studio. On 6.6.1, importing `getThemeElementProps` from `@weaverse/hydrogen/next` fails the build and the typecheck, which is why the guides name 6.8.0. Typecheck passes.
- `mint validate` (latest CLI): build passed; no new warnings for the changed pages.
- `mint broken-links`: the only new results are links to generated SDK reference pages (`useStudioSelection`, `WeaverseThemeSchema`), the same class the command already reports on `main`; all three return 200 on the live docs.
- `mint dev`: the two new pages, Styling & Theming and the interface tour render.
- `git diff --check`: passed.
- Docs readability check: an independent implementation that used only the two guides applied the feature to a Next.js theme correctly (outline, `@weaverse/schema` import and dependency, markers on all header instances, Server Component footer). It had to decide alone how to mark a group that styles both a header and a separate announcement bar, so the Hydrogen guide now covers groups with several separate parts.
- Recipe update: the popup now closes from its Close button while its group is still selected (`closedWhileSelected`, as in Pilot), and the Next.js schema example declares the Newsletter Popup group. Rechecked on Forward in Studio with the updated Next.js schema and popup copied verbatim: selecting the group opens the popup, Close hides it, selecting Header hides it, selecting the group again reopens it, selecting Footer hides it; it does not render on the storefront. Typecheck passes.
- Rechecked the final Hydrogen popup on a Pilot checkout in Studio, copied verbatim: selecting the group opens the popup, Close hides it, selecting Footer hides it, selecting the group again reopens it, selecting a section hides it; it does not render on the storefront. The Outline shows Header, Content, Footer and "Popups and newsletter". Typecheck passes.
- Framework-entry imports on `@weaverse/hydrogen` 6.8.0: the Hydrogen header and popup snippets, copied verbatim into a Pilot checkout, typecheck and build, and the server HTML contains `<header data-wv-theme-id="header">`. The Next.js Server Component footer and the popup snippets, copied verbatim into a Forward checkout, typecheck, and the server HTML contains `<footer data-wv-theme-id="footer">`. Neither popup is in the storefront HTML. `mint validate` passes, and the `/changelog#2026-11-22` anchor exists.
