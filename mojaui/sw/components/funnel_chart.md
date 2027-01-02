# Funnel Chart

Faneli ya hatua zinazopungua kuelekea nyingine, inayochorwa kwenye seva, yenye jedwali lililofichwa kwa visoma-skrini.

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

## Usakinishaji

```bash
mix moja_ui.add funnel_chart
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.funnel_chart
  id="signups"
  label="Usajili"
  stages={[%{label: "Walitembelea", value: 800}, %{label: "Walimaliza", value: 260}]}
/>
```

Hatua zinachorwa kwa mpangilio uliotolewa.

Namba haikatwi kamwe: hatua zikiwa nyembamba mno kwa thamani na majina yake, kama kwenye simu, hivi hukaa kwenye orodha chini ya mchoro. `class` huweka urefu wa mchoro, kwa mfano `h-72`.

## Ufikikaji

Thamani zimeandikwa kama maandishi, kwa hiyo hazitegemei mchoro.

## Mifano

### Rangi za hatua na thamani za maandishi

Rangi za hatua na thamani zilizoandikwa kama maandishi.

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

### Namba kubwa

Hatua zikiwa nyembamba mno kwa namba zake, namba hukaa kwenye orodha chini ya mchoro.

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

### Kulia kwenda kushoto

Lebo zinaanzia kulia.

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

## Kuhusu

HTML tu, hakuna JavaScript. Kila hatua ni kipande kinachopungua kutoka sehemu yake ya hatua ya kwanza hadi ya hatua inayofuata, kinachochorwa kwa maumbo `layers` yaliyoingiliana, hafifu nje na imara ndani. Kila hatua inaonyesha thamani yake, sehemu yake ya hatua ya kwanza na jina lake.

```heex
<.funnel_chart
  id="collection-funnel"
  label="Kutoka bili zilizotolewa hadi kulipwa"
  stages={[
    %{label: "Zilizotolewa", value: 120},
    %{label: "Zilizofunguliwa", value: 96},
    %{label: "Zilizolipwa", value: 90, color: "chart-3"}
  ]}
/>
```

Hatua ni ramani yenye `:label` na `:value`, na hiari `:display_value` na `:color` (`"chart-1"` hadi `"chart-5"`). Faneli husomwa kama sehemu ya hatua ya kwanza, kwa hiyo hatua ya kwanza ya sifuri au orodha tupu haichori chochote: onyesha hali tupu badala yake.

Mchoro ni picha moja kwa kisoma-skrini (`label`, ambayo chaguo-msingi ni "Chati ya faneli"), na jedwali lililofichwa linaorodhesha kila hatua na thamani na sehemu yake, kwa hiyo hakuna kinachotegemea umbo.

### Nafasi nyembamba

Namba haikatwi kamwe. Seva hukokotoa upana ambao hatua zinahitaji kwa thamani na jina refu zaidi. Hatua zikiwa nyembamba mno, kwa mfano kwenye simu, maandishi hutoka kwenye mchoro na kukaa kwenye orodha chini yake. Orodha huongeza urefu, kwa hiyo `class` huweka urefu wa mchoro peke yake.

## Marejeo ya API

### `<.funnel_chart>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` |  |
| `stages` (Inahitajika) | `list` | `—` | Maps of `:label` and `:value`, and optionally `:display_value` and `:color`. |
| `layers` | `integer` | `3` | How many nested shapes make one stage. |
| `gap` | `integer` | `4` | Pixels between stages. |
| `label` | `string` | `nil` | The chart's name. Defaults to "Funnel chart". |
| `animate` | `boolean` | `false` | The funnel is drawn from its first stage when it first shows. |
| `class` | `any` | `nil` | Classes for the drawing, such as its height. |
| `rest` | `global` | `—` |  |

## Marejeo ya API (Go)

### `ui.FunnelChart`

`FunnelChart(p FunnelChartProps)`

FunnelChart renders a server-drawn SVG funnel with a hidden accessible table.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Stages` | `[]FunnelChartStage` |  |
| `Layers` | `int` | How many nested shapes make one stage. |
| `Gap` | `*int` | Pixels between stages. |
| `Label` | `string` | The chart's name. Defaults to "Funnel chart". |
| `Animate` | `bool` | The funnel is drawn from its first stage when it first shows. |
| `Class` | `string` | Classes for the drawing, such as its height. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.FunnelChartStage`

FunnelChartStage is one stage of a FunnelChart.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Label` | `string` |  |
| `Value` | `*float64` | Value is the stage figure. Nil shows a dash and draws zero height. |
| `DisplayValue` | `string` | DisplayValue overrides the formatted Value text. |
| `Color` | `string` | chart-1 (default), chart-2, chart-3, chart-4 or chart-5. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Hakuna chochote hapa kinachopata kitovu.
