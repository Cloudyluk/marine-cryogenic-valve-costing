# 船用低温阀门竞争产品选型库 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a Chinese, static GitHub Pages product-selection library for researching and comparing publicly documented marine cryogenic valve competitors.

**Architecture:** A Vite React single-page application loads a typed local competitor dataset and evaluates all filters, sorting, comparison selections, and detail panels in the browser. Domain types and filter functions remain separate from UI components so that future data additions do not change selection logic; GitHub Actions builds the same static bundle used locally.

**Tech Stack:** React, TypeScript, Vite, Vitest, Testing Library, native CSS, GitHub Actions Pages.

## Global Constraints

- Use only static client-side data and browser state; do not add a server, log-in, or supplier-site integration.
- Each competitor record must display `公开证实`, `公开资料推断`, or `待厂家确认`, a source URL, and a verification date.
- Do not present brand-level information as a guarantee for every product model.
- Preserve Chinese industrial-information styling: deep-sea blue, ice-white background, and engineering orange only for warnings/status/actions.
- Build with relative asset paths suitable for a GitHub Pages project subpath.
- Support keyboard focus, semantic tables, readable contrast, desktop comparison, and narrow-screen layouts without horizontal page overflow.

---

### Task 1: Scaffold the static application and deployment path

**Files:**
- Create: `package.json`
- Create: `vite.config.ts`
- Create: `tsconfig.json`
- Create: `index.html`
- Create: `src/main.tsx`
- Create: `src/styles/base.css`
- Create: `.github/workflows/deploy-pages.yml`

**Interfaces:**
- Produces: `npm run dev`, `npm run build`, `npm run test`; the later UI task mounts `App` from `src/App.tsx`.

- [ ] **Step 1: Create the Vite and TypeScript manifest with test commands**

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "test": "vitest run"
  },
  "dependencies": { "@vitejs/plugin-react": "latest", "vite": "latest", "react": "latest", "react-dom": "latest" },
  "devDependencies": { "@testing-library/jest-dom": "latest", "@testing-library/react": "latest", "@types/react": "latest", "@types/react-dom": "latest", "jsdom": "latest", "typescript": "latest", "vitest": "latest" }
}
```

- [ ] **Step 2: Implement Vite configuration with a relative production base**

```ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({ base: './', plugins: [react()], test: { environment: 'jsdom' } })
```

- [ ] **Step 3: Add the entry point and global CSS reset**

```tsx
import { createRoot } from 'react-dom/client'
import { App } from './App'
import './styles/base.css'

createRoot(document.getElementById('root')!).render(<App />)
```

- [ ] **Step 4: Add the Pages workflow**

```yaml
name: Deploy GitHub Pages
on:
  push: { branches: [main] }
  workflow_dispatch:
permissions: { contents: read, pages: write, id-token: write }
jobs:
  deploy:
    environment: { name: github-pages, url: ${{ steps.deployment.outputs.page_url }} }
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 22, cache: npm }
      - run: npm ci
      - run: npm run build
      - uses: actions/upload-pages-artifact@v3
        with: { path: dist }
      - id: deployment
        uses: actions/deploy-pages@v4
```

- [ ] **Step 5: Install dependencies and validate a production build**

Run: `npm install && npm run build`

Expected: `vite build` exits with code 0 and creates `dist/index.html`.

### Visual concept gate: Approve the reference before application code

**Files:**
- Create: a generated desktop selection-workbench concept image
- Create: a generated mobile selection-workbench concept image

- [ ] **Step 1: Generate the reference concepts with Image Gen**

Generate one readable desktop first viewport and one mobile viewport. Preserve the approved deep-sea blue, ice-white, engineering-orange visual system; use a compact header, a labelled filter rail, semantic-looking data table, evidence-status tags, and a comparison rail. Do not add marketing imagery, fictional performance claims, decorative cards, hero eyebrows, or badges.

- [ ] **Step 2: Get user approval for the generated visual reference**

Present the desktop and mobile images in the task, then wait for approval. Treat the accepted images as the visual source of truth for Tasks 2–5.

### Task 2: Define evidence-aware competitor data and selection logic

**Files:**
- Create: `src/data/types.ts`
- Create: `src/data/competitors.ts`
- Create: `src/data/sources.ts`
- Create: `src/lib/selection.ts`
- Create: `src/lib/selection.test.ts`

**Interfaces:**
- Produces: `ValveSeries`, `EvidenceLevel`, `FilterState`, `defaultFilters`, `filterSeries(series, filters)`, `toggleComparison(ids, id)`.
- Consumes: no UI modules; later components import these symbols directly.

- [ ] **Step 1: Write failing domain tests**

```ts
import { describe, expect, it } from 'vitest'
import { filterSeries, toggleComparison } from './selection'
import { valveSeries } from '../data/competitors'

describe('filterSeries', () => {
  it('keeps only −196 °C ball valves when both filters are selected', () => {
    expect(filterSeries(valveSeries, { type: '球阀', minTemperature: -196 }).every(item => item.type === '球阀' && item.minTemperature <= -196)).toBe(true)
  })
})

describe('toggleComparison', () => {
  it('limits the comparison set to four entries', () => {
    expect(toggleComparison(['a', 'b', 'c', 'd'], 'e')).toEqual(['a', 'b', 'c', 'd'])
  })
})
```

- [ ] **Step 2: Run tests to confirm missing-module failure**

Run: `npm run test -- src/lib/selection.test.ts`

Expected: FAIL because `selection.ts` and `competitors.ts` do not exist.

- [ ] **Step 3: Implement typed data and pure filter helpers**

```ts
export type EvidenceLevel = '公开证实' | '公开资料推断' | '待厂家确认'
export interface ValveSeries { id: string; brand: string; region: '中国' | '欧洲' | '北美'; type: string; applications: string[]; media: string[]; minTemperature: number; pressure: string; size: string; connection: string[]; classSocieties: string[]; evidence: EvidenceLevel; verifiedAt: string; sources: { label: string; url: string }[]; notes: string[] }
export interface FilterState { query: string; brand: string; region: string; type: string; application: string; minTemperature: number | null; classSociety: string }
export const defaultFilters: FilterState = { query: '', brand: '', region: '', type: '', application: '', minTemperature: null, classSociety: '' }

export function filterSeries(items: ValveSeries[], filters: FilterState) {
  const q = filters.query.trim().toLowerCase()
  return items.filter(item => (!q || [item.brand, item.type, ...item.applications, ...item.media].join(' ').toLowerCase().includes(q)) && (!filters.brand || item.brand === filters.brand) && (!filters.region || item.region === filters.region) && (!filters.type || item.type === filters.type) && (!filters.application || item.applications.includes(filters.application)) && (filters.minTemperature === null || item.minTemperature <= filters.minTemperature) && (!filters.classSociety || item.classSocieties.includes(filters.classSociety)))
}
export function toggleComparison(ids: string[], id: string) { return ids.includes(id) ? ids.filter(value => value !== id) : ids.length === 4 ? ids : [...ids, id] }
```

- [ ] **Step 4: Populate representative series only with traceable public sources**

Add at least eight records across Neway, Furui, Parker Bestobell, KLINGER Westad, OMB, Emerson, and Baker Hughes. Include the official source URL and verification date on every record. Record unavailable per-series values as `待厂家确认`, not invented numeric data.

- [ ] **Step 5: Run the data-logic test suite**

Run: `npm run test -- src/lib/selection.test.ts`

Expected: PASS with two tests.

### Task 3: Build filters, results, comparison, and detail interactions

**Files:**
- Create: `src/App.tsx`
- Create: `src/components/FilterPanel.tsx`
- Create: `src/components/ResultsTable.tsx`
- Create: `src/components/ComparisonPanel.tsx`
- Create: `src/components/ValveDetail.tsx`
- Create: `src/components/StatusTag.tsx`
- Create: `src/App.test.tsx`

**Interfaces:**
- Consumes: `ValveSeries`, `FilterState`, `defaultFilters`, `filterSeries`, `toggleComparison`, and `valveSeries` from Task 2.
- Produces: usable in-browser filtering, up-to-four series comparison, and a keyboard-dismissible detail dialog.

- [ ] **Step 1: Write a failing interaction test**

```tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { App } from './App'

it('filters by valve type and opens a selected product detail', async () => {
  const user = userEvent.setup()
  render(<App />)
  await user.selectOptions(screen.getByLabelText('阀型'), '球阀')
  await user.click(screen.getAllByRole('button', { name: '查看详情' })[0])
  expect(screen.getByRole('dialog')).toBeInTheDocument()
  expect(screen.getByText('公开来源')).toBeInTheDocument()
})
```

- [ ] **Step 2: Run the test to verify it fails**

Run: `npm run test -- src/App.test.tsx`

Expected: FAIL because `App.tsx` does not exist.

- [ ] **Step 3: Implement the application composition and components**

Implement `App` with `useState<FilterState>`, `useState<string[]>`, and `useState<ValveSeries | null>`. Render the following visible copy: `船用低温阀门`, `竞争产品选型库`, `筛选条件`, `对比`, `公开来源`, and `以项目数据表、船级社认可及单阀证书为准`.

`FilterPanel` must use labelled native controls for keyword, brand, region, type, application, temperature, and class society. `ResultsTable` must be a semantic `table` with a selectable comparison checkbox and `查看详情` button per result. `ValveDetail` must render `<dialog aria-label="产品详情">`, the evidence tag, specifications, notes, and source links with `target="_blank" rel="noreferrer"`. `ComparisonPanel` must only appear when selections exist, list comparable fields, and offer removal buttons.

- [ ] **Step 4: Run interaction tests**

Run: `npm run test -- src/App.test.tsx`

Expected: PASS; the filter limits results and the dialog exposes the source area.

### Task 4: Apply the approved industrial visual system and responsive behavior

**Files:**
- Create: `src/styles/app.css`
- Modify: `src/App.tsx`
- Modify: `src/styles/base.css`

**Interfaces:**
- Consumes: component class names from Task 3.
- Produces: desktop selection-workbench layout and mobile-safe single-column layout.

- [ ] **Step 1: Extract design tokens into CSS custom properties**

```css
:root { --navy: #073b5c; --blue: #0c6387; --ice: #f4f9fb; --ink: #17242b; --muted: #5c6b73; --line: #d4e2e8; --orange: #d96a29; --radius: 12px; }
* { box-sizing: border-box; }
body { margin: 0; min-width: 320px; color: var(--ink); background: var(--ice); font-family: Inter, "Noto Sans SC", system-ui, sans-serif; }
button, input, select { font: inherit; }
button:focus-visible, a:focus-visible, select:focus-visible, input:focus-visible { outline: 3px solid #f2a65a; outline-offset: 2px; }
```

- [ ] **Step 2: Implement responsive layout rules**

Use a centred `max-width: 1440px` workbench grid on desktop with a filter rail and an overflow-contained results region. At `max-width: 860px`, stack controls and use a scrollable table wrapper only inside the table region; keep the document body at `overflow-x: hidden`. At `max-width: 560px`, turn comparison rows into labelled field blocks and make action buttons full-width.

- [ ] **Step 3: Build and run automated interaction checks**

Run: `npm run build && npm run test`

Expected: build exits 0 and all Vitest tests pass.

### Task 5: Verify rendered behavior and package handoff material

**Files:**
- Create: `README.md`
- Modify: `.github/workflows/deploy-pages.yml` only if the local Pages build shows a path issue.

**Interfaces:**
- Consumes: completed static app from Tasks 1–4.
- Produces: deployment instructions and visual verification evidence.

- [ ] **Step 1: Document local use and GitHub Pages publishing**

Include these exact commands and guidance in `README.md`:

```bash
npm install
npm run dev
npm run build
```

State that GitHub Pages must be set to “GitHub Actions”, data lives in `src/data/competitors.ts`, and product data is competitive intelligence rather than a quote, certified datasheet, or warranty.

- [ ] **Step 2: Launch the local server and inspect desktop behavior**

Run: `npm run dev -- --host 127.0.0.1`.

Use the built-in browser to open the local address, filter a valve type, select two records, open and close detail, and inspect all visible source links.

- [ ] **Step 3: Inspect a narrow viewport**

Set a 390 px-wide viewport, repeat the filter and detail flows, and confirm that the page itself has no horizontal scroll while the parameter table remains readable within its dedicated wrapper.

- [ ] **Step 4: Capture and compare visual evidence**

Capture the latest desktop and mobile screenshots, inspect them with `view_image`, and compare them to the accepted Image Gen concepts. Record five checks: header hierarchy, palette, table density, status-tag visibility, comparison behavior, and mobile overflow. Correct all material deviations before handoff.

- [ ] **Step 5: Final validation**

Run: `npm run build && npm run test`.

Expected: exit code 0; the final answer links the project root, the README, and the deployed URL only if a repository deployment has actually occurred.
