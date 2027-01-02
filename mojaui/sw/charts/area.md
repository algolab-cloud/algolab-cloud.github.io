# Chati za eneo

## Eneo lenye mihimili

```elixir
defmodule MyAppWeb.ChartAreaAxes do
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
          tooltip: %{trigger: "axis"},
          grid: %{left: 12, right: 16, top: 12, bottom: 0},
          legend: %{show: false},
          xAxis: %{type: "category", data: months, boundaryGap: false},
          yAxis: %{type: "value", splitNumber: 4, axisLine: %{show: true}},
          series: [
            %{
              name: "Answered",
              type: "line",
              data: answered,
              smooth: true,
              symbol: "none",
              areaStyle: %{opacity: 0.25}
            },
            %{
              name: "Missed",
              type: "line",
              data: missed,
              smooth: true,
              symbol: "none",
              areaStyle: %{opacity: 0.25}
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

templ chartAreaAxes() {
	{{
		months := chartMonths(ctx, 6)
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis"},
			"grid":    map[string]any{"left": 12, "right": 16, "top": 12, "bottom": 0},
			"legend":  map[string]any{"show": false},
			"xAxis":   map[string]any{"type": "category", "data": months, "boundaryGap": false},
			"yAxis":   map[string]any{"type": "value", "splitNumber": 4, "axisLine": map[string]any{"show": true}},
			"series": []map[string]any{
				{
					"name":      "Answered",
					"type":      "line",
					"data":      chartAnswered6,
					"smooth":    true,
					"symbol":    "none",
					"areaStyle": map[string]any{"opacity": 0.25},
				},
				{
					"name":      "Missed",
					"type":      "line",
					"data":      chartMissed6,
					"smooth":    true,
					"symbol":    "none",
					"areaStyle": map[string]any{"opacity": 0.25},
				},
			},
		}
	}}
	@chartCard(
		"Area with axes",
		"Answered and missed calls, January to June",
		"52 missed calls in June, the fewest this year.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Label:   "Answered and missed calls, January to June",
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

## Eneo

```elixir
defmodule MyAppWeb.ChartAreaBasic do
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
          tooltip: %{trigger: "axis"},
          grid: %{left: 16, right: 16, top: 12, bottom: 0},
          xAxis: %{type: "category", data: months, boundaryGap: false, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Answered",
              type: "line",
              data: answered,
              smooth: true,
              symbol: "none",
              areaStyle: %{opacity: 0.25}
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

templ chartAreaBasic() {
	{{
		months := chartMonths(ctx, 6)
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis"},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 0},
			"xAxis":   map[string]any{"type": "category", "data": months, "boundaryGap": false, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":      "Answered",
					"type":      "line",
					"data":      chartAnswered6,
					"smooth":    true,
					"symbol":    "none",
					"areaStyle": map[string]any{"opacity": 0.25},
				},
			},
		}
	}}
	@chartCard(
		"Area",
		"Calls answered, January to June",
		"702 calls in June, 10% more than in May.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Label:   "Calls answered, January to June",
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

## Eneo la kukuza

```elixir
defmodule MyAppWeb.ChartAreaBrush do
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
          tooltip: %{trigger: "axis"},
          grid: %{left: 16, right: 24, top: 12},
          xAxis: %{
            type: "category",
            data: days,
            boundaryGap: false,
            axisLine: %{show: false},
            axisLabel: %{hideOverlap: true}
          },
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Calls",
              type: "line",
              data: calls,
              smooth: true,
              symbol: "none",
              lineStyle: %{width: 2},
              areaStyle: %{}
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
            fill="gradient"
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

templ chartAreaBrush() {
	{{
		days, calls := chartAreaBrushDays(ctx)
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis"},
			"grid":    map[string]any{"left": 16, "right": 24, "top": 12},
			"xAxis": map[string]any{
				"type":        "category",
				"data":        days,
				"boundaryGap": false,
				"axisLine":    map[string]any{"show": false},
				"axisLabel":   map[string]any{"hideOverlap": true},
			},
			"yAxis": map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":      "Calls",
					"type":      "line",
					"data":      calls,
					"smooth":    true,
					"symbol":    "none",
					"lineStyle": map[string]any{"width": 2},
					"areaStyle": map[string]any{},
				},
			},
		}
		desc := "Calls day by day, April to June"
	}}
	@chartCard(
		"Area to zoom in on",
		desc,
		"Drag the ends of the strip to see fewer days.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-72",
			Fill:    "gradient",
			Brush:   true,
			Label:   desc,
			Headers: []string{"Day", "Calls"},
			Rows:    chartRows(days, calls),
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

func chartAreaBrushDays(ctx context.Context) ([]string, []int) {
	start := time.Date(2026, 4, 1, 0, 0, 0, 0, time.UTC)
	end := time.Date(2026, 6, 30, 0, 0, 0, 0, time.UTC)
	var days []string
	var calls []int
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
		days = append(days, strconv.Itoa(d.Day())+" "+month)
		val := int(math.Round((60.0 + float64((i*i*7+i*13)%43) + float64(i)*0.6) * weekend))
		calls = append(calls, val)
	}
	return days, calls
}
```

## Eneo linalofifia kwenda juu

```elixir
defmodule MyAppWeb.ChartAreaFade do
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
          tooltip: %{trigger: "axis"},
          grid: %{left: 16, right: 16, top: 12, bottom: 6},
          xAxis: %{type: "category", data: months, boundaryGap: false, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Answered",
              type: "line",
              data: answered,
              smooth: true,
              symbol: "none",
              lineStyle: %{width: 2},
              areaStyle: %{}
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
            fill="fade"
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

templ chartAreaFade() {
	{{
		months := chartMonths(ctx, 6)
		desc := "Calls answered, January to June"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis"},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 6},
			"xAxis":   map[string]any{"type": "category", "data": months, "boundaryGap": false, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":      "Answered",
					"type":      "line",
					"data":      chartAnswered6,
					"smooth":    true,
					"symbol":    "none",
					"lineStyle": map[string]any{"width": 2},
					"areaStyle": map[string]any{},
				},
			},
		}
	}}
	@chartCard(
		"Area that fades upwards",
		desc,
		"702 calls in June, 10% more than in May.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Fill:    "fade",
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

## Eneo lenye pengo

```elixir
defmodule MyAppWeb.ChartAreaGap do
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

    # `nil` is a month with no numbers, not a month with no calls.
    answered = [420, 510, nil, 590, 640, 702]

    assigns =
      assign(assigns,
        headers: ["Month", "Answered"],
        rows: Enum.zip_with([months, answered], & &1),
        options: %{
          tooltip: %{trigger: "axis"},
          grid: %{left: 16, right: 16, top: 12, bottom: 0},
          xAxis: %{type: "category", data: months, boundaryGap: false, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Answered",
              type: "line",
              data: answered,
              symbol: "circle",
              symbolSize: 6,
              areaStyle: %{opacity: 0.25}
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
            label="Calls answered, no numbers for March"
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

templ chartAreaGap() {
	{{
		months := chartMonths(ctx, 6)
		answered := []any{420, 510, nil, 590, 640, 702}
		rows := make([][]any, len(months))
		for i, m := range months {
			rows[i] = []any{m, answered[i]}
		}
		desc := "Calls answered, no numbers for March"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis"},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 0},
			"xAxis":   map[string]any{"type": "category", "data": months, "boundaryGap": false, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":       "Answered",
					"type":       "line",
					"data":       answered,
					"symbol":     "circle",
					"symbolSize": 6,
					"areaStyle":  map[string]any{"opacity": 0.25},
				},
			},
		}
	}}
	@chartCard(
		"Area with a gap",
		desc,
		"702 calls in June, 10% more than in May.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Label:   desc,
			Headers: []string{"Month", "Answered"},
			Rows:    rows,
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

## Eneo lenye mng'ao

```elixir
defmodule MyAppWeb.ChartAreaGlow do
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
          tooltip: %{trigger: "axis"},
          grid: %{left: 16, right: 16, top: 12, bottom: 6},
          xAxis: %{type: "category", data: months, boundaryGap: false, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Answered",
              type: "line",
              data: answered,
              smooth: true,
              symbol: "none",
              lineStyle: %{width: 2},
              areaStyle: %{}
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

templ chartAreaGlow() {
	{{
		months := chartMonths(ctx, 6)
		desc := "Calls answered, January to June"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis"},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 6},
			"xAxis":   map[string]any{"type": "category", "data": months, "boundaryGap": false, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":      "Answered",
					"type":      "line",
					"data":      chartAnswered6,
					"smooth":    true,
					"symbol":    "none",
					"lineStyle": map[string]any{"width": 2},
					"areaStyle": map[string]any{},
				},
			},
		}
	}}
	@chartCard(
		"Area with a glow",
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

## Eneo lenye lengo

```elixir
defmodule MyAppWeb.ChartAreaGoal do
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
          tooltip: %{trigger: "axis"},
          grid: %{left: 16, right: 16, top: 12, bottom: 0},
          xAxis: %{type: "category", data: months, boundaryGap: false, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Answered",
              type: "line",
              data: answered,
              smooth: true,
              symbol: "none",
              areaStyle: %{opacity: 0.25},
              markLine: %{
                silent: true,
                symbol: "none",
                lineStyle: %{type: "dashed", color: "var(--foreground)"},
                label: %{
                  position: "insideStartTop",
                  formatter: "Goal: 550",
                  color: "var(--foreground)"
                },
                data: [%{yAxis: 550}]
              }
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
          Over the goal of 550 since April.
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

templ chartAreaGoal() {
	{{
		months := chartMonths(ctx, 6)
		desc := "Calls answered, January to June"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis"},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 0},
			"xAxis":   map[string]any{"type": "category", "data": months, "boundaryGap": false, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":      "Answered",
					"type":      "line",
					"data":      chartAnswered6,
					"smooth":    true,
					"symbol":    "none",
					"areaStyle": map[string]any{"opacity": 0.25},
					"markLine": map[string]any{
						"silent":    true,
						"symbol":    "none",
						"lineStyle": map[string]any{"type": "dashed", "color": "var(--foreground)"},
						"label": map[string]any{
							"position":  "insideStartTop",
							"formatter": "Goal: 550",
							"color":     "var(--foreground)",
						},
						"data": []map[string]any{{"yAxis": 550}},
					},
				},
			},
		}
	}}
	@chartCard(
		"Area with a goal",
		desc,
		"Over the goal of 550 since April.",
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

## Eneo lenye mwinuko wa rangi

```elixir
defmodule MyAppWeb.ChartAreaGradient do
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
          tooltip: %{trigger: "axis"},
          grid: %{left: 16, right: 16, top: 12, bottom: 32},
          legend: %{bottom: 0},
          xAxis: %{type: "category", data: months, boundaryGap: false, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Answered",
              type: "line",
              data: answered,
              smooth: true,
              symbol: "none",
              areaStyle: %{
                opacity: 0.5,
                color: %{
                  type: "linear",
                  x: 0,
                  y: 0,
                  x2: 0,
                  y2: 1,
                  colorStops: [
                    %{offset: 0, color: "var(--chart-1)"},
                    %{offset: 1, color: "var(--card)"}
                  ]
                }
              }
            },
            %{
              name: "Missed",
              type: "line",
              data: missed,
              smooth: true,
              symbol: "none",
              areaStyle: %{
                opacity: 0.5,
                color: %{
                  type: "linear",
                  x: 0,
                  y: 0,
                  x2: 0,
                  y2: 1,
                  colorStops: [
                    %{offset: 0, color: "var(--chart-2)"},
                    %{offset: 1, color: "var(--card)"}
                  ]
                }
              }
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

templ chartAreaGradient() {
	{{
		months := chartMonths(ctx, 6)
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis"},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 32},
			"legend":  map[string]any{"bottom": 0},
			"xAxis":   map[string]any{"type": "category", "data": months, "boundaryGap": false, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":      "Answered",
					"type":      "line",
					"data":      chartAnswered6,
					"smooth":    true,
					"symbol":    "none",
					"areaStyle": chartAreaLinearGradient("var(--chart-1)"),
				},
				{
					"name":      "Missed",
					"type":      "line",
					"data":      chartMissed6,
					"smooth":    true,
					"symbol":    "none",
					"areaStyle": chartAreaLinearGradient("var(--chart-2)"),
				},
			},
		}
	}}
	@chartCard(
		"Area with a gradient",
		"Answered and missed calls, January to June",
		"52 missed calls in June, the fewest this year.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Label:   "Answered and missed calls, January to June",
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

func chartAreaLinearGradient(color string) map[string]any {
	return map[string]any{
		"opacity": 0.5,
		"color": map[string]any{
			"type": "linear",
			"x":    0,
			"y":    0,
			"x2":   0,
			"y2":   1,
			"colorStops": []map[string]any{
				{"offset": 0, "color": color},
				{"offset": 1, "color": "var(--card)"},
			},
		},
	}
}
```

## Eneo lenye chaguo la muda

```elixir
defmodule MyAppWeb.ChartAreaInteractive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart
  import MyAppWeb.Components.UI.NativeSelect

  @ranges %{"90" => 91, "30" => 30, "7" => 7}

  @impl true
  def mount(socket), do: {:ok, assign(socket, range: "90")}

  @impl true
  def handle_event("range", %{"range" => range}, socket) when is_map_key(@ranges, range),
    do: {:noreply, assign(socket, range: range)}

  @impl true
  def render(assigns) do
    days = Enum.take(days(), -@ranges[assigns.range])

    assigns =
      assign(assigns,
        ranges: [
          {"Last 3 months", "90"},
          {"Last 30 days", "30"},
          {"Last 7 days", "7"}
        ],
        headers: [
          "Day",
          "Answered",
          "Missed"
        ],
        rows: Enum.map(days, &[day(&1.date), &1.answered, &1.missed]),
        options: %{
          tooltip: %{trigger: "axis"},
          legend: %{bottom: 0},
          grid: %{left: 16, right: 24, top: 12, bottom: 32},
          xAxis: %{
            type: "category",
            data: Enum.map(days, &day(&1.date)),
            boundaryGap: false,
            axisLine: %{show: false},
            axisLabel: %{hideOverlap: true}
          },
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Answered",
              type: "line",
              smooth: true,
              symbol: "none",
              data: Enum.map(days, & &1.answered),
              areaStyle: gradient("var(--chart-1)")
            },
            %{
              name: "Missed",
              type: "line",
              smooth: true,
              symbol: "none",
              data: Enum.map(days, & &1.missed),
              areaStyle: gradient("var(--chart-2)")
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full p-6">
      <.card>
        <.card_header class="border-b max-sm:has-data-[slot=card-action]:grid-cols-1">
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
          <.card_action class="max-sm:col-start-1 max-sm:row-start-3 max-sm:mt-2 max-sm:justify-self-start">
            <form id={"#{@id}-form"} phx-change="range" phx-target={@myself}>
              <.native_select
                id={"#{@id}-range"}
                name="range"
                aria-label="Period"
                value={@range}
                options={@ranges}
              />
            </form>
          </.card_action>
        </.card_header>
        <.card_content>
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

  defp gradient(color) do
    %{
      opacity: 0.5,
      color: %{
        type: "linear",
        x: 0,
        y: 0,
        x2: 0,
        y2: 1,
        colorStops: [%{offset: 0, color: color}, %{offset: 1, color: "var(--card)"}]
      }
    }
  end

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

func openChartAreaInteractive() Example { return &chartAreaInteractive{window: "90"} }

type chartAreaInteractive struct {
	window string
}

func (c *chartAreaInteractive) handle(e *Event) {
	if e.Name == "range" {
		if r := e.get("range"); chartAreaInteractiveRanges[r] > 0 {
			c.window = r
		}
	}
}

templ (c *chartAreaInteractive) view() {
	{{
		all := chartDailyCalls(ctx)
		n := chartAreaInteractiveRanges[c.window]
		if n == 0 || n > len(all) {
			n = len(all)
		}
		days := all[len(all)-n:]
		labels := make([]string, len(days))
		answered := make([]int, len(days))
		missed := make([]int, len(days))
		for i, d := range days {
			labels[i] = d.label
			answered[i] = d.answered
			missed[i] = d.missed
		}
		ranges := []ui.SelectOption{
			{Label: "Last 3 months", Value: "90"},
			{Label: "Last 30 days", Value: "30"},
			{Label: "Last 7 days", Value: "7"},
		}
		desc := "Answered and missed calls, day by day"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis"},
			"legend":  map[string]any{"bottom": 0},
			"grid":    map[string]any{"left": 16, "right": 24, "top": 12, "bottom": 32},
			"xAxis": map[string]any{
				"type":        "category",
				"data":        labels,
				"boundaryGap": false,
				"axisLine":    map[string]any{"show": false},
				"axisLabel":   map[string]any{"hideOverlap": true},
			},
			"yAxis": map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":      "Answered",
					"type":      "line",
					"smooth":    true,
					"symbol":    "none",
					"data":      answered,
					"areaStyle": chartAreaLinearGradient("var(--chart-1)"),
				},
				{
					"name":      "Missed",
					"type":      "line",
					"smooth":    true,
					"symbol":    "none",
					"data":      missed,
					"areaStyle": chartAreaLinearGradient("var(--chart-2)"),
				},
			},
		}
	}}
	<div id="example" class="w-full p-6">
		@ui.Card(ui.CardProps{}) {
			@ui.CardHeader(ui.PartProps{Class: "border-b max-sm:has-data-[slot=card-action]:grid-cols-1"}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					Area with a choice of time
				}
				@ui.CardDescription(ui.PartProps{}) {
					{ desc }
				}
				@ui.CardAction(ui.PartProps{Class: "max-sm:col-start-1 max-sm:row-start-3 max-sm:mt-2 max-sm:justify-self-start"}) {
					<form id="example-form" { moja.On("change", moja.Post("range"))... }>
						@ui.NativeSelect(ui.NativeSelectProps{
							Control: ui.Control{ID: "example-range", Name: "range", Value: c.window},
							Options: ranges,
							Attrs:   templ.Attributes{"aria-label": "Period"},
						})
					</form>
				}
			}
			@ui.CardContent(ui.PartProps{}) {
				@ui.Chart(ui.ChartProps{
					ID:      "example-chart",
					Class:   "h-64",
					Label:   desc,
					Headers: []string{"Day", "Answered", "Missed"},
					Rows:    chartRows(labels, answered, missed),
					Options: opts,
				})
			}
		}
	</div>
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

func chartAreaLinearGradient(color string) map[string]any {
	return map[string]any{
		"opacity": 0.5,
		"color": map[string]any{
			"type": "linear",
			"x":    0,
			"y":    0,
			"x2":   0,
			"y2":   1,
			"colorStops": []map[string]any{
				{"offset": 0, "color": color},
				{"offset": 1, "color": "var(--card)"},
			},
		},
	}
}

var chartAreaInteractiveRanges = map[string]int{"90": 91, "30": 30, "7": 7}
```

## Eneo lenye ufunguo

```elixir
defmodule MyAppWeb.ChartAreaLegend do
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
          tooltip: %{trigger: "axis"},
          grid: %{left: 16, right: 16, top: 12, bottom: 32},
          legend: %{bottom: 0},
          xAxis: %{type: "category", data: months, boundaryGap: false, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Answered",
              type: "line",
              data: answered,
              smooth: true,
              symbol: "none",
              areaStyle: %{opacity: 0.25}
            },
            %{
              name: "Missed",
              type: "line",
              data: missed,
              smooth: true,
              symbol: "none",
              areaStyle: %{opacity: 0.25}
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

templ chartAreaLegend() {
	{{
		months := chartMonths(ctx, 6)
		desc := "Answered and missed calls, January to June"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis"},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 32},
			"legend":  map[string]any{"bottom": 0},
			"xAxis":   map[string]any{"type": "category", "data": months, "boundaryGap": false, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":      "Answered",
					"type":      "line",
					"data":      chartAnswered6,
					"smooth":    true,
					"symbol":    "none",
					"areaStyle": map[string]any{"opacity": 0.25},
				},
				{
					"name":      "Missed",
					"type":      "line",
					"data":      chartMissed6,
					"smooth":    true,
					"symbol":    "none",
					"areaStyle": map[string]any{"opacity": 0.25},
				},
			},
		}
	}}
	@chartCard(
		"Area with a legend",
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

## Eneo lenye mistari iliyonyooka

```elixir
defmodule MyAppWeb.ChartAreaLinear do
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
          tooltip: %{trigger: "axis"},
          grid: %{left: 16, right: 16, top: 12, bottom: 0},
          xAxis: %{type: "category", data: months, boundaryGap: false, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Answered",
              type: "line",
              data: answered,
              symbol: "none",
              areaStyle: %{opacity: 0.25}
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

templ chartAreaLinear() {
	{{
		months := chartMonths(ctx, 6)
		desc := "Calls answered, January to June"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis"},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 0},
			"xAxis":   map[string]any{"type": "category", "data": months, "boundaryGap": false, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":      "Answered",
					"type":      "line",
					"data":      chartAnswered6,
					"symbol":    "none",
					"areaStyle": map[string]any{"opacity": 0.25},
				},
			},
		}
	}}
	@chartCard(
		"Area with straight lines",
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

## Eneo lenye rangi hafifu

```elixir
defmodule MyAppWeb.ChartAreaOutline do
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
          tooltip: %{trigger: "axis"},
          grid: %{left: 16, right: 16, top: 12, bottom: 32},
          legend: %{bottom: 0},
          xAxis: %{type: "category", data: months, boundaryGap: false, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Answered",
              type: "line",
              data: answered,
              smooth: true,
              symbol: "none",
              lineStyle: %{width: 2},
              areaStyle: %{}
            },
            %{
              name: "Missed",
              type: "line",
              data: missed,
              smooth: true,
              symbol: "none",
              lineStyle: %{width: 2},
              areaStyle: %{}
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
          122 missed calls in June, the fewest this year.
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

templ chartAreaOutline() {
	{{
		months := chartMonths(ctx, 6)
		desc := "Answered and missed calls, January to June"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis"},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 32},
			"legend":  map[string]any{"bottom": 0},
			"xAxis":   map[string]any{"type": "category", "data": months, "boundaryGap": false, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":      "Answered",
					"type":      "line",
					"data":      chartAnswered6,
					"smooth":    true,
					"symbol":    "none",
					"lineStyle": map[string]any{"width": 2},
					"areaStyle": map[string]any{},
				},
				{
					"name":      "Missed",
					"type":      "line",
					"data":      chartMissedHigh6,
					"smooth":    true,
					"symbol":    "none",
					"lineStyle": map[string]any{"width": 2},
					"areaStyle": map[string]any{},
				},
			},
		}
	}}
	@chartCard(
		"Area with a light fill",
		desc,
		"122 missed calls in June, the fewest this year.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Fill:    "outline",
			Label:   desc,
			Headers: []string{"Month", "Answered", "Missed"},
			Rows:    chartRows(months, chartAnswered6, chartMissedHigh6),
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

## Eneo lenye michoro

```elixir
defmodule MyAppWeb.ChartAreaPatterns do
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
          tooltip: %{trigger: "axis"},
          grid: %{left: 16, right: 16, top: 12, bottom: 32},
          legend: %{bottom: 0},
          xAxis: %{type: "category", data: months, boundaryGap: false, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Staff",
              type: "line",
              data: staff,
              stack: "calls",
              fill: "hatched",
              smooth: true,
              symbol: "none",
              lineStyle: %{width: 2},
              areaStyle: %{}
            },
            %{
              name: "Assistant",
              type: "line",
              data: assistant,
              stack: "calls",
              fill: "dots",
              smooth: true,
              symbol: "none",
              lineStyle: %{width: 2},
              areaStyle: %{}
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
          Stripes and dots tell the two apart without colour.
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

templ chartAreaPatterns() {
	{{
		months := chartMonths(ctx, 6)
		desc := "Answered calls, by staff and by the assistant"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis"},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 32},
			"legend":  map[string]any{"bottom": 0},
			"xAxis":   map[string]any{"type": "category", "data": months, "boundaryGap": false, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":      "Staff",
					"type":      "line",
					"data":      chartStaff6,
					"stack":     "calls",
					"fill":      "hatched",
					"smooth":    true,
					"symbol":    "none",
					"lineStyle": map[string]any{"width": 2},
					"areaStyle": map[string]any{},
				},
				{
					"name":      "Assistant",
					"type":      "line",
					"data":      chartAssistant6,
					"stack":     "calls",
					"fill":      "dots",
					"smooth":    true,
					"symbol":    "none",
					"lineStyle": map[string]any{"width": 2},
					"areaStyle": map[string]any{},
				},
			},
		}
	}}
	@chartCard(
		"Area with patterns",
		desc,
		"Stripes and dots tell the two apart without colour.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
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

## Eneo lenye mwezi ambao haujaisha

```elixir
defmodule MyAppWeb.ChartAreaPending do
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

    answered = [420, 510, 468, 590, 640, 702, 731, 690]

    assigns =
      assign(assigns,
        headers: ["Month", "Answered"],
        rows: Enum.zip_with([months, answered], & &1),
        options: %{
          tooltip: %{trigger: "axis"},
          grid: %{left: 16, right: 16, top: 12, bottom: 6},
          xAxis: %{type: "category", data: months, boundaryGap: false, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Answered",
              type: "line",
              data: answered,
              pending: 1,
              smooth: true,
              symbol: "none",
              lineStyle: %{width: 2},
              areaStyle: %{}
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
          The dashed part can still change: August is not over.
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

templ chartAreaPending() {
	{{
		months := chartMonths(ctx, 8)
		desc := "Calls answered, August so far"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis"},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 6},
			"xAxis":   map[string]any{"type": "category", "data": months, "boundaryGap": false, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":      "Answered",
					"type":      "line",
					"data":      chartAnswered8,
					"pending":   1,
					"smooth":    true,
					"symbol":    "none",
					"lineStyle": map[string]any{"width": 2},
					"areaStyle": map[string]any{},
				},
			},
		}
	}}
	@chartCard(
		"Area with a month that is not over",
		desc,
		"The dashed part can still change: August is not over.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Fill:    "gradient",
			Label:   desc,
			Headers: []string{"Month", "Answered"},
			Rows:    chartRows(months, chartAnswered8),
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

## Eneo lililorundikwa, kwa asilimia

```elixir
defmodule MyAppWeb.ChartAreaPercent do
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

    staff = [69, 68, 55, 59, 52, 50]
    # The two parts of a month are always 100.
    assistant = Enum.map(staff, &(100 - &1))

    assigns =
      assign(assigns,
        headers: [
          "Month",
          "Staff",
          "Assistant"
        ],
        rows:
          Enum.zip_with([months, staff, assistant], fn [month, a, b] ->
            [month, "#{a}%", "#{b}%"]
          end),
        options: %{
          tooltip: %{trigger: "axis", valueKind: "percent"},
          grid: %{left: 16, right: 16, top: 12, bottom: 32},
          legend: %{bottom: 0},
          xAxis: %{type: "category", data: months, boundaryGap: false, axisLine: %{show: false}},
          yAxis: %{type: "value", max: 100, axisLabel: %{show: false}},
          series: [
            %{
              name: "Staff",
              type: "line",
              data: staff,
              stack: "calls",
              smooth: true,
              symbol: "none",
              areaStyle: %{opacity: 0.35}
            },
            %{
              name: "Assistant",
              type: "line",
              data: assistant,
              stack: "calls",
              smooth: true,
              symbol: "none",
              areaStyle: %{opacity: 0.35}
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
            label="Share of the answered calls, by month"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          The assistant took half of the calls in June.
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

templ chartAreaPercent() {
	{{
		months := chartMonths(ctx, 6)
		staff := []int{69, 68, 55, 59, 52, 50}
		assistant := make([]int, len(staff))
		rows := make([][]any, len(months))
		for i, s := range staff {
			assistant[i] = 100 - s
			rows[i] = []any{months[i], strconv.Itoa(s) + "%", strconv.Itoa(assistant[i]) + "%"}
		}
		desc := "Share of the answered calls, by month"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis", "valueKind": "percent"},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 32},
			"legend":  map[string]any{"bottom": 0},
			"xAxis":   map[string]any{"type": "category", "data": months, "boundaryGap": false, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "max": 100, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":      "Staff",
					"type":      "line",
					"data":      staff,
					"stack":     "calls",
					"smooth":    true,
					"symbol":    "none",
					"areaStyle": map[string]any{"opacity": 0.35},
				},
				{
					"name":      "Assistant",
					"type":      "line",
					"data":      assistant,
					"stack":     "calls",
					"smooth":    true,
					"symbol":    "none",
					"areaStyle": map[string]any{"opacity": 0.35},
				},
			},
		}
	}}
	@chartCard(
		"Stacked area, as shares",
		desc,
		"The assistant took half of the calls in June.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Label:   desc,
			Headers: []string{"Month", "Staff", "Assistant"},
			Rows:    rows,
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

## Eneo lililorundikwa

```elixir
defmodule MyAppWeb.ChartAreaStacked do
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
          tooltip: %{trigger: "axis"},
          grid: %{left: 16, right: 16, top: 12, bottom: 32},
          legend: %{bottom: 0},
          xAxis: %{type: "category", data: months, boundaryGap: false, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Staff",
              type: "line",
              data: staff,
              stack: "calls",
              smooth: true,
              symbol: "none",
              areaStyle: %{opacity: 0.35}
            },
            %{
              name: "Assistant",
              type: "line",
              data: assistant,
              stack: "calls",
              smooth: true,
              symbol: "none",
              areaStyle: %{opacity: 0.35}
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
            label="Answered calls, by staff and by the assistant"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          The assistant took half of the calls in June.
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

templ chartAreaStacked() {
	{{
		months := chartMonths(ctx, 6)
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis"},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 32},
			"legend":  map[string]any{"bottom": 0},
			"xAxis":   map[string]any{"type": "category", "data": months, "boundaryGap": false, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":      "Staff",
					"type":      "line",
					"data":      chartStaff6,
					"stack":     "calls",
					"smooth":    true,
					"symbol":    "none",
					"areaStyle": map[string]any{"opacity": 0.35},
				},
				{
					"name":      "Assistant",
					"type":      "line",
					"data":      chartAssistant6,
					"stack":     "calls",
					"smooth":    true,
					"symbol":    "none",
					"areaStyle": map[string]any{"opacity": 0.35},
				},
			},
		}
	}}
	@chartCard(
		"Stacked area",
		"Answered calls, by staff and by the assistant",
		"The assistant took half of the calls in June.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Label:   "Answered calls, by staff and by the assistant",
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

## Eneo la ngazi

```elixir
defmodule MyAppWeb.ChartAreaStep do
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
          tooltip: %{trigger: "axis"},
          grid: %{left: 16, right: 16, top: 12, bottom: 0},
          xAxis: %{type: "category", data: months, boundaryGap: false, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Answered",
              type: "line",
              data: answered,
              step: "middle",
              symbol: "none",
              areaStyle: %{opacity: 0.25}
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

templ chartAreaStep() {
	{{
		months := chartMonths(ctx, 6)
		desc := "Calls answered, January to June"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis"},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 0},
			"xAxis":   map[string]any{"type": "category", "data": months, "boundaryGap": false, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":      "Answered",
					"type":      "line",
					"data":      chartAnswered6,
					"step":      "middle",
					"symbol":    "none",
					"areaStyle": map[string]any{"opacity": 0.25},
				},
			},
		}
	}}
	@chartCard(
		"Area in steps",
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
