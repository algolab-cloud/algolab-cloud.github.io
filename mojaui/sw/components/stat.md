# Stat

Takwimu yenye jina, badiliko, maelezo na grafu ndogo ndani ya mstari, wazi kwa kawaida na yenye fremu ukiomba.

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

## Usakinishaji

```bash
mix moja_ui.add stat
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.stat_band>
  <.stat label="Simu za leo" value="214" delta="+12" delta_dir="up" note="tangu jana" />
</.stat_band>
```

## Muundo

```text
stat_band
└── stat (:action)
sparkline
```

## Takwimu za kweli

Weka `delta_good` ili namba inayoshuka bado iweze kuwa habari njema. Ipe kila `sparkline/1` `label` inayosema inaonyesha nini.

## Mifano

### Mkanda wenye fremu

Takwimu zile zile ndani ya fremu moja.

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

### Grafu ndogo peke yake

Chati ndogo ya mstari isiyo na mihimili.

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

### Takwimu za moja kwa moja

Tarakimu zinazunguka hadi thamani mpya, na grafu inajichora.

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

### Mwendo chini ya kielekezi

Namba iliyo chini ya kielekezi inakua kidogo.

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

## Kuhusu

HTML tu, hakuna JavaScript. Takwimu ni wazi kwa kawaida: hakuna fremu wala kadi, ni jina, nambari na, ukitoa `spark`, grafu nyembamba kando yake. `stat_band` huweka takwimu kadhaa kwenye safu; `framed` huchora mpaka na mistari myembamba ya kutenganisha.

```heex
<.stat_band id="overview" cols={4}>
  <.stat label="Simu za leo" value="128" delta="12%" delta_dir="up"
    spark={[12, 18, 15, 22, 30, 28]} spark_label="Simu, siku sita zilizopita" />
  <.stat label="Zilizokosa" value="9" delta="3%" delta_dir="down" delta_good="down" />
  <.stat label="Laini zinazotumika" value="12" of="16" />
</.stat_band>
```

Nambari ni za upana sawa (tabular). `prefix` na `unit` huwekwa ndogo kabla na baada ya nambari (`TZS`, `%`); `of` ni kikomo ("12 kati ya 16").

Badiliko hupakwa rangi kulingana na kama ni habari njema: `delta_dir` husema nambari ilielekea wapi na `delta_good` ni upande gani ni mzuri. Rangi si ishara pekee: mshale huchorwa, na visoma-skrini husikia "Juu 12%" au `delta_label`.

`sparkline` pia ni ya umma. Ni mstari mwembamba (pamoja na eneo hafifu hiari) juu ya nambari, unaoishia kwenye nukta. Hupata rangi yake kutoka `currentColor`. Ni pambo isipokuwa ukitoa `label`, ambayo huifanya picha yenye jina hilo.

`hover="grow"` huacha namba ikue kidogo kielekezi kikiwa juu ya kipimo, au kibodi ikiwa kwenye kiungo chake. Kipimo chenyewe hakisogei.

## Marejeo ya API

### `<.stat_band>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `cols` | `2 \| 3 \| 4 \| 5 \| 6` | `4` | Columns from the md width up. |
| `framed` | `boolean` | `false` | Draw a border and thin dividers around the stats. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.stat>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `label` (Inahitajika) | `string` | `—` |  |
| `value` (Inahitajika) | `any` | `—` | A display string or a number (thousands are grouped). `nil` shows a dash. |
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
| `animate` | `boolean` | `false` | tarakimu zinazunguka thamani inapobadilika, na grafu inajichora. Inahitaji `id`. |
| `hover` | `"none" \| "grow"` | `"none"` | `none` au `grow`: namba inakua kidogo chini ya kielekezi. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `action` |  | A small link under the figure. |

### `<.sparkline>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `points` (Inahitajika) | `list` | `—` | Numbers, with `nil` for a missing one. |
| `width` | `integer` | `120` |  |
| `height` | `integer` | `32` |  |
| `area` | `boolean` | `true` | Fill faintly under the line. |
| `label` | `string` | `nil` | Gives the graph a name. Without it the graph is decorative. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## Marejeo ya API (Go)

### `ui.StatBand`

`StatBand(p StatBandProps)`

StatBand is the dl container for one or more Stat items.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Cols` | `int` | Columns from the md width up. |
| `Framed` | `bool` | Draw a border and thin dividers around the stats. |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.Stat`

`Stat(p StatProps)`

Stat renders one figure inside a StatBand.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Label` | `string` |  |
| `Value` | `any` | Value is a string, an integer (grouped with commas), or nil (em dash). |
| `Prefix` | `string` | Set small before the number, such as a currency. |
| `Unit` | `string` |  |
| `Of` | `string` | A limit, set small after the number ("of 16"). |
| `OfLabel` | `string` | The word before the limit. Defaults to "of". |
| `Note` | `string` | One quiet line that puts the number in context. |
| `Delta` | `string` |  |
| `DeltaDir` | `string` | flat (default), up or down. |
| `DeltaGood` | `string` | Which direction is good news, so the change gets the right colour. |
| `DeltaLabel` | `string` |  |
| `Spark` | `[]any` | Numbers for a small graph beside the figure. |
| `SparkLabel` | `string` | Names the graph for screen readers. |
| `Tone` | `string` | `accent` colours the one figure that matters, `alert` marks a problem. |
| `Animate` | `bool` | tarakimu zinazunguka thamani inapobadilika, na grafu inajichora. Inahitaji `id`. |
| `Hover` | `string` | none (default) or grow. |
| `Action` | `templ.Component` | A small link under the figure. |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.Sparkline`

`Sparkline(p SparklineProps)`

Sparkline draws a thin inline line chart scaled to its own range.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Points` | `[]any` | Points are numbers, with nil for missing values. |
| `Width` | `int` | Width in pixels; defaults to 120. |
| `Height` | `int` | Height in pixels; defaults to 32. |
| `HideArea` | `bool` | HideArea omits the faint fill under the line. |
| `Label` | `string` | Gives the graph a name. Without it the graph is decorative. |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Hakuna chochote hapa kinachopata kitovu.
