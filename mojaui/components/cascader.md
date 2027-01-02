# Cascader

A choice through several levels, such as a region, a district and a ward, with a way back and a search through all of them.

```elixir
defmodule MyAppWeb.CascaderBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Cascader

  @places [
    {"Dar es Salaam", "dar",
     [
       {"Ilala", "ilala",
        [{"Kariakoo", "kariakoo"}, {"Upanga", "upanga"}, {"Gerezani", "gerezani"}]},
       {"Kinondoni", "kinondoni", [{"Mikocheni", "mikocheni"}, {"Msasani", "msasani"}]},
       {"Temeke", "temeke", [{"Chang'ombe", "changombe"}, {"Mbagala", "mbagala"}]}
     ]},
    {"Arusha", "arusha",
     [
       {"Arusha Mjini", "arusha-mjini", [{"Kaloleni", "kaloleni"}, {"Sekei", "sekei"}]},
       {"Karatu", "karatu", [{"Rhotia", "rhotia"}, {"Mang'ola", "mangola"}]}
     ]},
    {"Mwanza", "mwanza",
     [
       {"Ilemela", "ilemela", [{"Kirumba", "kirumba"}, {"Buswelu", "buswelu"}]},
       {"Nyamagana", "nyamagana", [{"Pamba", "pamba"}, {"Igoma", "igoma"}]}
     ]}
  ]

  @impl true
  def mount(socket), do: {:ok, assign(socket, value: nil, places: @places, tick: 0)}

  @impl true
  def handle_event("place", %{"value" => value}, socket),
    do: {:noreply, assign(socket, value: value)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} data-tick={@tick} class="grid w-full max-w-xs gap-3">
      <.cascader
        id="place"
        value={@value}
        options={@places}
        levels={[
          "Region",
          "District",
          "Ward"
        ]}
        placeholder="Choose a ward"
        label="Ward"
        on_change="place"
        target={@myself}
      />
      <p class="text-sm text-muted-foreground">
        On the server:
        <code id={"#{@id}-kept"} class="text-foreground">{@value}</code>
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
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openCascaderBasic() Example { return &cascaderBasic{} }

type cascaderBasic struct {
	value string
	count int
}

func (c *cascaderBasic) tick(n int) { c.count = n }

func (c *cascaderBasic) handle(e *Event) {
	if e.Name == "place" {
		c.value = e.get("value")
	}
}

templ (c *cascaderBasic) view() {
	<div id="example" data-tick={ strconv.Itoa(c.count) } class="grid w-full max-w-xs gap-3">
		@ui.Cascader(ui.CascaderProps{
			Control:     ui.Control{ID: "place", Value: c.value},
			Options:     cascaderPlaces,
			Levels:      cascaderPlaceLevels(ctx),
			Placeholder: "Choose a ward",
			Label:       "Ward",
			OnChange:    moja.Post("place"),
		})
		<p class="text-sm text-muted-foreground">
			On the server:
			<code id="example-kept" class="text-foreground">{ c.value }</code>
		</p>
	</div>
}

var cascaderPlaces = []ui.CascaderOption{
	{
		Label: "Dar es Salaam", Value: "dar",
		Children: []ui.CascaderOption{
			{Label: "Ilala", Value: "ilala", Children: []ui.CascaderOption{
				{Label: "Kariakoo", Value: "kariakoo"},
				{Label: "Upanga", Value: "upanga"},
				{Label: "Gerezani", Value: "gerezani"},
			}},
			{Label: "Kinondoni", Value: "kinondoni", Children: []ui.CascaderOption{
				{Label: "Mikocheni", Value: "mikocheni"},
				{Label: "Msasani", Value: "msasani"},
			}},
			{Label: "Temeke", Value: "temeke", Children: []ui.CascaderOption{
				{Label: "Chang'ombe", Value: "changombe"},
				{Label: "Mbagala", Value: "mbagala"},
			}},
		},
	},
	{
		Label: "Arusha", Value: "arusha",
		Children: []ui.CascaderOption{
			{Label: "Arusha Mjini", Value: "arusha-mjini", Children: []ui.CascaderOption{
				{Label: "Kaloleni", Value: "kaloleni"},
				{Label: "Sekei", Value: "sekei"},
			}},
			{Label: "Karatu", Value: "karatu", Children: []ui.CascaderOption{
				{Label: "Rhotia", Value: "rhotia"},
				{Label: "Mang'ola", Value: "mangola"},
			}},
		},
	},
	{
		Label: "Mwanza", Value: "mwanza",
		Children: []ui.CascaderOption{
			{Label: "Ilemela", Value: "ilemela", Children: []ui.CascaderOption{
				{Label: "Kirumba", Value: "kirumba"},
				{Label: "Buswelu", Value: "buswelu"},
			}},
			{Label: "Nyamagana", Value: "nyamagana", Children: []ui.CascaderOption{
				{Label: "Pamba", Value: "pamba"},
				{Label: "Igoma", Value: "igoma"},
			}},
		},
	},
}

func cascaderPlaceLevels(ctx context.Context) []string {
	return []string{"Region", "District", "Ward"}
}
```

## Installation

```bash
mix moja_ui.add cascader
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

An option is `{label, value}`, or `{label, value, children}` for one with a level under it.

```heex
<.cascader
  id="place"
  name="place"
  label="Ward"
  levels={["Region", "District", "Ward"]}
  options={[
    {"Dar es Salaam", "dar", [{"Ilala", "ilala", [{"Upanga", "upanga"}, {"Kariakoo", "kariakoo"}]}]},
    {"Arusha", "arusha", [{"Karatu", "karatu", [{"Rhotia", "rhotia"}]}]}
  ]}
/>
```

## Levels side by side

```heex
<.cascader id="goods" name="goods" view="columns" any_level clearable label="Goods" options={[{"Roof", "roof", [{"Sheets", "sheets"}, {"Nails", "nails"}]}]} />
```

`any_level` lets a person choose a whole group too. On a phone the levels stay one after the other.

## One value, and only one of its kind

The form sends the `value` of the chosen option, not the levels above it; `path/2` gives those. Every value must be the only one of its kind in the whole tree, so use an id and not a name: two places may share a name.

## Very long lists

The whole tree goes to the browser. Past some thousands of options, search on the server with a `combobox/1`.

## Examples

### Side by side

The levels stand beside each other. On a phone they come one after the other.

```elixir
defmodule MyAppWeb.CascaderColumns do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Cascader

  @places [
    {"Dar es Salaam", "dar",
     [
       {"Ilala", "ilala",
        [{"Kariakoo", "kariakoo"}, {"Upanga", "upanga"}, {"Gerezani", "gerezani"}]},
       {"Kinondoni", "kinondoni", [{"Mikocheni", "mikocheni"}, {"Msasani", "msasani"}]},
       {"Temeke", "temeke", [{"Chang'ombe", "changombe"}, {"Mbagala", "mbagala"}]}
     ]},
    {"Arusha", "arusha",
     [
       {"Arusha Mjini", "arusha-mjini", [{"Kaloleni", "kaloleni"}, {"Sekei", "sekei"}]},
       {"Karatu", "karatu", [{"Rhotia", "rhotia"}, {"Mang'ola", "mangola"}]}
     ]},
    {"Mwanza", "mwanza",
     [
       {"Ilemela", "ilemela", [{"Kirumba", "kirumba"}, {"Buswelu", "buswelu"}]},
       {"Nyamagana", "nyamagana", [{"Pamba", "pamba"}, {"Igoma", "igoma"}]}
     ]}
  ]

  @impl true
  def render(assigns) do
    assigns = assign(assigns, places: @places)

    ~H"""
    <div id={@id} class="w-full max-w-xs">
      <.cascader
        id="columns"
        value="mikocheni"
        options={@places}
        view="columns"
        show="last"
        levels={[
          "Region",
          "District",
          "Ward"
        ]}
        label="Ward"
      />
    </div>
    """
  end
end
```

```templ
package main

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ cascaderColumns() {
	<div id="example" class="w-full max-w-xs">
		@ui.Cascader(ui.CascaderProps{
			Control: ui.Control{ID: "columns", Value: "mikocheni"},
			Options: cascaderPlaces,
			View:    "columns",
			Show:    "last",
			Levels:  cascaderPlaceLevels(ctx),
			Label:   "Ward",
		})
	</div>
}

var cascaderPlaces = []ui.CascaderOption{
	{
		Label: "Dar es Salaam", Value: "dar",
		Children: []ui.CascaderOption{
			{Label: "Ilala", Value: "ilala", Children: []ui.CascaderOption{
				{Label: "Kariakoo", Value: "kariakoo"},
				{Label: "Upanga", Value: "upanga"},
				{Label: "Gerezani", Value: "gerezani"},
			}},
			{Label: "Kinondoni", Value: "kinondoni", Children: []ui.CascaderOption{
				{Label: "Mikocheni", Value: "mikocheni"},
				{Label: "Msasani", Value: "msasani"},
			}},
			{Label: "Temeke", Value: "temeke", Children: []ui.CascaderOption{
				{Label: "Chang'ombe", Value: "changombe"},
				{Label: "Mbagala", Value: "mbagala"},
			}},
		},
	},
	{
		Label: "Arusha", Value: "arusha",
		Children: []ui.CascaderOption{
			{Label: "Arusha Mjini", Value: "arusha-mjini", Children: []ui.CascaderOption{
				{Label: "Kaloleni", Value: "kaloleni"},
				{Label: "Sekei", Value: "sekei"},
			}},
			{Label: "Karatu", Value: "karatu", Children: []ui.CascaderOption{
				{Label: "Rhotia", Value: "rhotia"},
				{Label: "Mang'ola", Value: "mangola"},
			}},
		},
	},
	{
		Label: "Mwanza", Value: "mwanza",
		Children: []ui.CascaderOption{
			{Label: "Ilemela", Value: "ilemela", Children: []ui.CascaderOption{
				{Label: "Kirumba", Value: "kirumba"},
				{Label: "Buswelu", Value: "buswelu"},
			}},
			{Label: "Nyamagana", Value: "nyamagana", Children: []ui.CascaderOption{
				{Label: "Pamba", Value: "pamba"},
				{Label: "Igoma", Value: "igoma"},
			}},
		},
	},
}

func cascaderPlaceLevels(ctx context.Context) []string {
	return []string{"Region", "District", "Ward"}
}
```

### In a form

The form gets the ward alone. The server finds the way to it.

```elixir
defmodule MyAppWeb.CascaderForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Cascader
  import MyAppWeb.Components.UI.Field

  @places [
    {"Dar es Salaam", "dar",
     [
       {"Ilala", "ilala",
        [{"Kariakoo", "kariakoo"}, {"Upanga", "upanga"}, {"Gerezani", "gerezani"}]},
       {"Kinondoni", "kinondoni", [{"Mikocheni", "mikocheni"}, {"Msasani", "msasani"}]},
       {"Temeke", "temeke", [{"Chang'ombe", "changombe"}, {"Mbagala", "mbagala"}]}
     ]},
    {"Arusha", "arusha",
     [
       {"Arusha Mjini", "arusha-mjini", [{"Kaloleni", "kaloleni"}, {"Sekei", "sekei"}]},
       {"Karatu", "karatu", [{"Rhotia", "rhotia"}, {"Mang'ola", "mangola"}]}
     ]},
    {"Mwanza", "mwanza",
     [
       {"Ilemela", "ilemela", [{"Kirumba", "kirumba"}, {"Buswelu", "buswelu"}]},
       {"Nyamagana", "nyamagana", [{"Pamba", "pamba"}, {"Igoma", "igoma"}]}
     ]}
  ]

  @impl true
  def mount(socket) do
    {:ok,
     assign(socket, form: to_form(%{"ward" => ""}, as: "address"), saved: nil, places: @places)}
  end

  @impl true
  def handle_event("change", %{"address" => params}, socket) do
    form = to_form(params, as: "address", errors: errors(params))
    {:noreply, assign(socket, form: form, saved: nil)}
  end

  def handle_event("save", %{"address" => params}, socket) do
    # A submit counts the field as used, so its error shows.
    params = Map.reject(params, fn {key, _value} -> String.starts_with?(key, "_unused_") end)
    way = path(@places, params["ward"])

    {:noreply,
     assign(socket,
       form: to_form(params, as: "address", errors: errors(params)),
       saved: if(way != [], do: way |> Enum.reverse() |> Enum.map_join(", ", &elem(&1, 0)))
     )}
  end

  defp errors(params) do
    if path(@places, params["ward"]) == [], do: [ward: {"can't be blank", []}], else: []
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs">
      <.form
        for={@form}
        id={"#{@id}-form"}
        phx-change="change"
        phx-submit="save"
        phx-target={@myself}
        class="grid gap-6"
      >
        <.field
          :let={c}
          field={@form[:ward]}
          label="Where the house is"
          description="Region, district and ward."
        >
          <.cascader {c} options={@places} clearable />
        </.field>
        <.button type="submit" class="w-fit">Save</.button>
        <p :if={@saved} id={"#{@id}-saved"} role="status" class="text-sm font-medium">{@saved}</p>
      </.form>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"net/url"
	"slices"
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openCascaderForm() Example { return &cascaderForm{} }

type cascaderForm struct {
	ward, saved string
	submitted   bool
	used        url.Values
}

func (c *cascaderForm) handle(e *Event) {
	c.used = e.Form
	switch e.Name {
	case "change":
		c.ward = e.get("address[ward]")
		c.saved = ""
	case "save":
		c.ward = e.get("address[ward]")
		c.submitted = true
		way := ui.CascaderPath(cascaderPlaces, c.ward)
		if len(way) > 0 {
			labels := make([]string, len(way))
			for i, node := range way {
				labels[i] = node.Label
			}
			slices.Reverse(labels)
			c.saved = strings.Join(labels, ", ")
		} else {
			c.saved = ""
		}
	}
}

templ (c *cascaderForm) view() {
	{{
		field := ui.FieldProps{
			ID:          "address_ward",
			Name:        "address[ward]",
			Value:       c.ward,
			Label:       "Where the house is",
			Description: "Region, district and ward.",
		}
		if len(ui.CascaderPath(cascaderPlaces, c.ward)) == 0 && (c.submitted || moja.Used(c.used, "address[ward]")) {
			field.Errors = []string{"can't be blank"}
		}
	}}
	<div id="example" class="w-full max-w-xs">
		<form
			id="example-form"
			{ moja.On("change", moja.Post("change"))... }
			{ moja.On("submit", moja.Post("save"))... }
			class="grid gap-6"
		>
			@ui.Field(field) {
				@ui.Cascader(ui.CascaderProps{
					Control:   field.Control(),
					Options:   cascaderPlaces,
					Clearable: true,
				})
			}
			@ui.Button(ui.ButtonProps{Type: "submit", Class: "w-fit"}) {
				Save
			}
			if c.saved != "" {
				<p id="example-saved" role="status" class="text-sm font-medium">{ c.saved }</p>
			}
		</form>
	</div>
}

var cascaderPlaces = []ui.CascaderOption{
	{
		Label: "Dar es Salaam", Value: "dar",
		Children: []ui.CascaderOption{
			{Label: "Ilala", Value: "ilala", Children: []ui.CascaderOption{
				{Label: "Kariakoo", Value: "kariakoo"},
				{Label: "Upanga", Value: "upanga"},
				{Label: "Gerezani", Value: "gerezani"},
			}},
			{Label: "Kinondoni", Value: "kinondoni", Children: []ui.CascaderOption{
				{Label: "Mikocheni", Value: "mikocheni"},
				{Label: "Msasani", Value: "msasani"},
			}},
			{Label: "Temeke", Value: "temeke", Children: []ui.CascaderOption{
				{Label: "Chang'ombe", Value: "changombe"},
				{Label: "Mbagala", Value: "mbagala"},
			}},
		},
	},
	{
		Label: "Arusha", Value: "arusha",
		Children: []ui.CascaderOption{
			{Label: "Arusha Mjini", Value: "arusha-mjini", Children: []ui.CascaderOption{
				{Label: "Kaloleni", Value: "kaloleni"},
				{Label: "Sekei", Value: "sekei"},
			}},
			{Label: "Karatu", Value: "karatu", Children: []ui.CascaderOption{
				{Label: "Rhotia", Value: "rhotia"},
				{Label: "Mang'ola", Value: "mangola"},
			}},
		},
	},
	{
		Label: "Mwanza", Value: "mwanza",
		Children: []ui.CascaderOption{
			{Label: "Ilemela", Value: "ilemela", Children: []ui.CascaderOption{
				{Label: "Kirumba", Value: "kirumba"},
				{Label: "Buswelu", Value: "buswelu"},
			}},
			{Label: "Nyamagana", Value: "nyamagana", Children: []ui.CascaderOption{
				{Label: "Pamba", Value: "pamba"},
				{Label: "Igoma", Value: "igoma"},
			}},
		},
	},
}
```

### Any level, and sizes

A whole category can be chosen too. An option can be disabled, and the choice taken back.

```elixir
defmodule MyAppWeb.CascaderAnyLevel do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Cascader

  defp goods do
    [
      %{
        label: "For building",
        value: "building",
        children: [
          {"Cement", "cement"},
          %{label: "Roof sheets", value: "sheets", disabled: true},
          {"Paint", "paint"}
        ]
      },
      {"Water", "water",
       [{"Pipes", "pipes"}, {"Tanks", "tanks"}]},
      {"Other", "other"}
    ]
  end

  @impl true
  def render(assigns) do
    assigns = assign(assigns, goods: goods())

    ~H"""
    <div id={@id} class="grid w-full max-w-xs gap-4">
      <.cascader
        id="goods"
        value="cement"
        options={@goods}
        any_level
        clearable
        label="Kind of goods"
      />
      <.cascader
        id="goods-small"
        value="pipes"
        options={@goods}
        size="sm"
        searchable={false}
        label="Small, with no search"
      />
      <.cascader
        id="goods-off"
        value="paint"
        options={@goods}
        size="lg"
        disabled
        label="Disabled"
      />
    </div>
    """
  end
end
```

```templ
package main

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ cascaderAnyLevel() {
	{{ goods := cascaderGoods(ctx) }}
	<div id="example" class="grid w-full max-w-xs gap-4">
		@ui.Cascader(ui.CascaderProps{
			Control:   ui.Control{ID: "goods", Value: "cement"},
			Options:   goods,
			AnyLevel:  true,
			Clearable: true,
			Label:     "Kind of goods",
		})
		@ui.Cascader(ui.CascaderProps{
			Control:       ui.Control{ID: "goods-small", Value: "pipes"},
			Options:       goods,
			Size:          "sm",
			NotSearchable: true,
			Label:         "Small, with no search",
		})
		@ui.Cascader(ui.CascaderProps{
			Control: ui.Control{ID: "goods-off", Value: "paint", Disabled: true},
			Options: goods,
			Size:    "lg",
			Label:   "Disabled",
		})
	</div>
}

func cascaderGoods(ctx context.Context) []ui.CascaderOption {
	return []ui.CascaderOption{
		{
			Label: "For building", Value: "building",
			Children: []ui.CascaderOption{
				{Label: "Cement", Value: "cement"},
				{Label: "Roof sheets", Value: "sheets", Disabled: true},
				{Label: "Paint", Value: "paint"},
			},
		},
		{
			Label: "Water", Value: "water",
			Children: []ui.CascaderOption{
				{Label: "Pipes", Value: "pipes"},
				{Label: "Tanks", Value: "tanks"},
			},
		},
		{Label: "Other", Value: "other"},
	}
}
```

### Value set by the server

This server does not deliver to Arusha: a ward there is refused, and the button goes back.

```elixir
defmodule MyAppWeb.CascaderServerValue do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Cascader

  @places [
    {"Dar es Salaam", "dar",
     [
       {"Ilala", "ilala",
        [{"Kariakoo", "kariakoo"}, {"Upanga", "upanga"}, {"Gerezani", "gerezani"}]},
       {"Kinondoni", "kinondoni", [{"Mikocheni", "mikocheni"}, {"Msasani", "msasani"}]},
       {"Temeke", "temeke", [{"Chang'ombe", "changombe"}, {"Mbagala", "mbagala"}]}
     ]},
    {"Arusha", "arusha",
     [
       {"Arusha Mjini", "arusha-mjini", [{"Kaloleni", "kaloleni"}, {"Sekei", "sekei"}]},
       {"Karatu", "karatu", [{"Rhotia", "rhotia"}, {"Mang'ola", "mangola"}]}
     ]},
    {"Mwanza", "mwanza",
     [
       {"Ilemela", "ilemela", [{"Kirumba", "kirumba"}, {"Buswelu", "buswelu"}]},
       {"Nyamagana", "nyamagana", [{"Pamba", "pamba"}, {"Igoma", "igoma"}]}
     ]}
  ]

  @impl true
  def mount(socket), do: {:ok, assign(socket, value: "upanga", places: @places)}

  @impl true
  def handle_event("change", %{"to" => value}, socket) do
    case path(@places, value) do
      [{"Arusha", _region} | _rest] -> {:noreply, socket}
      _way -> {:noreply, assign(socket, value: value)}
    end
  end

  def handle_event("set", _params, socket), do: {:noreply, assign(socket, value: "igoma")}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xs gap-3">
      <form id={"#{@id}-form"} phx-change="change" phx-target={@myself}>
        <.cascader
          id="to"
          name="to"
          value={@value}
          options={@places}
          data-moja-controlled
          label="Deliver to"
        />
      </form>
      <.button variant="outline" size="sm" class="w-fit" phx-click="set" phx-target={@myself}>
        Set Igoma
      </.button>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openCascaderServerValue() Example { return &cascaderServerValue{value: "upanga"} }

type cascaderServerValue struct{ value string }

func (c *cascaderServerValue) handle(e *Event) {
	switch e.Name {
	case "change":
		val := e.get("to")
		way := ui.CascaderPath(cascaderPlaces, val)
		if len(way) > 0 && way[0].Label == "Arusha" {
			return
		}
		c.value = val
	case "set":
		c.value = "igoma"
	}
}

templ (c *cascaderServerValue) view() {
	<div id="example" class="grid w-full max-w-xs gap-3">
		<form id="example-form" { moja.On("change", moja.Post("change"))... }>
			@ui.Cascader(ui.CascaderProps{
				Control: ui.Control{ID: "to", Name: "to", Value: c.value},
				Options: cascaderPlaces,
				Label:   "Deliver to",
				Attrs:   templ.Attributes{"data-moja-controlled": true},
			})
		</form>
		@ui.Button(ui.ButtonProps{
			Variant: "outline", Size: "sm", Class: "w-fit",
			Attrs: moja.OnClick(moja.Post("set")),
		}) {
			Set Igoma
		}
	</div>
}

var cascaderPlaces = []ui.CascaderOption{
	{
		Label: "Dar es Salaam", Value: "dar",
		Children: []ui.CascaderOption{
			{Label: "Ilala", Value: "ilala", Children: []ui.CascaderOption{
				{Label: "Kariakoo", Value: "kariakoo"},
				{Label: "Upanga", Value: "upanga"},
				{Label: "Gerezani", Value: "gerezani"},
			}},
			{Label: "Kinondoni", Value: "kinondoni", Children: []ui.CascaderOption{
				{Label: "Mikocheni", Value: "mikocheni"},
				{Label: "Msasani", Value: "msasani"},
			}},
			{Label: "Temeke", Value: "temeke", Children: []ui.CascaderOption{
				{Label: "Chang'ombe", Value: "changombe"},
				{Label: "Mbagala", Value: "mbagala"},
			}},
		},
	},
	{
		Label: "Arusha", Value: "arusha",
		Children: []ui.CascaderOption{
			{Label: "Arusha Mjini", Value: "arusha-mjini", Children: []ui.CascaderOption{
				{Label: "Kaloleni", Value: "kaloleni"},
				{Label: "Sekei", Value: "sekei"},
			}},
			{Label: "Karatu", Value: "karatu", Children: []ui.CascaderOption{
				{Label: "Rhotia", Value: "rhotia"},
				{Label: "Mang'ola", Value: "mangola"},
			}},
		},
	},
	{
		Label: "Mwanza", Value: "mwanza",
		Children: []ui.CascaderOption{
			{Label: "Ilemela", Value: "ilemela", Children: []ui.CascaderOption{
				{Label: "Kirumba", Value: "kirumba"},
				{Label: "Buswelu", Value: "buswelu"},
			}},
			{Label: "Nyamagana", Value: "nyamagana", Children: []ui.CascaderOption{
				{Label: "Pamba", Value: "pamba"},
				{Label: "Igoma", Value: "igoma"},
			}},
		},
	},
}
```

### Right to left

The arrows turn: the left one goes into a level, the right one leads back.

```elixir
defmodule MyAppWeb.CascaderRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Cascader

  @places [
    {"القاهرة", "cairo", [{"المعادي", "maadi"}, {"الزمالك", "zamalek"}]},
    {"الإسكندرية", "alexandria", [{"سموحة", "smouha"}, {"المنتزه", "montaza"}]}
  ]

  @impl true
  def render(assigns) do
    assigns = assign(assigns, places: @places)

    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="w-full max-w-xs">
      <.cascader
        id="rtl-place"
        options={@places}
        levels={["المنطقة", "الحي"]}
        placeholder="اختر الحي"
        label="الحي"
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ cascaderRTL() {
	{{
		places := []ui.CascaderOption{
			{Label: "القاهرة", Value: "cairo", Children: []ui.CascaderOption{
				{Label: "المعادي", Value: "maadi"},
				{Label: "الزمالك", Value: "zamalek"},
			}},
			{Label: "الإسكندرية", Value: "alexandria", Children: []ui.CascaderOption{
				{Label: "سموحة", Value: "smouha"},
				{Label: "المنتزه", Value: "montaza"},
			}},
		}
	}}
	<div id="example" dir="rtl" lang="ar" class="w-full max-w-xs">
		@ui.Cascader(ui.CascaderProps{
			Control:     ui.Control{ID: "rtl-place"},
			Options:     places,
			Levels:      []string{"المنطقة", "الحي"},
			Placeholder: "اختر الحي",
			Label:       "الحي",
		})
	</div>
}
```

## About

Built on `popover` (`import "moja_ui/popover"`), with a small colocated hook for the levels.

    <.cascader
      id="place"
      name="place"
      levels={["Region", "District", "Ward"]}
      options={[
        {"Dar es Salaam", "dar", [{"Ilala", "ilala", [{"Upanga", "upanga"}, {"Kariakoo", "kariakoo"}]}]},
        {"Zanzibar", "znz"}
      ]}
    />

An option is `{label, value}` or `{label, value, children}`, or a map with `:label`, `:value`,
`:children` and `:disabled`. The branches need not be equally deep. A press on an option with
children opens the next level, and the button at the top leads back. A press on one without
children chooses it.

The search looks through every level at once and shows where each result belongs.

`view="columns"` shows the levels side by side, where there is room for them; on a phone they
stay one after the other.

### The value

The form gets the `value` of the option that was chosen, and nothing of the levels above. So
every value must be the only one of its kind in the whole tree; two that are the same raise
an `ArgumentError`. `path/2` gives the options on the way to a value, for a sentence or a check:

    path(options, "upanga")
    #=> [{"Dar es Salaam", "dar"}, {"Ilala", "ilala"}, {"Upanga", "upanga"}]

A value that is not in the tree is no value. With `any_level` a whole region or district can be
chosen too.

The tree is sent to the browser once, so it suits some thousands of options. For more, search on
the server with a `combobox`.

### The server owns the value

A new value from the server is shown with no event. An open level and a typed search stay
through a patch. When the server may refuse a choice, add `data-moja-controlled`: the button then goes
back to the server's value if that did not change.

## API Reference

### `<.cascader>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | Required unless `field` is given. The ids of the parts come from it. |
| `name` | `string` | `—` | The name the value is sent under. With `field`, it comes from it. |
| `value` | `any` | `—` | The value of the chosen option. With `field`, it comes from it. |
| `field` | `Phoenix.HTML.FormField` | `—` | A form field, such as `@form[:ward]`. Gives id, name, value and `aria-invalid`. |
| `options` (Required) | `list` | `—` | `{label, value}`, `{label, value, children}`, or maps. See the text above. |
| `levels` | `list` | `[]` | The names of the levels, from the top: `["Region", "District", "Ward"]`. |
| `view` | `"steps" \| "columns"` | `"steps"` | One level after the other, or side by side. |
| `any_level` | `boolean` | `false` | Lets an option with children be chosen itself. |
| `searchable` | `boolean` | `true` | Adds the search through all levels. |
| `clearable` | `boolean` | `false` | Adds a button that takes the choice back. |
| `show` | `"path" \| "last"` | `"path"` | On the button: the whole way to the option, or only the option. |
| `size` | `"sm" \| "default" \| "lg"` | `"default"` |  |
| `placeholder` | `string` | `nil` | While nothing is chosen. Defaults to the translated "Select an option". |
| `label` | `string` | `nil` | The accessible name. Inside `<.field>`, its label names the button. |
| `disabled` | `boolean` | `false` |  |
| `on_change` | `any` | `nil` | Event name or `%JS{}` outside a form: `%{"id" => id, "value" => value, "path" => values}`. |
| `target` | `any` | `nil` | `phx-target` for `on_change`. |
| `class` | `any` | `nil` | Merged onto the button. |
| `rest` | `global` | `—` | Spread on the root: `aria-*`, `data-*`. |

## API Reference (Go)

### `ui.Cascader`

`Cascader(p CascaderProps)`

Cascader is a choice through several levels, such as a region, a district and a ward.

| Field | Type | Description |
| --- | --- | --- |
| `Control.ID` | `string` | Control.ID is the hidden input's id: a Label's For names it. |
| `Control.Name` | `string` | The name of the field in the form. |
| `Control.Value` | `string` | The value it shows. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Whether the value is wrong. |
| `Control.Disabled` | `bool` | Whether it is switched off. |
| `Options` | `[]CascaderOption` | Options is the tree of choices. |
| `Levels` | `[]string` | Levels names each depth from the top, such as Region, District, Ward. |
| `View` | `string` | steps (the default) or columns. |
| `AnyLevel` | `bool` | AnyLevel lets an option with children be chosen itself. |
| `NotSearchable` | `bool` | NotSearchable hides the search box inside the panel. |
| `Clearable` | `bool` | Clearable adds a button that clears the choice. |
| `Show` | `string` | path (the default) or last. |
| `Size` | `string` | sm, default or lg. |
| `Placeholder` | `string` | Placeholder shows while nothing is chosen. |
| `Label` | `string` | Label is the accessible name when outside a Field. |
| `OnChange` | `moja.JS` | OnChange runs when the choice changes, with id, value and path. |
| `Class` | `string` | Class goes to the trigger button, Attrs to the root group. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.CascaderOption`

CascaderOption is one node in a Cascader tree. Every Value in the tree must be unique.

| Field | Type | Description |
| --- | --- | --- |
| `Label` | `string` |  |
| `Value` | `string` |  |
| `Children` | `[]CascaderOption` |  |
| `Disabled` | `bool` | Whether it is switched off. |

### `ui.CascaderPath`

`CascaderPath(options []CascaderOption, value string) []CascaderOption`

CascaderPath returns the options on the way to value from the top of the tree, or nil when value is not in the tree.

## Keyboard

Pattern: Dialog (non-modal)

| Key | Action |
| --- | --- |
| `Enter`, `Space` | On the button: opens the levels. On an option: opens its level, or chooses it |
| `ArrowDown`, `ArrowUp` | Moves through the options, from the search field too |
| `ArrowRight` | Opens the level of the option (`ArrowLeft` in right-to-left text) |
| `ArrowLeft`, `Backspace` | On an option: one level back (`ArrowRight` in right-to-left text) |
| `Home`, `End` | Moves to the first or the last option |
| `Escape` | Closes, with no change |
