# Application Flows

This page describes how each component works end to end - from consumer usage through internal state changes to rendered output.

## Tabs

```
Consumer renders <Tabs>
  └── Tabs creates TabsContext with { activeTab, handleTabClick }
        └── <Tabs.Labels> reads activeTab → highlights active button
              └── User clicks a label → handleTabClick(id)
                    └── activeTab updates → <Tabs.Contents> re-renders active content
```

`Tabs` is always uncontrolled - active tab state lives inside the component and is not exposed externally. `Tabs.Labels` and `Tabs.Contents` communicate exclusively through context; neither accepts the active state as a prop.

## Accordion

The Accordion supports two axes of variation: **mode** and **controlled vs uncontrolled**.

### Mode: single

```
Consumer renders <Accordion mode="single">
  └── useControllable<string | undefined> initialises open item state
        └── Each <Accordion.Item> provides its own id via AccordionItemContext
              └── <Accordion.Title> reads toggleItem from AccordionContext
                    └── User clicks title → toggleItem(id)
                          ├── id === currentValue → onChangeHandler(undefined)  [close]
                          └── id !== currentValue → onChangeHandler(id)          [open]
                    └── <Accordion.Content> reads openItemId
                          └── isOpen = openItemId === id → show or hide content
```

### Mode: multiple

```
User clicks title → toggleItem(id)
  └── toggleMultiple(id, currentValue as string[])
        ├── id in array → filter it out   [close]
        └── id not in array → [...array, id]  [open]
  └── onChangeHandler(newArray)
        └── <Accordion.Content> checks openItemId.includes(id)
```

### Controlled vs Uncontrolled

```
Consumer passes value prop
  └── useControllable detects value !== undefined → isControlled = true
        └── currentValue = value (external)
        └── onChangeHandler → calls onChange(newValue), does NOT update internal state

Consumer omits value prop
  └── useControllable → isControlled = false
        └── currentValue = internalValue (useState)
        └── onChangeHandler → calls setInternalValue(newValue)
```

Both mode and controlled/uncontrolled are independent axes - `mode="multiple"` works in both controlled and uncontrolled, as does `mode="single"`.

## Toggle

```
Consumer renders <Toggle>
  └── useControllable<boolean> initialises on/off state
        └── Toggle calls children(currentValue ?? false, () => onChangeHandler(!currentValue))
              └── Consumer's render function receives isOn + toggle
                    └── Consumer decides what to render (button, checkbox, switch, anything)
                          └── User interacts → toggle() → onChangeHandler(!currentValue)
                                ├── Controlled → calls props.onChange(newValue)
                                └── Uncontrolled → setInternalValue(newValue) → re-render
```

`Toggle` renders no markup of its own - the entire visual layer is delegated to the consumer via the render prop (`children` as a function).

## useControllable (internal)

```
Hook receives: value?, defaultValue?, onChange?

  isControlled = value !== undefined

  currentValue = isControlled ? value : internalValue

  onChangeHandler(newValue):
    ├── isControlled → onChange?.(newValue)   [notify consumer, don't touch internal state]
    └── uncontrolled → setInternalValue(newValue)  [update own state]

Returns: { currentValue, onChangeHandler }
```

The hook is generic (`useControllable<T>`) - it handles `string`, `string[]`, `boolean`, or any other type without knowing what the values represent.