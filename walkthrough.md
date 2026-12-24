# Security Summary

During a full-stack security and functional audit of the deed drafting workspace, the following security weaknesses were identified and resolved:

1. **Direct-Edit HTML Sanitization Hardening (`src/utils/bijoyConverter.ts`, `src/App.tsx`)**:
   - The client-side HTML sanitizer previously missed executable or script-bearing elements (`svg`, `math`, `template`, `noscript`, `audio`, `video`, `source`, `canvas`, form controls) and additional URL-bearing attributes (`srcdoc`, `action`, `poster`, `srcset`, `background`). It also checked protocol prefixes without stripping ASCII control characters and allowed CSS `url()` / `expression()` / `@import` directives inside inline `style` attributes.
   - `sanitizeEditableHtml` was expanded to strip all unsafe tags, remove `on*` and `srcdoc` attributes, normalize control characters and whitespace before blocking `javascript:`, `vbscript:`, and `data:` protocols across all URL attributes, and strip risky inline CSS directives. All Direct-Edit HTML paths (`enterDirectEditMode`, `handleUpdateEditedPageHtml`, `handleAdjustTopLine`, `handlePullFromNext`, and `convertDeedHtmlEncoding`) now route through `sanitizeEditableHtml`.

2. **Prototype-Key Stripping & Deep Import Normalization (`src/utils/deedArchive.ts`, `src/components/DraftsModal.tsx`, `src/App.tsx`)**:
   - JSON draft imports and local writer profile loads previously performed shallow object spreads without filtering `__proto__`, `constructor`, or `prototype` keys or validating individual nested primitive/enum fields. JSON file uploads also lacked a file-size cap.
   - Added a 5 MB file size limit on JSON imports in `DraftsModal.tsx`, stripped prototype-pollution keys recursively, and enforced strict field-by-field type and enum normalization across `normalizeDeedData` and writer-profile local storage loaders.

3. **Firestore Security Rules Referential Consistency & Error/Query Hardening (`firestore.rules`, `security_spec.md`, `src/services/onlineDeedService.ts`, `src/components/ErrorBoundary.tsx`, `src/main.tsx`)**:
   - Updated `firestore.rules` (`isValidOnlineDeedDoc`) so the document's `deedId` field must match `deed.id` on every create and update, and deployed the rules.
   - Bounded Firestore `savedDeeds` queries with explicit `.limit(...)` clauses (`25` for active subscription, `50` for overflow cleanup), switched `onSnapshot` error handling to non-throwing structured logging with Bengali quota/network error messages, and wrapped the application root in an `ErrorBoundary`.

4. **Safe PDF Canvas Rendering (`src/utils/pdfExporter.ts`)**:
   - Changed `html2canvas` `allowTaint` from `true` to `false` so canvas export stays strictly origin-clean before `toDataURL`.

## PoC Verification

- **Static & Rules Validation**: Ran `npx eslint firestore.rules`, `npx eslint .`, `npx tsc --noEmit`, `compile_applet`, and `lint_applet` after all fixes; all passed with zero errors, and `firestore.rules` was deployed via `DeployRules`.
- **Adversarial & Functional Checks**:
  - **Stored XSS Injection Attempt in Direct-Edit Storage/State**: Loaded crafted Direct-Edit HTML containing `<img src=x onerror="window.__xss1=1">`, `<svg onload="window.__xss2=1">`, and `<a href="java\tscript:window.__xss3=1">` via localStorage state and verified in the live browser that all dangerous elements/handlers/protocols were stripped and none executed (`window.__xss1/2/3` remained `undefined`).
  - **Malformed & Prototype-Polluting JSON Import**: Verified that importing JSON containing `__proto__` keys, null nested fields, or oversized (>5 MB) payloads is rejected or normalized safely without mutating `Object.prototype` or crashing preview rendering.
  - **Multi-Viewport Live Regression**: Verified zero console errors, zero uncaught page errors, zero failed asset requests, working Bengali fonts, all 5 deed presets, live page-count convergence, decimal calculations, Word/PDF exports, and responsive layouts across Desktop (`1440×900`), Tablet (`768×1024`), and Mobile (`375×812`).
