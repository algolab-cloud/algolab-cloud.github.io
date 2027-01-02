# Rating

A row of stars to give a rating with native radios and a clear button, or to show one in half stars.

```elixir
defmodule MyAppWeb.RatingBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Rating

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-4">
      <div class="grid gap-1">
        <span class="text-sm font-medium">The room</span>
        <.rating id={"#{@id}-room"} name="room" label="The room" />
      </div>
      <div class="grid gap-1">
        <span class="text-sm font-medium">The food</span>
        <.rating
          id={"#{@id}-food"}
          name="food"
          value={3}
          clearable
          label="The food"
        />
      </div>
      <div class="grid gap-1">
        <span class="text-sm font-medium">Ease, 1 to 10</span>
        <.rating
          id={"#{@id}-ease"}
          name="ease"
          value={7}
          max={10}
          size="sm"
          label="Ease, 1 to 10"
        />
      </div>
      <div class="grid gap-1">
        <span class="text-sm font-medium">Disabled</span>
        <.rating
          id={"#{@id}-off"}
          name="off"
          value={2}
          disabled
          label="Disabled"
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

templ ratingBasic() {
	<div id="example" class="grid w-full max-w-sm gap-4">
		<div class="grid gap-1">
			<span class="text-sm font-medium">The room</span>
			@ui.Rating(ui.RatingProps{
				Control: ui.Control{ID: "example-room", Name: "room"},
				Label:   "The room",
			})
		</div>
		<div class="grid gap-1">
			<span class="text-sm font-medium">The food</span>
			@ui.Rating(ui.RatingProps{
				Control:   ui.Control{ID: "example-food", Name: "food", Value: "3"},
				Clearable: true,
				Label:     "The food",
			})
		</div>
		<div class="grid gap-1">
			<span class="text-sm font-medium">Ease, 1 to 10</span>
			@ui.Rating(ui.RatingProps{
				Control: ui.Control{ID: "example-ease", Name: "ease", Value: "7"},
				Max:     10,
				Size:    "sm",
				Label:   "Ease, 1 to 10",
			})
		</div>
		<div class="grid gap-1">
			<span class="text-sm font-medium">Disabled</span>
			@ui.Rating(ui.RatingProps{
				Control: ui.Control{ID: "example-off", Name: "off", Value: "2", Disabled: true},
				Label:   "Disabled",
			})
		</div>
	</div>
}
```

## Installation

```bash
mix moja_ui.add rating
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.rating name="score" value={4} label="Rate the delivery" />
<.rating value={4} readonly label="Delivery score" />
```

## Accessibility

A rating you can set is a group of radio buttons, so the arrow keys work. Give it a `label` that says what is being rated.

## Examples

### Show a rating

A score that is only shown.

```elixir
defmodule MyAppWeb.RatingReadonly do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Rating

  @impl true
  def render(assigns) do
    ~H"""
    <dl
      id={@id}
      class="grid w-full max-w-sm grid-cols-[1fr_auto] items-center gap-x-4 gap-y-2 text-sm"
    >
      <dt>The room</dt>
      <dd class="flex items-center gap-2">
        <.rating value={4.5} readonly label="The room" />
        <span class="w-6 tabular-nums text-muted-foreground">4.5</span>
      </dd>
      <dt>The food</dt>
      <dd class="flex items-center gap-2">
        <.rating value={3.3} readonly label="The food" />
        <span class="w-6 tabular-nums text-muted-foreground">3.3</span>
      </dd>
      <dt>Parking</dt>
      <dd class="flex items-center gap-2">
        <.rating value={nil} readonly label="Parking" />
        <span class="w-6 text-muted-foreground">–</span>
      </dd>
    </dl>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ ratingReadonly() {
	<dl
		id="example"
		class="grid w-full max-w-sm grid-cols-[1fr_auto] items-center gap-x-4 gap-y-2 text-sm"
	>
		<dt>The room</dt>
		<dd class="flex items-center gap-2">
			@ui.Rating(ui.RatingProps{
				Control:  ui.Control{Value: "4.5"},
				Readonly: true,
				Label:    "The room",
			})
			<span class="w-6 tabular-nums text-muted-foreground">4.5</span>
		</dd>
		<dt>The food</dt>
		<dd class="flex items-center gap-2">
			@ui.Rating(ui.RatingProps{
				Control:  ui.Control{Value: "3.3"},
				Readonly: true,
				Label:    "The food",
			})
			<span class="w-6 tabular-nums text-muted-foreground">3.3</span>
		</dd>
		<dt>Parking</dt>
		<dd class="flex items-center gap-2">
			@ui.Rating(ui.RatingProps{
				Readonly: true,
				Label:    "Parking",
			})
			<span class="w-6 text-muted-foreground">–</span>
		</dd>
	</dl>
}
```

### In a form

In a form checked by the server.

```elixir
defmodule MyAppWeb.RatingForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Rating

  @impl true
  def mount(socket) do
    {:ok, assign(socket, tick: 0, sent: nil, form: to_form(%{"score" => ""}, as: "visit"))}
  end

  @impl true
  def handle_event("validate", %{"visit" => params}, socket) do
    {:noreply, assign(socket, sent: nil, form: changed_form(params))}
  end

  def handle_event("save", %{"visit" => params}, socket) do
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)
    sent = if errors(params) == [], do: params["score"]

    {:noreply, assign(socket, sent: sent, form: changed_form(params))}
  end

  defp changed_form(params), do: to_form(params, as: "visit", errors: errors(params))

  defp errors(%{"score" => ""}), do: [score: {"can't be blank", []}]
  defp errors(_params), do: []

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.form
        for={@form}
        id={"#{@id}-form"}
        phx-change="validate"
        phx-submit="save"
        phx-target={@myself}
        class="grid gap-4"
      >
        <.field :let={c} field={@form[:score]} label="Your visit">
          <.rating {c} clearable aria-labelledby={"#{c.id}-label"} />
        </.field>
        <.button type="submit" class="w-fit">Send</.button>
        <p :if={@sent} id={"#{@id}-sent"} role="status" class="text-sm font-medium">
          Sent: {@sent}
        </p>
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

func openRatingForm() Example { return &ratingForm{} }

type ratingForm struct {
	score string
	sent  string
	used  bool
}

func (r *ratingForm) handle(e *Event) {
	r.score = e.get("visit[score]")
	switch e.Name {
	case "validate":
		r.sent = ""
		r.used = moja.Used(e.Form, "visit[score]")
	case "save":
		r.used = true
		if r.score != "" {
			r.sent = r.score
		} else {
			r.sent = ""
		}
	}
}

templ (r *ratingForm) view() {
	{{
		field := ui.FieldProps{
			ID:    "visit_score",
			Name:  "visit[score]",
			Value: r.score,
			Label: "Your visit",
		}
	}}
	if r.used && r.score == "" {
		{{ field.Errors = []string{"can't be blank"} }}
	}
	<div id="example" class="w-full max-w-sm">
		<form
			id="example-form"
			{ moja.On("change", moja.Post("validate"))... }
			{ moja.On("submit", moja.Post("save"))... }
			class="grid gap-4"
		>
			@ui.Field(field) {
				@ui.Rating(ui.RatingProps{
					Control:   field.Control(),
					Clearable: true,
					Attrs:     templ.Attributes{"aria-labelledby": field.ID + "-label"},
				})
			}
			@ui.Button(ui.ButtonProps{Type: "submit", Class: "w-fit"}) {
				Send
			}
			if r.sent != "" {
				<p id="example-sent" role="status" class="text-sm font-medium">
					Sent: { r.sent }
				</p>
			}
		</form>
	</div>
}
```

### Sent on submit only

The value is sent when the form is submitted.

```elixir
defmodule MyAppWeb.RatingSubmit do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Rating

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, sent: nil)}

  @impl true
  def handle_event("send", %{"score" => score}, socket) do
    {:noreply, assign(socket, :sent, score)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id}>
      <form
        id={"#{@id}-form"}
        phx-submit="send"
        phx-target={@myself}
        class="flex flex-col items-start gap-4"
      >
        <.rating
          id={"#{@id}-score"}
          name="score"
          value={nil}
          clearable
          label="Your rating"
        />
        <.button type="submit" size="sm" class="max-sm:h-10">Send</.button>
        <p :if={@sent} id={"#{@id}-sent"} role="status" class="text-sm text-muted-foreground">
          Sent: {@sent}
        </p>
        <span class="sr-only" id={"#{@id}-tick"}>{@tick}</span>
      </form>
    </div>
    """
  end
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

func openRatingSubmit() Example { return &ratingSubmit{} }

type ratingSubmit struct {
	sent    string
	hasSent bool
	count   int
}

func (r *ratingSubmit) tick(n int) { r.count = n }

func (r *ratingSubmit) handle(e *Event) {
	if e.Name == "send" {
		r.sent = e.get("score")
		r.hasSent = true
	}
}

templ (r *ratingSubmit) view() {
	<div id="example">
		<form
			id="example-form"
			{ moja.On("submit", moja.Post("send"))... }
			class="flex flex-col items-start gap-4"
		>
			@ui.Rating(ui.RatingProps{
				Control:   ui.Control{ID: "example-score", Name: "score"},
				Clearable: true,
				Label:     "Your rating",
			})
			@ui.Button(ui.ButtonProps{Type: "submit", Size: "sm", Class: "max-sm:h-10"}) {
				Send
			}
			if r.hasSent {
				<p id="example-sent" role="status" class="text-sm text-muted-foreground">
					Sent: { r.sent }
				</p>
			}
			<span class="sr-only" id="example-tick">{ strconv.Itoa(r.count) }</span>
		</form>
	</div>
}
```

### Value set by the server

The server sets and clears the rating.

```elixir
defmodule MyAppWeb.RatingServerValue do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Rating

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, value: nil, changes: 0)}

  @impl true
  def handle_event("set", %{"score" => score}, socket) do
    {:noreply, assign(socket, :value, if(score == "", do: nil, else: score))}
  end

  def handle_event("changed", %{"score" => score}, socket) do
    {:noreply,
     assign(socket,
       value: if(score == "", do: nil, else: score),
       changes: socket.assigns.changes + 1
     )}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col gap-4">
      <form id={"#{@id}-form"} phx-change="changed" phx-target={@myself}>
        <.rating
          id={"#{@id}-score"}
          name="score"
          value={@value}
          clearable
          label="Your visit"
        />
      </form>
      <div class="flex flex-wrap gap-2">
        <.button
          variant="outline"
          size="sm"
          id={"#{@id}-set"}
          phx-click="set"
          phx-value-score="4"
          phx-target={@myself}
        >
          Set to 4
        </.button>
        <.button
          variant="outline"
          size="sm"
          id={"#{@id}-clear"}
          phx-click="set"
          phx-value-score=""
          phx-target={@myself}
        >
          Clear
        </.button>
      </div>
      <p class="text-sm text-muted-foreground">
        Value on the server:
        <span id={"#{@id}-value"} class="font-medium text-foreground">{@value}</span>
        <span id={"#{@id}-changes"} class="sr-only">{@changes}</span>
        <span id={"#{@id}-tick"} class="sr-only">{@tick}</span>
      </p>
    </div>
    """
  end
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

func openRatingServerValue() Example { return &ratingServerValue{} }

type ratingServerValue struct {
	value          string
	changes, count int
}

func (r *ratingServerValue) tick(n int) { r.count = n }

func (r *ratingServerValue) handle(e *Event) {
	switch e.Name {
	case "set":
		r.value = e.get("score")
	case "changed":
		r.value = e.get("score")
		r.changes++
	}
}

templ (r *ratingServerValue) view() {
	<div id="example" class="flex flex-col gap-4">
		<form id="example-form" { moja.On("change", moja.Post("changed"))... }>
			@ui.Rating(ui.RatingProps{
				Control:   ui.Control{ID: "example-score", Name: "score", Value: r.value},
				Clearable: true,
				Label:     "Your visit",
			})
		</form>
		<div class="flex flex-wrap gap-2">
			@ui.Button(ui.ButtonProps{
				Variant: "outline", Size: "sm", ID: "example-set",
				Attrs: moja.Attrs(moja.OnClick(moja.Post("set")), templ.Attributes{"phx-value-score": "4"}),
			}) {
				Set to 4
			}
			@ui.Button(ui.ButtonProps{
				Variant: "outline", Size: "sm", ID: "example-clear",
				Attrs: moja.Attrs(moja.OnClick(moja.Post("set")), templ.Attributes{"phx-value-score": ""}),
			}) {
				Clear
			}
		</div>
		<p class="text-sm text-muted-foreground">
			Value on the server:
			<span id="example-value" class="font-medium text-foreground">{ r.value }</span>
			<span id="example-changes" class="sr-only">{ strconv.Itoa(r.changes) }</span>
			<span id="example-tick" class="sr-only">{ strconv.Itoa(r.count) }</span>
		</p>
	</div>
}
```

### Hearts

Another icon in place of the star.

```elixir
defmodule MyAppWeb.RatingShapes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Rating

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid gap-1">
      <span class="text-sm font-medium">How much did you like it?</span>
      <.rating
        id={"#{@id}-heart"}
        name="heart"
        icon="heart"
        value={3}
        clearable
        label="How much did you like it?"
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ ratingShapes() {
	<div id="example" class="grid gap-1">
		<span class="text-sm font-medium">How much did you like it?</span>
		@ui.Rating(ui.RatingProps{
			Control:   ui.Control{ID: "example-heart", Name: "heart", Value: "3"},
			Icon:      "heart",
			Clearable: true,
			Label:     "How much did you like it?",
		})
	</div>
}
```

## About

Markup plus a colocated hook (`.Rating`), no UI SDK. The stars are native
radio buttons, so the browser does the keyboard, the form and the
right-to-left order; the hook only keeps the chosen star across patches.

    <.field :let={c} field={@form[:score]} label="Your rating">
      <.rating {c} clearable aria-labelledby={"#{c.id}-label"} />
    </.field>

    <.rating value={4.5} readonly label="Average" />

### Giving a rating

The stars run from 1 to `max` (default `5`), and the chosen star and the ones
before it are filled. With `clearable`, a button with a cross follows the
stars once one is chosen; it sets the value back to empty. A form always
receives the name, with `""` when nothing is chosen.

The chosen star stays after a server patch, also in a form that is sent on
submit only. It is replaced when the server's value has changed since the
last patch, and that sends no event.

### Showing a rating

With `readonly` it is a picture with a name, such as "Average: 4.5 out of 5".
The value is rounded to the nearest half star. With a `name`, the value is
still sent with the form.

A group that gives a rating needs a name: `label`, or `aria-labelledby`.

## API Reference

### `<.rating>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | Required to give a rating, unless `field` is given. Star ids derive from it. |
| `name` | `string` | `—` | The name the number is sent under. With `field`, it comes from it. |
| `value` | `any` | `—` | The rating: a number, a `Decimal` or text, or `nil`. With `field`, from it. |
| `field` | `Phoenix.HTML.FormField` | `—` | A form field, such as `@form[:score]`. Gives id, name, value and `aria-invalid`. |
| `max` | `integer` | `5` | The number of stars. |
| `readonly` | `boolean` | `false` | Shows the rating, in half stars. |
| `clearable` | `boolean` | `false` | Adds the button that takes the rating back. |
| `disabled` | `boolean` | `false` |  |
| `size` | `"default" \| "sm"` | `"default"` | The stars' size: `default` is 20 px, `sm` is 16 px. |
| `icon` | `string` | `"star"` | The shape: `star`, or another icon of one closed outline, such as `heart`. |
| `label` | `string` | `nil` | The accessible name. When giving a rating it may be `aria-labelledby` instead. |
| `class` | `any` | `nil` | Merged after the base classes, on the root. |
| `rest` | `global` | `—` | Spread on the root: `aria-*`, `phx-*`. |

## API Reference (Go)

### `ui.Rating`

`Rating(p RatingProps)`

Rating is a row of stars for giving or showing a rating.

| Field | Type | Description |
| --- | --- | --- |
| `Control.ID` | `string` | Control.ID is required when giving a rating. Star ids derive from it. |
| `Control.Name` | `string` | The name of the field in the form. |
| `Control.Value` | `string` | The value it shows. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Whether the value is wrong. |
| `Control.Disabled` | `bool` | Whether it is switched off. |
| `Max` | `int` | Max is the number of stars, 5 when 0. |
| `Readonly` | `bool` | Readonly shows the rating as a picture with half stars. |
| `Clearable` | `bool` | Clearable adds a button to clear the rating once one is chosen. |
| `Size` | `string` | default (20 px) or sm (16 px). |
| `Icon` | `string` | Icon is the shape, "star" by default. |
| `Label` | `string` | Label is the accessible name. When giving a rating, aria-labelledby in Attrs may be used instead. |
| `Class` | `string` | Merged after the base classes, on the root. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: Radio Group

| Key | Action |
| --- | --- |
| `Tab`, `Shift+Tab` | Moves focus to the chosen star (or the first), and out |
| `ArrowRight`, `ArrowDown` | Moves to the next star and chooses it |
| `ArrowLeft`, `ArrowUp` | Moves to the previous star and chooses it |
| `Space` | Chooses the focused star when none is chosen |
