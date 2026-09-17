# Testing
 
## Overview
 
Overall coverage:
 
| Metric | Coverage | |
|---|---|---|
| Statements | 88.18% | 112/127 |
| Branches | 76.19% | 32/42 |
| Functions | 84.44% | 38/45 |
| Lines | 88.33% | 106/120 |
 
---
 
## Coverage Breakdown
 
| Area | Statements | Branches | Functions | Lines |
|---|---|---|---|---|
| `components/Accordion` | 75.55% | 69.23% | 66.66% | 76.74% |
| `components/Tabs` | 88.88% | 100% | 71.42% | 88.88% |
| `components/Tabs/hooks` | 83.33% | 50% | 100% | 83.33% |
| `components/Toast` | 97.61% | 100% | 94.73% | 97.36% |
| `components/Toggle` | 100% | 100% | 100% | 100% |
| `src/hooks` | 100% | 83.33% | 100% | 100% |
| `src/utils` | 100% | 100% | 100% | 100% |
 
---
 
## What's Well Covered
 
| Area | Statements | Notes |
|---|---|---|
| `components/Toggle` | 100% | Controlled and uncontrolled behavior |
| `components/Toast` | 97.61% | Store logic, `useToastStore` hook, `ToastContainer` |
| `src/hooks` | 100% | `useControllable` - all paths covered |
| `src/utils` | 100% | Utility functions |
| `components/Tabs` | 88.88% | Active tab switching, label rendering, content rendering |
 
---
 
## What's Not Covered
 
| Area | Statements | Why |
|---|---|---|
| `components/Accordion` | 75.55% | Multiple mode edge cases and some branch paths not tested |
| `components/Tabs/hooks` | 83.33% | 50% branch coverage - error throw path in context hook not tested |
| Storybook stories | - | Visual/interaction testing handled in Storybook; not duplicated in Jest |
 
---
 
## Test Types
 
| Type                         | What's covered |
|------------------------------|---|
| **Component - render**       | Correct output given props, default state, conditional rendering |
| **Component - interaction**  | User clicks, state changes, `onChange` called with correct value |
| **Component - controlled**   | External `value` drives UI; `onChange` called but UI doesn't self-update |
| **Component - uncontrolled** | UI updates on interaction without external state |
| **Store**                    | Pure JS module logic - add, remove, subscribe, unsubscribe, reset |
 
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