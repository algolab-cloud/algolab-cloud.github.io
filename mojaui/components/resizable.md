# Resizable

Panels that the person resizes with a drag or the arrow keys, side by side or stacked.

```elixir
defmodule MyAppWeb.ResizableWithHandle do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Resizable

  @impl true
  def mount(socket), do: {:ok, assign(socket, :tick, 0)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} data-tick={@tick} class="p-6">
      <.resizable_panel_group id="resizable-grip" class="min-h-[200px] max-w-md rounded-lg border">
        <.resizable_panel id="resizable-grip-sidebar" default_size={30} min_size={20} max_size={60}>
          <div class="flex h-full items-center justify-center p-6">
            <span class="font-semibold">Sidebar</span>
          </div>
        </.resizable_panel>
        <.resizable_handle with_handle />
        <.resizable_panel id="resizable-grip-content" default_size={70}>
          <div class="flex h-full items-center justify-center p-6">
            <span class="font-semibold">Content</span>
          </div>
        </.resizable_panel>
      </.resizable_panel_group>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openResizableWithHandle() Example { return &resizableWithHandle{} }

type resizableWithHandle struct{ count int }

func (r *resizableWithHandle) tick(n int) { r.count = n }

templ (r *resizableWithHandle) view() {
	<div id="example" data-tick={ strconv.Itoa(r.count) } class="p-6">
		@ui.ResizablePanelGroup(ui.ResizablePanelGroupProps{ID: "resizable-grip", Class: "min-h-[200px] max-w-md rounded-lg border"}) {
			@ui.ResizablePanel(ui.ResizablePanelProps{
				ID:          "resizable-grip-sidebar",
				DefaultSize: new(30.0),
				MinSize:     new(20.0),
				MaxSize:     new(60.0),
			}) {
				<div class="flex h-full items-center justify-center p-6">
					<span class="font-semibold">Sidebar</span>
				</div>
			}
			@ui.ResizableHandle(ui.ResizableHandleProps{WithHandle: true})
			@ui.ResizablePanel(ui.ResizablePanelProps{ID: "resizable-grip-content", DefaultSize: new(70.0)}) {
				<div class="flex h-full items-center justify-center p-6">
					<span class="font-semibold">Content</span>
				</div>
			}
		}
	</div>
}
```

## Installation

```bash
mix moja_ui.add resizable
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

Give the group and each panel an `id`. Sizes are percentages.

```heex
<.resizable_panel_group id="split" class="h-64 rounded-lg border">
  <.resizable_panel id="split-list" default_size={30}>List</.resizable_panel>
  <.resizable_handle with_handle />
  <.resizable_panel id="split-detail" default_size={70}>Detail</.resizable_panel>
</.resizable_panel_group>
```

## Composition

```text
resizable_panel_group
├── resizable_panel
├── resizable_handle
└── resizable_panel
```

## Examples

### Horizontal

Two panels side by side that the person can drag.

```elixir
defmodule MyAppWeb.ResizableHorizontal do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Resizable

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.resizable_panel_group id="resizable-horizontal" class="h-[200px] max-w-md rounded-lg border">
        <.resizable_panel id="resizable-horizontal-one" default_size={25} min_size={10}>
          <div class="flex h-full items-center justify-center p-6">
            <span class="font-semibold">One</span>
          </div>
        </.resizable_panel>
        <.resizable_handle />
        <.resizable_panel id="resizable-horizontal-two" default_size={50}>
          <div class="flex h-full items-center justify-center p-6">
            <span class="font-semibold">Two</span>
          </div>
        </.resizable_panel>
        <.resizable_handle />
        <.resizable_panel id="resizable-horizontal-three" default_size={25} min_size={10}>
          <div class="flex h-full items-center justify-center p-6">
            <span class="font-semibold">Three</span>
          </div>
        </.resizable_panel>
      </.resizable_panel_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ resizableHorizontal() {
	<div id="example" class="p-6">
		@ui.ResizablePanelGroup(ui.ResizablePanelGroupProps{ID: "resizable-horizontal", Class: "h-[200px] max-w-md rounded-lg border"}) {
			@ui.ResizablePanel(ui.ResizablePanelProps{ID: "resizable-horizontal-one", DefaultSize: new(25.0), MinSize: new(10.0)}) {
				<div class="flex h-full items-center justify-center p-6">
					<span class="font-semibold">One</span>
				</div>
			}
			@ui.ResizableHandle(ui.ResizableHandleProps{})
			@ui.ResizablePanel(ui.ResizablePanelProps{ID: "resizable-horizontal-two", DefaultSize: new(50.0)}) {
				<div class="flex h-full items-center justify-center p-6">
					<span class="font-semibold">Two</span>
				</div>
			}
			@ui.ResizableHandle(ui.ResizableHandleProps{})
			@ui.ResizablePanel(ui.ResizablePanelProps{ID: "resizable-horizontal-three", DefaultSize: new(25.0), MinSize: new(10.0)}) {
				<div class="flex h-full items-center justify-center p-6">
					<span class="font-semibold">Three</span>
				</div>
			}
		}
	</div>
}
```

### Vertical

Panels stacked with a line to drag up and down.

```elixir
defmodule MyAppWeb.ResizableVertical do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Resizable

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.resizable_panel_group
        id="resizable-vertical"
        orientation="vertical"
        class="h-[200px] max-w-md rounded-lg border"
      >
        <.resizable_panel id="resizable-vertical-header" default_size={25} min_size={10}>
          <div class="flex h-full items-center justify-center p-6">
            <span class="font-semibold">Header</span>
          </div>
        </.resizable_panel>
        <.resizable_handle with_handle />
        <.resizable_panel id="resizable-vertical-content" default_size={75} min_size={20}>
          <div class="flex h-full items-center justify-center p-6">
            <span class="font-semibold">Content</span>
          </div>
        </.resizable_panel>
      </.resizable_panel_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ resizableVertical() {
	<div id="example" class="p-6">
		@ui.ResizablePanelGroup(ui.ResizablePanelGroupProps{
			ID:          "resizable-vertical",
			Orientation: "vertical",
			Class:       "h-[200px] max-w-md rounded-lg border",
		}) {
			@ui.ResizablePanel(ui.ResizablePanelProps{ID: "resizable-vertical-header", DefaultSize: new(25.0), MinSize: new(10.0)}) {
				<div class="flex h-full items-center justify-center p-6">
					<span class="font-semibold">Header</span>
				</div>
			}
			@ui.ResizableHandle(ui.ResizableHandleProps{WithHandle: true})
			@ui.ResizablePanel(ui.ResizablePanelProps{ID: "resizable-vertical-content", DefaultSize: new(75.0), MinSize: new(20.0)}) {
				<div class="flex h-full items-center justify-center p-6">
					<span class="font-semibold">Content</span>
				</div>
			}
		}
	</div>
}
```

### Nested

A group inside a panel makes three areas.

```elixir
defmodule MyAppWeb.ResizableNested do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Resizable

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.resizable_panel_group id="resizable-nested" class="min-h-[200px] max-w-md rounded-lg border">
        <.resizable_panel id="resizable-nested-one" default_size={50}>
          <div class="flex h-full items-center justify-center p-6">
            <span class="font-semibold">One</span>
          </div>
        </.resizable_panel>
        <.resizable_handle />
        <.resizable_panel id="resizable-nested-right" default_size={50}>
          <.resizable_panel_group id="resizable-nested-inner" orientation="vertical">
            <.resizable_panel id="resizable-nested-two" default_size={25}>
              <div class="flex h-full items-center justify-center p-6">
                <span class="font-semibold">Two</span>
              </div>
            </.resizable_panel>
            <.resizable_handle />
            <.resizable_panel id="resizable-nested-three" default_size={75}>
              <div class="flex h-full items-center justify-center p-6">
                <span class="font-semibold">Three</span>
              </div>
            </.resizable_panel>
          </.resizable_panel_group>
        </.resizable_panel>
      </.resizable_panel_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ resizableNested() {
	<div id="example" class="p-6">
		@ui.ResizablePanelGroup(ui.ResizablePanelGroupProps{ID: "resizable-nested", Class: "min-h-[200px] max-w-md rounded-lg border"}) {
			@ui.ResizablePanel(ui.ResizablePanelProps{ID: "resizable-nested-one", DefaultSize: new(50.0)}) {
				<div class="flex h-full items-center justify-center p-6">
					<span class="font-semibold">One</span>
				</div>
			}
			@ui.ResizableHandle(ui.ResizableHandleProps{})
			@ui.ResizablePanel(ui.ResizablePanelProps{ID: "resizable-nested-right", DefaultSize: new(50.0)}) {
				@ui.ResizablePanelGroup(ui.ResizablePanelGroupProps{ID: "resizable-nested-inner", Orientation: "vertical"}) {
					@ui.ResizablePanel(ui.ResizablePanelProps{ID: "resizable-nested-two", DefaultSize: new(25.0)}) {
						<div class="flex h-full items-center justify-center p-6">
							<span class="font-semibold">Two</span>
						</div>
					}
					@ui.ResizableHandle(ui.ResizableHandleProps{})
					@ui.ResizablePanel(ui.ResizablePanelProps{ID: "resizable-nested-three", DefaultSize: new(75.0)}) {
						<div class="flex h-full items-center justify-center p-6">
							<span class="font-semibold">Three</span>
						</div>
					}
				}
			}
		}
	</div>
}
```

### Panel sizes to the server

The server sets and receives the sizes.

```elixir
defmodule MyAppWeb.ResizableServerSizes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Resizable

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, sizes: %{}, pushes: 0)}

  @impl true
  def handle_event("resized", %{"value" => sizes}, socket) do
    {:noreply, assign(socket, sizes: sizes, pushes: socket.assigns.pushes + 1)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col gap-4 p-6">
      <.resizable_panel_group
        id="resizable-server"
        class="h-[200px] max-w-md rounded-lg border"
        on_resize="resized"
        target={@myself}
      >
        <.resizable_panel id="resizable-server-one" default_size={25} min_size={10}>
          <div class="flex h-full items-center justify-center p-6">
            <span class="font-semibold">One</span>
          </div>
        </.resizable_panel>
        <.resizable_handle />
        <.resizable_panel id="resizable-server-two" default_size={50}>
          <div class="flex h-full items-center justify-center p-6">
            <span class="font-semibold">Two</span>
          </div>
        </.resizable_panel>
        <.resizable_handle />
        <.resizable_panel id="resizable-server-three" default_size={25} min_size={10}>
          <div class="flex h-full items-center justify-center p-6">
            <span class="font-semibold">Three</span>
          </div>
        </.resizable_panel>
      </.resizable_panel_group>
      <p id="resizable-server-sizes" class="font-mono text-xs text-muted-foreground">
        {format(@sizes)}
      </p>
      <p id="resizable-server-pushes" class="text-sm text-muted-foreground">
        {gettext("%{pushes} updates from the browser", pushes: @pushes)}
      </p>
    </div>
    """
  end

  defp format(sizes) do
    sizes
    |> Enum.sort()
    |> Enum.map_join(", ", fn {id, size} ->
      "#{String.replace_prefix(id, "resizable-server-", "")}: #{size}"
    end)
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"
	"maps"
	"slices"
	"strconv"
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openResizableServerSizes() Example { return &resizableServerSizes{} }

type resizableServerSizes struct {
	sizes  map[string]float64
	pushes int
}

func (r *resizableServerSizes) handle(e *Event) {
	if e.Name == "resized" {
		sizes := map[string]float64{}
		if err := e.json("value", &sizes); err == nil {
			r.sizes = sizes
		}
		r.pushes++
	}
}

templ (r *resizableServerSizes) view() {
	<div id="example" class="flex flex-col gap-4 p-6">
		@ui.ResizablePanelGroup(ui.ResizablePanelGroupProps{
			ID:       "resizable-server",
			Class:    "h-[200px] max-w-md rounded-lg border",
			OnResize: moja.Post("resized"),
		}) {
			@ui.ResizablePanel(ui.ResizablePanelProps{ID: "resizable-server-one", DefaultSize: new(25.0), MinSize: new(10.0)}) {
				<div class="flex h-full items-center justify-center p-6">
					<span class="font-semibold">One</span>
				</div>
			}
			@ui.ResizableHandle(ui.ResizableHandleProps{})
			@ui.ResizablePanel(ui.ResizablePanelProps{ID: "resizable-server-two", DefaultSize: new(50.0)}) {
				<div class="flex h-full items-center justify-center p-6">
					<span class="font-semibold">Two</span>
				</div>
			}
			@ui.ResizableHandle(ui.ResizableHandleProps{})
			@ui.ResizablePanel(ui.ResizablePanelProps{ID: "resizable-server-three", DefaultSize: new(25.0), MinSize: new(10.0)}) {
				<div class="flex h-full items-center justify-center p-6">
					<span class="font-semibold">Three</span>
				</div>
			}
		}
		<p id="resizable-server-sizes" class="font-mono text-xs text-muted-foreground">
			{ resizableFormatSizes(r.sizes) }
		</p>
		<p id="resizable-server-pushes" class="text-sm text-muted-foreground">
			{ fmt.Sprintf("%v updates from the browser", r.pushes) }
		</p>
	</div>
}

func resizableFormatSizes(sizes map[string]float64) string {
	if len(sizes) == 0 {
		return ""
	}
	keys := slices.Sorted(maps.Keys(sizes))
	parts := make([]string, len(keys))
	for i, id := range keys {
		name := strings.TrimPrefix(id, "resizable-server-")
		parts[i] = fmt.Sprintf("%s: %s", name, strconv.FormatFloat(sizes[id], 'f', -1, 64))
	}
	return strings.Join(parts, ", ")
}
```

### Right to left

Dragging and arrow keys follow the reading direction.

```elixir
defmodule MyAppWeb.ResizableRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Resizable

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="p-6">
      <.resizable_panel_group id="resizable-rtl" class="h-[200px] max-w-md rounded-lg border">
        <.resizable_panel id="resizable-rtl-one" default_size={30} min_size={10}>
          <div class="flex h-full items-center justify-center p-6">
            <span class="font-semibold">One</span>
          </div>
        </.resizable_panel>
        <.resizable_handle with_handle />
        <.resizable_panel id="resizable-rtl-two" default_size={70}>
          <div class="flex h-full items-center justify-center p-6">
            <span class="font-semibold">Two</span>
          </div>
        </.resizable_panel>
      </.resizable_panel_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ resizableRtl() {
	<div id="example" dir="rtl" class="p-6">
		@ui.ResizablePanelGroup(ui.ResizablePanelGroupProps{ID: "resizable-rtl", Class: "h-[200px] max-w-md rounded-lg border"}) {
			@ui.ResizablePanel(ui.ResizablePanelProps{ID: "resizable-rtl-one", DefaultSize: new(30.0), MinSize: new(10.0)}) {
				<div class="flex h-full items-center justify-center p-6">
					<span class="font-semibold">One</span>
				</div>
			}
			@ui.ResizableHandle(ui.ResizableHandleProps{WithHandle: true})
			@ui.ResizablePanel(ui.ResizablePanelProps{ID: "resizable-rtl-two", DefaultSize: new(70.0)}) {
				<div class="flex h-full items-center justify-center p-6">
					<span class="font-semibold">Two</span>
				</div>
			}
		}
	</div>
}
```

## About

Markup plus a colocated hook (`phx-hook=".Resizable"`), no UI SDK. A group
lays its panels out with flexbox; the handle between two panels is a focusable
separator that moves with the arrow keys or a drag, and the hook keeps the
panels' sizes, in percent of the group.

    <.resizable_panel_group id="layout" class="min-h-[200px] max-w-md rounded-lg border">
      <.resizable_panel id="layout-a" default_size={25} min_size={15}>One</.resizable_panel>
      <.resizable_handle with_handle />
      <.resizable_panel id="layout-b" default_size={75}>Two</.resizable_panel>
    </.resizable_panel_group>

`orientation="vertical"` stacks the panels; give the group a height. Panels
take `default_size`, `min_size` and `max_size` as percentages of the group
(give every panel a `default_size`, and let them add up to 100). Panels need an
`id`, because the handle names the panel it controls with `aria-controls`.
Panels can nest: a vertical group can sit inside a panel of a horizontal one.

A handle is the separator of the WAI-ARIA "Window Splitter" pattern. It
controls the panel before it: `aria-valuenow` is that panel's size in percent,
and `aria-valuemin` and `aria-valuemax` are the limits the neighbouring panel
leaves it. The hook sets these three and `aria-controls` in the browser and
sets them again after every patch, so a server update never resets the sizes
the person chose. `dir="rtl"` works: the first panel is on the right, and the
arrow keys swap.

`on_resize` is sent once when a drag or a key step ends — not on every
pointer move. It receives `%{"id" => id, "value" => sizes}`, where `sizes`
maps each panel's `id` to its size in percent of the group. Nothing is sent
while the attribute is not set.

## API Reference

### `<.resizable_panel_group>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | Required: the hook finds its panels and handles by it. |
| `orientation` | `"horizontal" \| "vertical"` | `"horizontal"` | `vertical` stacks the panels; give the group a height. |
| `step` | `integer` | `10` | How many percent one arrow key press moves a handle. |
| `on_resize` | `any` | `nil` | An event name or a `%JS{}`, sent when a drag or key step ends: `%{"id" => id, "value" => sizes}`. |
| `target` | `any` | `nil` | `phx-target` for `on_resize`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the root: `dir`, `data-*`. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.resizable_panel>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | Required: the handle before the next panel names it. |
| `default_size` | `any` | `nil` | The size at the start, in percent. Give every panel one; they should add up to 100. |
| `min_size` | `any` | `0` | The smallest size in percent (a number). |
| `max_size` | `any` | `100` | The biggest size in percent (a number). |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.resizable_handle>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `with_handle` | `boolean` | `false` | Shows a grip (a Lucide `grip-vertical`) on the handle. |
| `label` | `string` | `nil` | The accessible name. Defaults to "Resize" in the page's language. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## API Reference (Go)

### `ui.ResizablePanelGroup`

`ResizablePanelGroup(p ResizablePanelGroupProps)`

ResizablePanelGroup lays its panels and handles in a row or column.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | ID is required by the hook. |
| `Orientation` | `string` | horizontal (default) or vertical. |
| `Step` | `int` | Step is the percentage moved per arrow key press (default 10 when 0). |
| `OnResize` | `moja.JS` | OnResize is sent once when a drag or key step ends, with id and value (map of panel id to percent). |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ResizablePanel`

`ResizablePanel(p ResizablePanelProps)`

ResizablePanel is one resizable panel inside a ResizablePanelGroup.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | ID is required so the handle before the next panel can reference it with aria-controls. |
| `DefaultSize` | `*float64` | DefaultSize is the starting size in percent. Nil splits remaining space equally. |
| `MinSize` | `*float64` | MinSize is the smallest size in percent (default 0). |
| `MaxSize` | `*float64` | MaxSize is the largest size in percent (default 100). |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ResizableHandle`

`ResizableHandle(p ResizableHandleProps)`

ResizableHandle is the focusable separator between two panels.

| Field | Type | Description |
| --- | --- | --- |
| `WithHandle` | `bool` | WithHandle draws a visible grip icon on the separator. |
| `Label` | `string` | Label is aria-label; defaults to translated "Resize". |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: Window Splitter

| Key | Action |
| --- | --- |
| `ArrowRight` | In a horizontal group, makes the panel before the handle bigger (smaller in `dir="rtl"`) |
| `ArrowLeft` | In a horizontal group, makes it smaller (bigger in `dir="rtl"`) |
| `ArrowDown` | In a vertical group, makes the panel above the handle bigger |
| `ArrowUp` | In a vertical group, makes it smaller |
| `Home` | Makes the panel before the handle as small as its limits allow |
| `End` | Makes it as big as its limits allow |
