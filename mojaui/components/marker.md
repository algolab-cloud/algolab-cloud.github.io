# Marker

A separator inside a chat: a date, a status line, an icon row.

```elixir
defmodule MyAppWeb.MarkerStatus do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Marker
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-lg flex-col gap-4 p-6">
      <.marker role="status">
        <.marker_icon>
          <.icon name="loader-circle" class="animate-spin motion-reduce:animate-none" />
        </.marker_icon>
        <.marker_content>Searching the notes…</.marker_content>
      </.marker>
      <.marker>
        <.marker_icon><.icon name="check" /></.marker_icon>
        <.marker_content>
          {gettext("Notes found · %{count} matches", count: 3)}
        </.marker_content>
      </.marker>
      <.marker href="#results">
        <.marker_icon><.icon name="chevron-right" class="rtl:-scale-x-100" /></.marker_icon>
        <.marker_content>Show all results</.marker_content>
      </.marker>
    </div>
    """
  end
end
```

```templ
package main

import (
	"fmt"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ markerStatus() {
	<div id="example" class="flex w-full max-w-lg flex-col gap-4 p-6">
		@ui.Marker(ui.MarkerProps{Attrs: templ.Attributes{"role": "status"}}) {
			@ui.MarkerIcon(ui.PartProps{}) {
				@ui.Icon(ui.IconProps{Name: "loader-circle", Class: "animate-spin motion-reduce:animate-none"})
			}
			@ui.MarkerContent(ui.MarkerContentProps{}) {
				Searching the notes…
			}
		}
		@ui.Marker(ui.MarkerProps{}) {
			@ui.MarkerIcon(ui.PartProps{}) {
				@ui.Icon(ui.IconProps{Name: "check"})
			}
			@ui.MarkerContent(ui.MarkerContentProps{}) {
				{ fmt.Sprintf("Notes found · %v matches", 3) }
			}
		}
		@ui.Marker(ui.MarkerProps{Href: "#results"}) {
			@ui.MarkerIcon(ui.PartProps{}) {
				@ui.Icon(ui.IconProps{Name: "chevron-right", Class: "rtl:-scale-x-100"})
			}
			@ui.MarkerContent(ui.MarkerContentProps{}) {
				Show all results
			}
		}
	</div>
}
```

## Installation

```bash
mix moja_ui.add marker
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.marker variant="separator">
  <.marker_content>Today</.marker_content>
</.marker>
```

While something is being worked on, let the text shine, and swap it when the work is done:

```heex
<.marker role="status">
  <.marker_content shimmer={@working}>
    {if @working, do: "Reading 12 invoices…", else: "12 invoices read"}
  </.marker_content>
</.marker>
```

## Composition

```text
marker
├── marker_icon
└── marker_content
```

## Accessibility

A line that changes by itself needs `role="status"`, so a screen reader hears the new text. The icon is hidden from it and the shine says nothing, so write what happens in words. The shine stops when the reader asks for less motion.

## Examples

### Work in progress

A calm shine passes over the text until the work is done.

```elixir
defmodule MyAppWeb.MarkerShimmer do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Marker

  @impl true
  def update(assigns, socket) do
    {:ok, socket |> assign(assigns) |> assign_new(:working, fn -> true end)}
  end

  @impl true
  def handle_event("toggle", _params, socket) do
    {:noreply, update(socket, :working, &(not &1))}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-lg flex-col items-start gap-4 p-6">
      <.marker role="status">
        <.marker_icon :if={not @working}><.icon name="check" /></.marker_icon>
        <.marker_content shimmer={@working}>
          {if @working,
            do: "Reading 12 invoices…",
            else: "12 invoices read"}
        </.marker_content>
      </.marker>
      <.button
        id={"#{@id}-toggle"}
        variant="outline"
        size="sm"
        phx-click="toggle"
        phx-target={@myself}
      >
        {if @working, do: "Finish", else: "Start again"}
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

func openMarkerShimmer() Example { return &markerShimmer{working: true} }

type markerShimmer struct {
	working bool
}

func (m *markerShimmer) handle(e *Event) {
	if e.Name == "toggle" {
		m.working = !m.working
	}
}

templ (m *markerShimmer) view() {
	<div id="example" class="flex w-full max-w-lg flex-col items-start gap-4 p-6">
		@ui.Marker(ui.MarkerProps{Attrs: templ.Attributes{"role": "status"}}) {
			if !m.working {
				@ui.MarkerIcon(ui.PartProps{}) {
					@ui.Icon(ui.IconProps{Name: "check"})
				}
			}
			@ui.MarkerContent(ui.MarkerContentProps{Shimmer: m.working}) {
				if m.working {
					Reading 12 invoices…
				} else {
					12 invoices read
				}
			}
		}
		@ui.Button(ui.ButtonProps{
			ID:      "example-toggle",
			Variant: "outline",
			Size:    "sm",
			Attrs:   moja.OnClick(moja.Post("toggle")),
		}) {
			if m.working {
				Finish
			} else {
				Start again
			}
		}
	</div>
}
```

### Variants

Default, separator and border.

```elixir
defmodule MyAppWeb.MarkerVariants do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Marker

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-4">
      <.marker>
        <.marker_content>A quiet note</.marker_content>
      </.marker>
      <.marker variant="separator">
        <.marker_content>A separator</.marker_content>
      </.marker>
      <.marker variant="border">
        <.marker_content>A row with a line under it</.marker_content>
      </.marker>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ markerVariants() {
	<div id="example" class="flex w-full max-w-md flex-col gap-4">
		@ui.Marker(ui.MarkerProps{}) {
			@ui.MarkerContent(ui.MarkerContentProps{}) {
				A quiet note
			}
		}
		@ui.Marker(ui.MarkerProps{Variant: "separator"}) {
			@ui.MarkerContent(ui.MarkerContentProps{}) {
				A separator
			}
		}
		@ui.Marker(ui.MarkerProps{Variant: "border"}) {
			@ui.MarkerContent(ui.MarkerContentProps{}) {
				A row with a line under it
			}
		}
	</div>
}
```

### Separator and border

A label between two lines marks a new day or a new part.

```elixir
defmodule MyAppWeb.MarkerSeparator do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Marker

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-lg flex-col gap-6 p-6">
      <.marker variant="separator">
        <.marker_content>Today</.marker_content>
      </.marker>
      <.marker variant="separator">
        <.marker_content>Unread</.marker_content>
      </.marker>
      <.marker variant="border">
        <.marker_content>Session ended</.marker_content>
      </.marker>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ markerSeparator() {
	<div id="example" class="flex w-full max-w-lg flex-col gap-6 p-6">
		@ui.Marker(ui.MarkerProps{Variant: "separator"}) {
			@ui.MarkerContent(ui.MarkerContentProps{}) {
				Today
			}
		}
		@ui.Marker(ui.MarkerProps{Variant: "separator"}) {
			@ui.MarkerContent(ui.MarkerContentProps{}) {
				Unread
			}
		}
		@ui.Marker(ui.MarkerProps{Variant: "border"}) {
			@ui.MarkerContent(ui.MarkerContentProps{}) {
				Session ended
			}
		}
	</div>
}
```

### Border

A line under the row splits a long history into parts.

```elixir
defmodule MyAppWeb.MarkerBorder do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Marker

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-3">
      <.marker variant="border">
        <.marker_icon><.icon name="calendar" /></.marker_icon>
        <.marker_content>Monday</.marker_content>
      </.marker>
      <p class="text-sm">Order placed and paid.</p>
      <.marker variant="border">
        <.marker_icon><.icon name="calendar" /></.marker_icon>
        <.marker_content>Tuesday</.marker_content>
      </.marker>
      <p class="text-sm">Parcel handed to the driver.</p>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ markerBorder() {
	<div id="example" class="flex w-full max-w-md flex-col gap-3">
		@ui.Marker(ui.MarkerProps{Variant: "border"}) {
			@ui.MarkerIcon(ui.PartProps{}) {
				@ui.Icon(ui.IconProps{Name: "calendar"})
			}
			@ui.MarkerContent(ui.MarkerContentProps{}) {
				Monday
			}
		}
		<p class="text-sm">Order placed and paid.</p>
		@ui.Marker(ui.MarkerProps{Variant: "border"}) {
			@ui.MarkerIcon(ui.PartProps{}) {
				@ui.Icon(ui.IconProps{Name: "calendar"})
			}
			@ui.MarkerContent(ui.MarkerContentProps{}) {
				Tuesday
			}
		}
		<p class="text-sm">Parcel handed to the driver.</p>
	</div>
}
```

### With icon

An icon says what happened. It is decoration, so the words carry the meaning.

```elixir
defmodule MyAppWeb.MarkerWithIcon do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Marker

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-3">
      <.marker :for={
        {name, text} <- [
          {"user", "The chat was given to the front desk"},
          {"file-text", "A receipt was attached"},
          {"circle-check", "The request was closed"}
        ]
      }>
        <.marker_icon><.icon name={name} /></.marker_icon>
        <.marker_content>{text}</.marker_content>
      </.marker>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ markerWithIcon() {
	{{
		rows := []struct{ name, text string }{
			{"user", "The chat was given to the front desk"},
			{"file-text", "A receipt was attached"},
			{"circle-check", "The request was closed"},
		}
	}}
	<div id="example" class="flex w-full max-w-md flex-col gap-3">
		for _, r := range rows {
			@ui.Marker(ui.MarkerProps{}) {
				@ui.MarkerIcon(ui.PartProps{}) {
					@ui.Icon(ui.IconProps{Name: r.name})
				}
				@ui.MarkerContent(ui.MarkerContentProps{}) {
					{ r.text }
				}
			}
		}
	</div>
}
```

### Links and buttons

With href it is a link, with type it is a button.

```elixir
defmodule MyAppWeb.MarkerLinksButtons do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Marker

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:shown, fn -> false end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-3">
      <.marker href="#history">
        <.marker_icon><.icon name="external-link" /></.marker_icon>
        <.marker_content>Open the full history</.marker_content>
      </.marker>
      <.marker type="button" phx-click="toggle" phx-target={@myself} aria-expanded={to_string(@shown)}>
        <.marker_icon><.icon name="info" /></.marker_icon>
        <.marker_content>What changed?</.marker_content>
      </.marker>
      <p :if={@shown} class="text-sm">The delivery day moved to Friday.</p>
    </div>
    """
  end

  @impl true
  def handle_event("toggle", _params, socket), do: {:noreply, update(socket, :shown, &(!&1))}
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openMarkerLinksButtons() Example { return &markerLinksButtons{} }

type markerLinksButtons struct {
	shown bool
}

func (m *markerLinksButtons) handle(e *Event) {
	if e.Name == "toggle" {
		m.shown = !m.shown
	}
}

templ (m *markerLinksButtons) view() {
	<div id="example" class="flex w-full max-w-md flex-col gap-3">
		@ui.Marker(ui.MarkerProps{Href: "#history"}) {
			@ui.MarkerIcon(ui.PartProps{}) {
				@ui.Icon(ui.IconProps{Name: "external-link"})
			}
			@ui.MarkerContent(ui.MarkerContentProps{}) {
				Open the full history
			}
		}
		@ui.Marker(ui.MarkerProps{
			Type:  "button",
			Attrs: moja.Attrs(moja.OnClick(moja.Post("toggle")), templ.Attributes{"aria-expanded": strconv.FormatBool(m.shown)}),
		}) {
			@ui.MarkerIcon(ui.PartProps{}) {
				@ui.Icon(ui.IconProps{Name: "info"})
			}
			@ui.MarkerContent(ui.MarkerContentProps{}) {
				What changed?
			}
		}
		if m.shown {
			<p class="text-sm">The delivery day moved to Friday.</p>
		}
	</div>
}
```

### Right to left

The icon starts at the right.

```elixir
defmodule MyAppWeb.MarkerRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Marker

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="flex w-full max-w-md flex-col gap-3">
      <.marker variant="separator">
        <.marker_content>{"اليوم"}</.marker_content>
      </.marker>
      <.marker>
        <.marker_icon><.icon name="check" /></.marker_icon>
        <.marker_content>{"تم تسليم الطلب"}</.marker_content>
      </.marker>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ markerRTL() {
	<div id="example" dir="rtl" lang="ar" class="flex w-full max-w-md flex-col gap-3">
		@ui.Marker(ui.MarkerProps{Variant: "separator"}) {
			@ui.MarkerContent(ui.MarkerContentProps{}) {
				اليوم
			}
		}
		@ui.Marker(ui.MarkerProps{}) {
			@ui.MarkerIcon(ui.PartProps{}) {
				@ui.Icon(ui.IconProps{Name: "check"})
			}
			@ui.MarkerContent(ui.MarkerContentProps{}) {
				تم تسليم الطلب
			}
		}
	</div>
}
```

## About

Markup only, no JavaScript. The look is shadcn/ui new-york v4's `marker` and
its parts:

    <.marker variant="separator"><.marker_content>Today</.marker_content></.marker>
    <.marker><.marker_icon><.icon name="loader-circle" /></.marker_icon><.marker_content>Searching…</.marker_content></.marker>

`variant` is `default` (a row of muted text with an optional icon),
`separator` (the content centred between two hairlines) and `border` (a
bottom hairline under the whole row).

`shimmer` on `marker_content` lets a calm shine pass over the text while
something is being worked on. It is only looks: say what happens in words and
put `role="status"` on the marker, so a screen reader hears it too. With
reduced motion the text stands still in its usual colour. The movement is the
`moja-shimmer` keyframes of `moja_ui.css`; in an app with an older copy of that
file the text just stands still.

    <.marker role="status"><.marker_content shimmer>Working…</.marker_content></.marker>

With `navigate`, `patch` or `href` the marker renders a link — an "all
reactions" or "expand" marker, for instance — and with `type` a button.
Links inside `marker_content` are underlined.

## API Reference

### `<.marker>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `variant` | `"default" \| "separator" \| "border"` | `"default"` |  |
| `navigate` | `string` | `nil` | Renders a link that navigates (a new LiveView). |
| `patch` | `string` | `nil` | Renders a link that patches the current LiveView. |
| `href` | `string` | `nil` | Renders a plain link. |
| `type` | `string` | `nil` | Renders a `<button>` of this type (`button`, `submit`, `reset`) instead of a `div`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the `div`, the link or the button: `phx-click`, `aria-*`. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | `marker_icon` and `marker_content`, or any content. |

### `<.marker_icon>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | An `icon`. |

### `<.marker_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `shimmer` | `boolean` | `false` | A calm shine moves over the text, for work in progress. Off with reduced motion. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The marker text. |

## API Reference (Go)

### `ui.Marker`

`Marker(p MarkerProps)`

Marker renders a separator or status line inside a conversation or timeline.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Variant` | `string` | default, separator (content centred between two hairlines) or border (a bottom hairline under the row). |
| `Href` | `string` | Href renders the marker as a link. |
| `Patch` | `string` | Patch renders the marker as an htmx patch link. |
| `Type` | `string` | Type renders the marker as a button: button, submit or reset. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.MarkerIcon`

`MarkerIcon(p PartProps)`

MarkerIcon renders a decorative icon at the start of a Marker.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.MarkerContent`

`MarkerContent(p MarkerContentProps)`

MarkerContent renders the text of a Marker.

| Field | Type | Description |
| --- | --- | --- |
| `Shimmer` | `bool` | Shimmer passes a calm shine over the text while work is in progress. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: none

No keys of its own. A marker that is a link or a button is reached with
