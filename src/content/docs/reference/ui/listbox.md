---
layout: ../layouts/BaseLayout.astro
title: "ListBox"
type: article
description: "Technical reference for the jamovi UI ListBox control, used for managing lists of items such as variables or terms."
output: html_document
---

**Inherits from [`OptionControl`](/ui/optioncontrol)**

The `ListBox` control displays the value of an option as a list of items that the user can interact with. You describe what each item looks like by providing either a `template` or `columns`.

> [!TIP]
> For boxes that variables are dragged into, you'll usually want a `VariablesListBox` instead. It behaves like a `ListBox`, but already knows how to display variables, so it doesn't need a `template`. See [Advanced UI Design](/ui/advanced-design) for examples.

## Properties

In addition to any inherited properties, a `ListBox` supports:

| Property | Description |
| :--- | :--- |
| `name` | The name of the option to display, as defined in the `.a.yaml` file. |
| `template` | The control used to display each item, e.g. a [`VariableLabel`](/ui/variablelabel) or [`TermLabel`](/ui/termlabel). Use this when each item is a single value. |
| `columns` | An array of columns, used when each item is made up of several values. Each column requires a `name` and a `template`, and can have a `label`. |
| `isTarget` | (Optional) If `true`, items can be dragged into the list from a supplier. |
| `maxItemCount` | (Optional) The maximum number of items the list accepts. |
| `showColumnHeaders` | (Optional) If `true`, the column labels are displayed above the list. |
| `addButton` | (Optional) The text of a button that lets the user add items to the list. |
| `height` | (Optional) The height of the list: `smallest`, `small`, `normal`, `large`, `largest`, or `auto`. |

Either `template` or `columns` is required. Without one of them, the module won't compile.

## Supported Option Types

- `Variable` (with `maxItemCount: 1`)
- `Variables`
- `Terms`
- `Pairs`
- `Array`

## Examples

### A list of single values

The following displays a `Terms` option, with each term shown using a `TermLabel`:

```yaml
- type: ListBox
  name: modelTerms
  isTarget: true
  template:
    type: TermLabel
```

### A list with several columns

The following displays a `Pairs` option, where each item consists of two variables:

```yaml
- type: ListBox
  name: pairs
  isTarget: true
  columns:
    - name: i1
      template:
        type: VariableLabel
    - name: i2
      template:
        type: VariableLabel
```
