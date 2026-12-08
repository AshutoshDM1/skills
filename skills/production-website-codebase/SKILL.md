---
name: production-website-codebase
description: >-
  Unified production-grade Next.js website architecture skill containing all 7 core sub-skills inside references/: modern frontend stack audit (shadcn, hugeicons, motion, zustand, TanStack Query), API service client (src/services/), data-fetching hooks (src/hooks/), modular route & folder structure (src/modules/, Folds/, thin src/app/ adapters), shared brand blocks (src/shared/), component architecture (props-based vs. compound), and modular SEO & JSON-LD metadata (src/metadata/). Always prompts the user via the IDE's interactive choice tool to either execute everything at once or run only selected sub-skills.
license: MIT
---

# Production Website Codebase Blueprint

This skill is the **unified master orchestrator** for scaffolding, auditing, and modernizing a production-grade Next.js **website codebase**. All architectural sub-skills live inside [`./references/`](./references/) and can be executed **all at once** or **individually (1, 2, or any chosen subset)**.

---

## MANDATORY FIRST STEP: Interactive Execution Scope Prompt

> [!CAUTION]
> **STRICT REQUIREMENT — DO NOT SKIP THIS STEP.**
> Whenever this skill is invoked, the AI agent **MUST, BEFORE modifying any files or executing any sub-skills, ask the user** whether they want to:
> 1. **Execute Everything (All Sub-Skills at Once)** — activate, audit, and set up the entire production website architecture (`Phases 1–7`), **OR**
> 2. **Choose Specific Sub-Skill(s) Only** — select 1, 2, or any subset (for example, only **Modular SEO & Metadata** or **Modules Folder Structure**), which the agent will agree to and execute exclusively.

### Required Choice-Tool Invocation

You **MUST** invoke your active AI IDE's native interactive choice / multiple-choice tool rather than guessing or proceeding silently:
- **Antigravity**: Invoke `ask_question` with `is_multi_select: true`.
- **Claude Code**: Invoke `AskUserQuestion` with `multiSelect: true`.
- **Cursor / Windsurf / Other AI IDEs**: Invoke the IDE's built-in interactive user-choice / question tool.
- **Plain CLI / Text-Only Fallback** *(only if no interactive choice tool exists in your runtime)*: Present the numbered options below in chat and wait for the user's reply before touching any files.

### Exact Interactive Prompt Template

Pass this question and options list to your interactive choice tool:

- **Question**: `"How would you like to run the Production Website Codebase skill? Select 'Execute Everything' to set up all 7 sub-skills at once, or pick only the specific sub-skill(s) you want."`
- **Multi-select**: `true` (`is_multi_select: true` / `multiSelect: true`)
- **Options**:
  1. `Execute Everything (All 7 Sub-Skills at Once) — Full production website audit & setup`
  2. `Modern Frontend Stack — Audit/setup shadcn, hugeicons, motion, zustand, TanStack Query`
  3. `API Service Client — Fail-fast apiClient.ts & PascalCase src/services/`
  4. `Data Fetching Client — QueryClientProvider & TanStack Query hooks in src/hooks/`
  5. `Modules Folder Structure — Thin src/app/ adapters, src/modules/, Folds/ & Components/`
  6. `Shared Folder Structure — src/shared/ with the 8 universal brand starter blocks`
  7. `Component Architecture — Props-Based vs. Compound rules & line-count thresholds`
  8. `Modular SEO & Metadata — src/metadata/ site.config.ts, route SEO & JSON-LD`

### Handling the User's Choice

Wait for the user's response before reading unnecessary reference files or modifying the repository:

1. **If the user selects `Execute Everything` (alone or alongside other items)**:
   - Confirm full-stack execution across all 7 architectural sub-skills.
   - Load and execute all reference playbooks sequentially from **Phase 1 to Phase 7**.
2. **If the user selects 1, 2, or specific sub-skill(s)**:
   - Explicitly agree to the user's selected scope (e.g., *"Agreed — running only Modular SEO & Metadata and Modules Folder Structure."*).
   - Read **ONLY** the corresponding reference file(s) from [`./references/`](./references/).
   - Execute **ONLY** the selected sub-skill(s) (in architectural order if multiple were picked) and leave unselected layers untouched.

---

## Sub-Skills Catalog (`./references/`)

| Phase | Sub-Skill | Responsibility | Reference Guide |
| :--- | :--- | :--- | :--- |
| **1** | **Modern Frontend Stack** | Audits & scores `shadcn/ui`, `hugeicons-react`, `motion`, `zustand`, `@tanstack/react-query`, `animate-ui`, and Biome/Oxlint. | [modern-frontend-stack.md](./references/modern-frontend-stack.md) |
| **2** | **API Service Client** | Fail-fast `apiClient.ts`, PascalCase `src/services/[Domain]/`, `*.service.ts` + `*.type.ts`, single root barrel. | [api-service-client.md](./references/api-service-client.md) |
| **3** | **Data Fetching Client** | `QueryClientProvider` in `src/components/Provider.tsx` & typed TanStack Query v5 hooks in `src/hooks/`. | [data-fetching-client.md](./references/data-fetching-client.md) |
| **4** | **Modules Folder Structure** | Thin 8–12 line `src/app/**/page.tsx` adapters, PascalCase `src/modules/`, `Folds/` & flat `Components/`. | [modules-folder-structure.md](./references/modules-folder-structure.md) |
| **5** | **Shared Folder Structure** | `src/shared/` brand system with the 8 starter blocks (`Section`, `BrandButton`, `HeaderText`, `DescriptionText`, `Loader`, `ErrorPage`, `Breadcrumb`, `Icons`). | [shared-folder-structure.md](./references/shared-folder-structure.md) |
| **6** | **Component Architecture** | 80–90% Props-Based vs. 10% Compound archetypes, `< 300` line threshold, and barrel policies. | [component-architecture.md](./references/component-architecture.md) |
| **7** | **Modular SEO & Metadata** | `src/metadata/site.config.ts` fail-fast env check, route SEO objects, canonical links, and Schema.org JSON-LD. | [modular-seo-structure.md](./references/modular-seo-structure.md) |

> **Extending This Skill**: To add more website sub-skills in the future, place the new guide inside [`./references/`](./references/) and add a corresponding row to the **Sub-Skills Catalog** and the **Exact Interactive Prompt Template** above.

---

## Architectural Pipeline Overview

When executing the full pipeline (or multiple connected phases), data and dependencies flow sequentially:

```text
┌─────────────────────────────────────────────────────────────┐
│ 1. MODERN FRONTEND STACK                                    │
│    Shadcn pre-install, Hugeicons, motion, Zustand, Query    │
└──────────────────────────────┬──────────────────────────────┘
                               │ feeds into
┌──────────────────────────────▼──────────────────────────────┐
│ 2. API SERVICE CLIENT                                       │
│    Fail-fast apiClient.ts & PascalCase src/services/        │
└──────────────────────────────┬──────────────────────────────┘
                               │ powers
┌──────────────────────────────▼──────────────────────────────┐
│ 3. DATA FETCHING CLIENT                                     │
│    QueryClientProvider & domain hooks in src/hooks/         │
└──────────────────────────────┬──────────────────────────────┘
                               │ supplies
┌──────────────────────────────▼──────────────────────────────┐
│ 4. MODULES FOLDER STRUCTURE                                 │
│    Thin 8-line app/ adapters & PascalCase src/modules/      │
└──────────────────────────────┬──────────────────────────────┘
                               │ integrates with
┌──────────────────────────────▼──────────────────────────────┐
│ 5. SHARED FOLDER STRUCTURE                                  │
│    src/shared/ with the 8 universal starter blocks          │
└──────────────────────────────┬──────────────────────────────┘
                               │ refines
┌──────────────────────────────▼──────────────────────────────┐
│ 6. COMPONENT ARCHITECTURE                                   │
│    Props-Based vs. Compound & strict line-count thresholds  │
└──────────────────────────────┬──────────────────────────────┘
                               │ seals with
┌──────────────────────────────▼──────────────────────────────┐
│ 7. MODULAR SEO & METADATA                                   │
│    src/metadata/ site.config.ts, route SEO & JSON-LD        │
└─────────────────────────────────────────────────────────────┘
```

---

## Execution Safeguards (Fresh vs. Existing Projects)

Once the user selects either **Execute Everything** or **specific sub-skill(s)**:

1. **Fresh Starter (Empty / Minimal Next.js)**:
   - Execute the user's selected phase(s) cleanly in order, following all rules in the loaded reference file(s) (and confirming brand metadata or environment variable placeholders when prompted by a sub-skill).
2. **Existing Project**:
   - Run a **non-destructive audit first** across the selected phase(s).
   - Present a concise **Audit & Action Plan** covering only the selected phase(s).
   - Confirm before performing major structural refactors (e.g., migrating 4+ existing routes into `src/modules/` or splitting large components).
