# Chati za duara

## Pai

```elixir
defmodule MyAppWeb.ChartPieBasic do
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
              radius: "85%",
              itemStyle: %{borderColor: "var(--card)", borderWidth: 2},
              label: %{show: false},
              data:
                Enum.zip_with(names, values, fn name, value -> %{name: name, value: value} end)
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

templ chartPieBasic() {
	{{
		names := chartChannelNames(ctx)
		desc := "900 calls in June, by channel"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "item"},
			"legend":  map[string]any{"show": false},
			"series": []map[string]any{
				{
					"name":      "Calls",
					"type":      "pie",
					"radius":    "85%",
					"itemStyle": map[string]any{"borderColor": "var(--card)", "borderWidth": 2},
					"label":     map[string]any{"show": false},
					"data":      chartChannelData(names, chartChannelValues),
				},
			},
		}
	}}
	@chartCard(
		"Pie",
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

func chartChannelData(names []string, values []int) []map[string]any {
	out := make([]map[string]any, len(names))
	for i, name := range names {
		out[i] = map[string]any{"name": name, "value": values[i]}
	}
	return out
}
```

## Donati yenye chaguo la njia

```elixir
defmodule MyAppWeb.ChartPieInteractive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart
  import MyAppWeb.Components.UI.NativeSelect

  @keys ~w(phone chat web sms other)

  @impl true
  def mount(socket), do: {:ok, assign(socket, channel: "phone")}

  @impl true
  def handle_event("channel", %{"channel" => channel}, socket) when channel in @keys,
    do: {:noreply, assign(socket, channel: channel)}

  @impl true
  def render(assigns) do
    channels = [
      {"phone", "Phone", 312},
      {"chat", "Chat", 268},
      {"web", "Web chat", 174},
      {"sms", "SMS", 96},
      {"other", "Other", 50}
    ]

    {_, _, calls} = List.keyfind(channels, assigns.channel, 0)

    assigns =
      assign(assigns,
        choices: Enum.map(channels, fn {key, name, _} -> {name, key} end),
        headers: ["Channel", "Calls"],
        rows: Enum.map(channels, fn {_, name, value} -> [name, value] end),
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{show: false},
          series: [
            %{
              name: "Calls",
              type: "pie",
              radius: ["52%", "78%"],
              selectedMode: "single",
              selectedOffset: 10,
              itemStyle: %{borderColor: "var(--card)", borderWidth: 2},
              label: %{
                show: false,
                position: "center",
                formatter: "{number|#{calls}}\n{unit|#Calls}",
                rich: %{
                  number: %{
                    fontSize: 30,
                    fontWeight: 700,
                    lineHeight: 36,
                    color: "var(--foreground)"
                  },
                  unit: %{fontSize: 12, color: "var(--muted-foreground)"}
                }
              },
              data:
                Enum.map(channels, fn {key, name, value} ->
                  chosen? = key == assigns.channel
                  %{name: name, value: value, selected: chosen?, label: %{show: chosen?}}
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
        <.card_content class="flex flex-col gap-4">
          <form id={"#{@id}-form"} phx-change="channel" phx-target={@myself}>
            <.native_select
              id={"#{@id}-channel"}
              name="channel"
              size="sm"
              aria-label="Channel"
              value={@channel}
              options={@choices}
            />
          </form>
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
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"slices"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openChartPieInteractive() Example { return &chartPieInteractive{channel: "phone"} }

type chartPieInteractive struct {
	channel string
}

func (c *chartPieInteractive) handle(e *Event) {
	if e.Name == "channel" {
		if ch := e.get("channel"); slices.Contains(chartPieInteractiveKeys, ch) {
			c.channel = ch
		}
	}
}

templ (c *chartPieInteractive) view() {
	{{
		names := chartChannelNames(ctx)
		choices := make([]ui.SelectOption, len(names))
		data := make([]map[string]any, len(names))
		calls := 0
		for i, key := range chartPieInteractiveKeys {
			choices[i] = ui.SelectOption{Label: names[i], Value: key}
			chosen := key == c.channel
			if chosen {
				calls = chartChannelValues[i]
			}
			data[i] = map[string]any{
				"name":     names[i],
				"value":    chartChannelValues[i],
				"selected": chosen,
				"label":    map[string]any{"show": chosen},
			}
		}
		desc := "900 calls in June, by channel"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "item"},
			"legend":  map[string]any{"show": false},
			"series": []map[string]any{
				{
					"name":           "Calls",
					"type":           "pie",
					"radius":         []string{"52%", "78%"},
					"selectedMode":   "single",
					"selectedOffset": 10,
					"itemStyle":      map[string]any{"borderColor": "var(--card)", "borderWidth": 2},
					"label": map[string]any{
						"show":      false,
						"position":  "center",
						"formatter": "{number|" + strconv.Itoa(calls) + "}\n{unit|" + "Calls" + "}",
						"rich": map[string]any{
							"number": map[string]any{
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
	<div id="example" class="w-full max-w-xl p-6">
		@ui.Card(ui.CardProps{}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					Donut with a choice of channel
				}
				@ui.CardDescription(ui.PartProps{}) {
					{ desc }
				}
			}
			@ui.CardContent(ui.PartProps{Class: "flex flex-col gap-4"}) {
				<form id="example-form" { moja.On("change", moja.Post("channel"))... }>
					@ui.NativeSelect(ui.NativeSelectProps{
						Control: ui.Control{ID: "example-channel", Name: "channel", Value: c.channel},
						Size:    "sm",
						Options: choices,
						Attrs:   templ.Attributes{"aria-label": "Channel"},
					})
				</form>
				@ui.Chart(ui.ChartProps{
					ID:      "example-chart",
					Class:   "h-64",
					Label:   desc,
					Headers: []string{"Channel", "Calls"},
					Rows:    chartRows(names, chartChannelValues),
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

var chartPieInteractiveKeys = []string{"phone", "chat", "web", "sms", "other"}
```

## Pai yenye namba

```elixir
defmodule MyAppWeb.ChartPieLabels do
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
              radius: "72%",
              itemStyle: %{borderColor: "var(--card)", borderWidth: 2},
              label: %{formatter: "{c}", color: "var(--foreground)"},
              labelLine: %{length: 8, length2: 6},
              data:
                Enum.zip_with(names, values, fn name, value -> %{name: name, value: value} end)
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

templ chartPieLabels() {
	{{
		names := chartChannelNames(ctx)
		desc := "900 calls in June, by channel"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "item"},
			"legend":  map[string]any{"show": false},
			"series": []map[string]any{
				{
					"name":      "Calls",
					"type":      "pie",
					"radius":    "72%",
					"itemStyle": map[string]any{"borderColor": "var(--card)", "borderWidth": 2},
					"label":     map[string]any{"formatter": "{c}", "color": "var(--foreground)"},
					"labelLine": map[string]any{"length": 8, "length2": 6},
					"data":      chartChannelData(names, chartChannelValues),
				},
			},
		}
	}}
	@chartCard(
		"Pie with numbers",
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

func chartChannelData(names []string, values []int) []map[string]any {
	out := make([]map[string]any, len(names))
	for i, name := range names {
		out[i] = map[string]any{"name": name, "value": values[i]}
	}
	return out
}
```

## Pai yenye ufunguo

```elixir
defmodule MyAppWeb.ChartPieLegend do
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
          series: [
            %{
              name: "Calls",
              type: "pie",
              radius: "70%",
              center: ["50%", "42%"],
              itemStyle: %{borderColor: "var(--card)", borderWidth: 2},
              label: %{show: false},
              data:
                Enum.zip_with(names, values, fn name, value -> %{name: name, value: value} end)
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

templ chartPieLegend() {
	{{
		names := chartChannelNames(ctx)
		desc := "900 calls in June, by channel"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "item"},
			"legend":  map[string]any{"bottom": 0, "itemGap": 8},
			"series": []map[string]any{
				{
					"name":      "Calls",
					"type":      "pie",
					"radius":    "70%",
					"center":    []string{"50%", "42%"},
					"itemStyle": map[string]any{"borderColor": "var(--card)", "borderWidth": 2},
					"label":     map[string]any{"show": false},
					"data":      chartChannelData(names, chartChannelValues),
				},
			},
		}
	}}
	@chartCard(
		"Pie with a legend",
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

func chartChannelData(names []string, values []int) []map[string]any {
	out := make([]map[string]any, len(names))
	for i, name := range names {
		out[i] = map[string]any{"name": name, "value": values[i]}
	}
	return out
}
```

## Pai yenye majina

```elixir
defmodule MyAppWeb.ChartPieNames do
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
              radius: "60%",
              itemStyle: %{borderColor: "var(--card)", borderWidth: 2},
              label: %{formatter: "{b}", color: "var(--foreground)"},
              labelLine: %{length: 6, length2: 4},
              data:
                Enum.zip_with(names, values, fn name, value -> %{name: name, value: value} end)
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

templ chartPieNames() {
	{{
		names := chartChannelNames(ctx)
		desc := "900 calls in June, by channel"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "item"},
			"legend":  map[string]any{"show": false},
			"series": []map[string]any{
				{
					"name":      "Calls",
					"type":      "pie",
					"radius":    "60%",
					"itemStyle": map[string]any{"borderColor": "var(--card)", "borderWidth": 2},
					"label":     map[string]any{"formatter": "{b}", "color": "var(--foreground)"},
					"labelLine": map[string]any{"length": 6, "length2": 4},
					"data":      chartChannelData(names, chartChannelValues),
				},
			},
		}
	}}
	@chartCard(
		"Pie with names",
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

func chartChannelData(names []string, values []int) []map[string]any {
	out := make([]map[string]any, len(names))
	for i, name := range names {
		out[i] = map[string]any{"name": name, "value": values[i]}
	}
	return out
}
```

## Pai yenye michoro

```elixir
defmodule MyAppWeb.ChartPiePatterns do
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
          series: [
            %{
              name: "Calls",
              type: "pie",
              radius: "74%",
              center: ["50%", "42%"],
              padAngle: 2,
              label: %{show: false},
              # A pattern for each slice, so a print without colour can be read too.
              data:
                Enum.zip_with([names, values, ~w(solid hatched dots lines checks)], fn [
                                                                                         name,
                                                                                         value,
                                                                                         fill
                                                                                       ] ->
                  %{name: name, value: value, fill: fill}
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

templ chartPiePatterns() {
	{{
		names := chartChannelNames(ctx)
		fills := []string{"solid", "hatched", "dots", "lines", "checks"}
		data := make([]map[string]any, len(names))
		for i, name := range names {
			data[i] = map[string]any{"name": name, "value": chartChannelValues[i], "fill": fills[i]}
		}
		desc := "900 calls in June, by channel"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "item"},
			"legend":  map[string]any{"bottom": 0, "itemGap": 8},
			"series": []map[string]any{
				{
					"name":     "Calls",
					"type":     "pie",
					"radius":   "74%",
					"center":   []string{"50%", "42%"},
					"padAngle": 2,
					"label":    map[string]any{"show": false},
					"data":     data,
				},
			},
		}
	}}
	@chartCard(
		"Pie with patterns",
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

## Pai isiyo na mistari kati

```elixir
defmodule MyAppWeb.ChartPiePlain do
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
              radius: "85%",
              label: %{show: false},
              data:
                Enum.zip_with(names, values, fn name, value -> %{name: name, value: value} end)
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

templ chartPiePlain() {
	{{
		names := chartChannelNames(ctx)
		desc := "900 calls in June, by channel"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "item"},
			"legend":  map[string]any{"show": false},
			"series": []map[string]any{
				{
					"name":   "Calls",
					"type":   "pie",
					"radius": "85%",
					"label":  map[string]any{"show": false},
					"data":   chartChannelData(names, chartChannelValues),
				},
			},
		}
	}}
	@chartCard(
		"Pie without lines between",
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

func chartChannelData(names []string, values []int) []map[string]any {
	out := make([]map[string]any, len(names))
	for i, name := range names {
		out[i] = map[string]any{"name": name, "value": values[i]}
	}
	return out
}
```

## Pai la waridi

```elixir
defmodule MyAppWeb.ChartPieRose do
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
          series: [
            %{
              name: "Calls",
              type: "pie",
              radius: ["15%", "74%"],
              center: ["50%", "42%"],
              roseType: "area",
              itemStyle: %{borderColor: "var(--card)", borderWidth: 2, borderRadius: 4},
              label: %{show: false},
              data:
                Enum.zip_with(names, values, fn name, value -> %{name: name, value: value} end)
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

templ chartPieRose() {
	{{
		names := chartChannelNames(ctx)
		desc := "900 calls in June, by channel"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "item"},
			"legend":  map[string]any{"bottom": 0, "itemGap": 8},
			"series": []map[string]any{
				{
					"name":      "Calls",
					"type":      "pie",
					"radius":    []string{"15%", "74%"},
					"center":    []string{"50%", "42%"},
					"roseType":  "area",
					"itemStyle": map[string]any{"borderColor": "var(--card)", "borderWidth": 2, "borderRadius": 4},
					"label":     map[string]any{"show": false},
					"data":      chartChannelData(names, chartChannelValues),
				},
			},
		}
	}}
	@chartCard(
		"Pie as a rose",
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

func chartChannelData(names []string, values []int) []map[string]any {
	out := make([]map[string]any, len(names))
	for i, name := range names {
		out[i] = map[string]any{"name": name, "value": values[i]}
	}
	return out
}
```

## Pai ya duara mbili

```elixir
defmodule MyAppWeb.ChartPieStacked do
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

    may = [330, 190, 120, 88, 60]
    june = [312, 268, 174, 96, 50]

    slices = fn values ->
      Enum.zip_with(names, values, fn name, value -> %{name: name, value: value} end)
    end

    assigns =
      assign(assigns,
        headers: [
          "Channel",
          "May",
          "Jun"
        ],
        rows: Enum.zip_with([names, may, june], & &1),
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{show: false},
          series: [
            %{
              name: "May",
              type: "pie",
              radius: "48%",
              itemStyle: %{borderColor: "var(--card)", borderWidth: 2},
              label: %{show: false},
              data: slices.(may)
            },
            %{
              name: "Jun",
              type: "pie",
              radius: ["56%", "85%"],
              itemStyle: %{borderColor: "var(--card)", borderWidth: 2},
              label: %{show: false},
              data: slices.(june)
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
            label="Calls by channel, May inside and June outside"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Chat grew the most, from 190 to 268.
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

templ chartPieStacked() {
	{{
		names := chartChannelNames(ctx)
		may := []int{330, 190, 120, 88, 60}
		desc := "Calls by channel, May inside and June outside"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "item"},
			"legend":  map[string]any{"show": false},
			"series": []map[string]any{
				{
					"name":      "May",
					"type":      "pie",
					"radius":    "48%",
					"itemStyle": map[string]any{"borderColor": "var(--card)", "borderWidth": 2},
					"label":     map[string]any{"show": false},
					"data":      chartChannelData(names, may),
				},
				{
					"name":      "Jun",
					"type":      "pie",
					"radius":    []string{"56%", "85%"},
					"itemStyle": map[string]any{"borderColor": "var(--card)", "borderWidth": 2},
					"label":     map[string]any{"show": false},
					"data":      chartChannelData(names, chartChannelValues),
				},
			},
		}
	}}
	@chartCard(
		"Pie in two rings",
		desc,
		"Chat grew the most, from 190 to 268.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-64",
			Label:   desc,
			Headers: []string{"Channel", "May", "Jun"},
			Rows:    chartRows(names, may, chartChannelValues),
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

func chartChannelData(names []string, values []int) []map[string]any {
	out := make([]map[string]any, len(names))
	for i, name := range names {
		out[i] = map[string]any{"name": name, "value": values[i]}
	}
	return out
}
```
