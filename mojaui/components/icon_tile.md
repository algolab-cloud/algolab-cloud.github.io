# Icon Tile

A small square that gives an icon the same size and surface in rows, cards and empty states.

```elixir
defmodule MyAppWeb.IconTileVariants do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.IconTile

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.icon_tile><.icon name="bell" /></.icon_tile>
      <.icon_tile variant="raised"><.icon name="mail" /></.icon_tile>
      <.icon_tile variant="soft"><.icon name="sparkles" /></.icon_tile>
      <.icon_tile variant="solid"><.icon name="package" /></.icon_tile>
      <.icon_tile variant="frame"><.icon name="layers" /></.icon_tile>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ iconTileVariants() {
	<div id="example" class="flex flex-wrap items-center gap-4 p-6">
		@ui.IconTile(ui.IconTileProps{}) {
			@ui.Icon(ui.IconProps{Name: "bell"})
		}
		@ui.IconTile(ui.IconTileProps{Variant: "raised"}) {
			@ui.Icon(ui.IconProps{Name: "mail"})
		}
		@ui.IconTile(ui.IconTileProps{Variant: "soft"}) {
			@ui.Icon(ui.IconProps{Name: "sparkles"})
		}
		@ui.IconTile(ui.IconTileProps{Variant: "solid"}) {
			@ui.Icon(ui.IconProps{Name: "package"})
		}
		@ui.IconTile(ui.IconTileProps{Variant: "frame"}) {
			@ui.Icon(ui.IconProps{Name: "layers"})
		}
	</div>
}
```

## Installation

```bash
mix moja_ui.add icon_tile
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.icon_tile variant="soft" tone="info"><.icon name="bell" /></.icon_tile>
```

## When to use it

- At the start of list rows, so their text lines up.
- At the top of a card, a figure or an empty state.

## When to use something else

- For a person or a company, use `avatar`.
- For something to press, use `button` with `size="icon"`.
- For a word about a status, use `badge`.

## Accessibility

The tile is decoration. Say in the text beside it what it stands for.

## Examples

### Colours of the theme

The tone names a token, so it follows the theme and the dark mode.

```elixir
defmodule MyAppWeb.IconTileTones do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.IconTile

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.icon_tile variant="soft" tone="primary"><.icon name="star" /></.icon_tile>
      <.icon_tile variant="soft" tone="success"><.icon name="circle-check" /></.icon_tile>
      <.icon_tile variant="soft" tone="warning"><.icon name="triangle-alert" /></.icon_tile>
      <.icon_tile variant="soft" tone="info"><.icon name="info" /></.icon_tile>
      <.icon_tile variant="soft" tone="destructive"><.icon name="circle-x" /></.icon_tile>
      <.icon_tile variant="solid" tone="success"><.icon name="check" /></.icon_tile>
      <.icon_tile variant="solid" tone="destructive"><.icon name="x" /></.icon_tile>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ iconTileTones() {
	<div id="example" class="flex flex-wrap items-center gap-4 p-6">
		@ui.IconTile(ui.IconTileProps{Variant: "soft", Tone: "primary"}) {
			@ui.Icon(ui.IconProps{Name: "star"})
		}
		@ui.IconTile(ui.IconTileProps{Variant: "soft", Tone: "success"}) {
			@ui.Icon(ui.IconProps{Name: "circle-check"})
		}
		@ui.IconTile(ui.IconTileProps{Variant: "soft", Tone: "warning"}) {
			@ui.Icon(ui.IconProps{Name: "triangle-alert"})
		}
		@ui.IconTile(ui.IconTileProps{Variant: "soft", Tone: "info"}) {
			@ui.Icon(ui.IconProps{Name: "info"})
		}
		@ui.IconTile(ui.IconTileProps{Variant: "soft", Tone: "destructive"}) {
			@ui.Icon(ui.IconProps{Name: "circle-x"})
		}
		@ui.IconTile(ui.IconTileProps{Variant: "solid", Tone: "success"}) {
			@ui.Icon(ui.IconProps{Name: "check"})
		}
		@ui.IconTile(ui.IconTileProps{Variant: "solid", Tone: "destructive"}) {
			@ui.Icon(ui.IconProps{Name: "x"})
		}
	</div>
}
```

### Sizes

The icon and the corners grow with the tile.

```elixir
defmodule MyAppWeb.IconTileSizes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.IconTile

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.icon_tile :for={size <- ~w(xs sm default lg xl)} size={size} variant="frame">
        <.icon name="credit-card" />
      </.icon_tile>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ iconTileSizes() {
	<div id="example" class="flex flex-wrap items-center gap-4 p-6">
		for _, size := range []string{"xs", "sm", "default", "lg", "xl"} {
			@ui.IconTile(ui.IconTileProps{Size: size, Variant: "frame"}) {
				@ui.Icon(ui.IconProps{Name: "credit-card"})
			}
		}
	</div>
}
```

### In a list

One size of tile lines up the text of every row.

```elixir
defmodule MyAppWeb.IconTileRows do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.IconTile

  def render(assigns) do
    ~H"""
    <ul id={@id} class="grid w-full max-w-sm gap-4 p-6 text-sm">
      <li class="flex items-center gap-3">
        <.icon_tile variant="soft" tone="success"><.icon name="download" /></.icon_tile>
        <div>
          <p class="font-medium">Payment received</p>
          <p class="text-muted-foreground">Added to the main account</p>
        </div>
      </li>
      <li class="flex items-center gap-3">
        <.icon_tile variant="soft" tone="warning"><.icon name="calendar" /></.icon_tile>
        <div>
          <p class="font-medium">Invoice due soon</p>
          <p class="text-muted-foreground">Three days left</p>
        </div>
      </li>
    </ul>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ iconTileRows() {
	<ul id="example" class="grid w-full max-w-sm gap-4 p-6 text-sm">
		<li class="flex items-center gap-3">
			@ui.IconTile(ui.IconTileProps{Variant: "soft", Tone: "success"}) {
				@ui.Icon(ui.IconProps{Name: "download"})
			}
			<div>
				<p class="font-medium">Payment received</p>
				<p class="text-muted-foreground">Added to the main account</p>
			</div>
		</li>
		<li class="flex items-center gap-3">
			@ui.IconTile(ui.IconTileProps{Variant: "soft", Tone: "warning"}) {
				@ui.Icon(ui.IconProps{Name: "calendar"})
			}
			<div>
				<p class="font-medium">Invoice due soon</p>
				<p class="text-muted-foreground">Three days left</p>
			</div>
		</li>
	</ul>
}
```

### Movement under the pointer

A tile that grows, one whose icon turns, and one that follows its card.

```elixir
defmodule MyAppWeb.IconTileHover do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.IconTile
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Card

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-6 p-6">
      <.icon_tile hover="grow" variant="soft" size="lg"><.icon name="package" /></.icon_tile>
      <.icon_tile hover="tilt" variant="soft" size="lg"><.icon name="bell" /></.icon_tile>
      <.card size="sm" variant="outline">
        <.card_content class="flex items-center gap-3 text-sm">
          <.icon_tile hover="tilt"><.icon name="calendar" /></.icon_tile>
          Invoice due soon
        </.card_content>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ iconTileHover() {
	<div id="example" class="flex flex-wrap items-center justify-center gap-6 p-6">
		@ui.IconTile(ui.IconTileProps{Hover: "grow", Variant: "soft", Size: "lg"}) {
			@ui.Icon(ui.IconProps{Name: "package"})
		}
		@ui.IconTile(ui.IconTileProps{Hover: "tilt", Variant: "soft", Size: "lg"}) {
			@ui.Icon(ui.IconProps{Name: "bell"})
		}
		@ui.Card(ui.CardProps{Size: "sm", Variant: "outline"}) {
			@ui.CardContent(ui.PartProps{Class: "flex items-center gap-3 text-sm"}) {
				@ui.IconTile(ui.IconTileProps{Hover: "tilt"}) {
					@ui.Icon(ui.IconProps{Name: "calendar"})
				}
				Invoice due soon
			}
		}
	</div>
}
```

### Right to left

The tile stands at the start of the row, on the right.

```elixir
defmodule MyAppWeb.IconTileRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.IconTile

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="flex items-center gap-3 p-6 text-sm">
      <.icon_tile variant="frame"><.icon name="users" /></.icon_tile>
      <span class="font-medium">Team</span>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ iconTileRTL() {
	<div id="example" dir="rtl" class="flex items-center gap-3 p-6 text-sm">
		@ui.IconTile(ui.IconTileProps{Variant: "frame"}) {
			@ui.Icon(ui.IconProps{Name: "users"})
		}
		<span class="font-medium">Team</span>
	</div>
}
```

## About

Markup only, no JavaScript. For the start of a list row, the top of a card, a
figure or an empty state:

    <.icon_tile><.icon name="bell" /></.icon_tile>
    <.icon_tile variant="soft" tone="success"><.icon name="check" /></.icon_tile>
    <.icon_tile variant="solid" size="lg"><.icon name="package" /></.icon_tile>

The tile sizes the icon, so the icon needs no class of its own. `tone` colours
it with a token of your theme. A `solid` tile is filled, and warning and info are
colours for text and dots only, so those two raise an `ArgumentError` there.

`hover="grow"` or `hover="tilt"` moves the tile or its icon under the pointer. A tile in
a card, an item, a link or a button follows that one, also with the keyboard:

    <.item navigate="/inbox">
      <.icon_tile hover="tilt"><.icon name="bell" /></.icon_tile>…
    </.item>

The tile says nothing to a screen reader: put the meaning in the text beside it.

## API Reference

### `<.icon_tile>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `variant` | `"outline" \| "raised" \| "soft" \| "solid" \| "frame"` | `"outline"` |  |
| `size` | `"xs" \| "sm" \| "default" \| "lg" \| "xl"` | `"default"` |  |
| `tone` | `nil \| "primary" \| "success" \| "warning" \| "info" \| "destructive"` | `nil` | A colour of the theme. `solid` takes `primary`, `success` and `destructive`. |
| `hover` | `"none" \| "grow" \| "tilt"` | `"none"` | Movement under the pointer: the tile grows a little, or its icon turns a little. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | One icon, or one or two letters. |

## API Reference (Go)

### `ui.IconTile`

`IconTile(p IconTileProps)`

IconTile renders a small square that gives an icon a consistent size and surface.

| Field | Type | Description |
| --- | --- | --- |
| `Variant` | `string` | outline (default), raised, soft, solid or frame. |
| `Size` | `string` | xs, sm, default, lg or xl. |
| `Tone` | `string` | Tone colours the tile with a theme token: primary, success, warning, info or destructive. For solid, only primary, success and destructive are valid. |
| `Hover` | `string` | none (default), grow or tilt. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: none

No keys of its own. It is not focusable.
