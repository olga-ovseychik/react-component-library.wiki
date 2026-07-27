# Testing

## Overview

Tests focus on behavior and edge cases rather than implementation details.

---

## Coverage Breakdown

| Area | Files | What's tested |
|---|---|---|
| `components/Accordion` | 4 files | Accordion root, Item, Title, Content |
| `components/Toggle` | 1 file | Controlled and uncontrolled behavior |
| `components/Tabs` | 3 files | Tabs root, Labels, Contents |

---

## What's Well Covered

| Area | Notes |
|---|---|
| `Accordion` | Open/close toggle, defaultValue, controlled mode, multiple mode |
| `Toggle` | Uncontrolled state change, controlled `onChange` call, render prop invocation |
| `Tabs` | Active tab switching, label rendering, content rendering |

---

## What's Not Covered

| Area | Why |
|---|---|
| `useControllable` hook | Covered indirectly through `Accordion` and `Toggle` tests |
| Storybook stories | Visual/interaction testing handled in Storybook; not duplicated in Jest |
| `AccordionItem` deep nesting | Basic rendering covered; recursive tree scenarios not tested |

---

## Test Types

| Type                         | What's covered |
|------------------------------|---|
| **Component - render**       | Correct output given props, default state, conditional rendering |
| **Component - interaction**  | User clicks, state changes, `onChange` called with correct value |
| **Component - controlled**   | External `value` drives UI; `onChange` called but UI doesn't self-update |
| **Component - uncontrolled** | UI updates on interaction without external state |

---

## Testing Controlled vs Uncontrolled

These two modes require different assertions:

**Uncontrolled** - assert that the UI visibly changes after interaction:

```ts
test('should show content when title is clicked', async () => {
  render(
    <Accordion mode="single" defaultValue={undefined}>
      <Accordion.Item id="item-1">
        <Accordion.Title>Title</Accordion.Title>
        <Accordion.Content>Content</Accordion.Content>
      </Accordion.Item>
    </Accordion>
  )

  await userEvent.click(screen.getByText('Title'))
  expect(screen.getByText('Content')).toBeVisible()
})
```

**Controlled** - assert that `onChange` is called with the correct value; don't expect the UI to update (the mock doesn't update `value`):

```ts
test('should call onChange with true when checkbox is clicked', async () => {
  const onChange = jest.fn()

  render(
    <Toggle value={false} onChange={onChange}>
      {(isOn, toggle) => (
        <input type="checkbox" checked={isOn} onChange={toggle} />
      )}
    </Toggle>
  )

  await userEvent.click(screen.getByRole('checkbox'))
  expect(onChange).toHaveBeenCalledWith(true)
})
```

---

## Test Naming Convention

Test names describe the specific condition and expected outcome:

```
✓ should call onChange with true when checkbox is clicked
✓ should show content when title is clicked in uncontrolled mode
✓ should close open item when clicked again in single mode
✗ should render correctly  ← too vague; doesn't say what broke
✗ works                    ← no condition, no outcome
```

If the test fails, the name alone should tell you what's broken without reading the test body.

---

## Running Tests

```bash
npm test                          # run all tests
npm test -- --watch               # watch mode
npm test -- --coverage            # run with coverage report
npm test -- path/to/file.spec.ts  # run a specific file
```