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

## Installation

```bash
mix moja_ui.add data_list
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

## Keyboard

Pattern: none

No keys of its own. `Tab` moves between the item links.
