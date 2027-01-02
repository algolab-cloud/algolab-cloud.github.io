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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ cellChartBasic() {
	<dl
		id="example"
		class="grid w-full max-w-md grid-cols-[auto_1fr] items-center gap-x-8 gap-y-4 p-6 text-sm"
	>
		<dt class="text-muted-foreground">Visits</dt>
		<dd>
			@ui.CellLine(ui.CellLineProps{
				Points: []any{12, 18, 15, nil, 22, 30, 28},
				Label:  "Visits, last 7 days",
			})
		</dd>
		<dt class="text-muted-foreground">Budget used</dt>
		<dd>@ui.CellBar(ui.CellBarProps{Value: 640, Max: 1000})</dd>
		<dt class="text-muted-foreground">Done</dt>
		<dd>@ui.CellRing(ui.CellRingProps{Value: 45})</dd>
		<dt class="text-muted-foreground">Change</dt>
		<dd>@ui.CellChange(ui.CellChangeProps{Value: 12.5})</dd>
		<dt class="text-muted-foreground">Quality</dt>
		<dd>@ui.CellScore(ui.CellScoreProps{Value: 4})</dd>
		<dt class="text-muted-foreground">Orders</dt>
		<dd>@ui.CellHeat(ui.CellHeatProps{Value: 1240, Max: 1500})</dd>
		<dt class="text-muted-foreground">No value</dt>
		<dd>@ui.CellRing(ui.CellRingProps{Value: nil})</dd>
	</dl>
}
```

## Installation

```bash
mix moja_ui.add cell_chart
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ cellChartBars() {
	<dl
		id="example"
		class="grid w-full max-w-md grid-cols-[auto_1fr] items-center gap-x-8 gap-y-4 p-6 text-sm"
	>
		<dt class="text-muted-foreground">Target reached</dt>
		<dd>@ui.CellBar(ui.CellBarProps{Value: 86, Max: 100, Target: 75, Tone: "chart-3"})</dd>
		<dt class="text-muted-foreground">Below the target</dt>
		<dd>@ui.CellBar(ui.CellBarProps{Value: 52, Max: 100, Target: 75, Tone: "chart-3"})</dd>
		<dt class="text-muted-foreground">Less is better</dt>
		<dd>@ui.CellBar(ui.CellBarProps{Value: 52, Max: 100, Target: 75, Good: "under", Tone: "chart-3"})</dd>
		<dt class="text-muted-foreground">Your own text</dt>
		<dd>@ui.CellBar(ui.CellBarProps{Value: 1.2, Max: 2, Display: "TZS 1.2M", Tone: "primary"})</dd>
	</dl>
}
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ cellChartHeat() {
	{{
		hours := []cellChartHeatRow{
			{"Mon", []int{4, 18, 31, 12}},
			{"Tue", []int{6, 22, 27, 9}},
			{"Wed", []int{3, 25, 38, 14}},
			{"Thu", []int{0, 16, 29, 20}},
		}
		cols := []string{"08:00", "11:00", "14:00", "17:00"}
	}}
	<div id="example" class="w-full max-w-lg p-6">
		@ui.Table(ui.TableProps{Label: "Orders by hour", Lines: "none"}) {
			@ui.TableHeader(ui.PartProps{}) {
				@ui.TableRow(ui.TableRowProps{}) {
					@ui.TableHead(ui.PartProps{Attrs: templ.Attributes{"scope": "col"}}) {
						Day
					}
					for _, hour := range cols {
						@ui.TableHead(ui.PartProps{Class: "text-end", Attrs: templ.Attributes{"scope": "col"}}) {
							{ hour }
						}
					}
				}
			}
			@ui.TableBody(ui.PartProps{}) {
				for _, row := range hours {
					@ui.TableRow(ui.TableRowProps{Class: "hover:bg-transparent"}) {
						@ui.TableCell(ui.PartProps{}) {
							{ row.day }
						}
						for _, count := range row.counts {
							@ui.TableCell(ui.PartProps{Class: "p-1"}) {
								@ui.CellHeat(ui.CellHeatProps{Value: count, Max: 38, Class: "w-full"})
							}
						}
					}
				}
			}
		}
	</div>
}

type cellChartHeatRow struct {
	day    string
	counts []int
}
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ cellChartTable() {
	<div id="example" class="w-full max-w-2xl p-6">
		@ui.Table(ui.TableProps{Label: "Shops"}) {
			@ui.TableHeader(ui.PartProps{}) {
				@ui.TableRow(ui.TableRowProps{}) {
					@ui.TableHead(ui.PartProps{Attrs: templ.Attributes{"scope": "col"}}) {
						Shop
					}
					@ui.TableHead(ui.PartProps{Attrs: templ.Attributes{"scope": "col"}}) {
						Orders
					}
					@ui.TableHead(ui.PartProps{Class: "text-end", Attrs: templ.Attributes{"scope": "col"}}) {
						Change
					}
					@ui.TableHead(ui.PartProps{Attrs: templ.Attributes{"scope": "col"}}) {
						Goal
					}
					@ui.TableHead(ui.PartProps{Attrs: templ.Attributes{"scope": "col"}}) {
						Quality
					}
				}
			}
			@ui.TableBody(ui.PartProps{}) {
				for _, shop := range cellChartShops {
					@ui.TableRow(ui.TableRowProps{}) {
						@ui.TableCell(ui.PartProps{Class: "font-medium"}) {
							{ shop.name }
						}
						@ui.TableCell(ui.PartProps{}) {
							@ui.CellLine(ui.CellLineProps{Points: shop.days, Label: "Orders, last 5 days"})
						}
						@ui.TableCell(ui.PartProps{Class: "text-end"}) {
							@ui.CellChange(ui.CellChangeProps{Value: shop.change})
						}
						@ui.TableCell(ui.PartProps{}) {
							@ui.CellBar(ui.CellBarProps{Value: shop.done, Max: 100, Target: 80})
						}
						@ui.TableCell(ui.PartProps{}) {
							@ui.CellScore(ui.CellScoreProps{Value: shop.score})
						}
					}
				}
			}
		}
	</div>
}

type cellChartShop struct {
	name   string
	days   []any
	change int
	done   int
	score  int
}

var cellChartShops = []cellChartShop{
	{name: "Kariakoo", days: []any{30, 34, 31, 40, 44}, change: 12, done: 91, score: 5},
	{name: "Mwanza", days: []any{22, 21, 19, 18, 15}, change: -8, done: 48, score: 2},
	{name: "Arusha", days: []any{12, 12, 13, 12, 12}, change: 0, done: 70, score: 4},
}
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

## API Reference (Go)

### `ui.CellLine`

`CellLine(p CellLineProps)`

CellLine renders a small inline line chart with the last value beside it.

| Field | Type | Description |
| --- | --- | --- |
| `Points` | `[]any` |  |
| `Label` | `string` | What the line shows, for a screen reader: "Visits, last 7 days". |
| `Display` | `string` | The last number as text. |
| `HideValue` | `bool` |  |
| `Width` | `int` | Width in px. Defaults to 72. |
| `Tone` | `string` | chart-1 (default) through chart-5, primary, success, destructive, muted. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.CellBar`

`CellBar(p CellBarProps)`

CellBar renders a part of a whole as a bar, with an optional target mark.

| Field | Type | Description |
| --- | --- | --- |
| `Value` | `any` |  |
| `Max` | `any` | The whole, above 0. |
| `Target` | `any` | Where the value should be: a mark on the bar. |
| `Good` | `string` | over (default) or under. |
| `Display` | `string` | The number as text. Defaults to the percentage. |
| `Tone` | `string` |  |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.CellRing`

`CellRing(p CellRingProps)`

CellRing renders a part of a whole as a small ring.

| Field | Type | Description |
| --- | --- | --- |
| `Value` | `any` |  |
| `Max` | `any` | Max defaults to 100 when nil. |
| `Display` | `string` | The number as text. Defaults to the percentage. |
| `Tone` | `string` |  |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.CellChange`

`CellChange(p CellChangeProps)`

CellChange renders a rise, fall or flat value with an arrow and sign.

| Field | Type | Description |
| --- | --- | --- |
| `Value` | `any` | The change. Below zero is a fall. |
| `Unit` | `string` | Unit written after the number. Defaults to "%" unless NoUnit is true. |
| `NoUnit` | `bool` |  |
| `Display` | `string` | The change as text, with its sign. |
| `Good` | `string` | up (default) or down. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.CellScore`

`CellScore(p CellScoreProps)`

CellScore renders a mark out of a few dots with screen-reader text.

| Field | Type | Description |
| --- | --- | --- |
| `Value` | `any` |  |
| `Max` | `int` | Max is the number of dots. Defaults to 5. |
| `Tone` | `string` |  |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.CellHeat`

`CellHeat(p CellHeatProps)`

CellHeat renders a number on a ground whose tint grows with its value.

| Field | Type | Description |
| --- | --- | --- |
| `Value` | `any` |  |
| `Max` | `any` | The largest value of the column. The strongest ground. |
| `Min` | `any` | Min defaults to 0 when nil. |
| `Display` | `string` | The number as text. |
| `Tone` | `string` | chart-1 (default) through chart-5, primary, success, destructive. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: none

No keys of its own. Nothing here is focusable.
