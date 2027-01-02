# Stat

A figure with a label, a change, a note and a small inline graph, open by default and framed on request.

```elixir
defmodule MyAppWeb.StatOpen do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Stat

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <.stat_band id={"#{@id}-band"} cols={4}>
        <.stat
          id={"#{@id}-calls"}
          label="Calls today"
          value="128"
          delta="12%"
          delta_dir="up"
          spark={[12, 18, 15, 22, 30, 28, 34]}
          spark_label="Calls, last seven days"
          note="Answered by the line"
        />
        <.stat
          id={"#{@id}-missed"}
          label="Missed"
          value="9"
          delta="3%"
          delta_dir="down"
          delta_good="down"
          spark={[14, 12, 13, 10, 11, 9, 9]}
          spark_label="Missed calls, last seven days"
        />
        <.stat
          id={"#{@id}-answer"}
          label="Answer rate"
          value="94.2"
          unit="%"
          tone="accent"
          spark={[88, 90, 91, 90, 93, 94, 94]}
        />
        <.stat
          id={"#{@id}-busy"}
          label="Lines busy"
          value="12"
          of="16"
          delta="1"
          delta_dir="flat"
        />
      </.stat_band>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ statOpen() {
	<div id="example" class="w-full p-6">
		@ui.StatBand(ui.StatBandProps{ID: "example-band", Cols: 4}) {
			@ui.Stat(ui.StatProps{
				ID:         "example-calls",
				Label:      "Calls today",
				Value:      "128",
				Delta:      "12%",
				DeltaDir:   "up",
				Spark:      []any{12, 18, 15, 22, 30, 28, 34},
				SparkLabel: "Calls, last seven days",
				Note:       "Answered by the line",
			})
			@ui.Stat(ui.StatProps{
				ID:         "example-missed",
				Label:      "Missed",
				Value:      "9",
				Delta:      "3%",
				DeltaDir:   "down",
				DeltaGood:  "down",
				Spark:      []any{14, 12, 13, 10, 11, 9, 9},
				SparkLabel: "Missed calls, last seven days",
			})
			@ui.Stat(ui.StatProps{
				ID:    "example-answer",
				Label: "Answer rate",
				Value: "94.2",
				Unit:  "%",
				Tone:  "accent",
				Spark: []any{88, 90, 91, 90, 93, 94, 94},
			})
			@ui.Stat(ui.StatProps{
				ID:       "example-busy",
				Label:    "Lines busy",
				Value:    "12",
				Of:       "16",
				Delta:    "1",
				DeltaDir: "flat",
			})
		}
	</div>
}
```

## Installation

```bash
mix moja_ui.add stat
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.stat_band>
  <.stat label="Calls today" value="214" delta="+12" delta_dir="up" note="since yesterday" />
</.stat_band>
```

## Composition

```text
stat_band
└── stat (:action)
sparkline
```

## Honest figures

Set `delta_good` so that a falling number can still be good news. Give every `sparkline/1` a `label` that says what it shows.

## Examples

### Framed band

The same figures inside one frame.

```elixir
defmodule MyAppWeb.StatFramed do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Stat

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <.stat_band id={"#{@id}-band"} cols={3} framed>
        <.stat
          label="Revenue"
          prefix="TZS"
          value="4,210,000"
          delta="8%"
          delta_dir="up"
        />
        <.stat
          label="Refunds"
          prefix="TZS"
          value="120,000"
          delta="2%"
          delta_dir="up"
          delta_good="down"
          tone="alert"
        />
        <.stat
          label="Average call"
          value="3.4"
          unit="min"
        />
      </.stat_band>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ statFramed() {
	<div id="example" class="w-full p-6">
		@ui.StatBand(ui.StatBandProps{ID: "example-band", Cols: 3, Framed: true}) {
			@ui.Stat(ui.StatProps{
				Label:    "Revenue",
				Prefix:   "TZS",
				Value:    "4,210,000",
				Delta:    "8%",
				DeltaDir: "up",
			})
			@ui.Stat(ui.StatProps{
				Label:     "Refunds",
				Prefix:    "TZS",
				Value:     "120,000",
				Delta:     "2%",
				DeltaDir:  "up",
				DeltaGood: "down",
				Tone:      "alert",
			})
			@ui.Stat(ui.StatProps{
				Label: "Average call",
				Value: "3.4",
				Unit:  "min",
			})
		}
	</div>
}
```

### Sparkline on its own

A small line chart without axes.

```elixir
defmodule MyAppWeb.StatSparkline do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Stat

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full flex-col gap-4 p-6">
      <div class="flex items-center gap-4 text-sm">
        <span class="w-32 text-muted-foreground">With area</span>
        <.sparkline
          id={"#{@id}-area"}
          points={[3, 5, 4, 8, 6, 9, 12]}
          width={160}
          label="Rising, from 3 to 12"
          class="text-chart-1"
        />
      </div>
      <div class="flex items-center gap-4 text-sm">
        <span class="w-32 text-muted-foreground">Line only</span>
        <.sparkline
          id={"#{@id}-line"}
          points={[9, 7, 8, 4, 5, 2]}
          width={160}
          area={false}
          label="Falling, from 9 to 2"
          class="text-destructive"
        />
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ statSparkline() {
	<div id="example" class="flex w-full flex-col gap-4 p-6">
		<div class="flex items-center gap-4 text-sm">
			<span class="w-32 text-muted-foreground">With area</span>
			@ui.Sparkline(ui.SparklineProps{
				Points: []any{3, 5, 4, 8, 6, 9, 12},
				Width:  160,
				Label:  "Rising, from 3 to 12",
				Class:  "text-chart-1",
				Attrs:  templ.Attributes{"id": "example-area"},
			})
		</div>
		<div class="flex items-center gap-4 text-sm">
			<span class="w-32 text-muted-foreground">Line only</span>
			@ui.Sparkline(ui.SparklineProps{
				Points:   []any{9, 7, 8, 4, 5, 2},
				Width:    160,
				HideArea: true,
				Label:    "Falling, from 9 to 2",
				Class:    "text-destructive",
				Attrs:    templ.Attributes{"id": "example-line"},
			})
		</div>
	</div>
}
```

### Live figures

The digits roll to the new value, and the graph draws itself.

```elixir
defmodule MyAppWeb.StatLive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Stat

  @impl true
  def update(assigns, socket),
    do: {:ok, socket |> assign(assigns) |> assign_new(:calls, fn -> 128 end)}

  @impl true
  def handle_event("call", _params, socket),
    do: {:noreply, update(socket, :calls, &(&1 + 17))}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xl gap-4 p-6">
      <.stat_band id={"#{@id}-band"} cols={2}>
        <.stat
          id={"#{@id}-calls"}
          animate
          label="Calls today"
          value={@calls}
          delta="12%"
          delta_dir="up"
          spark={[12, 18, 15, 22, 30, 28, 34]}
        />
        <.stat
          id={"#{@id}-revenue"}
          animate
          label="Revenue"
          prefix="TZS"
          value={@calls * 2350}
          spark={[30, 28, 34, 31, 40, 44, 52]}
        />
      </.stat_band>
      <.button
        variant="outline"
        size="sm"
        class="justify-self-start"
        phx-click="call"
        phx-target={@myself}
      >
        Add calls
      </.button>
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

func openStatLive() Example { return &statLive{calls: 128} }

type statLive struct{ calls int }

func (s *statLive) handle(e *Event) {
	if e.Name == "call" {
		s.calls += 17
	}
}

func (s *statLive) view() templ.Component { return statLiveView(s.calls) }

templ statLiveView(calls int) {
	<div id="example" class="grid w-full max-w-xl gap-4 p-6">
		@ui.StatBand(ui.StatBandProps{ID: "example-band", Cols: 2}) {
			@ui.Stat(ui.StatProps{
				ID:       "example-calls",
				Animate:  true,
				Label:    "Calls today",
				Value:    calls,
				Delta:    "12%",
				DeltaDir: "up",
				Spark:    []any{12, 18, 15, 22, 30, 28, 34},
			})
			@ui.Stat(ui.StatProps{
				ID:      "example-revenue",
				Animate: true,
				Label:   "Revenue",
				Prefix:  "TZS",
				Value:   calls * 2350,
				Spark:   []any{30, 28, 34, 31, 40, 44, 52},
			})
		}
		@ui.Button(ui.ButtonProps{
			Variant: "outline",
			Size:    "sm",
			Class:   "justify-self-start",
			Attrs:   moja.OnClick(moja.Post("call")),
		}) {
			Add calls
		}
	</div>
}
```

### Movement under the pointer

The figure under the pointer grows a little.

```elixir
defmodule MyAppWeb.StatHover do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Stat

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.stat_band id={"#{@id}-band"} cols={3} framed>
        <.stat label="Calls today" value="128" hover="grow" />
        <.stat label="Missed" value="9" hover="grow" />
        <.stat
          label="Answer rate"
          value="94.2"
          unit="%"
          tone="accent"
          hover="grow"
        />
      </.stat_band>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ statHover() {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.StatBand(ui.StatBandProps{ID: "example-band", Cols: 3, Framed: true}) {
			@ui.Stat(ui.StatProps{Label: "Calls today", Value: "128", Hover: "grow"})
			@ui.Stat(ui.StatProps{Label: "Missed", Value: "9", Hover: "grow"})
			@ui.Stat(ui.StatProps{Label: "Answer rate", Value: "94.2", Unit: "%", Tone: "accent", Hover: "grow"})
		}
	</div>
}
```

## About

Markup only, no JavaScript. A stat is open by default: no frame, no card, just
the label, the number and, if you pass `spark`, a thin graph beside it.
`stat_band` lays several stats in a row; `framed` draws a border and thin
dividers around them when a screen wants the boxed look.

    <.stat_band id="overview" cols={4}>
      <.stat label="Calls today" value="128" delta="12%" delta_dir="up"
        spark={[12, 18, 15, 22, 30, 28]} spark_label="Calls, last six days" />
      <.stat label="Missed" value="9" delta="3%" delta_dir="down" delta_good="down" />
      <.stat label="Lines busy" value="12" of="16" />
    </.stat_band>

The figure is set in tabular numbers. `prefix` and `unit` are set small
before and after the number (`TZS` and `%`); `of` is a limit ("12 of 16").

The change is coloured by whether it is good news: `delta_dir` says where the
number went and `delta_good` which way is good (a falling missed-call count is
good). Colour is never the only signal: an arrow icon is drawn, and screen
readers hear "Up 12%" or `delta_label`.

`sparkline` is also public. It is a thin line (optionally with a faint area)
over the numbers, scaled to its own range, ending in a dot. It takes its
colour from `currentColor`. It is decorative unless you give it a `label`,
which makes it an image with that name. A `nil` point is missing: the line
breaks there, it does not fall to zero.

With `animate` and an `id` the digits roll to a new value and the graph is drawn
from its start when it first shows.

`hover="grow"` lets the figure grow a little while the pointer is on the stat, or the
keyboard focus is on its link. The stat itself stays.

A stat is a `dt` and `dd` pair, so always put it in a `stat_band`, which is
the `dl`.

## API Reference

### `<.stat_band>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `cols` | `2 \| 3 \| 4 \| 5 \| 6` | `4` | Columns from the md width up. |
| `framed` | `boolean` | `false` | Draw a border and thin dividers around the stats. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.stat>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `label` (Required) | `string` | `—` |  |
| `value` (Required) | `any` | `—` | A display string or a number (thousands are grouped). `nil` shows a dash. |
| `prefix` | `string` | `nil` | Set small before the number, such as a currency. |
| `unit` | `string` | `nil` | Set small after the number, such as `%` or `ms`. |
| `of` | `string` | `nil` | A limit, set small after the number ("of 16"). |
| `of_label` | `string` | `nil` | The word before the limit. Defaults to "of". |
| `note` | `string` | `nil` | One quiet line that puts the number in context. |
| `delta` | `string` | `nil` | A change such as `12%`. The arrow is drawn for you. |
| `delta_dir` | `"up" \| "down" \| "flat"` | `"flat"` |  |
| `delta_good` | `"up" \| "down"` | `"up"` | Which direction is good news, so the change gets the right colour. |
| `delta_label` | `string` | `nil` | The change in words for screen readers. Defaults to "Up 12%" or "Down 12%". |
| `spark` | `list` | `nil` | Numbers for a small graph beside the figure. |
| `spark_label` | `string` | `nil` | Names the graph for screen readers. |
| `tone` | `"default" \| "accent" \| "alert" \| "muted"` | `"default"` | `accent` colours the one figure that matters, `alert` marks a problem. |
| `animate` | `boolean` | `false` | The digits roll when the value changes, and the graph is drawn when it first shows. Needs an `id`. |
| `hover` | `"none" \| "grow"` | `"none"` | `grow`: the figure grows a little under the pointer. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `action` |  | A small link under the figure. |

### `<.sparkline>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `points` (Required) | `list` | `—` | Numbers, with `nil` for a missing one. |
| `width` | `integer` | `120` |  |
| `height` | `integer` | `32` |  |
| `area` | `boolean` | `true` | Fill faintly under the line. |
| `label` | `string` | `nil` | Gives the graph a name. Without it the graph is decorative. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## API Reference (Go)

### `ui.StatBand`

`StatBand(p StatBandProps)`

StatBand is the dl container for one or more Stat items.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Cols` | `int` | Cols is the column count from the md width up: 2, 3, 4 (default), 5 or 6. |
| `Framed` | `bool` | Framed draws a border and thin dividers around the stats. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.Stat`

`Stat(p StatProps)`

Stat renders one figure inside a StatBand.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Label` | `string` |  |
| `Value` | `any` | Value is a string, an integer (grouped with commas), or nil (em dash). |
| `Prefix` | `string` | Set small before the number, such as a currency. |
| `Unit` | `string` |  |
| `Of` | `string` | A limit, set small after the number ("of 16"). |
| `OfLabel` | `string` | OfLabel is the word before Of. Defaults to the translated "of". |
| `Note` | `string` | One quiet line that puts the number in context. |
| `Delta` | `string` |  |
| `DeltaDir` | `string` | flat (default), up or down. |
| `DeltaGood` | `string` | up (default) or down. |
| `DeltaLabel` | `string` |  |
| `Spark` | `[]any` | Spark is a slice of numbers (with nil for gaps) for the inline graph. |
| `SparkLabel` | `string` | Names the graph for screen readers. |
| `Tone` | `string` | default, accent, alert or muted. |
| `Animate` | `bool` | Animate rolls digits on change and reveals the graph on mount. Needs ID. |
| `Hover` | `string` | none (default) or grow. |
| `Action` | `templ.Component` | A small link under the figure. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.Sparkline`

`Sparkline(p SparklineProps)`

Sparkline draws a thin inline line chart scaled to its own range.

| Field | Type | Description |
| --- | --- | --- |
| `Points` | `[]any` | Points are numbers, with nil for missing values. |
| `Width` | `int` | Width in pixels; defaults to 120. |
| `Height` | `int` | Height in pixels; defaults to 32. |
| `HideArea` | `bool` | HideArea omits the faint fill under the line. |
| `Label` | `string` | Label names the graph as role="img". Without it, it is decorative. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: none

No keys of its own. Nothing here is focusable.
