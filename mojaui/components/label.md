# Label

The text that names a form control, dimmed next to a disabled one.

```elixir
defmodule MyAppWeb.LabelInField do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.field
        :let={c}
        id={"#{@id}-ref"}
        label="Order reference"
        description="Printed at the top of your receipt."
      >
        <.input {c} name="reference" />
      </.field>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add label
```

## Usage

```heex
<.label for="name">Name</.label>
<.input id="name" name="name" />
```

## Label or field

Use `label/1` when you lay the control out yourself. `field/1` writes the label, the help text and the error for you.

## Examples

### Label

A label linked to its control with for.

```elixir
defmodule MyAppWeb.LabelBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-name"}>Full name</.label>
        <.input id={"#{@id}-name"} placeholder="Amina Juma" />
      </div>
      <div class="group grid gap-2" data-disabled="true">
        <.label for={"#{@id}-phone"}>
          Phone, dimmed in a disabled group
        </.label>
        <.input id={"#{@id}-phone"} type="tel" disabled />
      </div>
    </div>
    """
  end
end
```

### With a checkbox

Pressing the label ticks the box.

```elixir
defmodule MyAppWeb.LabelCheckbox do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.Label

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-2">
      <.checkbox id={"#{@id}-news"} name="news" />
      <.label for={"#{@id}-news"}>Send me price changes</.label>
    </div>
    """
  end
end
```

### Right to left

The label aligns with the start of its control.

```elixir
defmodule MyAppWeb.LabelRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="grid w-full max-w-sm gap-2">
      <.label for={"#{@id}-name"}>{"الاسم الكامل"}</.label>
      <.input id={"#{@id}-name"} name="name_ar" />
    </div>
    """
  end
end
```

## About

Markup only, no JavaScript. It renders a native `<label>`, so clicking it
focuses the control it is `for`, and a screen reader announces it with the
control. It names no APG pattern.

Put the control's `id` in `for`. A control that is inside the label needs no
`for`. Inside `<.field>` the label is drawn for you.

A label dims itself next to a disabled control: give the control the
`peer` class and put the label after it, or wrap both in an element with
`data-disabled="true"` and the `group` class.

## API Reference

### `<.label>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` | `string` | `nil` | The `id` of the control this label names. |
| `class` | `any` | `nil` | Merged after the base classes, so the caller wins. |
| `rest` | `global` | `—` | Spread on the `label`. `data-slot` defaults to `"label"`. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## Keyboard

Pattern: none

No keys of its own. It is not focusable; activating it moves focus to its
