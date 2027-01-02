# Time Chart

A stacked-column chart over time drawn on the server, with a limit line and a hidden table for screen readers.

```elixir
defmodule MyAppWeb.TimeChartCallsByHour do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.TimeChart

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-3xl p-6">
      <.time_chart
        id={"#{@id}-chart"}
        title="Today's calls by hour"
        x_label="Hour"
        every={2}
        note="Calls"
        series={[
          %{name: "Staff", color: "chart-1"},
          %{name: "AI", color: "chart-3"},
          %{name: "Missed", color: "destructive", hatch: true}
        ]}
        data={[
          %{label: "08", values: [2, 1, 0]},
          %{label: "09", values: [5, 3, 1]},
          %{label: "10", values: [7, 5, 2]},
          %{label: "11", values: [6, 6, 1]},
          %{label: "12", values: [4, 4, 3]},
          %{label: "13", values: [3, 5, 2]},
          %{label: "14", values: [6, 7, 1]},
          %{label: "15", values: [8, 6, 0]},
          %{label: "16", values: [5, 4, 1]},
          %{label: "17", values: [2, 3, 0]}
        ]}
        cap={%{value: 16, label: "16 channels"}}
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ timeChartCallsByHour() {
	<div id="example" class="w-full max-w-3xl p-6">
		@ui.TimeChart(ui.TimeChartProps{
			ID:     "example-chart",
			Title:  "Today's calls by hour",
			XLabel: "Hour",
			Every:  2,
			Note:   "Calls",
			Series: []ui.TimeChartSeries{
				{Name: "Staff", Color: "chart-1"},
				{Name: "AI", Color: "chart-3"},
				{Name: "Missed", Color: "destructive", Hatch: true},
			},
			Data: []ui.TimeChartColumn{
				{Label: "08", Values: timeChartNums(2, 1, 0)},
				{Label: "09", Values: timeChartNums(5, 3, 1)},
				{Label: "10", Values: timeChartNums(7, 5, 2)},
				{Label: "11", Values: timeChartNums(6, 6, 1)},
				{Label: "12", Values: timeChartNums(4, 4, 3)},
				{Label: "13", Values: timeChartNums(3, 5, 2)},
				{Label: "14", Values: timeChartNums(6, 7, 1)},
				{Label: "15", Values: timeChartNums(8, 6, 0)},
				{Label: "16", Values: timeChartNums(5, 4, 1)},
				{Label: "17", Values: timeChartNums(2, 3, 0)},
			},
			Cap: &ui.TimeChartCap{Value: 16, Label: "16 channels"},
		})
	</div>
}

func timeChartNums(vals ...float64) []*float64 {
	out := make([]*float64, len(vals))
	for i, v := range vals {
		out[i] = new(v)
	}
	return out
}
```

## Installation

```bash
mix moja_ui.add time_chart
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.time_chart
  id="orders"
  title="Orders this week"
  series={[%{name: "Orders", color: "chart-1"}]}
  data={[%{label: "Mon", values: [4]}, %{label: "Tue", values: [7]}]}
/>
```

Each row of `data` has one value for each series, in order.

## Which chart

`time_chart/1` is for counts over time with no chart library. For lines, areas and pies see `chart/1`.

## Examples

### One series, framed

One series in a frame.

```elixir
defmodule MyAppWeb.TimeChartSingleSeries do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.TimeChart

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.time_chart
        id={"#{@id}-chart"}
        framed
        height={140}
        title="New customers this week"
        x_label="Day"
        series={[%{name: "Customers", color: "chart-1"}]}
        data={[
          %{label: "Mon", values: [12]},
          %{label: "Tue", values: [18]},
          %{label: "Wed", values: [9]},
          %{label: "Thu", values: [22]},
          %{label: "Fri", values: [27]},
          %{label: "Sat", values: [14]},
          %{label: "Sun", values: [6]}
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

templ timeChartSingleSeries() {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.TimeChart(ui.TimeChartProps{
			ID:     "example-chart",
			Framed: true,
			Height: 140,
			Title:  "New customers this week",
			XLabel: "Day",
			Series: []ui.TimeChartSeries{
				{Name: "Customers", Color: "chart-1"},
			},
			Data: []ui.TimeChartColumn{
				{Label: "Mon", Values: timeChartNums(12)},
				{Label: "Tue", Values: timeChartNums(18)},
				{Label: "Wed", Values: timeChartNums(9)},
				{Label: "Thu", Values: timeChartNums(22)},
				{Label: "Fri", Values: timeChartNums(27)},
				{Label: "Sat", Values: timeChartNums(14)},
				{Label: "Sun", Values: timeChartNums(6)},
			},
		})
	</div>
}

func timeChartNums(vals ...float64) []*float64 {
	out := make([]*float64, len(vals))
	for i, v := range vals {
		out[i] = new(v)
	}
	return out
}
```

### Quiet days

Days with nothing keep their place, so the axis stays honest.

```elixir
defmodule MyAppWeb.TimeChartEmptyDays do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.TimeChart

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl">
      <.time_chart
        id={"#{@id}-chart"}
        title="Orders in two weeks"
        x_label="Day"
        every={2}
        series={[%{name: "Orders", color: "chart-2"}]}
        data={
          for {n, day} <- Enum.with_index([4, 7, 3, 0, 0, 9, 6, 8, 5, 0, 0, 11, 7, 4], 1),
              do: %{label: to_string(day), values: [n]}
        }
      />
    </div>
    """
  end
end
```

```templ
package main

import (
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ timeChartEmptyDays() {
	<div id="example" class="w-full max-w-xl">
		@ui.TimeChart(ui.TimeChartProps{
			ID:     "example-chart",
			Title:  "Orders in two weeks",
			XLabel: "Day",
			Every:  2,
			Series: []ui.TimeChartSeries{
				{Name: "Orders", Color: "chart-2"},
			},
			Data: timeChartEmptyDaysData(),
		})
	</div>
}

func timeChartNums(vals ...float64) []*float64 {
	out := make([]*float64, len(vals))
	for i, v := range vals {
		out[i] = new(v)
	}
	return out
}

func timeChartEmptyDaysData() []ui.TimeChartColumn {
	counts := []float64{4, 7, 3, 0, 0, 9, 6, 8, 5, 0, 0, 11, 7, 4}
	out := make([]ui.TimeChartColumn, len(counts))
	for i, n := range counts {
		out[i] = ui.TimeChartColumn{Label: strconv.Itoa(i + 1), Values: timeChartNums(n)}
	}
	return out
}
```

### A panel on hover

The columns grow when the chart first shows. Rest the pointer on one to read it.

```elixir
defmodule MyAppWeb.TimeChartHover do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.TimeChart

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.time_chart
        id={"#{@id}-chart"}
        animate
        values="hover"
        hover="dim"
        title="Today's calls by hour"
        x_label="Hour"
        every={2}
        series={[
          %{name: "Staff", color: "chart-1"},
          %{name: "Missed", color: "chart-2", hatch: true}
        ]}
        data={
          for {staff, missed, i} <- [
                {2, 1, 8},
                {5, 0, 9},
                {9, 2, 10},
                {12, 3, 11},
                {7, 1, 12},
                {4, 0, 13},
                {8, 2, 14},
                {11, 1, 15},
                {6, 1, 16},
                {3, 0, 17}
              ],
              do: %{label: String.pad_leading("#{i}", 2, "0"), values: [staff, missed]}
        }
      />
    </div>
    """
  end
end
```

```templ
package main

import (
	"fmt"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ timeChartHover() {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.TimeChart(ui.TimeChartProps{
			ID:      "example-chart",
			Animate: true,
			Values:  "hover",
			Hover:   "dim",
			Title:   "Today's calls by hour",
			XLabel:  "Hour",
			Every:   2,
			Series: []ui.TimeChartSeries{
				{Name: "Staff", Color: "chart-1"},
				{Name: "Missed", Color: "chart-2", Hatch: true},
			},
			Data: timeChartHoverData(),
		})
	</div>
}

func timeChartNums(vals ...float64) []*float64 {
	out := make([]*float64, len(vals))
	for i, v := range vals {
		out[i] = new(v)
	}
	return out
}

func timeChartHoverData() []ui.TimeChartColumn {
	rows := [][3]int{
		{2, 1, 8},
		{5, 0, 9},
		{9, 2, 10},
		{12, 3, 11},
		{7, 1, 12},
		{4, 0, 13},
		{8, 2, 14},
		{11, 1, 15},
		{6, 1, 16},
		{3, 0, 17},
	}
	out := make([]ui.TimeChartColumn, len(rows))
	for i, r := range rows {
		out[i] = ui.TimeChartColumn{
			Label:  fmt.Sprintf("%02d", r[2]),
			Values: timeChartNums(float64(r[0]), float64(r[1])),
		}
	}
	return out
}
```

### A total on every column

For a chart with few columns, the total stands on each.

```elixir
defmodule MyAppWeb.TimeChartTotals do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.TimeChart

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md p-6">
      <.time_chart
        id={"#{@id}-chart"}
        animate
        framed
        values="totals"
        height={150}
        max={32}
        title="New customers this week"
        x_label="Day"
        series={[%{name: "Customers", color: "chart-3"}]}
        data={[
          %{label: "Mon", values: [12]},
          %{label: "Tue", values: [18]},
          %{label: "Wed", values: [9]},
          %{label: "Thu", values: [22]},
          %{label: "Fri", values: [27]}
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

templ timeChartTotals() {
	<div id="example" class="w-full max-w-md p-6">
		@ui.TimeChart(ui.TimeChartProps{
			ID:      "example-chart",
			Animate: true,
			Framed:  true,
			Values:  "totals",
			Height:  150,
			Max:     new(32.0),
			Title:   "New customers this week",
			XLabel:  "Day",
			Series: []ui.TimeChartSeries{
				{Name: "Customers", Color: "chart-3"},
			},
			Data: []ui.TimeChartColumn{
				{Label: "Mon", Values: timeChartNums(12)},
				{Label: "Tue", Values: timeChartNums(18)},
				{Label: "Wed", Values: timeChartNums(9)},
				{Label: "Thu", Values: timeChartNums(22)},
				{Label: "Fri", Values: timeChartNums(27)},
			},
		})
	</div>
}

func timeChartNums(vals ...float64) []*float64 {
	out := make([]*float64, len(vals))
	for i, v := range vals {
		out[i] = new(v)
	}
	return out
}
```

## About

Markup only, no JavaScript. Each entry of `data` is
`%{label: "09", values: [3, 2, 1]}`, one value per entry of `series`. A series
is `%{name: "Staff", color: "chart-1"}`; `color` is `"chart-1"` to
`"chart-5"`, `"primary"`, `"success"` or `"destructive"`, and `hatch: true`
draws it as diagonal stripes, so it stays apart from its neighbours without
colour.

    <.time_chart
      id="calls-by-hour"
      title="Today's calls by hour"
      x_label="Hour"
      every={2}
      series={[%{name: "Staff", color: "chart-1"}, %{name: "AI", color: "chart-3"}]}
      data={[%{label: "08", values: [2, 1]}, %{label: "09", values: [3, 2]}]}
      cap={%{value: 16, label: "16 channels"}}
    />

Open by default; `framed` draws a border. Columns are thin, only the top
segment of a stack is rounded (4 px), and segments are separated by a 2 px gap
of the surface colour. The y axis rounds the largest stack up to four equal
steps. `cap` draws a dashed limit line with its label. A column shows its
numbers in a native tooltip when hovered.

`animate` lets the columns grow from the axis when the chart first shows; a later
change of a value always moves. `values` says how the numbers are read:
`title` (the browser's own tooltip), `hover`, a small panel over the column with a
line for each series and the total, or `totals`, the total written on every
column, for a chart with few of them. All three are for the eye: the table has the
same numbers.

`hover="dim"` lets the other columns step back while the pointer is on one.

Values are amounts from zero up. `nil` is missing: nothing is drawn and the
tooltip and the table show a dash. A value below zero cannot be stacked, so it
is not drawn either, but its number is shown.

`x_label` is required (it names the first column of the table below) and
rendering without it raises an `ArgumentError`. The plot itself is
`aria-hidden`: a visually hidden table carries the same numbers for screen
readers, with `title` as its caption. Visible text comes from the caller
(`title`, series names, `note`, `cap.label`), so the caller translates it.

## API Reference

### `<.time_chart>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `title` (Required) | `string` | `—` | The heading, also the caption of the hidden table. |
| `title_tag` | `"h2" \| "h3" \| "h4"` | `"h3"` | The heading's level: one below the heading the chart stands under. |
| `series` (Required) | `list` | `—` | `%{name, color, hatch?}` for each stacked series. |
| `data` (Required) | `list` | `—` | `%{label, values}` for each column. |
| `x_label` | `string` | `nil` | The first column heading of the hidden table. Required. |
| `max` | `any` | `nil` | Raises the y axis to at least this value. |
| `cap` | `map` | `nil` | `%{value, label}` for the dashed limit line. |
| `every` | `integer` | `1` | Show every n-th x label. |
| `height` | `integer` | `170` | The plot height in pixels. |
| `note` | `string` | `nil` | Text beside the heading, such as the unit. |
| `framed` | `boolean` | `false` | Draw a border around the chart. |
| `values` | `"title" \| "hover" \| "totals"` | `"title"` | How the numbers of a column show: a native tooltip, a panel on hover, or its total. |
| `animate` | `boolean` | `false` | The columns grow when the chart first shows. A later change always moves. |
| `hover` | `"none" \| "dim"` | `"none"` | `dim`: the other columns step back while the pointer is on one. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## API Reference (Go)

### `ui.TimeChart`

`TimeChart(p TimeChartProps)`

TimeChart renders a stacked-column chart over time in HTML with a hidden accessible table carrying the same numbers.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Title` | `string` | Title is the heading and the caption of the hidden accessible table. |
| `TitleTag` | `string` | TitleTag is the heading level: h2, h3 (default) or h4. |
| `Series` | `[]TimeChartSeries` |  |
| `Data` | `[]TimeChartColumn` |  |
| `XLabel` | `string` | XLabel names the first column of the hidden table. Required. |
| `Max` | `*float64` | Max raises the y axis to at least this value. |
| `Cap` | `*TimeChartCap` | Cap draws a dashed limit line with its label. |
| `Every` | `int` | Every shows every n-th x label (default 1). |
| `Height` | `int` | Height is the plot height in pixels (default 170). |
| `Note` | `string` | Note is text beside the heading, such as the unit. |
| `Framed` | `bool` | Framed draws a border around the chart. |
| `Values` | `string` | Values controls how column numbers are read: title (default), hover or totals. |
| `Animate` | `bool` | Animate grows the columns from the axis when the chart first shows. |
| `Hover` | `string` | none (default) or dim. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.TimeChartSeries`

TimeChartSeries is one stacked series of a TimeChart.

| Field | Type | Description |
| --- | --- | --- |
| `Name` | `string` |  |
| `Color` | `string` | chart-1 (default), chart-2, chart-3, chart-4, chart-5, primary, success or destructive. |
| `Hatch` | `bool` | Hatch draws the series with diagonal stripes instead of a solid fill. |

### `ui.TimeChartColumn`

TimeChartColumn is one column along the horizontal axis of a TimeChart.

| Field | Type | Description |
| --- | --- | --- |
| `Label` | `string` |  |
| `Values` | `[]*float64` | Values holds one number per series; nil is missing and renders as a dash. |

### `ui.TimeChartCap`

TimeChartCap is the dashed limit line drawn across a TimeChart.

| Field | Type | Description |
| --- | --- | --- |
| `Value` | `float64` |  |
| `Label` | `string` |  |

## Keyboard

Pattern: none

No keys of its own. Nothing here is focusable.
