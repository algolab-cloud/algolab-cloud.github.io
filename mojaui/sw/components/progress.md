# Progress

Upau unaoonyesha kazi imefika wapi, au kwamba inaendelea pale ambapo urefu wake haujulikani.

```elixir
defmodule MyAppWeb.ProgressWithLabel do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Progress

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-2 p-6">
      <div class="flex items-center justify-between text-sm">
        <span class="font-medium" aria-hidden="true">Uploading photos</span>
        <span class="text-muted-foreground" aria-hidden="true">64%</span>
      </div>
      <.progress id={"#{@id}-bar"} value={64} label="Uploading photos" />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ progressWithLabel() {
	<div id="example" class="flex w-full max-w-md flex-col gap-2 p-6">
		<div class="flex items-center justify-between text-sm">
			<span class="font-medium" aria-hidden="true">Uploading photos</span>
			<span class="text-muted-foreground" aria-hidden="true">64%</span>
		</div>
		@ui.Progress(ui.ProgressProps{
			Value: new(64.0),
			Label: "Uploading photos",
			Attrs: templ.Attributes{"id": "example-bar"},
		})
	</div>
}
```

## Usakinishaji

```bash
mix moja_ui.add progress
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.progress value={60} label="Inapakia picha" />
```

Usiweke `value` usipojua kazi imefika wapi.

## Ufikivu

`label` inaupa upau jina. Asilimia iliyoandikwa kando ni kwa macho; ifiche kwa visoma skrini isisomwe mara mbili.

## Mifano

### Thamani

Upau katika hatua kadhaa.

```elixir
defmodule MyAppWeb.ProgressValues do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Progress

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-6 p-6">
      <.progress id={"#{@id}-empty"} value={0} label="Not started" />
      <.progress id={"#{@id}-third"} value={33} label="A third done" />
      <.progress id={"#{@id}-most"} value={72} label="Nearly there" />
      <.progress id={"#{@id}-full"} value={100} label="Finished" />
      <.progress
        id={"#{@id}-max"}
        value={3}
        max={12}
        label="Three of twelve steps"
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ progressValues() {
	<div id="example" class="flex w-full max-w-md flex-col gap-6 p-6">
		@ui.Progress(ui.ProgressProps{Value: new(0.0), Label: "Not started", Attrs: templ.Attributes{"id": "example-empty"}})
		@ui.Progress(ui.ProgressProps{Value: new(33.0), Label: "A third done", Attrs: templ.Attributes{"id": "example-third"}})
		@ui.Progress(ui.ProgressProps{Value: new(72.0), Label: "Nearly there", Attrs: templ.Attributes{"id": "example-most"}})
		@ui.Progress(ui.ProgressProps{Value: new(100.0), Label: "Finished", Attrs: templ.Attributes{"id": "example-full"}})
		@ui.Progress(ui.ProgressProps{Value: new(3.0), Max: 12, Label: "Three of twelve steps", Attrs: templ.Attributes{"id": "example-max"}})
	</div>
}
```

### Inayoendeshwa na seva

Vitufe vinabadilisha thamani kwenye seva na upau unafuata.

```elixir
defmodule MyAppWeb.ProgressControlled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Progress

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:value, fn -> 40 end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-4">
      <.progress id={"#{@id}-bar"} value={@value} label="Packing the order" />
      <div class="flex items-center justify-between gap-2">
        <.button variant="outline" size="sm" phx-click="step" phx-value-by="-20" phx-target={@myself}>Back</.button>
        <span class="text-sm tabular-nums text-muted-foreground" role="status">{@value}%</span>
        <.button size="sm" phx-click="step" phx-value-by="20" phx-target={@myself}>Next</.button>
      </div>
    </div>
    """
  end

  @impl true
  def handle_event("step", %{"by" => by}, socket) do
    value = (socket.assigns.value + String.to_integer(by)) |> max(0) |> min(100)
    {:noreply, assign(socket, :value, value)}
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openProgressControlled() Example { return &progressControlled{value: 40} }

type progressControlled struct {
	value int
}

func (p *progressControlled) handle(e *Event) {
	if e.Name == "step" {
		v := p.value + e.int("by")
		if v < 0 {
			v = 0
		}
		if v > 100 {
			v = 100
		}
		p.value = v
	}
}

templ (p *progressControlled) view() {
	<div id="example" class="grid w-full max-w-sm gap-4">
		@ui.Progress(ui.ProgressProps{
			Value: new(float64(p.value)),
			Label: "Packing the order",
			Attrs: templ.Attributes{"id": "example-bar"},
		})
		<div class="flex items-center justify-between gap-2">
			@ui.Button(ui.ButtonProps{
				Variant: "outline",
				Size:    "sm",
				Attrs:   templ.Attributes{"phx-click": "step", "phx-value-by": "-20"},
			}) {
				Back
			}
			<span class="text-sm tabular-nums text-muted-foreground" role="status">{ strconv.Itoa(p.value) }%</span>
			@ui.Button(ui.ButtonProps{
				Size:  "sm",
				Attrs: templ.Attributes{"phx-click": "step", "phx-value-by": "20"},
			}) {
				Next
			}
		</div>
	</div>
}
```

### Hali ya kati

Bila thamani upau unasogea kuonyesha kazi inaendelea.

```elixir
defmodule MyAppWeb.ProgressIndeterminate do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Progress

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md p-6">
      <.progress id={"#{@id}-bar"} value={nil} label="Preparing your report" />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ progressIndeterminate() {
	<div id="example" class="w-full max-w-md p-6">
		@ui.Progress(ui.ProgressProps{
			Label: "Preparing your report",
			Attrs: templ.Attributes{"id": "example-bar"},
		})
	</div>
}
```

### Ukubwa na rangi

Vimo vitatu, rangi nne, na upau unaojaa unapoonekana mara ya kwanza.

```elixir
defmodule MyAppWeb.ProgressTones do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Progress

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-5">
      <.progress
        value={82}
        size="sm"
        animate
        label="Storage used"
        tone="neutral"
      />
      <.progress value={64} animate label="Uploading photos" />
      <.progress value={100} animate tone="success" label="Finished" />
      <.progress
        value={38}
        size="lg"
        animate
        tone="destructive"
        label="Upload stopped"
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ progressTones() {
	<div id="example" class="grid w-full max-w-sm gap-5">
		@ui.Progress(ui.ProgressProps{
			Value:   new(82.0),
			Size:    "sm",
			Animate: true,
			Label:   "Storage used",
			Tone:    "neutral",
		})
		@ui.Progress(ui.ProgressProps{
			Value:   new(64.0),
			Animate: true,
			Label:   "Uploading photos",
		})
		@ui.Progress(ui.ProgressProps{
			Value:   new(100.0),
			Animate: true,
			Tone:    "success",
			Label:   "Finished",
		})
		@ui.Progress(ui.ProgressProps{
			Value:   new(38.0),
			Size:    "lg",
			Animate: true,
			Tone:    "destructive",
			Label:   "Upload stopped",
		})
	</div>
}
```

### Kulia kwenda kushoto

Upau unajaa kutoka kulia.

```elixir
defmodule MyAppWeb.ProgressRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Progress

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="grid w-full max-w-sm gap-2">
      <p class="text-sm">{"جارٍ الرفع"}</p>
      <.progress id={"#{@id}-bar"} value={66} label="جارٍ الرفع" />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ progressRTL() {
	<div id="example" dir="rtl" lang="ar" class="grid w-full max-w-sm gap-2">
		<p class="text-sm">جارٍ الرفع</p>
		@ui.Progress(ui.ProgressProps{
			Value: new(66.0),
			Label: "جارٍ الرفع",
			Attrs: templ.Attributes{"id": "example-bar"},
		})
	</div>
}
```

## Kuhusu

Maandishi ya HTML tu, hakuna JavaScript. Ni `role="progressbar"` yenye `aria-valuemin`, `aria-valuemax` na `aria-valuenow`, kwenye njia (`h-2 rounded-full bg-primary/20`) na kiashiria (`bg-primary`) vya shadcn/ui new-york v4.

```heex
<.progress value={@percent} label="Inapakia picha" />
<.progress value={30} max={50} label="Hatua zilizokamilika" />
<.progress value={nil} label="Inaandaa ripoti" />
```

`label` inahitajika, kwa sababu upau hauna maandishi yake: inakuwa `aria-label`. Kuchora bila hiyo kunatoa `ArgumentError`. Maneno yale yale yakionekana karibu na upau, yarudie kwenye `label`.

`value` ni nambari kutoka `0` hadi `max` (thamani kubwa zaidi inaonyesha upau mzima, ndogo zaidi inaonyesha upau mtupu, na `aria-valuenow` inabanwa vivyo hivyo). Ukiweka `value={nil}` kazi imeanza lakini urefu wake haujulikani: upau ni *usiojulikana muda*, `aria-valuenow` inaachwa, kama ARIA inavyotaka, na kiashiria kinasafiri kwenye njia. Mwendo unasimama chini ya `prefers-reduced-motion`, na kiashiria kinabaki kama kipande tuli.

Kiashiria kina upana wa thamani, kuanzia ukingo wa mwanzo, kwa hiyo kinajaa kutoka kulia katika `dir="rtl"`. shadcn husogeza kiashiria cha upana kamili kwa `translateX`; upana unaleta mwonekano ule ule bila kanuni ya `rtl:`.

## Marejeo ya API

### `<.progress>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `value` | `any` | `0` | nambari kutoka 0 hadi `max`, au `nil` kwa upau usiojulikana muda. |
| `max` | `any` | `100` | thamani ambayo upau unakuwa mzima. Juu ya 0. |
| `label` | `string` | `nil` | jina la upau kwa teknolojia saidizi (`aria-label`). Inahitajika: upau hauna maandishi yake. |
| `size` | `"sm" \| "default" \| "lg"` | `"default"` | kimo: `sm`, `default` au `lg`. |
| `tone` | `"primary" \| "neutral" \| "success" \| "destructive"` | `"primary"` | rangi: `primary`, `neutral`, `success` au `destructive`. |
| `animate` | `boolean` | `false` | upau unajaa kutoka mwanzo unapoonekana mara ya kwanza. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye njia: `id`, `aria-describedby`, `aria-valuetext`. |

## Marejeo ya API (Go)

### `ui.Progress`

`Progress(p ProgressProps)`

Progress renders a progress bar (role="progressbar").

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Value` | `*float64` | Value is between 0 and Max, or nil for an indeterminate bar. |
| `Max` | `float64` | thamani ambayo upau unakuwa mzima. Juu ya 0. |
| `Label` | `string` | jina la upau kwa teknolojia saidizi (`aria-label`). Inahitajika: upau hauna maandishi yake. |
| `Size` | `string` | kimo: `sm`, `default` au `lg`. |
| `Tone` | `string` | rangi: `primary`, `neutral`, `success` au `destructive`. |
| `Animate` | `bool` | upau unajaa kutoka mwanzo unapoonekana mara ya kwanza. |
| `Class` | `string` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Haipati kitovu cha kibodi. Kisoma-skrini kinasoma jina na asilimia mtumiaji anapofika kwenye upau.
