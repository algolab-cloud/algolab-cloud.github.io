# Filter Chip

A button that shows one filter and its value, and the list of filters in force as removable chips.

```elixir
defmodule MyAppWeb.FilterChipBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FilterChip

  def mount(socket), do: {:ok, assign(socket, tick: 0, status: nil)}

  def handle_event("toggle", _params, socket) do
    {:noreply, assign(socket, :status, if(socket.assigns.status, do: nil, else: "Paid"))}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-2 p-6">
      <.filter_chip
        id="chip-status"
        label="Status"
        value={@status && "Paid"}
        active={@status != nil}
        phx-click="toggle"
        phx-target={@myself}
      />
      <.filter_chip id="chip-date" label="Date range" />
      <.filter_chip id="chip-off" label="Disabled" disabled />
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

func openFilterChipBasic() Example { return &filterChipBasic{} }

type filterChipBasic struct{ status string }

func (f *filterChipBasic) handle(e *Event) {
	if e.Name == "toggle" {
		if f.status != "" {
			f.status = ""
		} else {
			f.status = "Paid"
		}
	}
}

templ (f *filterChipBasic) view() {
	{{ value := "" }}
	if f.status != "" {
		{{ value = "Paid" }}
	}
	<div id="example" class="flex flex-wrap items-center gap-2 p-6">
		@ui.FilterChip(ui.FilterChipProps{
			ID:     "chip-status",
			Label:  "Status",
			Value:  value,
			Active: f.status != "",
			Attrs:  moja.OnClick(moja.Post("toggle")),
		})
		@ui.FilterChip(ui.FilterChipProps{ID: "chip-date", Label: "Date range"})
		@ui.FilterChip(ui.FilterChipProps{ID: "chip-off", Label: "Disabled", Disabled: true})
	</div>
}
```

## Installation

```bash
mix moja_ui.add filter_chip
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.filter_chip id="status" label="Status" value="Paid" active />
```

`active_filters` lists the filters in force with a way to clear them.

## Accessibility

The chip says its name and value, so the active state does not rest on colour.

## Examples

### Quick filters

A row of chips that switch filters on and off.

```elixir
defmodule MyAppWeb.FilterChipToggles do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FilterChip

  def mount(socket), do: {:ok, assign(socket, tick: 0, on: ["missed"])}

  def handle_event("toggle", %{"key" => key}, socket) do
    on = socket.assigns.on
    {:noreply, assign(socket, :on, if(key in on, do: List.delete(on, key), else: [key | on]))}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-2 p-6">
      <.filter_chip
        :for={
          {key, label} <- [
            {"missed", "Missed"},
            {"mine", "Mine"},
            {"today", "Today"}
          ]
        }
        id={"chip-toggle-" <> key}
        label={label}
        active={key in @on}
        phx-click="toggle"
        phx-value-key={key}
        phx-target={@myself}
      />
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

func openFilterChipToggles() Example { return &filterChipToggles{on: map[string]bool{"missed": true}} }

type filterChipToggles struct{ on map[string]bool }

func (f *filterChipToggles) handle(e *Event) {
	if e.Name == "toggle" {
		key := e.get("key")
		if f.on[key] {
			delete(f.on, key)
		} else if key != "" {
			f.on[key] = true
		}
	}
}

templ (f *filterChipToggles) view() {
	{{
		items := []struct{ key, label string }{
			{"missed", "Missed"},
			{"mine", "Mine"},
			{"today", "Today"},
		}
	}}
	<div id="example" class="flex flex-wrap items-center gap-2 p-6">
		for _, item := range items {
			@ui.FilterChip(ui.FilterChipProps{
				ID:     "chip-toggle-" + item.key,
				Label:  item.label,
				Active: f.on[item.key],
				Attrs:  moja.Attrs(moja.OnClick(moja.Post("toggle")), templ.Attributes{"phx-value-key": item.key}),
			})
		}
	</div>
}
```

### Filters in force

The filters in force, each with a way to remove it.

```elixir
defmodule MyAppWeb.FilterChipActiveFilters do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FilterChip

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.active_filters
        id="active-filters"
        count={42}
        noun="calls"
        filters={[
          {"Status", "Missed", "?status=missed"},
          {"Phone line", "Sales", "?line=sales"}
        ]}
        clear_path="?"
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ filterChipActiveFilters() {
	<div id="example" class="p-6">
		@ui.ActiveFilters(ui.ActiveFiltersProps{
			ID:        "active-filters",
			Count:     new(42),
			Noun:      "calls",
			ClearPath: "?",
			Filters: []ui.ActiveFilter{
				{Label: "Status", Value: "Missed", Path: "?status=missed"},
				{Label: "Phone line", Value: "Sales", Path: "?line=sales"},
			},
		})
	</div>
}
```

### Right to left

Chips run from the right.

```elixir
defmodule MyAppWeb.FilterChipRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FilterChip

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="flex flex-wrap items-center gap-2 p-6">
      <.filter_chip
        id="chip-rtl-status"
        label="Status"
        value="Paid"
        active
      />
      <.filter_chip id="chip-rtl-branch" label="Branch" />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ filterChipRtl() {
	<div id="example" dir="rtl" class="flex flex-wrap items-center gap-2 p-6">
		@ui.FilterChip(ui.FilterChipProps{
			ID:     "chip-rtl-status",
			Label:  "Status",
			Value:  "Paid",
			Active: true,
		})
		@ui.FilterChip(ui.FilterChipProps{ID: "chip-rtl-branch", Label: "Branch"})
	</div>
}
```

## About

Markup only, no JavaScript. `filter_chip/1` is a control, so it is a
`rounded-md` button like the others and not a pill. It has a label, the
current value when there is one and a chevron; `active` gives it the selected
look. It does not open anything itself: wire it with `phx-click`, or put it in
a `dropdown_menu_trigger`, and pass `aria-expanded` and `aria-haspopup` in
`rest`.

    <.filter_chip label="Status" value="Successful" active phx-click="open_status" />

`active_filters/1` lists the filters in force as removable chips, with the number
of results and a clear link. `filters` is `[{label, value, path}]`; each chip
patches to `path`, the URL without that filter. It renders nothing when no filter
is set and no `count` is given.

    <.active_filters id="calls-filters" count={42} filters={[{"Status", "Missed", "?"}]}
      clear_path="?" />

## API Reference

### `<.filter_chip>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `label` (Required) | `string` | `—` | The filter's name. |
| `value` | `string` | `nil` | The chosen value, shown after the label. |
| `active` | `boolean` | `false` | A filter is set: the selected look. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the button: `phx-click`, `aria-expanded`, `aria-haspopup`. |

### `<.active_filters>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` |  |
| `filters` | `list` | `[]` | `{label, value, path}` for each filter. Each chip patches to `path`. |
| `clear_path` | `string` | `nil` | Where the Clear filters link patches to. |
| `count` | `integer` | `nil` | The number of results. |
| `noun` | `string` | `nil` | What is counted. Defaults to the translated "results". |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## API Reference (Go)

### `ui.FilterChip`

`FilterChip(p FilterChipProps)`

FilterChip renders one filter as a button.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Label` | `string` | The filter's name. |
| `Value` | `string` | The chosen value, shown after the label. |
| `Active` | `bool` | A filter is set: the selected look. |
| `Disabled` | `bool` | Whether it is switched off. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ActiveFilters`

`ActiveFilters(p ActiveFiltersProps)`

ActiveFilters renders the filters in force, or nothing when Filters is empty and Count is nil.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Filters` | `[]ActiveFilter` |  |
| `ClearPath` | `string` |  |
| `Count` | `*int` | The number of results. |
| `Noun` | `string` | Noun is what is counted; defaults to translated "results". |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ActiveFilter`

ActiveFilter is one active filter chip in ActiveFilters.

| Field | Type | Description |
| --- | --- | --- |
| `Label` | `string` |  |
| `Value` | `string` |  |
| `Path` | `string` |  |

## Keyboard

Pattern: none

No keys of its own. `Tab` moves between the chips, `Enter` and `Space` press one.
