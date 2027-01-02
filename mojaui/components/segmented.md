# Segmented

Choices on a muted track as links or buttons, a group of range buttons, and a pulsing live dot.

```elixir
defmodule MyAppWeb.SegmentedBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Segmented

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)
    query = socket.assigns[:query] || %{}
    view = if query["view"] in ~w(all missed), do: query["view"], else: "all"
    {:ok, assign(socket, query: query, view: view, mode: socket.assigns[:mode] || "day")}
  end

  @impl true
  def handle_event("mode", %{"value" => v}, socket), do: {:noreply, assign(socket, :mode, v)}

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns,
        links:
          for {v, l} <- [
                {"all", "All"},
                {"missed", "Missed"}
              ] do
            %{
              value: v,
              label: l,
              patch:
                "?" <>
                  URI.encode_query(Map.put(Map.take(assigns.query, ~w(theme locale)), "view", v))
            }
          end,
        buttons: [
          %{value: "day", label: "Day"},
          %{value: "week", label: "Week"}
        ]
      )

    ~H"""
    <div id={@id} class="flex flex-col items-start gap-6 p-6">
      <.segmented_tabs
        id="seg-links"
        label="Calls"
        items={@links}
        value={@view}
      />
      <p id="seg-view" class="text-sm text-muted-foreground">{@view}</p>
      <.segmented_tabs
        id="seg-buttons"
        label="View period"
        items={@buttons}
        value={@mode}
        on_change="mode"
        target={@myself}
      />
      <p id="seg-mode" class="text-sm text-muted-foreground">{@mode}</p>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"net/url"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSegmentedBasic() Example { return &segmentedBasic{viewName: "all", mode: "day"} }

type segmentedBasic struct {
	query          url.Values
	viewName, mode string
}

func (s *segmentedBasic) params(query url.Values) {
	s.query = query
	if v := query.Get("view"); v == "all" || v == "missed" {
		s.viewName = v
	} else {
		s.viewName = "all"
	}
}

func (s *segmentedBasic) handle(e *Event) {
	if e.Name == "mode" {
		s.mode = e.get("value")
	}
}

func (s *segmentedBasic) linkFor(v string) string {
	q := url.Values{}
	if theme := s.query.Get("theme"); theme != "" {
		q.Set("theme", theme)
	}
	if locale := s.query.Get("locale"); locale != "" {
		q.Set("locale", locale)
	}
	q.Set("view", v)
	return "?" + q.Encode()
}

templ (s *segmentedBasic) view() {
	<div id="example" class="flex flex-col items-start gap-6 p-6">
		@ui.SegmentedTabs(ui.SegmentedTabsProps{
			ID:    "seg-links",
			Label: "Calls",
			Value: s.viewName,
			Items: []ui.SegmentedItem{
				{Value: "all", Label: "All", Patch: s.linkFor("all")},
				{Value: "missed", Label: "Missed", Patch: s.linkFor("missed")},
			},
		})
		<p id="seg-view" class="text-sm text-muted-foreground">{ s.viewName }</p>
		@ui.SegmentedTabs(ui.SegmentedTabsProps{
			ID:       "seg-buttons",
			Label:    "View period",
			Value:    s.mode,
			OnChange: moja.Post("mode"),
			Items: []ui.SegmentedItem{
				{Value: "day", Label: "Day"},
				{Value: "week", Label: "Week"},
			},
		})
		<p id="seg-mode" class="text-sm text-muted-foreground">{ s.mode }</p>
	</div>
}
```

## Installation

```bash
mix moja_ui.add segmented
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.range_buttons label="Period" items={[%{value: "7", label: "7 days"}, %{value: "30", label: "30 days"}]} value="7" on_change="range" />
```

`segmented_tabs/1` takes the same items for switching views.

## Segmented, tabs or toggle group

Use these when the server owns the choice and re-draws the content. `tabs/1` switches panels that are already on the page.

## Examples

### Above a figure

The range buttons change the figure the server shows.

```elixir
defmodule MyAppWeb.SegmentedDashboard do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Segmented

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:range, fn -> "7" end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.card>
        <.card_header>
          <.card_title>Calls answered</.card_title>
          <.card_action>
            <.range_buttons
              id={"#{@id}-range"}
              label="Period"
              items={[
                %{value: "7", label: "7 days"},
                %{value: "30", label: "30 days"}
              ]}
              value={@range}
              on_change="range"
              target={@myself}
            />
          </.card_action>
        </.card_header>
        <.card_content>
          <p class="text-3xl font-semibold tabular-nums" role="status">
            {if @range == "7", do: "214", else: "908"}
          </p>
        </.card_content>
      </.card>
    </div>
    """
  end

  @impl true
  def handle_event("range", %{"value" => value}, socket),
    do: {:noreply, assign(socket, :range, value)}
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSegmentedDashboard() Example { return &segmentedDashboard{rangeVal: "7"} }

type segmentedDashboard struct{ rangeVal string }

func (s *segmentedDashboard) handle(e *Event) {
	if e.Name == "range" {
		s.rangeVal = e.get("value")
	}
}

templ (s *segmentedDashboard) view() {
	<div id="example" class="w-full max-w-sm">
		@ui.Card(ui.CardProps{}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					Calls answered
				}
				@ui.CardAction(ui.PartProps{}) {
					@ui.RangeButtons(ui.RangeButtonsProps{
						ID:       "example-range",
						Label:    "Period",
						Value:    s.rangeVal,
						OnChange: moja.Post("range"),
						Items: []ui.SegmentedItem{
							{Value: "7", Label: "7 days"},
							{Value: "30", Label: "30 days"},
						},
					})
				}
			}
			@ui.CardContent(ui.PartProps{}) {
				<p class="text-3xl font-semibold tabular-nums" role="status">
					if s.rangeVal == "7" {
						214
					} else {
						908
					}
				</p>
			}
		}
	</div>
}
```

### Range buttons and a live dot

Small buttons that pick a time range, and a dot for live data.

```elixir
defmodule MyAppWeb.SegmentedRange do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Segmented

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, range: "14")}

  @impl true
  def handle_event("range", %{"value" => v}, socket), do: {:noreply, assign(socket, :range, v)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.range_buttons
        id="range-buttons"
        label="Range"
        items={[
          %{value: "7", label: "7D"},
          %{value: "14", label: "14D"},
          %{value: "30", label: "30D"}
        ]}
        value={@range}
        on_change="range"
        target={@myself}
      />
      <.live_dot id="live-text" class="text-sm">Live</.live_dot>
      <.live_dot id="live-bare" />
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

func openSegmentedRange() Example { return &segmentedRange{rangeVal: "14"} }

type segmentedRange struct{ rangeVal string }

func (s *segmentedRange) handle(e *Event) {
	if e.Name == "range" {
		s.rangeVal = e.get("value")
	}
}

templ (s *segmentedRange) view() {
	<div id="example" class="flex flex-wrap items-center gap-4 p-6">
		@ui.RangeButtons(ui.RangeButtonsProps{
			ID:       "range-buttons",
			Label:    "Range",
			Value:    s.rangeVal,
			OnChange: moja.Post("range"),
			Items: []ui.SegmentedItem{
				{Value: "7", Label: "7D"},
				{Value: "14", Label: "14D"},
				{Value: "30", Label: "30D"},
			},
		})
		@ui.LiveDot(ui.LiveDotProps{ID: "live-text", Class: "text-sm"}) {
			Live
		}
		@ui.LiveDot(ui.LiveDotProps{ID: "live-bare"})
	</div>
}
```

## About

Markup only, no JavaScript. `items` are maps with a `:value`, a `:label`
(already translated by the caller) and, for `segmented_tabs/1`, a `:patch`
path.

`segmented_tabs/1` with `:patch` on every item is a `<nav>` of links; the chosen
one has `aria-current="page"`. Without `:patch` it is a group of buttons that send
`on_change` with `value`, and the chosen one has `aria-pressed="true"`.
`label` names the nav or the group and is required. A button that sends more than its
value takes its own attributes as `:rest`, such as `%{"phx-value-view": "week"}`.

    <.segmented_tabs label="Calls" value="all"
      items={[%{value: "all", label: "All", patch: "?v=all"},
              %{value: "missed", label: "Missed", patch: "?v=missed"}]} />

    <.range_buttons label="Range" value="14" on_change="set_range"
      items={[%{value: "7", label: "7D"}, %{value: "14", label: "14D"}]} />

    <.live_dot>Live</.live_dot>

`live_dot/1` is a small dot with a soft pulse that stops for reduced motion. With
no text of its own it says "Live" to a screen reader.

## API Reference

### `<.segmented_tabs>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `items` (Required) | `list` | `—` | Maps with `:value`, `:label` and, for links, `:patch`. |
| `value` | `any` | `nil` | The chosen item's value. |
| `label` | `string` | `nil` | The accessible name of the nav or the group. Required. |
| `on_change` | `any` | `nil` | Event name or `%JS{}` for the button form. |
| `target` | `any` | `nil` | `phx-target` for `on_change`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.range_buttons>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `items` (Required) | `list` | `—` | Maps with `:value` and `:label`. |
| `value` | `any` | `nil` |  |
| `label` | `string` | `nil` | The accessible name of the group. Required. |
| `on_change` | `any` | `nil` | Event name or `%JS{}`, sent with `value`. |
| `target` | `any` | `nil` | `phx-target` for `on_change`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.live_dot>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | Spoken when there is no text. Defaults to the translated "Live". |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` |  | Text next to the dot. |

## API Reference (Go)

### `ui.SegmentedTabs`

`SegmentedTabs(p SegmentedTabsProps)`

SegmentedTabs renders choices on a muted track as patch links or toggle buttons.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Items` | `[]SegmentedItem` |  |
| `Value` | `string` | The chosen item's value. |
| `Label` | `string` | The accessible name of the nav or the group. Required. |
| `OnChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.RangeButtons`

`RangeButtons(p RangeButtonsProps)`

RangeButtons renders a group of small toggle buttons.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Items` | `[]SegmentedItem` |  |
| `Value` | `string` |  |
| `Label` | `string` | The accessible name of the group. Required. |
| `OnChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.LiveDot`

`LiveDot(p LiveDotProps)`

LiveDot renders a small dot with a soft pulse and optional text.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Label` | `string` | Label is spoken when no children are given. Defaults to translated "Live". |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SegmentedItem`

SegmentedItem is one choice in SegmentedTabs or RangeButtons.

| Field | Type | Description |
| --- | --- | --- |
| `Value` | `string` |  |
| `Label` | `string` |  |
| `Content` | `templ.Component` | Content is shown in place of Label, for more than words. |
| `Patch` | `string` | Patch turns SegmentedTabs into a nav of links when set on every item. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: none

No keys of its own. `Tab` moves between the links or buttons; `Enter` and `Space`
