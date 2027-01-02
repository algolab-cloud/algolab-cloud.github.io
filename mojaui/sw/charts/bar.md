# Chati za pau

## Simu kwa siku

```elixir
defmodule MyAppWeb.ChartBar do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-2xl p-6">
      <.chart
        id={"#{@id}-chart"}
        label="Calls per day"
        headers={["Day", "Calls"]}
        rows={[
          ["Mon", 12],
          ["Tue", 18],
          ["Wed", 9],
          ["Thu", 22],
          ["Fri", 27]
        ]}
        options={
          %{
            tooltip: %{trigger: "axis", axisPointer: %{type: "shadow"}},
            xAxis: %{
              type: "category",
              data: [
                "Mon",
                "Tue",
                "Wed",
                "Thu",
                "Fri"
              ]
            },
            yAxis: %{type: "value"},
            series: [
              %{
                name: "Calls",
                type: "bar",
                data: [12, 18, 9, 22, 27],
                barMaxWidth: 36,
                itemStyle: %{borderRadius: [4, 4, 0, 0]}
              }
            ]
          }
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
	"context"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ chartBar() {
	{{
		days := chartWeekdays(ctx)
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis", "axisPointer": map[string]any{"type": "shadow"}},
			"xAxis":   map[string]any{"type": "category", "data": days},
			"yAxis":   map[string]any{"type": "value"},
			"series": []map[string]any{
				{
					"name":        "Calls",
					"type":        "bar",
					"data":        chartBarDayCalls,
					"barMaxWidth": 36,
					"itemStyle":   map[string]any{"borderRadius": []int{4, 4, 0, 0}},
				},
			},
		}
	}}
	<div id="example" class="w-full max-w-2xl p-6">
		@ui.Chart(ui.ChartProps{
			ID:      "example-chart",
			Label:   "Calls per day",
			Headers: []string{"Day", "Calls"},
			Rows:    chartRows(days, chartBarDayCalls),
			Options: opts,
		})
	</div>
}

var (
	chartAnswered6   = []int{420, 510, 468, 590, 640, 702}
	chartAnswered8   = []int{420, 510, 468, 590, 640, 702, 731, 690}
	chartMissed6     = []int{96, 142, 118, 71, 88, 52}
	chartMissedHigh6 = []int{196, 242, 218, 171, 158, 122}
	chartStaff6      = []int{290, 345, 258, 350, 335, 354}
	chartAssistant6  = []int{130, 165, 210, 240, 305, 348}
	chartPartners6   = []int{84, 72, 96, 118, 104, 131}
	chartVisitors6   = []int{1240, 1810, 1530, 2260, 2410, 2950}
	chartBarDayCalls = []int{12, 18, 9, 22, 27}
)

func chartWeekdays(ctx context.Context) []string {
	return []string{
		"Mon",
		"Tue",
		"Wed",
		"Thu",
		"Fri",
	}
}

func chartRows(labels []string, cols ...[]int) [][]any {
	rows := make([][]any, len(labels))
	for i, label := range labels {
		row := make([]any, 1+len(cols))
		row[0] = label
		for j, col := range cols {
			if i < len(col) {
				row[1+j] = col[i]
			}
		}
		rows[i] = row
	}
	return rows
}
```

## Paa zenye moja iliyoangaziwa

```elixir
defmodule MyAppWeb.ChartBarActive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    months = [
      "Jan",
      "Feb",
      "Mar",
      "Apr",
      "May",
      "Jun"
    ]

    answered = [420, 510, 468, 590, 640, 702]
    best = Enum.max(answered)

    assigns =
      assign(assigns,
        headers: ["Month", "Answered"],
        rows: Enum.zip_with([months, answered], & &1),
        options: %{
          tooltip: %{trigger: "axis", axisPointer: %{type: "shadow"}},
          grid: %{left: 16, right: 16, top: 12, bottom: 0},
          xAxis: %{type: "category", data: months, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Answered",
              type: "bar",
              data:
                Enum.map(answered, fn value ->
                  %{value: value, itemStyle: %{opacity: if(value == best, do: 1, else: 0.35)}}
                end),
              itemStyle: %{borderRadius: 6},
              barCategoryGap: "20%"
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-56"
            label="Calls answered, January to June"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          June is the best month so far.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ chartBarActive() {
	{{
		months := chartMonths(ctx, 6)
		best := 702
		data := make([]map[string]any, len(chartAnswered6))
		for i, v := range chartAnswered6 {
			opacity := 0.35
			if v == best {
				opacity = 1
			}
			data[i] = map[string]any{"value": v, "itemStyle": map[string]any{"opacity": opacity}}
		}
		desc := "Calls answered, January to June"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis", "axisPointer": map[string]any{"type": "shadow"}},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 0},
			"xAxis":   map[string]any{"type": "category", "data": months, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":           "Answered",
					"type":           "bar",
					"data":           data,
					"itemStyle":      map[string]any{"borderRadius": 6},
					"barCategoryGap": "20%",
				},
			},
		}
	}}
	@chartCard(
		"Bar with one picked out",
		desc,
		"June is the best month so far.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Label:   desc,
			Headers: []string{"Month", "Answered"},
			Rows:    chartRows(months, chartAnswered6),
			Options: opts,
		},
	)
}

var (
	chartAnswered6   = []int{420, 510, 468, 590, 640, 702}
	chartAnswered8   = []int{420, 510, 468, 590, 640, 702, 731, 690}
	chartMissed6     = []int{96, 142, 118, 71, 88, 52}
	chartMissedHigh6 = []int{196, 242, 218, 171, 158, 122}
	chartStaff6      = []int{290, 345, 258, 350, 335, 354}
	chartAssistant6  = []int{130, 165, 210, 240, 305, 348}
	chartPartners6   = []int{84, 72, 96, 118, 104, 131}
	chartVisitors6   = []int{1240, 1810, 1530, 2260, 2410, 2950}
	chartBarDayCalls = []int{12, 18, 9, 22, 27}
)

func chartMonths(ctx context.Context, n int) []string {
	all := []string{
		"Jan",
		"Feb",
		"Mar",
		"Apr",
		"May",
		"Jun",
		"Jul",
		"Aug",
		"Sep",
		"Oct",
		"Nov",
		"Dec",
	}
	if n > len(all) {
		n = len(all)
	}
	return all[:n]
}

func chartRows(labels []string, cols ...[]int) [][]any {
	rows := make([][]any, len(labels))
	for i, label := range labels {
		row := make([]any, 1+len(cols))
		row[0] = label
		for j, col := range cols {
			if i < len(col) {
				row[1+j] = col[i]
			}
		}
		rows[i] = row
	}
	return rows
}

templ chartCard(title, description, footer string, props ui.ChartProps) {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.Card(ui.CardProps{}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					{ title }
				}
				@ui.CardDescription(ui.PartProps{}) {
					{ description }
				}
			}
			@ui.CardContent(ui.PartProps{}) {
				@ui.Chart(props)
			}
			if footer != "" {
				@ui.CardFooter(ui.PartProps{Class: "text-sm"}) {
					{ footer }
				}
			}
		}
	</div>
}
```

## Paa za vipande

```elixir
defmodule MyAppWeb.ChartBarBlocks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    months = [
      "Jan",
      "Feb",
      "Mar",
      "Apr",
      "May",
      "Jun"
    ]

    answered = [420, 510, 468, 590, 640, 702]

    assigns =
      assign(assigns,
        headers: ["Month", "Answered"],
        rows: Enum.zip_with([months, answered], & &1),
        options: %{
          tooltip: %{trigger: "axis", axisPointer: %{type: "shadow"}},
          grid: %{left: 16, right: 16, top: 12, bottom: 6},
          xAxis: %{type: "category", data: months, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Answered",
              type: "bar",
              data: answered,
              barCategoryGap: "30%",
              itemStyle: %{borderRadius: 0}
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-56"
            fill="blocks"
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          702 calls in June, 10% more than in May.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ chartBarBlocks() {
	{{
		months := chartMonths(ctx, 6)
		desc := "Calls answered, January to June"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis", "axisPointer": map[string]any{"type": "shadow"}},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 6},
			"xAxis":   map[string]any{"type": "category", "data": months, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":           "Answered",
					"type":           "bar",
					"data":           chartAnswered6,
					"barCategoryGap": "30%",
					"itemStyle":      map[string]any{"borderRadius": 0},
				},
			},
		}
	}}
	@chartCard(
		"Bar made of blocks",
		desc,
		"702 calls in June, 10% more than in May.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Fill:    "blocks",
			Label:   desc,
			Headers: []string{"Month", "Answered"},
			Rows:    chartRows(months, chartAnswered6),
			Options: opts,
		},
	)
}

var (
	chartAnswered6   = []int{420, 510, 468, 590, 640, 702}
	chartAnswered8   = []int{420, 510, 468, 590, 640, 702, 731, 690}
	chartMissed6     = []int{96, 142, 118, 71, 88, 52}
	chartMissedHigh6 = []int{196, 242, 218, 171, 158, 122}
	chartStaff6      = []int{290, 345, 258, 350, 335, 354}
	chartAssistant6  = []int{130, 165, 210, 240, 305, 348}
	chartPartners6   = []int{84, 72, 96, 118, 104, 131}
	chartVisitors6   = []int{1240, 1810, 1530, 2260, 2410, 2950}
	chartBarDayCalls = []int{12, 18, 9, 22, 27}
)

func chartMonths(ctx context.Context, n int) []string {
	all := []string{
		"Jan",
		"Feb",
		"Mar",
		"Apr",
		"May",
		"Jun",
		"Jul",
		"Aug",
		"Sep",
		"Oct",
		"Nov",
		"Dec",
	}
	if n > len(all) {
		n = len(all)
	}
	return all[:n]
}

func chartRows(labels []string, cols ...[]int) [][]any {
	rows := make([][]any, len(labels))
	for i, label := range labels {
		row := make([]any, 1+len(cols))
		row[0] = label
		for j, col := range cols {
			if i < len(col) {
				row[1+j] = col[i]
			}
		}
		rows[i] = row
	}
	return rows
}

templ chartCard(title, description, footer string, props ui.ChartProps) {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.Card(ui.CardProps{}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					{ title }
				}
				@ui.CardDescription(ui.PartProps{}) {
					{ description }
				}
			}
			@ui.CardContent(ui.PartProps{}) {
				@ui.Chart(props)
			}
			if footer != "" {
				@ui.CardFooter(ui.PartProps{Class: "text-sm"}) {
					{ footer }
				}
			}
		}
	</div>
}
```

## Paa za kukuza

```elixir
defmodule MyAppWeb.ChartBarBrush do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    {days, calls} = Enum.unzip(days())

    assigns =
      assign(assigns,
        headers: ["Day", "Calls"],
        rows: Enum.zip_with([days, calls], & &1),
        options: %{
          tooltip: %{trigger: "axis", axisPointer: %{type: "shadow"}},
          grid: %{left: 16, right: 24, top: 12},
          xAxis: %{
            type: "category",
            data: days,
            axisLine: %{show: false},
            axisLabel: %{hideOverlap: true}
          },
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Calls",
              type: "bar",
              data: calls,
              itemStyle: %{borderRadius: [2, 2, 0, 0]}
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-72"
            brush
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Drag the ends of the strip to see fewer days.
        </.card_footer>
      </.card>
    </div>
    """
  end

  # Made-up numbers: fewer at the weekend, and slow growth.
  defp days do
    for {date, i} <- Enum.with_index(Date.range(~D[2026-04-01], ~D[2026-06-30])) do
      weekend = if Date.day_of_week(date) > 5, do: 0.55, else: 1
      {day(date), round((60 + rem(i * i * 7 + i * 13, 43) + i * 0.6) * weekend)}
    end
  end

  defp day(date) do
    month =
      case date.month do
        4 -> "Apr"
        5 -> "May"
        6 -> "Jun"
      end

    "#{date.day} #{month}"
  end
end
```

```templ
package main

import (
	"context"
	"math"
	"strconv"
	"time"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ chartBarBrush() {
	{{
		daily := chartDailyCalls(ctx)
		days := make([]string, len(daily))
		calls := make([]int, len(daily))
		for i, d := range daily {
			days[i] = d.label
			calls[i] = d.answered
		}
		desc := "Calls day by day, April to June"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis", "axisPointer": map[string]any{"type": "shadow"}},
			"grid":    map[string]any{"left": 16, "right": 24, "top": 12},
			"xAxis": map[string]any{
				"type":      "category",
				"data":      days,
				"axisLine":  map[string]any{"show": false},
				"axisLabel": map[string]any{"hideOverlap": true},
			},
			"yAxis": map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":      "Calls",
					"type":      "bar",
					"data":      calls,
					"itemStyle": map[string]any{"borderRadius": []int{2, 2, 0, 0}},
				},
			},
		}
	}}
	@chartCard(
		"Bar to zoom in on",
		desc,
		"Drag the ends of the strip to see fewer days.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-72",
			Brush:   true,
			Label:   desc,
			Headers: []string{"Day", "Calls"},
			Rows:    chartRows(days, calls),
			Options: opts,
		},
	)
}

type chartDailyCall struct {
	label            string
	answered, missed int
}

// chartDailyCalls returns 91 days of made-up call counts (April to June 2026).
func chartDailyCalls(ctx context.Context) []chartDailyCall {
	start := time.Date(2026, 4, 1, 0, 0, 0, 0, time.UTC)
	end := time.Date(2026, 6, 30, 0, 0, 0, 0, time.UTC)
	var out []chartDailyCall
	for d, i := start, 0; !d.After(end); d, i = d.AddDate(0, 0, 1), i+1 {
		weekend := 1.0
		if d.Weekday() == time.Saturday || d.Weekday() == time.Sunday {
			weekend = 0.55
		}
		var month string
		switch d.Month() {
		case 4:
			month = "Apr"
		case 5:
			month = "May"
		case 6:
			month = "Jun"
		}
		out = append(out, chartDailyCall{
			label:    strconv.Itoa(d.Day()) + " " + month,
			answered: int(math.Round((60.0 + float64((i*i*7+i*13)%43) + float64(i)*0.6) * weekend)),
			missed:   int(math.Round((34.0 + float64((i*i*5+i*11)%29) - float64(i)*0.2) * weekend)),
		})
	}
	return out
}

func chartRows(labels []string, cols ...[]int) [][]any {
	rows := make([][]any, len(labels))
	for i, label := range labels {
		row := make([]any, 1+len(cols))
		row[0] = label
		for j, col := range cols {
			if i < len(col) {
				row[1+j] = col[i]
			}
		}
		rows[i] = row
	}
	return rows
}

templ chartCard(title, description, footer string, props ui.ChartProps) {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.Card(ui.CardProps{}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					{ title }
				}
				@ui.CardDescription(ui.PartProps{}) {
					{ description }
				}
			}
			@ui.CardContent(ui.PartProps{}) {
				@ui.Chart(props)
			}
			if footer != "" {
				@ui.CardFooter(ui.PartProps{Class: "text-sm"}) {
					{ footer }
				}
			}
		}
	</div>
}
```

## Paa za rangi mbili

```elixir
defmodule MyAppWeb.ChartBarDuotone do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    months = [
      "Jan",
      "Feb",
      "Mar",
      "Apr",
      "May",
      "Jun"
    ]

    answered = [420, 510, 468, 590, 640, 702]

    assigns =
      assign(assigns,
        headers: ["Month", "Answered"],
        rows: Enum.zip_with([months, answered], & &1),
        options: %{
          tooltip: %{trigger: "axis", axisPointer: %{type: "shadow"}},
          grid: %{left: 16, right: 16, top: 12, bottom: 6},
          xAxis: %{type: "category", data: months, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Answered",
              type: "bar",
              data: answered,
              barCategoryGap: "30%",
              itemStyle: %{borderRadius: [6, 6, 0, 0]}
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-56"
            fill="duotone"
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          702 calls in June, 10% more than in May.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ chartBarDuotone() {
	{{
		months := chartMonths(ctx, 6)
		desc := "Calls answered, January to June"
	}}
	@chartCard(
		"Bar in two tones",
		desc,
		"702 calls in June, 10% more than in May.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Fill:    "duotone",
			Label:   desc,
			Headers: []string{"Month", "Answered"},
			Rows:    chartRows(months, chartAnswered6),
			Options: chartBarAnsweredOptions(ctx, months),
		},
	)
}

var (
	chartAnswered6   = []int{420, 510, 468, 590, 640, 702}
	chartAnswered8   = []int{420, 510, 468, 590, 640, 702, 731, 690}
	chartMissed6     = []int{96, 142, 118, 71, 88, 52}
	chartMissedHigh6 = []int{196, 242, 218, 171, 158, 122}
	chartStaff6      = []int{290, 345, 258, 350, 335, 354}
	chartAssistant6  = []int{130, 165, 210, 240, 305, 348}
	chartPartners6   = []int{84, 72, 96, 118, 104, 131}
	chartVisitors6   = []int{1240, 1810, 1530, 2260, 2410, 2950}
	chartBarDayCalls = []int{12, 18, 9, 22, 27}
)

func chartMonths(ctx context.Context, n int) []string {
	all := []string{
		"Jan",
		"Feb",
		"Mar",
		"Apr",
		"May",
		"Jun",
		"Jul",
		"Aug",
		"Sep",
		"Oct",
		"Nov",
		"Dec",
	}
	if n > len(all) {
		n = len(all)
	}
	return all[:n]
}

func chartRows(labels []string, cols ...[]int) [][]any {
	rows := make([][]any, len(labels))
	for i, label := range labels {
		row := make([]any, 1+len(cols))
		row[0] = label
		for j, col := range cols {
			if i < len(col) {
				row[1+j] = col[i]
			}
		}
		rows[i] = row
	}
	return rows
}

templ chartCard(title, description, footer string, props ui.ChartProps) {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.Card(ui.CardProps{}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					{ title }
				}
				@ui.CardDescription(ui.PartProps{}) {
					{ description }
				}
			}
			@ui.CardContent(ui.PartProps{}) {
				@ui.Chart(props)
			}
			if footer != "" {
				@ui.CardFooter(ui.PartProps{Class: "text-sm"}) {
					{ footer }
				}
			}
		}
	</div>
}

func chartBarAnsweredOptions(ctx context.Context, months []string) map[string]any {
	return map[string]any{
		"tooltip": map[string]any{"trigger": "axis", "axisPointer": map[string]any{"type": "shadow"}},
		"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 6},
		"xAxis":   map[string]any{"type": "category", "data": months, "axisLine": map[string]any{"show": false}},
		"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
		"series": []map[string]any{
			{
				"name":           "Answered",
				"type":           "bar",
				"data":           chartAnswered6,
				"barCategoryGap": "30%",
				"itemStyle":      map[string]any{"borderRadius": []int{6, 6, 0, 0}},
			},
		},
	}
}
```

## Paa zenye mng'ao

```elixir
defmodule MyAppWeb.ChartBarGlow do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    months = [
      "Jan",
      "Feb",
      "Mar",
      "Apr",
      "May",
      "Jun"
    ]

    answered = [420, 510, 468, 590, 640, 702]

    assigns =
      assign(assigns,
        headers: ["Month", "Answered"],
        rows: Enum.zip_with([months, answered], & &1),
        options: %{
          tooltip: %{trigger: "axis", axisPointer: %{type: "shadow"}},
          grid: %{left: 16, right: 16, top: 12, bottom: 6},
          xAxis: %{type: "category", data: months, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Answered",
              type: "bar",
              data: answered,
              barCategoryGap: "30%",
              itemStyle: %{borderRadius: [6, 6, 0, 0]}
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-56"
            fill="gradient"
            glow
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          702 calls in June, 10% more than in May.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ chartBarGlow() {
	{{
		months := chartMonths(ctx, 6)
		desc := "Calls answered, January to June"
	}}
	@chartCard(
		"Bar with a glow",
		desc,
		"702 calls in June, 10% more than in May.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Fill:    "gradient",
			Glow:    true,
			Label:   desc,
			Headers: []string{"Month", "Answered"},
			Rows:    chartRows(months, chartAnswered6),
			Options: chartBarAnsweredOptions(ctx, months),
		},
	)
}

var (
	chartAnswered6   = []int{420, 510, 468, 590, 640, 702}
	chartAnswered8   = []int{420, 510, 468, 590, 640, 702, 731, 690}
	chartMissed6     = []int{96, 142, 118, 71, 88, 52}
	chartMissedHigh6 = []int{196, 242, 218, 171, 158, 122}
	chartStaff6      = []int{290, 345, 258, 350, 335, 354}
	chartAssistant6  = []int{130, 165, 210, 240, 305, 348}
	chartPartners6   = []int{84, 72, 96, 118, 104, 131}
	chartVisitors6   = []int{1240, 1810, 1530, 2260, 2410, 2950}
	chartBarDayCalls = []int{12, 18, 9, 22, 27}
)

func chartMonths(ctx context.Context, n int) []string {
	all := []string{
		"Jan",
		"Feb",
		"Mar",
		"Apr",
		"May",
		"Jun",
		"Jul",
		"Aug",
		"Sep",
		"Oct",
		"Nov",
		"Dec",
	}
	if n > len(all) {
		n = len(all)
	}
	return all[:n]
}

func chartRows(labels []string, cols ...[]int) [][]any {
	rows := make([][]any, len(labels))
	for i, label := range labels {
		row := make([]any, 1+len(cols))
		row[0] = label
		for j, col := range cols {
			if i < len(col) {
				row[1+j] = col[i]
			}
		}
		rows[i] = row
	}
	return rows
}

templ chartCard(title, description, footer string, props ui.ChartProps) {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.Card(ui.CardProps{}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					{ title }
				}
				@ui.CardDescription(ui.PartProps{}) {
					{ description }
				}
			}
			@ui.CardContent(ui.PartProps{}) {
				@ui.Chart(props)
			}
			if footer != "" {
				@ui.CardFooter(ui.PartProps{Class: "text-sm"}) {
					{ footer }
				}
			}
		}
	</div>
}

func chartBarAnsweredOptions(ctx context.Context, months []string) map[string]any {
	return map[string]any{
		"tooltip": map[string]any{"trigger": "axis", "axisPointer": map[string]any{"type": "shadow"}},
		"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 6},
		"xAxis":   map[string]any{"type": "category", "data": months, "axisLine": map[string]any{"show": false}},
		"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
		"series": []map[string]any{
			{
				"name":           "Answered",
				"type":           "bar",
				"data":           chartAnswered6,
				"barCategoryGap": "30%",
				"itemStyle":      map[string]any{"borderRadius": []int{6, 6, 0, 0}},
			},
		},
	}
}
```

## Paa zenye mwinuko wa rangi

```elixir
defmodule MyAppWeb.ChartBarGradient do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    months = [
      "Jan",
      "Feb",
      "Mar",
      "Apr",
      "May",
      "Jun"
    ]

    answered = [420, 510, 468, 590, 640, 702]

    assigns =
      assign(assigns,
        headers: ["Month", "Answered"],
        rows: Enum.zip_with([months, answered], & &1),
        options: %{
          tooltip: %{trigger: "axis", axisPointer: %{type: "shadow"}},
          grid: %{left: 16, right: 16, top: 12, bottom: 6},
          xAxis: %{type: "category", data: months, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Answered",
              type: "bar",
              data: answered,
              barCategoryGap: "30%",
              itemStyle: %{borderRadius: [6, 6, 0, 0]}
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-56"
            fill="gradient"
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          702 calls in June, 10% more than in May.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ chartBarGradient() {
	{{
		months := chartMonths(ctx, 6)
		desc := "Calls answered, January to June"
	}}
	@chartCard(
		"Bar with a gradient",
		desc,
		"702 calls in June, 10% more than in May.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Fill:    "gradient",
			Label:   desc,
			Headers: []string{"Month", "Answered"},
			Rows:    chartRows(months, chartAnswered6),
			Options: chartBarAnsweredOptions(ctx, months),
		},
	)
}

var (
	chartAnswered6   = []int{420, 510, 468, 590, 640, 702}
	chartAnswered8   = []int{420, 510, 468, 590, 640, 702, 731, 690}
	chartMissed6     = []int{96, 142, 118, 71, 88, 52}
	chartMissedHigh6 = []int{196, 242, 218, 171, 158, 122}
	chartStaff6      = []int{290, 345, 258, 350, 335, 354}
	chartAssistant6  = []int{130, 165, 210, 240, 305, 348}
	chartPartners6   = []int{84, 72, 96, 118, 104, 131}
	chartVisitors6   = []int{1240, 1810, 1530, 2260, 2410, 2950}
	chartBarDayCalls = []int{12, 18, 9, 22, 27}
)

func chartMonths(ctx context.Context, n int) []string {
	all := []string{
		"Jan",
		"Feb",
		"Mar",
		"Apr",
		"May",
		"Jun",
		"Jul",
		"Aug",
		"Sep",
		"Oct",
		"Nov",
		"Dec",
	}
	if n > len(all) {
		n = len(all)
	}
	return all[:n]
}

func chartRows(labels []string, cols ...[]int) [][]any {
	rows := make([][]any, len(labels))
	for i, label := range labels {
		row := make([]any, 1+len(cols))
		row[0] = label
		for j, col := range cols {
			if i < len(col) {
				row[1+j] = col[i]
			}
		}
		rows[i] = row
	}
	return rows
}

templ chartCard(title, description, footer string, props ui.ChartProps) {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.Card(ui.CardProps{}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					{ title }
				}
				@ui.CardDescription(ui.PartProps{}) {
					{ description }
				}
			}
			@ui.CardContent(ui.PartProps{}) {
				@ui.Chart(props)
			}
			if footer != "" {
				@ui.CardFooter(ui.PartProps{Class: "text-sm"}) {
					{ footer }
				}
			}
		}
	</div>
}

func chartBarAnsweredOptions(ctx context.Context, months []string) map[string]any {
	return map[string]any{
		"tooltip": map[string]any{"trigger": "axis", "axisPointer": map[string]any{"type": "shadow"}},
		"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 6},
		"xAxis":   map[string]any{"type": "category", "data": months, "axisLine": map[string]any{"show": false}},
		"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
		"series": []map[string]any{
			{
				"name":           "Answered",
				"type":           "bar",
				"data":           chartAnswered6,
				"barCategoryGap": "30%",
				"itemStyle":      map[string]any{"borderRadius": []int{6, 6, 0, 0}},
			},
		},
	}
}
```

## Paa zenye milia

```elixir
defmodule MyAppWeb.ChartBarHatched do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    months = [
      "Jan",
      "Feb",
      "Mar",
      "Apr",
      "May",
      "Jun"
    ]

    answered = [420, 510, 468, 590, 640, 702]
    missed = [196, 242, 218, 171, 158, 122]

    assigns =
      assign(assigns,
        headers: [
          "Month",
          "Answered",
          "Missed"
        ],
        rows: Enum.zip_with([months, answered, missed], & &1),
        options: %{
          tooltip: %{trigger: "axis", axisPointer: %{type: "shadow"}},
          grid: %{left: 16, right: 16, top: 12, bottom: 32},
          legend: %{bottom: 0},
          xAxis: %{type: "category", data: months, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Answered",
              type: "bar",
              data: answered,
              barGap: "12%",
              itemStyle: %{borderRadius: [6, 6, 0, 0]}
            },
            %{
              name: "Missed",
              type: "bar",
              data: missed,
              fill: "hatched",
              itemStyle: %{borderRadius: [6, 6, 0, 0]}
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-56"
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Only the missed calls have stripes, so they stand out on paper too.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ chartBarHatched() {
	{{
		months := chartMonths(ctx, 6)
		missed := []int{196, 242, 218, 171, 158, 122}
		desc := "Answered and missed calls, January to June"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis", "axisPointer": map[string]any{"type": "shadow"}},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 32},
			"legend":  map[string]any{"bottom": 0},
			"xAxis":   map[string]any{"type": "category", "data": months, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":      "Answered",
					"type":      "bar",
					"data":      chartAnswered6,
					"barGap":    "12%",
					"itemStyle": map[string]any{"borderRadius": []int{6, 6, 0, 0}},
				},
				{
					"name":      "Missed",
					"type":      "bar",
					"data":      missed,
					"fill":      "hatched",
					"itemStyle": map[string]any{"borderRadius": []int{6, 6, 0, 0}},
				},
			},
		}
	}}
	@chartCard(
		"Bar with stripes",
		desc,
		"Only the missed calls have stripes, so they stand out on paper too.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Label:   desc,
			Headers: []string{"Month", "Answered", "Missed"},
			Rows:    chartRows(months, chartAnswered6, missed),
			Options: opts,
		},
	)
}

var (
	chartAnswered6   = []int{420, 510, 468, 590, 640, 702}
	chartAnswered8   = []int{420, 510, 468, 590, 640, 702, 731, 690}
	chartMissed6     = []int{96, 142, 118, 71, 88, 52}
	chartMissedHigh6 = []int{196, 242, 218, 171, 158, 122}
	chartStaff6      = []int{290, 345, 258, 350, 335, 354}
	chartAssistant6  = []int{130, 165, 210, 240, 305, 348}
	chartPartners6   = []int{84, 72, 96, 118, 104, 131}
	chartVisitors6   = []int{1240, 1810, 1530, 2260, 2410, 2950}
	chartBarDayCalls = []int{12, 18, 9, 22, 27}
)

func chartMonths(ctx context.Context, n int) []string {
	all := []string{
		"Jan",
		"Feb",
		"Mar",
		"Apr",
		"May",
		"Jun",
		"Jul",
		"Aug",
		"Sep",
		"Oct",
		"Nov",
		"Dec",
	}
	if n > len(all) {
		n = len(all)
	}
	return all[:n]
}

func chartRows(labels []string, cols ...[]int) [][]any {
	rows := make([][]any, len(labels))
	for i, label := range labels {
		row := make([]any, 1+len(cols))
		row[0] = label
		for j, col := range cols {
			if i < len(col) {
				row[1+j] = col[i]
			}
		}
		rows[i] = row
	}
	return rows
}

templ chartCard(title, description, footer string, props ui.ChartProps) {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.Card(ui.CardProps{}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					{ title }
				}
				@ui.CardDescription(ui.PartProps{}) {
					{ description }
				}
			}
			@ui.CardContent(ui.PartProps{}) {
				@ui.Chart(props)
			}
			if footer != "" {
				@ui.CardFooter(ui.PartProps{Class: "text-sm"}) {
					{ footer }
				}
			}
		}
	</div>
}
```

## Paa zenye siku bora iliyoangaziwa

```elixir
defmodule MyAppWeb.ChartBarHighest do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    days = [
      "Mon",
      "Tue",
      "Wed",
      "Thu",
      "Fri",
      "Sat",
      "Sun"
    ]

    orders = [42, 38, 51, 47, 73, 64, 29]
    best = Enum.max(orders)

    assigns =
      assign(assigns,
        headers: ["Day", "Orders"],
        rows: Enum.zip_with([days, orders], & &1),
        options: %{
          tooltip: %{trigger: "axis", axisPointer: %{type: "shadow"}},
          grid: %{left: 16, right: 16, top: 28, bottom: 6},
          xAxis: %{
            type: "category",
            data: days,
            axisLabel: %{interval: 0, fontSize: 11},
            axisLine: %{show: false}
          },
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Orders",
              type: "bar",
              barCategoryGap: "28%",
              itemStyle: %{borderRadius: [6, 6, 0, 0]},
              # Only the highest bar is solid, and only it has a number.
              data:
                Enum.map(orders, fn
                  ^best ->
                    %{
                      value: best,
                      fill: "solid",
                      label: %{
                        show: true,
                        position: "top",
                        color: "var(--foreground)",
                        fontWeight: 600
                      }
                    }

                  value ->
                    value
                end)
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-56"
            fill="outline"
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Friday brought 73 orders, more than any other day.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ chartBarHighest() {
	{{
		days := []string{
			"Mon", "Tue", "Wed",
			"Thu", "Fri", "Sat", "Sun",
		}
		orders := []int{42, 38, 51, 47, 73, 64, 29}
		best := 73
		data := make([]any, len(orders))
		for i, v := range orders {
			if v == best {
				data[i] = map[string]any{
					"value": best,
					"fill":  "solid",
					"label": map[string]any{
						"show":       true,
						"position":   "top",
						"color":      "var(--foreground)",
						"fontWeight": 600,
					},
				}
			} else {
				data[i] = v
			}
		}
		desc := "Orders last week"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis", "axisPointer": map[string]any{"type": "shadow"}},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 28, "bottom": 6},
			"xAxis": map[string]any{
				"type":      "category",
				"data":      days,
				"axisLabel": map[string]any{"interval": 0, "fontSize": 11},
				"axisLine":  map[string]any{"show": false},
			},
			"yAxis": map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":           "Orders",
					"type":           "bar",
					"barCategoryGap": "28%",
					"itemStyle":      map[string]any{"borderRadius": []int{6, 6, 0, 0}},
					"data":           data,
				},
			},
		}
	}}
	@chartCard(
		"Bar with the best day lit",
		desc,
		"Friday brought 73 orders, more than any other day.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Fill:    "outline",
			Label:   desc,
			Headers: []string{"Day", "Orders"},
			Rows:    chartRows(days, orders),
			Options: opts,
		},
	)
}

func chartRows(labels []string, cols ...[]int) [][]any {
	rows := make([][]any, len(labels))
	for i, label := range labels {
		row := make([]any, 1+len(cols))
		row[0] = label
		for j, col := range cols {
			if i < len(col) {
				row[1+j] = col[i]
			}
		}
		rows[i] = row
	}
	return rows
}

templ chartCard(title, description, footer string, props ui.ChartProps) {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.Card(ui.CardProps{}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					{ title }
				}
				@ui.CardDescription(ui.PartProps{}) {
					{ description }
				}
			}
			@ui.CardContent(ui.PartProps{}) {
				@ui.Chart(props)
			}
			if footer != "" {
				@ui.CardFooter(ui.PartProps{Class: "text-sm"}) {
					{ footer }
				}
			}
		}
	</div>
}
```

## Paa za mlalo

```elixir
defmodule MyAppWeb.ChartBarHorizontal do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    months = [
      "Jan",
      "Feb",
      "Mar",
      "Apr",
      "May",
      "Jun"
    ]

    answered = [420, 510, 468, 590, 640, 702]

    assigns =
      assign(assigns,
        headers: ["Month", "Answered"],
        rows: Enum.zip_with([months, answered], & &1),
        options: %{
          tooltip: %{trigger: "axis", axisPointer: %{type: "shadow"}},
          grid: %{left: 12, right: 16, top: 0, bottom: 0},
          xAxis: %{type: "value", axisLabel: %{show: false}, splitLine: %{show: false}},
          yAxis: %{type: "category", data: months, inverse: true, axisLine: %{show: false}},
          series: [
            %{
              name: "Answered",
              type: "bar",
              data: answered,
              itemStyle: %{borderRadius: 6},
              barCategoryGap: "20%"
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-56"
            label="Calls answered, January to June"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          702 calls in June, 10% more than in May.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ chartBarHorizontal() {
	{{
		months := chartMonths(ctx, 6)
		desc := "Calls answered, January to June"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis", "axisPointer": map[string]any{"type": "shadow"}},
			"grid":    map[string]any{"left": 12, "right": 16, "top": 0, "bottom": 0},
			"xAxis":   map[string]any{"type": "value", "axisLabel": map[string]any{"show": false}, "splitLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "category", "data": months, "inverse": true, "axisLine": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":           "Answered",
					"type":           "bar",
					"data":           chartAnswered6,
					"itemStyle":      map[string]any{"borderRadius": 6},
					"barCategoryGap": "20%",
				},
			},
		}
	}}
	@chartCard(
		"Horizontal bar",
		desc,
		"702 calls in June, 10% more than in May.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Label:   desc,
			Headers: []string{"Month", "Answered"},
			Rows:    chartRows(months, chartAnswered6),
			Options: opts,
		},
	)
}

var (
	chartAnswered6   = []int{420, 510, 468, 590, 640, 702}
	chartAnswered8   = []int{420, 510, 468, 590, 640, 702, 731, 690}
	chartMissed6     = []int{96, 142, 118, 71, 88, 52}
	chartMissedHigh6 = []int{196, 242, 218, 171, 158, 122}
	chartStaff6      = []int{290, 345, 258, 350, 335, 354}
	chartAssistant6  = []int{130, 165, 210, 240, 305, 348}
	chartPartners6   = []int{84, 72, 96, 118, 104, 131}
	chartVisitors6   = []int{1240, 1810, 1530, 2260, 2410, 2950}
	chartBarDayCalls = []int{12, 18, 9, 22, 27}
)

func chartMonths(ctx context.Context, n int) []string {
	all := []string{
		"Jan",
		"Feb",
		"Mar",
		"Apr",
		"May",
		"Jun",
		"Jul",
		"Aug",
		"Sep",
		"Oct",
		"Nov",
		"Dec",
	}
	if n > len(all) {
		n = len(all)
	}
	return all[:n]
}

func chartRows(labels []string, cols ...[]int) [][]any {
	rows := make([][]any, len(labels))
	for i, label := range labels {
		row := make([]any, 1+len(cols))
		row[0] = label
		for j, col := range cols {
			if i < len(col) {
				row[1+j] = col[i]
			}
		}
		rows[i] = row
	}
	return rows
}

templ chartCard(title, description, footer string, props ui.ChartProps) {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.Card(ui.CardProps{}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					{ title }
				}
				@ui.CardDescription(ui.PartProps{}) {
					{ description }
				}
			}
			@ui.CardContent(ui.PartProps{}) {
				@ui.Chart(props)
			}
			if footer != "" {
				@ui.CardFooter(ui.PartProps{Class: "text-sm"}) {
					{ footer }
				}
			}
		}
	</div>
}
```

## Paa zenye chaguo la takwimu

```elixir
defmodule MyAppWeb.ChartBarInteractive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def mount(socket), do: {:ok, assign(socket, shown: :answered)}

  @impl true
  def handle_event("show", %{"what" => "answered"}, socket),
    do: {:noreply, assign(socket, shown: :answered)}

  def handle_event("show", %{"what" => "missed"}, socket),
    do: {:noreply, assign(socket, shown: :missed)}

  @impl true
  def render(assigns) do
    days = days()
    values = Enum.map(days, & &1[assigns.shown])

    choices =
      for {key, name} <- [
            answered: "Answered",
            missed: "Missed"
          ] do
        %{key: key, name: name, total: days |> Enum.map(& &1[key]) |> Enum.sum()}
      end

    name = Enum.find(choices, &(&1.key == assigns.shown)).name

    assigns =
      assign(assigns,
        choices: choices,
        headers: ["Day", name],
        rows: Enum.map(days, &[day(&1.date), &1[assigns.shown]]),
        options: %{
          tooltip: %{trigger: "axis", axisPointer: %{type: "shadow"}},
          grid: %{left: 16, right: 24, top: 12, bottom: 0},
          xAxis: %{
            type: "category",
            data: Enum.map(days, &day(&1.date)),
            axisLine: %{show: false},
            axisLabel: %{hideOverlap: true}
          },
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: name,
              type: "bar",
              data: values,
              color: if(assigns.shown == :missed, do: "var(--chart-2)", else: "var(--chart-1)"),
              itemStyle: %{borderRadius: [2, 2, 0, 0]}
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full p-6">
      <.card class="gap-0 overflow-hidden py-0">
        <div class="flex flex-col border-b sm:flex-row">
          <.card_header class="flex-1 content-center py-5">
            <.card_title>{title()}</.card_title>
            <.card_description>{description()}</.card_description>
          </.card_header>
          <div role="group" aria-label="What to show" class="flex">
            <button
              :for={choice <- @choices}
              type="button"
              aria-pressed={to_string(choice.key == @shown)}
              phx-click="show"
              phx-value-what={choice.key}
              phx-target={@myself}
              class="flex flex-1 flex-col gap-1 border-t px-6 py-4 text-start outline-none not-first:border-s hover:bg-muted/50 focus-visible:ring-[3px] focus-visible:ring-ring focus-visible:ring-inset aria-pressed:bg-muted sm:border-s sm:border-t-0 sm:px-8"
            >
              <span class="text-xs text-muted-foreground">{choice.name}</span>
              <span class="text-2xl leading-none font-semibold tabular-nums">
                {thousands(choice.total)}
              </span>
            </button>
          </div>
        </div>
        <.card_content class="py-6">
          <.chart
            id={"#{@id}-chart"}
            class="h-64"
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
      </.card>
    </div>
    """
  end

  defp thousands(number),
    do: number |> to_string() |> String.replace(~r/\B(?=(\d{3})+\z)/, ",")

  # Made-up numbers: fewer calls at the weekend, and slow growth.
  defp days do
    for {date, i} <- Enum.with_index(Date.range(~D[2026-04-01], ~D[2026-06-30])) do
      weekend = if Date.day_of_week(date) > 5, do: 0.55, else: 1

      %{
        date: date,
        answered: round((60 + rem(i * i * 7 + i * 13, 43) + i * 0.6) * weekend),
        missed: round((34 + rem(i * i * 5 + i * 11, 29) - i * 0.2) * weekend)
      }
    end
  end

  defp day(date) do
    month =
      case date.month do
        4 -> "Apr"
        5 -> "May"
        6 -> "Jun"
      end

    "#{date.day} #{month}"
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"math"
	"strconv"
	"time"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openChartBarInteractive() Example { return &chartBarInteractive{shown: "answered"} }

type chartBarInteractive struct {
	shown string
}

func (c *chartBarInteractive) handle(e *Event) {
	if e.Name == "show" {
		if what := e.get("what"); what == "answered" || what == "missed" {
			c.shown = what
		}
	}
}

templ (c *chartBarInteractive) view() {
	{{
		days := chartBarInteractiveDays(ctx)
		answeredTotal, missedTotal := 0, 0
		labels := make([]string, len(days))
		values := make([]int, len(days))
		for i, d := range days {
			answeredTotal += d.answered
			missedTotal += d.missed
			labels[i] = d.label
			if c.shown == "missed" {
				values[i] = d.missed
			} else {
				values[i] = d.answered
			}
		}
		choices := []struct {
			key, name string
			total     int
		}{
			{"answered", "Answered", answeredTotal},
			{"missed", "Missed", missedTotal},
		}
		name := choices[0].name
		color := "var(--chart-1)"
		if c.shown == "missed" {
			name = choices[1].name
			color = "var(--chart-2)"
		}
		desc := "Calls day by day, April to June"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis", "axisPointer": map[string]any{"type": "shadow"}},
			"grid":    map[string]any{"left": 16, "right": 24, "top": 12, "bottom": 0},
			"xAxis": map[string]any{
				"type":      "category",
				"data":      labels,
				"axisLine":  map[string]any{"show": false},
				"axisLabel": map[string]any{"hideOverlap": true},
			},
			"yAxis": map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":      name,
					"type":      "bar",
					"data":      values,
					"color":     color,
					"itemStyle": map[string]any{"borderRadius": []int{2, 2, 0, 0}},
				},
			},
		}
	}}
	<div id="example" class="w-full p-6">
		@ui.Card(ui.CardProps{Class: "gap-0 overflow-hidden py-0"}) {
			<div class="flex flex-col border-b sm:flex-row">
				@ui.CardHeader(ui.PartProps{Class: "flex-1 content-center py-5"}) {
					@ui.CardTitle(ui.CardTitleProps{}) {
						Bar with a choice of numbers
					}
					@ui.CardDescription(ui.PartProps{}) {
						{ desc }
					}
				}
				<div role="group" aria-label="What to show" class="flex">
					for _, choice := range choices {
						<button
							type="button"
							aria-pressed={ strconv.FormatBool(choice.key == c.shown) }
							{ moja.OnClick(moja.Post("show"))... }
							phx-value-what={ choice.key }
							class="flex flex-1 flex-col gap-1 border-t px-6 py-4 text-start outline-none not-first:border-s hover:bg-muted/50 focus-visible:ring-[3px] focus-visible:ring-ring focus-visible:ring-inset aria-pressed:bg-muted sm:border-s sm:border-t-0 sm:px-8"
						>
							<span class="text-xs text-muted-foreground">{ choice.name }</span>
							<span class="text-2xl leading-none font-semibold tabular-nums">
								{ chartThousands(choice.total) }
							</span>
						</button>
					}
				</div>
			</div>
			@ui.CardContent(ui.PartProps{Class: "py-6"}) {
				@ui.Chart(ui.ChartProps{
					ID:      "example-chart",
					Class:   "h-64",
					Label:   desc,
					Headers: []string{"Day", name},
					Rows:    chartRows(labels, values),
					Options: opts,
				})
			}
		}
	</div>
}

func chartRows(labels []string, cols ...[]int) [][]any {
	rows := make([][]any, len(labels))
	for i, label := range labels {
		row := make([]any, 1+len(cols))
		row[0] = label
		for j, col := range cols {
			if i < len(col) {
				row[1+j] = col[i]
			}
		}
		rows[i] = row
	}
	return rows
}

type chartBarInteractiveDay struct {
	label            string
	answered, missed int
}

func chartBarInteractiveDays(ctx context.Context) []chartBarInteractiveDay {
	start := time.Date(2026, 4, 1, 0, 0, 0, 0, time.UTC)
	end := time.Date(2026, 6, 30, 0, 0, 0, 0, time.UTC)
	var out []chartBarInteractiveDay
	for d, i := start, 0; !d.After(end); d, i = d.AddDate(0, 0, 1), i+1 {
		weekend := 1.0
		if d.Weekday() == time.Saturday || d.Weekday() == time.Sunday {
			weekend = 0.55
		}
		var month string
		switch d.Month() {
		case 4:
			month = "Apr"
		case 5:
			month = "May"
		case 6:
			month = "Jun"
		}
		out = append(out, chartBarInteractiveDay{
			label:    strconv.Itoa(d.Day()) + " " + month,
			answered: int(math.Round((60.0 + float64((i*i*7+i*13)%43) + float64(i)*0.6) * weekend)),
			missed:   int(math.Round((34.0 + float64((i*i*5+i*11)%29) - float64(i)*0.2) * weekend)),
		})
	}
	return out
}

func chartThousands(n int) string {
	s := strconv.Itoa(n)
	for at := len(s) - 3; at > 0; at -= 3 {
		s = s[:at] + "," + s[at:]
	}
	return s
}
```

## Paa zenye maandishi

```elixir
defmodule MyAppWeb.ChartBarLabels do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    months = [
      "Jan",
      "Feb",
      "Mar",
      "Apr",
      "May",
      "Jun"
    ]

    answered = [420, 510, 468, 590, 640, 702]

    assigns =
      assign(assigns,
        headers: ["Month", "Answered"],
        rows: Enum.zip_with([months, answered], & &1),
        options: %{
          tooltip: %{trigger: "axis", axisPointer: %{type: "shadow"}},
          grid: %{left: 16, right: 16, top: 24, bottom: 0},
          xAxis: %{type: "category", data: months, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Answered",
              type: "bar",
              data: answered,
              itemStyle: %{borderRadius: 6},
              barCategoryGap: "20%",
              label: %{show: true, position: "top", color: "var(--foreground)"}
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-56"
            label="Calls answered, January to June"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          702 calls in June, 10% more than in May.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ chartBarLabels() {
	{{
		months := chartMonths(ctx, 6)
		desc := "Calls answered, January to June"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis", "axisPointer": map[string]any{"type": "shadow"}},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 24, "bottom": 0},
			"xAxis":   map[string]any{"type": "category", "data": months, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":           "Answered",
					"type":           "bar",
					"data":           chartAnswered6,
					"itemStyle":      map[string]any{"borderRadius": 6},
					"barCategoryGap": "20%",
					"label":          map[string]any{"show": true, "position": "top", "color": "var(--foreground)"},
				},
			},
		}
	}}
	@chartCard(
		"Bar with labels",
		desc,
		"702 calls in June, 10% more than in May.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Label:   desc,
			Headers: []string{"Month", "Answered"},
			Rows:    chartRows(months, chartAnswered6),
			Options: opts,
		},
	)
}

var (
	chartAnswered6   = []int{420, 510, 468, 590, 640, 702}
	chartAnswered8   = []int{420, 510, 468, 590, 640, 702, 731, 690}
	chartMissed6     = []int{96, 142, 118, 71, 88, 52}
	chartMissedHigh6 = []int{196, 242, 218, 171, 158, 122}
	chartStaff6      = []int{290, 345, 258, 350, 335, 354}
	chartAssistant6  = []int{130, 165, 210, 240, 305, 348}
	chartPartners6   = []int{84, 72, 96, 118, 104, 131}
	chartVisitors6   = []int{1240, 1810, 1530, 2260, 2410, 2950}
	chartBarDayCalls = []int{12, 18, 9, 22, 27}
)

func chartMonths(ctx context.Context, n int) []string {
	all := []string{
		"Jan",
		"Feb",
		"Mar",
		"Apr",
		"May",
		"Jun",
		"Jul",
		"Aug",
		"Sep",
		"Oct",
		"Nov",
		"Dec",
	}
	if n > len(all) {
		n = len(all)
	}
	return all[:n]
}

func chartRows(labels []string, cols ...[]int) [][]any {
	rows := make([][]any, len(labels))
	for i, label := range labels {
		row := make([]any, 1+len(cols))
		row[0] = label
		for j, col := range cols {
			if i < len(col) {
				row[1+j] = col[i]
			}
		}
		rows[i] = row
	}
	return rows
}

templ chartCard(title, description, footer string, props ui.ChartProps) {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.Card(ui.CardProps{}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					{ title }
				}
				@ui.CardDescription(ui.PartProps{}) {
					{ description }
				}
			}
			@ui.CardContent(ui.PartProps{}) {
				@ui.Chart(props)
			}
			if footer != "" {
				@ui.CardFooter(ui.PartProps{Class: "text-sm"}) {
					{ footer }
				}
			}
		}
	</div>
}
```

## Paa zenye majina ndani

```elixir
defmodule MyAppWeb.ChartBarLabelsInside do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    months = [
      "Jan",
      "Feb",
      "Mar",
      "Apr",
      "May",
      "Jun"
    ]

    answered = [420, 510, 468, 590, 640, 702]

    assigns =
      assign(assigns,
        headers: ["Month", "Answered"],
        rows: Enum.zip_with([months, answered], & &1),
        options: %{
          tooltip: %{trigger: "axis", axisPointer: %{type: "shadow"}},
          grid: %{left: 0, right: 40, top: 0, bottom: 0, containLabel: false},
          xAxis: %{type: "value", axisLabel: %{show: false}, splitLine: %{show: false}},
          yAxis: %{type: "category", data: months, inverse: true, show: false},
          legend: %{show: false},
          series: [
            %{
              name: "Answered",
              type: "bar",
              data: answered,
              itemStyle: %{borderRadius: 6},
              barCategoryGap: "20%",
              label: %{show: true, position: "insideLeft", formatter: "{b}", color: "white"}
            },
            # The numbers: a second, empty bar over the first.
            %{
              name: "Answered",
              type: "bar",
              data: answered,
              barGap: "-100%",
              silent: true,
              tooltip: %{show: false},
              itemStyle: %{color: "transparent"},
              label: %{show: true, position: "right", color: "var(--foreground)"}
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-56"
            label="Calls answered, January to June"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          702 calls in June, 10% more than in May.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ chartBarLabelsInside() {
	{{
		months := chartMonths(ctx, 6)
		desc := "Calls answered, January to June"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis", "axisPointer": map[string]any{"type": "shadow"}},
			"grid":    map[string]any{"left": 0, "right": 40, "top": 0, "bottom": 0, "containLabel": false},
			"xAxis":   map[string]any{"type": "value", "axisLabel": map[string]any{"show": false}, "splitLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "category", "data": months, "inverse": true, "show": false},
			"legend":  map[string]any{"show": false},
			"series": []map[string]any{
				{
					"name":           "Answered",
					"type":           "bar",
					"data":           chartAnswered6,
					"itemStyle":      map[string]any{"borderRadius": 6},
					"barCategoryGap": "20%",
					"label":          map[string]any{"show": true, "position": "insideLeft", "formatter": "{b}", "color": "white"},
				},
				{
					"name":      "Answered",
					"type":      "bar",
					"data":      chartAnswered6,
					"barGap":    "-100%",
					"silent":    true,
					"tooltip":   map[string]any{"show": false},
					"itemStyle": map[string]any{"color": "transparent"},
					"label":     map[string]any{"show": true, "position": "right", "color": "var(--foreground)"},
				},
			},
		}
	}}
	@chartCard(
		"Bar with names inside",
		desc,
		"702 calls in June, 10% more than in May.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Label:   desc,
			Headers: []string{"Month", "Answered"},
			Rows:    chartRows(months, chartAnswered6),
			Options: opts,
		},
	)
}

var (
	chartAnswered6   = []int{420, 510, 468, 590, 640, 702}
	chartAnswered8   = []int{420, 510, 468, 590, 640, 702, 731, 690}
	chartMissed6     = []int{96, 142, 118, 71, 88, 52}
	chartMissedHigh6 = []int{196, 242, 218, 171, 158, 122}
	chartStaff6      = []int{290, 345, 258, 350, 335, 354}
	chartAssistant6  = []int{130, 165, 210, 240, 305, 348}
	chartPartners6   = []int{84, 72, 96, 118, 104, 131}
	chartVisitors6   = []int{1240, 1810, 1530, 2260, 2410, 2950}
	chartBarDayCalls = []int{12, 18, 9, 22, 27}
)

func chartMonths(ctx context.Context, n int) []string {
	all := []string{
		"Jan",
		"Feb",
		"Mar",
		"Apr",
		"May",
		"Jun",
		"Jul",
		"Aug",
		"Sep",
		"Oct",
		"Nov",
		"Dec",
	}
	if n > len(all) {
		n = len(all)
	}
	return all[:n]
}

func chartRows(labels []string, cols ...[]int) [][]any {
	rows := make([][]any, len(labels))
	for i, label := range labels {
		row := make([]any, 1+len(cols))
		row[0] = label
		for j, col := range cols {
			if i < len(col) {
				row[1+j] = col[i]
			}
		}
		rows[i] = row
	}
	return rows
}

templ chartCard(title, description, footer string, props ui.ChartProps) {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.Card(ui.CardProps{}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					{ title }
				}
				@ui.CardDescription(ui.PartProps{}) {
					{ description }
				}
			}
			@ui.CardContent(ui.PartProps{}) {
				@ui.Chart(props)
			}
			if footer != "" {
				@ui.CardFooter(ui.PartProps{Class: "text-sm"}) {
					{ footer }
				}
			}
		}
	</div>
}
```

## Paa za rangi nyingi

```elixir
defmodule MyAppWeb.ChartBarMixed do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    names = [
      "Phone",
      "Chat",
      "Web chat",
      "SMS",
      "Other"
    ]

    values = [312, 268, 174, 96, 50]

    assigns =
      assign(assigns,
        headers: ["Channel", "Calls"],
        rows: Enum.zip_with([names, values], & &1),
        options: %{
          tooltip: %{trigger: "axis", axisPointer: %{type: "shadow"}},
          grid: %{left: 24, right: 16, top: 0, bottom: 0},
          xAxis: %{type: "value", axisLabel: %{show: false}, splitLine: %{show: false}},
          yAxis: %{type: "category", data: names, inverse: true, axisLine: %{show: false}},
          series: [
            %{
              name: "Calls",
              type: "bar",
              data:
                Enum.with_index(values, fn value, i ->
                  %{value: value, itemStyle: %{color: "var(--chart-#{i + 1})"}}
                end),
              itemStyle: %{borderRadius: 6},
              barCategoryGap: "20%"
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-56"
            label="900 calls in June, by channel"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          The phone brings 35% of the calls.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import (
	"context"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ chartBarMixed() {
	{{
		names := chartChannelNames(ctx)
		data := make([]map[string]any, len(chartChannelValues))
		for i, v := range chartChannelValues {
			data[i] = map[string]any{
				"value":     v,
				"itemStyle": map[string]any{"color": "var(--chart-" + strconv.Itoa(i+1) + ")"},
			}
		}
		desc := "900 calls in June, by channel"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis", "axisPointer": map[string]any{"type": "shadow"}},
			"grid":    map[string]any{"left": 24, "right": 16, "top": 0, "bottom": 0},
			"xAxis":   map[string]any{"type": "value", "axisLabel": map[string]any{"show": false}, "splitLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "category", "data": names, "inverse": true, "axisLine": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":           "Calls",
					"type":           "bar",
					"data":           data,
					"itemStyle":      map[string]any{"borderRadius": 6},
					"barCategoryGap": "20%",
				},
			},
		}
	}}
	@chartCard(
		"Bar in many colours",
		desc,
		"The phone brings 35% of the calls.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Label:   desc,
			Headers: []string{"Channel", "Calls"},
			Rows:    chartRows(names, chartChannelValues),
			Options: opts,
		},
	)
}

func chartRows(labels []string, cols ...[]int) [][]any {
	rows := make([][]any, len(labels))
	for i, label := range labels {
		row := make([]any, 1+len(cols))
		row[0] = label
		for j, col := range cols {
			if i < len(col) {
				row[1+j] = col[i]
			}
		}
		rows[i] = row
	}
	return rows
}

templ chartCard(title, description, footer string, props ui.ChartProps) {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.Card(ui.CardProps{}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					{ title }
				}
				@ui.CardDescription(ui.PartProps{}) {
					{ description }
				}
			}
			@ui.CardContent(ui.PartProps{}) {
				@ui.Chart(props)
			}
			if footer != "" {
				@ui.CardFooter(ui.PartProps{Class: "text-sm"}) {
					{ footer }
				}
			}
		}
	</div>
}

var chartChannelValues = []int{312, 268, 174, 96, 50}

func chartChannelNames(ctx context.Context) []string {
	return []string{
		"Phone",
		"Chat",
		"Web chat",
		"SMS",
		"Other",
	}
}
```

## Paa kwa vikundi

```elixir
defmodule MyAppWeb.ChartBarMultiple do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    months = [
      "Jan",
      "Feb",
      "Mar",
      "Apr",
      "May",
      "Jun"
    ]

    answered = [420, 510, 468, 590, 640, 702]
    missed = [96, 142, 118, 71, 88, 52]

    assigns =
      assign(assigns,
        headers: [
          "Month",
          "Answered",
          "Missed"
        ],
        rows: Enum.zip_with([months, answered, missed], & &1),
        options: %{
          tooltip: %{trigger: "axis", axisPointer: %{type: "shadow"}},
          grid: %{left: 16, right: 16, top: 12, bottom: 32},
          legend: %{bottom: 0},
          xAxis: %{type: "category", data: months, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Answered",
              type: "bar",
              data: answered,
              itemStyle: %{borderRadius: 4},
              barGap: "10%"
            },
            %{
              name: "Missed",
              type: "bar",
              data: missed,
              itemStyle: %{borderRadius: 4}
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-56"
            label="Answered and missed calls, January to June"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          52 missed calls in June, the fewest this year.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ chartBarMultiple() {
	{{
		months := chartMonths(ctx, 6)
		desc := "Answered and missed calls, January to June"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis", "axisPointer": map[string]any{"type": "shadow"}},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 32},
			"legend":  map[string]any{"bottom": 0},
			"xAxis":   map[string]any{"type": "category", "data": months, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":      "Answered",
					"type":      "bar",
					"data":      chartAnswered6,
					"itemStyle": map[string]any{"borderRadius": 4},
					"barGap":    "10%",
				},
				{
					"name":      "Missed",
					"type":      "bar",
					"data":      chartMissed6,
					"itemStyle": map[string]any{"borderRadius": 4},
				},
			},
		}
	}}
	@chartCard(
		"Grouped bar",
		desc,
		"52 missed calls in June, the fewest this year.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Label:   desc,
			Headers: []string{"Month", "Answered", "Missed"},
			Rows:    chartRows(months, chartAnswered6, chartMissed6),
			Options: opts,
		},
	)
}

var (
	chartAnswered6   = []int{420, 510, 468, 590, 640, 702}
	chartAnswered8   = []int{420, 510, 468, 590, 640, 702, 731, 690}
	chartMissed6     = []int{96, 142, 118, 71, 88, 52}
	chartMissedHigh6 = []int{196, 242, 218, 171, 158, 122}
	chartStaff6      = []int{290, 345, 258, 350, 335, 354}
	chartAssistant6  = []int{130, 165, 210, 240, 305, 348}
	chartPartners6   = []int{84, 72, 96, 118, 104, 131}
	chartVisitors6   = []int{1240, 1810, 1530, 2260, 2410, 2950}
	chartBarDayCalls = []int{12, 18, 9, 22, 27}
)

func chartMonths(ctx context.Context, n int) []string {
	all := []string{
		"Jan",
		"Feb",
		"Mar",
		"Apr",
		"May",
		"Jun",
		"Jul",
		"Aug",
		"Sep",
		"Oct",
		"Nov",
		"Dec",
	}
	if n > len(all) {
		n = len(all)
	}
	return all[:n]
}

func chartRows(labels []string, cols ...[]int) [][]any {
	rows := make([][]any, len(labels))
	for i, label := range labels {
		row := make([]any, 1+len(cols))
		row[0] = label
		for j, col := range cols {
			if i < len(col) {
				row[1+j] = col[i]
			}
		}
		rows[i] = row
	}
	return rows
}

templ chartCard(title, description, footer string, props ui.ChartProps) {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.Card(ui.CardProps{}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					{ title }
				}
				@ui.CardDescription(ui.PartProps{}) {
					{ description }
				}
			}
			@ui.CardContent(ui.PartProps{}) {
				@ui.Chart(props)
			}
			if footer != "" {
				@ui.CardFooter(ui.PartProps{Class: "text-sm"}) {
					{ footer }
				}
			}
		}
	</div>
}
```

## Paa chini ya sifuri

```elixir
defmodule MyAppWeb.ChartBarNegative do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    months = [
      "Jan",
      "Feb",
      "Mar",
      "Apr",
      "May",
      "Jun"
    ]

    change = [38, 52, -21, 44, -35, 61]

    assigns =
      assign(assigns,
        headers: ["Month", "Net change"],
        rows: Enum.zip_with([months, change], & &1),
        options: %{
          tooltip: %{trigger: "axis", axisPointer: %{type: "shadow"}},
          grid: %{left: 16, right: 16, top: 20, bottom: 20},
          xAxis: %{type: "category", data: months, show: false},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Net change",
              type: "bar",
              data:
                Enum.map(change, fn value ->
                  %{
                    value: value,
                    itemStyle: %{
                      color: if(value < 0, do: "var(--chart-2)", else: "var(--chart-1)")
                    },
                    label: %{position: if(value < 0, do: "bottom", else: "top")}
                  }
                end),
              itemStyle: %{borderRadius: 4},
              barCategoryGap: "20%",
              label: %{show: true, formatter: "{b}", color: "var(--foreground)"}
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-56"
            label="Change in the number of customers"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          139 more customers than in December.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ chartBarNegative() {
	{{
		months := chartMonths(ctx, 6)
		change := []int{38, 52, -21, 44, -35, 61}
		data := make([]map[string]any, len(change))
		for i, v := range change {
			color := "var(--chart-1)"
			pos := "top"
			if v < 0 {
				color = "var(--chart-2)"
				pos = "bottom"
			}
			data[i] = map[string]any{
				"value":     v,
				"itemStyle": map[string]any{"color": color},
				"label":     map[string]any{"position": pos},
			}
		}
		desc := "Change in the number of customers"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis", "axisPointer": map[string]any{"type": "shadow"}},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 20, "bottom": 20},
			"xAxis":   map[string]any{"type": "category", "data": months, "show": false},
			"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":           "Net change",
					"type":           "bar",
					"data":           data,
					"itemStyle":      map[string]any{"borderRadius": 4},
					"barCategoryGap": "20%",
					"label":          map[string]any{"show": true, "formatter": "{b}", "color": "var(--foreground)"},
				},
			},
		}
	}}
	@chartCard(
		"Bar below zero",
		desc,
		"139 more customers than in December.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Label:   desc,
			Headers: []string{"Month", "Net change"},
			Rows:    chartRows(months, change),
			Options: opts,
		},
	)
}

func chartMonths(ctx context.Context, n int) []string {
	all := []string{
		"Jan",
		"Feb",
		"Mar",
		"Apr",
		"May",
		"Jun",
		"Jul",
		"Aug",
		"Sep",
		"Oct",
		"Nov",
		"Dec",
	}
	if n > len(all) {
		n = len(all)
	}
	return all[:n]
}

func chartRows(labels []string, cols ...[]int) [][]any {
	rows := make([][]any, len(labels))
	for i, label := range labels {
		row := make([]any, 1+len(cols))
		row[0] = label
		for j, col := range cols {
			if i < len(col) {
				row[1+j] = col[i]
			}
		}
		rows[i] = row
	}
	return rows
}

templ chartCard(title, description, footer string, props ui.ChartProps) {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.Card(ui.CardProps{}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					{ title }
				}
				@ui.CardDescription(ui.PartProps{}) {
					{ description }
				}
			}
			@ui.CardContent(ui.PartProps{}) {
				@ui.Chart(props)
			}
			if footer != "" {
				@ui.CardFooter(ui.PartProps{Class: "text-sm"}) {
					{ footer }
				}
			}
		}
	</div>
}
```

## Paa zenye mstari wa nje

```elixir
defmodule MyAppWeb.ChartBarOutline do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    months = [
      "Jan",
      "Feb",
      "Mar",
      "Apr",
      "May",
      "Jun"
    ]

    staff = [290, 345, 258, 350, 335, 354]
    assistant = [130, 165, 210, 240, 305, 348]

    assigns =
      assign(assigns,
        headers: [
          "Month",
          "Staff",
          "Assistant"
        ],
        rows: Enum.zip_with([months, staff, assistant], & &1),
        options: %{
          tooltip: %{trigger: "axis", axisPointer: %{type: "shadow"}},
          grid: %{left: 16, right: 16, top: 12, bottom: 32},
          legend: %{bottom: 0},
          xAxis: %{type: "category", data: months, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Staff",
              type: "bar",
              data: staff,
              barGap: "12%",
              itemStyle: %{borderRadius: [6, 6, 0, 0]}
            },
            %{
              name: "Assistant",
              type: "bar",
              data: assistant,
              itemStyle: %{borderRadius: [6, 6, 0, 0]}
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-56"
            fill="outline"
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          The assistant answers almost as many as the staff now.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ chartBarOutline() {
	{{
		months := chartMonths(ctx, 6)
		desc := "Answered calls, by staff and by the assistant"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis", "axisPointer": map[string]any{"type": "shadow"}},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 32},
			"legend":  map[string]any{"bottom": 0},
			"xAxis":   map[string]any{"type": "category", "data": months, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":      "Staff",
					"type":      "bar",
					"data":      chartStaff6,
					"barGap":    "12%",
					"itemStyle": map[string]any{"borderRadius": []int{6, 6, 0, 0}},
				},
				{
					"name":      "Assistant",
					"type":      "bar",
					"data":      chartAssistant6,
					"itemStyle": map[string]any{"borderRadius": []int{6, 6, 0, 0}},
				},
			},
		}
	}}
	@chartCard(
		"Bar with an outline",
		desc,
		"The assistant answers almost as many as the staff now.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Fill:    "outline",
			Label:   desc,
			Headers: []string{"Month", "Staff", "Assistant"},
			Rows:    chartRows(months, chartStaff6, chartAssistant6),
			Options: opts,
		},
	)
}

var (
	chartAnswered6   = []int{420, 510, 468, 590, 640, 702}
	chartAnswered8   = []int{420, 510, 468, 590, 640, 702, 731, 690}
	chartMissed6     = []int{96, 142, 118, 71, 88, 52}
	chartMissedHigh6 = []int{196, 242, 218, 171, 158, 122}
	chartStaff6      = []int{290, 345, 258, 350, 335, 354}
	chartAssistant6  = []int{130, 165, 210, 240, 305, 348}
	chartPartners6   = []int{84, 72, 96, 118, 104, 131}
	chartVisitors6   = []int{1240, 1810, 1530, 2260, 2410, 2950}
	chartBarDayCalls = []int{12, 18, 9, 22, 27}
)

func chartMonths(ctx context.Context, n int) []string {
	all := []string{
		"Jan",
		"Feb",
		"Mar",
		"Apr",
		"May",
		"Jun",
		"Jul",
		"Aug",
		"Sep",
		"Oct",
		"Nov",
		"Dec",
	}
	if n > len(all) {
		n = len(all)
	}
	return all[:n]
}

func chartRows(labels []string, cols ...[]int) [][]any {
	rows := make([][]any, len(labels))
	for i, label := range labels {
		row := make([]any, 1+len(cols))
		row[0] = label
		for j, col := range cols {
			if i < len(col) {
				row[1+j] = col[i]
			}
		}
		rows[i] = row
	}
	return rows
}

templ chartCard(title, description, footer string, props ui.ChartProps) {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.Card(ui.CardProps{}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					{ title }
				}
				@ui.CardDescription(ui.PartProps{}) {
					{ description }
				}
			}
			@ui.CardContent(ui.PartProps{}) {
				@ui.Chart(props)
			}
			if footer != "" {
				@ui.CardFooter(ui.PartProps{Class: "text-sm"}) {
					{ footer }
				}
			}
		}
	</div>
}
```

## Paa zenye mwezi ambao haujaisha

```elixir
defmodule MyAppWeb.ChartBarPending do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    months = [
      "Jan",
      "Feb",
      "Mar",
      "Apr",
      "May",
      "Jun",
      "Jul",
      "Aug"
    ]

    answered = [420, 510, 468, 590, 640, 702, 731, 410]

    assigns =
      assign(assigns,
        headers: ["Month", "Answered"],
        rows: Enum.zip_with([months, answered], & &1),
        options: %{
          tooltip: %{trigger: "axis", axisPointer: %{type: "shadow"}},
          grid: %{left: 16, right: 16, top: 12, bottom: 6},
          xAxis: %{type: "category", data: months, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Answered",
              type: "bar",
              data: answered,
              pending: 1,
              barCategoryGap: "30%",
              itemStyle: %{borderRadius: [6, 6, 0, 0]}
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-56"
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          The last bar has stripes: August is not over.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ chartBarPending() {
	{{
		months := chartMonths(ctx, 8)
		answered := []int{420, 510, 468, 590, 640, 702, 731, 410}
		desc := "Calls answered, August so far"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis", "axisPointer": map[string]any{"type": "shadow"}},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 6},
			"xAxis":   map[string]any{"type": "category", "data": months, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":           "Answered",
					"type":           "bar",
					"data":           answered,
					"pending":        1,
					"barCategoryGap": "30%",
					"itemStyle":      map[string]any{"borderRadius": []int{6, 6, 0, 0}},
				},
			},
		}
	}}
	@chartCard(
		"Bar with a month that is not over",
		desc,
		"The last bar has stripes: August is not over.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Label:   desc,
			Headers: []string{"Month", "Answered"},
			Rows:    chartRows(months, answered),
			Options: opts,
		},
	)
}

func chartMonths(ctx context.Context, n int) []string {
	all := []string{
		"Jan",
		"Feb",
		"Mar",
		"Apr",
		"May",
		"Jun",
		"Jul",
		"Aug",
		"Sep",
		"Oct",
		"Nov",
		"Dec",
	}
	if n > len(all) {
		n = len(all)
	}
	return all[:n]
}

func chartRows(labels []string, cols ...[]int) [][]any {
	rows := make([][]any, len(labels))
	for i, label := range labels {
		row := make([]any, 1+len(cols))
		row[0] = label
		for j, col := range cols {
			if i < len(col) {
				row[1+j] = col[i]
			}
		}
		rows[i] = row
	}
	return rows
}

templ chartCard(title, description, footer string, props ui.ChartProps) {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.Card(ui.CardProps{}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					{ title }
				}
				@ui.CardDescription(ui.PartProps{}) {
					{ description }
				}
			}
			@ui.CardContent(ui.PartProps{}) {
				@ui.Chart(props)
			}
			if footer != "" {
				@ui.CardFooter(ui.PartProps{Class: "text-sm"}) {
					{ footer }
				}
			}
		}
	</div>
}
```

## Paa zilizorundikwa

```elixir
defmodule MyAppWeb.ChartBarStacked do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    months = [
      "Jan",
      "Feb",
      "Mar",
      "Apr",
      "May",
      "Jun"
    ]

    desktop = [310, 342, 298, 365, 402, 420]
    mobile = [280, 325, 390, 455, 510, 588]

    assigns =
      assign(assigns,
        headers: [
          "Month",
          "Desktop",
          "Mobile"
        ],
        rows: Enum.zip_with([months, desktop, mobile], & &1),
        options: %{
          tooltip: %{trigger: "axis", axisPointer: %{type: "shadow"}},
          grid: %{left: 16, right: 16, top: 12, bottom: 32},
          legend: %{bottom: 0},
          xAxis: %{type: "category", data: months, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Desktop",
              type: "bar",
              data: desktop,
              stack: "total",
              barCategoryGap: "25%",
              itemStyle: %{borderColor: "var(--card)", borderWidth: 1, borderRadius: 4}
            },
            %{
              name: "Mobile",
              type: "bar",
              data: mobile,
              stack: "total",
              barCategoryGap: "25%",
              itemStyle: %{borderColor: "var(--card)", borderWidth: 1, borderRadius: 4}
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-56"
            label="Visitors by device, January to June"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          More visitors come on a mobile phone since March.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ chartBarStacked() {
	{{
		months := chartMonths(ctx, 6)
		desktop := []int{310, 342, 298, 365, 402, 420}
		mobile := []int{280, 325, 390, 455, 510, 588}
		desc := "Visitors by device, January to June"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis", "axisPointer": map[string]any{"type": "shadow"}},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 32},
			"legend":  map[string]any{"bottom": 0},
			"xAxis":   map[string]any{"type": "category", "data": months, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":           "Desktop",
					"type":           "bar",
					"data":           desktop,
					"stack":          "total",
					"barCategoryGap": "25%",
					"itemStyle":      map[string]any{"borderColor": "var(--card)", "borderWidth": 1, "borderRadius": 4},
				},
				{
					"name":           "Mobile",
					"type":           "bar",
					"data":           mobile,
					"stack":          "total",
					"barCategoryGap": "25%",
					"itemStyle":      map[string]any{"borderColor": "var(--card)", "borderWidth": 1, "borderRadius": 4},
				},
			},
		}
	}}
	@chartCard(
		"Stacked bar",
		desc,
		"More visitors come on a mobile phone since March.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Label:   desc,
			Headers: []string{"Month", "Desktop", "Mobile"},
			Rows:    chartRows(months, desktop, mobile),
			Options: opts,
		},
	)
}

func chartMonths(ctx context.Context, n int) []string {
	all := []string{
		"Jan",
		"Feb",
		"Mar",
		"Apr",
		"May",
		"Jun",
		"Jul",
		"Aug",
		"Sep",
		"Oct",
		"Nov",
		"Dec",
	}
	if n > len(all) {
		n = len(all)
	}
	return all[:n]
}

func chartRows(labels []string, cols ...[]int) [][]any {
	rows := make([][]any, len(labels))
	for i, label := range labels {
		row := make([]any, 1+len(cols))
		row[0] = label
		for j, col := range cols {
			if i < len(col) {
				row[1+j] = col[i]
			}
		}
		rows[i] = row
	}
	return rows
}

templ chartCard(title, description, footer string, props ui.ChartProps) {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.Card(ui.CardProps{}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					{ title }
				}
				@ui.CardDescription(ui.PartProps{}) {
					{ description }
				}
			}
			@ui.CardContent(ui.PartProps{}) {
				@ui.Chart(props)
			}
			if footer != "" {
				@ui.CardFooter(ui.PartProps{Class: "text-sm"}) {
					{ footer }
				}
			}
		}
	</div>
}
```

## Paa kwenye njia

```elixir
defmodule MyAppWeb.ChartBarTrack do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    days = [
      "Mon",
      "Tue",
      "Wed",
      "Thu",
      "Fri",
      "Sat",
      "Sun"
    ]

    hours = [18, 20, 19, 22, 24, 14, 10]

    assigns =
      assign(assigns,
        headers: ["Day", "Hours"],
        rows: Enum.zip_with([days, hours], & &1),
        options: %{
          tooltip: %{trigger: "axis", axisPointer: %{type: "shadow"}},
          grid: %{left: 16, right: 16, top: 12, bottom: 0},
          xAxis: %{type: "category", data: days, axisLine: %{show: false}},
          yAxis: %{type: "value", max: 24, axisLabel: %{show: false}, splitLine: %{show: false}},
          series: [
            %{
              name: "Hours",
              type: "bar",
              data: hours,
              barWidth: 16,
              itemStyle: %{borderRadius: 8},
              showBackground: true,
              backgroundStyle: %{color: "var(--muted)", borderRadius: 8}
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-56"
            label="Hours covered, out of 24"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Only Friday is covered day and night.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ chartBarTrack() {
	{{
		days := []string{
			"Mon", "Tue", "Wed",
			"Thu", "Fri", "Sat", "Sun",
		}
		hours := []int{18, 20, 19, 22, 24, 14, 10}
		desc := "Hours covered, out of 24"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis", "axisPointer": map[string]any{"type": "shadow"}},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 0},
			"xAxis":   map[string]any{"type": "category", "data": days, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "max": 24, "axisLabel": map[string]any{"show": false}, "splitLine": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":            "Hours",
					"type":            "bar",
					"data":            hours,
					"barWidth":        16,
					"itemStyle":       map[string]any{"borderRadius": 8},
					"showBackground":  true,
					"backgroundStyle": map[string]any{"color": "var(--muted)", "borderRadius": 8},
				},
			},
		}
	}}
	@chartCard(
		"Bar on a track",
		desc,
		"Only Friday is covered day and night.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Label:   desc,
			Headers: []string{"Day", "Hours"},
			Rows:    chartRows(days, hours),
			Options: opts,
		},
	)
}

func chartRows(labels []string, cols ...[]int) [][]any {
	rows := make([][]any, len(labels))
	for i, label := range labels {
		row := make([]any, 1+len(cols))
		row[0] = label
		for j, col := range cols {
			if i < len(col) {
				row[1+j] = col[i]
			}
		}
		rows[i] = row
	}
	return rows
}

templ chartCard(title, description, footer string, props ui.ChartProps) {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.Card(ui.CardProps{}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					{ title }
				}
				@ui.CardDescription(ui.PartProps{}) {
					{ description }
				}
			}
			@ui.CardContent(ui.PartProps{}) {
				@ui.Chart(props)
			}
			if footer != "" {
				@ui.CardFooter(ui.PartProps{Class: "text-sm"}) {
					{ footer }
				}
			}
		}
	</div>
}
```

## Paa

```elixir
defmodule MyAppWeb.ChartBarVertical do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    months = [
      "Jan",
      "Feb",
      "Mar",
      "Apr",
      "May",
      "Jun"
    ]

    answered = [420, 510, 468, 590, 640, 702]

    assigns =
      assign(assigns,
        headers: ["Month", "Answered"],
        rows: Enum.zip_with([months, answered], & &1),
        options: %{
          tooltip: %{trigger: "axis", axisPointer: %{type: "shadow"}},
          grid: %{left: 16, right: 16, top: 12, bottom: 0},
          xAxis: %{type: "category", data: months, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Answered",
              type: "bar",
              data: answered,
              itemStyle: %{borderRadius: 6},
              barCategoryGap: "20%"
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-56"
            label="Calls answered, January to June"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          702 calls in June, 10% more than in May.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ chartBarVertical() {
	{{
		months := chartMonths(ctx, 6)
		desc := "Calls answered, January to June"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis", "axisPointer": map[string]any{"type": "shadow"}},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 0},
			"xAxis":   map[string]any{"type": "category", "data": months, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":           "Answered",
					"type":           "bar",
					"data":           chartAnswered6,
					"itemStyle":      map[string]any{"borderRadius": 6},
					"barCategoryGap": "20%",
				},
			},
		}
	}}
	@chartCard(
		"Bar",
		desc,
		"702 calls in June, 10% more than in May.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Label:   desc,
			Headers: []string{"Month", "Answered"},
			Rows:    chartRows(months, chartAnswered6),
			Options: opts,
		},
	)
}

var (
	chartAnswered6   = []int{420, 510, 468, 590, 640, 702}
	chartAnswered8   = []int{420, 510, 468, 590, 640, 702, 731, 690}
	chartMissed6     = []int{96, 142, 118, 71, 88, 52}
	chartMissedHigh6 = []int{196, 242, 218, 171, 158, 122}
	chartStaff6      = []int{290, 345, 258, 350, 335, 354}
	chartAssistant6  = []int{130, 165, 210, 240, 305, 348}
	chartPartners6   = []int{84, 72, 96, 118, 104, 131}
	chartVisitors6   = []int{1240, 1810, 1530, 2260, 2410, 2950}
	chartBarDayCalls = []int{12, 18, 9, 22, 27}
)

func chartMonths(ctx context.Context, n int) []string {
	all := []string{
		"Jan",
		"Feb",
		"Mar",
		"Apr",
		"May",
		"Jun",
		"Jul",
		"Aug",
		"Sep",
		"Oct",
		"Nov",
		"Dec",
	}
	if n > len(all) {
		n = len(all)
	}
	return all[:n]
}

func chartRows(labels []string, cols ...[]int) [][]any {
	rows := make([][]any, len(labels))
	for i, label := range labels {
		row := make([]any, 1+len(cols))
		row[0] = label
		for j, col := range cols {
			if i < len(col) {
				row[1+j] = col[i]
			}
		}
		rows[i] = row
	}
	return rows
}

templ chartCard(title, description, footer string, props ui.ChartProps) {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.Card(ui.CardProps{}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					{ title }
				}
				@ui.CardDescription(ui.PartProps{}) {
					{ description }
				}
			}
			@ui.CardContent(ui.PartProps{}) {
				@ui.Chart(props)
			}
			if footer != "" {
				@ui.CardFooter(ui.PartProps{Class: "text-sm"}) {
					{ footer }
				}
			}
		}
	</div>
}
```
