# Date Input

A date typed by its parts, day first, with a calendar beside it when wanted.

```elixir
defmodule MyAppWeb.DateInputBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DateInput
  import MyAppWeb.Components.UI.Label

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xs gap-6">
      <div class="grid gap-2">
        <.label id={"#{@id}-birth-label"} for={"#{@id}-birth"}>
          Date of birth
        </.label>
        <.date_input id={"#{@id}-birth"} name="birth" value="1994-03-08" />
      </div>
      <div class="grid gap-2">
        <.label id={"#{@id}-issued-label"} for={"#{@id}-issued"}>
          Date of issue
        </.label>
        <.date_input id={"#{@id}-issued"} name="issued" />
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ dateInputBasic() {
	<div id="example" class="grid w-full max-w-xs gap-6">
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{ID: "example-birth-label", For: "example-birth"}) {
				Date of birth
			}
			@ui.DateInput(ui.DateInputProps{
				Control: ui.Control{ID: "example-birth", Name: "birth", Value: "1994-03-08"},
			})
		</div>
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{ID: "example-issued-label", For: "example-issued"}) {
				Date of issue
			}
			@ui.DateInput(ui.DateInputProps{
				Control: ui.Control{ID: "example-issued", Name: "issued"},
			})
		</div>
	</div>
}
```

## Installation

```bash
mix moja_ui.add date_input
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.date_input id="born" name="born" label="Date of birth" />
```

The value sent is an ISO date.

## Accessibility

Each part of the date is typed on its own and announced by name.

## Date input or date picker

Type with `date_input` when the date is known. Pick with `date_picker` when the weekday matters.

## Examples

### With a calendar

A typed field with a calendar beside it.

```elixir
defmodule MyAppWeb.DateInputCalendar do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DateInput
  import MyAppWeb.Components.UI.Label

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xs gap-2">
      <.label id={"#{@id}-travel-label"} for={"#{@id}-travel"}>
        Travel date
      </.label>
      <.date_input id={"#{@id}-travel"} name="travel" value="2026-12-22" calendar />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ dateInputCalendar() {
	<div id="example" class="grid w-full max-w-xs gap-2">
		@ui.Label(ui.LabelProps{ID: "example-travel-label", For: "example-travel"}) {
			Travel date
		}
		@ui.DateInput(ui.DateInputProps{
			Control:  ui.Control{ID: "example-travel", Name: "travel", Value: "2026-12-22"},
			Calendar: true,
		})
	</div>
}
```

### Within a range

Only dates within a range are accepted.

```elixir
defmodule MyAppWeb.DateInputBounds do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DateInput
  import MyAppWeb.Components.UI.Label

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xs gap-2">
      <.label id={"#{@id}-delivery-label"} for={"#{@id}-delivery"}>
        Delivery date
      </.label>
      <.date_input
        id={"#{@id}-delivery"}
        name="delivery"
        min="2027-01-04"
        max="2027-03-31"
        calendar
      />
      <p class="text-sm text-muted-foreground">
        From 4 January to 31 March 2027.
      </p>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ dateInputBounds() {
	<div id="example" class="grid w-full max-w-xs gap-2">
		@ui.Label(ui.LabelProps{ID: "example-delivery-label", For: "example-delivery"}) {
			Delivery date
		}
		@ui.DateInput(ui.DateInputProps{
			Control:  ui.Control{ID: "example-delivery", Name: "delivery"},
			Min:      "2027-01-04",
			Max:      "2027-03-31",
			Calendar: true,
		})
		<p class="text-sm text-muted-foreground">
			From 4 January to 31 March 2027.
		</p>
	</div>
}
```

### In a form

Submitted with a form and validated.

```elixir
defmodule MyAppWeb.DateInputForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DateInput
  import MyAppWeb.Components.UI.Field

  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{"on" => ""}, as: "booking") end)
     |> assign_new(:saved, fn -> nil end)}
  end

  def handle_event("validate", %{"booking" => params}, socket) do
    {:noreply, assign(socket, form: to_form(params, as: "booking", errors: errors(params)))}
  end

  def handle_event("save", %{"booking" => params}, socket) do
    # A submit counts the field as used, so its error shows.
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)

    case errors(params) do
      [] ->
        {:noreply, assign(socket, saved: params["on"], form: to_form(params, as: "booking"))}

      errors ->
        {:noreply,
         assign(socket, saved: nil, form: to_form(params, as: "booking", errors: errors))}
    end
  end

  defp errors(%{"on" => ""}), do: [on: {"can't be blank", []}]
  defp errors(_params), do: []

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs">
      <.form
        for={@form}
        id={"#{@id}-form"}
        phx-change="validate"
        phx-submit="save"
        phx-target={@myself}
        class="grid gap-6"
      >
        <.field
          :let={c}
          field={@form[:on]}
          label="Appointment date"
          description="The day you would like to come."
        >
          <.date_input {c} calendar />
        </.field>
        <.button type="submit" class="w-fit">Save</.button>
        <p :if={@saved} id={"#{@id}-saved"} role="status" class="text-sm font-medium">
          Saved: <span dir="ltr">{@saved}</span>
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

func openDateInputForm() Example { return &dateInputForm{} }

type dateInputForm struct {
	on    string
	saved string
	used  bool
}

func (d *dateInputForm) handle(e *Event) {
	d.on = e.get("booking[on]")
	switch e.Name {
	case "validate":
		d.used = moja.Used(e.Form, "booking[on]")
	case "save":
		d.used = true
		if d.on != "" {
			d.saved = d.on
		} else {
			d.saved = ""
		}
	}
}

templ (d *dateInputForm) view() {
	{{
		field := ui.FieldProps{
			ID:          "booking_on",
			Name:        "booking[on]",
			Value:       d.on,
			Label:       "Appointment date",
			Description: "The day you would like to come.",
		}
		if d.used && d.on == "" {
			field.Errors = []string{"can't be blank"}
		}
	}}
	<div id="example" class="w-full max-w-xs">
		<form
			id="example-form"
			{ moja.On("change", moja.Post("validate"))... }
			{ moja.On("submit", moja.Post("save"))... }
			class="grid gap-6"
		>
			@ui.Field(field) {
				@ui.DateInput(ui.DateInputProps{Control: field.Control(), Calendar: true})
			}
			@ui.Button(ui.ButtonProps{Type: "submit", Class: "w-fit"}) {
				Save
			}
			if d.saved != "" {
				<p id="example-saved" role="status" class="text-sm font-medium">
					Saved: <span dir="ltr">{ d.saved }</span>
				</p>
			}
		</form>
	</div>
}
```

### Value set by the server

The server sets the date.

```elixir
defmodule MyAppWeb.DateInputServerValue do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DateInput
  import MyAppWeb.Components.UI.Label

  def mount(socket), do: {:ok, assign(socket, tick: 0, value: nil, changes: 0)}

  def handle_event("set", %{"to" => value}, socket) do
    {:noreply, assign(socket, :value, if(value == "", do: nil, else: value))}
  end

  # phx-change on the form: the person's typing.
  def handle_event("changed", %{"date" => value}, socket) do
    {:noreply, assign(socket, value: value, changes: socket.assigns.changes + 1)}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-xs flex-col gap-4">
      <form id={"#{@id}-form"} phx-change="changed" phx-target={@myself} class="grid gap-2">
        <.label id={"#{@id}-date-label"} for={"#{@id}-date"}>
          Due date
        </.label>
        <.date_input id={"#{@id}-date"} name="date" value={@value} calendar />
      </form>
      <div class="flex flex-wrap gap-2">
        <.button
          variant="outline"
          size="sm"
          id={"#{@id}-set"}
          phx-click="set"
          phx-value-to="2027-02-15"
          phx-target={@myself}
        >
          Set a date
        </.button>
        <.button
          variant="outline"
          size="sm"
          id={"#{@id}-clear"}
          phx-click="set"
          phx-value-to=""
          phx-target={@myself}
        >
          Clear
        </.button>
      </div>
      <p class="text-sm text-muted-foreground">
        Value on the server:
        <span id={"#{@id}-value"} dir="ltr" class="font-medium text-foreground">{@value}</span>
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

func openDateInputServerValue() Example { return &dateInputServerValue{} }

type dateInputServerValue struct {
	value          string
	changes, count int
}

func (d *dateInputServerValue) tick(n int) { d.count = n }

func (d *dateInputServerValue) handle(e *Event) {
	switch e.Name {
	case "set":
		d.value = e.get("to")
	case "changed":
		d.value = e.get("date")
		d.changes++
	}
}

templ (d *dateInputServerValue) view() {
	<div id="example" class="flex w-full max-w-xs flex-col gap-4">
		<form id="example-form" { moja.On("change", moja.Post("changed"))... } class="grid gap-2">
			@ui.Label(ui.LabelProps{ID: "example-date-label", For: "example-date"}) {
				Due date
			}
			@ui.DateInput(ui.DateInputProps{
				Control:  ui.Control{ID: "example-date", Name: "date", Value: d.value},
				Calendar: true,
			})
		</form>
		<div class="flex flex-wrap gap-2">
			@ui.Button(ui.ButtonProps{
				Variant: "outline", Size: "sm", ID: "example-set",
				Attrs: moja.Attrs(moja.OnClick(moja.Post("set")), templ.Attributes{"phx-value-to": "2027-02-15"}),
			}) {
				Set a date
			}
			@ui.Button(ui.ButtonProps{
				Variant: "outline", Size: "sm", ID: "example-clear",
				Attrs: moja.Attrs(moja.OnClick(moja.Post("set")), templ.Attributes{"phx-value-to": ""}),
			}) {
				Clear
			}
		</div>
		<p class="text-sm text-muted-foreground">
			Value on the server:
			<span id="example-value" dir="ltr" class="font-medium text-foreground">{ d.value }</span>
			<span id="example-changes" class="sr-only">{ strconv.Itoa(d.changes) }</span>
			<span id="example-tick" class="sr-only">{ strconv.Itoa(d.count) }</span>
		</p>
	</div>
}
```

### Right to left

The label starts on the right.

```elixir
defmodule MyAppWeb.DateInputRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DateInput
  import MyAppWeb.Components.UI.Label

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="grid w-full max-w-xs gap-2 p-6">
      <.label for="date-input-rtl">Delivery date</.label>
      <.date_input
        id="date-input-rtl"
        name="date"
        value="2027-03-10"
        label="Delivery date"
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ dateInputRTL() {
	<div id="example" dir="rtl" class="grid w-full max-w-xs gap-2 p-6">
		@ui.Label(ui.LabelProps{For: "date-input-rtl"}) {
			Delivery date
		}
		@ui.DateInput(ui.DateInputProps{
			Control: ui.Control{ID: "date-input-rtl", Name: "date", Value: "2027-03-10"},
			Label:   "Delivery date",
		})
	</div>
}
```

## About

The parts are `time_input`'s (a colocated hook, APG spin buttons), and
`calendar` adds a button that opens `calendar` in a `popover`. The box is
`input`'s: `h-9`, `rounded-md`, a 1 px border.

    <.field :let={c} field={@form[:born_on]} label="Date of birth">
      <.date_input {c} calendar />
    </.field>

For a field that is only a calendar, use `date_picker`.

### The order of the parts

The order follows the page's language: the translated pattern
`"{day}/{month}/{year}"` puts the day first, and a translation may move the
three around. `order="mdy"` or `"ymd"` chooses it for one field.

### What the server receives

The value is the ISO date (`"2026-12-22"`), carried by an `<input hidden>`
with the field's name, so `phx-change` and submit receive it, and
`Phoenix.LiveViewTest`'s `form/3` can set it. A date that is unfinished, does
not exist, or is outside `min` and `max` is sent as `""`. The control then says
what is wrong under the box and marks itself invalid for the browser, so the
form is not submitted with it.

A date can also be pasted, as `"2026-12-22"` or day, month and year.

### Names

The box is a group named by `"<id>-label"` (the label `<.field>` renders, or
the `label` attribute, which is rendered visually hidden). The first part has
the `id` you give, so a `<label for>` focuses it. Each part is named "Day",
"Month" or "Year".

## API Reference

### `<.date_input>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | The id of the first part, so a `<label for>` focuses it. Required unless `field` is given. |
| `field` | `Phoenix.HTML.FormField` | `nil` | A form field (`@form[:born_on]`): gives the id, name, value and errors. |
| `name` | `string` | `nil` | The name the value is sent under. |
| `value` | `any` | `nil` | The date: `"2026-12-22"` or a `Date`; `nil` for none. |
| `min` | `any` | `nil` | The earliest date. |
| `max` | `any` | `nil` | The latest date. |
| `order` | `nil \| "dmy" \| "mdy" \| "ymd"` | `nil` | The order of the parts. Defaults to the page language's, day first. |
| `calendar` | `boolean` | `false` | Adds a button that opens a calendar. |
| `caption` | `"label" \| "dropdown"` | `"dropdown"` | The calendar's caption, as on `calendar`. |
| `size` | `"default" \| "sm"` | `"default"` |  |
| `disabled` | `boolean` | `false` |  |
| `required` | `boolean` | `false` |  |
| `label` | `string` | `nil` | The group's name when no `<.field>` or visible label names it. Not shown. |
| `class` | `any` | `nil` | Merged into the classes of the box. |
| `rest` | `global` | `—` | Spread on the wrapper, except `aria-describedby` and `aria-invalid`. |

## API Reference (Go)

### `ui.DateInput`

`DateInput(p DateInputProps)`

DateInput is a date field made of spin-button parts for day, month and year.

| Field | Type | Description |
| --- | --- | --- |
| `Control.ID` | `string` | Control.ID is the id of the first part, so a Label's For focuses it. |
| `Control.Name` | `string` | The name of the field in the form. |
| `Control.Value` | `string` | The value it shows. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Whether the value is wrong. |
| `Control.Disabled` | `bool` | Whether it is switched off. |
| `Min` | `string` | Min and Max bound the date ("YYYY-MM-DD"). |
| `Max` | `string` | The latest date. |
| `Order` | `string` | Order sets the part order: "dmy", "mdy" or "ymd". Empty follows the locale. |
| `Calendar` | `bool` | Calendar adds a button beside the parts that opens a calendar popover. |
| `Caption` | `string` | Caption is the calendar's caption: "dropdown" (default) or "label". |
| `Size` | `string` | default (h-9) or sm (h-8). |
| `Required` | `bool` |  |
| `Label` | `string` | Label is the group's name when no Field or visible Label names it. |
| `Class` | `string` | Class goes to the box, Attrs to the wrapper (except aria-describedby and aria-invalid). |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: Spin Button

| Key | Action |
| --- | --- |
| `ArrowUp`, `ArrowDown` | Raises or lowers the part by one, going round at the end |
| `ArrowLeft`, `ArrowRight` | Moves to the previous or the next part |
| `Home`, `End` | Sets the part to its lowest or highest value |
| `0` to `9` | Types the part, and moves on when it is complete |
| `/` | Moves to the next part |
| `Backspace` | Removes the last digit; in an empty part, moves to the previous one |
| `Delete` | Empties the part |
| `Enter`, `Space` | On the calendar button: opens the calendar; on a day: chooses it |
| `Escape` | Closes the calendar and returns focus to its button |
