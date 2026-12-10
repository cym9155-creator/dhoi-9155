# Graph Report - dhoi-9155  (2026-12-10)

## Corpus Check
- 46 files · ~7,184 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 2 file(s) not represented in the graph (top: (none) 1, .ico 1)

## Summary
- 187 nodes · 375 edges · 11 communities (8 shown, 3 thin omitted)
- Extraction: 99% EXTRACTED · 1% INFERRED · 0% AMBIGUOUS · INFERRED: 4 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `6aacd899`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- package.json
- admin/page.tsx
- auth
- compilerOptions
- layout.tsx
- product.ts
- README.md
- vercel.json
- CLAUDE.md
- postcss.config.mjs
- { GET, POST }

## God Nodes (most connected - your core abstractions)
1. `auth` - 24 edges
2. `next` - 19 edges
3. `compilerOptions` - 16 edges
4. `isAdmin()` - 11 edges
5. `getProduct()` - 10 edges
6. `AdminPage()` - 9 edges
7. `SuccessPage()` - 7 edges
8. `hasPurchased()` - 7 edges
9. `addProduct()` - 6 edges
10. `addNotice()` - 6 edges

## Surprising Connections (you probably didn't know these)
- `assertAdmin()` --calls--> `auth`  [EXTRACTED]
  app/actions/admin.ts → auth.ts
- `handleSubmit()` --calls--> `addProduct()`  [EXTRACTED]
  components/admin/ProductForm.tsx → app/actions/admin.ts
- `assertAdmin()` --calls--> `auth`  [EXTRACTED]
  app/actions/notices.ts → auth.ts
- `handleSubmit()` --calls--> `addNotice()`  [EXTRACTED]
  components/admin/NoticeForm.tsx → app/actions/notices.ts
- `AdminPage()` --calls--> `auth`  [EXTRACTED]
  app/admin/page.tsx → auth.ts

## Import Cycles
- None detected.

## Communities (11 total, 3 thin omitted)

### Community 0 - "package.json"
Cohesion: 0.06
Nodes (42): Props, TossPaymentButton(), eslintConfig, dependencies, next@16.1.6, nodemailer@^8.0.1, react@19.2.3, react-dom@19.2.3 (+34 more)

### Community 1 - "admin/page.tsx"
Cohesion: 0.10
Nodes (29): addProduct(), assertAdmin(), removeProduct(), addNotice(), assertAdmin(), removeNotice(), AdminPage(), CATEGORY_COLOR (+21 more)

### Community 2 - "auth"
Cohesion: 0.14
Nodes (23): purchaseProduct(), CheckoutPage(), confirmPayment(), SuccessPage(), DashboardPage(), DownloadsPage(), TYPE_LABEL, ProductPage() (+15 more)

### Community 3 - "compilerOptions"
Cohesion: 0.11
Nodes (18): compilerOptions, allowJs, esModuleInterop, incremental, isolatedModules, jsx, lib, module (+10 more)

### Community 4 - "layout.tsx"
Cohesion: 0.21
Nodes (10): geistMono, geistSans, metadata, RootLayout(), LoginPage(), SessionProvider(), SignInButton(), SignOutButton() (+2 more)

### Community 5 - "product.ts"
Cohesion: 0.23
Nodes (11): HomePage(), ProductCard(), TYPE_COLOR, TYPE_LABEL, ProductGrid(), buildReceiptHtml(), createTransporter(), sendReceiptEmail() (+3 more)

### Community 6 - "README.md"
Cohesion: 0.50
Nodes (3): Deploy on Vercel, Getting Started, Learn More

### Community 7 - "vercel.json"
Cohesion: 0.50
Nodes (3): buildCommand, framework, installCommand

## Knowledge Gaps
- **1 isolated node(s):** `{ GET, POST }`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 57 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **3 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `next` connect `admin/page.tsx` to `package.json`, `auth`, `layout.tsx`, `product.ts`?**
  _High betweenness centrality (0.242) - this node is a cross-community bridge._
- **What connects `{ GET, POST }` to the rest of the system?**
  _1 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `package.json` be split into smaller, more focused modules?**
  _Cohesion score 0.05893719806763285 - nodes in this community are weakly interconnected._
- **Why does `auth` connect `auth` to `admin/page.tsx`, `layout.tsx`?**
  _High betweenness centrality (0.071) - this node is a cross-community bridge._
- **Should `admin/page.tsx` be split into smaller, more focused modules?**
  _Cohesion score 0.10409745293466224 - nodes in this community are weakly interconnected._
- **Why does `@vercel/postgres` connect `package.json` to `admin/page.tsx`, `auth`?**
  _High betweenness centrality (0.042) - this node is a cross-community bridge._
- **Should `auth` be split into smaller, more focused modules?**
  _Cohesion score 0.1408199643493761 - nodes in this community are weakly interconnected._