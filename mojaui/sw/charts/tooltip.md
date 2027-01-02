# Vidokezo vya chati

## Kidokezo

```elixir
defmodule MyAppWeb.ChartTooltipBasic do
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
              stack: "calls",
              barCategoryGap: "25%",
              itemStyle: %{borderColor: "var(--card)", borderWidth: 1, borderRadius: 4}
            },
            %{
              name: "Assistant",
              type: "bar",
              data: assistant,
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
            label="Answered calls, by staff and by the assistant"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          The tooltip lists every series of the month.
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

templ chartTooltipBasic() {
	{{
		months := chartMonths(ctx, 6)
		desc := "Answered calls, by staff and by the assistant"
		tooltip := map[string]any{"trigger": "axis", "axisPointer": map[string]any{"type": "shadow"}}
	}}
	@chartCard(
		"Tooltip",
		desc,
		"The tooltip lists every series of the month.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Label:   desc,
			Headers: []string{"Month", "Staff", "Assistant"},
			Rows:    chartRows(months, chartStaff6, chartAssistant6),
			Options: chartTooltipBarOptions(ctx, months, tooltip),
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

func chartTooltipBarOptions(ctx context.Context, months []string, tooltip map[string]any) map[string]any {
	return map[string]any{
		"tooltip": tooltip,
		"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 32},
		"legend":  map[string]any{"bottom": 0},
		"xAxis":   map[string]any{"type": "category", "data": months, "axisLine": map[string]any{"show": false}},
		"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
		"series": []map[string]any{
			{
				"name":           "Staff",
				"type":           "bar",
				"data":           chartStaff6,
				"stack":          "calls",
				"barCategoryGap": "25%",
				"itemStyle":      map[string]any{"borderColor": "var(--card)", "borderWidth": 1, "borderRadius": 4},
			},
			{
				"name":           "Assistant",
				"type":           "bar",
				"data":           chartAssistant6,
				"stack":          "calls",
				"barCategoryGap": "25%",
				"itemStyle":      map[string]any{"borderColor": "var(--card)", "borderWidth": 1, "borderRadius": 4},
			},
		},
	}
}
```

## Kidokezo chenye mistari ya mtambuka

```elixir
defmodule MyAppWeb.ChartTooltipCrosshair do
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
          tooltip: %{trigger: "axis", axisPointer: %{type: "cross", label: %{show: false}}},
          grid: %{left: 16, right: 16, top: 12, bottom: 32},
          legend: %{bottom: 0},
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
          Two lines cross where the pointer is.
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

templ chartTooltipCrosshair() {
	{{
		months := chartMonths(ctx, 6)
		desc := "Answered and missed calls, January to June"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "axis", "axisPointer": map[string]any{"type": "cross", "label": map[string]any{"show": false}}},
			"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 32},
			"legend":  map[string]any{"bottom": 0},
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
		"Tooltip with a crosshair",
		desc,
		"Two lines cross where the pointer is.",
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

## Kidokezo chenye namba fupi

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

## Kidokezo kama kioo chenye ukungu

```elixir
defmodule MyAppWeb.ChartTooltipGlass do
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
              stack: "calls",
              barCategoryGap: "25%",
              itemStyle: %{borderColor: "var(--card)", borderWidth: 1, borderRadius: 4}
            },
            %{
              name: "Assistant",
              type: "bar",
              data: assistant,
              stack: "calls",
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
            tooltip="glass"
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          The bars shine through behind the numbers.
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

templ chartTooltipGlass() {
	{{
		months := chartMonths(ctx, 6)
		desc := "Answered calls, by staff and by the assistant"
	}}
	@chartCard(
		"Tooltip like frosted glass",
		desc,
		"The bars shine through behind the numbers.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Tooltip: "glass",
			Label:   desc,
			Headers: []string{"Month", "Staff", "Assistant"},
			Rows:    chartRows(months, chartStaff6, chartAssistant6),
			Options: chartTooltipStackedOptions(ctx, months),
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

func chartTooltipStackedOptions(ctx context.Context, months []string) map[string]any {
	return map[string]any{
		"tooltip": map[string]any{"trigger": "axis", "axisPointer": map[string]any{"type": "shadow"}},
		"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 32},
		"legend":  map[string]any{"bottom": 0},
		"xAxis":   map[string]any{"type": "category", "data": months, "axisLine": map[string]any{"show": false}},
		"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
		"series": []map[string]any{
			{
				"name":           "Staff",
				"type":           "bar",
				"data":           chartStaff6,
				"stack":          "calls",
				"barCategoryGap": "25%",
				"itemStyle":      map[string]any{"borderColor": "var(--card)", "borderWidth": 1, "borderRadius": 4},
			},
			{
				"name":      "Assistant",
				"type":      "bar",
				"data":      chartAssistant6,
				"stack":     "calls",
				"itemStyle": map[string]any{"borderColor": "var(--card)", "borderWidth": 1, "borderRadius": 4},
			},
		},
	}
}
```

## Kidokezo cha rangi kinyume

```elixir
defmodule MyAppWeb.ChartTooltipInverse do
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
              stack: "calls",
              barCategoryGap: "25%",
              itemStyle: %{borderColor: "var(--card)", borderWidth: 1, borderRadius: 4}
            },
            %{
              name: "Assistant",
              type: "bar",
              data: assistant,
              stack: "calls",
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
            tooltip="inverse"
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Dark on a light page, light on a dark one.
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

templ chartTooltipInverse() {
	{{
		months := chartMonths(ctx, 6)
		desc := "Answered calls, by staff and by the assistant"
	}}
	@chartCard(
		"Tooltip in the opposite tone",
		desc,
		"Dark on a light page, light on a dark one.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Tooltip: "inverse",
			Label:   desc,
			Headers: []string{"Month", "Staff", "Assistant"},
			Rows:    chartRows(months, chartStaff6, chartAssistant6),
			Options: chartTooltipStackedOptions(ctx, months),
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

func chartTooltipStackedOptions(ctx context.Context, months []string) map[string]any {
	return map[string]any{
		"tooltip": map[string]any{"trigger": "axis", "axisPointer": map[string]any{"type": "shadow"}},
		"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 32},
		"legend":  map[string]any{"bottom": 0},
		"xAxis":   map[string]any{"type": "category", "data": months, "axisLine": map[string]any{"show": false}},
		"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
		"series": []map[string]any{
			{
				"name":           "Staff",
				"type":           "bar",
				"data":           chartStaff6,
				"stack":          "calls",
				"barCategoryGap": "25%",
				"itemStyle":      map[string]any{"borderColor": "var(--card)", "borderWidth": 1, "borderRadius": 4},
			},
			{
				"name":      "Assistant",
				"type":      "bar",
				"data":      chartAssistant6,
				"stack":     "calls",
				"itemStyle": map[string]any{"borderColor": "var(--card)", "borderWidth": 1, "borderRadius": 4},
			},
		},
	}
}
```

## Kidokezo cha sehemu moja

```elixir
defmodule MyAppWeb.ChartTooltipItem do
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
          tooltip: %{trigger: "item"},
          grid: %{left: 16, right: 16, top: 12, bottom: 32},
          legend: %{bottom: 0},
          xAxis: %{type: "category", data: months, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Staff",
              type: "bar",
              data: staff,
              stack: "calls",
              barCategoryGap: "25%",
              itemStyle: %{borderColor: "var(--card)", borderWidth: 1, borderRadius: 4}
            },
            %{
              name: "Assistant",
              type: "bar",
              data: assistant,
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
            label="Answered calls, by staff and by the assistant"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          The tooltip is about one part of the bar.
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

templ chartTooltipItem() {
	{{
		months := chartMonths(ctx, 6)
		desc := "Answered calls, by staff and by the assistant"
		tooltip := map[string]any{"trigger": "item"}
	}}
	@chartCard(
		"Tooltip for one part",
		desc,
		"The tooltip is about one part of the bar.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Label:   desc,
			Headers: []string{"Month", "Staff", "Assistant"},
			Rows:    chartRows(months, chartStaff6, chartAssistant6),
			Options: chartTooltipBarOptions(ctx, months, tooltip),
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

func chartTooltipBarOptions(ctx context.Context, months []string, tooltip map[string]any) map[string]any {
	return map[string]any{
		"tooltip": tooltip,
		"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 32},
		"legend":  map[string]any{"bottom": 0},
		"xAxis":   map[string]any{"type": "category", "data": months, "axisLine": map[string]any{"show": false}},
		"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
		"series": []map[string]any{
			{
				"name":           "Staff",
				"type":           "bar",
				"data":           chartStaff6,
				"stack":          "calls",
				"barCategoryGap": "25%",
				"itemStyle":      map[string]any{"borderColor": "var(--card)", "borderWidth": 1, "borderRadius": 4},
			},
			{
				"name":           "Assistant",
				"type":           "bar",
				"data":           chartAssistant6,
				"stack":          "calls",
				"barCategoryGap": "25%",
				"itemStyle":      map[string]any{"borderColor": "var(--card)", "borderWidth": 1, "borderRadius": 4},
			},
		},
	}
}
```

## Kidokezo chenye mstari

```elixir
defmodule MyAppWeb.ChartTooltipLine do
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
          tooltip: %{
            trigger: "axis",
            axisPointer: %{type: "line", lineStyle: %{type: "solid", color: "var(--ring)"}}
          },
          grid: %{left: 16, right: 16, top: 12, bottom: 32},
          legend: %{bottom: 0},
          xAxis: %{type: "category", data: months, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Staff",
              type: "bar",
              data: staff,
              stack: "calls",
              barCategoryGap: "25%",
              itemStyle: %{borderColor: "var(--card)", borderWidth: 1, borderRadius: 4}
            },
            %{
              name: "Assistant",
              type: "bar",
              data: assistant,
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
            label="Answered calls, by staff and by the assistant"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">A line marks the month.</.card_footer>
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

templ chartTooltipLine() {
	{{
		months := chartMonths(ctx, 6)
		desc := "Answered calls, by staff and by the assistant"
		tooltip := map[string]any{
			"trigger":     "axis",
			"axisPointer": map[string]any{"type": "line", "lineStyle": map[string]any{"type": "solid", "color": "var(--ring)"}},
		}
	}}
	@chartCard(
		"Tooltip with a line",
		desc,
		"A line marks the month.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Label:   desc,
			Headers: []string{"Month", "Staff", "Assistant"},
			Rows:    chartRows(months, chartStaff6, chartAssistant6),
			Options: chartTooltipBarOptions(ctx, months, tooltip),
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

func chartTooltipBarOptions(ctx context.Context, months []string, tooltip map[string]any) map[string]any {
	return map[string]any{
		"tooltip": tooltip,
		"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 32},
		"legend":  map[string]any{"bottom": 0},
		"xAxis":   map[string]any{"type": "category", "data": months, "axisLine": map[string]any{"show": false}},
		"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
		"series": []map[string]any{
			{
				"name":           "Staff",
				"type":           "bar",
				"data":           chartStaff6,
				"stack":          "calls",
				"barCategoryGap": "25%",
				"itemStyle":      map[string]any{"borderColor": "var(--card)", "borderWidth": 1, "borderRadius": 4},
			},
			{
				"name":           "Assistant",
				"type":           "bar",
				"data":           chartAssistant6,
				"stack":          "calls",
				"barCategoryGap": "25%",
				"itemStyle":      map[string]any{"borderColor": "var(--card)", "borderWidth": 1, "borderRadius": 4},
			},
		},
	}
}
```

## Kidokezo chenye asilimia

```elixir
defmodule MyAppWeb.ChartTooltipPercent do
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

    shares = [34.7, 29.8, 19.3, 10.7, 5.6]

    assigns =
      assign(assigns,
        headers: ["Channel", "Share of calls"],
        rows: Enum.zip_with(names, shares, fn name, share -> [name, "#{share}%"] end),
        options: %{
          tooltip: %{trigger: "item", valueKind: "percent"},
          legend: %{bottom: 0, itemGap: 8},
          series: [
            %{
              name: "Share of calls",
              type: "pie",
              radius: ["48%", "74%"],
              center: ["50%", "42%"],
              itemStyle: %{borderColor: "var(--card)", borderWidth: 2},
              label: %{show: false},
              data:
                Enum.zip_with(names, shares, fn name, share -> %{name: name, value: share} end)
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
            label="Share of the calls in June, by channel"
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

templ chartTooltipPercent() {
	{{
		names := chartChannelNames(ctx)
		shares := []float64{34.7, 29.8, 19.3, 10.7, 5.6}
		rows := make([][]any, len(names))
		data := make([]map[string]any, len(names))
		for i, name := range names {
			rows[i] = []any{name, strconv.FormatFloat(shares[i], 'f', -1, 64) + "%"}
			data[i] = map[string]any{"name": name, "value": shares[i]}
		}
		desc := "Share of the calls in June, by channel"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "item", "valueKind": "percent"},
			"legend":  map[string]any{"bottom": 0, "itemGap": 8},
			"series": []map[string]any{
				{
					"name":      "Share of calls",
					"type":      "pie",
					"radius":    []string{"48%", "74%"},
					"center":    []string{"50%", "42%"},
					"itemStyle": map[string]any{"borderColor": "var(--card)", "borderWidth": 2},
					"label":     map[string]any{"show": false},
					"data":      data,
				},
			},
		}
	}}
	@chartCard(
		"Tooltip with percentages",
		desc,
		"The phone brings 35% of the calls.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Label:   desc,
			Headers: []string{"Channel", "Share of calls"},
			Rows:    rows,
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

## Kidokezo kisicho na kiashiria

```elixir
defmodule MyAppWeb.ChartTooltipPlain do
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
          tooltip: %{trigger: "axis", axisPointer: %{type: "none"}},
          grid: %{left: 16, right: 16, top: 12, bottom: 32},
          legend: %{bottom: 0},
          xAxis: %{type: "category", data: months, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Staff",
              type: "bar",
              data: staff,
              stack: "calls",
              barCategoryGap: "25%",
              itemStyle: %{borderColor: "var(--card)", borderWidth: 1, borderRadius: 4}
            },
            %{
              name: "Assistant",
              type: "bar",
              data: assistant,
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
            label="Answered calls, by staff and by the assistant"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Only the tooltip, with nothing behind the bars.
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

templ chartTooltipPlain() {
	{{
		months := chartMonths(ctx, 6)
		desc := "Answered calls, by staff and by the assistant"
		tooltip := map[string]any{"trigger": "axis", "axisPointer": map[string]any{"type": "none"}}
	}}
	@chartCard(
		"Tooltip without a pointer",
		desc,
		"Only the tooltip, with nothing behind the bars.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-56",
			Label:   desc,
			Headers: []string{"Month", "Staff", "Assistant"},
			Rows:    chartRows(months, chartStaff6, chartAssistant6),
			Options: chartTooltipBarOptions(ctx, months, tooltip),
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

func chartTooltipBarOptions(ctx context.Context, months []string, tooltip map[string]any) map[string]any {
	return map[string]any{
		"tooltip": tooltip,
		"grid":    map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 32},
		"legend":  map[string]any{"bottom": 0},
		"xAxis":   map[string]any{"type": "category", "data": months, "axisLine": map[string]any{"show": false}},
		"yAxis":   map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
		"series": []map[string]any{
			{
				"name":           "Staff",
				"type":           "bar",
				"data":           chartStaff6,
				"stack":          "calls",
				"barCategoryGap": "25%",
				"itemStyle":      map[string]any{"borderColor": "var(--card)", "borderWidth": 1, "borderRadius": 4},
			},
			{
				"name":           "Assistant",
				"type":           "bar",
				"data":           chartAssistant6,
				"stack":          "calls",
				"barCategoryGap": "25%",
				"itemStyle":      map[string]any{"borderColor": "var(--card)", "borderWidth": 1, "borderRadius": 4},
			},
		},
	}
}
```

## Kidokezo kisicho na mpaka

```elixir
defmodule MyAppWeb.ChartTooltipPlainBox do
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
          tooltip: %{
            trigger: "axis",
            backgroundColor: "var(--foreground)",
            borderWidth: 0,
            textStyle: %{color: "var(--background)"}
          },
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
          Dark on a light page, light on a dark one.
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

templ chartTooltipPlainBox() {
	{{
		months := chartMonths(ctx, 6)
		desc := "Answered and missed calls, January to June"
		opts := map[string]any{
			"tooltip": map[string]any{
				"trigger":         "axis",
				"backgroundColor": "var(--foreground)",
				"borderWidth":     0,
				"textStyle":       map[string]any{"color": "var(--background)"},
			},
			"grid":   map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 32},
			"legend": map[string]any{"bottom": 0},
			"xAxis":  map[string]any{"type": "category", "data": months, "boundaryGap": false, "axisLine": map[string]any{"show": false}},
			"yAxis":  map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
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
		"Tooltip without a border",
		desc,
		"Dark on a light page, light on a dark one.",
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

## Kidokezo chenye maneno yako

```elixir
defmodule MyAppWeb.ChartTooltipText do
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
          # `{b}` is the month, `{c}` the number.
          tooltip: %{
            trigger: "axis",
            axisPointer: %{type: "shadow"},
            formatter: "{b}: {c} calls answered"
          },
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
          The sentence is in the language of the page.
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

templ chartTooltipText() {
	{{
		months := chartMonths(ctx, 6)
		desc := "Calls answered, January to June"
		opts := map[string]any{
			"tooltip": map[string]any{
				"trigger":     "axis",
				"axisPointer": map[string]any{"type": "shadow"},
				"formatter":   "{b}: {c} calls answered",
			},
			"grid":  map[string]any{"left": 16, "right": 16, "top": 12, "bottom": 0},
			"xAxis": map[string]any{"type": "category", "data": months, "axisLine": map[string]any{"show": false}},
			"yAxis": map[string]any{"type": "value", "splitNumber": 3, "axisLabel": map[string]any{"show": false}},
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
		"Tooltip with your own words",
		desc,
		"The sentence is in the language of the page.",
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
