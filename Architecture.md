# Architecture

## Folder Structure

The project follows a component-based structure where each component is self-contained with its own types, stories, and tests:

```
src/
├── components/
│   ├── Accordion/
│   │   ├── Accordion.tsx
│   │   ├── AccordionItem.tsx
│   │   ├── AccordionTitle.tsx
│   │   ├── AccordionContent.tsx
│   │   ├── types.ts
│   │   ├── styles.css
│   │   ├── stories/
│   │   └── __tests__/
│   ├── Tabs/
│   │   ├── Tabs.tsx
│   │   ├── TabLabels.tsx
│   │   ├── TabContents.tsx
│   │   ├── types.ts
│   │   ├── hooks/
│   │   ├── stories/
│   │   └── __tests__/
│   ├── Toggle/
│   │   ├── Toggle.tsx
│   │   ├── types.ts
│   │   ├── stories/
│   │   └── __tests__/
│   └── Toast/
│       ├── ToastContainer.tsx
│       ├── store.ts
│       ├── toast.ts
│       ├── types.ts
│       ├── hooks/
│       │   └── useToastStore.ts
│       ├── stories/
│       └── __tests__/
├── hooks/
│   └── useControllable.ts    # shared utility hook
└── index.ts                  # public API barrel export
```

## Layer Responsibilities

| Layer | What it contains | Rule |
|---|---|---|
| `components/` | Component implementation, types, stories, tests | One folder per component |
| `hooks/` | Shared utility hooks used across components | No component-specific logic |
| `index.ts` | Public barrel export | Only re-exports, no logic |

## Pattern Map

Each component is chosen to demonstrate a *different* React pattern:

| Component | Pattern | Key concept |
|---|---|---|
| `Tabs` | Compound Components | Parent owns state; children communicate via Context |
| `Accordion` | Compound Components + Controlled/Uncontrolled | Same as Tabs, plus `useControllable` and discriminated union props |
| `Toggle` | Render Props | Component owns state/behavior; consumer owns markup |
| `Toast` | Imperative API + External Store | State lives outside React; `useSyncExternalStore` bridges it into the component tree |
| `useControllable` | Custom Hook (utility) | Decides whether state lives inside or outside the component |

## Build Output

Rollup produces three output formats to `dist/`:

| Format | File | Used by |
|---|---|---|
| CommonJS | `index.cjs.js` | Node / Jest |
| ESM | `index.esm.js` | Bundlers (Vite, Webpack) |
| Type declarations | `index.d.ts` | TypeScript consumers |

## Tooling Decisions

| Tool | Role | Why                                                                                                                                     |
|---|---|-----------------------------------------------------------------------------------------------------------------------------------------|
| **Rollup** | Bundler | Produces clean, tree-shakeable ESM output; better suited for libraries than Webpack, which is optimised for applications                |
| **Storybook** | Component development and visual testing | Lets each component be developed and reviewed in isolation, with separate stories per mode (controlled, uncontrolled, single, multiple) |
| **Jest + React Testing Library** | Unit and integration tests | RTL encourages testing from the consumer's perspective (what renders, what fires on interaction) rather than implementation details     |
| **TypeScript** | Type safety | Catches misuse of the API at compile time - especially valuable for the discriminated union props in `Accordion`                        |
| **Babel** | TypeScript/JSX transpilation for Jest | Jest doesn't run Rollup; Babel handles the transform in the test environment separately                                                 |

Storybook and Jest serve complementary roles: Storybook covers visual states and interactive behavior manually; Jest covers logic, edge cases, and regression.

## State Management

The library has no external state dependencies. All state lives in React:

| Concern | Tool | Why |
|---|---|---|
| Shared state between compound children | React Context | Avoids prop drilling without an external library |
| Local component state | `useState` | Simple, built-in |
| Controlled/uncontrolled bridge | `useControllable` hook | Single implementation supports both modes |
| Global notification state | External store + `useSyncExternalStore` | State lives outside React so it can be triggered imperatively from anywhere; `useSyncExternalStore` syncs it into the component tree |

## TypeScript Conventions

- All component props are typed with explicit interfaces or type aliases
- Discriminated unions are used where a prop changes the shape of other props (e.g. `mode: "single" | "multiple"` in `Accordion`)
- Contexts are typed with `createContext<ContextType | null>(null)` and narrowed in custom hooks with an explicit error throw
- All props objects use `Readonly<Props>` to prevent accidental mutation