# Roadmap

## Planned

### Components

| Component | Pattern | What it adds                                                                                              |
|---|---|-----------------------------------------------------------------------------------------------------------|
| `Combobox` / `Autocomplete` | Headless custom hook (`useCombobox`) | Returns state + prop getters; consumer owns markup - a step beyond render props                           |
| `Toast` | Imperative API + external store | `toast.success("done")` called from anywhere; shows when hook-based global state fits better than Context |

### API & TypeScript

| Feature | Notes                                                                              |
|---|------------------------------------------------------------------------------------|
| Polymorphic `as` prop | `<Text as="h1" />`, `<Button as={Link} />` - mainly a TypeScript generics exercise |

### Quality

| Feature | Notes |
|---|---|
| Accessibility (ARIA + keyboard) | Full keyboard navigation and ARIA roles/attributes across all existing components |
| Increase test coverage | `useControllable` direct unit tests; Accordion multiple-mode edge cases |
