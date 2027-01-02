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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ iconBasic() {
	<div id="example" class="flex flex-col gap-6 p-6">
		@iconRow("Default size") {
			@ui.Icon(ui.IconProps{Name: "check"})
			@ui.Icon(ui.IconProps{Name: "chevron-down"})
			@ui.Icon(ui.IconProps{Name: "search"})
			@ui.Icon(ui.IconProps{Name: "x"})
		}
		@iconRow("Larger") {
			@ui.Icon(ui.IconProps{Name: "circle-check", Class: "size-6"})
			@ui.Icon(ui.IconProps{Name: "triangle-alert", Class: "size-6"})
			@ui.Icon(ui.IconProps{Name: "info", Class: "size-6"})
		}
		@iconRow("Colour") {
			@ui.Icon(ui.IconProps{Name: "circle-check", Class: "text-success"})
			@ui.Icon(ui.IconProps{Name: "triangle-alert", Class: "text-warning"})
			@ui.Icon(ui.IconProps{Name: "circle-alert", Class: "text-destructive"})
		}
		@iconRow("Spinning") {
			@ui.Icon(ui.IconProps{Name: "loader-circle", Class: "motion-safe:animate-spin"})
		}
	</div>
}

templ iconRow(name string) {
	<div class="flex items-center gap-4">
		<span class="w-24 text-sm text-muted-foreground">{ name }</span>
		{ children... }
	</div>
}
```

## Installation

```bash
mix moja_ui.add icon
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ iconButtons() {
	<div id="example" class="flex flex-wrap gap-2">
		@ui.Button(ui.ButtonProps{}) {
			@ui.Icon(ui.IconProps{Name: "upload"})
			Upload
		}
		@ui.Button(ui.ButtonProps{Variant: "outline"}) {
			@ui.Icon(ui.IconProps{Name: "download"})
			Download
		}
		@ui.Button(ui.ButtonProps{Variant: "outline", Size: "icon", Label: "Settings"}) {
			@ui.Icon(ui.IconProps{Name: "settings"})
		}
	</div>
}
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ iconSizes() {
	<div id="example" class="flex items-center gap-6">
		@ui.Icon(ui.IconProps{Name: "bell", Class: "size-3"})
		@ui.Icon(ui.IconProps{Name: "bell"})
		@ui.Icon(ui.IconProps{Name: "bell", Class: "size-6"})
		@ui.Icon(ui.IconProps{Name: "bell", Class: "size-8"})
	</div>
}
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ iconColours() {
	<div id="example" class="grid gap-2 text-sm">
		<p class="flex items-center gap-2 text-success">
			@ui.Icon(ui.IconProps{Name: "circle-check"})
			Delivered
		</p>
		<p class="flex items-center gap-2 text-destructive">
			@ui.Icon(ui.IconProps{Name: "circle-x"})
			Failed
		</p>
		<p class="flex items-center gap-2 text-muted-foreground">
			@ui.Icon(ui.IconProps{Name: "info"})
			Waiting
		</p>
	</div>
}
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

## API Reference (Go)

### `ui.Icon`

`Icon(p IconProps)`

Icon draws a Lucide icon. It is hidden from assistive technology.

| Field | Type | Description |
| --- | --- | --- |
| `Name` | `string` | A built-in Lucide name (`check`, `lucide-check`), or any CSS class (`hero-x-mark`) for the host's own icon set. |
| `Class` | `string` | Merged after `size-4 shrink-0`, so the caller wins. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: none

No keys of its own. It is not focusable.
