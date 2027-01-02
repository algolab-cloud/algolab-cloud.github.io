# Slider

A slider for one number, or two or more, flat or upright, on native range inputs that a form reads.

```elixir
defmodule MyAppWeb.SliderWithField do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Slider

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :errors, ["Pick at least 20."])

    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-8">
      <.field
        :let={c}
        id={"#{@id}-volume"}
        label="Volume"
        description="How loud the alarm rings."
      >
        <.slider {c} name="volume" value={60} />
      </.field>

      <.field
        :let={c}
        id={"#{@id}-radius"}
        label="Search radius"
        errors={@errors}
      >
        <.slider {c} name="radius" value={10} />
      </.field>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ sliderWithField() {
	{{
		volume := ui.FieldProps{
			ID:          "example-volume",
			Label:       "Volume",
			Description: "How loud the alarm rings.",
		}
		radius := ui.FieldProps{
			ID:     "example-radius",
			Label:  "Search radius",
			Errors: []string{"Pick at least 20."},
		}
		volCtrl := volume.Control()
		volCtrl.Name, volCtrl.Value = "volume", "60"
		radCtrl := radius.Control()
		radCtrl.Name, radCtrl.Value = "radius", "10"
	}}
	<div id="example" class="grid w-full max-w-sm gap-8">
		@ui.Field(volume) {
			@ui.Slider(ui.SliderProps{Control: volCtrl})
		}
		@ui.Field(radius) {
			@ui.Slider(ui.SliderProps{Control: radCtrl})
		}
	</div>
}
```

## Installation

```bash
mix moja_ui.add slider
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.slider id="volume" name="volume" value={40} aria-label="Volume" />
```

A list of numbers gives a handle for each. In a form the field holds the list, and the server gets it back lowest first:

```heex
<.field :let={c} field={@form[:price]} label="Price">
  <.slider {c} min={0} max={500} step={10} min_distance={50} />
</.field>
```

```elixir
def handle_event("filter", %{"filter" => %{"price" => [low, high]}}, socket) do
```

`phx-change` on the form runs while a handle moves. Add `phx-debounce` to the slider when each change costs a query.

## Vertical

```heex
<.slider id="low" name="low" value={60} orientation="vertical" aria-label="Low tones" />
```

## Accessibility

Every handle is a native range input: it is reached with `Tab`, moved with the arrow keys and named on its own. Give a slider a label, a field or an `aria-label`; with several handles that names the group. Show the number as text near the slider when it matters.

## Examples

### Slider

Pick a value by dragging, with or without steps.

```elixir
defmodule MyAppWeb.SliderBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Slider

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-8">
      <.slider
        id={"#{@id}-volume"}
        name="volume"
        value={50}
        min={0}
        max={100}
        step={1}
        aria-label="Volume"
      />
      <.slider
        id={"#{@id}-steps"}
        name="steps"
        value={25}
        min={0}
        max={100}
        step={25}
        aria-label="Brightness, in steps of 25"
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ sliderBasic() {
	<div id="example" class="grid w-full max-w-sm gap-8">
		@ui.Slider(ui.SliderProps{
			Control: ui.Control{ID: "example-volume", Name: "volume", Value: "50"},
			Min:     new(0.0), Max: new(100.0), Step: 1,
			Attrs: templ.Attributes{"aria-label": "Volume"},
		})
		@ui.Slider(ui.SliderProps{
			Control: ui.Control{ID: "example-steps", Name: "steps", Value: "25"},
			Min:     new(0.0), Max: new(100.0), Step: 25,
			Attrs: templ.Attributes{"aria-label": "Brightness, in steps of 25"},
		})
	</div>
}
```

### Two handles

A list of two numbers gives a range. The form sends both, lowest first.

```elixir
defmodule MyAppWeb.SliderTwoHandles do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Slider

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{"price" => ["20", "65"]}, as: "filter") end)}
  end

  @impl true
  def handle_event("change", %{"filter" => params}, socket) do
    {:noreply, assign(socket, :form, to_form(params, as: "filter"))}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.form for={@form} id={"#{@id}-form"} phx-change="change" phx-target={@myself}>
        <.field
          :let={c}
          field={@form[:price]}
          id={"#{@id}-price"}
          label="Price"
          description={
            gettext("From %{low} to %{high} thousand shillings.",
              low: Enum.at(@form[:price].value, 0),
              high: Enum.at(@form[:price].value, 1)
            )
          }
        >
          <.slider {c} step={5} min_distance={10} />
        </.field>
      </.form>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSliderTwoHandles() Example { return &sliderTwoHandles{low: "20", high: "65"} }

type sliderTwoHandles struct {
	low, high string
}

func (s *sliderTwoHandles) handle(e *Event) {
	if e.Name == "change" {
		vals := e.all("filter[price][]")
		if len(vals) >= 2 {
			s.low, s.high = vals[0], vals[1]
		}
	}
}

templ (s *sliderTwoHandles) view() {
	{{
		field := ui.FieldProps{
			ID:          "example-price",
			Name:        "filter[price]",
			Label:       "Price",
			Description: fmt.Sprintf("From %v to %v thousand shillings.", s.low, s.high),
		}
	}}
	<div id="example" class="w-full max-w-sm">
		<form id="example-form" { moja.On("change", moja.Post("change"))... }>
			@ui.Field(field) {
				@ui.Slider(ui.SliderProps{
					Control:     field.Control(),
					Values:      []string{s.low, s.high},
					Step:        5,
					MinDistance: 10,
				})
			}
		</form>
	</div>
}
```

### Several handles

One handle for each number in the list, each with a name of its own.

```elixir
defmodule MyAppWeb.SliderSeveral do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Slider

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.slider
        id={"#{@id}-levels"}
        name="levels"
        value={[15, 40, 80]}
        aria-label="Stock levels"
        labels={[
          "Order again",
          "Enough",
          "Too much"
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

templ sliderSeveral() {
	<div id="example" class="w-full max-w-sm">
		@ui.Slider(ui.SliderProps{
			Control: ui.Control{ID: "example-levels", Name: "levels"},
			Values:  []string{"15", "40", "80"},
			Labels: []string{
				"Order again",
				"Enough",
				"Too much",
			},
			Attrs: templ.Attributes{"aria-label": "Stock levels"},
		})
	</div>
}
```

### Vertical

The lowest value is at the bottom. One handle or several.

```elixir
defmodule MyAppWeb.SliderVertical do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Slider

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full justify-center gap-10">
      <.slider
        id={"#{@id}-low"}
        name="low"
        value={60}
        orientation="vertical"
        aria-label="Low tones"
      />
      <.slider
        id={"#{@id}-high"}
        name="high"
        value={30}
        orientation="vertical"
        aria-label="High tones"
      />
      <.slider
        id={"#{@id}-heat"}
        name="heat"
        value={[25, 75]}
        orientation="vertical"
        aria-label="Temperature"
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ sliderVertical() {
	<div id="example" class="flex w-full justify-center gap-10">
		@ui.Slider(ui.SliderProps{
			Control:     ui.Control{ID: "example-low", Name: "low", Value: "60"},
			Orientation: "vertical",
			Attrs:       templ.Attributes{"aria-label": "Low tones"},
		})
		@ui.Slider(ui.SliderProps{
			Control:     ui.Control{ID: "example-high", Name: "high", Value: "30"},
			Orientation: "vertical",
			Attrs:       templ.Attributes{"aria-label": "High tones"},
		})
		@ui.Slider(ui.SliderProps{
			Control:     ui.Control{ID: "example-heat", Name: "heat"},
			Values:      []string{"25", "75"},
			Orientation: "vertical",
			Attrs:       templ.Attributes{"aria-label": "Temperature"},
		})
	</div>
}
```

### With its value

The number above the slider comes from the server with every move.

```elixir
defmodule MyAppWeb.SliderRange do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Slider

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{"budget" => "250"}, as: "plan") end)}
  end

  # The browser has nothing to show the number with, so the server does: every
  # move of the thumb is a `phx-change`, and the page renders the value it sent.
  @impl true
  def handle_event("change", %{"plan" => params}, socket) do
    {:noreply, assign(socket, :form, to_form(params, as: "plan"))}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.form
        for={@form}
        id={"#{@id}-form"}
        phx-change="change"
        phx-target={@myself}
        class="grid gap-4"
      >
        <div class="flex items-center justify-between gap-4">
          <.label for={"#{@id}-budget"}>Budget</.label>
          <output
            id={"#{@id}-output"}
            for={"#{@id}-budget"}
            class="text-sm text-muted-foreground tabular-nums"
          >
            {@form[:budget].value}
          </output>
        </div>
        <.slider
          field={@form[:budget]}
          id={"#{@id}-budget"}
          min={0}
          max={500}
          step={10}
        />
      </.form>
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

func openSliderRange() Example { return &sliderRange{budget: "250"} }

type sliderRange struct {
	budget string
}

func (s *sliderRange) handle(e *Event) {
	if e.Name == "change" {
		s.budget = e.get("plan[budget]")
	}
}

templ (s *sliderRange) view() {
	<div id="example" class="w-full max-w-sm">
		<form id="example-form" { moja.On("change", moja.Post("change"))... } class="grid gap-4">
			<div class="flex items-center justify-between gap-4">
				@ui.Label(ui.LabelProps{For: "example-budget"}) {
					Budget
				}
				<output
					id="example-output"
					for="example-budget"
					class="text-sm text-muted-foreground tabular-nums"
				>
					{ s.budget }
				</output>
			</div>
			@ui.Slider(ui.SliderProps{
				Control: ui.Control{ID: "example-budget", Name: "plan[budget]", Value: s.budget},
				Min:     new(0.0), Max: new(500.0), Step: 10,
			})
		</form>
	</div>
}
```

### Disabled

A slider that cannot be moved.

```elixir
defmodule MyAppWeb.SliderDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Slider

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.slider
        id={"#{@id}-volume"}
        name="volume"
        value={40}
        disabled
        aria-label="Volume, locked"
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ sliderDisabled() {
	<div id="example" class="w-full max-w-sm">
		@ui.Slider(ui.SliderProps{
			Control: ui.Control{ID: "example-volume", Name: "volume", Value: "40", Disabled: true},
			Attrs:   templ.Attributes{"aria-label": "Volume, locked"},
		})
	</div>
}
```

### Marks, bubble, sizes and tones

Marks with a text under them, the number at the handle, three sizes and four colours.

```elixir
defmodule MyAppWeb.SliderMarks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Slider

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-8 px-4">
      <div class="grid gap-3">
        <.label for={"#{@id}-battery"}>Battery limit</.label>
        <.slider
          id={"#{@id}-battery"}
          name="battery"
          value={75}
          step={25}
          size="lg"
          tone="success"
          bubble="always"
          suffix="%"
          marks={[{0, "0%"}, {25, nil}, {50, "50%"}, {75, nil}, {100, "100%"}]}
        />
      </div>
      <div class="grid gap-3">
        <.label for={"#{@id}-volume"}>Volume</.label>
        <.slider id={"#{@id}-volume"} name="volume" value={30} size="sm" bubble="active" />
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ sliderMarks() {
	<div id="example" class="grid w-full max-w-sm gap-8 px-4">
		<div class="grid gap-3">
			@ui.Label(ui.LabelProps{For: "example-battery"}) {
				Battery limit
			}
			@ui.Slider(ui.SliderProps{
				Control: ui.Control{ID: "example-battery", Name: "battery", Value: "75"},
				Step:    25,
				Size:    "lg",
				Tone:    "success",
				Bubble:  "always",
				Suffix:  "%",
				Marks: []ui.SliderMark{
					{At: 0, Text: "0%"},
					{At: 25},
					{At: 50, Text: "50%"},
					{At: 75},
					{At: 100, Text: "100%"},
				},
			})
		</div>
		<div class="grid gap-3">
			@ui.Label(ui.LabelProps{For: "example-volume"}) {
				Volume
			}
			@ui.Slider(ui.SliderProps{
				Control: ui.Control{ID: "example-volume", Name: "volume", Value: "30"},
				Size:    "sm",
				Bubble:  "active",
			})
		</div>
	</div>
}
```

### Right to left

The lowest value is on the right, and a drag follows the pointer.

```elixir
defmodule MyAppWeb.SliderRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Slider

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="grid w-full max-w-sm gap-8">
      <.slider
        id={"#{@id}-volume"}
        name="volume"
        value={30}
        aria-label="مستوى الصوت"
      />
      <.slider
        id={"#{@id}-price"}
        name="price"
        value={[10, 40]}
        aria-label="السعر"
        labels={["أدنى سعر", "أعلى سعر"]}
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ sliderRtl() {
	<div id="example" dir="rtl" lang="ar" class="grid w-full max-w-sm gap-8">
		@ui.Slider(ui.SliderProps{
			Control: ui.Control{ID: "example-volume", Name: "volume", Value: "30"},
			Attrs:   templ.Attributes{"aria-label": "مستوى الصوت"},
		})
		@ui.Slider(ui.SliderProps{
			Control: ui.Control{ID: "example-price", Name: "price"},
			Values:  []string{"10", "40"},
			Labels:  []string{"أدنى سعر", "أعلى سعر"},
			Attrs:   templ.Attributes{"aria-label": "السعر"},
		})
	</div>
}
```

## About

With one number it is markup only, no JavaScript: a native `<input type="range">`, so the
arrow keys, `Home`, `End` and `PageUp`/`PageDown` move it, a touch drags it, a
form submits it, and a screen reader announces its value with no help. The
track and the thumb are drawn with the browser's slider pseudo-elements.

The shape is shadcn's: a `h-1.5` rounded track in `bg-muted`, a `bg-primary`
range up to the thumb, and a `size-4` round thumb with a `border-primary` ring.

    <.slider id="volume" name="volume" value={40} min={0} max={100} step={5} aria-label="Volume" />

Pass `field={@form[:volume]}` and the id, name and value come from the form
field. Inside `<.field>` the label, the description and the error text are wired
for you:

    <.field :let={c} field={@form[:volume]} label="Volume">
      <.slider {c} min={0} max={100} />
    </.field>

### Two or more handles

Give a list and every number in it gets a handle of its own:

    <.slider id="price" name="price" value={[20, 80]} min_distance={5} aria-label="Price" />

Each handle is a native range input too, laid over the thumb, so the keys, a
form and a screen reader work the same way. The form gets a list: the name is
sent as `price[]`, one value for each handle, lowest first. With `field`, give
the form field a list. A handle stops at its neighbour, or `min_distance`
before it.

A small colocated hook (`phx-hook=".Slider"`) moves the thumbs and the filled
part in the browser, and lets a press on the track take the nearest handle, so
these sliders need an `id`. The `id` is that of the first input, for a label;
the next ones are `<id>-2`, `<id>-3`, and the box round them is `<id>-slider`.

`aria-label` names the group, and each handle has a name in it: "Lowest value"
and "Highest value" when there are two. `labels` gives names of your own.

### Upright

`orientation="vertical"` stands the slider up, with the lowest value at the
bottom. It fills the height of its box and is at least 11rem tall; `class` sets
another height (`h-60 min-h-0`).

### Size, colour, marks and the value

`size` is `sm`, `default` or `lg`, `tone` the colour of the filled part. `marks` draws
a small line at each number you give, with a text under it when you pass
`{number, text}`; the marks do not hold the handle, `step` does. `bubble` shows the
number at the handle: `active` while the handle has the focus, `always` all the time,
with `suffix` after it (`"%"`), which a screen reader hears too.

With any of these a slider is drawn like one with several handles, by the hook, so it
needs an `id`.

### The filled part

This is about the plain slider with one handle that lies flat; the others keep their
filled part right by themselves.

Firefox draws the filled part of the track itself, and keeps it under the thumb
as it moves. Chrome and Safari have no such pseudo-element, so the filled part
follows the value the server last rendered. In a LiveView form with `phx-change`
that is every move of the thumb, so the two always agree; in a plain form with
no `phx-change`, the filled part stays where the value started until the page is
rendered again. To show the number beside the slider, render it from the same
`phx-change` event: the browser has nothing to show the number with.

A slider needs a name: a `<.label for={id}>`, `<.field>`, or `aria-label` in the
attributes.

## API Reference

### `<.slider>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | Needed with several handles and with `orientation="vertical"`. |
| `name` | `string` | `—` | The name the browser sends. With `field`, it comes from the field. |
| `value` | `any` | `—` | The current number, or a list of numbers for a handle each. Without it the thumb starts in the middle, as the browser's does. With `field`, it comes from the field. |
| `field` | `Phoenix.HTML.FormField` | `—` | A form field, such as `@form[:volume]`. Gives id, name, value and `aria-invalid`. |
| `min` | `any` | `0` |  |
| `max` | `any` | `100` |  |
| `step` | `any` | `1` |  |
| `orientation` | `"horizontal" \| "vertical"` | `"horizontal"` |  |
| `min_distance` | `any` | `0` | The least that two neighbouring handles stay apart. Use a multiple of `step`. |
| `labels` | `list` | `nil` | Names of the handles, lowest first, instead of "Lowest value" and "Highest value". |
| `size` | `"sm" \| "default" \| "lg"` | `"default"` | The handle: 12 px, 16 px or 24 px, and a track to match. |
| `tone` | `"primary" \| "neutral" \| "success" \| "destructive"` | `"primary"` | The colour of the filled part and the handle's line. |
| `marks` | `list` | `[]` | Numbers to mark on the track, or `{number, text}` to write a text at the mark. |
| `bubble` | `"none" \| "active" \| "always"` | `"none"` | Shows the number at the handle: while it has the focus, or always. |
| `suffix` | `string` | `nil` | Written after the number in the bubble, such as `%`. |
| `disabled` | `boolean` | `false` |  |
| `class` | `any` | `nil` | Merged after the base classes, so the caller wins. |
| `rest` | `global` | `—` | Spread on the `input`: `aria-label`, `aria-valuetext`, other `aria-*`, `phx-*`. With several handles the `aria-*` go to the group. |

## API Reference (Go)

### `ui.Slider`

`Slider(p SliderProps)`

Slider picks one number or several numbers from a range.

| Field | Type | Description |
| --- | --- | --- |
| `Control.ID` | `string` | Control.ID is needed with several handles, vertical orientation, or a non-default Size, Tone, Marks or Bubble. |
| `Control.Name` | `string` | The name of the field in the form. |
| `Control.Value` | `string` | The value it shows. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Whether the value is wrong. |
| `Control.Disabled` | `bool` | Whether it is switched off. |
| `Values` | `[]string` | Values gives one handle for each number in the slice, lowest first. |
| `Min` | `*float64` | Min and Max bound the range: 0 and 100 when nil. |
| `Max` | `*float64` |  |
| `Step` | `float64` | Step is the size of one move, 1 when 0. |
| `Orientation` | `string` | horizontal (default) or vertical. |
| `MinDistance` | `float64` | MinDistance is the least that two neighbouring handles stay apart. |
| `Labels` | `[]string` | Labels names the handles, lowest first, instead of "Lowest value" and "Highest value". |
| `Size` | `string` | sm, default or lg. |
| `Tone` | `string` | primary, neutral, success or destructive. |
| `Marks` | `[]SliderMark` | Marks draws a tick at each number, with optional text. |
| `Bubble` | `string` | Bubble shows the number at the handle: none (default), active or always. |
| `Suffix` | `string` | Suffix is written after the number in the bubble and aria-valuetext. |
| `Class` | `string` | Merged after the base classes, so the caller wins. |
| `Attrs` | `templ.Attributes` | Attrs are spread on the input, or for several handles aria-*/data-* go to the group. |

### `ui.SliderMark`

SliderMark is one mark on the track, with an optional label under it.

| Field | Type | Description |
| --- | --- | --- |
| `At` | `float64` |  |
| `Text` | `string` |  |

## Keyboard

Pattern: Slider

| Key | Action |
| --- | --- |
| `ArrowRight`, `ArrowUp` | Raises the value by one `step` |
| `ArrowLeft`, `ArrowDown` | Lowers the value by one `step` |
| `Home` | Sets the minimum |
| `End` | Sets the maximum |
| `PageUp`, `PageDown` | Raises or lowers the value by a larger step |
| `Tab` | Moves to the next handle, when there are several |
