# Button

A button, or a link that looks like one, in six variants and eight sizes, with a loading state.

```elixir
defmodule MyAppWeb.ButtonDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button>Send quote</.button>
      <.button variant="outline">Save draft</.button>
      <.button variant="ghost">Discard</.button>
      <.button variant="outline" size="icon" label="More options"><.icon name="ellipsis" /></.button>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add button
```

## Usage

```heex
<.button variant="outline">Save</.button>
```

`variant` and `size` pick the look; `loading` shows a spinner.

## Accessibility

An icon-only button needs `label`. A button that goes to a page should be a link: pass `navigate`, `patch` or `href`. The theme decides the pointer cursor, not the component.

## Button or toggle

A `button` does something once. A `toggle` stays on or off.

## Examples

### Sizes

xs, sm, the default and lg.

```elixir
defmodule MyAppWeb.ButtonSizes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.button size="xs" variant="outline">Extra small</.button>
      <.button size="sm" variant="outline">Small</.button>
      <.button size="default" variant="outline">Default</.button>
      <.button size="lg" variant="outline">Large</.button>
    </div>
    """
  end
end
```

### Default

The primary action of a screen. Use one.

```elixir
defmodule MyAppWeb.ButtonDefault do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button variant="default">Create order</.button>
      <.button variant="default" disabled>Disabled</.button>
    </div>
    """
  end
end
```

### Outline

A secondary action with a border.

```elixir
defmodule MyAppWeb.ButtonOutline do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button variant="outline">Export</.button>
      <.button variant="outline" disabled>Disabled</.button>
    </div>
    """
  end
end
```

### Secondary

A filled but quiet action.

```elixir
defmodule MyAppWeb.ButtonSecondary do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button variant="secondary">Preview</.button>
      <.button variant="secondary" disabled>Disabled</.button>
    </div>
    """
  end
end
```

### Ghost

No surface until hovered, for toolbars and rows.

```elixir
defmodule MyAppWeb.ButtonGhost do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button variant="ghost">Skip for now</.button>
      <.button variant="ghost" disabled>Disabled</.button>
    </div>
    """
  end
end
```

### Destructive

For actions that remove something.

```elixir
defmodule MyAppWeb.ButtonDestructive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button variant="destructive">Delete account</.button>
      <.button variant="destructive" disabled>Disabled</.button>
    </div>
    """
  end
end
```

### Link

A button that looks like a text link.

```elixir
defmodule MyAppWeb.ButtonTextLink do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button variant="link">Read the terms</.button>
      <.button variant="link" disabled>Disabled</.button>
    </div>
    """
  end
end
```

### Icon

Square buttons with an icon alone. Each needs a label.

```elixir
defmodule MyAppWeb.ButtonIcon do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col gap-6 p-6">
      <div class="flex flex-wrap items-center gap-4">
        <.button size="icon-xs" variant="outline" label="Add item">
          <.icon name="plus" />
        </.button>
        <.button size="icon-sm" variant="outline" label="Add item">
          <.icon name="plus" />
        </.button>
        <.button size="icon" variant="outline" label="Add item">
          <.icon name="plus" />
        </.button>
        <.button size="icon-lg" variant="outline" label="Add item">
          <.icon name="plus" />
        </.button>
        <.button size="icon" variant="ghost" label="More options">
          <.icon name="ellipsis" />
        </.button>
      </div>
      <div class="flex flex-wrap items-center gap-4">
        <.button>
          <.icon name="plus" />
          New item
        </.button>
        <.button variant="secondary">
          Next
          <.icon name="arrow-right" class="rtl:-scale-x-100" />
        </.button>
      </div>
    </div>
    """
  end
end
```

### With an icon

An icon before or after the text.

```elixir
defmodule MyAppWeb.ButtonWithIcon do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button><.icon name="plus" />New contact</.button>
      <.button variant="outline"><.icon name="download" />Download</.button>
      <.button variant="secondary">Next step<.icon
        name="arrow-right"
        class="rtl:-scale-x-100"
      /></.button>
    </div>
    """
  end
end
```

### Loading

loading shows a spinner and stops a second press.

```elixir
defmodule MyAppWeb.ButtonLoading do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.button loading>Saving</.button>
      <.button loading variant="outline">Saving</.button>
      <.button loading variant="secondary" size="sm">Saving</.button>
      <.button loading variant="destructive">Deleting</.button>
    </div>
    """
  end
end
```

### Button group

Related actions joined into one control.

```elixir
defmodule MyAppWeb.ButtonButtonGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.ButtonGroup
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button_group label="Message actions">
        <.button variant="outline">Reply</.button>
        <.button variant="outline">Forward</.button>
        <.button variant="outline" size="icon" label="More options"><.icon name="ellipsis" /></.button>
      </.button_group>
    </div>
    """
  end
end
```

### As a link

With navigate, patch or href the button is a real link.

```elixir
defmodule MyAppWeb.ButtonLink do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.button navigate="/components/button">Navigate</.button>
      <.button href="/docs/installation" variant="outline">
        Plain link
      </.button>
      <.button href="/docs/installation" variant="link">
        Text link
      </.button>
      <.button href="/docs/installation" variant="secondary" disabled>
        Disabled link
      </.button>
    </div>
    """
  end
end
```

### Variants

All six variants side by side.

```elixir
defmodule MyAppWeb.ButtonVariants do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.button variant="default">Default</.button>
      <.button variant="secondary">Secondary</.button>
      <.button variant="destructive">Destructive</.button>
      <.button variant="outline">Outline</.button>
      <.button variant="ghost">Ghost</.button>
      <.button variant="link">Link</.button>
      <.button disabled>Disabled</.button>
    </div>
    """
  end
end
```

### Right to left

Icons stay on the leading side and arrows flip.

```elixir
defmodule MyAppWeb.ButtonRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="flex flex-wrap items-center gap-3 p-6">
      <.button><.icon name="plus" />New contact</.button>
      <.button variant="outline">Next step<.icon
        name="arrow-right"
        class="rtl:-scale-x-100"
      /></.button>
    </div>
    """
  end
end
```

## About

Markup only, no JavaScript. It renders a `<button>`, or a link when
`navigate`, `patch` or `href` is given, with the same classes. Variants and
sizes are shadcn/ui new-york v4's.

    <.button>Save</.button>
    <.button variant="outline" size="sm" phx-click="refresh">Refresh</.button>
    <.button variant="destructive" loading={@deleting}>Delete</.button>
    <.button navigate="/payments">View payments</.button>
    <.button size="icon" label="Close"><.icon name="x" /></.button>

A disabled link has no `href` and carries `aria-disabled="true"`, because a
link has no `disabled` state of its own. `loading` disables the button, sets
`aria-busy="true"` and puts a spinner and the word "Loading" (for screen
readers) before the content.

An icon size (`icon`, `icon-xs`, `icon-sm`, `icon-lg`) has no visible text, so
`label` is required there: it becomes the `aria-label`. Rendering without it
raises an `ArgumentError`.

`button_variants/1` returns the same classes as a string, so another component
(a pagination link, a dialog action) can borrow them.

## API Reference

### `<.button>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `"button" \| "submit" \| "reset"` | `"button"` | The `type` of the `<button>`. Ignored when the button renders a link. |
| `variant` | `"default" \| "destructive" \| "outline" \| "secondary" \| "ghost" \| "link"` | `"default"` |  |
| `size` | `"default" \| "xs" \| "sm" \| "lg" \| "icon" \| "icon-xs" \| "icon-sm" \| "icon-lg"` | `"default"` | `icon`, `icon-xs`, `icon-sm` and `icon-lg` are squares and need `label`. |
| `navigate` | `string` | `nil` | Renders a link that navigates (a new LiveView). |
| `patch` | `string` | `nil` | Renders a link that patches the current LiveView. |
| `href` | `string` | `nil` | Renders a plain link. |
| `loading` | `boolean` | `false` | Disables the button, sets `aria-busy` and shows a spinner and a hidden "Loading" before the content. |
| `disabled` | `boolean` | `false` | A link has no `href` and `aria-disabled="true"` while disabled. |
| `label` | `string` | `nil` | The accessible name (`aria-label`). Required for the icon sizes. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the `button` or the link: `phx-click`, `form`, `name`, `value`, `aria-*`. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## Keyboard

Pattern: Button

| Key | Action |
| --- | --- |
| `Enter` | Activates the button, or follows the link |
| `Space` | Activates the button (a link is not activated by it) |
