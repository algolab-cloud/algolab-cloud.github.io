# Bar List

A ranked list of horizontal bars with the value and the share of each row, open by default.

```elixir
defmodule MyAppWeb.BarListBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.BarList

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.bar_list
        id={"#{@id}-list"}
        title="Who answered today"
        note="Calls"
        items={[
          %{label: "AI assistant", value: 42, tone: "primary"},
          %{label: "Neema Mushi", value: 31},
          %{label: "Juma Salim", value: 18},
          %{label: "Asha Komba", value: 9}
        ]}
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ barListBasic() {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.BarList(ui.BarListProps{
			ID:    "example-list",
			Title: "Who answered today",
			Note:  "Calls",
			Items: []ui.BarListItem{
				{Label: "AI assistant", Value: new(42.0), Tone: "primary"},
				{Label: "Neema Mushi", Value: new(31.0)},
				{Label: "Juma Salim", Value: new(18.0)},
				{Label: "Asha Komba", Value: new(9.0)},
			},
		})
	</div>
}
```

## Installation

```bash
mix moja_ui.add bar_list
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.bar_list
  id="channels"
  title="Calls by channel"
  items={[%{label: "Phone", value: 18}, %{label: "Web", value: 7}]}
/>
```

Each item takes `:label`, `:value`, and optionally `:display` and `:tone`.

## Accessibility

The title names the list and every row carries its value and share as text; the bars are decoration.

## Bar list or chart

Use `bar_list` for a ranking of a few named things. Use `chart` for trends over time.

## Examples

### Framed, with text values

A bordered list whose values are written as money.

```elixir
defmodule MyAppWeb.BarListFramed do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.BarList

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.bar_list
        id={"#{@id}-list"}
        framed
        title="Revenue by line"
        items={[
          %{label: "Support", value: 1_200_000, display: "TZS 1.2M"},
          %{label: "Sales", value: 800_000, display: "TZS 0.8M"},
          %{label: "Billing", value: 300_000, display: "TZS 0.3M"}
        ]}
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ barListFramed() {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.BarList(ui.BarListProps{
			ID:     "example-list",
			Framed: true,
			Title:  "Revenue by line",
			Items: []ui.BarListItem{
				{Label: "Support", Value: new(1200000.0), Display: "TZS 1.2M"},
				{Label: "Sales", Value: new(800000.0), Display: "TZS 0.8M"},
				{Label: "Billing", Value: new(300000.0), Display: "TZS 0.3M"},
			},
		})
	</div>
}
```

### Updated by the server

Each press adds a call on the server, and the bars move to their new shares.

```elixir
defmodule MyAppWeb.BarListLive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.BarList
  import MyAppWeb.Components.UI.Button

  def mount(socket), do: {:ok, assign(socket, tick: 0, phone: 18)}

  def handle_event("call", _params, socket), do: {:noreply, update(socket, :phone, &(&1 + 1))}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-xl flex-col gap-4 p-6">
      <.bar_list
        id="bar-list-live"
        title="Calls by channel"
        items={[
          %{label: "Phone", value: @phone, tone: "chart-1"},
          %{label: "App", value: 12, tone: "chart-2"},
          %{label: "Web", value: 7, tone: "chart-3"}
        ]}
      />
      <.button variant="outline" size="sm" class="self-start" phx-click="call" phx-target={@myself}>
        Add a phone call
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

func openBarListLive() Example { return &barListLive{phone: 18} }

type barListLive struct {
	phone int
}

func (b *barListLive) handle(e *Event) {
	if e.Name == "call" {
		b.phone++
	}
}

templ (b *barListLive) view() {
	<div id="example" class="flex w-full max-w-xl flex-col gap-4 p-6">
		@ui.BarList(ui.BarListProps{
			ID:    "bar-list-live",
			Title: "Calls by channel",
			Items: []ui.BarListItem{
				{Label: "Phone", Value: new(float64(b.phone)), Tone: "chart-1"},
				{Label: "App", Value: new(12.0), Tone: "chart-2"},
				{Label: "Web", Value: new(7.0), Tone: "chart-3"},
			},
		})
		@ui.Button(ui.ButtonProps{
			Variant: "outline",
			Size:    "sm",
			Class:   "self-start",
			Attrs:   moja.OnClick(moja.Post("call")),
		}) {
			Add a phone call
		}
	</div>
}
```

### No data

What shows when there is nothing to rank.

```elixir
defmodule MyAppWeb.BarListEmpty do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.BarList

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.bar_list id={"#{@id}-list"} title="Call topics" items={[]} />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ barListEmpty() {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.BarList(ui.BarListProps{
			ID:    "example-list",
			Title: "Call topics",
		})
	</div>
}
```

### Movement under the pointer

The other bars step back while you read one.

```elixir
defmodule MyAppWeb.BarListHover do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.BarList

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.bar_list
        id={"#{@id}-list"}
        hover="dim"
        title="Who answered today"
        note="Calls"
        items={[
          %{label: "AI assistant", value: 42, tone: "primary"},
          %{label: "Neema Mushi", value: 31},
          %{label: "Juma Salim", value: 18},
          %{label: "Asha Komba", value: 9}
        ]}
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ barListHover() {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.BarList(ui.BarListProps{
			ID:    "example-list",
			Hover: "dim",
			Title: "Who answered today",
			Note:  "Calls",
			Items: []ui.BarListItem{
				{Label: "AI assistant", Value: new(42.0), Tone: "primary"},
				{Label: "Neema Mushi", Value: new(31.0)},
				{Label: "Juma Salim", Value: new(18.0)},
				{Label: "Asha Komba", Value: new(9.0)},
			},
		})
	</div>
}
```

### Right to left

Bars grow from the right.

```elixir
defmodule MyAppWeb.BarListRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.BarList

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-xl p-6">
      <.bar_list
        id="bar-list-rtl"
        title="Top pages"
        items={[
          %{label: "Prices", value: 120},
          %{label: "Contact", value: 74},
          %{label: "Help", value: 33}
        ]}
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ barListRTL() {
	<div id="example" dir="rtl" class="w-full max-w-xl p-6">
		@ui.BarList(ui.BarListProps{
			ID:    "bar-list-rtl",
			Title: "Top pages",
			Items: []ui.BarListItem{
				{Label: "Prices", Value: new(120.0)},
				{Label: "Contact", Value: new(74.0)},
				{Label: "Help", Value: new(33.0)},
			},
		})
	</div>
}
```

## About

Markup only, no JavaScript. Open by default (no frame); `framed` draws a
border around it. The tracks are `rounded-full`, the figures are in tabular
numbers, and the widest bar is the largest value.

    <.bar_list
      id="who-answered"
      title="Who answered today"
      note="Calls"
      items={[
        %{label: "Neema Mushi", value: 3},
        %{label: "AI assistant", value: 5, tone: "primary", display: "5 calls"}
      ]}
    />

Each item is a map with `:label` and `:value` (a number), and optionally
`:display` (the value as text, such as "TZS 1.2M") and `:tone` (`"chart-1"`
to `"chart-5"`, or `"primary"`). The share is the value's part of the sum of
all values above zero. A `nil` value is missing: it shows a dash, not a zero.
A value below zero keeps its number but has no bar and no share. With no items, `empty` is shown in place of the list.

`hover="dim"` lets the other bars step back while the pointer is on a row. The words stay
as they are.

`title` is the heading and also the list's accessible name. The bars are
decorative: the value and the share are in the text beside them.

## API Reference

### `<.bar_list>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `title` (Required) | `string` | `—` | The heading, also the list's accessible name. |
| `note` | `string` | `nil` | Text at the end of the heading, such as the unit. |
| `items` (Required) | `list` | `—` | Maps of `:label`, `:value`, and optionally `:display` and `:tone`. |
| `show_share` | `boolean` | `true` | Show each row's share of the total. |
| `framed` | `boolean` | `false` | Draw a border around the list. |
| `empty` | `string` | `nil` | Shown when there are no items. Defaults to "No data". |
| `class` | `any` | `nil` |  |
| `animate` | `boolean` | `false` | The bars fill from nothing when the list first shows. A later change always moves. |
| `hover` | `"none" \| "dim"` | `"none"` | `dim`: the other bars step back while the pointer is on a row. |
| `rest` | `global` | `—` |  |

## API Reference (Go)

### `ui.BarList`

`BarList(p BarListProps)`

BarList renders a ranked list of horizontal bars with values and shares.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Title` | `string` | The heading, also the list's accessible name. |
| `Note` | `string` | Text at the end of the heading, such as the unit. |
| `Items` | `[]BarListItem` |  |
| `HideShare` | `bool` | HideShare hides each row's share percentage. |
| `Framed` | `bool` | Framed draws a border around the list. |
| `Empty` | `string` | Empty is shown when Items is empty. Defaults to the translated "No data". |
| `Animate` | `bool` | Animate fills the bars from zero when first shown. |
| `Hover` | `string` | none (default) or dim. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.BarListItem`

BarListItem is one row in a BarList.

| Field | Type | Description |
| --- | --- | --- |
| `Label` | `string` |  |
| `Value` | `*float64` | Value is the numeric figure. Nil means missing (shown as an em dash). |
| `Display` | `string` | Display overrides the formatted Value text (e.g. "TZS 1.2M"). |
| `Tone` | `string` | chart-1 (default), chart-2, chart-3, chart-4, chart-5 or primary. |

## Keyboard

Pattern: none

No keys of its own. Nothing here is focusable.
