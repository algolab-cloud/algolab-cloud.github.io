# Bar List

Orodha ya paa za mlalo zilizopangwa kwa cheo, zenye thamani na sehemu ya kila safu, wazi kwa kawaida.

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

## Usakinishaji

```bash
mix moja_ui.add bar_list
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.bar_list
  id="channels"
  title="Simu kwa njia"
  items={[%{label: "Simu", value: 18}, %{label: "Wavuti", value: 7}]}
/>
```

Kila kipengee kinachukua `:label`, `:value`, na kwa hiari `:display` na `:tone`.

## Ufikikaji

Kichwa kinaipa orodha jina na kila mstari una thamani na sehemu yake kama maandishi; pau ni mapambo.

## Bar list au chati

Tumia `bar_list` kupanga vitu vichache vyenye majina. Tumia `chart` kwa mwenendo wa muda.

## Mifano

### Yenye fremu, thamani za maandishi

Orodha yenye mpaka ambayo thamani zake zimeandikwa kama pesa.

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

### Imesasishwa na seva

Kila bonyezo huongeza simu kwenye seva, na pau zinahamia sehemu zake mpya.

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

### Hakuna data

Kinachoonekana wakati hakuna cha kupanga.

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

### Mwendo chini ya kielekezi

Pau nyingine zinafifia unaposoma moja.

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

### Kulia kwenda kushoto

Pau zinaanzia kulia.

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

## Kuhusu

HTML tu, hakuna JavaScript. Wazi kwa kawaida (bila fremu); `framed` huchora mpaka. Njia ni `rounded-full`, nambari ni za upana sawa, na paa pana zaidi ni thamani kubwa zaidi.

```heex
<.bar_list
  id="who-answered"
  title="Nani alipokea leo"
  note="Simu"
  items={[
    %{label: "Neema Mushi", value: 3},
    %{label: "Msaidizi wa AI", value: 5, tone: "primary", display: "simu 5"}
  ]}
/>
```

Kila kipengele ni ramani yenye `:label` na `:value` (nambari), na hiari `:display` (thamani kama maandishi, mfano "TZS 1.2M") na `:tone` (`"chart-1"` hadi `"chart-5"`, au `"primary"`). Sehemu ni sehemu ya thamani katika jumla ya thamani zote. Bila vipengele, `empty` huonyeshwa badala ya orodha.

`title` ni kichwa na pia jina la orodha kwa teknolojia saidizi. Paa ni pambo: thamani na sehemu ziko kwenye maandishi kando yake.

`hover="dim"` hufifisha pau nyingine kielekezi kikiwa kwenye mstari. Maneno yanabaki kama yalivyo.

## Marejeo ya API

### `<.bar_list>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `title` (Inahitajika) | `string` | `—` | The heading, also the list's accessible name. |
| `note` | `string` | `nil` | Text at the end of the heading, such as the unit. |
| `items` (Inahitajika) | `list` | `—` | Maps of `:label`, `:value`, and optionally `:display` and `:tone`. |
| `show_share` | `boolean` | `true` | Show each row's share of the total. |
| `framed` | `boolean` | `false` | Draw a border around the list. |
| `empty` | `string` | `nil` | Shown when there are no items. Defaults to "No data". |
| `class` | `any` | `nil` |  |
| `animate` | `boolean` | `false` | pau zinajaa kutoka mwanzo orodha inapoonekana mara ya kwanza. |
| `hover` | `"none" \| "dim"` | `"none"` | `none` au `dim`: pau nyingine zinafifia kielekezi kikiwa kwenye mstari. |
| `rest` | `global` | `—` |  |

## Marejeo ya API (Go)

### `ui.BarList`

`BarList(p BarListProps)`

BarList renders a ranked list of horizontal bars with values and shares.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Title` | `string` | The heading, also the list's accessible name. |
| `Note` | `string` | Text at the end of the heading, such as the unit. |
| `Items` | `[]BarListItem` |  |
| `HideShare` | `bool` | HideShare hides each row's share percentage. |
| `Framed` | `bool` | Draw a border around the list. |
| `Empty` | `string` | Shown when there are no items. Defaults to "No data". |
| `Animate` | `bool` | pau zinajaa kutoka mwanzo orodha inapoonekana mara ya kwanza. |
| `Hover` | `string` | none (default) or dim. |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.BarListItem`

BarListItem is one row in a BarList.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Label` | `string` |  |
| `Value` | `*float64` | Value is the numeric figure. Nil means missing (shown as an em dash). |
| `Display` | `string` | Display overrides the formatted Value text (e.g. "TZS 1.2M"). |
| `Tone` | `string` | chart-1 (default), chart-2, chart-3, chart-4, chart-5 or primary. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Hakuna chochote hapa kinachopata kitovu.
