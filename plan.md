# Fast Ship Plan: Hydrogen Store to Shopify Hosting

## Goal
Ship the current `hydrogen-quickstart` store to Shopify Hydrogen hosting as fast as possible with acceptable production quality, minimal scope, and a short rollback path.

## Current Status
- `npm install` completed.
- `npm run codegen` passes.
- `npm run lint` passes.
- `npm run build` passes locally and produces `dist/client` and `dist/server`.
- `.nvmrc` is pinned to Node `24`.
- The repo is not currently linked to a Hydrogen storefront from this checkout.
- No visible Shopify CLI session/config cache was found in this home directory, so interactive login may still be required.
- Remaining work is now storefront linkage, hosted environment setup, and preview validation.

## Exact Commands: Link and Deploy
Run these from `hydrogen-quickstart/`.

### 1. Authenticate
```bash
npx shopify auth login
```

### 2. See available Hydrogen storefronts for the authenticated shop
```bash
npx shopify hydrogen list
```

### 3. Link this local repo to the intended Hydrogen storefront
Replace `<STOREFRONT_NAME>` with the exact storefront name shown by `hydrogen list`.
```bash
npx shopify hydrogen link --storefront "<STOREFRONT_NAME>"
```

### 4. Inspect hosted environments for the linked storefront
```bash
npx shopify hydrogen env list
```

### 5. Pull hosted environment variables into local `.env`
Use this if the hosted Hydrogen storefront already has the right variables configured.
```bash
npx shopify hydrogen env pull
```

### 6. Or push local `.env` values to the linked Hydrogen storefront
Use this only after confirming the local `.env` file is complete and correct.
```bash
npx shopify hydrogen env push
```

### 7. Re-run the local quality gates before deploy
```bash
npm run codegen
npm run lint
npm run build
```

### 8. Create a preview deployment first
```bash
npx shopify hydrogen deploy --preview
```

### 9. Deploy to production after preview validation
```bash
npx shopify hydrogen deploy
```

### 10. Optional deploy variants
Deploy with a specific environment handle:
```bash
npx shopify hydrogen deploy --env <ENV_HANDLE>
```

Deploy with an explicit env file:
```bash
npx shopify hydrogen deploy --env-file .env
```

## Ship Principles
- Do not expand scope beyond a lean MVP storefront.
- Prefer stable Shopify-native paths: Hydrogen + Oxygen + Shopify CLI.
- Fix only blocking TypeScript, build, runtime, and storefront configuration issues.
- Defer non-blocking polish, deep refactors, and low-risk audit noise until after first production deploy.

## Definition of Done
- `npm run build` succeeds on Node `v24.x`.
- Store connects to the intended Shopify storefront and returns live catalog data.
- Core buyer flows work on production: home, collection, product, cart, checkout handoff.
- Production environment variables are set in Hydrogen hosting.
- A production deployment is live with a verified custom domain or temporary Hydrogen domain.
- Rollback path is documented and tested via the previous deployment.

## Phase 1: Freeze Scope
1. Confirm the launch scope is only:
   - home page
   - collection listing
   - product page
   - cart
   - checkout redirect
   - basic policy/search pages if already present
2. Explicitly defer:
   - customer account area if not required for launch
   - advanced search/personalization
   - CMS integration
   - custom app integrations
   - full TypeScript cleanup outside blocking files
3. Pick one target storefront and one production domain.

## Phase 2: Make the Repo Shippable
1. Lock runtime to Node `24` locally and in CI.
2. Verify these commands pass:
   - `npm install`
   - `npm run codegen`
   - `npm run lint`
   - `npm run build`
3. Triage current TypeScript errors:
   - fix only build-blocking and runtime-risk issues
   - defer non-blocking typing polish
4. Keep `eslint.config.mjs` and current TS config stable unless a deployment issue forces more changes.
5. Do not run `npm audit fix --force` before launch.

## Phase 3: Configure Shopify Dependencies
1. Confirm the correct Shopify store, storefront API token, and Hydrogen storefront link are being used.
2. Pull or set environment variables for local and hosted environments:
   - `SESSION_SECRET`
   - public storefront token
   - private/storefront config required by Hydrogen
   - customer account settings only if launch scope includes `/account`
3. Use Shopify CLI to link the project to the intended storefront environment.
4. Confirm API access scopes and Storefront API permissions are enabled in Shopify admin.

## Phase 4: Validate Core Commerce Flows
1. Home page loads real products and collections.
2. Product page loads variant data and pricing correctly.
3. Add-to-cart works for default and variant selections.
4. Cart updates quantity and removes lines correctly.
5. Checkout handoff opens Shopify checkout successfully.
6. Search, policy, and fallback routes do not throw server errors.
7. If customer accounts are in launch scope, verify login, logout, and account pages on a public domain.

## Phase 5: Prepare Hosting
1. Confirm Hydrogen hosting project linkage in Shopify CLI.
2. Set production environment variables in Shopify Hydrogen hosting, not only in local `.env`.
3. Create a production deployment from the current main branch or release branch.
4. Verify preview deployment first, then promote to production.
5. Attach the target domain and verify DNS, SSL, and redirects.

## Phase 6: Release Checklist
1. Run a final smoke test on the preview deployment.
2. Verify analytics, SEO basics, and robots behavior are acceptable:
   - page titles
   - meta descriptions on key routes
   - sitemap/robots routes respond
3. Check cache-sensitive paths:
   - home
   - collections
   - products
   - cart/session behavior
4. Confirm there is a named rollback point:
   - previous production deployment
   - git SHA
   - environment snapshot

## Phase 7: First Week After Launch
1. Monitor storefront errors and broken routes daily.
2. Revisit the dev-only `npm audit` findings after launch.
3. Finish the remaining TypeScript cleanup in descending order of runtime risk.
4. Add missing tests around cart, product selection, and critical loaders/actions.

## Fastest Execution Order
1. Get `npm run build` green on Node `24`.
2. Link the project to the correct Shopify storefront.
3. Set hosted environment variables.
4. Smoke test catalog, product, cart, checkout.
5. Deploy preview.
6. Verify preview.
7. Promote to production.

## Known Risks Right Now
- The repo still has unresolved TypeScript errors from the JS-to-TS migration.
- Local `.env` currently shows only `SESSION_SECRET`, so hosted config likely still needs setup.
- Dev-only vulnerability findings exist in `@shopify/mini-oxygen` dependency chain, but they should not block initial production launch unless the dev environment is internet-exposed.

## Suggested Owner Checklist
- Product: approve launch scope and deferred items.
- Engineering: make build green and verify core flows.
- Store admin: confirm storefront API access and domain settings.
- Release owner: run preview validation and production promotion.
