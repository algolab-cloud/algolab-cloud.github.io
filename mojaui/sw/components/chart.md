# Chart

Chati shirikishi inayochorwa na Apache ECharts na kupewa mandhari ya tokeni za chati. Ni hiari: mwenyeji huongeza echarts.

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

## Usakinishaji

```bash
mix moja_ui.add chart
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Mifano

### Paa kwa vikundi

Simu zilizopokelewa na zilizokosa, Januari hadi Juni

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

### Mstari wenye vitone

Simu zilizopokelewa, Januari hadi Juni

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

### Donati yenye jumla

Simu 900 mwezi Juni, kwa njia

```elixir
defmodule MyAppWeb.ChartDonutText do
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
          series: [
            %{
              name: "Calls",
              type: "pie",
              radius: ["58%", "85%"],
              itemStyle: %{borderColor: "var(--card)", borderWidth: 2},
              label: %{
                show: false,
                position: "center",
                formatter: "{total|900}\n{unit|#Calls}",
                rich: %{
                  total: %{
                    fontSize: 30,
                    fontWeight: 700,
                    lineHeight: 36,
                    color: "var(--foreground)"
                  },
                  unit: %{fontSize: 12, color: "var(--muted-foreground)"}
                }
              },
              # Each slice has this label, so only the first one shows it.
              data:
                names
                |> Enum.zip(values)
                |> Enum.with_index(fn {name, value}, i ->
                  %{name: name, value: value, label: %{show: i == 0}}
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

templ chartDonutText() {
	{{
		names := chartChannelNames(ctx)
		data := make([]map[string]any, len(names))
		for i, name := range names {
			data[i] = map[string]any{"name": name, "value": chartChannelValues[i], "label": map[string]any{"show": i == 0}}
		}
		desc := "900 calls in June, by channel"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "item"},
			"legend":  map[string]any{"show": false},
			"series": []map[string]any{
				{
					"name":      "Calls",
					"type":      "pie",
					"radius":    []string{"58%", "85%"},
					"itemStyle": map[string]any{"borderColor": "var(--card)", "borderWidth": 2},
					"label": map[string]any{
						"show":      false,
						"position":  "center",
						"formatter": "{total|900}\n{unit|" + "Calls" + "}",
						"rich": map[string]any{
							"total": map[string]any{
								"fontSize":   30,
								"fontWeight": 700,
								"lineHeight": 36,
								"color":      "var(--foreground)",
							},
							"unit": map[string]any{"fontSize": 12, "color": "var(--muted-foreground)"},
						},
					},
					"data": data,
				},
			},
		}
	}}
	@chartCard(
		"Donut with a total",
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

### Rada yenye gridi yenye rangi

Alama kati ya 100, Juni

```elixir
defmodule MyAppWeb.ChartRadarFilled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    skills = [
      "Greeting",
      "Accuracy",
      "Speed",
      "Tone",
      "Follow-up"
    ]

    assistant = [86, 78, 90, 70, 65]

    assigns =
      assign(assigns,
        headers: ["Skill", "Assistant"],
        rows: Enum.zip_with([skills, assistant], & &1),
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{show: false},
          radar: %{
            indicator: Enum.map(skills, &%{name: &1, max: 100}),
            radius: "78%",
            splitArea: %{show: true, areaStyle: %{color: ["var(--muted)", "var(--card)"]}}
          },
          series: [
            %{
              type: "radar",
              data: [
                %{
                  name: "Assistant",
                  value: assistant,
                  symbol: "none",
                  areaStyle: %{opacity: 0.35}
                }
              ]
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
            label="Marks out of 100, June"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Best at speed, weakest at follow-up.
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

templ chartRadarFilled() {
	{{
		_, indicators := chartRadarSkills(ctx)
		radar := map[string]any{
			"indicator": indicators,
			"radius":    "78%",
			"splitArea": map[string]any{"show": true, "areaStyle": map[string]any{"color": []string{"var(--muted)", "var(--card)"}}},
		}
	}}
	@chartRadarSingle("Radar with a filled grid", "Marks out of 100, June", radar, chartRadarAssistantDatum(ctx))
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

var (
	chartRadarAssistant    = []int{86, 78, 90, 70, 65}
	chartRadarStaff        = []int{70, 60, 75, 85, 55}
	chartRadarAssistantAlt = []int{86, 78, 92, 60, 65}
	chartRadarStaffAlt     = []int{74, 88, 55, 93, 80}
)

func chartRadarSkills(ctx context.Context) ([]string, []map[string]any) {
	skills := []string{
		"Greeting",
		"Accuracy",
		"Speed",
		"Tone",
		"Follow-up",
	}
	indicators := make([]map[string]any, len(skills))
	for i, s := range skills {
		indicators[i] = map[string]any{"name": s, "max": 100}
	}
	return skills, indicators
}

templ chartRadarSingle(title, desc string, radar map[string]any, datum map[string]any) {
	{{
		skills, _ := chartRadarSkills(ctx)
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "item"},
			"legend":  map[string]any{"show": false},
			"radar":   radar,
			"series":  []map[string]any{{"type": "radar", "data": []map[string]any{datum}}},
		}
	}}
	@chartCard(
		title,
		desc,
		"Best at speed, weakest at follow-up.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-64",
			Label:   desc,
			Headers: []string{"Skill", "Assistant"},
			Rows:    chartRows(skills, chartRadarAssistant),
			Options: opts,
		},
	)
}

func chartRadarAssistantDatum(ctx context.Context) map[string]any {
	return map[string]any{
		"name":      "Assistant",
		"value":     chartRadarAssistant,
		"symbol":    "none",
		"areaStyle": map[string]any{"opacity": 0.35},
	}
}
```

### Maendeleo ya mviringo

Kiwango cha kupokea, Juni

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

### Paa za mlalo

Simu zilizopokelewa, Januari hadi Juni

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

### Kidokezo chenye namba fupi

Wageni kwa kifaa, kwa maelfu

```elixir
defmodule MyAppWeb.ChartTooltipFormatted do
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

    desktop = [1860, 2050, 1790, 2190, 2410, 2520]
    mobile = [1680, 1950, 2340, 2730, 3060, 3530]

    assigns =
      assign(assigns,
        headers: [
          "Month",
          "Desktop",
          "Mobile"
        ],
        rows: Enum.zip_with([months, desktop, mobile], & &1),
        options: %{
          tooltip: %{trigger: "axis", axisPointer: %{type: "shadow"}, valueKind: "compact"},
          grid: %{left: 12, right: 16, top: 12, bottom: 32},
          legend: %{bottom: 0},
          xAxis: %{type: "category", data: months, axisLine: %{show: false}},
          yAxis: %{type: "value", axisLabel: %{formatterKind: "compact"}},
          series: [
            %{
              name: "Desktop",
              type: "bar",
              data: desktop,
              stack: "calls",
              barCategoryGap: "25%",
              itemStyle: %{borderColor: "var(--card)", borderWidth: 1, borderRadius: 4}
            },
            %{
              name: "Mobile",
              type: "bar",
              data: mobile,
              stack: "calls",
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
            label="Visitors by device, in thousands"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          2.5K is short for 2,520.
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

templ chartTooltipFormatted() {
	{{
		months := chartMonths(ctx, 6)
		desktop := []int{1860, 2050, 1790, 2190, 2410, 2520}
		mobile := []int{1680, 1950, 2340, 2730, 3060, 3530}
		desc := "Visitors by device, in thousands"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis", "axisPointer": map[string]any{"type": "shadow"}, "valueKind": "compact"},
			"grid":    map[string]any{"left": 12, "right": 16, "top": 12, "bottom": 32},
			"legend":  map[string]any{"bottom": 0},
			"xAxis":   map[string]any{"type": "category", "data": months, "axisLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "value", "axisLabel": map[string]any{"formatterKind": "compact"}},
			"series": []map[string]any{
				{
					"name":           "Desktop",
					"type":           "bar",
					"data":           desktop,
					"stack":          "calls",
					"barCategoryGap": "25%",
					"itemStyle":      map[string]any{"borderColor": "var(--card)", "borderWidth": 1, "borderRadius": 4},
				},
				{
					"name":           "Mobile",
					"type":           "bar",
					"data":           mobile,
					"stack":          "calls",
					"barCategoryGap": "25%",
					"itemStyle":      map[string]any{"borderColor": "var(--card)", "borderWidth": 1, "borderRadius": 4},
				},
			},
		}
	}}
	@chartCard(
		"Tooltip with short numbers",
		desc,
		"2.5K is short for 2,520.",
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

### Imesasishwa na seva

```elixir
defmodule MyAppWeb.ChartLive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Chart
  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, values: [8, 14, 11, 19, 16])}

  @impl true
  def update(assigns, socket), do: {:ok, assign(socket, assigns)}

  @impl true
  def handle_event("more", _params, socket) do
    values =
      Enum.take(socket.assigns.values ++ [rem(length(socket.assigns.values) * 7, 13) + 10], -8)

    {:noreply, assign(socket, :values, values)}
  end

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :days, Enum.to_list(1..length(assigns.values)))

    ~H"""
    <div id={@id} class="flex w-full max-w-2xl flex-col gap-4 p-6">
      <.button
        id={"#{@id}-more"}
        variant="outline"
        size="sm"
        phx-click="more"
        phx-target={@myself}
        class="self-start"
      >
        Add a reading
      </.button>
      <.chart
        id={"#{@id}-chart"}
        label="Readings"
        headers={["Reading", "Value"]}
        rows={Enum.zip_with(@days, @values, fn d, v -> [d, v] end)}
        options={
          %{
            tooltip: %{trigger: "axis"},
            xAxis: %{type: "category", boundaryGap: false, data: @days},
            yAxis: %{type: "value"},
            series: [
              %{
                name: "Value",
                type: "line",
                data: @values,
                smooth: true,
                areaStyle: %{opacity: 0.12}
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

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openChartLive() Example { return &chartLive{values: []int{8, 14, 11, 19, 16}} }

type chartLive struct {
	values []int
}

func (c *chartLive) handle(e *Event) {
	if e.Name == "more" {
		next := (len(c.values)*7)%13 + 10
		c.values = append(c.values, next)
		if len(c.values) > 8 {
			c.values = c.values[len(c.values)-8:]
		}
	}
}

templ (c *chartLive) view() {
	{{
		days := make([]int, len(c.values))
		rows := make([][]any, len(c.values))
		for i, v := range c.values {
			days[i] = i + 1
			rows[i] = []any{i + 1, v}
		}
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis"},
			"xAxis":   map[string]any{"type": "category", "boundaryGap": false, "data": days},
			"yAxis":   map[string]any{"type": "value"},
			"series": []map[string]any{
				{
					"name":      "Value",
					"type":      "line",
					"data":      c.values,
					"smooth":    true,
					"areaStyle": map[string]any{"opacity": 0.12},
				},
			},
		}
	}}
	<div id="example" class="flex w-full max-w-2xl flex-col gap-4 p-6">
		@ui.Button(ui.ButtonProps{
			ID:      "example-more",
			Variant: "outline",
			Size:    "sm",
			Class:   "self-start",
			Attrs:   moja.OnClick(moja.Post("more")),
		}) {
			Add a reading
		}
		@ui.Chart(ui.ChartProps{
			ID:      "example-chart",
			Label:   "Readings",
			Headers: []string{"Reading", "Value"},
			Rows:    rows,
			Options: opts,
		})
	</div>
}
```

## Kuhusu

HTML pamoja na hook iliyowekwa pamoja (`phx-hook=".Chart"`), hakuna UI SDK. Seva huchora kontena yenye chaguo za chati kama JSON; hook huzichora. Ni hiari: mwenyeji huongeza `echarts` mwenyewe, na vijenzi vingine vya chati (`time_chart`, `bar_list`, `funnel_chart`) havihitaji chochote.

```heex
<.chart
  id="calls"
  label="Simu kwa siku"
  class="h-72"
  headers={["Siku", "Simu"]}
  rows={[["Jtatu", 12], ["Jnne", 18], ["Jtano", 9]]}
  options={%{
    xAxis: %{type: "category", data: ["Jtatu", "Jnne", "Jtano"]},
    yAxis: %{type: "value"},
    series: [%{type: "bar", data: [12, 18, 9]}]
  }}
/>
```

`options` ni ramani ya kawaida ya chaguo za ECharts. Rangi: andika `"var(--chart-1)"` (tokeni yoyote) popote rangi inapokwenda na hook huitatua, katika mandhari ya sasa na tena mandhari yanapobadilika kati ya mwanga na giza. Mfululizo huanza na `--chart-1` hadi `--chart-5` kwa mpangilio, na mihimili, mistari ya gridi, maandishi na kidokezo hutumia tokeni za muted, border na popover. JSON haiwezi kubeba kazi, kwa hiyo mambo mawili hutajwa kwa jina: `axisLabel: %{formatterKind: "compact" | "percent"}` na `tooltip: %{valueKind: "compact" | "percent"}`.

Kila kitu ndani ya `options` ni data, si HTML. ECharts huweka `formatter` ya kidokezo kwenye ukurasa kama HTML, kwa hiyo hook huisafisha: `<br/>` (au mstari mpya) pekee huachwa. `link` lazima iwe `http`, `https`, `mailto` au `tel`. `nil` katika mfululizo ni thamani isiyopo: ECharts huacha pengo. Nambari za `"compact"` na `"percent"` hufuata `lang` ya ukurasa.

`options` mpya kutoka kwa seva (kiraka cha LiveView) huisogeza chati hadi thamani mpya kwa uhuishaji; mchoro wa kwanza hutokea papo hapo. Uhuishaji huzimwa chini ya `prefers-reduced-motion`. Chati hujaza kontena yake na kufuata ukubwa wake; ipe kontena urefu kwa `class`.

### Mionekano ya kuchagua

Kila mwonekano ni jina, kwa hiyo seva inaweza kuuchagua na mtumiaji anaweza kuuhifadhi. Uweke kwenye chati kwa mfululizo wote, au ndani ya mfululizo mmoja wa `options` kwa huo peke yake (`%{type: "bar", data: […], fill: "hatched"}`):

- `fill`: kinachojaza pau, maeneo, vipande na maumbo ya rada. `solid`, `gradient` (hufifia kuelekea msingi), `fade` (kinyume chake), `duotone`, `outline`, `dots`, `lines`, `hatched`, `checks`, `blocks` (pau iliyokatwa vipande; cha juu huishia thamani ilipo) au `none` (eneo bila kujazwa, pau yenye ukingo tu).
- `stroke`: `solid`, `dashed` au `flowing`, ambayo vistari vyake hutembea kwa sekunde nne chati inapochorwa, na tena chini ya kielekezi.
- `glow`: `true` kwa mwanga laini wenye rangi ya mfululizo.
- `dots`: nukta za mstari. `none`, `dot`, `ring`, `square`, `diamond`, `halo`.
- `pending: 2`, ndani ya mfululizo tu: thamani zake mbili za mwisho si za mwisho kabisa. Mstari huwa na vistari hapo, pau huwa na milia. Mstari ulio ndani ya rundo (`stack`) hauwekewi vistari.

Na kwa chati nzima: `reveal` (jinsi mchoro uliokamilika unavyoonekana), `highlight` (mfululizo ulio chini ya kielekezi hubaki, mingine hufifia), `trace` (kinachofuata baada ya kielekezi hufifia), `legend` na `legend_shape`, `tooltip`, `background`, `brush` (ukanda wa kukuza sehemu), `group` (chati ambazo vidokezo vyake huonekana pamoja) na `loading`.

Muundo pia hutofautisha mfululizo bila rangi: upe kila mmoja `fill` yake.

Mfululizo wa `heatmap` hupata kipimo chake kutoka rangi moja, hafifu hadi kamili (`color` ndani ya mfululizo, au `--chart-1`). Mfululizo wa `sankey` hutia rangi safu ya kwanza na kuacha zinazofuata za kijivu, ili mtiririko ufuatwe hadi ulikotoka.

### Matukio

`on_select` hutuma tukio pau, nukta, kipande, kisanduku au nodi inapobonyezwa, likiwa na `%{"id" => …, "series" => …, "name" => …, "value" => …, "index" => …}`. Chati haina vitufe vya kibodi, kwa hiyo toa chaguo hilo hilo mahali pengine pia: jedwali au orodha ya kuchagua.

### Kuongeza `echarts` kwa mwenyeji

Hook husoma `window.echarts`, kwa hiyo maktaba huunganishwa na JavaScript ya mwenyeji mwenyewe, mara moja, na tu ikiwa anataka chati. Katika `assets/js/app.js`, baada ya `npm install echarts`:

```js
import * as echarts from "echarts/core"
import {BarChart, LineChart} from "echarts/charts"
import {GridComponent, TooltipComponent, LegendComponent} from "echarts/components"
import {SVGRenderer} from "echarts/renderers"

echarts.use([BarChart, LineChart, GridComponent, TooltipComponent, LegendComponent, SVGRenderer])
window.echarts = echarts
```

Ili ipakuliwe tu kwenye ukurasa wenye chati, weka `window.loadEcharts` badala ya `window.echarts`: function inayorudisha promise na kuweka maktaba kwenye `window.echarts`. Chati ya kwanza huiita. Mwongozo wa Chati unaonyesha jinsi ya kufanya.

Sajili aina za chati unazochora tu. Bila `window.echarts` chati haivunji ukurasa: kontena huonyesha ujumbe mfupi uliotafsiriwa (`data-state="missing"`) na konsoli ya kivinjari husema nini cha kuongeza.

Hakuna kinachohitaji `unsafe-eval`. Chini ya sera ya usalama wa maudhui isiyo na `style-src 'unsafe-inline'`, weka `tooltip: %{renderMode: "richText"}`: kidokezo huchorwa ndani ya chati.

### Ufikiaji

`label` inahitajika: chati ni picha moja kwa kisoma-skrini. Ukiipa pia `headers` na `rows`, jedwali lililofichwa hubeba nambari zile zile, jambo ambalo picha haiwezi.

## Marejeo ya API

### `<.chart>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | The chart's id; the hook needs it. |
| `options` (Inahitajika) | `map` | `—` | An ECharts option map, sent to the browser as JSON. |
| `label` | `string` | `nil` | The chart's accessible name. Required: a picture has no text of its own. |
| `headers` | `list` | `nil` | Column headings of the hidden table. |
| `rows` | `list` | `nil` | Rows of the hidden table, each a list of cells. |
| `renderer` | `"svg" \| "canvas"` | `"svg"` | Which ECharts renderer to ask for. The host must have registered it. |
| `fill` | `nil \| "solid" \| "gradient" \| "fade" \| "duotone" \| "outline" \| "dots" \| "lines" \| "hatched" \| "checks" \| "blocks" \| "none"` | `nil` | What the bars, areas and slices are filled with. A series can name its own. |
| `stroke` | `nil \| "solid" \| "dashed" \| "flowing"` | `nil` | The kind of line. A series can name its own. |
| `glow` | `boolean` | `false` | A soft light around the marks, in their colour. |
| `dots` | `nil \| "none" \| "dot" \| "ring" \| "square" \| "diamond" \| "halo"` | `nil` | The points of a line. A series can name its own. |
| `reveal` | `"none" \| "start" \| "end" \| "center" \| "edges" \| "up" \| "sweep"` | `"none"` | How the drawing comes into view the first time it is seen: from an edge, from the middle, from both edges, from the bottom, or around like a clock hand. |
| `highlight` | `boolean` | `false` | The series under the pointer stays, the others step back. |
| `trace` | `boolean` | `false` | What comes after the pointer steps back, for a chart with axes. |
| `legend` | `"auto" \| "none" \| "top" \| "bottom" \| "start" \| "end"` | `"auto"` | Where the legend is. `auto` shows one for two series or more, where `options` puts it. |
| `legend_shape` | `"dot" \| "square" \| "bar" \| "ring"` | `"dot"` | The mark before each name in the legend. |
| `tooltip` | `"card" \| "glass" \| "inverse" \| "none"` | `"card"` | The look of the tooltip: a card, frosted glass, dark on light (inverse), or none. |
| `background` | `"none" \| "dots" \| "grid" \| "lines" \| "checks"` | `"none"` | A faint pattern behind the drawing. |
| `brush` | `boolean` | `false` | A strip below the chart, to zoom in on a part. The host registers `DataZoomComponent`. |
| `group` | `string` | `nil` | Charts with the same group show their tooltips together. |
| `loading` | `boolean` | `false` | The numbers are on their way: a waiting picture in place of the chart. |
| `on_select` | `string` | `nil` | An event sent when a mark is pressed, with its series, name, value and index. |
| `target` | `any` | `nil` | The `phx-target` of `on_select`. |
| `class` | `any` | `nil` | Give the chart its height, for example `h-72`. |
| `rest` | `global` | `—` |  |

## Marejeo ya API (Go)

### `ui.Chart`

`Chart(p ChartProps)`

Chart renders a container for an ECharts visualization themed with the chart tokens.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | The chart's id; the hook needs it. |
| `Options` | `map[string]any` | Options is an ECharts option map encoded as JSON. |
| `Label` | `string` | The chart's accessible name. Required: a picture has no text of its own. |
| `Headers` | `[]string` | Column headings of the hidden table. |
| `Rows` | `[][]any` | Rows of the hidden table, each a list of cells. |
| `Renderer` | `string` | Which ECharts renderer to ask for. The host must have registered it. |
| `Fill` | `string` | What the bars, areas and slices are filled with. A series can name its own. |
| `Stroke` | `string` | The kind of line. A series can name its own. |
| `Glow` | `bool` | A soft light around the marks, in their colour. |
| `Dots` | `string` | The points of a line. A series can name its own. |
| `Reveal` | `string` | How the drawing comes into view the first time it is seen: from an edge, from the middle, from both edges, from the bottom, or around like a clock hand. |
| `Highlight` | `bool` | The series under the pointer stays, the others step back. |
| `Trace` | `bool` | What comes after the pointer steps back, for a chart with axes. |
| `Legend` | `string` | Where the legend is. `auto` shows one for two series or more, where `options` puts it. |
| `LegendShape` | `string` | The mark before each name in the legend. |
| `Tooltip` | `string` | The look of the tooltip: a card, frosted glass, dark on light (inverse), or none. |
| `Background` | `string` | A faint pattern behind the drawing. |
| `Brush` | `bool` | A strip below the chart, to zoom in on a part. The host registers `DataZoomComponent`. |
| `Group` | `string` | Charts with the same group show their tooltips together. |
| `Loading` | `bool` | The numbers are on their way: a waiting picture in place of the chart. |
| `OnSelect` | `string` | An event sent when a mark is pressed, with its series, name, value and index. |
| `Class` | `string` | Give the chart its height, for example `h-72`. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Chati haipati kitovu; vidokezo hufuata kielekezi.
