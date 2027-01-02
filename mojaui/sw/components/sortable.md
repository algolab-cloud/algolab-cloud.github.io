# Sortable

Safu, vigae au vitu vilivyopangwa ndani ya vingine ambavyo mtu anavipanga upya, kwa kipanya, kidole au kibodi.

```elixir
defmodule MyAppWeb.SortableBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Sortable

  @impl true
  def update(assigns, socket),
    do: {:ok, socket |> assign(assigns) |> assign_new(:steps, &steps/0)}

  @impl true
  def handle_event("reorder", params, socket),
    do: {:noreply, update(socket, :steps, &reorder(&1, params))}

  defp steps do
    [
      %{
        id: "welcome",
        name: "Welcome message",
        note: "Sent at once"
      },
      %{
        id: "papers",
        name: "Ask for the papers",
        note: "After one day"
      },
      %{
        id: "call",
        name: "Call the customer",
        note: "After three days"
      },
      %{
        id: "contract",
        name: "Send the contract",
        note: "When the papers are in"
      }
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="mx-auto w-full max-w-md">
      <.sortable
        id="steps"
        label="Steps"
        on_change="reorder"
        target={@myself}
      >
        <:item :for={step <- @steps} value={step.id} label={step.name}>
          <p class="truncate font-medium">{step.name}</p>
          <p class="truncate text-xs text-muted-foreground">{step.note}</p>
        </:item>
      </.sortable>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSortableBasic() Example { return &sortableBasic{} }

type sortableBasic struct{ steps []sortableStep }

func (s *sortableBasic) init(ctx context.Context) {
	if s.steps != nil {
		return
	}
	s.steps = []sortableStep{
		{id: "welcome", name: "Welcome message", note: "Sent at once"},
		{id: "papers", name: "Ask for the papers", note: "After one day"},
		{id: "call", name: "Call the customer", note: "After three days"},
		{id: "contract", name: "Send the contract", note: "When the papers are in"},
	}
}

func (s *sortableBasic) handle(e *Event) {
	s.init(e.ctx)
	if e.Name == "reorder" {
		s.steps = ui.SortableReorder(s.steps, e.all("value"), func(st sortableStep) string { return st.id })
	}
}

templ (s *sortableBasic) view() {
	{{
		s.init(ctx)
		items := make([]ui.SortableItem, len(s.steps))
		for i, step := range s.steps {
			items[i] = ui.SortableItem{Value: step.id, Label: step.name, Content: sortableStepContent(step.name, step.note)}
		}
	}}
	<div id="example" class="mx-auto w-full max-w-md">
		@ui.Sortable(ui.SortableProps{
			ID:       "steps",
			Label:    "Steps",
			OnChange: moja.Post("reorder"),
			Items:    items,
		})
	</div>
}

type sortableStep struct {
	id, name, note string
	depth          int
}

templ sortableStepContent(name, note string) {
	<p class="truncate font-medium">{ name }</p>
	<p class="truncate text-xs text-muted-foreground">{ note }</p>
}
```

## Usakinishaji

```bash
mix moja_ui.add sortable
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

Kipe kila kitu `value` na `label`, jina linalosomwa kwa sauti.

```heex
<.sortable id="steps" label="Hatua" on_change="reorder">
  <:item :for={step <- @steps} value={step.id} label={step.name}>{step.name}</:item>
</.sortable>
```

## Jibu tukio

Ukiachia, `on_change` inatumwa mara moja. Bila jibu kitu kinateleza kurudi, kwa hiyo andika mpangilio mpya:

```elixir
def handle_event("reorder", params, socket),
  do: {:noreply, update(socket, :steps, &MojaUI.Components.Sortable.reorder(&1, params))}
```

`reorder/3` inatafuta thamani kwenye `:id`; toa ufunguo mwingine kama hoja ya tatu.

## Muundo

```text
sortable
├── :item (moja kwa kila kitu)
│   └── sortable_handle, kwa handle="custom" tu
└── :empty
```

```heex
<.sortable id="songs" label="Nyimbo" handle="custom" on_change="reorder">
  <:item :for={song <- @songs} value={song.id} label={song.name}>
    <.sortable_handle for="songs" label={song.name} />
    {song.name}
  </:item>
</.sortable>
```

## Kataa badiliko

Acha orodha ilivyokuwa, na kitu kinarudi. Eleza sababu kando ya orodha au kwa taarifa. Mpangilio unatoka kwenye kivinjari, kwa hiyo hakikisha hapo kwamba mtu huyo anaruhusiwa kuubadilisha.

## Mifano

### Vigae

Vigae vinavyoshuka mstari; kipana kinachukua nafasi ya viwili.

```elixir
defmodule MyAppWeb.SortableGrid do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Sortable

  @impl true
  def update(assigns, socket),
    do: {:ok, socket |> assign(assigns) |> assign_new(:tiles, &tiles/0)}

  @impl true
  def handle_event("reorder", params, socket),
    do: {:noreply, update(socket, :tiles, &reorder(&1, params))}

  defp tiles do
    [
      %{id: "sales", icon: "chart-column", name: "Sales", wide: true},
      %{id: "orders", icon: "shopping-cart", name: "Orders", wide: false},
      %{id: "people", icon: "users", name: "People", wide: false},
      %{id: "files", icon: "folder", name: "Files", wide: false},
      %{id: "messages", icon: "mail", name: "Messages", wide: false},
      %{id: "stock", icon: "package", name: "Stock", wide: true}
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="mx-auto w-full max-w-xl">
      <.sortable
        id="tiles"
        label="Tiles"
        layout="grid"
        handle="item"
        indicator="gap"
        list_class="grid-cols-2 gap-3 sm:grid-cols-4"
        on_change="reorder"
        target={@myself}
      >
        <:item
          :for={tile <- @tiles}
          value={tile.id}
          label={tile.name}
          class={["min-h-24 items-start", tile.wide && "col-span-2"]}
        >
          <.icon name={tile.icon} class="mb-3 text-muted-foreground" />
          <p class="truncate font-medium">{tile.name}</p>
        </:item>
      </.sortable>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSortableGrid() Example { return &sortableGrid{} }

type sortableGrid struct{ tiles []sortableTile }

func (s *sortableGrid) init(ctx context.Context) {
	if s.tiles != nil {
		return
	}
	s.tiles = []sortableTile{
		{id: "sales", icon: "chart-column", name: "Sales", wide: true},
		{id: "orders", icon: "shopping-cart", name: "Orders"},
		{id: "people", icon: "users", name: "People"},
		{id: "files", icon: "folder", name: "Files"},
		{id: "messages", icon: "mail", name: "Messages"},
		{id: "stock", icon: "package", name: "Stock", wide: true},
	}
}

func (s *sortableGrid) handle(e *Event) {
	s.init(e.ctx)
	if e.Name == "reorder" {
		s.tiles = ui.SortableReorder(s.tiles, e.all("value"), func(t sortableTile) string { return t.id })
	}
}

templ (s *sortableGrid) view() {
	{{
		s.init(ctx)
		items := make([]ui.SortableItem, len(s.tiles))
		for i, tile := range s.tiles {
			cls := "min-h-24 items-start"
			if tile.wide {
				cls += " col-span-2"
			}
			items[i] = ui.SortableItem{
				Value:   tile.id,
				Label:   tile.name,
				Class:   cls,
				Content: sortableTileContent(tile.icon, tile.name),
			}
		}
	}}
	<div id="example" class="mx-auto w-full max-w-xl">
		@ui.Sortable(ui.SortableProps{
			ID:        "tiles",
			Label:     "Tiles",
			Layout:    "grid",
			Handle:    "item",
			Indicator: "gap",
			ListClass: "grid-cols-2 gap-3 sm:grid-cols-4",
			OnChange:  moja.Post("reorder"),
			Items:     items,
		})
	</div>
}

type sortableTile struct {
	id, icon, name string
	wide           bool
}

templ sortableTileContent(icon, name string) {
	@ui.Icon(ui.IconProps{Name: icon, Class: "mb-3 text-muted-foreground"})
	<p class="truncate font-medium">{ name }</p>
}
```

### Vitu ndani ya vingine

Ukurasa unaenda na kurasa zilizo chini yake. Buruta kando, au tumia mishale ya kushoto na kulia, kubadilisha kina chake.

```elixir
defmodule MyAppWeb.SortableNested do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Sortable

  @impl true
  def update(assigns, socket),
    do: {:ok, socket |> assign(assigns) |> assign_new(:pages, &pages/0)}

  @impl true
  def handle_event("reorder", params, socket),
    do: {:noreply, update(socket, :pages, &reorder(&1, params))}

  defp pages do
    [
      %{id: "home", depth: 0, name: "Home"},
      %{id: "products", depth: 0, name: "Products"},
      %{id: "solar", depth: 1, name: "Solar panels"},
      %{id: "batteries", depth: 1, name: "Batteries"},
      %{id: "help", depth: 0, name: "Help"},
      %{id: "contact", depth: 1, name: "Contact"}
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="mx-auto w-full max-w-md">
      <.sortable
        id="pages"
        label="Pages"
        size="sm"
        max_depth={2}
        on_change="reorder"
        target={@myself}
      >
        <:item :for={page <- @pages} value={page.id} label={page.name} depth={page.depth}>
          <span class="flex items-center gap-2">
            <.icon name="file-text" class="text-muted-foreground" />
            <span class="truncate">{page.name}</span>
          </span>
        </:item>
      </.sortable>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSortableNested() Example { return &sortableNested{} }

type sortableNested struct{ pages []sortablePage }

func (s *sortableNested) init(ctx context.Context) {
	if s.pages != nil {
		return
	}
	s.pages = []sortablePage{
		{id: "home", depth: 0, name: "Home"},
		{id: "products", depth: 0, name: "Products"},
		{id: "solar", depth: 1, name: "Solar panels"},
		{id: "batteries", depth: 1, name: "Batteries"},
		{id: "help", depth: 0, name: "Help"},
		{id: "contact", depth: 1, name: "Contact"},
	}
}

func (s *sortableNested) handle(e *Event) {
	s.init(e.ctx)
	if e.Name == "reorder" {
		s.pages = ui.SortableReorderNested(
			s.pages,
			e.all("value"),
			e.get("item"),
			e.int("depth"),
			func(p sortablePage) string { return p.id },
			func(p sortablePage) int { return p.depth },
			func(p sortablePage, d int) sortablePage { p.depth = d; return p },
		)
	}
}

templ (s *sortableNested) view() {
	{{
		s.init(ctx)
		items := make([]ui.SortableItem, len(s.pages))
		for i, page := range s.pages {
			items[i] = ui.SortableItem{
				Value:   page.id,
				Label:   page.name,
				Depth:   new(page.depth),
				Content: sortablePageContent(page.name),
			}
		}
	}}
	<div id="example" class="mx-auto w-full max-w-md">
		@ui.Sortable(ui.SortableProps{
			ID:       "pages",
			Label:    "Pages",
			Size:     "sm",
			MaxDepth: 2,
			OnChange: moja.Post("reorder"),
			Items:    items,
		})
	</div>
}

type sortablePage struct {
	id, name string
	depth    int
}

templ sortablePageContent(name string) {
	<span class="flex items-center gap-2">
		@ui.Icon(ui.IconProps{Name: "file-text", Class: "text-muted-foreground"})
		<span class="truncate">{ name }</span>
	</span>
}
```

### Mionekano

Kisanduku kimoja chenye mistari, kishikio mwishoni na mstari unaoonyesha mahali papya; na safu ya kawaida.

```elixir
defmodule MyAppWeb.SortableLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Sortable

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:columns, fn ->
       [
         %{id: "name", name: "Name"},
         %{id: "phone", name: "Phone"},
         %{id: "town", name: "Town"},
         %{id: "balance", name: "Balance"}
       ]
     end)}
  end

  @impl true
  def handle_event("reorder", params, socket),
    do: {:noreply, update(socket, :columns, &reorder(&1, params))}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="mx-auto grid w-full max-w-md gap-6">
      <.sortable
        id="lines"
        label="Columns"
        variant="lines"
        handle="end"
        indicator="line"
        on_change="reorder"
        target={@myself}
      >
        <:item :for={column <- @columns} value={column.id} label={column.name}>
          {column.name}
        </:item>
      </.sortable>
      <.sortable
        id="row"
        label="Columns, side by side"
        layout="row"
        size="sm"
        on_change="reorder"
        target={@myself}
      >
        <:item :for={column <- @columns} value={column.id} label={column.name}>
          {column.name}
        </:item>
      </.sortable>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSortableLooks() Example { return &sortableLooks{} }

type sortableLooks struct{ columns []sortableColumn }

func (s *sortableLooks) init(ctx context.Context) {
	if s.columns != nil {
		return
	}
	s.columns = []sortableColumn{
		{id: "name", name: "Name"},
		{id: "phone", name: "Phone"},
		{id: "town", name: "Town"},
		{id: "balance", name: "Balance"},
	}
}

func (s *sortableLooks) handle(e *Event) {
	s.init(e.ctx)
	if e.Name == "reorder" {
		s.columns = ui.SortableReorder(s.columns, e.all("value"), func(c sortableColumn) string { return c.id })
	}
}

templ (s *sortableLooks) view() {
	{{
		s.init(ctx)
		items := make([]ui.SortableItem, len(s.columns))
		for i, col := range s.columns {
			items[i] = ui.SortableItem{Value: col.id, Label: col.name, Content: sortableTextContent(col.name)}
		}
	}}
	<div id="example" class="mx-auto grid w-full max-w-md gap-6">
		@ui.Sortable(ui.SortableProps{
			ID:        "lines",
			Label:     "Columns",
			Variant:   "lines",
			Handle:    "end",
			Indicator: "line",
			OnChange:  moja.Post("reorder"),
			Items:     items,
		})
		@ui.Sortable(ui.SortableProps{
			ID:       "row",
			Label:    "Columns, side by side",
			Layout:   "row",
			Size:     "sm",
			OnChange: moja.Post("reorder"),
			Items:    items,
		})
	</div>
}

type sortableColumn struct{ id, name string }

templ sortableTextContent(text string) {
	{ text }
}
```

### Shika popote

Safu nzima ni kishikio, na kitufe chake bado kinafanya kazi. Ya kwanza inabaki palepale.

```elixir
defmodule MyAppWeb.SortableWholeItem do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Sortable

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:songs, fn ->
       [
         %{id: 1, name: "Opening words", fixed: true},
         %{id: 2, name: "Morning song", fixed: false},
         %{id: 3, name: "News in brief", fixed: false},
         %{id: 4, name: "Listeners call in", fixed: false}
       ]
     end)}
  end

  @impl true
  def handle_event("reorder", params, socket),
    do: {:noreply, update(socket, :songs, &reorder(&1, params))}

  def handle_event("remove", %{"id" => id}, socket),
    do:
      {:noreply, update(socket, :songs, fn songs -> Enum.reject(songs, &("#{&1.id}" == id)) end)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="mx-auto w-full max-w-md">
      <.sortable
        id="songs"
        label="Programme"
        handle="item"
        on_change="reorder"
        target={@myself}
      >
        <:item :for={song <- @songs} value={song.id} label={song.name} disabled={song.fixed}>
          <span class="flex items-center gap-2">
            <span class="flex-1 truncate">{song.name}</span>
            <.icon :if={song.fixed} name="lock" class="text-muted-foreground" />
            <.button
              :if={!song.fixed}
              variant="ghost"
              size="icon-sm"
              phx-click="remove"
              phx-value-id={song.id}
              phx-target={@myself}
              label={gettext("Remove %{name}", name: song.name)}
            >
              <.icon name="x" />
            </.button>
          </span>
        </:item>
        <:empty>Nothing planned.</:empty>
      </.sortable>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"fmt"
	"slices"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSortableWholeItem() Example { return &sortableWholeItem{} }

type sortableWholeItem struct{ songs []sortableSong }

func (s *sortableWholeItem) init(ctx context.Context) {
	if s.songs != nil {
		return
	}
	s.songs = []sortableSong{
		{id: 1, name: "Opening words", fixed: true},
		{id: 2, name: "Morning song"},
		{id: 3, name: "News in brief"},
		{id: 4, name: "Listeners call in"},
	}
}

func (s *sortableWholeItem) handle(e *Event) {
	s.init(e.ctx)
	switch e.Name {
	case "reorder":
		s.songs = ui.SortableReorder(s.songs, e.all("value"), func(sg sortableSong) string { return strconv.Itoa(sg.id) })
	case "remove":
		id := e.get("id")
		s.songs = slices.DeleteFunc(s.songs, func(sg sortableSong) bool { return strconv.Itoa(sg.id) == id })
	}
}

templ (s *sortableWholeItem) view() {
	{{
		s.init(ctx)
		items := make([]ui.SortableItem, len(s.songs))
		for i, song := range s.songs {
			items[i] = ui.SortableItem{
				Value:    strconv.Itoa(song.id),
				Label:    song.name,
				Disabled: song.fixed,
				Content:  sortableSongContent(song),
			}
		}
	}}
	<div id="example" class="mx-auto w-full max-w-md">
		@ui.Sortable(ui.SortableProps{
			ID:       "songs",
			Label:    "Programme",
			Handle:   "item",
			OnChange: moja.Post("reorder"),
			Items:    items,
			Empty:    sortableEmpty("Nothing planned."),
		})
	</div>
}

type sortableSong struct {
	id    int
	name  string
	fixed bool
}

templ sortableSongContent(song sortableSong) {
	<span class="flex items-center gap-2">
		<span class="flex-1 truncate">{ song.name }</span>
		if song.fixed {
			@ui.Icon(ui.IconProps{Name: "lock", Class: "text-muted-foreground"})
		} else {
			@ui.Button(ui.ButtonProps{
				Variant: "ghost",
				Size:    "icon-sm",
				Label:   fmt.Sprintf("Remove %v", song.name),
				Attrs:   moja.Attrs(moja.OnClick(moja.Post("remove")), templ.Attributes{"phx-value-id": strconv.Itoa(song.id)}),
			}) {
				@ui.Icon(ui.IconProps{Name: "x"})
			}
		}
	</span>
}

templ sortableEmpty(text string) {
	{ text }
}
```

### Badiliko ambalo seva inakataa

Malipo lazima yatangulie usafirishaji. Mpangilio mwingine unarudi ulivyokuwa.

```elixir
defmodule MyAppWeb.SortableRefused do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Sortable

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:refused, fn -> false end)
     |> assign_new(:steps, fn ->
       [
         %{id: "order", name: "Order placed"},
         %{id: "payment", name: "Payment"},
         %{id: "delivery", name: "Delivery"}
       ]
     end)}
  end

  @impl true
  def handle_event("reorder", params, socket) do
    steps = reorder(socket.assigns.steps, params)
    place = &Enum.find_index(steps, fn step -> step.id == &1 end)

    if place.("payment") < place.("delivery"),
      do: {:noreply, assign(socket, steps: steps, refused: false)},
      else: {:noreply, assign(socket, refused: true)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="mx-auto grid w-full max-w-md gap-3">
      <.sortable
        id="rules"
        label="Steps"
        on_change="reorder"
        target={@myself}
      >
        <:item :for={step <- @steps} value={step.id} label={step.name}>{step.name}</:item>
      </.sortable>
      <p role="status" class="min-h-5 text-sm text-destructive">
        {if @refused, do: "Payment comes before delivery."}
      </p>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"slices"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSortableRefused() Example { return &sortableRefused{} }

type sortableRefused struct {
	steps   []sortableColumn
	refused bool
}

func (s *sortableRefused) init(ctx context.Context) {
	if s.steps != nil {
		return
	}
	s.steps = []sortableColumn{
		{id: "order", name: "Order placed"},
		{id: "payment", name: "Payment"},
		{id: "delivery", name: "Delivery"},
	}
}

func (s *sortableRefused) handle(e *Event) {
	s.init(e.ctx)
	if e.Name == "reorder" {
		next := ui.SortableReorder(s.steps, e.all("value"), func(c sortableColumn) string { return c.id })
		pay := slices.IndexFunc(next, func(c sortableColumn) bool { return c.id == "payment" })
		del := slices.IndexFunc(next, func(c sortableColumn) bool { return c.id == "delivery" })
		if pay < del {
			s.steps = next
			s.refused = false
		} else {
			s.refused = true
		}
	}
}

templ (s *sortableRefused) view() {
	{{
		s.init(ctx)
		items := make([]ui.SortableItem, len(s.steps))
		for i, step := range s.steps {
			items[i] = ui.SortableItem{Value: step.id, Label: step.name, Content: sortableTextContent(step.name)}
		}
	}}
	<div id="example" class="mx-auto grid w-full max-w-md gap-3">
		@ui.Sortable(ui.SortableProps{
			ID:       "rules",
			Label:    "Steps",
			OnChange: moja.Post("reorder"),
			Items:    items,
		})
		<p role="status" class="min-h-5 text-sm text-destructive">
			if s.refused {
				Payment comes before delivery.
			}
		</p>
	</div>
}

type sortableColumn struct{ id, name string }

templ sortableTextContent(text string) {
	{ text }
}
```

### Mabadiliko ukiwa umeshika

Seva inabadilisha orodha kila sekunde. Unachoshika kinabaki mkononi mwako.

```elixir
defmodule MyAppWeb.SortableLive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Sortable

  @impl true
  def mount(socket), do: {:ok, assign(socket, :tick, 0)}

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:tick, fn -> 0 end)
     |> assign_new(:queue, fn ->
       for n <- 1..5, do: %{id: n, name: gettext("Ticket %{number}", number: n)}
     end)}
  end

  @impl true
  def handle_event("reorder", params, socket),
    do: {:noreply, update(socket, :queue, &reorder(&1, params))}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="mx-auto w-full max-w-md">
      <.sortable
        id="queue"
        label="Queue"
        on_change="reorder"
        target={@myself}
      >
        <:item :for={ticket <- @queue} value={ticket.id} label={ticket.name}>
          <span class="flex justify-between gap-2">
            {ticket.name}
            <span class="text-muted-foreground tabular-nums">
              {gettext("%{count} s", count: @tick + ticket.id)}
            </span>
          </span>
        </:item>
      </.sortable>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"fmt"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSortableLive() Example { return &sortableLive{} }

type sortableLive struct {
	queue []sortableTicket
	count int
}

func (s *sortableLive) tick(n int) { s.count = n }

func (s *sortableLive) init(ctx context.Context) {
	if s.queue != nil {
		return
	}
	s.queue = make([]sortableTicket, 5)
	for i := range 5 {
		n := i + 1
		s.queue[i] = sortableTicket{id: n, name: fmt.Sprintf("Ticket %v", n)}
	}
}

func (s *sortableLive) handle(e *Event) {
	s.init(e.ctx)
	if e.Name == "reorder" {
		s.queue = ui.SortableReorder(s.queue, e.all("value"), func(t sortableTicket) string { return strconv.Itoa(t.id) })
	}
}

templ (s *sortableLive) view() {
	{{
		s.init(ctx)
		items := make([]ui.SortableItem, len(s.queue))
		for i, ticket := range s.queue {
			items[i] = ui.SortableItem{
				Value:   strconv.Itoa(ticket.id),
				Label:   ticket.name,
				Content: sortableTicketContent(ticket.name, s.count+ticket.id),
			}
		}
	}}
	<div id="example" class="mx-auto w-full max-w-md">
		@ui.Sortable(ui.SortableProps{
			ID:       "queue",
			Label:    "Queue",
			OnChange: moja.Post("reorder"),
			Items:    items,
		})
	</div>
}

type sortableTicket struct {
	id   int
	name string
}

templ sortableTicketContent(name string, seconds int) {
	<span class="flex justify-between gap-2">
		{ name }
		<span class="text-muted-foreground tabular-nums">
			{ fmt.Sprintf("%v s", seconds) }
		</span>
	</span>
}
```

### Kulia kwenda kushoto

Vishikio, kina na vitufe vya mishale vinageuka.

```elixir
defmodule MyAppWeb.SortableRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Sortable

  @impl true
  def update(assigns, socket),
    do: {:ok, socket |> assign(assigns) |> assign_new(:steps, &steps/0)}

  @impl true
  def handle_event("reorder", params, socket),
    do: {:noreply, update(socket, :steps, &reorder(&1, params))}

  defp steps do
    [
      %{
        depth: 0,
        id: "welcome",
        name: "Welcome message",
        note: "Sent at once"
      },
      %{
        depth: 0,
        id: "papers",
        name: "Ask for the papers",
        note: "After one day"
      },
      %{
        depth: 0,
        id: "call",
        name: "Call the customer",
        note: "After three days"
      },
      %{
        depth: 0,
        id: "contract",
        name: "Send the contract",
        note: "When the papers are in"
      }
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="mx-auto w-full max-w-md">
      <.sortable
        id="steps-rtl"
        label="Steps"
        max_depth={1}
        on_change="reorder"
        target={@myself}
      >
        <:item :for={step <- @steps} value={step.id} label={step.name} depth={step.depth}>
          <p class="truncate font-medium">{step.name}</p>
          <p class="truncate text-xs text-muted-foreground">{step.note}</p>
        </:item>
      </.sortable>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSortableRtl() Example { return &sortableRtl{} }

type sortableRtl struct{ steps []sortableStep }

func (s *sortableRtl) init(ctx context.Context) {
	if s.steps != nil {
		return
	}
	s.steps = []sortableStep{
		{depth: 0, id: "welcome", name: "Welcome message", note: "Sent at once"},
		{depth: 0, id: "papers", name: "Ask for the papers", note: "After one day"},
		{depth: 0, id: "call", name: "Call the customer", note: "After three days"},
		{depth: 0, id: "contract", name: "Send the contract", note: "When the papers are in"},
	}
}

func (s *sortableRtl) handle(e *Event) {
	s.init(e.ctx)
	if e.Name == "reorder" {
		s.steps = ui.SortableReorderNested(
			s.steps,
			e.all("value"),
			e.get("item"),
			e.int("depth"),
			func(st sortableStep) string { return st.id },
			func(st sortableStep) int { return st.depth },
			func(st sortableStep, d int) sortableStep { st.depth = d; return st },
		)
	}
}

templ (s *sortableRtl) view() {
	{{
		s.init(ctx)
		items := make([]ui.SortableItem, len(s.steps))
		for i, step := range s.steps {
			items[i] = ui.SortableItem{
				Value:   step.id,
				Label:   step.name,
				Depth:   new(step.depth),
				Content: sortableStepContent(step.name, step.note),
			}
		}
	}}
	<div id="example" dir="rtl" class="mx-auto w-full max-w-md">
		@ui.Sortable(ui.SortableProps{
			ID:       "steps-rtl",
			Label:    "Steps",
			MaxDepth: 1,
			OnChange: moja.Post("reorder"),
			Items:    items,
		})
	</div>
}

type sortableStep struct {
	id, name, note string
	depth          int
}

templ sortableStepContent(name, note string) {
	<p class="truncate font-medium">{ name }</p>
	<p class="truncate text-xs text-muted-foreground">{ note }</p>
}
```

## Kuhusu

```heex
<.sortable id="steps" label="Hatua" on_change="reorder">
  <:item :for={step <- @steps} value={step.id} label={step.name}>{step.name}</:item>
</.sortable>
```

Seva inamiliki mpangilio. Ukiachia, `on_change` inatumwa mara moja, na orodha inabaki kama ulivyoiacha mpaka seva ijibu. Jibu likiwa na mpangilio mwingine, au ule wa zamani, vitu vinateleza kwenda huko. Kwa hiyo unakataa badiliko kwa kutofanya chochote.

```elixir
def handle_event("reorder", params, socket),
  do: {:noreply, update(socket, :steps, &MojaUI.Components.Sortable.reorder(&1, params))}
```

`params` ina `id`, `value` (thamani zote kwa mpangilio mpya), `item` (kilichohamishwa) na `index` (nafasi yake mpya, kuanzia 0). Zinatoka kwenye kivinjari: `reorder/3` inapanga vitu vyako mwenyewe tu, lakini hakikisha mtu huyo anaruhusiwa.

`layout="list"` ni kimoja chini ya kingine, `row` ni kando kwa kando na `grid` ni vigae vinavyoshuka mstari. Weka idadi ya safu wima za `grid` kwa `list_class`, kama `list_class="grid-cols-3"`.

`handle="start"` na `end` zinachora kishikio kwenye kila kitu. Kwa `handle="item"` kitu kizima ndicho kishikio; kwenye skrini ya kugusa baada ya kubonyeza kwa muda mfupi, ili ukurasa uendelee kusogea. Kwa `handle="custom"` weka `sortable_handle` unapotaka.

`indicator="placeholder"` inahamisha nakala iliyofifia, `gap` inaonyesha kisanduku kitupu, na `line` haihamishi kitu mpaka uachie, inachora mstari tu.

Kwa vitu ndani ya vingine, toa orodha moja bapa, kila kimoja na `depth` yake (0 ni juu kabisa), na weka `max_depth`. Kitu kinaenda na vilivyo chini yake. Tukio lina pia `depth` na `parent`, na `reorder/3` inaandika kina kipya.

Badiliko la seva katikati ya uhamisho haliukatishi. Kitu chenyewe kikiondolewa, uhamisho unaisha. Vitu vya stream ya LiveView haviwezi kutolewa hapa.

## Marejeo ya API

### `<.sortable>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya vitu vinatokana nacho. |
| `label` | `string` | `nil` | jina la orodha kwa kisoma skrini. Linahitajika bila `aria-labelledby`. |
| `on_change` | `any` | `nil` | jina la tukio au `%JS{}`; inapokea `id`, `value`, `item` na `index`. |
| `target` | `any` | `nil` | `phx-target` ya `on_change`. |
| `layout` | `"list" \| "row" \| "grid"` | `"list"` | `list`, `row` au `grid`. |
| `handle` | `"start" \| "end" \| "item" \| "custom"` | `"start"` | kishikio mwanzoni (`start`), mwishoni (`end`), kitu kizima (`item`) au chako (`custom`). |
| `indicator` | `"placeholder" \| "gap" \| "line"` | `"placeholder"` | kinachoonyesha mahali papya: `placeholder`, `gap` au `line`. |
| `variant` | `"cards" \| "lines" \| "plain"` | `"cards"` | kila kitu ni kadi (`cards`), kisanduku kimoja chenye mistari (`lines`) au bila mwonekano (`plain`). |
| `size` | `"default" \| "sm"` | `"default"` | `sm` ina nafasi ndogo. |
| `max_depth` | `integer` | `0` | kina cha juu cha vitu ndani ya vingine. 0 ni orodha bapa. |
| `indent` | `integer` | `24` | ngazi moja inaingia ndani kiasi gani, kwa pikseli. |
| `disabled` | `boolean` | `false` | hakuna kinachohamishika; vishikio vinafichwa. |
| `class` | `any` | `nil` | kwenye kifungashio. |
| `list_class` | `any` | `nil` | kwenye orodha, kama `grid-cols-4` au `gap-1`. |
| `item_class` | `any` | `nil` | kwenye kila kitu. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kifungashio. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `item` (Inahitajika) | `value`, `label`, `depth`, `disabled`, `class` | kitu kimoja, chenye `value`, `label`, na ukitaka `depth`, `disabled` na `class`. |
| `empty` |  | kinachoonekana kukiwa hakuna vitu. |

### `<.sortable_handle>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `sortable`. |
| `label` (Inahitajika) | `string` | `—` | jina la kitu. |
| `disabled` | `boolean` | `false` | kishikio hakifanyi kazi. |
| `on_focus` | `boolean` | `false` | kinaonekana kikiwa na fokasi tu, kwenye kona ya kitu. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `button`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` |  | aikoni nyingine badala ya kishikio. |

### `<.move_area>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | kitambulisho cha kifungashio. |
| `indicator` | `"placeholder" \| "gap" \| "line"` | `"placeholder"` | kama kwenye `sortable`. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | orodha zenye sifa za `list_attrs/2` na vitu vyenye `item_attrs/3`. |

## Marejeo ya API (Go)

### `ui.Sortable`

`Sortable(p SortableProps)`

Sortable renders a list, row, or grid whose items can be reordered by pointer or keyboard.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | vitambulisho vya vitu vinatokana nacho. |
| `Label` | `string` | jina la orodha kwa kisoma skrini. Linahitajika bila `aria-labelledby`. |
| `OnChange` | `moja.JS` | OnChange is sent once on drop with id, value (ordered list), item, index (and depth/parent when nested). |
| `Layout` | `string` | `list`, `row` au `grid`. |
| `Handle` | `string` | kishikio mwanzoni (`start`), mwishoni (`end`), kitu kizima (`item`) au chako (`custom`). |
| `Indicator` | `string` | kinachoonyesha mahali papya: `placeholder`, `gap` au `line`. |
| `Variant` | `string` | kila kitu ni kadi (`cards`), kisanduku kimoja chenye mistari (`lines`) au bila mwonekano (`plain`). |
| `Size` | `string` | `sm` ina nafasi ndogo. |
| `MaxDepth` | `int` | kina cha juu cha vitu ndani ya vingine. 0 ni orodha bapa. |
| `Indent` | `int` | ngazi moja inaingia ndani kiasi gani, kwa pikseli. |
| `Disabled` | `bool` | hakuna kinachohamishika; vishikio vinafichwa. |
| `Class` | `string` | kwenye kifungashio. |
| `ListClass` | `string` | kwenye orodha, kama `grid-cols-4` au `gap-1`. |
| `ItemClass` | `string` | kwenye kila kitu. |
| `Items` | `[]SortableItem` |  |
| `Empty` | `templ.Component` | kinachoonekana kukiwa hakuna vitu. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SortableHandle`

`SortableHandle(p SortableHandleProps)`

SortableHandle renders the drag grip button for one item.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `For` | `string` | `id` ya `sortable`. |
| `Label` | `string` | jina la kitu. |
| `Disabled` | `bool` | kishikio hakifanyi kazi. |
| `OnFocus` | `bool` | kinaonekana kikiwa na fokasi tu, kwenye kona ya kitu. |
| `Content` | `templ.Component` | Content replaces the default grip-vertical icon when non-nil. |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.MoveArea`

`MoveArea(p MoveAreaProps)`

MoveArea wraps one or more move lists with the .Move hook, live region, and drag layer.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | kitambulisho cha kifungashio. |
| `Indicator` | `string` | kama kwenye `sortable`. |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SortableItem`

SortableItem is one item in a Sortable list.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Value` | `string` |  |
| `Label` | `string` |  |
| `Depth` | `*int` |  |
| `Disabled` | `bool` | Kama kimezimwa. |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Content` | `templ.Component` |  |

### `ui.MoveListOptions`

MoveListOptions configures attributes for a list inside MoveArea.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Kind` | `string` |  |
| `Label` | `string` |  |
| `Axis` | `string` |  |
| `Grab` | `string` |  |
| `OnMove` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
| `Full` | `bool` |  |
| `Folded` | `bool` |  |
| `Count` | `*int` |  |
| `MaxDepth` | `int` |  |
| `Indent` | `int` |  |

### `ui.MoveListAttrs`

`MoveListAttrs(value string, opts MoveListOptions) templ.Attributes`

MoveListAttrs builds the data-move-* attributes for a list inside MoveArea.

### `ui.MoveItemAttrs`

`MoveItemAttrs(value, label string, depth *int, disabled bool) templ.Attributes`

MoveItemAttrs builds the data-move-* attributes for an item inside MoveArea.

### `ui.SortableItemID`

`SortableItemID(id, value string) string`

SortableItemID returns the DOM id for an item inside a Sortable list.

### `ui.SortableReorder`

`SortableReorder[T any](items []T, order []string, key func(T) string) []T`

SortableReorder reorders items according to the ordered IDs from an on_change event.

### `ui.SortableReorderNested`

`SortableReorderNested[T any](items []T, order []string, movedID string, newDepth int, key func(T) string, depthOf func(T) int, setDepth func(T, int) T) []T`

SortableReorderNested reorders nested items and updates the depth of the moved subtree.

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Space`, `Enter` | Kwenye kishikio, inachukua kitu; tena, inakiweka chini |
| `ArrowUp`, `ArrowDown` | Inahamisha kitu juu au chini; kwenye vigae, kwa mstari |
| `ArrowLeft`, `ArrowRight` | Inakihamisha kando; kwa vitu ndani ya vingine, inabadilisha kina |
| `Home`, `End` | Inakipeleka nafasi ya kwanza au ya mwisho |
| `Escape` | Inakirudisha kilipokuwa, hata wakati wa kuburuta |
| `Tab` | Inakirudisha na kuendelea mbele |
