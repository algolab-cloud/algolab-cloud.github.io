# Time Chart

Chati ya safu zilizopangwa juu ya nyingine kwa wakati, inayochorwa kwenye seva, yenye mstari wa kikomo na jedwali lililofichwa kwa visoma-skrini.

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

## Usakinishaji

```bash
mix moja_ui.add time_chart
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.time_chart
  id="orders"
  title="Oda za wiki hii"
  series={[%{name: "Oda", color: "chart-1"}]}
  data={[%{label: "Jtt", values: [4]}, %{label: "Jnn", values: [7]}]}
/>
```

Kila safu ya `data` ina thamani moja kwa kila mfululizo, kwa mpangilio.

## Chati ipi

`time_chart/1` ni kwa hesabu kulingana na wakati bila maktaba ya chati. Kwa mistari, maeneo na duara angalia `chart/1`.

## Mifano

### Mfululizo mmoja, wenye fremu

Mfululizo mmoja ndani ya fremu.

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

### Siku tulivu

Siku zisizo na kitu zinabaki mahali pake, ili mhimili uwe wa kweli.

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

### Paneli chini ya kielekezi

Nguzo zinakua chati inapoonekana mara ya kwanza. Weka kielekezi juu ya moja kuisoma.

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

### Jumla juu ya kila nguzo

Kwa chati yenye nguzo chache, jumla inasimama juu ya kila moja.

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

## Kuhusu

HTML tu, hakuna JavaScript. Kila kipengele cha `data` ni `%{label: "09", values: [3, 2, 1]}`, thamani moja kwa kila mfululizo wa `series`. Mfululizo ni `%{name: "Wafanyakazi", color: "chart-1"}`; `color` ni `"chart-1"` hadi `"chart-5"`, `"primary"`, `"success"` au `"destructive"`, na `hatch: true` huuchora kwa mistari ya mshazari ili utofautiane bila rangi.

```heex
<.time_chart
  id="calls-by-hour"
  title="Simu za leo kwa saa"
  x_label="Saa"
  every={2}
  series={[%{name: "Wafanyakazi", color: "chart-1"}, %{name: "AI", color: "chart-3"}]}
  data={[%{label: "08", values: [2, 1]}, %{label: "09", values: [3, 2]}]}
  cap={%{value: 16, label: "njia 16"}}
/>
```

Wazi kwa kawaida; `framed` huchora mpaka. Safu ni nyembamba, kipande cha juu tu ndicho chenye pembe za mviringo (4 px), na vipande hutenganishwa kwa pengo la 2 px. Mhimili wa y huzungusha safu kubwa zaidi juu hadi hatua nne sawa. `cap` huchora mstari wa kikomo wenye vitone. Safu inaonyesha nambari zake kwa kidokezo cha kivinjari ikielekezewa kielekezi.

`x_label` inahitajika (ni jina la safu wima ya kwanza ya jedwali) na kuchora bila hiyo kunatoa `ArgumentError`. Mchoro ni `aria-hidden`: jedwali lililofichwa lina nambari zile zile kwa visoma-skrini, na `title` kama kichwa chake. Maandishi yanayoonekana yanatoka kwa mtumiaji wa kijenzi, kwa hiyo yeye ndiye anayetafsiri.

`animate` hufanya nguzo zikue kutoka kwenye mhimili chati inapoonekana mara ya kwanza; badiliko la baadaye la thamani husogea daima. `values` husema jinsi namba zinavyosomwa: `title` (kidokezo cha kivinjari), `hover`, paneli ndogo kando ya nguzo yenye mstari kwa kila mfululizo na jumla, au `totals`, jumla ikiandikwa juu ya kila nguzo, kwa chati yenye nguzo chache. Zote tatu ni za macho: jedwali lina namba zile zile.

`hover="dim"` hufifisha nguzo nyingine kielekezi kikiwa kwenye moja.

## Marejeo ya API

### `<.time_chart>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `title` (Inahitajika) | `string` | `—` | The heading, also the caption of the hidden table. |
| `title_tag` | `"h2" \| "h3" \| "h4"` | `"h3"` | The heading's level: one below the heading the chart stands under. |
| `series` (Inahitajika) | `list` | `—` | `%{name, color, hatch?}` for each stacked series. |
| `data` (Inahitajika) | `list` | `—` | `%{label, values}` for each column. |
| `x_label` | `string` | `nil` | The first column heading of the hidden table. Required. |
| `max` | `any` | `nil` | Raises the y axis to at least this value. |
| `cap` | `map` | `nil` | `%{value, label}` for the dashed limit line. |
| `every` | `integer` | `1` | Show every n-th x label. |
| `height` | `integer` | `170` | The plot height in pixels. |
| `note` | `string` | `nil` | Text beside the heading, such as the unit. |
| `framed` | `boolean` | `false` | Draw a border around the chart. |
| `values` | `"title" \| "hover" \| "totals"` | `"title"` | jinsi namba za nguzo zinavyoonekana: `title` (kawaida), `hover` au `totals`. |
| `animate` | `boolean` | `false` | nguzo hukua chati inapoonekana mara ya kwanza. |
| `hover` | `"none" \| "dim"` | `"none"` | `none` au `dim`: nguzo nyingine zinafifia kielekezi kikiwa kwenye moja. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## Marejeo ya API (Go)

### `ui.TimeChart`

`TimeChart(p TimeChartProps)`

TimeChart renders a stacked-column chart over time in HTML with a hidden accessible table carrying the same numbers.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Title` | `string` | The heading, also the caption of the hidden table. |
| `TitleTag` | `string` | The heading's level: one below the heading the chart stands under. |
| `Series` | `[]TimeChartSeries` |  |
| `Data` | `[]TimeChartColumn` |  |
| `XLabel` | `string` | The first column heading of the hidden table. Required. |
| `Max` | `*float64` | Raises the y axis to at least this value. |
| `Cap` | `*TimeChartCap` | Cap draws a dashed limit line with its label. |
| `Every` | `int` | Show every n-th x label. |
| `Height` | `int` | The plot height in pixels. |
| `Note` | `string` | Text beside the heading, such as the unit. |
| `Framed` | `bool` | Draw a border around the chart. |
| `Values` | `string` | jinsi namba za nguzo zinavyoonekana: `title` (kawaida), `hover` au `totals`. |
| `Animate` | `bool` | nguzo hukua chati inapoonekana mara ya kwanza. |
| `Hover` | `string` | none (default) or dim. |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.TimeChartSeries`

TimeChartSeries is one stacked series of a TimeChart.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Name` | `string` |  |
| `Color` | `string` | chart-1 (default), chart-2, chart-3, chart-4, chart-5, primary, success or destructive. |
| `Hatch` | `bool` | Hatch draws the series with diagonal stripes instead of a solid fill. |

### `ui.TimeChartColumn`

TimeChartColumn is one column along the horizontal axis of a TimeChart.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Label` | `string` |  |
| `Values` | `[]*float64` | Values holds one number per series; nil is missing and renders as a dash. |

### `ui.TimeChartCap`

TimeChartCap is the dashed limit line drawn across a TimeChart.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Value` | `float64` |  |
| `Label` | `string` |  |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Hakuna chochote hapa kinachopata kitovu.
