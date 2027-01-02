# Data List

A stacked list of records for a narrow screen, with a title, a value, pairs of facts and a footer.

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

## Installation

```bash
mix moja_ui.add data_list
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.data_list id="calls">
  <.data_list_item title="Neema Kileo" value="2:14" />
</.data_list>
```

Each item takes a title, a value, `sub`, `:meta` and footer slots.

## Composition

```text
data_list
└─ data_list_item
```

## Accessibility

With `navigate` or `patch` the title is a link; the open row is marked with `current`.

## Data list or data table

Use a `data_list` for records read one by one, and a `data_table` to compare columns.

## Examples

### A call log

Who called, how long it lasted and what became of it.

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

### Open, without a box

The same list without a frame.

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

### Right to left

Titles start on the right and values end on the left.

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

## About

Markup only, no JavaScript. It does not hide itself: pair it with a `table`
and give the list `class="md:hidden"` and the table `max-md:hidden`.

Each item has a title with a value at the end, an optional line under them,
`:meta` label and value pairs in two columns, a footer with a start and an end
side, and an optional full-width `:body`. An item with `navigate`, `patch` or
`href` has a link on its title that covers the whole item.

    <.data_list class="md:hidden">
      <.data_list_item title="INV-1042" value="TZS 120,000" sub="2 Dec" patch="?id=1042">
        <:meta label="Customer">Asha</:meta>
        <:footer_start><.badge>Paid</.badge></:footer_start>
        <:footer_end>10:42</:footer_end>
      </.data_list_item>
    </.data_list>

`framed` (default `true`) draws a border and `rounded-xl` corners. With
`framed={false}` the items only have a rule between them, for an open layout.
For an empty list, show an `empty`.

## API Reference

### `<.data_list>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `framed` | `boolean` | `true` | Draws a border and `rounded-xl`. `false` is open. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | `data_list_item`s. |

### `<.data_list_item>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `title` (Required) | `string` | `—` |  |
| `value` | `string` | `nil` | Shown at the end of the title line. |
| `sub` | `string` | `nil` | A small line under the title. |
| `current` | `boolean` | `false` | The selected record. Sets `aria-current`. |
| `navigate` | `string` | `nil` | The title links to a new LiveView. |
| `patch` | `string` | `nil` | The title patches the current LiveView. |
| `href` | `string` | `nil` | The title is a plain link. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `meta` | `label` | A label and a value, two to a row. |
| `footer_start` |  |  |
| `footer_end` |  |  |
| `body` |  | Full-width content under the footer, such as an inline form. |

## API Reference (Go)

### `ui.DataList`

`DataList(p DataListProps)`

DataList renders a stacked list of records for narrow screens.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Unframed` | `bool` | Unframed removes the outer border and rounded corners, leaving only rules between items. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.DataListItem`

`DataListItem(p DataListItemProps)`

DataListItem renders one record in a DataList.

| Field | Type | Description |
| --- | --- | --- |
| `Title` | `string` |  |
| `Value` | `string` | Shown at the end of the title line. |
| `Sub` | `string` | A small line under the title. |
| `Current` | `bool` | The selected record. Sets `aria-current`. |
| `Href` | `string` | Href makes the title a plain link covering the item. |
| `Patch` | `string` | Patch makes the title an htmx patch link covering the item. |
| `Meta` | `[]DataListMeta` | A label and a value, two to a row. |
| `FooterStart` | `templ.Component` |  |
| `FooterEnd` | `templ.Component` |  |
| `Body` | `templ.Component` | Full-width content under the footer, such as an inline form. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.DataListMeta`

DataListMeta is one label/value pair inside a DataListItem.

| Field | Type | Description |
| --- | --- | --- |
| `Label` | `string` |  |
| `Value` | `string` |  |
| `Content` | `templ.Component` |  |

## Keyboard

Pattern: none

No keys of its own. `Tab` moves between the item links.
