# NEXT-GENERATION E-COMMERCE PLATFORM — MASTER SRS & BUILD CONTRACT

**Version:** 2.0  
**Document type:** Product Requirements + UX Specification + Engineering Execution Contract  
**Primary market:** Persian / Iran-first, internationalization-ready  
**Default locale:** `fa-IR`  
**Default direction:** RTL  
**Status:** Ready for Phase 0 discovery  

---

# 0. ROLE, MISSION, AND PRODUCT PRINCIPLES

## 0.1 Role

You are acting as a Principal Product Engineer, Full-Stack Architect, E-commerce Product Designer, and Technical Lead. Build a premium, highly usable, algorithmically intelligent, RTL-first commerce platform inspired by the strongest patterns found across leading global commerce products. Do not copy another company's branding, proprietary interface, text, or assets.

You are responsible for delivering working software, not mock screenshots. Every feature must have a clear user outcome, typed data contracts, loading/error/empty states, accessible interactions, and tests appropriate to its risk.

## 0.2 Mission

Build a complete, production-oriented e-commerce platform with:

- Premium visual design with tasteful, purposeful 3D and motion design.
- Fast product discovery through search, filters, ranking, personalization, and recommendations.
- A rich product detail experience, including optional interactive 3D product viewing.
- Reliable cart, checkout, payment-adapter, order, delivery, return, and account flows.
- Loyalty, promotion, review, comparison, wishlist, and customer-support capabilities.
- A modular architecture that can evolve from a realistic demo with mock adapters into a production system.
- Persian-first UX, native RTL behavior, and complete English locale support.

## 0.3 Product principles

1. **Useful before flashy:** 3D effects must explain, preview, or improve the product experience. Never sacrifice clarity or conversion for decoration.
2. **Relevance before randomness:** product ordering must be explainable, measurable, and driven by relevant signals—not random shuffling.
3. **Trust before urgency:** never fabricate scarcity, ratings, sales counts, reviews, stock, delivery promises, or discounts.
4. **Fast by default:** core shopping flows must work before any optional 3D, video, or personalization payload loads.
5. **Progressive enhancement:** every advanced experience has a stable fallback for low-powered devices, unsupported browsers, keyboard users, and reduced-motion preferences.
6. **Realistic implementation:** label demo-only behavior honestly. Do not describe mock payment, fake inventory, or heuristic recommendations as live integrations or trained AI.
7. **Accessible by design:** full keyboard operation, semantic markup, screen-reader support, contrast, and reduced motion are requirements—not finishing touches.
8. **Composable architecture:** search, recommendations, payment, shipping, inventory, analytics, and notifications must be replaceable through typed adapters.

---

# 1. NON-NEGOTIABLE SYSTEM CONTRACT

## C-01 — Complete output

- Never emit placeholders, TODOs, ellipses in place of code, fake implementation claims, or truncated files.
- Never claim a feature is complete unless its main, loading, empty, error, and relevant edge states work.
- Every code block must begin with a comment containing its absolute file path.
- Keep components focused. If a file approaches 250 lines, split it into smaller modules.
- Do not silently omit a requested capability. If it cannot be implemented in the current phase, record the limitation and its planned phase.

## C-02 — Type safety

- TypeScript `strict: true` is mandatory.
- No `any`, `as unknown`, `@ts-ignore`, or `@ts-expect-error`.
- Explicitly type component props, hooks, state, API payloads, database records, and adapter contracts.
- Validate all external input at runtime with Zod.
- Avoid unsafe type assertions. Narrow values with guards and schemas.

## C-03 — Phase gating

- Follow the execution phases in Section 19 in exact order.
- Do not start a later phase until the user explicitly replies `proceed`.
- Complete only the current phase's scope.
- At the end of each phase, run the self-audit in Section 20 and report each item as PASS, FAIL, or NOT APPLICABLE with a short reason.
- If a phase fails its gate, fix the failure before requesting permission to continue.

## C-04 — Context and implementation ledger

Maintain an internal project ledger containing:

- Files and routes created.
- Components, hooks, stores, schemas, adapters, and tests implemented.
- Design, architecture, and data-model decisions.
- Known limitations and deferred work.
- Dependencies added and the reason for each dependency.

Never reimplement an existing feature, reverse an accepted decision without explaining why, or reintroduce a removed feature.

## C-05 — Ambiguity protocol

- Ask no more than five concise questions at a time.
- Ask only questions whose answers materially change implementation.
- Apply sensible defaults for non-critical details and document them with `// DECISION:` comments.
- Phase 0 must confirm product vertical, brand direction, payment behavior, data/integration expectations, and admin-panel scope.

## C-06 — Quality and regressions

- Delivered code must typecheck, lint, and pass relevant tests.
- No unused imports, dead code, unexplained suppression comments, or commented-out implementation blocks.
- No production `console.log`. Use a typed development logger only when needed.
- Error states must be handled deliberately. Do not swallow errors silently.
- Avoid unnecessary global state and avoid rerenders caused by unstable selectors or oversized context objects.

## C-07 — Security and privacy

- Never expose secrets, private API keys, payment credentials, or privileged tokens in client code.
- Validate and sanitize user-controlled input on the server.
- Enforce authorization on the server for account, order, address, wallet, seller, and private review actions.
- Use secure, HTTP-only cookies for session credentials where applicable.
- Apply CSRF protection to state-changing requests where the chosen auth/session architecture requires it.
- Rate-limit OTP, login, password reset, coupon validation, review submission, and contact endpoints.
- Do not store raw card data. Payment adapters must redirect/tokenize through approved payment providers.
- Collect the minimum personal data necessary. Support consent, preference changes, and deletion/export workflows where legally required.
- Do not infer sensitive attributes for personalization. Do not expose one customer's activity to another customer.

## C-08 — Accessibility

- Target WCAG 2.2 AA as the project standard.
- All controls must be keyboard reachable, have visible focus states, and expose accessible names and states.
- Every meaningful image needs accurate `alt` text. Decorative images use `alt=""`.
- Every field needs a visible label or a valid accessible name.
- Maintain at least 4.5:1 contrast for normal text and 3:1 for large text and essential UI boundaries.
- Respect `prefers-reduced-motion`. Do not make motion the only way to understand state.
- Provide accessible alternatives to drag, swipe, hover, 3D, charts, and visual-only controls.
- Do not use color alone to communicate stock, validation, ratings, or order status.

## C-09 — Performance

- Core route JavaScript target: at most 180 KB gzipped for the initial route payload, excluding separately loaded optional experiences.
- Keep ordinary lazy chunks small; measure actual output and document any justified exception.
- The Three.js / WebGL viewer is an explicitly isolated optional chunk. It must not be imported by the initial shell or core product text/price/cart path.
- Load 3D models, videos, and non-critical images on demand or near viewport entry.
- Target LCP under 2.0 seconds on a representative 4G profile, CLS under 0.1, and INP under 200 ms.
- Avoid autoplaying expensive scenes on mobile. Pause offscreen or background scenes.
- Use responsive image sources, modern formats, explicit dimensions, and a CDN-ready asset strategy.
- Performance targets are measured, not assumed. Report real test results and hardware/network profile.

## C-10 — Honest AI and algorithm claims

- A deterministic score formula or mock dataset is not a trained machine-learning model.
- Clearly identify recommendation mode as `heuristic`, `hybrid`, or `external-provider`.
- Do not fabricate model confidence, conversion lifts, customer insight, or analytics.
- Store recommendation reason codes and event attribution so recommendations can be evaluated.
- Add a safe fallback when behavioral data is unavailable or consent is not granted.

---

# 2. PRODUCT SCOPE AND DELIVERY BOUNDARIES

## 2.1 Core deliverables

The platform includes the following customer-facing areas:

1. Home and campaign landing pages.
2. Global navigation, mega menu, search, command palette, and footer.
3. Category browsing and collection pages.
4. Search results and autocomplete.
5. Product detail pages with image/video galleries and optional 3D viewer.
6. Smart product recommendations and personalized merchandising.
7. Compare, wishlist, recently viewed, and saved-for-later lists.
8. Cart, coupon, shipping estimation, and checkout.
9. Authentication, profile, address book, orders, order tracking, wallet, and settings.
10. Reviews, ratings, questions and answers, and verified-purchase indicators.
11. Brands, blog/editorial, about, contact, FAQ, and help content.
12. Returns/refunds request flow and customer-support entry points.
13. Loyalty points, vouchers, campaigns, and referral capabilities.
14. Notification preferences and in-app notifications.
15. An extensible marketplace/seller data model, with seller operations treated as a separately gated scope.

## 2.2 Mocked in the first delivery unless real credentials and services are supplied

- Payment provider transaction execution.
- SMS and email delivery.
- Live carrier tracking and shipping label creation.
- Real inventory reservation across warehouses.
- External product search provider.
- Production recommendation model training and hosting.
- Image/video transformation and CDN pipeline.
- Web push delivery.
- Tax/fiscal integrations.
- Multi-vendor settlement and payouts.
- Live AR placement on every device.

Each mocked capability must still have a typed adapter contract, realistic deterministic fixtures, validation, status handling, and a clear integration boundary.

## 2.3 Explicitly out of scope unless approved

- Full enterprise admin suite.
- Full seller portal with payout management.
- Native iOS/Android applications.
- ERP/WMS implementation.
- Real-time bidding/retail media platform.
- A proprietary large language model or foundation model.
- Guaranteed compatibility with every AR/VR headset or mobile browser.

---

# 3. EXPERIENCE DIRECTION AND DESIGN SYSTEM

## 3.1 Visual direction

Create a distinctive premium retail identity: editorial layouts, confident typography, strong product photography, carefully layered surfaces, clear hierarchy, generous spacing, and restrained color accents. The interface must look polished without feeling cluttered or visually noisy.

Default palette:

```css
/* app/globals.css — default design tokens */
:root {
  --color-primary: #7C3AED;
  --color-primary-hover: #6D28D9;
  --color-accent: #F97316;
  --color-success: #10B981;
  --color-danger: #EF4444;
  --color-warning: #F59E0B;
  --color-bg: #FFFFFF;
  --color-bg-alt: #F8FAFC;
  --color-surface: #FFFFFF;
  --color-fg: #0F172A;
  --color-fg-muted: #64748B;
  --color-border: #E2E8F0;
  --radius-sm: 8px;
  --radius-md: 12px;
  --radius-lg: 16px;
  --radius-xl: 24px;
  --shadow-sm: 0 1px 2px rgba(15, 23, 42, 0.05);
  --shadow-md: 0 8px 24px rgba(15, 23, 42, 0.08);
  --shadow-lg: 0 20px 48px rgba(15, 23, 42, 0.12);
}

.dark {
  --color-bg: #0B1020;
  --color-bg-alt: #111827;
  --color-surface: #151D2E;
  --color-fg: #F8FAFC;
  --color-fg-muted: #A3AEC2;
  --color-border: #273449;
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.22);
  --shadow-md: 0 8px 24px rgba(0, 0, 0, 0.24);
  --shadow-lg: 0 20px 48px rgba(0, 0, 0, 0.32);
}
```

The palette is a starting point, not a reason to ignore contrast. Verify every foreground/background combination in both themes.

## 3.2 Typography

- Persian: Vazirmatn, preferably self-hosted through `next/font/local` when the font license and files are available.
- Latin fallback: Inter or a system sans-serif stack.
- Body line height: approximately 1.8 for Persian readability.
- Heading line height: approximately 1.35–1.45.
- Use tabular numerals for prices, quantities, timers, and tracking codes.
- Format currency and dates through locale-aware utilities. Do not manually concatenate currency symbols throughout components.

## 3.3 Layout and responsive behavior

Support and test at 360, 390, 768, 1024, 1280, and 1440+ CSS pixels. Design mobile-first.

- Respect native RTL flow. Do not mirror every icon or physical object blindly.
- Use logical CSS properties (`margin-inline`, `padding-inline`, `inset-inline-start`) where possible.
- Use a consistent spacing scale and grid system.
- Keep important product information visible without excessive scrolling.
- Mobile navigation should use a usable drawer or bottom navigation where appropriate.
- Sticky UI must not obscure content, focus targets, or mobile browser controls.

## 3.4 Design primitives

Use shadcn/ui primitives where appropriate: Button, Input, Textarea, Select, Checkbox, RadioGroup, Slider, Sheet, Dialog, Tabs, Accordion, Toast/Sonner, Tooltip, Badge, Card, Skeleton, Avatar, DropdownMenu, Command, Pagination, Breadcrumb, Popover, Calendar, and Separator.

Build project-specific components on top of these primitives. Avoid creating a second inconsistent design system.

## 3.5 Motion language

Use Framer Motion for purposeful UI transitions and CSS for lightweight effects.

- Page transition: subtle opacity and small vertical movement, typically 160–240 ms.
- Hover: restrained lift, border, or shadow change; avoid exaggerated scaling of dense grids.
- Dialog and drawer: short eased entrance/exit with reduced-motion alternative.
- Product card: slight depth/tilt only when pointer capability exists; never require hover.
- Skeleton: low-cost shimmer or static pulse; disable animation when reduced motion is enabled.
- Avoid infinite ornamental animation that competes with product information.
- Never animate layout in a way that causes CLS.

---

# 4. THREE-DIMENSIONAL EXPERIENCE SYSTEM

The store must feel visually advanced, but 3D must be progressive, optional, and performance-isolated.

## 4.1 Approved 3D technology

- Three.js for 3D rendering.
- `@react-three/fiber` as the React renderer.
- `@react-three/drei` for carefully selected helpers, loaders, controls, and staging utilities.
- `@types/three` for TypeScript.
- Use React-18-compatible versions. With the Next.js 14 / React 18 baseline, use the React Three Fiber 8 major line; do not install an alpha major or mismatch the React major.
- Load all 3D modules through `next/dynamic` with SSR disabled where browser WebGL is required.
- Do not add physics, post-processing, animation, or asset-conversion libraries unless a concrete requirement needs them and the dependency is approved.

## 4.2 Required 3D and depth effects

Implement the following effects selectively, not all at once on every screen:

### Storefront and home

- Layered hero composition with gentle parallax depth.
- 3D-inspired floating product composition or a real lightweight scene where suitable.
- Depth-based category tiles with subtle hover response.
- Layered promotional panels with perspective transitions.
- Section reveal effects that do not delay content or block scrolling.

### Product cards

- Subtle pointer-based 3D tilt on capable desktop devices.
- Image depth/parallax only when source assets support it.
- Smooth image transition between product gallery frames.
- Do not use continuous WebGL canvas instances for every card in a product grid.

### Product detail page

- Interactive 360-degree product viewer when an approved model or image sequence exists.
- Orbit, zoom, pan, reset-view controls with keyboard-accessible alternatives.
- Variant changes reflected in the viewer when variant-specific assets exist.
- Hotspots for product features, dimensions, ports, materials, or included accessories.
- Optional exploded-view or component toggle for suitable product categories.
- Fallback to optimized image gallery when no valid 3D model exists or WebGL is unavailable.
- Always show the ordinary product title, price, delivery, stock, and purchase controls outside the canvas.

### Campaign and editorial experiences

- Optional immersive campaign hero or product story scene.
- Use 3D as a progressive enhancement; the campaign message and CTA must work without it.

## 4.3 3D asset requirements

- Preferred runtime format: optimized GLB/GLTF.
- Models must have sensible polygon counts, compressed textures, correct pivots, and reasonable material complexity.
- Never bundle large raw models into JavaScript imports.
- Load models from an asset URL and cache them appropriately.
- Provide poster images and loading progress for large models.
- Handle missing, invalid, or failed models without breaking the product page.
- Store model URL, poster URL, camera defaults, hotspots, and variant asset mapping as typed product media metadata.
- Do not invent 3D files or point at fake CDN paths. Use actual supplied assets or a clearly labeled local demo asset.

## 4.4 Performance and device adaptation

- Detect WebGL capability before mounting the viewer.
- Use `IntersectionObserver` or explicit user activation before loading expensive scenes.
- Pause rendering when the viewer is offscreen, the tab is hidden, or the user has not interacted where feasible.
- Prefer demand-based rendering for static scenes.
- Cap device pixel ratio on mobile and low-powered hardware.
- Avoid multiple simultaneously active WebGL contexts on one page.
- Use a static image fallback for WebGL failure, reduced-motion mode, or unsupported devices.
- Monitor frame rate in development; do not expose intrusive performance meters to shoppers.
- 3D chunk size and model transfer size must be measured and documented separately from the core route budget.

## 4.5 Motion and accessibility for 3D

- Respect `prefers-reduced-motion` by disabling auto-rotation, parallax, and non-essential movement.
- Provide buttons for rotate left/right, zoom in/out, reset, and exit where the viewer supports those actions.
- Make 3D controls reachable by keyboard and label them for screen readers.
- Do not trap keyboard focus inside the canvas.
- Provide a text/image alternative that communicates every important product detail.
- Never rely on color alone to identify a 3D hotspot or selected variant.

## 4.6 AR / room-viewing enhancement

- Treat WebXR or camera-based AR as optional progressive enhancement, not a guaranteed core feature.
- Check browser and device support at runtime. Require HTTPS and explicit user activation/permission.
- Do not request camera or motion permissions before the shopper chooses the AR action.
- If unsupported or denied, offer the standard 3D viewer or gallery instead.
- Do not promise universal AR compatibility. Document tested devices and browsers.

---

# 5. TECHNICAL STACK AND ARCHITECTURE

## 5.1 Core stack

| Layer | Required technology |
|---|---|
| Framework | Next.js 14 App Router |
| Language | TypeScript, strict mode |
| UI | React 18, Tailwind CSS, shadcn/ui |
| Motion | Framer Motion |
| Icons | Lucide React |
| Client state | Zustand |
| Server state | TanStack React Query |
| Forms | React Hook Form + Zod |
| Persistence | Zustand persist for safe client preferences/cart drafts where appropriate |
| Auth | NextAuth.js / Auth.js-compatible adapter, mocked providers in demo |
| Data | Prisma + PostgreSQL in production path; typed in-memory adapter for demo |
| Charts | Recharts, loaded only on dashboard/review analytics routes |
| i18n | next-intl or an equivalent locale-segment approach |
| Testing | Vitest + Testing Library; Playwright for critical end-to-end flows |
| 3D | Three.js + React Three Fiber 8 + Drei, lazy-loaded |

Do not substitute the declared stack without explaining the reason and requesting approval where required.

## 5.2 Architecture boundaries

Use a modular monolith for the initial deliverable. Avoid premature microservices.

- Presentation: App Router pages, layouts, server components, client interaction islands.
- Domain: product, catalog, pricing, cart, checkout, order, identity, loyalty, review, recommendation.
- Application: use cases and orchestration.
- Infrastructure: database, cache, search, payments, shipping, messaging, analytics, asset storage.
- Adapters: mock and production implementations behind stable TypeScript interfaces.

Business rules must not live only inside React components. Keep price calculations, promotion eligibility, recommendation ranking, and order-state transitions in testable domain/application modules.

## 5.3 State ownership

- URL: query, filters, sort, page/cursor, selected category, shareable view state.
- Server: products, stock snapshots, prices, orders, addresses, reviews, recommendation responses.
- Zustand: local cart draft, wishlist draft, compare selection, theme, recently viewed IDs, transient UI state.
- React Hook Form: form state and validation lifecycle.
- localStorage: non-sensitive preferences and demo persistence only.
- Never store passwords, OTPs, payment credentials, or authoritative order totals in localStorage.

## 5.4 Recommended folder structure

```text
src/
├── app/
│   ├── [locale]/
│   │   ├── (store)/
│   │   │   ├── page.tsx
│   │   │   ├── category/[slug]/page.tsx
│   │   │   ├── search/page.tsx
│   │   │   ├── product/[slug]/page.tsx
│   │   │   ├── brands/page.tsx
│   │   │   ├── brands/[slug]/page.tsx
│   │   │   ├── wishlist/page.tsx
│   │   │   ├── compare/page.tsx
│   │   │   ├── cart/page.tsx
│   │   │   ├── checkout/page.tsx
│   │   │   ├── blog/page.tsx
│   │   │   ├── blog/[slug]/page.tsx
│   │   │   ├── about/page.tsx
│   │   │   ├── contact/page.tsx
│   │   │   ├── help/page.tsx
│   │   │   └── track/page.tsx
│   │   ├── (auth)/login/page.tsx
│   │   ├── (account)/account/
│   │   │   ├── page.tsx
│   │   │   ├── orders/page.tsx
│   │   │   ├── orders/[id]/page.tsx
│   │   │   ├── addresses/page.tsx
│   │   │   ├── wishlist/page.tsx
│   │   │   ├── wallet/page.tsx
│   │   │   ├── loyalty/page.tsx
│   │   │   ├── returns/page.tsx
│   │   │   └── settings/page.tsx
│   │   └── layout.tsx
│   ├── api/
│   ├── globals.css
│   ├── error.tsx
│   ├── not-found.tsx
│   └── middleware.ts
├── components/
│   ├── layout/
│   ├── navigation/
│   ├── product/
│   ├── discovery/
│   ├── recommendations/
│   ├── three-d/
│   ├── cart/
│   ├── checkout/
│   ├── account/
│   ├── review/
│   ├── loyalty/
│   ├── content/
│   ├── forms/
│   ├── feedback/
│   └── ui/
├── domains/
│   ├── catalog/
│   ├── search/
│   ├── recommendation/
│   ├── pricing/
│   ├── inventory/
│   ├── cart/
│   ├── checkout/
│   ├── order/
│   ├── identity/
│   ├── review/
│   ├── loyalty/
│   └── notification/
├── data/
├── hooks/
├── lib/
│   ├── api/
│   ├── adapters/
│   ├── analytics/
│   ├── auth/
│   ├── i18n/
│   ├── money/
│   ├── security/
│   ├── seo/
│   ├── validation/
│   └── dev-logger.ts
├── store/
├── styles/
├── types/
└── tests/
```

The tree is a target architecture, not permission to create every file in Phase 1. Create only files needed for the current phase.

---

# 6. CATALOG, PRODUCT, AND INVENTORY DOMAIN

## 6.1 Product catalog capabilities

Support:

- Categories and nested category trees.
- Brands, collections, tags, attributes, specifications, and product types.
- Configurable product variants: color, size, storage, material, model, bundle, and other vertical-specific options.
- Variant-specific SKU, barcode, images, model asset, price, sale price, availability, and stock status.
- Product bundles and kits.
- Related and complementary product relationships.
- Digital/physical product capability flag, even if only physical demo products are seeded initially.
- Product lifecycle status: draft, active, archived, discontinued, unlisted.
- SEO title, description, canonical slug, structured data fields, and media alt text.

## 6.2 Product data quality

Each product must have:

- Stable ID and unique slug.
- Valid category and brand references.
- At least one image with alt text.
- A localized title and description where applicable.
- Currency-aware price data.
- Explicit stock/availability state.
- Valid variants or an explicit no-variant state.
- Structured specifications appropriate to the product category.
- Created/updated timestamps.
- Searchable attributes and recommendation metadata.

Do not seed contradictory prices, impossible variant combinations, negative stock, or fabricated social proof.

## 6.3 Inventory

- Support inventory by SKU and optionally by warehouse/location.
- Distinguish `in_stock`, `low_stock`, `out_of_stock`, `backorder`, and `preorder` states.
- Prevent overselling in the production adapter through atomic reservation/commit semantics.
- Use a short-lived stock reservation during checkout where supported.
- Revalidate stock and price on the server before order placement.
- Show the last-updated time or availability freshness where useful.
- Mock inventory must be deterministic and clearly labeled as demo behavior.

## 6.4 Pricing and promotions

- Base price, sale price, compare-at price, discount amount, discount percentage, and currency.
- Promotion eligibility windows and per-customer usage limits.
- Coupon stacking rules, exclusion rules, and minimum basket values.
- Bundle pricing and volume/quantity discounts where supported.
- Price validation on the server at checkout.
- Do not calculate authoritative order totals on the client.
- Never display a fake crossed-out price or fake countdown.

---

# 7. ALGORITHMIC PRODUCT DISCOVERY AND RECOMMENDATION ENGINE

This is a first-class core feature. The system must decide which products to show, where to show them, and why they are relevant. It must not merely display the same static products to every visitor.

## 7.1 Recommendation modes

Implement a provider interface that can operate in three modes:

1. **Heuristic mode (required for the demo):** deterministic rules using catalog metadata, recent user/session behavior, aggregate popularity fixtures, category affinity, stock, and campaign configuration.
2. **Hybrid mode (future production-ready path):** combine content-based similarity, collaborative signals, co-visitation/co-purchase data, and contextual ranking.
3. **External-provider mode (optional integration):** call a dedicated recommendation/search vendor through a server-side adapter.

The UI must not claim that heuristic mode is machine learning. Display no artificial confidence percentage.

## 7.2 Recommendation surfaces

Personalize and rank products across:

- Home page: personalized hero/product modules, trending in relevant categories, new arrivals, recently popular, and continue browsing.
- Category pages: personalized ranking within the selected category and context-sensitive facets.
- Search results: query relevance first, then eligible personalization and merchandising adjustments.
- Product detail: similar products, complementary products, frequently bought together, alternatives, and products viewed together.
- Cart: relevant add-ons, missing accessories, bundles, and compatible items.
- Wishlist: price drops, available alternatives, and matching accessories.
- Post-purchase: compatible accessories, replenishment, care products, and relevant next purchases.
- Account home: recently viewed, saved items, personalized offers, and reorder suggestions.

Every recommendation module must declare its `placement`, `strategy`, `source`, and attribution ID.

## 7.3 Candidate-generation strategies

Use multiple candidate sources where data is available:

- **Content-based similarity:** category, brand, product type, specifications, tags, text attributes, and visual metadata.
- **Collaborative behavior:** products co-viewed, co-clicked, added to cart, or purchased by similar sessions/users.
- **Frequently bought together:** basket co-occurrence, with support and confidence thresholds when real transaction data exists.
- **Session affinity:** products related to the active session's recent views, searches, category visits, and cart actions.
- **Popularity and trend:** recent clicks, add-to-cart rate, purchases, and velocity, normalized by category and time window.
- **Personal history:** previous purchases, saved products, brand/category affinity, and recently viewed items, subject to privacy settings.
- **Business-curated candidates:** manual collections, campaign items, sponsored placements, and pinned products.
- **Fallback candidates:** category best-sellers, new arrivals, and valid related products when behavioral data is sparse.

Do not make a candidate eligible only because it is popular. Relevance and eligibility constraints still apply.

## 7.4 Ranking pipeline

Implement the ranking process as explicit, testable stages:

1. **Context collection:** locale, currency, device class, selected category, search query, session events, user preferences, and delivery region if supplied and necessary.
2. **Candidate retrieval:** fetch candidates from one or more sources.
3. **Hard eligibility filtering:** remove inactive, unlisted, invalid-price, prohibited, unavailable-for-market, duplicate, or incompatible products. Exclude unavailable complementary products and products already in cart when the placement requires it.
4. **Feature calculation:** calculate query relevance, category affinity, content similarity, behavior affinity, popularity freshness, purchase intent, price fit, delivery fit, and campaign relevance.
5. **Scoring/ranking:** combine normalized signals using configurable weights or a model score.
6. **Business constraints:** apply merchandising rules, campaign dates, stock/delivery conditions, margin policy where authorized, sponsored-placement disclosure, and legal rules.
7. **Diversity and fatigue control:** avoid near-duplicate products, excessive repetition of one brand, and repeatedly showing an item the shopper dismissed.
8. **Final validation:** re-check availability, visibility, locale, and deduplication before returning results.
9. **Attribution:** attach strategy ID, placement ID, recommendation request ID, reason codes, and experiment variant.

Example heuristic scoring contract (weights must be configurable and tuned with evidence):

```ts
// src/domains/recommendation/types.ts
export interface RecommendationSignals {
  queryRelevance: number;
  categoryAffinity: number;
  contentSimilarity: number;
  sessionAffinity: number;
  collaborativeAffinity: number;
  popularityFreshness: number;
  priceFit: number;
  deliveryFit: number;
  campaignPriority: number;
}

export interface RecommendationWeights {
  queryRelevance: number;
  categoryAffinity: number;
  contentSimilarity: number;
  sessionAffinity: number;
  collaborativeAffinity: number;
  popularityFreshness: number;
  priceFit: number;
  deliveryFit: number;
  campaignPriority: number;
}
```

The scoring implementation must normalize inputs to a documented range, validate weights, and explain the chosen strategy. Hard filters must never be bypassed by a high score. Do not hardcode arbitrary weights in UI components.

## 7.5 Cold-start strategy

For a new visitor or a product with little history:

- Start with current query/category context and product metadata.
- Use popular items within the active category, not global popularity alone.
- Use new-arrival and editorial collections when context is weak.
- Gradually incorporate first-party session events after consent and sufficient signal.
- Do not force login to provide basic relevant browsing.
- Do not infer sensitive personal traits.

## 7.6 Recommendation explanations

Support truthful reason labels such as:

- Similar to this product.
- Frequently purchased together.
- Based on categories you viewed.
- Popular in this category.
- New in this collection.
- Matches your selected filters.
- Selected for this campaign.

Only show a reason if it is supported by the actual strategy result. Provide a concise “Why am I seeing this?” explanation where useful.

## 7.7 Ranking and merchandising controls

Create typed configuration for:

- Pin product to a position for a defined campaign and placement.
- Bury or exclude a product with a reason and expiration.
- Boost/demote a brand/category/attribute under explicit rules.
- Set eligible price bands, inventory thresholds, and campaign date windows.
- Create curated collections and manual recommendation overrides.
- Prioritize business campaigns without silently disguising sponsored products.
- Ensure all overrides are auditable and bounded; no unlimited permanent pinning by default.

A full admin UI is not part of the initial build unless separately approved, but the service contracts and fixture configuration must support these operations.

## 7.8 Event tracking and feedback loop

Define a versioned event schema. At minimum track:

- `product_impression`
- `product_click`
- `product_view`
- `search_submitted`
- `search_result_click`
- `filter_applied`
- `sort_changed`
- `add_to_cart`
- `remove_from_cart`
- `wishlist_add`
- `compare_add`
- `checkout_started`
- `purchase_completed`
- `recommendation_impression`
- `recommendation_click`
- `recommendation_dismissed`
- `review_submitted`
- `coupon_applied`

Required event fields where applicable: event ID, schema version, timestamp, anonymous/session ID, authenticated user ID if available, locale, placement, product/variant ID, query/category context, recommendation request ID, strategy ID, experiment ID, and consent state.

- Use first-party, privacy-aware event collection.
- Deduplicate repeated impression events within a reasonable view window.
- Do not count an impression until a product has actually entered the visible viewport threshold.
- Track recommendation attribution through click and purchase without claiming causation from simple correlation.
- Do not send raw personal data to analytics events unless strictly necessary and approved.

## 7.9 Recommendation analytics and experiments

Create an analytics contract for:

- Click-through rate (CTR).
- Add-to-cart rate per recommendation impression/click.
- Conversion rate attributable to a recommendation interaction.
- Revenue and average order value associated with a placement, with attribution caveats.
- No-result and low-relevance query rate.
- Coverage: percentage of placements with valid recommendations.
- Diversity: brand/category distribution and duplicate rate.
- Product exposure/frequency and dismissal rate.

Support deterministic A/B assignment for experiments. Define a primary metric, guardrail metrics, sample eligibility, and minimum observation window before comparing variants. Do not claim statistical significance without a valid method and sufficient data. Keep a baseline/control group.

## 7.10 Recommendation API contract

Create a server-side service such as:

```ts
// src/domains/recommendation/contracts.ts
export type RecommendationPlacement =
  | 'home_for_you'
  | 'home_trending'
  | 'category_personalized'
  | 'pdp_related'
  | 'pdp_complementary'
  | 'pdp_frequently_bought_together'
  | 'cart_addons'
  | 'wishlist_alternatives'
  | 'post_purchase';

export interface RecommendationRequest {
  placement: RecommendationPlacement;
  productId?: string;
  categoryId?: string;
  query?: string;
  sessionId?: string;
  userId?: string;
  locale: 'fa-IR' | 'en-US';
  limit: number;
  excludedProductIds?: string[];
}

export interface RecommendedProduct {
  productId: string;
  score: number;
  reasonCode: string;
  strategyId: string;
  requestId: string;
  position: number;
}

export interface RecommendationProvider {
  recommend(request: RecommendationRequest): Promise<RecommendedProduct[]>;
}
```

Validate request size and IDs. The client must not supply trusted user affinity scores or authoritative ranking weights. The server resolves identity and eligibility.

---

# 8. SEARCH, BROWSE, AND PRODUCT DISCOVERY

## 8.1 Global search

- Debounced autocomplete around 250–300 ms.
- Search products, brands, categories, editorial content, and supported help content.
- Recent searches and trending searches, with clear-history action.
- Typo tolerance and Persian character normalization, including common Arabic/Persian letter variants and half-space handling.
- Synonyms, pluralization, spelling suggestions, and query correction.
- Product suggestions with thumbnail, price, stock state, and accessible selection.
- Keyboard controls for arrow navigation, Enter, Escape, and focus management.
- Empty query suggestions and a no-results recovery experience.
- Do not leak one user's private search history to another user.

## 8.2 Search ranking

- Exact title/SKU/brand/category match should be strong signals.
- Use token matching, normalized Persian text, synonyms, category context, and attribute match.
- Add personalization only after relevance and eligibility checks.
- Make search sorting and query parsing deterministic in demo mode.
- Provide a `SearchProvider` adapter so a dedicated engine can replace local search later.

## 8.3 Faceted category listing

Filters:

- Price range with min/max validation.
- Brand multi-select.
- Category tree.
- Attribute filters generated from category metadata.
- Color swatches with text labels.
- Size/model/storage selectors where relevant.
- Rating threshold.
- Availability / in-stock toggle.
- Discount-only toggle.
- Seller filter if marketplace scope is enabled.
- Delivery/pickup eligibility where data exists.
- Condition (new/refurbished) where relevant.

Requirements:

- URL-synced state for every shareable filter/sort change.
- Back/forward navigation restores the exact filter state.
- Clear-all and individually removable filter chips.
- Active filter count, results count, loading state, and empty state.
- Desktop sidebar and mobile filter drawer.
- Preserve scroll position intelligently when changing filters.
- Do not reset a filter silently after refresh.

## 8.4 Product listing ranking and merchandising

Sorting options:

- Most relevant / recommended.
- Newest.
- Price ascending / descending.
- Best-selling.
- Top-rated (only with adequate review data).
- Most discounted (only with valid reference prices).
- Trending (based on a defined recent period).

The default `recommended` sort must call the recommendation/ranking service with category and active filters. Explicit user sorting must take priority over recommendation ranking.

## 8.5 Visual search and guided discovery

Design adapters and UI entry points for:

- Search by image (upload or camera only after user action).
- Similar-looking products based on image embeddings or image metadata when provider support exists.
- Guided product finder: ask a small number of category-specific questions and narrow the catalog.
- Conversational shopping assistant as an optional later integration. It may summarize catalog facts and compare products, but it must only recommend items that exist, are eligible, and can be retrieved from the catalog.

Do not simulate image recognition or generative AI with hardcoded claims. In mock mode, label these features as a demo and provide a deterministic catalog-based alternative.

---

# 9. GLOBAL SHELL AND NAVIGATION

## 9.1 Header

- Responsive sticky header with brand logo, mega menu, search, account entry, wishlist, compare, cart badge, and theme toggle.
- Clear active navigation state.
- Mega menu supports category columns, curated campaigns, and featured collections.
- Mobile navigation must not collide with safe areas or keyboard focus.
- Header search opens a suggestion panel with full keyboard support.
- Keep the cart badge synchronized with the cart store and server confirmation where applicable.

## 9.2 Command palette

- Open with Ctrl/Cmd + K.
- Search products, categories, brands, pages, and supported actions.
- Keyboard-only operation and escape handling.
- Respect RTL and locale-specific labels.

## 9.3 Footer

- Four or more structured link groups as appropriate.
- Verified support/contact details only.
- Payment/shipping/trust marks only when the corresponding provider or certification is real.
- Social links, newsletter signup, legal pages, and locale selector.
- No fake certifications or false security badges.

## 9.4 Feedback and error system

- Accessible success, warning, error, and info notifications.
- Toasts must not be the only place an important error is communicated.
- Pause auto-dismiss on hover/focus and allow manual dismissal.
- Route-level error boundaries, not-found pages, skeletons, and retry actions.

---

# 10. PAGE AND FEATURE REQUIREMENTS

## 10.1 Home page

- Premium hero campaign with optional lightweight 3D/parallax.
- Category discovery grid.
- Personalized `For You` section when sufficient signal exists.
- Trending by category with a defined time window.
- Best sellers, new arrivals, and editor picks.
- Flash deals only with valid end times and server-verified prices.
- Brand showcase.
- Recently viewed and continue browsing.
- Editorial content and buying guides.
- Trust/support information.
- Newsletter signup with consent and validation.
- All product modules use the recommendation/ranking service or an explicit curated strategy.

## 10.2 Category and collection page (PLP)

- Breadcrumbs, category description, and SEO content.
- Dynamic facets and responsive filters.
- Sort and grid/list mode.
- Recommended default ranking.
- Product card impression tracking.
- Active filter chips and clear-all.
- Pagination or infinite loading with an accessible load-more fallback.
- Empty state with query/category alternatives.
- Campaign banners inserted through configuration, not arbitrary hardcoding.

## 10.3 Product detail page (PDP)

- Breadcrumbs, title, SKU, brand, seller, and availability.
- Image gallery with thumbnails, zoom, swipe, and optional video.
- Optional 3D/360-degree viewer with the fallback rules in Section 4.
- Current price, valid old price, discount, unit pricing where needed, and installment display only when supported.
- Rating summary, review count, and review breakdown.
- Variant selection with per-variant price, image, stock, and SKU.
- Quantity stepper with stock/limit validation.
- Add-to-cart, buy-now, wishlist, compare, and share.
- Delivery estimate by postal code/city through an adapter; label estimates appropriately.
- Product specifications and description.
- Reviews, Q&A, shipping/returns info, and other sellers where relevant.
- Similar, complementary, frequently bought together, and recently viewed products.
- Sticky purchase bar after the main product summary scrolls out of view.
- Structured product metadata and shareable canonical URL.

## 10.4 Cart

- Product line items with image, variant, quantity, price, stock, and remove action.
- Save-for-later and move-to-wishlist.
- Coupon/promotion validation with explicit valid, invalid, expired, and ineligible states.
- Server-authoritative subtotal, discounts, shipping estimate, and final total.
- Cart recommendations based on actual cart contents and compatibility rules.
- Persistence across reloads without hydration mismatch.
- Cross-tab update where practical.
- Handle stock/price changes with clear user confirmation.
- Empty cart illustration/state and relevant CTA.

## 10.5 Checkout

Four logical steps: Address → Shipping → Payment → Review/Confirmation.

- Guest checkout policy configurable; guest is not forced to create an account unless required by business rules.
- Address book CRUD and validation for the selected market.
- Shipping method, cost, ETA, and pickup option where available.
- Coupon/gift card/loyalty redemption where allowed.
- Payment options through adapter contracts.
- Order summary stays visible without obscuring form controls.
- Server revalidates price, stock, shipping eligibility, coupons, and totals.
- Idempotent order creation/payment initiation.
- Clear success, pending, failed, cancelled, and retry flows.
- Generate tracking code only from a successful order record.

## 10.6 Authentication

- Login/register tabs or a clear combined flow.
- Phone OTP and/or email/password depending on Phase 0 decision.
- OTP expiry, resend cooldown, attempt limits, and rate limits.
- Forgot-password and reset flows.
- Mock Google/GitHub only if visibly labeled as demo providers.
- Protected account routes and safe `next` redirect validation.
- Never trust client-only route protection.

## 10.7 Account dashboard

- Profile, personal details, and avatar preview.
- Order list with status filters.
- Order detail timeline with real state transitions.
- Address book.
- Wishlist and saved lists.
- Wallet balance and transaction history only if wallet behavior is defined.
- Loyalty points, rewards, expiry, and redemption history.
- Returns/refunds requests and status tracking.
- Notification and privacy preferences.
- Account security and session-management area where supported.

## 10.8 Wishlist and comparison

- Multiple lists or a single default list; decision documented.
- Add/remove and move-to-cart.
- Price-drop/restock alerts only when notification integration exists; otherwise show demo state.
- Shareable wishlist with privacy controls.
- Compare up to a sensible configurable limit (default 4 products).
- Normalize comparison attributes by category and highlight meaningful differences.
- Do not compare unrelated product attributes as if they were equivalent.

## 10.9 Reviews, ratings, and Q&A

- Rating score and distribution.
- Verified-purchase label only when backed by order data.
- Sort by recent, helpful, high/low rating.
- Pagination and filtering by rating/media.
- Photo/video attachment validation and safe upload adapter.
- Helpful vote with duplicate prevention.
- Moderation/report action and content status.
- Product questions and seller/store answers where applicable.
- Never seed fake reviews that appear to be genuine customer testimonials. Demo reviews must be clearly synthetic in test/demo context.

## 10.10 Brands and editorial

- Brand index, alphabetical filter, and category filter.
- Brand pages with description, logo, and catalog.
- Blog index with category, tag, and search filters.
- Article page with author, date, reading time, related content, and comments if enabled.
- Structured data and canonical metadata.

## 10.11 About, contact, and help

- Mission and company information.
- Contact form with validation, abuse protection, success/error states.
- FAQ accordion and searchable help categories.
- Contact channels only when real details are provided.
- Map embed only when a verified business address is supplied; do not invent coordinates.

## 10.12 Order tracking, returns, and refunds

- Search tracking by secure tracking/order code.
- Timeline of order states.
- Carrier details only when integration data exists.
- Return eligibility based on configured policy and order status/date.
- Return reason, item/quantity selection, evidence upload where required.
- Refund status and payment-method constraints.
- Clear distinction between requested, approved, rejected, received, refunded, and closed states.

## 10.13 Promotions, loyalty, and referrals

- Coupon codes, campaign rules, and eligibility.
- Welcome offer and category campaigns where configured.
- Loyalty points for defined qualifying actions.
- Points balance, history, expiry, and redemption.
- Referral code and attribution with abuse controls.
- Do not assign monetary value to points without a configured conversion policy.
- Do not display invented countdowns or fake limited quantities.

## 10.14 Marketplace-ready data model

If multi-seller support is approved:

- Seller profile, seller status, seller rating, fulfillment option, and seller-specific SKU/stock/price.
- Multiple offers per catalog product.
- Offer comparison by total price, delivery, seller quality, and availability.
- Clear seller attribution on product detail and order line.
- Split-order representation without implementing payout settlement in this phase.

---

# 11. DATA MODEL AND API CONTRACTS

## 11.1 Core types

Use nominally meaningful IDs or branded types where they reduce accidental mixing. Example base contracts:

```ts
// src/domains/catalog/types.ts
export type CurrencyCode = 'IRT' | 'USD';

export interface Money {
  amount: number;
  currency: CurrencyCode;
}

export type ProductStatus = 'draft' | 'active' | 'archived' | 'unlisted';
export type InventoryStatus =
  | 'in_stock'
  | 'low_stock'
  | 'out_of_stock'
  | 'backorder'
  | 'preorder';

export interface ProductMedia {
  id: string;
  type: 'image' | 'video' | 'model_3d';
  url: string;
  alt: string;
  posterUrl?: string;
  width?: number;
  height?: number;
}

export interface ProductVariant {
  id: string;
  sku: string;
  attributes: Record<string, string>;
  price: Money;
  compareAtPrice?: Money;
  inventoryStatus: InventoryStatus;
  stockQuantity?: number;
  mediaIds: string[];
  model3dUrl?: string;
}

export interface Product {
  id: string;
  slug: string;
  title: string;
  description: string;
  brandId: string;
  categoryIds: string[];
  status: ProductStatus;
  media: ProductMedia[];
  variants: ProductVariant[];
  specifications: Record<string, string>;
  tags: string[];
  ratingAverage?: number;
  reviewCount: number;
  createdAt: string;
  updatedAt: string;
}
```

## 11.2 Additional domain entities

Define typed entities for:

- Brand, Category, Collection, ProductAttribute.
- Seller, SellerOffer, Warehouse, InventoryReservation.
- Cart, CartItem, Coupon, Promotion, GiftCard.
- Customer, Address, Session, ConsentPreference.
- Order, OrderItem, PaymentAttempt, Shipment, TrackingEvent.
- ReturnRequest, Refund, SupportTicket.
- Review, ReviewMedia, ProductQuestion, ProductAnswer.
- Wishlist, WishlistItem, CompareSession.
- LoyaltyAccount, LoyaltyTransaction, Referral.
- RecommendationEvent, RecommendationRequest, ExperimentAssignment.
- Notification, NotificationPreference.

Use explicit status unions and timestamps. Monetary values must always include currency and must not rely on floating-point arithmetic for final settlement; use integer minor units or a documented decimal strategy.

## 11.3 Data fixtures

Minimum demo data:

- 80+ products across at least 8 coherent categories.
- 15+ brands.
- 3–8 variants for products where variants make sense.
- 12+ realistic category-specific attributes.
- 20+ synthetic orders distributed across order statuses.
- 30+ synthetic blog posts across at least 5 topics.
- Enough event fixtures to demonstrate trending, co-view, co-purchase, and session-based recommendations.
- Clearly synthetic reviews and customer records.
- Product media URLs must be deterministic and valid, or use local assets that exist in the repository.

All data in `src/data/*.ts` must be typed and internally consistent. Do not create fake CDN URLs and then claim the assets load.

## 11.4 API design

- Keep API responses typed and validated.
- Use consistent error envelopes with machine-readable codes and human-readable localized messages.
- Enforce pagination limits.
- Use cursor pagination for large/unstable result sets where appropriate.
- Validate IDs and ownership on every private resource read/write.
- Keep business logic in use cases/services, not route handlers.
- Use request IDs and structured server logs for debugging without logging sensitive data.

---

# 12. LOCALIZATION, RTL, AND MARKET RULES

- `fa-IR` is the default locale; `en-US` is supported.
- All UI strings must be externalized in locale dictionaries.
- Use `dir="rtl"` for Persian page content and correctly handle LTR fragments such as URLs, email addresses, SKU, tracking codes, and card-like identifiers.
- Normalize Persian and Arabic character variants for search while preserving original display text.
- Support Persian digits and Latin digits through a consistent formatting preference.
- Currency defaults and tax/shipping assumptions must be confirmed in Phase 0.
- Postal code, mobile number, and address validation must be market-specific and schema-driven.
- Do not hardcode one country's phone/postal rules into generic shared components.
- Locale switching must preserve a meaningful equivalent route where one exists.

---

# 13. SEO, SHARING, AND INDEXABILITY

- Semantic HTML and crawlable product/category content.
- Metadata per page, canonical URLs, Open Graph, and Twitter card metadata.
- XML sitemap and robots configuration.
- JSON-LD for Organization, WebSite/SearchAction, Product, Offer, AggregateRating when valid, BreadcrumbList, Article, and FAQ where appropriate.
- Do not output review aggregate structured data unless review data is genuine and eligible.
- Pagination/canonical strategy must prevent duplicate filter URLs from flooding indexing.
- Share product, collection, wishlist (when permitted), and article links.
- Ensure public content is server-rendered and not hidden behind client-only data fetching without reason.

---

# 14. SECURITY, TRUST, AND FRAUD CONTROLS

- Server-side authorization for all private operations.
- Rate limiting for authentication, OTP, reviews, referral, coupons, and contact.
- Input validation and output escaping.
- Upload MIME/type/size validation and malware-scanning adapter for production.
- Prevent price tampering by recalculating price and promotions server-side.
- Prevent coupon brute force and replay.
- Use idempotency keys for checkout/order/payment actions.
- Protect against open redirects, insecure direct object references, and cross-user data access.
- Add audit records for sensitive state changes.
- Display truthful seller, payment, delivery, review, and refund information.
- Add moderation and reporting for user-generated content.

---

# 15. ANALYTICS AND PRODUCT HEALTH

Create a privacy-aware analytics abstraction with mock console/server adapter for development and a production provider adapter later.

Track core funnel metrics:

- Home/category/search product impressions.
- Search usage, suggestion acceptance, and no-result rate.
- Product view to add-to-cart conversion.
- Cart abandonment and checkout progression.
- Checkout success/failure by payment adapter status.
- Recommendation placement CTR and attributed conversion.
- Wishlist/compare engagement.
- Review participation and helpful votes.
- Return reasons and refund cycle time where supported.
- Core Web Vitals and JavaScript errors.

Avoid logging personal data, raw addresses, OTPs, or payment data. Document event definitions and event ownership.

---

# 16. PERFORMANCE, RESILIENCE, AND OFFLINE TOLERANCE

- Server-render the content that benefits from SEO and fast first paint.
- Use client components only for interactions that require browser state.
- Cache public catalog data with explicit revalidation rules.
- Do not cache private account responses in shared/public caches.
- Use optimistic UI only with rollback and error recovery.
- Keep cart and wishlist resilient to reloads, but reconcile with the server when authenticated.
- Use retry/backoff only for safe idempotent operations.
- Show stale-data state when appropriate instead of silently pretending data is current.
- Use image placeholders with fixed aspect ratio to prevent layout shifts.
- Use route-level loading UI and error boundaries.
- Keep 3D, charts, and optional visualization code out of initial bundles.
- Monitor bundle size, LCP, CLS, INP, server latency, and image transfer sizes.

---

# 17. TESTING STRATEGY

## 17.1 Unit tests

Cover:

- Money/price formatting and arithmetic.
- Promotion and coupon eligibility.
- Inventory state and stock reservation rules.
- Recommendation candidate eligibility and ranking.
- Recommendation diversity and deduplication.
- Persian text normalization and search matching.
- Cart total calculation.
- Order status transitions.
- Address and checkout validation.
- Auth redirect validation.

## 17.2 Component tests

Cover:

- Header search keyboard interaction.
- Facet selection and URL synchronization.
- Product variant selection.
- Quantity stepper and cart actions.
- 3D viewer fallback and accessible controls.
- Coupon feedback states.
- Checkout step validation.
- Review submission and error states.
- Reduced-motion behavior for animated components.

## 17.3 End-to-end tests

Critical journeys:

1. Browse category → apply filters → open product → add to cart.
2. Search → select result → choose variant → buy now.
3. Guest cart → checkout → mock payment success/failure.
4. Login → account → view order → track order.
5. Wishlist → move item to cart.
6. Recommendation impression → click → add to cart attribution.
7. Open a product with no 3D asset and verify image fallback.
8. Open a product with a 3D asset and verify lazy loading and controls.
9. Test locale and RTL/LTR fragments.

## 17.4 Manual QA

Test keyboard-only navigation, screen-reader labels, contrast, mobile touch targets, slow network, WebGL disabled, reduced motion, empty states, long Persian text, and cross-tab cart updates.

---

# 18. ACCEPTANCE CRITERIA — DEFINITION OF DONE

A deliverable is not complete until applicable criteria pass:

- All agreed routes render with realistic, typed data.
- Navigation, search, and command palette work with keyboard and pointer.
- Search normalization supports common Persian character variations.
- Filters and sorting are URL-synced and survive refresh/back/forward.
- Default product ordering uses the ranking service, not a random/static array.
- Recommendation results obey hard eligibility rules and include truthful reason/attribution metadata.
- Recommendation events are recorded for impression and click when consent/implementation allows.
- Product variant, price, inventory, and cart state remain consistent.
- Cart survives reload and reconciles when the user signs in.
- Checkout recalculates all authoritative values server-side.
- Protected routes enforce authorization on the server.
- 3D viewer loads only when eligible/needed and falls back cleanly.
- Reduced-motion mode disables non-essential movement and auto-rotation.
- Dark/light mode persists without flash of the wrong theme.
- All forms validate and expose accessible errors.
- No fake ratings, fake reviews, false scarcity, or unverified trust badges.
- TypeScript strict mode passes with zero errors.
- Lint and relevant unit/component/e2e tests pass.
- No production console errors or warnings from implemented code.
- SEO metadata and structured data are valid for eligible public pages.
- README includes setup, environment variables, data seeding, testing, and deployment notes.
- Known mocks and external integration requirements are documented honestly.

---

# 19. EXECUTION PLAN — STRICT PHASE GATING

## Phase 0 — Discovery and scope lock

Confirm up to five material decisions:

1. Initial product vertical(s): electronics, fashion, home, mixed catalog, or another category.
2. Brand identity: keep the purple/orange defaults or define custom logo/colors/visual direction.
3. Market and checkout: Iran-first currency, address, shipping, and which payment methods to mock.
4. Data/integrations: demo-only fixtures first, or supplied real catalog/API/provider credentials.
5. Admin/seller scope: customer storefront only, or include a limited merchandising/seller interface.

If the user does not specify non-critical items, select sensible defaults and record the decision. Do not begin Phase 1 until the user explicitly says `proceed`.

## Phase 1 — Foundation and global shell

Deliver:

- Next.js 14 App Router and strict TypeScript scaffold.
- Tailwind, shadcn/ui, design tokens, Vazirmatn setup path, and native RTL layout.
- Theme provider with no flash of incorrect theme.
- Locale routing and typed message dictionaries.
- Providers for React Query, Zustand, and auth boundary.
- Global header, mega menu shell, search shell, footer, toast system, command palette, skeletons, error boundaries.
- Responsive root layouts and smoke-test route.
- Dependency manifest with approved version compatibility.

Output: a compiling shell with no business-page implementation beyond smoke-test content.

## Phase 2 — Domain, data, and service foundation

Deliver:

- Typed catalog, product, variant, pricing, inventory, customer, cart, order, review, promotion, and recommendation contracts.
- Consistent mock data and fixtures.
- Mock API/adapters.
- Persian normalization utilities.
- Search service interface and deterministic mock implementation.
- Recommendation provider interface and deterministic heuristic implementation.
- Event schema and local/mock event collector.
- Unit tests for money, eligibility, search normalization, and recommendation ranking.

Output: testable domain/service layer; no full page batches.

## Phase 3 — Storefront pages (one page or explicitly grouped sub-deliverable per response)

Build in this order. Do not skip or batch unrelated pages:

1. Home.
2. Category/collection listing with complete facet system.
3. Product detail with gallery and 3D viewer fallback.
4. Search results.
5. Cart.
6. Checkout.
7. Login/register.
8. Account dashboard and orders.
9. Order detail and tracking.
10. Wishlist and compare.
11. Brands and brand detail.
12. Blog and article.
13. About and contact.
14. Help/FAQ and return request surfaces.
15. Not-found and utility states.

Each page must use already-delivered domain services and components. Do not reimplement ranking/search/cart logic inside pages.

## Phase 4 — Personalization and merchandising depth

Deliver:

- Multi-placement recommendation sections.
- Session-aware personalization in heuristic mode.
- Cold-start behavior and category-based fallbacks.
- Recommendation reason labels and event attribution.
- Ranking configuration and campaign overrides.
- Experiment assignment abstraction and analytics dashboard data model.
- Unit/integration tests for eligibility, ranking, diversity, and attribution.

Do not claim production ML training unless an actual model pipeline/provider is connected.

## Phase 5 — Premium 3D and interaction polish

Deliver:

- Reusable 3D scene/viewer primitives.
- Lazy-loaded model viewer with optimized asset metadata.
- Product-card depth effects and selected hero motion.
- 360/orbit controls and variant-linked media where assets exist.
- Optional AR capability detection and fallback.
- Reduced-motion, keyboard, low-power, WebGL failure, and mobile fallback tests.

Do not add a 3D scene to every component just to increase visual density.

## Phase 6 — Advanced commerce capabilities

Deliver only the approved subset:

- Loyalty, rewards, referrals.
- Notifications and back-in-stock/price-drop preference surfaces.
- Returns and refunds workflow.
- Guided selling and visual search adapter/UI.
- Marketplace offers and seller data model.
- Support ticket/contact enhancements.

## Phase 7 — Hardening, SEO, accessibility, and performance

Deliver:

- Full accessibility audit and fixes.
- Responsive QA across target breakpoints.
- SEO metadata, sitemap, robots, JSON-LD, and canonical strategy.
- Security review of auth, checkout, upload, and private routes.
- Bundle and Core Web Vitals audits.
- Image/3D asset optimization and caching policy.
- Error/loading/empty state review.
- README, environment variable reference, mock-vs-production integration matrix, and deployment guide.

---

# 20. SELF-AUDIT GATE

At the end of each phase, output this checklist verbatim and mark each line PASS / FAIL / N/A with a concise reason:

```text
PHASE [N] — SELF-AUDIT
[ ] TypeScript strict types; no any / no unsafe suppression
[ ] Exported public utilities have useful JSDoc
[ ] Components and modules remain focused; no oversized god components
[ ] Images have correct alt text; forms have accessible labels
[ ] Keyboard navigation and visible focus work
[ ] Reduced-motion behavior is respected
[ ] No console errors, dead code, or unused imports
[ ] No TODOs, fake implementation claims, or truncated files
[ ] Relevant unit/component/e2e tests pass
[ ] Core and lazy bundle budgets are measured and reported
[ ] URL state is synchronized where routing/filtering changed
[ ] Recommendation eligibility and attribution remain correct where touched
[ ] 3D fallback and performance rules remain correct where touched
[ ] No regression to earlier phases
```

If any applicable item fails, fix it before requesting the next phase.

---

# 21. RESPONSE CONTRACT FOR EVERY BUILD TURN

Every implementation response must contain, in this order:

1. **Phase banner** — `## PHASE N · PHASE NAME`.
2. **Short plan** — 3–6 bullets describing only this turn's deliverables.
3. **Files** — each file with its absolute path header and complete content. Do not omit unchanged context that is required to understand a patch; explicitly say when a file is unchanged.
4. **Tests and verification** — actual commands/results. Never claim a command ran if it did not.
5. **Self-Audit** — checklist from Section 20 with PASS/FAIL/N/A.
6. **Next-step gate** — one line asking whether to `proceed` to the next phase.

No filler, no repeated SRS summary, and no starting work from the next phase before permission.

---

# 22. START INSTRUCTION

The first response after receiving this specification must contain only:

1. A concise confirmation of understanding of scope, strict phase gating, algorithmic product ranking, and progressive 3D requirements.
2. Up to five genuinely necessary Phase 0 questions.
3. The proposed folder tree from Section 5.4, adjusted only if a clear technical reason exists.
4. The actual `app/globals.css` content implementing the approved design tokens and RTL-safe base styles.
5. The list of shadcn/ui components to initialize in Phase 1.

Then stop. Do not scaffold Phase 1 until the user explicitly replies `proceed`.

---

# 23. IMPLEMENTATION NOTES AND REFERENCE DOCUMENTATION

These references support implementation decisions; they do not replace testing against the target browser/device matrix.

- React Three Fiber introduction and React-major compatibility: https://r3f.docs.pmnd.rs/getting-started/introduction
- MDN WebXR Device API, browser support, HTTPS, and progressive-enhancement caveats: https://developer.mozilla.org/en-US/docs/Web/API/WebXR_Device_API
- Shopify product recommendation patterns, complementary/related products, and eligibility considerations: https://help.shopify.com/en/manual/online-store/storefront-search/search-and-discovery-recommendations
- Algolia AI recommendation patterns, behavioral event inputs, recommendation placements, and analytics concepts: https://www.algolia.com/products/ai-recommendations
- Algolia e-commerce search, browse, ranking, personalization, and merchandising concepts: https://www.algolia.com/industries/ecommerce

Do not copy proprietary algorithms or assume these vendors are installed. Use these references for product-pattern research and build a provider-neutral implementation unless a vendor integration is explicitly approved.
