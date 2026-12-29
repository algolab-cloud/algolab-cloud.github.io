# Cell Chart

Very small charts for the cells of a table: a line, a bar with a target, a ring, a change, a score and a heat.

```elixir
defmodule MyAppWeb.CellChartBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.CellChart

  def render(assigns) do
    ~H"""
    <dl
      id={@id}
      class="grid w-full max-w-md grid-cols-[auto_1fr] items-center gap-x-8 gap-y-4 p-6 text-sm"
    >
      <dt class="text-muted-foreground">Visits</dt>
      <dd>
        <.cell_line
          points={[12, 18, 15, nil, 22, 30, 28]}
          label="Visits, last 7 days"
        />
      </dd>
      <dt class="text-muted-foreground">Budget used</dt>
      <dd><.cell_bar value={640} max={1000} /></dd>
      <dt class="text-muted-foreground">Done</dt>
      <dd><.cell_ring value={45} /></dd>
      <dt class="text-muted-foreground">Change</dt>
      <dd><.cell_change value={12.5} /></dd>
      <dt class="text-muted-foreground">Quality</dt>
      <dd><.cell_score value={4} /></dd>
      <dt class="text-muted-foreground">Orders</dt>
      <dd><.cell_heat value={1240} max={1500} /></dd>
      <dt class="text-muted-foreground">No value</dt>
      <dd><.cell_ring value={nil} /></dd>
    </dl>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add cell_chart
```

## Usage

Six small functions, one for each kind. Take the ones your table needs.

```heex
<.data_table id="campaigns" label="Campaigns" rows={@campaigns}>
  <:col :let={c} label="Campaign">{c.name}</:col>
  <:col :let={c} label="Visits"><.cell_line points={c.visits} label="Visits" /></:col>
  <:col :let={c} label="Budget used"><.cell_bar value={c.spent} max={c.budget} target={c.plan} good="under" /></:col>
  <:col :let={c} label="Done"><.cell_ring value={c.done} /></:col>
  <:col :let={c} label="Change"><.cell_change value={c.change} /></:col>
  <:col :let={c} label="Quality"><.cell_score value={c.quality} /></:col>
  <:col :let={c} label="Sales"><.cell_heat value={c.sales} max={@most} /></:col>
</.data_table>
```

They work in any cell or line of text, also without `data_table`.

## One `max` for the whole column

Give every `cell_heat` of a column the same `max`, the largest value of all rows. With a `max` of its own for each row, the grounds cannot be compared. A `max` of 0 raises for `cell_bar` and `cell_ring`.

## Say which side is good

A cost that rises is not good news: use `good="down"` on `cell_change`, and `good="under"` on `cell_bar` with a `target`. A missing value is `nil`, not 0: it shows a dash.

## Examples

### A bar with a target

The mark is the target. A bar on the wrong side of it loses its colour, and the words say it too.

```elixir
defmodule MyAppWeb.CellChartBars do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.CellChart

  def render(assigns) do
    ~H"""
    <dl
      id={@id}
      class="grid w-full max-w-md grid-cols-[auto_1fr] items-center gap-x-8 gap-y-4 p-6 text-sm"
    >
      <dt class="text-muted-foreground">Target reached</dt>
      <dd><.cell_bar value={86} max={100} target={75} tone="chart-3" /></dd>
      <dt class="text-muted-foreground">Below the target</dt>
      <dd><.cell_bar value={52} max={100} target={75} tone="chart-3" /></dd>
      <dt class="text-muted-foreground">Less is better</dt>
      <dd><.cell_bar value={52} max={100} target={75} good="under" tone="chart-3" /></dd>
      <dt class="text-muted-foreground">Your own text</dt>
      <dd><.cell_bar value={1.2} max={2} display="TZS 1.2M" tone="primary" /></dd>
    </dl>
    """
  end
end
```

### A heat table

Give every cell the same largest value, so the grounds compare.

```elixir
defmodule MyAppWeb.CellChartHeat do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.CellChart
  import MyAppWeb.Components.UI.Table

  defp hours do
    [
      {"Mon", [4, 18, 31, 12]},
      {"Tue", [6, 22, 27, 9]},
      {"Wed", [3, 25, 38, 14]},
      {"Thu", [0, 16, 29, 20]}
    ]
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-lg p-6">
      <.table label="Orders by hour" lines="none">
        <.table_header>
          <.table_row>
            <.table_head scope="col">Day</.table_head>
            <.table_head :for={hour <- ~w(08:00 11:00 14:00 17:00)} scope="col" class="text-end">
              {hour}
            </.table_head>
          </.table_row>
        </.table_header>
        <.table_body>
          <.table_row :for={{day, counts} <- hours()} class="hover:bg-transparent">
            <.table_cell>{day}</.table_cell>
            <.table_cell :for={count <- counts} class="p-1">
              <.cell_heat value={count} max={38} class="w-full" />
            </.table_cell>
          </.table_row>
        </.table_body>
      </.table>
    </div>
    """
  end
end
```

### In a plain table

They work in any cell, also without a data table.

```elixir
defmodule MyAppWeb.CellChartTable do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.CellChart
  import MyAppWeb.Components.UI.Table

  defp shops do
    [
      %{name: "Kariakoo", days: [30, 34, 31, 40, 44], change: 12, done: 91, score: 5},
      %{name: "Mwanza", days: [22, 21, 19, 18, 15], change: -8, done: 48, score: 2},
      %{name: "Arusha", days: [12, 12, 13, 12, 12], change: 0, done: 70, score: 4}
    ]
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-2xl p-6">
      <.table label="Shops">
        <.table_header>
          <.table_row>
            <.table_head scope="col">Shop</.table_head>
            <.table_head scope="col">Orders</.table_head>
            <.table_head scope="col" class="text-end">Change</.table_head>
            <.table_head scope="col">Goal</.table_head>
            <.table_head scope="col">Quality</.table_head>
          </.table_row>
        </.table_header>
        <.table_body>
          <.table_row :for={shop <- shops()}>
            <.table_cell class="font-medium">{shop.name}</.table_cell>
            <.table_cell>
              <.cell_line points={shop.days} label="Orders, last 5 days" />
            </.table_cell>
            <.table_cell class="text-end"><.cell_change value={shop.change} /></.table_cell>
            <.table_cell><.cell_bar value={shop.done} max={100} target={80} /></.table_cell>
            <.table_cell><.cell_score value={shop.score} /></.table_cell>
          </.table_row>
        </.table_body>
      </.table>
    </div>
    """
  end
end
```

## About

Markup only, no JavaScript. Each is a function of its own, because each needs
other numbers. All of them write the number as text, on the screen or for a
screen reader, so a shape or a colour never says it alone:

    <:col :let={c} label="Visits"><.cell_line points={c.visits} label="Visits, last 7 days" /></:col>
    <:col :let={c} label="Spent"><.cell_bar value={c.spent} max={c.budget} target={c.plan} /></:col>
    <:col :let={c} label="Done"><.cell_ring value={c.done} max={100} /></:col>
    <:col :let={c} label="Change"><.cell_change value={c.change} /></:col>
    <:col :let={c} label="Quality"><.cell_score value={c.quality} /></:col>
    <:col :let={c} label="Orders"><.cell_heat value={c.orders} max={@most} /></:col>

  * `cell_line` is the course of a value: a thin line that ends in a dot, with
    the last number beside it. It is the `sparkline` of `stat`.
  * `cell_bar` is a part of a whole. With `target` it is a bullet: a mark stands
    where the value should be, and the words say whether it is reached.
  * `cell_ring` is the same part as a ring, for a narrow column.
  * `cell_change` is a rise or a fall, with an arrow and a sign.
  * `cell_score` is a mark out of a few dots.
  * `cell_heat` is a number on a ground that is stronger the larger it is. Give
    every cell of the column the same `max`.

`display` is the number as you write it (`"TZS 1.2M"`). Without it a whole
number has its thousands grouped and a part of a whole is a percentage.

A `nil` value is missing: it shows a dash and no shape, not a zero.

In a table these charts have no movement at first show; a bar and a ring move to
a later value.

## API Reference

### `<.cell_line>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `points` (Required) | `list` | `—` | Numbers, with `nil` for a missing one. |
| `label` (Required) | `string` | `—` | What the line shows, for a screen reader: "Visits, last 7 days". |
| `display` | `string` | `nil` | The last number as text. |
| `show_value` | `boolean` | `true` | Writes the last number beside the line. |
| `width` | `integer` | `72` | The width of the line in px. |
| `tone` | `"chart-1" \| "chart-2" \| "chart-3" \| "chart-4" \| "chart-5" \| "primary" \| "success" \| "destructive" \| "muted"` | `"chart-1"` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.cell_bar>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `value` (Required) | `any` | `—` |  |
| `max` (Required) | `any` | `—` | The whole, above 0. |
| `target` | `any` | `nil` | Where the value should be: a mark on the bar. |
| `good` | `"over" \| "under"` | `"over"` | Which side of `target` is good: reaching it (`over`) or staying below it (`under`). |
| `display` | `string` | `nil` | The number as text. Defaults to the percentage. |
| `tone` | `"chart-1" \| "chart-2" \| "chart-3" \| "chart-4" \| "chart-5" \| "primary" \| "success" \| "destructive" \| "muted"` | `"chart-1"` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.cell_ring>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `value` (Required) | `any` | `—` |  |
| `max` | `any` | `100` | The whole, above 0. |
| `display` | `string` | `nil` | The number as text. Defaults to the percentage. |
| `tone` | `"chart-1" \| "chart-2" \| "chart-3" \| "chart-4" \| "chart-5" \| "primary" \| "success" \| "destructive" \| "muted"` | `"chart-1"` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.cell_change>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `value` (Required) | `any` | `—` | The change. Below zero is a fall. |
| `unit` | `string` | `"%"` | Written after the number. |
| `display` | `string` | `nil` | The change as text, with its sign. |
| `good` | `"up" \| "down"` | `"up"` | Which direction is good news, so the change gets the right colour. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.cell_score>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `value` (Required) | `any` | `—` |  |
| `max` | `integer` | `5` | How many dots. |
| `tone` | `"chart-1" \| "chart-2" \| "chart-3" \| "chart-4" \| "chart-5" \| "primary" \| "success" \| "destructive" \| "muted"` | `"primary"` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.cell_heat>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `value` (Required) | `any` | `—` |  |
| `max` (Required) | `any` | `—` | The largest value of the column. The strongest ground. |
| `min` | `any` | `0` | The value with no ground. |
| `display` | `string` | `nil` | The number as text. |
| `tone` | `"chart-1" \| "chart-2" \| "chart-3" \| "chart-4" \| "chart-5" \| "primary" \| "success" \| "destructive"` | `"chart-1"` | The colour of the ground. At its strongest it is a tint, so the text stays readable. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## Keyboard

Pattern: none

No keys of its own. Nothing here is focusable.
