Dr. Unslopovich's diagnosis
Verdict: Two primary inputs hide their keyboard focus ring, and the entire app lives in React state with no URLs for the back button.
Stack: React 18, TypeScript, Tailwind CSS v4, Vite, Lucide + Phosphor icons (web app with source: microservices/shoploc-frontend)
Reviewed: Full customer shopping & multi-store cart flow, login, customer profile, merchant stock manager, and merchant order dashboard (code only; Profile: Web app with source)
Score: 16/24 Outpatient  Task path 3 · Truth 3 · Native fit ~2 · States ~3 · Access ~2 · Specificity 3
Performance: Not profiled. Static leads: unvirtualized product/merchant/order grids and un-dimensioned <img> in ProductArtwork.tsx:65 (check container aspect ratio at runtime).

Critical
- microservices/shoploc-frontend/src/components/MultiStoreCart.tsx:322 Hero search <input id="hero-search"> uses focus:outline-none inside a form wrapper with no focus-within ring, leaving keyboard users with no visible focus indicator -> Add focus-within:ring-2 focus-within:ring-accent focus-within:ring-offset-2 focus-within:ring-offset-brand on the parent <form> (or remove focus:outline-none).
- microservices/shoploc-frontend/src/components/StockManager.tsx:184 Merchant stock quantity <input type="number"> uses focus:outline-none inside a bordered pill with no focus-within ring, hiding keyboard focus -> Add focus-within:ring-2 focus-within:ring-brand on the pill wrapper.

Noticeable
- microservices/shoploc-frontend/src/App.tsx:18-27 All views (showLogin, customerTab, merchantTab) and catalog filters live only in React state with no URL routing, so the browser Back button cannot navigate and views/filters cannot be shared -> Sync primary views and catalog filters with URL path/search params.
- microservices/shoploc-frontend/src/App.tsx:318-325 Toast container lacks role="status" and aria-live="polite", and reload/stock errors in lines 87, 106, 192 rely on a 3.5s auto-dismissing toast -> Add aria-live="polite" to the toast and keep actionable errors inline.
- microservices/shoploc-frontend/src/App.tsx:396-402 Footer renders "Commerces partenaires", "Conditions d'utilisation", and "Aide" as static <span> elements that read like links but do nothing -> Convert to real links/actions or remove non-interactive link labels.
- microservices/shoploc-frontend/src/components/MultiStoreCart.tsx:625 Merchant card uses transition-all -> Replace with transition-[border-color,box-shadow] to avoid animating layout properties.
- microservices/shoploc-frontend/src/components/ProductArtwork.tsx:68,80 Product image and icon tile scale up on hover (group-hover:scale-[1.03] and group-hover:scale-105) -> Use a subtle surface or border color change instead of scaling cards on hover.
- microservices/shoploc-frontend/src/components/CustomerProfilePage.tsx:203 & MultiStoreCart.tsx:311 animate-spin and smooth scrollIntoView have no prefers-reduced-motion fallback -> Guard animations with motion-reduce:animate-none and respect prefers-reduced-motion for smooth scroll.
- microservices/shoploc-frontend/src/App.tsx & MultiStoreCart.tsx (suspected performance) Product, merchant, and order lists map directly without virtualization, and ProductArtwork.tsx:65 renders <img> without explicit width/height attributes -> Profile list rendering with realistic catalog sizes and verify CLS.

Minor
- microservices/shoploc-frontend/src/App.css:1-42 Unused Vite starter stylesheet remains in src/ with colored glow drop-shadows (#646cffaa, #61dafbaa) -> Delete App.css if unimported, or remove starter rules.
- microservices/shoploc-frontend/src/components/CustomerProfilePage.tsx:110,284,303; MerchantOrderDashboard.tsx:88; MultiStoreCart.tsx:297,1040; Navbar.tsx:107; ProductArtwork.tsx:83; StockManager.tsx:41 (9 occurrences) Tracked uppercase eyebrow/badge labels (uppercase tracking-wide/widest) -> Switch to sentence case in the body face without letter-spacing, or let the heading carry the section.
- microservices/shoploc-frontend/src/components/LoginPage.tsx:160; MerchantOrderDashboard.tsx:92; Navbar.tsx:211 (3 occurrences) Em dash ("—") in short UI copy and aria-labels -> Replace with a colon, comma, or middle dot matching the rest of the French copy.

Worth keeping
- microservices/shoploc-frontend/src/index.css:11-26 Cohesive "Brique de Lille" palette (#9c3d27, #fbf7f2, Bricolage Grotesque) with documented WCAG AA contrast ratios and a global :focus-visible rule (lines 59-62).
- microservices/shoploc-frontend/src/components/MultiStoreCart.tsx:126,913-939 Real Escape-key dismissal on the cart drawer and location popover, plus explicit loading, empty, and LoadErrorState with retry.

Not checked
- Live rendered UI in browser (375, 768, 1280, 1920 px, dark mode, 200% zoom, and DOM probe contrast/target measurements) — reviewed from code only.
- Performance not profiled (no Lighthouse or DevTools trace on a production build).
- Screen reader navigation and keyboard tab order in a running browser.
