# Data List

Orodha ya rekodi zilizopangwa kwa skrini nyembamba, yenye kichwa, thamani, jozi za ukweli na sehemu ya chini.

```elixir
defmodule MyAppWeb.DataListBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DataList

  def render(assigns) do
    ~H"""
    <div id={@id} class="max-w-md p-6">
      <.data_list id="list-boxed">
        <.data_list_item
          title="INV-1042"
          value="TZS 120,000"
          sub="2 Dec"
          patch="?id=1042"
          current
        >
          <:meta label="Customer">{"Asha"}</:meta>
          <:meta label="Channel">{"M-Pesa"}</:meta>
          <:footer_start>Paid</:footer_start>
          <:footer_end>10:42</:footer_end>
        </.data_list_item>
        <.data_list_item
          title="INV-1041"
          value="TZS 45,000"
          sub="1 Dec"
          patch="?id=1041"
        >
          <:meta label="Customer">{"Juma"}</:meta>
          <:footer_end>16:05</:footer_end>
        </.data_list_item>
      </.data_list>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ dataListBasic() {
	<div id="example" class="max-w-md p-6">
		@ui.DataList(ui.DataListProps{ID: "list-boxed"}) {
			@ui.DataListItem(ui.DataListItemProps{
				Title:   "INV-1042",
				Value:   "TZS 120,000",
				Sub:     "2 Dec",
				Patch:   "?id=1042",
				Current: true,
				Meta: []ui.DataListMeta{
					{Label: "Customer", Value: "Asha"},
					{Label: "Channel", Value: "M-Pesa"},
				},
				FooterStart: dataListText("Paid"),
				FooterEnd:   dataListText("10:42"),
			})
			@ui.DataListItem(ui.DataListItemProps{
				Title: "INV-1041",
				Value: "TZS 45,000",
				Sub:   "1 Dec",
				Patch: "?id=1041",
				Meta: []ui.DataListMeta{
					{Label: "Customer", Value: "Juma"},
				},
				FooterEnd: dataListText("16:05"),
			})
		}
	</div>
}

templ dataListText(s string) {
	{ s }
}
```

## Usakinishaji

```bash
mix moja_ui.add data_list
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.data_list id="calls">
  <.data_list_item title="Neema Kileo" value="2:14" />
</.data_list>
```

Kila kipengee kinachukua kichwa, thamani, `sub`, `:meta` na sehemu za chini.

## Muundo

```text
data_list
└─ data_list_item
```

## Ufikikaji

Kwa `navigate` au `patch` kichwa ni kiungo; mstari uliofunguliwa unawekwa `current`.

## Data list au data table

Tumia `data_list` kwa rekodi zinazosomwa moja moja, na `data_table` kulinganisha safu.

## Mifano

### Kumbukumbu ya simu

Nani alipiga, ilichukua muda gani na ikawaje.

```elixir
defmodule MyAppWeb.DataListCalls do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DataList
  import MyAppWeb.Components.UI.Badge

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md p-6">
      <.data_list id="data-list-calls">
        <.data_list_item
          title="Neema Kileo"
          value="2:14"
          sub="10 minutes ago"
        >
          <:meta label="Branch">Central</:meta>
          <:footer_start>
            <.badge variant="secondary">Answered</.badge>
          </:footer_start>
          <:footer_end>09:12</:footer_end>
        </.data_list_item>
        <.data_list_item
          title="+255 700 000 000"
          value="0:00"
          sub="1 hour ago"
        >
          <:meta label="Branch">North</:meta>
          <:footer_start>
            <.badge variant="destructive">Missed</.badge>
          </:footer_start>
          <:footer_end>08:20</:footer_end>
        </.data_list_item>
      </.data_list>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ dataListCalls() {
	<div id="example" class="w-full max-w-md p-6">
		@dataListCallItems("data-list-calls")
	</div>
}

templ dataListText(s string) {
	{ s }
}

templ dataListBadge(variant, label string) {
	@ui.Badge(ui.BadgeProps{Variant: variant}) {
		{ label }
	}
}

templ dataListCallItems(id string) {
	@ui.DataList(ui.DataListProps{ID: id}) {
		@ui.DataListItem(ui.DataListItemProps{
			Title: "Neema Kileo",
			Value: "2:14",
			Sub:   "10 minutes ago",
			Meta: []ui.DataListMeta{
				{Label: "Branch", Value: "Central"},
			},
			FooterStart: dataListBadge("secondary", "Answered"),
			FooterEnd:   dataListText("09:12"),
		})
		@ui.DataListItem(ui.DataListItemProps{
			Title: "+255 700 000 000",
			Value: "0:00",
			Sub:   "1 hour ago",
			Meta: []ui.DataListMeta{
				{Label: "Branch", Value: "North"},
			},
			FooterStart: dataListBadge("destructive", "Missed"),
			FooterEnd:   dataListText("08:20"),
		})
	}
}
```

### Wazi, bila fremu

Orodha ileile bila fremu.

```elixir
defmodule MyAppWeb.DataListOpen do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DataList

  def render(assigns) do
    ~H"""
    <div id={@id} class="max-w-md p-6">
      <.data_list id="list-open" framed={false}>
        <.data_list_item
          title="INV-1042"
          value="TZS 120,000"
          sub="2 Dec"
          patch="?id=1042"
        >
          <:meta label="Customer">{"Asha"}</:meta>
        </.data_list_item>
        <.data_list_item title="INV-1041" value="TZS 45,000" sub="1 Dec">
          <:meta label="Customer">{"Juma"}</:meta>
        </.data_list_item>
      </.data_list>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ dataListOpen() {
	<div id="example" class="max-w-md p-6">
		@ui.DataList(ui.DataListProps{ID: "list-open", Unframed: true}) {
			@ui.DataListItem(ui.DataListItemProps{
				Title: "INV-1042",
				Value: "TZS 120,000",
				Sub:   "2 Dec",
				Patch: "?id=1042",
				Meta: []ui.DataListMeta{
					{Label: "Customer", Value: "Asha"},
				},
			})
			@ui.DataListItem(ui.DataListItemProps{
				Title: "INV-1041",
				Value: "TZS 45,000",
				Sub:   "1 Dec",
				Meta: []ui.DataListMeta{
					{Label: "Customer", Value: "Juma"},
				},
			})
		}
	</div>
}
```

### Kulia kwenda kushoto

Majina yanaanzia kulia na thamani zinaishia kushoto.

```elixir
defmodule MyAppWeb.DataListRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DataList
  import MyAppWeb.Components.UI.Badge

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-md p-6">
      <.data_list id="data-list-rtl">
        <.data_list_item
          title="Neema Kileo"
          value="2:14"
          sub="10 minutes ago"
        >
          <:meta label="Branch">Central</:meta>
          <:footer_start>
            <.badge variant="secondary">Answered</.badge>
          </:footer_start>
          <:footer_end>09:12</:footer_end>
        </.data_list_item>
        <.data_list_item
          title="+255 700 000 000"
          value="0:00"
          sub="1 hour ago"
        >
          <:meta label="Branch">North</:meta>
          <:footer_start>
            <.badge variant="destructive">Missed</.badge>
          </:footer_start>
          <:footer_end>08:20</:footer_end>
        </.data_list_item>
      </.data_list>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ dataListRTL() {
	<div id="example" dir="rtl" class="w-full max-w-md p-6">
		@dataListCallItems("data-list-rtl")
	</div>
}

templ dataListText(s string) {
	{ s }
}

templ dataListBadge(variant, label string) {
	@ui.Badge(ui.BadgeProps{Variant: variant}) {
		{ label }
	}
}

templ dataListCallItems(id string) {
	@ui.DataList(ui.DataListProps{ID: id}) {
		@ui.DataListItem(ui.DataListItemProps{
			Title: "Neema Kileo",
			Value: "2:14",
			Sub:   "10 minutes ago",
			Meta: []ui.DataListMeta{
				{Label: "Branch", Value: "Central"},
			},
			FooterStart: dataListBadge("secondary", "Answered"),
			FooterEnd:   dataListText("09:12"),
		})
		@ui.DataListItem(ui.DataListItemProps{
			Title: "+255 700 000 000",
			Value: "0:00",
			Sub:   "1 hour ago",
			Meta: []ui.DataListMeta{
				{Label: "Branch", Value: "North"},
			},
			FooterStart: dataListBadge("destructive", "Missed"),
			FooterEnd:   dataListText("08:20"),
		})
	}
}
```

## Kuhusu

Maandishi ya HTML tu. Haijifichi yenyewe: iunganishe na `table`, ipe orodha `class="md:hidden"` na jedwali `max-md:hidden`. Kila kipengee kina jina na thamani mwishoni, mstari mdogo, jozi za `:meta` kwa safu mbili, sehemu ya chini yenye upande wa mwanzo na wa mwisho, na `:body` ya upana kamili. Kipengee chenye `navigate`, `patch` au `href` kina kiungo kwenye jina kinachofunika kipengee chote.

`framed` (kawaida `true`) huchora mpaka na pembe za `rounded-xl`; kwa `framed={false}` kuna mistari tu kati ya vipengee. Kwa orodha tupu, onyesha `empty`.

## Marejeo ya API

### `<.data_list>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `framed` | `boolean` | `true` | huchora mpaka. `false` ni wazi. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `<ul>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | `data_list_item`. |

### `<.data_list_item>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `title` (Inahitajika) | `string` | `—` | jina. |
| `value` | `string` | `nil` | huonyeshwa mwisho wa mstari wa jina. |
| `sub` | `string` | `nil` | mstari mdogo chini ya jina. |
| `current` | `boolean` | `false` | rekodi iliyochaguliwa. Huweka `aria-current`. |
| `navigate` | `string` | `nil` | jina linaunganisha na LiveView mpya. |
| `patch` | `string` | `nil` | jina linasasisha LiveView ya sasa. |
| `href` | `string` | `nil` | jina ni kiungo cha kawaida. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `<li>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `meta` | `label` | jina (`label`) na thamani, mbili kwa safu. |
| `footer_start` |  | upande wa mwanzo wa sehemu ya chini. |
| `footer_end` |  | upande wa mwisho wa sehemu ya chini. |
| `body` |  | yaliyomo ya upana kamili chini ya sehemu ya chini. |

## Marejeo ya API (Go)

### `ui.DataList`

`DataList(p DataListProps)`

DataList renders a stacked list of records for narrow screens.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Unframed` | `bool` | Unframed removes the outer border and rounded corners, leaving only rules between items. |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.DataListItem`

`DataListItem(p DataListItemProps)`

DataListItem renders one record in a DataList.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Title` | `string` | jina. |
| `Value` | `string` | huonyeshwa mwisho wa mstari wa jina. |
| `Sub` | `string` | mstari mdogo chini ya jina. |
| `Current` | `bool` | rekodi iliyochaguliwa. Huweka `aria-current`. |
| `Href` | `string` | jina ni kiungo cha kawaida. |
| `Patch` | `string` | Patch makes the title an htmx patch link covering the item. |
| `Meta` | `[]DataListMeta` | jina (`label`) na thamani, mbili kwa safu. |
| `FooterStart` | `templ.Component` | upande wa mwanzo wa sehemu ya chini. |
| `FooterEnd` | `templ.Component` | upande wa mwisho wa sehemu ya chini. |
| `Body` | `templ.Component` | yaliyomo ya upana kamili chini ya sehemu ya chini. |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.DataListMeta`

DataListMeta is one label/value pair inside a DataListItem.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Label` | `string` |  |
| `Value` | `string` |  |
| `Content` | `templ.Component` |  |

## Kibodi

Mtindo: hakuna

Hakuna vitufe vyake. `Tab` huhama kati ya viungo vya vipengee.
