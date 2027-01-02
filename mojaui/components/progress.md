# Progress

A bar that shows how far a task has got, or that it is working when its length is not known.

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

## Installation

```bash
mix moja_ui.add progress
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.progress value={60} label="Uploading photos" />
```

Leave `value` out when you do not know how far the work is.

## Accessibility

The `label` names the bar. A percentage written beside it is for the eyes; hide it from screen readers so it is not read twice.

## Examples

### Values

Bars at several stages.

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

### Controlled by the server

Buttons change the value on the server and the bar follows.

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

### Indeterminate

With no value the bar moves to show that work goes on.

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

### Sizes and tones

Three heights, four colours, and bars that fill when they first show.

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

### Right to left

The bar fills from the right.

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

## About

Markup only, no JavaScript. It is a `role="progressbar"` with `aria-valuemin`,
`aria-valuemax` and `aria-valuenow`, on shadcn/ui new-york v4's track
(`h-2 rounded-full bg-primary/20`) and indicator (`bg-primary`).

    <.progress value={@percent} label="Uploading photos" />
    <.progress value={30} max={50} label="Steps done" />
    <.progress value={nil} label="Preparing the report" />

`label` is required, because a bar has no text of its own: it becomes the
`aria-label`. Rendering without it raises an `ArgumentError`. When the same
words are visible near the bar, repeat them in `label`.

`value` is a number from `0` to `max` (a larger value shows a full bar, a
smaller one an empty bar, and `aria-valuenow` is clamped the same way). With
`value={nil}` the task has started but its length is not known: the bar is
*indeterminate*, `aria-valuenow` is left out, as ARIA asks, and the indicator
travels. It stops under `prefers-reduced-motion`, and the indicator stays
as a static segment.

The indicator is as wide as the value, from the start edge, so it fills from
the right in `dir="rtl"`. shadcn moves a full-width indicator with
`translateX`; a width keeps the same look and needs no `rtl:` rule.

## API Reference

### `<.progress>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `any` | `0` | A number from 0 to `max`, or `nil` for an indeterminate bar. |
| `max` | `any` | `100` | The value at which the bar is full. Above 0. |
| `label` | `string` | `nil` | The accessible name (`aria-label`). Required: a bar has no text of its own. |
| `size` | `"sm" \| "default" \| "lg"` | `"default"` | The height: `sm` is 4 px, `default` 8 px and `lg` 12 px. |
| `tone` | `"primary" \| "neutral" \| "success" \| "destructive"` | `"primary"` | The colour of the bar and its track. |
| `animate` | `boolean` | `false` | The bar fills from nothing when it first shows. A later change always moves. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the track: `id`, `aria-describedby`, `aria-valuetext`. |

## API Reference (Go)

### `ui.Progress`

`Progress(p ProgressProps)`

Progress renders a progress bar (role="progressbar").

| Field | Type | Description |
| --- | --- | --- |
| `Value` | `*float64` | Value is between 0 and Max, or nil for an indeterminate bar. |
| `Max` | `float64` | Max is the full value. Defaults to 100 when 0; must not be negative. |
| `Label` | `string` | Label is the accessible name (aria-label). Required. |
| `Size` | `string` | sm (4px), default (8px) or lg (12px). |
| `Tone` | `string` | primary (default), neutral, success or destructive. |
| `Animate` | `bool` | Animate fills the bar from nothing when it first shows. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: none

No keys of its own. It is not focusable. A screen reader reads the label and
