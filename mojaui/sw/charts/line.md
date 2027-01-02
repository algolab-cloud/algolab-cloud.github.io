# Chati za mstari

## Mstari wenye wastani

```elixir
defmodule MyAppWeb.ChartLineAverage do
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
              lineStyle: %{width: 2},
              markLine: %{
                silent: true,
                symbol: "none",
                lineStyle: %{type: "dashed", color: "var(--foreground)"},
                label: %{
                  position: "insideStartTop",
                  formatter: "Average: {c}",
                  color: "var(--foreground)"
                },
                data: [%{type: "average"}]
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
            label="Calls answered, against the average"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Over the average since April.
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

templ chartLineAverage() {
	{{
		months := chartMonths(ctx, 6)
		desc := "Calls answered, against the average"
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
					"lineStyle": map[string]any{"width": 2},
					"markLine": map[string]any{
						"silent":    true,
						"symbol":    "none",
						"lineStyle": map[string]any{"type": "dashed", "color": "var(--foreground)"},
						"label": map[string]any{
							"position":  "insideStartTop",
							"formatter": "Average: {c}",
							"color":     "var(--foreground)",
						},
						"data": []map[string]any{{"type": "average"}},
					},
				},
			},
		}
	}}
	@chartCard(
		"Line with the average",
		desc,
		"Over the average since April.",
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

## Mstari wenye mihimili

```elixir
defmodule MyAppWeb.ChartLineAxes do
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
              symbol: "none",
              lineStyle: %{width: 2}
            },
            %{
              name: "Missed",
              type: "line",
              data: missed,
              symbol: "none",
              lineStyle: %{width: 2}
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

templ chartLineAxes() {
	{{
		months := chartMonths(ctx, 6)
		desc := "Answered and missed calls, January to June"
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
					"symbol":    "none",
					"lineStyle": map[string]any{"width": 2},
				},
				{
					"name":      "Missed",
					"type":      "line",
					"data":      chartMissed6,
					"symbol":    "none",
					"lineStyle": map[string]any{"width": 2},
				},
			},
		}
	}}
	@chartCard(
		"Line with axes",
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

## Mstari

```elixir
defmodule MyAppWeb.ChartLineBasic do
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
              lineStyle: %{width: 2}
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

templ chartLineBasic() {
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
					"lineStyle": map[string]any{"width": 2},
				},
			},
		}
	}}
	@chartCard(
		"Line",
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

## Mstari wenye vitone vya rangi nyingi

```elixir
defmodule MyAppWeb.ChartLineDotColors do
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
          tooltip: %{trigger: "axis"},
          grid: %{left: 16, right: 16, top: 12, bottom: 0},
          xAxis: %{
            type: "category",
            data: names,
            axisLine: %{show: false},
            axisLabel: %{interval: 0, fontSize: 10}
          },
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Calls",
              type: "line",
              data:
                Enum.with_index(values, fn value, i ->
                  %{value: value, itemStyle: %{color: "var(--chart-#{i + 1})"}}
                end),
              smooth: true,
              symbol: "circle",
              symbolSize: 12,
              lineStyle: %{width: 2, color: "var(--muted-foreground)"}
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

templ chartLineDotColors() {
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
			"tooltip": map[string]any{"trigger": "axis"},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 0},
			"xAxis": map[string]any{
				"type":      "category",
				"data":      names,
				"axisLine":  map[string]any{"show": false},
				"axisLabel": map[string]any{"interval": 0, "fontSize": 10},
			},
			"yAxis": map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":       "Calls",
					"type":       "line",
					"data":       data,
					"smooth":     true,
					"symbol":     "circle",
					"symbolSize": 12,
					"lineStyle":  map[string]any{"width": 2, "color": "var(--muted-foreground)"},
				},
			},
		}
	}}
	@chartCard(
		"Line with dots in many colours",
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

## Mstari wenye vitone

```elixir
defmodule MyAppWeb.ChartLineDots do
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
              symbol: "circle",
              symbolSize: 8,
              lineStyle: %{width: 2}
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

templ chartLineDots() {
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
					"name":       "Answered",
					"type":       "line",
					"data":       chartAnswered6,
					"smooth":     true,
					"symbol":     "circle",
					"symbolSize": 8,
					"lineStyle":  map[string]any{"width": 2},
				},
			},
		}
	}}
	@chartCard(
		"Line with dots",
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

## Mstari wa vistari vinavyotiririka

```elixir
defmodule MyAppWeb.ChartLineFlowing do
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

    this_year = [420, 510, 468, 590, 640, 702]
    last_year = [380, 402, 431, 448, 470, 512]

    assigns =
      assign(assigns,
        headers: [
          "Month",
          "This year",
          "Last year"
        ],
        rows: Enum.zip_with([months, this_year, last_year], & &1),
        options: %{
          tooltip: %{trigger: "axis"},
          grid: %{left: 16, right: 16, top: 12, bottom: 32},
          legend: %{bottom: 0},
          xAxis: %{type: "category", data: months, boundaryGap: false, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "This year",
              type: "line",
              data: this_year,
              stroke: "flowing",
              smooth: true,
              symbol: "none",
              lineStyle: %{width: 2.5}
            },
            %{
              name: "Last year",
              type: "line",
              data: last_year,
              color: "var(--muted-foreground)",
              smooth: true,
              symbol: "none",
              lineStyle: %{width: 1.5}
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
          The dashes run for four seconds, and again under the pointer.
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

templ chartLineFlowing() {
	{{
		months := chartMonths(ctx, 6)
		lastYear := []int{380, 402, 431, 448, 470, 512}
		desc := "Calls answered, against last year"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis"},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 32},
			"legend":  map[string]any{"bottom": 0},
			"xAxis":   map[string]any{"type": "category", "data": months, "boundaryGap": false, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":      "This year",
					"type":      "line",
					"data":      chartAnswered6,
					"stroke":    "flowing",
					"smooth":    true,
					"symbol":    "none",
					"lineStyle": map[string]any{"width": 2.5},
				},
				{
					"name":      "Last year",
					"type":      "line",
					"data":      lastYear,
					"color":     "var(--muted-foreground)",
					"smooth":    true,
					"symbol":    "none",
					"lineStyle": map[string]any{"width": 1.5},
				},
			},
		}
	}}
	@chartCard(
		"Line with flowing dashes",
		desc,
		"The dashes run for four seconds, and again under the pointer.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Label:   desc,
			Headers: []string{"Month", "This year", "Last year"},
			Rows:    chartRows(months, chartAnswered6, lastYear),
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

## Mstari wenye makadirio

```elixir
defmodule MyAppWeb.ChartLineForecast do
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

    answered = [420, 510, 468, 590, 640, 702, nil, nil]
    # It starts on the last known month, so the two lines meet.
    expected = [nil, nil, nil, nil, nil, 702, 745, 790]

    assigns =
      assign(assigns,
        headers: [
          "Month",
          "Answered",
          "Expected"
        ],
        rows: Enum.zip_with([months, answered, expected], & &1),
        options: %{
          tooltip: %{trigger: "axis"},
          legend: %{show: false},
          grid: %{left: 16, right: 16, top: 12, bottom: 0},
          xAxis: %{type: "category", data: months, boundaryGap: false, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Answered",
              type: "line",
              data: answered,
              symbol: "none",
              lineStyle: %{width: 2}
            },
            %{
              name: "Expected",
              type: "line",
              data: expected,
              symbol: "none",
              color: "var(--chart-1)",
              lineStyle: %{width: 2, type: "dashed"}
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
            label="Calls answered, and what we expect"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          About 790 calls expected in August.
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

templ chartLineForecast() {
	{{
		months := chartMonths(ctx, 8)
		answered := []any{420, 510, 468, 590, 640, 702, nil, nil}
		expected := []any{nil, nil, nil, nil, nil, 702, 745, 790}
		rows := make([][]any, len(months))
		for i, m := range months {
			rows[i] = []any{m, answered[i], expected[i]}
		}
		desc := "Calls answered, and what we expect"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis"},
			"legend":  map[string]any{"show": false},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 0},
			"xAxis":   map[string]any{"type": "category", "data": months, "boundaryGap": false, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":      "Answered",
					"type":      "line",
					"data":      answered,
					"symbol":    "none",
					"lineStyle": map[string]any{"width": 2},
				},
				{
					"name":      "Expected",
					"type":      "line",
					"data":      expected,
					"symbol":    "none",
					"color":     "var(--chart-1)",
					"lineStyle": map[string]any{"width": 2, "type": "dashed"},
				},
			},
		}
	}}
	@chartCard(
		"Line with a forecast",
		desc,
		"About 790 calls expected in August.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Label:   desc,
			Headers: []string{"Month", "Answered", "Expected"},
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

## Mstari wenye mng'ao

```elixir
defmodule MyAppWeb.ChartLineGlow do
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
              lineStyle: %{width: 2.5}
            },
            %{
              name: "Missed",
              type: "line",
              data: missed,
              smooth: true,
              symbol: "none",
              lineStyle: %{width: 2.5}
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
            glow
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

templ chartLineGlow() {
	{{
		months := chartMonths(ctx, 6)
		missed := []int{196, 242, 218, 171, 158, 122}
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
					"lineStyle": map[string]any{"width": 2.5},
				},
				{
					"name":      "Missed",
					"type":      "line",
					"data":      missed,
					"smooth":    true,
					"symbol":    "none",
					"lineStyle": map[string]any{"width": 2.5},
				},
			},
		}
	}}
	@chartCard(
		"Line with a glow",
		desc,
		"122 missed calls in June, the fewest this year.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Glow:    true,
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

## Mstari unaojitokeza mbele

```elixir
defmodule MyAppWeb.ChartLineHighlight do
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

    series = [
      {"Phone", [312, 330, 298, 340, 352, 361]},
      {"Chat", [180, 205, 214, 236, 251, 268]},
      {"Web chat", [96, 118, 125, 140, 161, 174]},
      {"SMS", [58, 52, 60, 49, 44, 40]}
    ]

    assigns =
      assign(assigns,
        headers: ["Month" | Enum.map(series, &elem(&1, 0))],
        rows: Enum.zip_with([months | Enum.map(series, &elem(&1, 1))], & &1),
        options: %{
          tooltip: %{trigger: "axis"},
          grid: %{left: 16, right: 16, top: 12, bottom: 52},
          legend: %{bottom: 0, itemGap: 12},
          xAxis: %{type: "category", data: months, boundaryGap: false, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series:
            Enum.map(series, fn {name, calls} ->
              %{
                name: name,
                type: "line",
                data: calls,
                smooth: true,
                symbol: "none",
                lineStyle: %{width: 2.5},
                triggerLineEvent: true
              }
            end)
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
            class="h-64"
            highlight
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Point at a line or at its name: the others step back.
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

templ chartLineHighlight() {
	{{
		months := chartMonths(ctx, 6)
		channels := []struct {
			name string
			data []int
		}{
			{"Phone", []int{312, 330, 298, 340, 352, 361}},
			{"Chat", []int{180, 205, 214, 236, 251, 268}},
			{"Web chat", []int{96, 118, 125, 140, 161, 174}},
			{"SMS", []int{58, 52, 60, 49, 44, 40}},
		}
		headers := []string{"Month"}
		cols := make([][]int, len(channels))
		series := make([]map[string]any, len(channels))
		for i, ch := range channels {
			headers = append(headers, ch.name)
			cols[i] = ch.data
			series[i] = map[string]any{
				"name":             ch.name,
				"type":             "line",
				"data":             ch.data,
				"smooth":           true,
				"symbol":           "none",
				"lineStyle":        map[string]any{"width": 2.5},
				"triggerLineEvent": true,
			}
		}
		desc := "Calls by channel, January to June"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis"},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 52},
			"legend":  map[string]any{"bottom": 0, "itemGap": 12},
			"xAxis":   map[string]any{"type": "category", "data": months, "boundaryGap": false, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series":  series,
		}
	}}
	@chartCard(
		"Line that steps forward",
		desc,
		"Point at a line or at its name: the others step back.",
		ui.ChartProps{
			ID:        "example-chart",
			Class:     "h-64",
			Highlight: true,
			Label:     desc,
			Headers:   headers,
			Rows:      chartRows(months, cols...),
			Options:   opts,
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

## Mstari wenye chaguo la takwimu

```elixir
defmodule MyAppWeb.ChartLineInteractive do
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
          tooltip: %{trigger: "axis"},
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
              type: "line",
              data: values,
              color: if(assigns.shown == :missed, do: "var(--chart-2)", else: "var(--chart-1)"),
              symbol: "none",
              lineStyle: %{width: 2}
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

func openChartLineInteractive() Example { return &chartLineInteractive{shown: "answered"} }

type chartLineInteractive struct {
	shown string
}

func (c *chartLineInteractive) handle(e *Event) {
	if e.Name == "show" {
		if what := e.get("what"); what == "answered" || what == "missed" {
			c.shown = what
		}
	}
}

templ (c *chartLineInteractive) view() {
	{{
		days := chartDailyCalls(ctx)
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
			"tooltip": map[string]any{"trigger": "axis"},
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
					"type":      "line",
					"data":      values,
					"color":     color,
					"symbol":    "none",
					"lineStyle": map[string]any{"width": 2},
				},
			},
		}
	}}
	<div id="example" class="w-full p-6">
		@ui.Card(ui.CardProps{Class: "gap-0 overflow-hidden py-0"}) {
			<div class="flex flex-col border-b sm:flex-row">
				@ui.CardHeader(ui.PartProps{Class: "flex-1 content-center py-5"}) {
					@ui.CardTitle(ui.CardTitleProps{}) {
						Line with a choice of numbers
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

func chartThousands(n int) string {
	s := strconv.Itoa(n)
	for at := len(s) - 3; at > 0; at -= 3 {
		s = s[:at] + "," + s[at:]
	}
	return s
}
```

## Mstari wenye maandishi

```elixir
defmodule MyAppWeb.ChartLineLabels do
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
          grid: %{left: 16, right: 16, top: 28, bottom: 0},
          xAxis: %{type: "category", data: months, boundaryGap: false, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Answered",
              type: "line",
              data: answered,
              smooth: true,
              symbol: "circle",
              symbolSize: 8,
              lineStyle: %{width: 2},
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

templ chartLineLabels() {
	{{
		months := chartMonths(ctx, 6)
		desc := "Calls answered, January to June"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis"},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 28, "bottom": 0},
			"xAxis":   map[string]any{"type": "category", "data": months, "boundaryGap": false, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":       "Answered",
					"type":       "line",
					"data":       chartAnswered6,
					"smooth":     true,
					"symbol":     "circle",
					"symbolSize": 8,
					"lineStyle":  map[string]any{"width": 2},
					"label":      map[string]any{"show": true, "position": "top", "color": "var(--foreground)"},
				},
			},
		}
	}}
	@chartCard(
		"Line with labels",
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

## Mstari ulionyooka

```elixir
defmodule MyAppWeb.ChartLineLinear do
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
              lineStyle: %{width: 2}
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

templ chartLineLinear() {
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
					"lineStyle": map[string]any{"width": 2},
				},
			},
		}
	}}
	@chartCard(
		"Line with straight parts",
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

## Mistari mingi

```elixir
defmodule MyAppWeb.ChartLineMultiple do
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
              lineStyle: %{width: 2}
            },
            %{
              name: "Missed",
              type: "line",
              data: missed,
              smooth: true,
              symbol: "none",
              lineStyle: %{width: 2}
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

templ chartLineMultiple() {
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
				},
				{
					"name":      "Missed",
					"type":      "line",
					"data":      chartMissed6,
					"smooth":    true,
					"symbol":    "none",
					"lineStyle": map[string]any{"width": 2},
				},
			},
		}
	}}
	@chartCard(
		"Multiple lines",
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

## Mstari wenye takwimu ambazo si za mwisho

```elixir
defmodule MyAppWeb.ChartLinePending do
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

    answered = [420, 510, 468, 590, 640, 702, 731, 745]

    assigns =
      assign(assigns,
        headers: ["Month", "Answered"],
        rows: Enum.zip_with([months, answered], & &1),
        options: %{
          tooltip: %{trigger: "axis"},
          grid: %{left: 20, right: 20, top: 12, bottom: 6},
          xAxis: %{type: "category", data: months, boundaryGap: false, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Answered",
              type: "line",
              data: answered,
              pending: 2,
              dots: "ring",
              lineStyle: %{width: 2}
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
          The last two months are still being counted.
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

templ chartLinePending() {
	{{
		months := chartMonths(ctx, 8)
		answered := []int{420, 510, 468, 590, 640, 702, 731, 745}
		desc := "Calls answered, August so far"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis"},
			"grid":    map[string]any{"left": 20, "right": 20, "top": 12, "bottom": 6},
			"xAxis":   map[string]any{"type": "category", "data": months, "boundaryGap": false, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series": []map[string]any{
				{
					"name":      "Answered",
					"type":      "line",
					"data":      answered,
					"pending":   2,
					"dots":      "ring",
					"lineStyle": map[string]any{"width": 2},
				},
			},
		}
	}}
	@chartCard(
		"Line with numbers that are not final",
		desc,
		"The last two months are still being counted.",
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

## Mstari wenye umbo kwa kila mfululizo

```elixir
defmodule MyAppWeb.ChartLineShapes do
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

    series = [
      {"Phone", "dot", [312, 330, 298, 340, 352, 361]},
      {"Chat", "ring", [180, 205, 214, 236, 251, 268]},
      {"Web chat", "square", [96, 118, 125, 140, 161, 174]},
      {"SMS", "diamond", [58, 52, 60, 49, 44, 40]}
    ]

    assigns =
      assign(assigns,
        headers: ["Month" | Enum.map(series, &elem(&1, 0))],
        rows: Enum.zip_with([months | Enum.map(series, &elem(&1, 2))], & &1),
        options: %{
          tooltip: %{trigger: "axis"},
          grid: %{left: 20, right: 20, top: 12, bottom: 52},
          legend: %{bottom: 0, icon: nil, itemWidth: 18, itemGap: 12},
          xAxis: %{type: "category", data: months, boundaryGap: false, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series:
            Enum.map(series, fn {name, dots, calls} ->
              %{
                name: name,
                type: "line",
                data: calls,
                dots: dots,
                symbolSize: 8,
                lineStyle: %{width: 2}
              }
            end)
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
            class="h-64"
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          A dot, a ring, a square or a diamond: nobody has to tell four colours apart.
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

templ chartLineShapes() {
	{{
		months := chartMonths(ctx, 6)
		channels := []struct {
			name, dots string
			data       []int
		}{
			{"Phone", "dot", []int{312, 330, 298, 340, 352, 361}},
			{"Chat", "ring", []int{180, 205, 214, 236, 251, 268}},
			{"Web chat", "square", []int{96, 118, 125, 140, 161, 174}},
			{"SMS", "diamond", []int{58, 52, 60, 49, 44, 40}},
		}
		headers := []string{"Month"}
		cols := make([][]int, len(channels))
		series := make([]map[string]any, len(channels))
		for i, ch := range channels {
			headers = append(headers, ch.name)
			cols[i] = ch.data
			series[i] = map[string]any{
				"name":       ch.name,
				"type":       "line",
				"data":       ch.data,
				"dots":       ch.dots,
				"symbolSize": 8,
				"lineStyle":  map[string]any{"width": 2},
			}
		}
		desc := "Calls by channel, January to June"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis"},
			"grid":    map[string]any{"left": 20, "right": 20, "top": 12, "bottom": 52},
			"legend":  map[string]any{"bottom": 0, "icon": nil, "itemWidth": 18, "itemGap": 12},
			"xAxis":   map[string]any{"type": "category", "data": months, "boundaryGap": false, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
			"series":  series,
		}
	}}
	@chartCard(
		"Line with a shape for each series",
		desc,
		"A dot, a ring, a square or a diamond: nobody has to tell four colours apart.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-64",
			Label:   desc,
			Headers: headers,
			Rows:    chartRows(months, cols...),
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

## Mstari wa ngazi

```elixir
defmodule MyAppWeb.ChartLineStep do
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
              lineStyle: %{width: 2}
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

templ chartLineStep() {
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
					"lineStyle": map[string]any{"width": 2},
				},
			},
		}
	}}
	@chartCard(
		"Step line",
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

## Mstari unaofuata kiashiria

```elixir
defmodule MyAppWeb.ChartLineTrace do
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
              lineStyle: %{width: 2.5}
            },
            %{
              name: "Missed",
              type: "line",
              data: missed,
              smooth: true,
              symbol: "none",
              lineStyle: %{width: 2.5}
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
            trace
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Point at a month: what comes after it steps back.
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

templ chartLineTrace() {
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
					"lineStyle": map[string]any{"width": 2.5},
				},
				{
					"name":      "Missed",
					"type":      "line",
					"data":      chartMissedHigh6,
					"smooth":    true,
					"symbol":    "none",
					"lineStyle": map[string]any{"width": 2.5},
				},
			},
		}
	}}
	@chartCard(
		"Line that follows the pointer",
		desc,
		"Point at a month: what comes after it steps back.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Trace:   true,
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
