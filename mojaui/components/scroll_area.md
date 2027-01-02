# Scroll Area

A region that scrolls its content, keyboard-focusable and named, with a thin scrollbar in the theme colours.

```elixir
defmodule MyAppWeb.ScrollAreaTags do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ScrollArea

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :tags, for(n <- 50..1//-1, do: "v1.2.0-beta.#{n}"))

    ~H"""
    <div id={@id} class="p-6">
      <.scroll_area
        id="scroll-tags"
        label="Release tags"
        class="h-72 w-48 rounded-md border"
      >
        <div class="p-4">
          <h2 class="mb-4 text-sm leading-none font-medium">Tags</h2>
          <ul>
            <li :for={tag <- @tags} class="border-b py-2 text-sm last:border-b-0">{tag}</li>
          </ul>
        </div>
      </.scroll_area>
    </div>
    """
  end
end
```

```templ
package main

import (
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ scrollAreaTags() {
	<div id="example" class="p-6">
		@ui.ScrollArea(ui.ScrollAreaProps{
			ID: "scroll-tags", Label: "Release tags", Class: "h-72 w-48 rounded-md border",
		}) {
			<div class="p-4">
				<h2 class="mb-4 text-sm leading-none font-medium">Tags</h2>
				<ul>
					for n := 50; n >= 1; n-- {
						<li class="border-b py-2 text-sm last:border-b-0">{ "v1.2.0-beta." + strconv.Itoa(n) }</li>
					}
				</ul>
			</div>
		}
	</div>
}
```

## Installation

```bash
mix moja_ui.add scroll_area
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

Give the area a size and a `label`, so keyboard users can reach and scroll it.

```heex
<.scroll_area id="notes" label="Call notes" class="h-72 w-64 rounded-md border">
  <div class="p-4">Notes</div>
</.scroll_area>
```

Use `orientation="horizontal"` or `"both"` for wide content.

## Examples

### Horizontal

A row that scrolls sideways.

```elixir
defmodule MyAppWeb.ScrollAreaImages do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ScrollArea

  @impl true
  def render(assigns) do
    # Tinted tiles stand in for pictures, so the example needs no image files.
    assigns =
      assign(assigns, :tiles, [
        {"Sunrise", "bg-chart-1/40"},
        {"Market", "bg-chart-2/40"},
        {"Harbour", "bg-chart-3/40"},
        {"Savanna", "bg-chart-4/40"},
        {"Mountain", "bg-chart-5/40"},
        {"Coast", "bg-accent"}
      ])

    ~H"""
    <div id={@id} class="p-6">
      <.scroll_area
        id="scroll-images"
        orientation="horizontal"
        label="Pictures"
        class="w-96 max-w-full rounded-md border whitespace-nowrap"
      >
        <div class="flex w-max gap-4 p-4">
          <figure :for={{name, color} <- @tiles} class="shrink-0">
            <div role="img" aria-label={name} class={["h-40 w-32 rounded-md", color]}></div>
            <figcaption class="pt-2 text-xs text-muted-foreground">{name}</figcaption>
          </figure>
        </div>
      </.scroll_area>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ scrollAreaImages() {
	{{
		tiles := []struct{ name, color string }{
			{"Sunrise", "bg-chart-1/40"},
			{"Market", "bg-chart-2/40"},
			{"Harbour", "bg-chart-3/40"},
			{"Savanna", "bg-chart-4/40"},
			{"Mountain", "bg-chart-5/40"},
			{"Coast", "bg-accent"},
		}
	}}
	<div id="example" class="p-6">
		@ui.ScrollArea(ui.ScrollAreaProps{
			ID:          "scroll-images",
			Orientation: "horizontal",
			Label:       "Pictures",
			Class:       "w-96 max-w-full rounded-md border whitespace-nowrap",
		}) {
			<div class="flex w-max gap-4 p-4">
				for _, tile := range tiles {
					<figure class="shrink-0">
						<div role="img" aria-label={ tile.name } class={ "h-40 w-32 rounded-md " + tile.color }></div>
						<figcaption class="pt-2 text-xs text-muted-foreground">{ tile.name }</figcaption>
					</figure>
				}
			</div>
		}
	</div>
}
```

### A panel of messages

The header stays while the list under it scrolls.

```elixir
defmodule MyAppWeb.ScrollAreaChat do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ScrollArea

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm rounded-xl border">
      <p class="border-b px-4 py-3 text-sm font-medium">Call notes</p>
      <.scroll_area id={"#{@id}-notes"} label="Call notes" class="h-64">
        <ul class="grid gap-3 p-4 text-sm">
          <li :for={n <- 1..14} class="flex justify-between gap-4">
            <span>Asked about the delivery day</span>
            <span class="text-muted-foreground tabular-nums">{n}</span>
          </li>
        </ul>
      </.scroll_area>
    </div>
    """
  end
end
```

```templ
package main

import (
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ scrollAreaChat() {
	<div id="example" class="w-full max-w-sm rounded-xl border">
		<p class="border-b px-4 py-3 text-sm font-medium">Call notes</p>
		@ui.ScrollArea(ui.ScrollAreaProps{ID: "example-notes", Label: "Call notes", Class: "h-64"}) {
			<ul class="grid gap-3 p-4 text-sm">
				for n := 1; n <= 14; n++ {
					<li class="flex justify-between gap-4">
						<span>Asked about the delivery day</span>
						<span class="text-muted-foreground tabular-nums">{ strconv.Itoa(n) }</span>
					</li>
				}
			</ul>
		}
	</div>
}
```

### A shade where there is more

The shade goes at the end of the content. The bar can be hidden then.

```elixir
defmodule MyAppWeb.ScrollAreaEdges do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ScrollArea

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-md gap-6">
      <.scroll_area
        id={"#{@id}-rows"}
        edges="shadow"
        class="h-48 rounded-md border"
        label="Orders"
      >
        <ul class="divide-y px-4 text-sm">
          <li :for={n <- 1040..1056} class="py-2">
            {gettext("Order %{number}", number: n)}
          </li>
        </ul>
      </.scroll_area>
      <.scroll_area
        id={"#{@id}-row"}
        orientation="horizontal"
        edges="shadow"
        scrollbar="none"
        label="Villages"
      >
        <ul class="flex w-max gap-6 px-2 py-3 text-sm">
          <li :for={n <- 1..16}>{gettext("Village %{n}", n: n)}</li>
        </ul>
      </.scroll_area>
    </div>
    """
  end
end
```

```templ
package main

import (
	"fmt"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ scrollAreaEdges() {
	<div id="example" class="grid w-full max-w-md gap-6">
		@ui.ScrollArea(ui.ScrollAreaProps{
			ID: "example-rows", Edges: "shadow", Class: "h-48 rounded-md border", Label: "Orders",
		}) {
			<ul class="divide-y px-4 text-sm">
				for n := 1040; n <= 1056; n++ {
					<li class="py-2">{ fmt.Sprintf("Order %v", n) }</li>
				}
			</ul>
		}
		@ui.ScrollArea(ui.ScrollAreaProps{
			ID: "example-row", Orientation: "horizontal", Edges: "shadow", Scrollbar: "none", Label: "Villages",
		}) {
			<ul class="flex w-max gap-6 px-2 py-3 text-sm">
				for n := 1; n <= 16; n++ {
					<li>{ fmt.Sprintf("Village %v", n) }</li>
				}
			</ul>
		}
	</div>
}
```

### Right to left

The scroll bar moves to the left.

```elixir
defmodule MyAppWeb.ScrollAreaRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ScrollArea

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar">
      <.scroll_area id={"#{@id}-list"} label="المدن" class="h-56 w-48 rounded-md border">
        <ul class="p-4 text-sm">
          <li
            :for={
              city <- [
                "دار السلام",
                "دودوما",
                "أروشا",
                "مبيا",
                "موانزا",
                "تانغا",
                "موروغورو",
                "كيغوما",
                "طابورا",
                "سينغيدا"
              ]
            }
            class="border-b py-2"
          >
            {city}
          </li>
        </ul>
      </.scroll_area>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ scrollAreaRtl() {
	{{ cities := []string{"دار السلام", "دودوما", "أروشا", "مبيا", "موانزا", "تانغا", "موروغورو", "كيغوما", "طابورا", "سينغيدا"} }}
	<div id="example" dir="rtl" lang="ar">
		@ui.ScrollArea(ui.ScrollAreaProps{ID: "example-list", Label: "المدن", Class: "h-56 w-48 rounded-md border"}) {
			<ul class="p-4 text-sm">
				for _, city := range cities {
					<li class="border-b py-2">{ city }</li>
				}
			</ul>
		}
	</div>
}
```

## About

Markup only, no JavaScript, and no scrollbar of its own. It is a plain element
with `overflow: auto` and the standard `scrollbar-width` and `scrollbar-color`
properties, so the browser's own scrolling (wheel, touch, keys, scroll
anchoring) is kept. It differs from shadcn's, which draws its own scrollbar
with Radix.

    <.scroll_area class="h-72 w-48 rounded-md border" label="Tags">
      <div class="p-4">…</div>
    </.scroll_area>

Give the region a size (`h-72`, `max-h-96`, `w-96`); it scrolls when its
content is larger. `orientation` picks the axis: `vertical` (the default),
`horizontal` or `both`.

`edges="shadow"` draws a soft shade on an edge while there is more to see past
it, and takes it away at the end. It is CSS only. It lies on the colour of the page;
on another surface name that one: `class="[--scroll-surface:var(--card)]"`. An
opaque child covers it, so it is for text and rows, not for a wall of pictures.

`scrollbar="none"` hides the bar, and the region still scrolls in every way. Use it
with `edges="shadow"`, so that something says there is more. `auto` is the
browser's own bar.

The region is focusable (`tabindex="0"`) and named (`role="region"` with an
`aria-label`), so a person who uses a keyboard can scroll it with the arrow
keys (and a vertical one with `Page Up`, `Page Down`, `Home` and `End`), and a screen reader says what
it is. `label` defaults to the translated "Scrollable region"; pass a more
specific name when the page has several.

## API Reference

### `<.scroll_area>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `orientation` | `"vertical" \| "horizontal" \| "both"` | `"vertical"` | The axis that scrolls. |
| `edges` | `"none" \| "shadow"` | `"none"` | `shadow`: a soft shade on an edge while there is more to see past it. |
| `scrollbar` | `"thin" \| "none" \| "auto"` | `"thin"` | `none` hides the bar, and the region still scrolls. `auto` is the browser's own. |
| `label` | `string` | `nil` | The region's accessible name (`aria-label`). Defaults to the translated "Scrollable region". |
| `class` | `any` | `nil` | Give the region a size here. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## API Reference (Go)

### `ui.ScrollArea`

`ScrollArea(p ScrollAreaProps)`

ScrollArea renders a focusable, named region that scrolls its content.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Orientation` | `string` | vertical (default), horizontal or both. |
| `Edges` | `string` | none (default) or shadow. |
| `Scrollbar` | `string` | thin (default), none or auto. |
| `Label` | `string` | Label is aria-label; defaults to translated "Scrollable region". |
| `Class` | `string` | Give the region a size here. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: none

| Key | Action |
| --- | --- |
| `Tab` | Moves focus into the region and out of it |
| `ArrowUp`, `ArrowDown`, `ArrowLeft`, `ArrowRight` | Scrolls the focused region a little along an axis it scrolls |
| `PageUp`, `PageDown`, `Space`, `Home`, `End` | Scrolls a vertical region by a page, or to the start or the end |
