# Chati za mzunguko

## Paa za mviringo

```elixir
defmodule MyAppWeb.ChartRadialBar do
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
          tooltip: %{trigger: "item"},
          legend: %{bottom: 0, itemGap: 8},
          angleAxis: %{
            type: "value",
            max: 360,
            axisLabel: %{show: false},
            splitLine: %{show: false},
            axisLine: %{show: false}
          },
          radiusAxis: %{
            type: "category",
            data: names,
            inverse: true,
            axisLabel: %{show: false},
            axisLine: %{show: false},
            splitLine: %{show: false}
          },
          polar: %{radius: ["22%", "78%"], center: ["50%", "43%"]},
          # One series for each ring, so the legend names the colours.
          series:
            names
            |> Enum.zip(values)
            |> Enum.with_index(fn {name, value}, i ->
              %{
                name: name,
                type: "bar",
                stack: "ring",
                coordinateSystem: "polar",
                roundCap: true,
                barWidth: 14,
                data: List.replace_at(List.duplicate(nil, length(names)), i, value),
                showBackground: i == 0,
                backgroundStyle: %{color: "var(--muted)"}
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

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ chartRadialBar() {
	{{
		names := chartChannelNames(ctx)
		desc := "900 calls in June, by channel"
	}}
	@chartCard(
		"Radial bar",
		desc,
		"The phone brings 35% of the calls.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-64",
			Label:   desc,
			Headers: []string{"Channel", "Calls"},
			Rows:    chartRows(names, chartChannelValues),
			Options: chartRadialBarOptions(ctx, names, chartChannelValues),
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

func chartRadialBarOptions(ctx context.Context, names []string, values []int) map[string]any {
	series := make([]map[string]any, len(names))
	for i, name := range names {
		data := make([]any, len(names))
		data[i] = values[i]
		series[i] = map[string]any{
			"name":             name,
			"type":             "bar",
			"stack":            "ring",
			"coordinateSystem": "polar",
			"roundCap":         true,
			"barWidth":         14,
			"data":             data,
			"showBackground":   i == 0,
			"backgroundStyle":  map[string]any{"color": "var(--muted)"},
		}
	}
	return map[string]any{
		"tooltip": map[string]any{"trigger": "item"},
		"legend":  map[string]any{"bottom": 0, "itemGap": 8},
		"angleAxis": map[string]any{
			"type":      "value",
			"max":       360,
			"axisLabel": map[string]any{"show": false},
			"splitLine": map[string]any{"show": false},
			"axisLine":  map[string]any{"show": false},
		},
		"radiusAxis": map[string]any{
			"type":      "category",
			"data":      names,
			"inverse":   true,
			"axisLabel": map[string]any{"show": false},
			"axisLine":  map[string]any{"show": false},
			"splitLine": map[string]any{"show": false},
		},
		"polar":  map[string]any{"radius": []string{"22%", "78%"}, "center": []string{"50%", "43%"}},
		"series": series,
	}
}
```

## Kipimo cha mviringo

```elixir
defmodule MyAppWeb.ChartRadialDial do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns,
        headers: ["Measure", "Value"],
        rows: [["Happy customers", "72%"]],
        options: %{
          series: [
            %{
              type: "gauge",
              radius: "85%",
              startAngle: 220,
              endAngle: -40,
              pointer: %{show: false},
              progress: %{
                show: true,
                overlap: false,
                roundCap: true,
                width: 16,
                itemStyle: %{color: "var(--chart-1)"}
              },
              axisLine: %{roundCap: true, lineStyle: %{width: 16, color: [[1, "var(--muted)"]]}},
              axisTick: %{show: false},
              splitLine: %{show: false},
              axisLabel: %{show: false},
              detail: %{
                formatter: "{value}%",
                fontSize: 32,
                fontWeight: 600,
                color: "var(--foreground)",
                offsetCenter: [0, 0]
              },
              title: %{offsetCenter: [0, "24%"], color: "var(--muted-foreground)", fontSize: 13},
              data: [%{value: 72, name: "happy"}]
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
            class="h-64"
            label="Happy customers, 72 percent"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">Up from 68% in May.</.card_footer>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ chartRadialDial() {
	{{
		opts := map[string]any{
			"series": []map[string]any{
				{
					"type":       "gauge",
					"radius":     "85%",
					"startAngle": 220,
					"endAngle":   -40,
					"pointer":    map[string]any{"show": false},
					"progress": map[string]any{
						"show":      true,
						"overlap":   false,
						"roundCap":  true,
						"width":     16,
						"itemStyle": map[string]any{"color": "var(--chart-1)"},
					},
					"axisLine": map[string]any{
						"roundCap":  true,
						"lineStyle": map[string]any{"width": 16, "color": []any{[]any{1, "var(--muted)"}}},
					},
					"axisTick":  map[string]any{"show": false},
					"splitLine": map[string]any{"show": false},
					"axisLabel": map[string]any{"show": false},
					"detail": map[string]any{
						"formatter":    "{value}%",
						"fontSize":     32,
						"fontWeight":   600,
						"color":        "var(--foreground)",
						"offsetCenter": []int{0, 0},
					},
					"title": map[string]any{"offsetCenter": []any{0, "24%"}, "color": "var(--muted-foreground)", "fontSize": 13},
					"data":  []map[string]any{{"value": 72, "name": "happy"}},
				},
			},
		}
	}}
	@chartCard(
		"Radial dial",
		"Happy customers, June",
		"Up from 68% in May.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-64",
			Label:   "Happy customers, 72 percent",
			Headers: []string{"Measure", "Value"},
			Rows:    [][]any{{"Happy customers", "72%"}},
			Options: opts,
		},
	)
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

## Maendeleo ya mviringo

```elixir
defmodule MyAppWeb.ChartRadialGauge do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns,
        headers: ["Measure", "Value"],
        rows: [["Answer rate", "93%"]],
        options: %{
          series: [
            %{
              type: "gauge",
              radius: "85%",
              startAngle: 90,
              endAngle: -270,
              pointer: %{show: false},
              progress: %{
                show: true,
                overlap: false,
                roundCap: true,
                width: 16,
                itemStyle: %{color: "var(--chart-1)"}
              },
              axisLine: %{roundCap: true, lineStyle: %{width: 16, color: [[1, "var(--muted)"]]}},
              axisTick: %{show: false},
              splitLine: %{show: false},
              axisLabel: %{show: false},
              detail: %{
                formatter: "{value}%",
                fontSize: 32,
                fontWeight: 600,
                color: "var(--foreground)",
                offsetCenter: [0, 0]
              },
              data: [%{value: 93}]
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
            class="h-64"
            label="Answer rate, 93 percent"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          52 of 754 calls were missed.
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

templ chartRadialGauge() {
	{{
		opts := map[string]any{
			"series": []map[string]any{
				{
					"type":       "gauge",
					"radius":     "85%",
					"startAngle": 90,
					"endAngle":   -270,
					"pointer":    map[string]any{"show": false},
					"progress": map[string]any{
						"show":      true,
						"overlap":   false,
						"roundCap":  true,
						"width":     16,
						"itemStyle": map[string]any{"color": "var(--chart-1)"},
					},
					"axisLine": map[string]any{
						"roundCap":  true,
						"lineStyle": map[string]any{"width": 16, "color": []any{[]any{1, "var(--muted)"}}},
					},
					"axisTick":  map[string]any{"show": false},
					"splitLine": map[string]any{"show": false},
					"axisLabel": map[string]any{"show": false},
					"detail": map[string]any{
						"formatter":    "{value}%",
						"fontSize":     32,
						"fontWeight":   600,
						"color":        "var(--foreground)",
						"offsetCenter": []int{0, 0},
					},
					"data": []map[string]any{{"value": 93}},
				},
			},
		}
	}}
	@chartCard(
		"Radial progress",
		"Answer rate, June",
		"52 of 754 calls were missed.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-64",
			Label:   "Answer rate, 93 percent",
			Headers: []string{"Measure", "Value"},
			Rows:    [][]any{{"Answer rate", "93%"}},
			Options: opts,
		},
	)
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

## Paa za mviringo zenye mng'ao

```elixir
defmodule MyAppWeb.ChartRadialGlow do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    names = [
      "Phone",
      "Chat",
      "Web chat"
    ]

    values = [312, 268, 174]

    assigns =
      assign(assigns,
        headers: ["Channel", "Calls"],
        rows: Enum.zip_with([names, values], & &1),
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{bottom: 0, itemGap: 8},
          angleAxis: %{
            type: "value",
            max: 360,
            axisLabel: %{show: false},
            splitLine: %{show: false},
            axisLine: %{show: false}
          },
          radiusAxis: %{
            type: "category",
            data: names,
            inverse: true,
            axisLabel: %{show: false},
            axisLine: %{show: false},
            splitLine: %{show: false}
          },
          polar: %{radius: ["22%", "78%"], center: ["50%", "43%"]},
          # One series for each ring, so the legend names the colours.
          series:
            names
            |> Enum.zip(values)
            |> Enum.with_index(fn {name, value}, i ->
              %{
                name: name,
                type: "bar",
                stack: "ring",
                coordinateSystem: "polar",
                roundCap: true,
                barWidth: 16,
                data: List.replace_at(List.duplicate(nil, length(names)), i, value),
                showBackground: i == 0,
                backgroundStyle: %{color: "var(--muted)"}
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
            glow
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          The phone leads, and chat is close behind.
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

templ chartRadialGlow() {
	{{
		names := chartChannelNames(ctx)[:3]
		values := chartChannelValues[:3]
		series := make([]map[string]any, len(names))
		for i, name := range names {
			data := make([]any, len(names))
			data[i] = values[i]
			series[i] = map[string]any{
				"name":             name,
				"type":             "bar",
				"stack":            "ring",
				"coordinateSystem": "polar",
				"roundCap":         true,
				"barWidth":         16,
				"data":             data,
				"showBackground":   i == 0,
				"backgroundStyle":  map[string]any{"color": "var(--muted)"},
			}
		}
		desc := "Calls in June, by channel"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "item"},
			"legend":  map[string]any{"bottom": 0, "itemGap": 8},
			"angleAxis": map[string]any{
				"type":      "value",
				"max":       360,
				"axisLabel": map[string]any{"show": false},
				"splitLine": map[string]any{"show": false},
				"axisLine":  map[string]any{"show": false},
			},
			"radiusAxis": map[string]any{
				"type":      "category",
				"data":      names,
				"inverse":   true,
				"axisLabel": map[string]any{"show": false},
				"axisLine":  map[string]any{"show": false},
				"splitLine": map[string]any{"show": false},
			},
			"polar":  map[string]any{"radius": []string{"22%", "78%"}, "center": []string{"50%", "43%"}},
			"series": series,
		}
	}}
	@chartCard(
		"Radial bar with a glow",
		desc,
		"The phone leads, and chat is close behind.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-64",
			Glow:    true,
			Label:   desc,
			Headers: []string{"Channel", "Calls"},
			Rows:    chartRows(names, values),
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

## Paa za mviringo zenye mwinuko wa rangi

```elixir
defmodule MyAppWeb.ChartRadialGradient do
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
          tooltip: %{trigger: "item"},
          legend: %{bottom: 0, itemGap: 8},
          angleAxis: %{
            type: "value",
            max: 360,
            axisLabel: %{show: false},
            splitLine: %{show: false},
            axisLine: %{show: false}
          },
          radiusAxis: %{
            type: "category",
            data: names,
            inverse: true,
            axisLabel: %{show: false},
            axisLine: %{show: false},
            splitLine: %{show: false}
          },
          polar: %{radius: ["22%", "78%"], center: ["50%", "43%"]},
          # One series for each ring, so the legend names the colours.
          series:
            names
            |> Enum.zip(values)
            |> Enum.with_index(fn {name, value}, i ->
              %{
                name: name,
                type: "bar",
                stack: "ring",
                coordinateSystem: "polar",
                roundCap: true,
                barWidth: 14,
                data: List.replace_at(List.duplicate(nil, length(names)), i, value),
                showBackground: i == 0,
                backgroundStyle: %{color: "var(--muted)"}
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
            fill="gradient"
            label={description()}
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

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ chartRadialGradient() {
	{{
		names := chartChannelNames(ctx)
		desc := "900 calls in June, by channel"
	}}
	@chartCard(
		"Radial bar with a gradient",
		desc,
		"The phone brings 35% of the calls.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-64",
			Fill:    "gradient",
			Label:   desc,
			Headers: []string{"Channel", "Calls"},
			Rows:    chartRows(names, chartChannelValues),
			Options: chartRadialBarOptions(ctx, names, chartChannelValues),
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

func chartRadialBarOptions(ctx context.Context, names []string, values []int) map[string]any {
	series := make([]map[string]any, len(names))
	for i, name := range names {
		data := make([]any, len(names))
		data[i] = values[i]
		series[i] = map[string]any{
			"name":             name,
			"type":             "bar",
			"stack":            "ring",
			"coordinateSystem": "polar",
			"roundCap":         true,
			"barWidth":         14,
			"data":             data,
			"showBackground":   i == 0,
			"backgroundStyle":  map[string]any{"color": "var(--muted)"},
		}
	}
	return map[string]any{
		"tooltip": map[string]any{"trigger": "item"},
		"legend":  map[string]any{"bottom": 0, "itemGap": 8},
		"angleAxis": map[string]any{
			"type":      "value",
			"max":       360,
			"axisLabel": map[string]any{"show": false},
			"splitLine": map[string]any{"show": false},
			"axisLine":  map[string]any{"show": false},
		},
		"radiusAxis": map[string]any{
			"type":      "category",
			"data":      names,
			"inverse":   true,
			"axisLabel": map[string]any{"show": false},
			"axisLine":  map[string]any{"show": false},
			"splitLine": map[string]any{"show": false},
		},
		"polar":  map[string]any{"radius": []string{"22%", "78%"}, "center": []string{"50%", "43%"}},
		"series": series,
	}
}
```

## Paa za mviringo kwenye gridi

```elixir
defmodule MyAppWeb.ChartRadialGrid do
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
          tooltip: %{trigger: "item"},
          legend: %{bottom: 0, itemGap: 8},
          angleAxis: %{
            type: "value",
            max: 360,
            axisLabel: %{show: false},
            splitLine: %{show: true},
            axisLine: %{show: false}
          },
          radiusAxis: %{
            type: "category",
            data: names,
            inverse: true,
            axisLabel: %{show: false},
            axisLine: %{show: false},
            splitLine: %{show: true}
          },
          polar: %{radius: ["22%", "78%"], center: ["50%", "43%"]},
          # One series for each ring, so the legend names the colours.
          series:
            names
            |> Enum.zip(values)
            |> Enum.with_index(fn {name, value}, i ->
              %{
                name: name,
                type: "bar",
                stack: "ring",
                coordinateSystem: "polar",
                roundCap: true,
                barWidth: 10,
                data: List.replace_at(List.duplicate(nil, length(names)), i, value),
                showBackground: false,
                backgroundStyle: %{color: "var(--muted)"}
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

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ chartRadialGrid() {
	{{
		names := chartChannelNames(ctx)
		series := make([]map[string]any, len(names))
		for i, name := range names {
			data := make([]any, len(names))
			data[i] = chartChannelValues[i]
			series[i] = map[string]any{
				"name":             name,
				"type":             "bar",
				"stack":            "ring",
				"coordinateSystem": "polar",
				"roundCap":         true,
				"barWidth":         10,
				"data":             data,
				"showBackground":   false,
				"backgroundStyle":  map[string]any{"color": "var(--muted)"},
			}
		}
		desc := "900 calls in June, by channel"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "item"},
			"legend":  map[string]any{"bottom": 0, "itemGap": 8},
			"angleAxis": map[string]any{
				"type":      "value",
				"max":       360,
				"axisLabel": map[string]any{"show": false},
				"splitLine": map[string]any{"show": true},
				"axisLine":  map[string]any{"show": false},
			},
			"radiusAxis": map[string]any{
				"type":      "category",
				"data":      names,
				"inverse":   true,
				"axisLabel": map[string]any{"show": false},
				"axisLine":  map[string]any{"show": false},
				"splitLine": map[string]any{"show": true},
			},
			"polar":  map[string]any{"radius": []string{"22%", "78%"}, "center": []string{"50%", "43%"}},
			"series": series,
		}
	}}
	@chartCard(
		"Radial bar on a grid",
		desc,
		"The phone brings 35% of the calls.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-64",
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

## Nusu kipimo cha mviringo

```elixir
defmodule MyAppWeb.ChartRadialHalf do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    value = 87

    assigns =
      assign(assigns,
        headers: ["Measure", "Value"],
        rows: [["Sent on time", "87%"]],
        options: %{
          series: [
            %{
              type: "gauge",
              radius: "138%",
              center: ["50%", "88%"],
              startAngle: 180,
              endAngle: 0,
              pointer: %{show: false},
              progress: %{
                show: true,
                overlap: false,
                roundCap: true,
                width: 18,
                itemStyle: %{
                  color: %{
                    type: "linear",
                    x: 0,
                    y: 0,
                    x2: 1,
                    y2: 0,
                    colorStops: [
                      %{offset: 0, color: "var(--chart-3)"},
                      %{offset: 1, color: "var(--chart-1)"}
                    ]
                  }
                }
              },
              axisLine: %{roundCap: true, lineStyle: %{width: 18, color: [[1, "var(--muted)"]]}},
              axisTick: %{show: false},
              splitLine: %{show: false},
              axisLabel: %{show: false},
              detail: %{
                formatter: "{value}%",
                fontSize: 34,
                fontWeight: 600,
                color: "var(--foreground)",
                offsetCenter: [0, "-18%"]
              },
              title: %{offsetCenter: [0, "4%"], color: "var(--muted-foreground)", fontSize: 13},
              data: [%{value: value, name: "sent on time"}]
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
            class="h-52"
            reveal="start"
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Up from 81% in May.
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

templ chartRadialHalf() {
	{{
		desc := "Orders sent on time, June"
		opts := map[string]any{
			"series": []map[string]any{
				{
					"type":       "gauge",
					"radius":     "138%",
					"center":     []string{"50%", "88%"},
					"startAngle": 180,
					"endAngle":   0,
					"pointer":    map[string]any{"show": false},
					"progress": map[string]any{
						"show":     true,
						"overlap":  false,
						"roundCap": true,
						"width":    18,
						"itemStyle": map[string]any{
							"color": map[string]any{
								"type": "linear",
								"x":    0,
								"y":    0,
								"x2":   1,
								"y2":   0,
								"colorStops": []map[string]any{
									{"offset": 0, "color": "var(--chart-3)"},
									{"offset": 1, "color": "var(--chart-1)"},
								},
							},
						},
					},
					"axisLine": map[string]any{
						"roundCap":  true,
						"lineStyle": map[string]any{"width": 18, "color": []any{[]any{1, "var(--muted)"}}},
					},
					"axisTick":  map[string]any{"show": false},
					"splitLine": map[string]any{"show": false},
					"axisLabel": map[string]any{"show": false},
					"detail": map[string]any{
						"formatter":    "{value}%",
						"fontSize":     34,
						"fontWeight":   600,
						"color":        "var(--foreground)",
						"offsetCenter": []any{0, "-18%"},
					},
					"title": map[string]any{"offsetCenter": []any{0, "4%"}, "color": "var(--muted-foreground)", "fontSize": 13},
					"data":  []map[string]any{{"value": 87, "name": "sent on time"}},
				},
			},
		}
	}}
	@chartCard(
		"Radial half dial",
		desc,
		"Up from 81% in May.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-52",
			Reveal:  "start",
			Label:   desc,
			Headers: []string{"Measure", "Value"},
			Rows:    [][]any{{"Sent on time", "87%"}},
			Options: opts,
		},
	)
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

## Paa za mviringo zenye maandishi

```elixir
defmodule MyAppWeb.ChartRadialLabels do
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
          tooltip: %{trigger: "item"},
          legend: %{show: false},
          angleAxis: %{
            type: "value",
            max: 360,
            axisLabel: %{show: false},
            splitLine: %{show: false},
            axisLine: %{show: false}
          },
          radiusAxis: %{
            type: "category",
            data: names,
            inverse: true,
            axisLabel: %{show: false},
            axisLine: %{show: false},
            splitLine: %{show: false}
          },
          polar: %{radius: ["22%", "92%"]},
          # One series for each ring, so the legend names the colours.
          series:
            names
            |> Enum.zip(values)
            |> Enum.with_index(fn {name, value}, i ->
              %{
                name: name,
                type: "bar",
                stack: "ring",
                coordinateSystem: "polar",
                roundCap: false,
                barWidth: 18,
                data: List.replace_at(List.duplicate(nil, length(names)), i, value),
                showBackground: i == 0,
                backgroundStyle: %{color: "var(--muted)"},
                label: %{
                  show: true,
                  position: "start",
                  formatter: "{a}",
                  color: "var(--foreground)"
                }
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

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ chartRadialLabels() {
	{{
		names := chartChannelNames(ctx)
		series := make([]map[string]any, len(names))
		for i, name := range names {
			data := make([]any, len(names))
			data[i] = chartChannelValues[i]
			series[i] = map[string]any{
				"name":             name,
				"type":             "bar",
				"stack":            "ring",
				"coordinateSystem": "polar",
				"roundCap":         false,
				"barWidth":         18,
				"data":             data,
				"showBackground":   i == 0,
				"backgroundStyle":  map[string]any{"color": "var(--muted)"},
				"label": map[string]any{
					"show":      true,
					"position":  "start",
					"formatter": "{a}",
					"color":     "var(--foreground)",
				},
			}
		}
		desc := "900 calls in June, by channel"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "item"},
			"legend":  map[string]any{"show": false},
			"angleAxis": map[string]any{
				"type":      "value",
				"max":       360,
				"axisLabel": map[string]any{"show": false},
				"splitLine": map[string]any{"show": false},
				"axisLine":  map[string]any{"show": false},
			},
			"radiusAxis": map[string]any{
				"type":      "category",
				"data":      names,
				"inverse":   true,
				"axisLabel": map[string]any{"show": false},
				"axisLine":  map[string]any{"show": false},
				"splitLine": map[string]any{"show": false},
			},
			"polar":  map[string]any{"radius": []string{"22%", "92%"}},
			"series": series,
		}
	}}
	@chartCard(
		"Radial bar with labels",
		desc,
		"The phone brings 35% of the calls.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-64",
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

## Nusu duara iliyorundikwa

```elixir
defmodule MyAppWeb.ChartRadialStacked do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    staff = 354
    assistant = 348

    assigns =
      assign(assigns,
        headers: ["Answered by", "Calls"],
        rows: [
          ["Staff", staff],
          ["Assistant", assistant]
        ],
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{bottom: 0, itemGap: 8},
          angleAxis: %{
            type: "value",
            max: staff + assistant,
            startAngle: 180,
            endAngle: 0,
            show: false
          },
          radiusAxis: %{type: "category", data: ["Jun"], show: false},
          polar: %{radius: ["85%", "125%"], center: ["50%", "72%"]},
          series: [
            %{
              name: "Staff",
              type: "bar",
              stack: "calls",
              coordinateSystem: "polar",
              data: [staff],
              itemStyle: %{borderColor: "var(--card)", borderWidth: 2, borderRadius: 6}
            },
            %{
              name: "Assistant",
              type: "bar",
              stack: "calls",
              coordinateSystem: "polar",
              data: [assistant],
              itemStyle: %{borderColor: "var(--card)", borderWidth: 2, borderRadius: 6}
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
            class="h-64"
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

import "github.com/algolab-cloud/mojaui/go/ui"

templ chartRadialStacked() {
	{{
		staff := 354
		assistant := 348
		desc := "Answered calls, by staff and by the assistant"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "item"},
			"legend":  map[string]any{"bottom": 0, "itemGap": 8},
			"angleAxis": map[string]any{
				"type":       "value",
				"max":        staff + assistant,
				"startAngle": 180,
				"endAngle":   0,
				"show":       false,
			},
			"radiusAxis": map[string]any{"type": "category", "data": []string{"Jun"}, "show": false},
			"polar":      map[string]any{"radius": []string{"85%", "125%"}, "center": []string{"50%", "72%"}},
			"series": []map[string]any{
				{
					"name":             "Staff",
					"type":             "bar",
					"stack":            "calls",
					"coordinateSystem": "polar",
					"data":             []int{staff},
					"itemStyle":        map[string]any{"borderColor": "var(--card)", "borderWidth": 2, "borderRadius": 6},
				},
				{
					"name":             "Assistant",
					"type":             "bar",
					"stack":            "calls",
					"coordinateSystem": "polar",
					"data":             []int{assistant},
					"itemStyle":        map[string]any{"borderColor": "var(--card)", "borderWidth": 2, "borderRadius": 6},
				},
			},
		}
	}}
	@chartCard(
		"Stacked half circle",
		desc,
		"The assistant took half of the calls in June.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-64",
			Label:   desc,
			Headers: []string{"Answered by", "Calls"},
			Rows: [][]any{
				{"Staff", staff},
				{"Assistant", assistant},
			},
			Options: opts,
		},
	)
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
