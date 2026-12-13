# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

**Primary: community organisers** looking for a tool their community can use to act together: arrange a meeting (Avails), select a representative group (Allotment), run a group (Citizen Infra Groups), organise participation opportunities (Community Admin), follow or connect with their communities (My Community, Dear Neighbors). They arrive wanting to know what exists, whether it fits, and how to start using it. Confirmed 2026-12-13.

Secondary audiences:

- **Prospective contributors**, builders who might join the club. The August 2026 design made them primary because contributors, not money, were the club's binding constraint, and "Join the club" is still the main navigation action. That ordering predates this record; future work on the front page should reconcile it with the organiser-first priority rather than assume either.
- **Supporters**, who back the work through Open Collective.
- **People checking a policy**: users of a CIBC product (or a store reviewer) reading its privacy policy or terms.

## Product Purpose

citizeninfra.org is the front door of the Citizen Infrastructure Builders Club (CIBC): who the club is, what it builds, and where to go next. It routes visitors to CIBC's existing surfaces rather than duplicating them. The wiki (wiki.citizeninfra.org) owns the idea of citizen infrastructure; this site owns the club and its tools.

It is also the legal home for CIBC products' policies: `/privacy/my-community`, `/privacy/groups` and `/terms/groups` today, and future products' pages the same way.

Success: an organiser finds a tool that fits and reaches it in one click; a contributor or supporter finds the way in; a policy reader gets the current text at a stable URL.

## Positioning

A collective that builds open tools and protocols serving mutualism and solidarity, and stewards them as one family across domains and hosts. The site's claim is the list itself: real, running tools a community can use today, each described in its own words.

## Operating Context

- A static Astro site built by Netlify from `main` (`netlify.toml`).
- Project names, purposes, blurbs and canonical URLs live in `src/data/projects.js`; other destinations in `src/data/links.js`.
- Joining runs through a live Harmonica onboarding session that ends with the Telegram invite (`links.join`). Support goes to opencollective.com/citizen-infra.
- Policy pages render text whose source of truth lives in the product's own repo: My Community's in `my-community/docs/privacy-policy.md`, Groups' in `Citizen-Infra/group-host-deploy/docs/`. The site changes presentation only; text changes start in the source repo.

## Capabilities and Constraints

- **Scope: one front page plus policy pages.** No blog, CMS, analytics, newsletter signup or i18n. New pages are policy pages for CIBC products unless this record changes.
- **Stewardship, not hosting.** "What we build" lists every project CIBC stewards, including ones on other domains (Book Power on bookpower.org). The domain or GitHub org is not the boundary.
- **Projects' own words.** Each blurb is that project's own description (repo description or README). New marketing copy needs explicit approval, and its provenance is recorded.
- **Shared design system.** Identity comes from `Citizen-Infra/design-system`, pinned to an immutable revision in both manifests. Token or asset changes are made upstream and pulled in by an authorised revision bump, never authored locally.
- **Works without JavaScript; light only.** Every interaction (including project disclosures) is native HTML. No dark mode unless the design system defines a website theme.
- Fonts and brand assets are served locally, not from a runtime CDN; tests require byte identity with the pinned dependency.

## Brand Commitments

- Name: **Citizen Infrastructure Builders Club**, shortened to **CIBC** or **Citizen Infra**. It is a "Builders **Club**".
- Headline "We build tools that let communities act together." (approved 2026-08-02) and introduction "We build, learn, and teach how to use modern tools and protocols that serve mutualism and solidarity." (verbatim from cibc.notion.site).
- "Technology for collective action" is CIBC's north star and the wiki's tagline; it was deliberately not used as this site's headline.
- Visual identity: the Open Index identity from the shared design system. Legacy `public/brand/` files keep their original licence and are not loaded.

## Evidence on Hand

- Seven live project destinations with their own descriptions (`src/data/projects.js`). Citizen Infra Groups (groups.citizeninfra.org) is live but not yet in that list.
- Policy texts for My Community and Citizen Infra Groups (sources above).
- No testimonials, user counts, case studies or press are on the site. Do not fabricate them; add only sourced, approved evidence.

## Product Principles

1. Route, don't duplicate: link to the surface that owns the thing.
2. Show the tools as they are: real destinations, their own words, nothing claimed that the project doesn't.
3. One family across domains: stewardship defines what belongs, not hosting.
4. Policies are first-class: stable URLs, faithful text, readable at any size.
5. Shared identity lives upstream; the site composes it.

## Accessibility & Inclusion

Target WCAG AA. Decided 2026-08-02: where the brand kit's pairing failed AA contrast, the AA-passing pairing was built and the finding raised upstream. Text sizes are rem-based so browser text preferences apply; long content wraps; wide tables scroll within a labelled, keyboard-focusable region. Automated checks are not a full WCAG certification.
