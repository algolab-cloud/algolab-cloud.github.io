# Chati za rada

## Rada

```elixir
defmodule MyAppWeb.ChartRadarBasic do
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
          radar: %{indicator: Enum.map(skills, &%{name: &1, max: 100}), radius: "78%"},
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

templ chartRadarBasic() {
	{{
		skills, indicators := chartRadarSkills(ctx)
		assistant := []int{86, 78, 90, 70, 65}
		desc := "Marks out of 100, June"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "item"},
			"legend":  map[string]any{"show": false},
			"radar":   map[string]any{"indicator": indicators, "radius": "78%"},
			"series": []map[string]any{
				{
					"type": "radar",
					"data": []map[string]any{
						{
							"name":      "Assistant",
							"value":     assistant,
							"symbol":    "none",
							"areaStyle": map[string]any{"opacity": 0.35},
						},
					},
				},
			},
		}
	}}
	@chartCard(
		"Radar",
		desc,
		"Best at speed, weakest at follow-up.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-64",
			Label:   desc,
			Headers: []string{"Skill", "Assistant"},
			Rows:    chartRows(skills, assistant),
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
```

## Rada kwenye duara

```elixir
defmodule MyAppWeb.ChartRadarCircle do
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
            shape: "circle",
            radius: "78%"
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

templ chartRadarCircle() {
	{{
		_, indicators := chartRadarSkills(ctx)
		radar := map[string]any{"indicator": indicators, "shape": "circle", "radius": "78%"}
	}}
	@chartRadarSingle("Radar on a circle", "Marks out of 100, June", radar, chartRadarAssistantDatum(ctx))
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

## Rada kwenye duara zenye rangi

```elixir
defmodule MyAppWeb.ChartRadarCircleFilled do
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
            shape: "circle",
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

templ chartRadarCircleFilled() {
	{{
		_, indicators := chartRadarSkills(ctx)
		radar := map[string]any{
			"indicator": indicators,
			"shape":     "circle",
			"radius":    "78%",
			"splitArea": map[string]any{"show": true, "areaStyle": map[string]any{"color": []string{"var(--muted)", "var(--card)"}}},
		}
	}}
	@chartRadarSingle("Radar on filled rings", "Marks out of 100, June", radar, chartRadarAssistantDatum(ctx))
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

## Rada kwenye duara pekee

```elixir
defmodule MyAppWeb.ChartRadarCirclePlain do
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
            shape: "circle",
            radius: "78%",
            axisLine: %{show: false}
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

templ chartRadarCirclePlain() {
	{{
		_, indicators := chartRadarSkills(ctx)
		radar := map[string]any{
			"indicator": indicators,
			"shape":     "circle",
			"radius":    "78%",
			"axisLine":  map[string]any{"show": false},
		}
	}}
	@chartRadarSingle("Radar on rings only", "Marks out of 100, June", radar, chartRadarAssistantDatum(ctx))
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

## Rada yenye vitone

```elixir
defmodule MyAppWeb.ChartRadarDots do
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
          radar: %{indicator: Enum.map(skills, &%{name: &1, max: 100}), radius: "78%"},
          series: [
            %{
              type: "radar",
              data: [
                %{
                  name: "Assistant",
                  value: assistant,
                  symbol: "circle",
                  symbolSize: 8,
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

templ chartRadarDots() {
	{{
		_, indicators := chartRadarSkills(ctx)
		radar := map[string]any{"indicator": indicators, "radius": "78%"}
		datum := map[string]any{
			"name":       "Assistant",
			"value":      chartRadarAssistant,
			"symbol":     "circle",
			"symbolSize": 8,
			"areaStyle":  map[string]any{"opacity": 0.35},
		}
	}}
	@chartRadarSingle("Radar with dots", "Marks out of 100, June", radar, datum)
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
```

## Rada yenye gridi yenye rangi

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

## Rada yenye mng'ao

```elixir
defmodule MyAppWeb.ChartRadarGlow do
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

    assistant = [86, 78, 92, 60, 65]
    staff = [74, 88, 55, 93, 80]

    assigns =
      assign(assigns,
        headers: [
          "Skill",
          "Assistant",
          "Staff"
        ],
        rows: Enum.zip_with([skills, assistant, staff], & &1),
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{bottom: 0},
          radar: %{
            indicator: Enum.map(skills, &%{name: &1, max: 100}),
            radius: "58%",
            center: ["50%", "46%"]
          },
          series: [
            %{
              type: "radar",
              data: [
                %{name: "Assistant", value: assistant},
                %{name: "Staff", value: staff}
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
            class="h-72"
            fill="outline"
            dots="diamond"
            glow
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          The assistant is faster. Staff have the better tone.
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

templ chartRadarGlow() {
	{{
		skills, indicators := chartRadarSkills(ctx)
		desc := "Marks out of 100, June"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "item"},
			"legend":  map[string]any{"bottom": 0},
			"radar": map[string]any{
				"indicator": indicators,
				"radius":    "58%",
				"center":    []string{"50%", "46%"},
			},
			"series": []map[string]any{
				{
					"type": "radar",
					"data": []map[string]any{
						{"name": "Assistant", "value": chartRadarAssistantAlt},
						{"name": "Staff", "value": chartRadarStaffAlt},
					},
				},
			},
		}
	}}
	@chartCard(
		"Radar with a glow",
		desc,
		"The assistant is faster. Staff have the better tone.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-72",
			Fill:    "outline",
			Dots:    "diamond",
			Glow:    true,
			Label:   desc,
			Headers: []string{"Skill", "Assistant", "Staff"},
			Rows:    chartRows(skills, chartRadarAssistantAlt, chartRadarStaffAlt),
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
```

## Rada yenye ufunguo

```elixir
defmodule MyAppWeb.ChartRadarLegend do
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
    staff = [70, 60, 75, 85, 55]

    assigns =
      assign(assigns,
        headers: [
          "Skill",
          "Assistant",
          "Staff"
        ],
        rows: Enum.zip_with([skills, assistant, staff], & &1),
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{bottom: 0, itemGap: 8},
          radar: %{
            indicator: Enum.map(skills, &%{name: &1, max: 100}),
            radius: "70%",
            center: ["50%", "47%"]
          },
          series: [
            %{
              type: "radar",
              data: [
                %{
                  name: "Assistant",
                  value: assistant,
                  symbol: "none",
                  areaStyle: %{opacity: 0.2}
                },
                %{
                  name: "Staff",
                  value: staff,
                  symbol: "none",
                  areaStyle: %{opacity: 0.2}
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
          The assistant is faster. Staff have the better tone.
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

templ chartRadarLegend() {
	{{
		skills, indicators := chartRadarSkills(ctx)
		desc := "Marks out of 100, June"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "item"},
			"legend":  map[string]any{"bottom": 0, "itemGap": 8},
			"radar": map[string]any{
				"indicator": indicators,
				"radius":    "70%",
				"center":    []string{"50%", "47%"},
			},
			"series": []map[string]any{
				{
					"type": "radar",
					"data": []map[string]any{
						{
							"name":      "Assistant",
							"value":     chartRadarAssistant,
							"symbol":    "none",
							"areaStyle": map[string]any{"opacity": 0.2},
						},
						{
							"name":      "Staff",
							"value":     chartRadarStaff,
							"symbol":    "none",
							"areaStyle": map[string]any{"opacity": 0.2},
						},
					},
				},
			},
		}
	}}
	@chartCard(
		"Radar with a legend",
		desc,
		"The assistant is faster. Staff have the better tone.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-64",
			Label:   desc,
			Headers: []string{"Skill", "Assistant", "Staff"},
			Rows:    chartRows(skills, chartRadarAssistant, chartRadarStaff),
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
```

## Rada yenye mistari pekee

```elixir
defmodule MyAppWeb.ChartRadarLines do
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
    staff = [70, 60, 75, 85, 55]

    assigns =
      assign(assigns,
        headers: [
          "Skill",
          "Assistant",
          "Staff"
        ],
        rows: Enum.zip_with([skills, assistant, staff], & &1),
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{show: false},
          radar: %{indicator: Enum.map(skills, &%{name: &1, max: 100}), radius: "78%"},
          series: [
            %{
              type: "radar",
              data: [
                %{
                  name: "Assistant",
                  value: assistant,
                  symbol: "none",
                  lineStyle: %{width: 2}
                },
                %{
                  name: "Staff",
                  value: staff,
                  symbol: "none",
                  lineStyle: %{width: 2}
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
          The assistant is faster. Staff have the better tone.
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

templ chartRadarLines() {
	{{
		skills, indicators := chartRadarSkills(ctx)
		desc := "Marks out of 100, June"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "item"},
			"legend":  map[string]any{"show": false},
			"radar":   map[string]any{"indicator": indicators, "radius": "78%"},
			"series": []map[string]any{
				{
					"type": "radar",
					"data": []map[string]any{
						{
							"name":      "Assistant",
							"value":     chartRadarAssistant,
							"symbol":    "none",
							"lineStyle": map[string]any{"width": 2},
						},
						{
							"name":      "Staff",
							"value":     chartRadarStaff,
							"symbol":    "none",
							"lineStyle": map[string]any{"width": 2},
						},
					},
				},
			},
		}
	}}
	@chartCard(
		"Radar with lines only",
		desc,
		"The assistant is faster. Staff have the better tone.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-64",
			Label:   desc,
			Headers: []string{"Skill", "Assistant", "Staff"},
			Rows:    chartRows(skills, chartRadarAssistant, chartRadarStaff),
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
```

## Rada yenye mfululizo miwili

```elixir
defmodule MyAppWeb.ChartRadarMultiple do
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
    staff = [70, 60, 75, 85, 55]

    assigns =
      assign(assigns,
        headers: [
          "Skill",
          "Assistant",
          "Staff"
        ],
        rows: Enum.zip_with([skills, assistant, staff], & &1),
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{show: false},
          radar: %{indicator: Enum.map(skills, &%{name: &1, max: 100}), radius: "78%"},
          series: [
            %{
              type: "radar",
              data: [
                %{
                  name: "Assistant",
                  value: assistant,
                  symbol: "none",
                  areaStyle: %{opacity: 0.2}
                },
                %{
                  name: "Staff",
                  value: staff,
                  symbol: "none",
                  areaStyle: %{opacity: 0.2}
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
          The assistant is faster. Staff have the better tone.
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

templ chartRadarMultiple() {
	{{
		skills, indicators := chartRadarSkills(ctx)
		assistant := []int{86, 78, 90, 70, 65}
		staff := []int{70, 60, 75, 85, 55}
		desc := "Marks out of 100, June"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "item"},
			"legend":  map[string]any{"show": false},
			"radar":   map[string]any{"indicator": indicators, "radius": "78%"},
			"series": []map[string]any{
				{
					"type": "radar",
					"data": []map[string]any{
						{
							"name":      "Assistant",
							"value":     assistant,
							"symbol":    "none",
							"areaStyle": map[string]any{"opacity": 0.2},
						},
						{
							"name":      "Staff",
							"value":     staff,
							"symbol":    "none",
							"areaStyle": map[string]any{"opacity": 0.2},
						},
					},
				},
			},
		}
	}}
	@chartCard(
		"Radar with two series",
		desc,
		"The assistant is faster. Staff have the better tone.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-64",
			Label:   desc,
			Headers: []string{"Skill", "Assistant", "Staff"},
			Rows:    chartRows(skills, assistant, staff),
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
```

## Rada yenye namba

```elixir
defmodule MyAppWeb.ChartRadarNumbers do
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
            indicator:
              Enum.zip_with(skills, assistant, fn skill, mark ->
                %{name: "#{skill}\n#{mark}", max: 100}
              end),
            radius: "66%",
            axisName: %{color: "var(--foreground)", lineHeight: 16}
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
            label="Marks for the assistant, June"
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
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ chartRadarNumbers() {
	{{
		skills, _ := chartRadarSkills(ctx)
		indicators := make([]map[string]any, len(skills))
		for i, s := range skills {
			indicators[i] = map[string]any{"name": s + "\n" + strconv.Itoa(chartRadarAssistant[i]), "max": 100}
		}
		radar := map[string]any{
			"indicator": indicators,
			"radius":    "66%",
			"axisName":  map[string]any{"color": "var(--foreground)", "lineHeight": 16},
		}
	}}
	@chartRadarSingle("Radar with numbers", "Marks for the assistant, June", radar, chartRadarAssistantDatum(ctx))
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

## Rada yenye michoro

```elixir
defmodule MyAppWeb.ChartRadarPatterns do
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

    assistant = [86, 78, 92, 60, 65]
    staff = [74, 88, 55, 93, 80]

    assigns =
      assign(assigns,
        headers: [
          "Skill",
          "Assistant",
          "Staff"
        ],
        rows: Enum.zip_with([skills, assistant, staff], & &1),
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{bottom: 0},
          radar: %{
            indicator: Enum.map(skills, &%{name: &1, max: 100}),
            radius: "58%",
            center: ["50%", "46%"]
          },
          # One series for each shape, so each has a fill of its own.
          series: [
            %{
              type: "radar",
              fill: "hatched",
              data: [
                %{
                  name: "Assistant",
                  value: assistant,
                  itemStyle: %{color: "var(--chart-1)"}
                }
              ]
            },
            %{
              type: "radar",
              fill: "dots",
              data: [
                %{
                  name: "Staff",
                  value: staff,
                  itemStyle: %{color: "var(--chart-2)"}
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
            class="h-72"
            dots="none"
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          The assistant is faster. Staff have the better tone.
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

templ chartRadarPatterns() {
	{{
		skills, indicators := chartRadarSkills(ctx)
		assistant := []int{86, 78, 92, 60, 65}
		staff := []int{74, 88, 55, 93, 80}
		desc := "Marks out of 100, June"
		opts := map[string]any{
			"tooltip": map[string]any{"trigger": "item"},
			"legend":  map[string]any{"bottom": 0},
			"radar": map[string]any{
				"indicator": indicators,
				"radius":    "58%",
				"center":    []string{"50%", "46%"},
			},
			"series": []map[string]any{
				{
					"type": "radar",
					"fill": "hatched",
					"data": []map[string]any{
						{
							"name":      "Assistant",
							"value":     assistant,
							"itemStyle": map[string]any{"color": "var(--chart-1)"},
						},
					},
				},
				{
					"type": "radar",
					"fill": "dots",
					"data": []map[string]any{
						{
							"name":      "Staff",
							"value":     staff,
							"itemStyle": map[string]any{"color": "var(--chart-2)"},
						},
					},
				},
			},
		}
	}}
	@chartCard(
		"Radar with patterns",
		desc,
		"The assistant is faster. Staff have the better tone.",
		ui.ChartProps{
			ID:      "example-chart",
			Class:   "h-72",
			Dots:    "none",
			Label:   desc,
			Headers: []string{"Skill", "Assistant", "Staff"},
			Rows:    chartRows(skills, assistant, staff),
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
```

## Rada isiyo na gridi

```elixir
defmodule MyAppWeb.ChartRadarPlain do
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
            splitLine: %{show: false},
            axisLine: %{show: false}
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

templ chartRadarPlain() {
	{{
		_, indicators := chartRadarSkills(ctx)
		radar := map[string]any{
			"indicator": indicators,
			"radius":    "78%",
			"splitLine": map[string]any{"show": false},
			"axisLine":  map[string]any{"show": false},
		}
	}}
	@chartRadarSingle("Radar without a grid", "Marks out of 100, June", radar, chartRadarAssistantDatum(ctx))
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

## Rada yenye kipimo

```elixir
defmodule MyAppWeb.ChartRadarScale do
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
            splitNumber: 4,
            indicator:
              Enum.with_index(skills, fn skill, i ->
                %{
                  name: skill,
                  max: 100,
                  axisLabel: %{show: i == 0, color: "var(--foreground)", fontSize: 10}
                }
              end),
            radius: "78%"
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

templ chartRadarScale() {
	{{
		skills, _ := chartRadarSkills(ctx)
		indicators := make([]map[string]any, len(skills))
		for i, s := range skills {
			indicators[i] = map[string]any{
				"name":      s,
				"max":       100,
				"axisLabel": map[string]any{"show": i == 0, "color": "var(--foreground)", "fontSize": 10},
			}
		}
		radar := map[string]any{
			"splitNumber": 4,
			"indicator":   indicators,
			"radius":      "78%",
		}
	}}
	@chartRadarSingle("Radar with a scale", "Marks out of 100, June", radar, chartRadarAssistantDatum(ctx))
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
