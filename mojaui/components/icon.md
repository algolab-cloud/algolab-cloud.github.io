# Icon

An inline Lucide icon for the names the library itself uses, or a host icon class such as hero-x-mark.

```elixir
defmodule MyAppWeb.IconBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col gap-6 p-6">
      <div class="flex items-center gap-4">
        <span class="w-24 text-sm text-muted-foreground">
          Default size
        </span>
        <.icon name="check" />
        <.icon name="chevron-down" />
        <.icon name="search" />
        <.icon name="x" />
      </div>
      <div class="flex items-center gap-4">
        <span class="w-24 text-sm text-muted-foreground">
          Larger
        </span>
        <.icon name="circle-check" class="size-6" />
        <.icon name="triangle-alert" class="size-6" />
        <.icon name="info" class="size-6" />
      </div>
      <div class="flex items-center gap-4">
        <span class="w-24 text-sm text-muted-foreground">
          Colour
        </span>
        <.icon name="circle-check" class="text-success" />
        <.icon name="triangle-alert" class="text-warning" />
        <.icon name="circle-alert" class="text-destructive" />
      </div>
      <div class="flex items-center gap-4">
        <span class="w-24 text-sm text-muted-foreground">
          Spinning
        </span>
        <.icon name="loader-circle" class="motion-safe:animate-spin" />
      </div>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add icon
```

## Usage

`icon/1` draws the Lucide icons the library itself uses. Any other name is put on the element as a CSS class, so your app's own icon set works too.

```heex
<.icon name="bell" />
<.icon name="check" class="size-6" />
```

## Accessibility

Icons are hidden from screen readers. Say the meaning in text, or in the `label` of the button around them.

## Examples

### In buttons

A button sizes and spaces the icon. A button with an icon only needs a label.

```elixir
defmodule MyAppWeb.IconButtons do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap gap-2">
      <.button><.icon name="upload" />Upload</.button>
      <.button variant="outline"><.icon name="download" />Download</.button>
      <.button variant="outline" size="icon" label="Settings"><.icon name="settings" /></.button>
    </div>
    """
  end
end
```

### Size

The default is 16 pixels. A size class changes it.

```elixir
defmodule MyAppWeb.IconSizes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-6">
      <.icon name="bell" class="size-3" />
      <.icon name="bell" />
      <.icon name="bell" class="size-6" />
      <.icon name="bell" class="size-8" />
    </div>
    """
  end
end
```

### Colour

Icons take the colour of the text around them.

```elixir
defmodule MyAppWeb.IconColours do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid gap-2 text-sm">
      <p class="flex items-center gap-2 text-success">
        <.icon name="circle-check" />Delivered
      </p>
      <p class="flex items-center gap-2 text-destructive">
        <.icon name="circle-x" />Failed
      </p>
      <p class="flex items-center gap-2 text-muted-foreground">
        <.icon name="info" />Waiting
      </p>
    </div>
    """
  end
end
```

## About

Markup only, no JavaScript. Every other component depends on it, so a fresh
app needs no icon set-up.

A name in the built-in set draws an inline [Lucide](https://lucide.dev) SVG
(`lucide-static` 1.94.0, ISC licence): `<.icon name="chevron-down" />`.
`lucide-<name>` is accepted for a built-in name too, so `lucide-check` and
`check` draw the same icon. Any other name is put on an empty `span` as a CSS
class, so a host's own icon classes work: `<.icon name="hero-x-mark" />`.

The default size is `size-4 shrink-0`. The caller's `class` is merged last, so
`class="size-6"` replaces the size. Icons are decorative: they carry
`aria-hidden="true"`. An icon that is the only content of a control makes
`label` required on that control.

Add an icon to the built-in set only with the component that needs it.

## API Reference

### `<.icon>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `name` (Required) | `string` | `—` | A built-in Lucide name (`check`, `lucide-check`), or any CSS class (`hero-x-mark`) for the host's own icon set. |
| `class` | `any` | `nil` | Merged after `size-4 shrink-0`, so the caller wins. |
| `rest` | `global` | `—` | Spread on the `svg` or `span`. `aria-hidden` defaults to `"true"`. |

## Keyboard

Pattern: none

No keys of its own. It is not focusable.
