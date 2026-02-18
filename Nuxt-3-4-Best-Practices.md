# Nuxt 4 Page Implementation Checklist
## GraphQL (Craft CMS) + Elasticsearch Standards

---

## 🎯 Purpose

This checklist defines the required implementation standards for all Nuxt 4 page templates that integrate with Craft CMS (GraphQL) and/or Elasticsearch.

All vendors and internal developers must complete these items before a ticket is considered done.

---

# 🏗 Architecture & Structure

## Page Requirements

- [ ] Use `<script setup lang="ts">`
- [ ] Use `useAsyncData()` for server-side data fetching
- [ ] Implement all remote calls in composables (`/composables/useXxx.ts`)
- [ ] Do NOT include GraphQL or Elasticsearch queries directly inside page `.vue` files
- [ ] Page should compose presentational components only (no heavy business logic)
- [ ] Throw `createError({ statusCode: 404 })` when content is not found
- [ ] Set `definePageMeta()` using server-fetched data

---

# 🔌 GraphQL (Craft CMS) Requirements

- [ ] GraphQL client configured via runtime config
- [ ] GraphQL requests executed server-side
- [ ] Queries request only required fields (avoid overfetching)
- [ ] Use slug-based lookup for single entry fetches

---

# 🔎 Elasticsearch Requirements (If Applicable)

- [ ] Execute ES queries through Nitro server endpoint or server composable
- [ ] ES credentials not exposed to client
- [ ] Shallow pagination uses `from` + `size`
- [ ] Limit page size (20–50 results max)
- [ ] Sanitize user input before sending to ES

---

# ⚡ Performance & Caching

- [ ] `useAsyncData` key is stable and descriptive (e.g., `page-blog-${slug}`)
- [ ] TTL / cache strategy documented
- [ ] Editorial pages use SSG when possible
- [ ] Search pages use SSR or hybrid rendering appropriately
- [ ] No duplicate fetching between server and client hydration

---

# 🧩 Component & UI Practices

- [ ] Use shared component library where possible
- [ ] All components receive typed props
- [ ] Use semantic HTML (`main`, `article`, `header`)
- [ ] Include one `<h1>` per page
- [ ] Images include alt text
- [ ] Handle loading and error states gracefully

---

# 🛡 Security & Configuration

- [ ] API keys stored in runtime config (server-only)
- [ ] No secrets exposed in client bundle
- [ ] Server endpoints validate input
- [ ] Errors logged appropriately (Sentry or equivalent if configured)

---

# 🧪 Testing & CI

- [ ] Composables have unit tests (mocked API responses)
- [ ] At least one page smoke test passes
- [ ] Local build succeeds
- [ ] Generate step executed if page relies on prebuilt ES data
- [ ] CI pipeline passes (lint, build, tests)

---

# 📚 Documentation

- [ ] README updated if new composables or endpoints added
- [ ] Cache key strategy documented in code comments
- [ ] Pagination approach documented if implemented
- [ ] Migration note added if schema/query changed

---

# 🚫 Explicit Do NOTs

- [ ] Do NOT embed GraphQL queries directly in page templates
- [ ] Do NOT expose Elasticsearch credentials to frontend
- [ ] Do NOT request entire collections when pagination exists

---

# ✅ Definition of Done

A page implementation is complete when:

- [ ] All checklist items above are satisfied
- [ ] Code reviewed and approved
- [ ] CI passes
- [ ] Documentation updated

