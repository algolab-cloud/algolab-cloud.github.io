# Funnel Chart

A funnel of stages that taper into each other, drawn on the server, with a hidden table for screen readers.

```elixir
defmodule MyAppWeb.FunnelChartBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FunnelChart

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <.funnel_chart
        id={"#{@id}-chart"}
        label="Bills from issued to paid"
        stages={[
          %{label: "Issued", value: 1200},
          %{label: "Opened", value: 960},
          %{label: "Promised", value: 610},
          %{label: "Paid in full", value: 540}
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

templ funnelChartBasic() {
	<div id="example" class="w-full p-6">
		@ui.FunnelChart(ui.FunnelChartProps{
			ID:    "example-chart",
			Label: "Bills from issued to paid",
			Stages: []ui.FunnelChartStage{
				{Label: "Issued", Value: new(1200.0)},
				{Label: "Opened", Value: new(960.0)},
				{Label: "Promised", Value: new(610.0)},
				{Label: "Paid in full", Value: new(540.0)},
			},
		})
	</div>
}
```

## Installation

```bash
mix moja_ui.add funnel_chart
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.funnel_chart
  id="signups"
  label="Sign ups"
  stages={[%{label: "Visited", value: 800}, %{label: "Finished", value: 260}]}
/>
```

Stages are drawn in the order given.

A number is never cut: where the stages are too narrow for their values and names, as on a phone, these stand in a list under the drawing. `class` sets the height of the drawing, `h-72` for example.

## Accessibility

Values are written as text, so the figures do not depend on the drawing.

## Examples

### Stage colours and text values

Stage colours and values written as text.

```elixir
defmodule MyAppWeb.FunnelChartColors do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FunnelChart

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <.funnel_chart
        id={"#{@id}-chart"}
        class="h-40"
        label="Calls by outcome"
        stages={[
          %{label: "Calls", value: 800, display_value: "800"},
          %{label: "Answered", value: 720, color: "chart-2"},
          %{label: "Resolved", value: 500, color: "chart-3"}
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

templ funnelChartColors() {
	<div id="example" class="w-full p-6">
		@ui.FunnelChart(ui.FunnelChartProps{
			ID:    "example-chart",
			Class: "h-40",
			Label: "Calls by outcome",
			Stages: []ui.FunnelChartStage{
				{Label: "Calls", Value: new(800.0), DisplayValue: "800"},
				{Label: "Answered", Value: new(720.0), Color: "chart-2"},
				{Label: "Resolved", Value: new(500.0), Color: "chart-3"},
			},
		})
	</div>
}
```

### Large numbers

Where the stages are too narrow for their numbers, the numbers stand in a list under the drawing.

```elixir
defmodule MyAppWeb.FunnelChartLargeNumbers do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FunnelChart

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full items-start gap-8 p-6 md:grid-cols-[2fr_1fr]">
      <.funnel_chart
        :for={part <- ["wide", "narrow"]}
        id={"#{@id}-#{part}"}
        label="Money from billed to received"
        stages={[
          %{label: "Billed", value: 1_248_500_000, color: "chart-1"},
          %{label: "Due by now", value: 934_200_000, color: "chart-2"},
          %{label: "Promised", value: 611_750_000, color: "chart-3"},
          %{label: "Received", value: 548_900_000, color: "chart-4"}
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

templ funnelChartLargeNumbers() {
	<div id="example" class="grid w-full items-start gap-8 p-6 md:grid-cols-[2fr_1fr]">
		for _, part := range []string{"wide", "narrow"} {
			@ui.FunnelChart(ui.FunnelChartProps{
				ID:    "example-" + part,
				Label: "Money from billed to received",
				Stages: []ui.FunnelChartStage{
					{Label: "Billed", Value: new(1248500000.0), Color: "chart-1"},
					{Label: "Due by now", Value: new(934200000.0), Color: "chart-2"},
					{Label: "Promised", Value: new(611750000.0), Color: "chart-3"},
					{Label: "Received", Value: new(548900000.0), Color: "chart-4"},
				},
			})
		}
	</div>
}
```

### Right to left

The labels start on the right.

```elixir
defmodule MyAppWeb.FunnelChartRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FunnelChart

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-xl p-6">
      <.funnel_chart
        id="funnel-rtl"
        label="Sign ups"
        stages={[
          %{label: "Visited", value: 800},
          %{label: "Started", value: 420},
          %{label: "Finished", value: 260}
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

templ funnelChartRTL() {
	<div id="example" dir="rtl" class="w-full max-w-xl p-6">
		@ui.FunnelChart(ui.FunnelChartProps{
			ID:    "funnel-rtl",
			Label: "Sign ups",
			Stages: []ui.FunnelChartStage{
				{Label: "Visited", Value: new(800.0)},
				{Label: "Started", Value: new(420.0)},
				{Label: "Finished", Value: new(260.0)},
			},
		})
	</div>
}
```

## About

Markup only, no JavaScript. Each stage is a segment that tapers from its own
share of the first stage to the next stage's, drawn as `layers` nested shapes,
faint and wide outside, solid inside. Segments sit side by side with a thin
divider between them, and every stage shows its value, its share of the first
stage and its name.

    <.funnel_chart
      id="collection-funnel"
      label="From bills issued to paid"
      stages={[
        %{label: "Issued", value: 120},
        %{label: "Opened", value: 96},
        %{label: "Paid", value: 90, color: "chart-3"}
      ]}
    />

A stage is a map with `:label` and `:value`, and optionally `:display_value`
(the value as text) and `:color` (`"chart-1"` to `"chart-5"`). The funnel
is read as a share of its first stage, so a first stage of zero or an empty
list draws nothing: show an empty state instead. A later stage that is `nil`
shows a dash. A stage larger than the first keeps its true share and is drawn
at full height.

### Narrow boxes

A number is never cut. The server works out how wide the stages must be for
their longest value and name, and a container query compares that with the box:
where the stages are too narrow, on a phone for example, the texts leave the
drawing and stand in a list under it. The list adds to the height, so `class`
sets the height of the drawing alone.

### Screen readers

The drawing is a single image to a screen reader (`label`, which falls back
to "Funnel chart"), and a visually hidden table lists each stage with its
value and share, so nothing depends on the shape. The shapes are stretched to
the box with `preserveAspectRatio="none"`; give it a height with `class`.

## API Reference

### `<.funnel_chart>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` |  |
| `stages` (Required) | `list` | `—` | Maps of `:label` and `:value`, and optionally `:display_value` and `:color`. |
| `layers` | `integer` | `3` | How many nested shapes make one stage. |
| `gap` | `integer` | `4` | Pixels between stages. |
| `label` | `string` | `nil` | The chart's name. Defaults to "Funnel chart". |
| `animate` | `boolean` | `false` | The funnel is drawn from its first stage when it first shows. |
| `class` | `any` | `nil` | Classes for the drawing, such as its height. |
| `rest` | `global` | `—` |  |

## API Reference (Go)

### `ui.FunnelChart`

`FunnelChart(p FunnelChartProps)`

FunnelChart renders a server-drawn SVG funnel with a hidden accessible table.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Stages` | `[]FunnelChartStage` |  |
| `Layers` | `int` | Layers is the number of nested shapes per stage (default 3). |
| `Gap` | `*int` | Gap is pixels between stages (default 4 when nil). |
| `Label` | `string` | Label is the chart's accessible name. Defaults to the translated "Funnel chart". |
| `Animate` | `bool` | Animate reveals the funnel from its first stage when first shown. |
| `Class` | `string` | Class is applied to the drawing container (for example its height). |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.FunnelChartStage`

FunnelChartStage is one stage of a FunnelChart.

| Field | Type | Description |
| --- | --- | --- |
| `Label` | `string` |  |
| `Value` | `*float64` | Value is the stage figure. Nil shows a dash and draws zero height. |
| `DisplayValue` | `string` | DisplayValue overrides the formatted Value text. |
| `Color` | `string` | chart-1 (default), chart-2, chart-3, chart-4 or chart-5. |

## Keyboard

Pattern: none

No keys of its own. Nothing here is focusable.
