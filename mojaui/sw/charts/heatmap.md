# Ramani za joto

## Ramani ya joto ya wiki

```elixir
defmodule MyAppWeb.ChartHeatmapHours do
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

    hours = Enum.map(8..18, &String.pad_leading("#{&1}", 2, "0"))
    # Made-up numbers: busy in the morning and after four, quiet at the weekend.
    calls =
      for {_, d} <- Enum.with_index(days) do
        for h <- 8..18 do
          peak = 34 - 5 * min(abs(h - 10), abs(h - 16))
          round(max(peak + rem(d * 7 + h * 5, 9), 2) * if(d > 4, do: 0.35, else: 1))
        end
      end

    assigns =
      assign(assigns,
        headers: ["Day" | hours],
        rows: Enum.zip_with(days, calls, &[&1 | &2]),
        options: %{
          tooltip: %{trigger: "item"},
          grid: %{left: 8, right: 0, top: 8, bottom: 44},
          xAxis: %{
            type: "category",
            data: hours,
            axisLine: %{show: false},
            splitLine: %{show: false}
          },
          yAxis: %{
            type: "category",
            data: days,
            inverse: true,
            axisLine: %{show: false},
            splitLine: %{show: false}
          },
          visualMap: %{text: ["Many", "Few"]},
          series: [
            %{
              name: "Calls",
              type: "heatmap",
              data:
                for(
                  {day, row} <- Enum.zip(days, calls),
                  {hour, value} <- Enum.zip(hours, row),
                  do: [hour, day, value]
                )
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
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Busiest at ten in the morning and at four in the afternoon.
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
	"fmt"
	"math"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ chartHeatmapHours() {
	{{
		days, hours, rows, data := chartHeatmapWeekData(ctx)
		headers := append([]string{"Day"}, hours...)
		desc := "Calls by day and hour"
		opts := map[string]any{
			"tooltip":   map[string]any{"trigger": "item"},
			"grid":      map[string]any{"left": 8, "right": 0, "top": 8, "bottom": 44},
			"xAxis":     map[string]any{"type": "category", "data": hours, "axisLine": map[string]any{"show": false}, "splitLine": map[string]any{"show": false}},
			"yAxis":     map[string]any{"type": "category", "data": days, "inverse": true, "axisLine": map[string]any{"show": false}, "splitLine": map[string]any{"show": false}},
			"visualMap": map[string]any{"text": []string{"Many", "Few"}},
			"series": []map[string]any{
				{"name": "Calls", "type": "heatmap", "data": data},
			},
		}
	}}
	@chartCard(
		"Heatmap of the week",
		desc,
		"Busiest at ten in the morning and at four in the afternoon.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-72",
			Label:   desc,
			Headers: headers,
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

func chartHeatmapWeekDays(ctx context.Context) []string {
	return []string{
		"Mon",
		"Tue",
		"Wed",
		"Thu",
		"Fri",
		"Sat",
		"Sun",
	}
}

func chartHeatmapWeekData(ctx context.Context) ([]string, []string, [][]any, [][]any) {
	days := chartHeatmapWeekDays(ctx)
	hours := make([]string, 11)
	for i := range hours {
		hours[i] = fmt.Sprintf("%02d", 8+i)
	}
	rows := make([][]any, len(days))
	data := make([][]any, 0, len(days)*len(hours))
	for d, day := range days {
		row := make([]any, 1+len(hours))
		row[0] = day
		factor := 1.0
		if d > 4 {
			factor = 0.35
		}
		for i, hour := range hours {
			h := 8 + i
			d1 := h - 10
			if d1 < 0 {
				d1 = -d1
			}
			d2 := h - 16
			if d2 < 0 {
				d2 = -d2
			}
			peak := 34 - 5*min(d1, d2)
			base := max(peak+(d*7+h*5)%9, 2)
			val := int(math.Round(float64(base) * factor))
			row[1+i] = val
			data = append(data, []any{hour, day, val})
		}
		rows[d] = row
	}
	return days, hours, rows, data
}
```

## Ramani ya joto ya hatua

```elixir
defmodule MyAppWeb.ChartHeatmapSteps do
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

    hours = Enum.map(8..18, &String.pad_leading("#{&1}", 2, "0"))
    # Made-up numbers: busy in the morning and after four, quiet at the weekend.
    calls =
      for {_, d} <- Enum.with_index(days) do
        for h <- 8..18 do
          peak = 34 - 5 * min(abs(h - 10), abs(h - 16))
          round(max(peak + rem(d * 7 + h * 5, 9), 2) * if(d > 4, do: 0.35, else: 1))
        end
      end

    assigns =
      assign(assigns,
        headers: ["Day" | hours],
        rows: Enum.zip_with(days, calls, &[&1 | &2]),
        options: %{
          tooltip: %{trigger: "item"},
          grid: %{left: 8, right: 0, top: 8, bottom: 44},
          xAxis: %{
            type: "category",
            data: hours,
            axisLine: %{show: false},
            splitLine: %{show: false}
          },
          yAxis: %{
            type: "category",
            data: days,
            inverse: true,
            axisLine: %{show: false},
            splitLine: %{show: false}
          },
          visualMap: %{
            type: "piecewise",
            itemWidth: 12,
            itemHeight: 12,
            itemGap: 10,
            text: nil,
            showLabel: true,
            pieces: [
              %{lt: 15, label: "0–14"},
              %{gte: 15, lt: 25, label: "15–24"},
              %{gte: 25, lt: 35, label: "25–34"},
              %{gte: 35, label: "35+"}
            ]
          },
          series: [
            %{
              name: "Calls",
              type: "heatmap",
              data:
                for(
                  {day, row} <- Enum.zip(days, calls),
                  {hour, value} <- Enum.zip(hours, row),
                  do: [hour, day, value]
                ),
              color: "var(--chart-3)"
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
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Four steps are easier to name than a sliding scale.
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
	"fmt"
	"math"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ chartHeatmapSteps() {
	{{
		days, hours, rows, data := chartHeatmapWeekData(ctx)
		headers := append([]string{"Day"}, hours...)
		desc := "Calls by day and hour"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "item"},
			"grid":    map[string]any{"left": 8, "right": 0, "top": 8, "bottom": 44},
			"xAxis":   map[string]any{"type": "category", "data": hours, "axisLine": map[string]any{"show": false}, "splitLine": map[string]any{"show": false}},
			"yAxis":   map[string]any{"type": "category", "data": days, "inverse": true, "axisLine": map[string]any{"show": false}, "splitLine": map[string]any{"show": false}},
			"visualMap": map[string]any{
				"type":       "piecewise",
				"itemWidth":  12,
				"itemHeight": 12,
				"itemGap":    10,
				"text":       nil,
				"showLabel":  true,
				"pieces": []map[string]any{
					{"lt": 15, "label": "0–14"},
					{"gte": 15, "lt": 25, "label": "15–24"},
					{"gte": 25, "lt": 35, "label": "25–34"},
					{"gte": 35, "label": "35+"},
				},
			},
			"series": []map[string]any{
				{"name": "Calls", "type": "heatmap", "data": data, "color": "var(--chart-3)"},
			},
		}
	}}
	@chartCard(
		"Heatmap in steps",
		desc,
		"Four steps are easier to name than a sliding scale.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-72",
			Label:   desc,
			Headers: headers,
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

func chartHeatmapWeekDays(ctx context.Context) []string {
	return []string{
		"Mon",
		"Tue",
		"Wed",
		"Thu",
		"Fri",
		"Sat",
		"Sun",
	}
}

func chartHeatmapWeekData(ctx context.Context) ([]string, []string, [][]any, [][]any) {
	days := chartHeatmapWeekDays(ctx)
	hours := make([]string, 11)
	for i := range hours {
		hours[i] = fmt.Sprintf("%02d", 8+i)
	}
	rows := make([][]any, len(days))
	data := make([][]any, 0, len(days)*len(hours))
	for d, day := range days {
		row := make([]any, 1+len(hours))
		row[0] = day
		factor := 1.0
		if d > 4 {
			factor = 0.35
		}
		for i, hour := range hours {
			h := 8 + i
			d1 := h - 10
			if d1 < 0 {
				d1 = -d1
			}
			d2 := h - 16
			if d2 < 0 {
				d2 = -d2
			}
			peak := 34 - 5*min(d1, d2)
			base := max(peak+(d*7+h*5)%9, 2)
			val := int(math.Round(float64(base) * factor))
			row[1+i] = val
			data = append(data, []any{hour, day, val})
		}
		rows[d] = row
	}
	return days, hours, rows, data
}
```

## Ramani ya joto yenye namba

```elixir
defmodule MyAppWeb.ChartHeatmapValues do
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

    shops = [
      "North",
      "South",
      "East",
      "West"
    ]

    orders = [
      [42, 51, 47, 63, 70, 78],
      [31, 28, 35, 33, 41, 38],
      [58, 62, 66, 71, 69, 84],
      [19, 24, 22, 30, 36, 45]
    ]

    assigns =
      assign(assigns,
        headers: ["Shop" | months],
        rows: Enum.zip_with(shops, orders, &[&1 | &2]),
        options: %{
          tooltip: %{trigger: "item"},
          grid: %{left: 8, right: 0, top: 8, bottom: 6},
          xAxis: %{
            type: "category",
            data: months,
            axisLine: %{show: false},
            splitLine: %{show: false}
          },
          yAxis: %{
            type: "category",
            data: shops,
            inverse: true,
            axisLine: %{show: false},
            splitLine: %{show: false}
          },
          visualMap: %{show: false},
          series: [
            %{
              name: "Orders",
              type: "heatmap",
              itemStyle: %{borderRadius: 6},
              label: %{show: true, fontWeight: 500},
              # White on the full colour, the text colour on the light one.
              data:
                for(
                  {shop, row} <- Enum.zip(shops, orders),
                  {month, value} <- Enum.zip(months, row),
                  do: %{
                    value: [month, shop, value],
                    label: %{color: if(value > 64, do: "white", else: "var(--foreground)")}
                  }
                )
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
            class="h-60"
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          East sells the most, and West has more than doubled.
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

templ chartHeatmapValues() {
	{{
		months := chartMonths(ctx, 6)
		shops := []string{"North", "South", "East", "West"}
		orders := [][]int{
			{42, 51, 47, 63, 70, 78},
			{31, 28, 35, 33, 41, 38},
			{58, 62, 66, 71, 69, 84},
			{19, 24, 22, 30, 36, 45},
		}
		headers := append([]string{"Shop"}, months...)
		rows := make([][]any, len(shops))
		data := make([]map[string]any, 0, len(shops)*len(months))
		for s, shop := range shops {
			row := make([]any, 1+len(months))
			row[0] = shop
			for m, month := range months {
				val := orders[s][m]
				row[1+m] = val
				color := "var(--foreground)"
				if val > 64 {
					color = "white"
				}
				data = append(data, map[string]any{
					"value": []any{month, shop, val},
					"label": map[string]any{"color": color},
				})
			}
			rows[s] = row
		}
		desc := "Orders by shop and month"
		opts := map[string]any{
			"tooltip":   map[string]any{"trigger": "item"},
			"grid":      map[string]any{"left": 8, "right": 0, "top": 8, "bottom": 6},
			"xAxis":     map[string]any{"type": "category", "data": months, "axisLine": map[string]any{"show": false}, "splitLine": map[string]any{"show": false}},
			"yAxis":     map[string]any{"type": "category", "data": shops, "inverse": true, "axisLine": map[string]any{"show": false}, "splitLine": map[string]any{"show": false}},
			"visualMap": map[string]any{"show": false},
			"series": []map[string]any{
				{
					"name":      "Orders",
					"type":      "heatmap",
					"itemStyle": map[string]any{"borderRadius": 6},
					"label":     map[string]any{"show": true, "fontWeight": 500},
					"data":      data,
				},
			},
		}
	}}
	@chartCard(
		"Heatmap with the numbers",
		desc,
		"East sells the most, and West has more than doubled.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-60",
			Label:   desc,
			Headers: headers,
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

## Ramani ya joto ya mwaka

```elixir
defmodule MyAppWeb.ChartHeatmapYear do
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

    dates = Date.range(~D[2026-01-01], ~D[2026-12-31])
    # Made-up numbers: a quiet start, a busy end of the year, closed on Sunday.
    orders =
      for {date, i} <- Enum.with_index(dates), into: %{} do
        weekday = Date.day_of_week(date)
        busy = 3 + i / 25 + weekday + rem(i * 7 + div(i, 9) * 3, 5)
        {date, if(weekday == 7, do: 0, else: round(busy))}
      end

    monday = Date.beginning_of_week(~D[2026-01-01])
    weeks = for n <- 0..52, do: Date.add(monday, n * 7)

    assigns =
      assign(assigns,
        headers: ["Week from" | days],
        rows:
          Enum.map(weeks, fn week ->
            [Date.to_iso8601(week) | Enum.map(0..6, &orders[Date.add(week, &1)])]
          end),
        options: %{
          tooltip: %{trigger: "item"},
          calendar: %{
            range: "2026",
            cellSize: ["auto", 15],
            left: 48,
            # The names start with Sunday, whichever day the week starts with.
            dayLabel: %{nameMap: [List.last(days) | Enum.drop(days, -1)]}
          },
          visualMap: %{
            left: 48,
            text: ["Many", "Few"]
          },
          series: [
            %{
              name: "Orders",
              type: "heatmap",
              coordinateSystem: "calendar",
              itemStyle: %{borderRadius: 3},
              data: Enum.map(dates, &[Date.to_iso8601(&1), orders[&1]])
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-5xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <p class="mb-2 text-xs text-muted-foreground lg:hidden">
            The year is wider than the screen: scroll sideways.
          </p>
          <div
            tabindex="0"
            role="region"
            aria-label="A year of orders, scrolls sideways"
            class="overflow-x-auto"
          >
            <div class="mx-auto min-w-3xl">
              <.chart
                id={"#{@id}-chart"}
                class="h-44"
                label={description()}
                headers={@headers}
                rows={@rows}
                options={@options}
              />
            </div>
          </div>
        </.card_content>
        <.card_footer class="text-sm">
          Quiet in January, busy in December, closed on Sundays.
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
	"math"
	"time"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ chartHeatmapYear() {
	{{
		days := chartHeatmapWeekDays(ctx)
		start := time.Date(2026, 1, 1, 0, 0, 0, 0, time.UTC)
		end := time.Date(2026, 12, 31, 0, 0, 0, 0, time.UTC)
		orders := map[string]int{}
		seriesData := make([][]any, 0, 365)
		for d, i := start, 0; !d.After(end); d, i = d.AddDate(0, 0, 1), i+1 {
			weekday := int(d.Weekday())
			if weekday == 0 {
				weekday = 7
			}
			val := 0
			if weekday != 7 {
				busy := 3.0 + float64(i)/25.0 + float64(weekday) + float64((i*7+(i/9)*3)%5)
				val = int(math.Round(busy))
			}
			iso := d.Format("2006-01-02")
			orders[iso] = val
			seriesData = append(seriesData, []any{iso, val})
		}
		monday := time.Date(2025, 12, 29, 0, 0, 0, 0, time.UTC)
		rows := make([][]any, 53)
		for w := range 53 {
			week := monday.AddDate(0, 0, w*7)
			row := make([]any, 8)
			row[0] = week.Format("2006-01-02")
			for offset := range 7 {
				iso := week.AddDate(0, 0, offset).Format("2006-01-02")
				if v, ok := orders[iso]; ok {
					row[1+offset] = v
				}
			}
			rows[w] = row
		}
		nameMap := append([]string{days[len(days)-1]}, days[:len(days)-1]...)
		headers := append([]string{"Week from"}, days...)
		desc := "Orders on each day of 2026"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "item"},
			"calendar": map[string]any{
				"range":    "2026",
				"cellSize": []any{"auto", 15},
				"left":     48,
				"dayLabel": map[string]any{"nameMap": nameMap},
			},
			"visualMap": map[string]any{
				"left": 48,
				"text": []string{"Many", "Few"},
			},
			"series": []map[string]any{
				{
					"name":             "Orders",
					"type":             "heatmap",
					"coordinateSystem": "calendar",
					"itemStyle":        map[string]any{"borderRadius": 3},
					"data":             seriesData,
				},
			},
		}
	}}
	<div id="example" class="w-full max-w-5xl p-6">
		@ui.Card(ui.CardProps{}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					Heatmap of a year
				}
				@ui.CardDescription(ui.PartProps{}) {
					{ desc }
				}
			}
			@ui.CardContent(ui.PartProps{}) {
				<p class="mb-2 text-xs text-muted-foreground lg:hidden">
					The year is wider than the screen: scroll sideways.
				</p>
				<div
					tabindex="0"
					role="region"
					aria-label="A year of orders, scrolls sideways"
					class="overflow-x-auto"
				>
					<div class="mx-auto min-w-3xl">
						@ui.Chart(ui.ChartProps{
							ID:      "example-chart",
							Class:   "h-44",
							Label:   desc,
							Headers: headers,
							Rows:    rows,
							Options: opts,
						})
					</div>
				</div>
			}
			@ui.CardFooter(ui.PartProps{Class: "text-sm"}) {
				Quiet in January, busy in December, closed on Sundays.
			}
		}
	</div>
}

func chartHeatmapWeekDays(ctx context.Context) []string {
	return []string{
		"Mon",
		"Tue",
		"Wed",
		"Thu",
		"Fri",
		"Sat",
		"Sun",
	}
}
```
