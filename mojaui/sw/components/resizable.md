# Resizable

Paneli ambazo mtu hubadilisha ukubwa wake kwa kuburuta au kwa vitufe vya mshale, kando kwa kando au juu ya nyingine.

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

## Usakinishaji

```bash
mix moja_ui.add resizable
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

Lipe kundi na kila paneli `id`. Ukubwa ni asilimia.

```heex
<.resizable_panel_group id="split" class="h-64 rounded-lg border">
  <.resizable_panel id="split-list" default_size={30}>Orodha</.resizable_panel>
  <.resizable_handle with_handle />
  <.resizable_panel id="split-detail" default_size={70}>Maelezo</.resizable_panel>
</.resizable_panel_group>
```

## Muundo

```text
resizable_panel_group
├── resizable_panel
├── resizable_handle
└── resizable_panel
```

## Mifano

### Mlalo

Paneli mbili bega kwa bega ambazo mtu anaweza kuburuta.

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

### Wima

Paneli zilizopangwa juu na chini zenye mstari wa kuburuta.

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

### Ndani ya nyingine

Kundi ndani ya paneli linatengeneza maeneo matatu.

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

### Ukubwa wa paneli kwa seva

Seva inaweka na kupokea ukubwa.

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

### Kulia kwenda kushoto

Kuburuta na vitufe vya mishale vinafuata mwelekeo wa kusoma.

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

## Kuhusu

Maandishi ya HTML pamoja na kiunganishi cha ndani ya faili (`phx-hook=".Resizable"`), bila UI SDK. Kikundi huweka paneli zake kwa flexbox; kishikio kati ya paneli mbili ni kitenganishi chenye kitovu kinachosogea kwa vitufe vya mshale au kuburuta, na kiunganishi hushika ukubwa wa paneli, kwa asilimia ya kikundi.

```heex
<.resizable_panel_group id="layout" class="min-h-[200px] max-w-md rounded-lg border">
  <.resizable_panel id="layout-a" default_size={25} min_size={15}>Moja</.resizable_panel>
  <.resizable_handle with_handle />
  <.resizable_panel id="layout-b" default_size={75}>Mbili</.resizable_panel>
</.resizable_panel_group>
```

`orientation="vertical"` huweka paneli juu ya nyingine; mpe kikundi urefu. Paneli huchukua `default_size`, `min_size` na `max_size` kama asilimia za kikundi (mpe kila paneli `default_size`, na ziwe jumla ya 100). Paneli zinahitaji `id`, kwa sababu kishikio hutaja paneli kinayodhibiti kwa `aria-controls`. Paneli zinaweza kuwekwa ndani ya nyingine: kikundi wima kinaweza kukaa ndani ya paneli ya kikundi cha mlalo.

Kishikio ni kitenganishi cha mtindo wa "Window Splitter" wa WAI-ARIA. Kinadhibiti paneli iliyo kabla yake: `aria-valuenow` ni ukubwa wa paneli hiyo kwa asilimia, na `aria-valuemin` na `aria-valuemax` ni mipaka ambayo paneli jirani inaiacha. Kiunganishi huweka hivi vitatu na `aria-controls` kwenye kivinjari na huviweka tena baada ya kila sasisho, kwa hiyo sasisho la seva halirudishi ukubwa alioweka mtu. `dir="rtl"` hufanya kazi: paneli ya kwanza iko kulia, na vitufe vya mshale vinabadilishana.

## Marejeo ya API

### `<.resizable_panel_group>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | Inahitajika: kiunganishi hupata paneli na vishikio vyake kwa kitambulisho hiki. |
| `orientation` | `"horizontal" \| "vertical"` | `"horizontal"` | `horizontal` (kawaida) au `vertical`. `vertical` huweka paneli juu ya nyingine; mpe kikundi urefu. |
| `step` | `integer` | `10` | Asilimia ngapi kishikio kinasogea kwa kubonyeza kitufe cha mshale mara moja (kawaida 10). |
| `on_resize` | `any` | `nil` | An event name or a `%JS{}`, sent when a drag or key step ends: `%{"id" => id, "value" => sizes}`. |
| `target` | `any` | `nil` | `phx-target` for `on_resize`. |
| `class` | `any` | `nil` | Madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | Sifa nyingine zinazowekwa kwenye mzizi: `dir`, `data-*`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | Paneli na vishikio. |

### `<.resizable_panel>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | Inahitajika: kishikio kilicho kabla ya paneli inayofuata kinaitaja. |
| `default_size` | `any` | `nil` | Ukubwa mwanzoni, kwa asilimia. Mpe kila paneli; ziwe jumla ya 100. |
| `min_size` | `any` | `0` | Ukubwa mdogo kabisa, kwa asilimia (nambari). |
| `max_size` | `any` | `100` | Ukubwa mkubwa kabisa, kwa asilimia (nambari). |
| `class` | `any` | `nil` | Madarasa ya ziada. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | Maudhui ya paneli. |

### `<.resizable_handle>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `with_handle` | `boolean` | `false` | Huonyesha kishikio (Lucide `grip-vertical`) kwenye kitenganishi. |
| `label` | `string` | `nil` | Jina la kishikio. Kawaida ni "Badilisha ukubwa" kwa lugha ya ukurasa. |
| `class` | `any` | `nil` | Madarasa ya ziada. |
| `rest` | `global` | `—` | Sifa nyingine. |

## Marejeo ya API (Go)

### `ui.ResizablePanelGroup`

`ResizablePanelGroup(p ResizablePanelGroupProps)`

ResizablePanelGroup lays its panels and handles in a row or column.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Inahitajika: kiunganishi hupata paneli na vishikio vyake kwa kitambulisho hiki. |
| `Orientation` | `string` | `horizontal` (kawaida) au `vertical`. `vertical` huweka paneli juu ya nyingine; mpe kikundi urefu. |
| `Step` | `int` | Asilimia ngapi kishikio kinasogea kwa kubonyeza kitufe cha mshale mara moja (kawaida 10). |
| `OnResize` | `moja.JS` | OnResize is sent once when a drag or key step ends, with id and value (map of panel id to percent). |
| `Class` | `string` | Madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ResizablePanel`

`ResizablePanel(p ResizablePanelProps)`

ResizablePanel is one resizable panel inside a ResizablePanelGroup.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Inahitajika: kishikio kilicho kabla ya paneli inayofuata kinaitaja. |
| `DefaultSize` | `*float64` | Ukubwa mwanzoni, kwa asilimia. Mpe kila paneli; ziwe jumla ya 100. |
| `MinSize` | `*float64` | Ukubwa mdogo kabisa, kwa asilimia (nambari). |
| `MaxSize` | `*float64` | Ukubwa mkubwa kabisa, kwa asilimia (nambari). |
| `Class` | `string` | Madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ResizableHandle`

`ResizableHandle(p ResizableHandleProps)`

ResizableHandle is the focusable separator between two panels.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `WithHandle` | `bool` | Huonyesha kishikio (Lucide `grip-vertical`) kwenye kitenganishi. |
| `Label` | `string` | Jina la kishikio. Kawaida ni "Badilisha ukubwa" kwa lugha ya ukurasa. |
| `Class` | `string` | Madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: Window Splitter

| Kitufe | Kitendo |
| --- | --- |
| `ArrowRight` | Kwenye kikundi cha mlalo, hukuza paneli iliyo kabla ya kishikio (hupunguza kwa `dir="rtl"`) |
| `ArrowLeft` | Kwenye kikundi cha mlalo, hupunguza paneli hiyo (hukuza kwa `dir="rtl"`) |
| `ArrowDown` | Kwenye kikundi wima, hukuza paneli iliyo juu ya kishikio |
| `ArrowUp` | Kwenye kikundi wima, hupunguza paneli hiyo |
| `Home` | Hupunguza paneli iliyo kabla ya kishikio hadi mpaka wake wa chini |
| `End` | Hukuza paneli hiyo hadi mpaka wake wa juu |
