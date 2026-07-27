# Implementation Decisions

## Compound Components via Context, Not Prop Cloning

**Decision:** Share state between parent and child components using React Context rather than `React.cloneElement` with injected props.

**Reasons:**
- `cloneElement` breaks if a child is wrapped in another element (e.g. a `<div>`) - Context does not
- Context is explicit: the consumer can see exactly what the child components read
- Scales naturally to deeply nested children without additional prop threading

**Trade-off:** Requires a context per component family (`AccordionContext`, `AccordionItemContext`, `TabsContext`). Each context is paired with a typed custom hook that throws a clear error if used outside the correct parent.

---

## Two Contexts in Accordion (`AccordionContext` + `AccordionItemContext`)

**Decision:** Use a separate context for the item-level `id` rather than passing it as a prop through `AccordionTitle` and `AccordionContent`.

**Reasons:**
- `AccordionTitle` and `AccordionContent` don't need to know their `id` from the consumer - it's an internal detail of `AccordionItem`
- Keeps the public API clean: `<Accordion.Title>` and `<Accordion.Content>` take no `id` prop
- Mirrors how compound component libraries like Radix UI isolate item-level context from root-level context

---

## `useControllable` as a Shared Internal Hook

**Decision:** Extract the controlled/uncontrolled bridging logic into a single generic hook used by both `Accordion` and `Toggle`, rather than duplicating the pattern in each component.

**Reasons:**
- The logic is identical regardless of the value type - only `T` changes
- A single implementation is easier to test and reason about
- Makes adding a third controlled component trivial

**How it works:** The hook checks whether `value` is `undefined`. If it is, the component manages its own state internally (`useState` seeded from `defaultValue`). If `value` is provided, the component defers to the consumer - it calls `onChange` but never updates its own state.

```ts
function useControllable<T>(value?: T, defaultValue?: T, onChange?: (value: T) => void) {
  const [internalValue, setInternalValue] = useState<T | undefined>(defaultValue)
  const isControlled = value !== undefined
  const currentValue = isControlled ? value : internalValue
  const onChangeHandler = (newValue: T) => {
    if (isControlled) {
      onChange?.(newValue)
    } else {
      setInternalValue(newValue)
    }
  }
  return { currentValue, onChangeHandler }
}
```

---

## Discriminated Union for Accordion Props

**Decision:** Model `Accordion` props as `SingleProps | MultipleProps` (a discriminated union on `mode`) rather than a single interface with optional `string | string[]` fields.

**Reasons:**
- TypeScript can narrow the type of `value`, `defaultValue`, and `onChange` based on the value of `mode`
- Prevents invalid combinations (e.g. passing a `string[]` value when `mode="single"`)
- The API is self-documenting - the types make the contract clear without additional comments

**Trade-off:** Hooks cannot be called conditionally, so inside the component the props are still read with type assertions after destructuring `mode`. The discriminated union mainly benefits the consumer at the call site.

---

## Tabs Is Intentionally Uncontrolled-Only

**Decision:** `Tabs` has no `value` or `onChange` props - active tab state is always internal.

**Reasons:**
- `Tabs` serves as the "plain" compound components example, before `Accordion` builds on it with controlled/uncontrolled support
- Not every component needs externally controlled state - adding it everywhere would obscure the point
- The contrast between `Tabs` (always uncontrolled) and `Accordion` (both modes) is itself the lesson

---

## Render Props for Toggle, Not a Compound Component

**Decision:** `Toggle` uses the render props pattern (children as a function) rather than compound components.

**Reasons:**
- `Toggle` has no meaningful "child component" decomposition - there is only one logical child (whatever the consumer renders)
- Render props are the natural fit when the component owns *behavior* but the consumer owns *markup entirely*
- The contrast with `Accordion` and `Tabs` demonstrates that compound components are not a universal answer

---

## Immutable State Updates in `toggleMultiple`

**Decision:** `toggleMultiple` never mutates the input array - it returns a new array using `filter` (to remove) or spread (to add).

**Reasons:**
- React state updates must not mutate existing state - mutation would not trigger a re-render
- Pure functions are easier to test in isolation

```ts
function toggleMultiple(id: string, openedItems?: string[]): string[] {
  if (openedItems?.includes(id)) {
    return openedItems.filter(item => item !== id)  // new array, no mutation
  }
  return [...(openedItems ?? []), id]               // new array, no mutation
}
```

---

## `Readonly<Props>` on All Components

**Decision:** All component prop objects are typed as `Readonly<Props>`.

**Reasons:**
- Prevents accidental prop mutation inside the component body
- Makes the intent explicit - props flow in one direction
- Caught by TypeScript at compile time with no runtime cost
