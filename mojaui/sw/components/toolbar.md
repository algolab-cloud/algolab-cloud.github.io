# Toolbar

Fomu ya safu moja ya kuchuja, yenye utafutaji, vitufe vya kipindi, vitendo na dirisha la vichujio vingine.

```elixir
defmodule MyAppWeb.ToolbarBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Select
  import MyAppWeb.Components.UI.Toolbar
  import MyAppWeb.Components.UI.Segmented

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, q: "", status: nil, range: "7")}

  @impl true
  def handle_event("filter", params, socket) do
    {:noreply,
     assign(socket,
       q: get_in(params, ["filters", "q"]) || "",
       status: blank(get_in(params, ["filters", "status"]))
     )}
  end

  def handle_event("clear", _params, socket), do: {:noreply, assign(socket, q: "", status: nil)}
  def handle_event("range", %{"value" => v}, socket), do: {:noreply, assign(socket, :range, v)}

  defp blank(""), do: nil
  defp blank(v), do: v

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns,
        form: to_form(%{}, as: :filters),
        statuses: [
          {"Paid", "paid"},
          {"Overdue", "overdue"}
        ],
        ranges: [
          %{value: "7", label: "7D"},
          %{value: "30", label: "30D"}
        ]
      )

    ~H"""
    <div id={@id} class="p-6">
      <.toolbar
        for={@form}
        id="basic-toolbar"
        phx-change="filter"
        phx-target={@myself}
        active={@q != "" or @status != nil}
        on_clear="clear"
        target={@myself}
      >
        <.toolbar_search
          id="basic-q"
          name="filters[q]"
          value={@q}
          label="Search invoices"
          placeholder="Search invoices"
          on_clear="clear"
          target={@myself}
          phx-debounce="100"
        />
        <div class="w-44">
          <.select
            id="basic-status"
            name="filters[status]"
            value={@status}
            label="Status"
            placeholder="All statuses"
            options={@statuses}
          />
        </div>
        <:range>
          <.range_buttons
            label="Range"
            items={@ranges}
            value={@range}
            on_change="range"
            target={@myself}
          />
        </:range>
        <:actions>
          <.button variant="outline" type="button">Export</.button>
        </:actions>
      </.toolbar>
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

func openToolbarBasic() Example { return &toolbarBasic{rangeVal: "7"} }

type toolbarBasic struct {
	q        string
	status   string
	rangeVal string
}

func (t *toolbarBasic) handle(e *Event) {
	switch e.Name {
	case "filter":
		t.q = e.get("filters[q]")
		t.status = e.get("filters[status]")
	case "clear":
		t.q = ""
		t.status = ""
	case "range":
		t.rangeVal = e.get("value")
	}
}

func (t *toolbarBasic) view() templ.Component { return toolbarBasicView(t) }

templ toolbarBasicView(t *toolbarBasic) {
	{{
		statuses := []ui.SelectOption{
			{Label: "Paid", Value: "paid"},
			{Label: "Overdue", Value: "overdue"},
		}
		ranges := []ui.SegmentedItem{
			{Value: "7", Label: "7D"},
			{Value: "30", Label: "30D"},
		}
	}}
	<div id="example" class="p-6">
		@ui.Toolbar(ui.ToolbarProps{
			ID:       "basic-toolbar",
			OnChange: moja.Post("filter"),
			Active:   t.q != "" || t.status != "",
			OnClear:  moja.Post("clear"),
			Range:    toolbarRange(ranges, t.rangeVal, moja.Post("range")),
			Actions:  toolbarExportAction(),
		}) {
			@ui.ToolbarSearch(ui.ToolbarSearchProps{
				ID:          "basic-q",
				Name:        "filters[q]",
				Value:       t.q,
				Label:       "Search invoices",
				Placeholder: "Search invoices",
				OnClear:     moja.Post("clear"),
				Attrs:       templ.Attributes{"phx-debounce": "100"},
			})
			<div class="w-44">
				@ui.Select(ui.SelectProps{
					Control:     ui.Control{ID: "basic-status", Name: "filters[status]", Value: t.status},
					Label:       "Status",
					Placeholder: "All statuses",
					Options:     statuses,
				})
			</div>
		}
	</div>
}

templ toolbarRange(items []ui.SegmentedItem, value string, onChange moja.JS) {
	@ui.RangeButtons(ui.RangeButtonsProps{
		Label:    "Range",
		Items:    items,
		Value:    value,
		OnChange: onChange,
	})
}

templ toolbarExportAction() {
	@ui.Button(ui.ButtonProps{Variant: "outline", Type: "button"}) {
		Export
	}
}
```

## Usakinishaji

```bash
mix moja_ui.add toolbar
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.toolbar for={@form} id="invoices" phx-change="filter">
  <.toolbar_search id="q" name="filters[q]" label="Tafuta ankara" />
</.toolbar>
```

## Muundo

```text
toolbar
├── toolbar_search
├── (vichujio vyako)
├── range
├── more
└── actions
```

## Vichujio vilivyowashwa

Weka `active` kichujio chochote kikiwashwa, na toa `on_clear`, ili kuwe na njia moja ya kurudi kwenye orodha kamili.

## Mifano

### Utafutaji tu

Kisanduku cha utafutaji kinachochuja orodha inayochorwa na seva.

```elixir
defmodule MyAppWeb.ToolbarSearch do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Toolbar

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:q, fn -> "" end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-md gap-3">
      <.toolbar
        for={to_form(%{}, as: :f)}
        id={"#{@id}-bar"}
        phx-change="filter"
        phx-target={@myself}
        active={@q != ""}
        on_clear="clear"
        target={@myself}
      >
        <.toolbar_search
          id={"#{@id}-q"}
          name="f[q]"
          value={@q}
          label="Search towns"
          placeholder="Search towns"
          on_clear="clear"
          target={@myself}
        />
      </.toolbar>
      <div role="status">
        <ul class="grid gap-1 text-sm">
          <li :for={
            town <-
              Enum.filter(
                ["Arusha", "Dodoma", "Mbeya", "Morogoro", "Mwanza", "Tanga"],
                &String.contains?(String.downcase(&1), String.downcase(@q))
              )
          }>
            {town}
          </li>
        </ul>
      </div>
    </div>
    """
  end

  @impl true
  def handle_event("filter", params, socket),
    do: {:noreply, assign(socket, :q, get_in(params, ["f", "q"]) || "")}

  def handle_event("clear", _params, socket), do: {:noreply, assign(socket, :q, "")}
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openToolbarSearch() Example { return &toolbarSearch{} }

type toolbarSearch struct {
	q string
}

func (t *toolbarSearch) handle(e *Event) {
	switch e.Name {
	case "filter":
		t.q = e.get("f[q]")
	case "clear":
		t.q = ""
	}
}

func (t *toolbarSearch) view() templ.Component { return toolbarSearchView(t) }

var toolbarTowns = []string{"Arusha", "Dodoma", "Mbeya", "Morogoro", "Mwanza", "Tanga"}

templ toolbarSearchView(t *toolbarSearch) {
	<div id="example" class="grid w-full max-w-md gap-3">
		@ui.Toolbar(ui.ToolbarProps{
			ID:       "example-bar",
			OnChange: moja.Post("filter"),
			Active:   t.q != "",
			OnClear:  moja.Post("clear"),
		}) {
			@ui.ToolbarSearch(ui.ToolbarSearchProps{
				ID:          "example-q",
				Name:        "f[q]",
				Value:       t.q,
				Label:       "Search towns",
				Placeholder: "Search towns",
				OnClear:     moja.Post("clear"),
			})
		}
		<div role="status">
			<ul class="grid gap-1 text-sm">
				for _, town := range toolbarTowns {
					if strings.Contains(strings.ToLower(town), strings.ToLower(t.q)) {
						<li>{ town }</li>
					}
				}
			</ul>
		</div>
	</div>
}
```

### Vichujio zaidi kwenye dirisha

Vichujio vya ziada vilivyokunjwa ndani ya kitufe cha Zaidi chenye hesabu yake.

```elixir
defmodule MyAppWeb.ToolbarMore do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Segmented, only: [range_buttons: 1]
  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Toolbar

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, q: "", owner: "", city: "")}

  @impl true
  def handle_event("filter", %{"filters" => f}, socket) do
    {:noreply, assign(socket, q: f["q"] || "", owner: f["owner"] || "", city: f["city"] || "")}
  end

  def handle_event("clear", _params, socket),
    do: {:noreply, assign(socket, q: "", owner: "", city: "")}

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns,
        form: to_form(%{}, as: :filters),
        more_count: Enum.count([assigns.owner, assigns.city], &(&1 != ""))
      )

    ~H"""
    <div id={@id} class="p-6">
      <.toolbar
        for={@form}
        id="more-toolbar"
        phx-change="filter"
        phx-target={@myself}
        more_count={@more_count}
        active={@more_count > 0 or @q != ""}
        on_clear="clear"
        target={@myself}
      >
        <.toolbar_search
          id="more-q"
          name="filters[q]"
          value={@q}
          label="Search accounts"
          placeholder="Search accounts"
        />
        <:range>
          <.range_buttons
            label="Range"
            items={[
              %{value: "7", label: "7D"},
              %{value: "30", label: "30D"}
            ]}
            value="7"
          />
        </:range>
        <:actions>
          <.button variant="outline" type="button">Export</.button>
        </:actions>
        <:more>
          <div class="grid gap-2">
            <.label for="more-owner">Owner</.label>
            <.input id="more-owner" name="filters[owner]" value={@owner} />
          </div>
          <div class="grid gap-2">
            <.label for="more-city">City</.label>
            <.input id="more-city" name="filters[city]" value={@city} />
          </div>
        </:more>
      </.toolbar>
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

func openToolbarMore() Example { return &toolbarMore{} }

type toolbarMore struct {
	q     string
	owner string
	city  string
}

func (t *toolbarMore) handle(e *Event) {
	switch e.Name {
	case "filter":
		t.q = e.get("filters[q]")
		t.owner = e.get("filters[owner]")
		t.city = e.get("filters[city]")
	case "clear":
		t.q = ""
		t.owner = ""
		t.city = ""
	}
}

func (t *toolbarMore) view() templ.Component { return toolbarMoreView(t) }

templ toolbarRange(items []ui.SegmentedItem, value string, onChange moja.JS) {
	@ui.RangeButtons(ui.RangeButtonsProps{
		Label:    "Range",
		Items:    items,
		Value:    value,
		OnChange: onChange,
	})
}

templ toolbarExportAction() {
	@ui.Button(ui.ButtonProps{Variant: "outline", Type: "button"}) {
		Export
	}
}

templ toolbarMoreView(t *toolbarMore) {
	{{
		moreCount := 0
		if t.owner != "" {
			moreCount++
		}
		if t.city != "" {
			moreCount++
		}
		ranges := []ui.SegmentedItem{
			{Value: "7", Label: "7D"},
			{Value: "30", Label: "30D"},
		}
	}}
	<div id="example" class="p-6">
		@ui.Toolbar(ui.ToolbarProps{
			ID:        "more-toolbar",
			OnChange:  moja.Post("filter"),
			MoreCount: moreCount,
			Active:    moreCount > 0 || t.q != "",
			OnClear:   moja.Post("clear"),
			Range:     toolbarRange(ranges, "7", moja.JS{}),
			Actions:   toolbarExportAction(),
			More:      toolbarMoreFields(t.owner, t.city),
		}) {
			@ui.ToolbarSearch(ui.ToolbarSearchProps{
				ID:          "more-q",
				Name:        "filters[q]",
				Value:       t.q,
				Label:       "Search accounts",
				Placeholder: "Search accounts",
			})
		}
	</div>
}

templ toolbarMoreFields(owner, city string) {
	<div class="grid gap-2">
		@ui.Label(ui.LabelProps{For: "more-owner"}) {
			Owner
		}
		@ui.Input(ui.InputProps{Control: ui.Control{ID: "more-owner", Name: "filters[owner]", Value: owner}})
	</div>
	<div class="grid gap-2">
		@ui.Label(ui.LabelProps{For: "more-city"}) {
			City
		}
		@ui.Input(ui.InputProps{Control: ui.Control{ID: "more-city", Name: "filters[city]", Value: city}})
	</div>
}
```

## Kuhusu

Maandishi ya HTML tu. Dirisha la "vichujio zaidi" ni `dialog`, kwa hiyo ukurasa unaolitumia unahitaji `import "moja_ui/dialog"`.

```heex
<.toolbar for={@filter_form} id="account-filters" phx-change="filter" active={@filtered?}>
  <.toolbar_search name="filters[q]" value={@q} label="Tafuta akaunti" />
  <:actions><.button variant="outline">Hamisha</.button></:actions>
</.toolbar>
```

Safu haionyeshi majina ya sehemu; kila kidhibiti kina jina kwa teknolojia saidizi. `:range` ni kikundi cha vitufe baada ya vichujio, `active` huonyesha kitufe cha "Futa vichujio" kinachotuma `on_clear`, na `:actions` ni vitufe mwishoni mwa safu. `:more` ni vichujio visivyotosha kwenye safu: vinafunguka kwenye `dialog` kutoka kitufe cha "Vichujio", ndani ya fomu ileile, na `more_count` huonyeshwa kwenye kitufe.

`toolbar_search/1` ni sehemu ya utafutaji: kioo cha kukuza, sehemu ya maandishi na, ikiwa na maandishi, kitufe cha kufuta kinachotuma `on_clear`.

## Marejeo ya API

### `<.toolbar>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `any` | `—` | data ya fomu, kama kwa `Phoenix.Component.form/1`. |
| `id` (Inahitajika) | `string` | `—` | kitambulisho cha fomu. Sehemu zake huchukua vitambulisho kutoka hapa. |
| `active` | `boolean` | `false` | kama kichujio chochote kimewekwa. Kitufe cha kufuta kinaonekana hapo tu. |
| `more_count` | `integer` | `0` | vichujio vingapi vya `:more` vimewekwa, huonyeshwa kwenye kitufe cha Vichujio. |
| `on_clear` | `any` | `nil` | jina la tukio au `%JS{}` linalotumwa na kitufe cha kufuta. |
| `clear_label` | `string` | `nil` | jina la kitufe cha kufuta. Kawaida ni "Futa vichujio". |
| `target` | `any` | `nil` | `phx-target` ya `on_clear`. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye fomu: `phx-change`, na `phx-submit`, ambayo kawaida ni tukio lilelile. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | vichujio. |
| `range` |  | kikundi cha vitufe vya kipindi baada ya vichujio. |
| `actions` |  | vitufe mwishoni mwa safu. |
| `more` |  | vichujio visivyotosha kwenye safu, vinafunguka kwenye dirisha. |

### `<.toolbar_search>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | kitambulisho cha sehemu. |
| `name` (Inahitajika) | `string` | `—` | jina la sehemu. |
| `value` | `string` | `""` | maandishi ya sasa. |
| `label` (Inahitajika) | `string` | `—` | jina kwa teknolojia saidizi. Linahitajika. |
| `placeholder` | `string` | `nil` | maandishi ya kielekezi. |
| `on_clear` | `any` | `nil` | jina la tukio au `%JS{}` la kitufe cha kufuta. |
| `clear_label` | `string` | `nil` | jina la kitufe cha kufuta. Kawaida ni "Futa utafutaji". |
| `target` | `any` | `nil` | `phx-target` ya `on_clear`. |
| `class` | `any` | `nil` | madarasa ya ziada, kwenye kifungashio. |
| `rest` | `global` | `—` | sifa nyingine: `phx-debounce`, `phx-throttle`, `autocomplete`. |

## Marejeo ya API (Go)

### `ui.Toolbar`

`Toolbar(p ToolbarProps)`

Toolbar renders the filter form and its optional dialog, range, clear button and actions.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | kitambulisho cha fomu. Sehemu zake huchukua vitambulisho kutoka hapa. |
| `Active` | `bool` | kama kichujio chochote kimewekwa. Kitufe cha kufuta kinaonekana hapo tu. |
| `MoreCount` | `int` | MoreCount is the number of active filters inside More. |
| `OnChange` | `moja.JS` | OnChange is sent when any filter changes; also used for submit unless OnSubmit is set. |
| `OnSubmit` | `moja.JS` | OnSubmit overrides the submit event. |
| `OnClear` | `moja.JS` | OnClear is sent by the "Clear filters" button. |
| `ClearLabel` | `string` | jina la kitufe cha kufuta. Kawaida ni "Futa vichujio". |
| `Range` | `templ.Component` | kikundi cha vitufe vya kipindi baada ya vichujio. |
| `Actions` | `templ.Component` | vitufe mwishoni mwa safu. |
| `More` | `templ.Component` | vichujio visivyotosha kwenye safu, vinafunguka kwenye dirisha. |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ToolbarSearch`

`ToolbarSearch(p ToolbarSearchProps)`

ToolbarSearch renders a search input with a leading magnifier and a clear button when Value is non-empty.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | kitambulisho cha sehemu. |
| `Name` | `string` | jina la sehemu. |
| `Value` | `string` | maandishi ya sasa. |
| `Label` | `string` | jina kwa teknolojia saidizi. Linahitajika. |
| `Placeholder` | `string` | maandishi ya kielekezi. |
| `OnClear` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
| `ClearLabel` | `string` | jina la kitufe cha kufuta. Kawaida ni "Futa utafutaji". |
| `Class` | `string` | madarasa ya ziada, kwenye kifungashio. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: hakuna

Hakuna vitufe vyake. `Tab` huhama kati ya vidhibiti; dirisha la "Vichujio" hufuata vitufe vya `dialog`.
