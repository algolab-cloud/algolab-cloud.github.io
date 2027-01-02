# Date Picker

A field that opens a calendar in a popup to choose a date, a range of dates or a date and time.

```elixir
defmodule MyAppWeb.DatePickerBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DatePicker

  def mount(socket), do: {:ok, assign(socket, tick: 0, value: nil, changes: 0)}

  def handle_event("changed", %{"value" => value}, socket) do
    {:noreply, assign(socket, value: value, changes: socket.assigns.changes + 1)}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4 p-6">
      <.date_picker
        id="date-picker-basic"
        name="due"
        value={@value}
        label="Due date"
        on_change="changed"
        target={@myself}
        class="w-[240px]"
      />
      <span id="date-picker-basic-value" class="sr-only">{@value}</span>
      <span id="date-picker-basic-changes" class="sr-only">{@changes}</span>
      <span id="date-picker-basic-tick" class="sr-only">{@tick}</span>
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

func openDatePickerBasic() Example { return &datePickerBasic{} }

type datePickerBasic struct {
	value          string
	changes, count int
}

func (d *datePickerBasic) tick(n int) { d.count = n }

func (d *datePickerBasic) handle(e *Event) {
	if e.Name == "changed" {
		d.value = e.get("value")
		d.changes++
	}
}

templ (d *datePickerBasic) view() {
	<div id="example" class="flex flex-col items-start gap-4 p-6">
		@ui.DatePicker(ui.DatePickerProps{
			Control:  ui.Control{ID: "date-picker-basic", Name: "due", Value: d.value},
			Label:    "Due date",
			OnChange: moja.Post("changed"),
			Class:    "w-[240px]",
		})
		<span id="date-picker-basic-value" class="sr-only">{ d.value }</span>
		<span id="date-picker-basic-changes" class="sr-only">{ strconv.Itoa(d.changes) }</span>
		<span id="date-picker-basic-tick" class="sr-only">{ strconv.Itoa(d.count) }</span>
	</div>
}
```

## Installation

```bash
mix moja_ui.add date_picker
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.date_picker id="due" name="due" label="Due date" />
```

Add `:preset` slots for common choices.

## Range

```heex
<.date_picker id="stay" name="stay" mode="range" periods={~w(this_month last_month)} label="Stay" />
```

The form sends `stay[from]` and `stay[to]`. With a changeset, give each end its own field: `field={@form[:starts_on]} end_field={@form[:ends_on]}`. The popup closes once the last day is chosen.

## Date and time

```heex
<.date_picker id="at" name="at" time label="Delivery" />
```

The value is `"2026-10-16T14:30"`, which a `:naive_datetime` field takes as it is.

## Composition

```text
date_picker
└─ :preset
```

## Accessibility

Give it a `label`; the button reads the chosen date.

## Examples

### Range

A first and a last day from two months. The popup closes when the last day is chosen.

```elixir
defmodule MyAppWeb.DatePickerRange do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DatePicker

  def mount(socket), do: {:ok, assign(socket, tick: 0, value: {~D[2026-10-12], ~D[2026-10-16]})}

  def handle_event("changed", %{"value" => value}, socket),
    do: {:noreply, assign(socket, :value, value)}

  def handle_event("extend", _params, socket),
    do: {:noreply, assign(socket, :value, {~D[2026-10-12], ~D[2026-11-02]})}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4 p-6" data-tick={@tick}>
      <div class="flex flex-wrap items-center gap-2">
        <.date_picker
          id="date-picker-range"
          mode="range"
          name="stay"
          value={@value}
          label="Dates of the stay"
          on_change="changed"
          target={@myself}
          class="w-[280px]"
        />
        <.button
          id="date-picker-range-extend"
          variant="outline"
          phx-click="extend"
          phx-target={@myself}
        >
          Stay until November 2
        </.button>
      </div>
      <span id="date-picker-range-value" class="sr-only">{inspect(@value)}</span>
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
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDatePickerRange() Example {
	return &datePickerRange{
		values:  []string{"2026-10-12", "2026-10-16"},
		display: "{~D[2026-10-12], ~D[2026-10-16]}",
	}
}

type datePickerRange struct {
	values  []string
	display string
	count   int
}

func (d *datePickerRange) tick(n int) { d.count = n }

func (d *datePickerRange) handle(e *Event) {
	switch e.Name {
	case "changed":
		if pair := e.all("value"); len(pair) == 2 {
			d.values = pair
			d.display = fmt.Sprintf("[%q, %q]", pair[0], pair[1])
		} else {
			d.values = nil
			d.display = "nil"
		}
	case "extend":
		d.values = []string{"2026-10-12", "2026-11-02"}
		d.display = "{~D[2026-10-12], ~D[2026-11-02]}"
	}
}

templ (d *datePickerRange) view() {
	<div id="example" class="flex flex-col items-start gap-4 p-6" data-tick={ strconv.Itoa(d.count) }>
		<div class="flex flex-wrap items-center gap-2">
			@ui.DatePicker(ui.DatePickerProps{
				Control:  ui.Control{ID: "date-picker-range", Name: "stay"},
				Mode:     "range",
				Values:   d.values,
				Label:    "Dates of the stay",
				OnChange: moja.Post("changed"),
				Class:    "w-[280px]",
			})
			@ui.Button(ui.ButtonProps{
				ID:      "date-picker-range-extend",
				Variant: "outline",
				Attrs:   moja.OnClick(moja.Post("extend")),
			}) {
				Stay until November 2
			}
		</div>
		<span id="date-picker-range-value" class="sr-only">{ d.display }</span>
	</div>
}
```

### Ready-made periods

The periods a report asks for most, counted from today, with one of your own at the end.

```elixir
defmodule MyAppWeb.DatePickerPeriods do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DatePicker

  def mount(socket), do: {:ok, assign(socket, tick: 0, value: nil)}

  def handle_event("changed", %{"value" => value}, socket),
    do: {:noreply, assign(socket, :value, value)}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4 p-6">
      <.date_picker
        id="date-picker-periods"
        mode="range"
        name="period"
        value={@value}
        label="Report period"
        periods={~w(today last_7_days last_30_days this_month last_month this_year)}
        today="2026-10-16"
        on_change="changed"
        target={@myself}
        class="w-[280px]"
      >
        <:preset value={{~D[2026-07-01], ~D[2026-09-30]}}>
          Third quarter
        </:preset>
      </.date_picker>
      <span id="date-picker-periods-value" class="sr-only">{inspect(@value)}</span>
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

func openDatePickerPeriods() Example { return &datePickerPeriods{} }

type datePickerPeriods struct {
	values  []string
	display string
}

func (d *datePickerPeriods) handle(e *Event) {
	if e.Name == "changed" {
		if pair := e.all("value"); len(pair) == 2 {
			d.values = pair
			d.display = fmt.Sprintf("[%q, %q]", pair[0], pair[1])
		} else {
			d.values = nil
			d.display = "nil"
		}
	}
}

templ (d *datePickerPeriods) view() {
	{{
		display := d.display
		if display == "" {
			display = "nil"
		}
	}}
	<div id="example" class="flex flex-col items-start gap-4 p-6">
		@ui.DatePicker(ui.DatePickerProps{
			Control:  ui.Control{ID: "date-picker-periods", Name: "period"},
			Mode:     "range",
			Values:   d.values,
			Label:    "Report period",
			Periods:  []string{"today", "last_7_days", "last_30_days", "this_month", "last_month", "this_year"},
			Today:    "2026-10-16",
			OnChange: moja.Post("changed"),
			Class:    "w-[280px]",
			Presets: []ui.DatePickerPreset{
				{Values: []string{"2026-07-01", "2026-09-30"}, Content: datePickerText("Third quarter")},
			},
		})
		<span id="date-picker-periods-value" class="sr-only">{ display }</span>
	</div>
}

templ datePickerText(s string) {
	{ s }
}
```

### With presets

Shortcuts for the common choices.

```elixir
defmodule MyAppWeb.DatePickerPresets do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DatePicker

  def mount(socket), do: {:ok, assign(socket, tick: 0, value: nil)}

  def handle_event("changed", %{"value" => value}, socket) do
    {:noreply, assign(socket, :value, value)}
  end

  def render(assigns) do
    assigns = assign(assigns, :today, Date.utc_today())

    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4 p-6">
      <.date_picker
        id="date-picker-presets"
        name="due"
        value={@value}
        label="Due date"
        show_today
        on_change="changed"
        target={@myself}
        class="w-[240px]"
      >
        <:preset value={Date.add(@today, 1)}>Tomorrow</:preset>
        <:preset value={Date.add(@today, 3)}>In 3 days</:preset>
        <:preset value={Date.add(@today, 7)}>In a week</:preset>
      </.date_picker>
      <span id="date-picker-presets-value" class="sr-only">{@value}</span>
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

func openDatePickerPresets() Example { return &datePickerPresets{} }

type datePickerPresets struct {
	value string
}

func (d *datePickerPresets) handle(e *Event) {
	if e.Name == "changed" {
		d.value = e.get("value")
	}
}

templ (d *datePickerPresets) view() {
	{{ today := moja.Now(ctx) }}
	<div id="example" class="flex flex-col items-start gap-4 p-6">
		@ui.DatePicker(ui.DatePickerProps{
			Control:   ui.Control{ID: "date-picker-presets", Name: "due", Value: d.value},
			Label:     "Due date",
			ShowToday: true,
			OnChange:  moja.Post("changed"),
			Class:     "w-[240px]",
			Presets: []ui.DatePickerPreset{
				{Value: today.AddDate(0, 0, 1).Format("2006-01-02"), Content: datePickerText("Tomorrow")},
				{Value: today.AddDate(0, 0, 3).Format("2006-01-02"), Content: datePickerText("In 3 days")},
				{Value: today.AddDate(0, 0, 7).Format("2006-01-02"), Content: datePickerText("In a week")},
			},
		})
		<span id="date-picker-presets-value" class="sr-only">{ d.value }</span>
	</div>
}

templ datePickerText(s string) {
	{ s }
}
```

### Month and year lists

Month and year lists for dates far back.

```elixir
defmodule MyAppWeb.DatePickerBirthday do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DatePicker

  def mount(socket), do: {:ok, assign(socket, tick: 0, value: nil, changes: 0)}

  def handle_event("changed", %{"born_on" => value}, socket),
    do: {:noreply, socket |> assign(:value, value) |> update(:changes, &(&1 + 1))}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4 p-6">
      <form id="birthday-lists-form" phx-change="changed" phx-target={@myself}>
        <.date_picker
          id="birthday"
          name="born_on"
          value={@value}
          min="1925-03-10"
          max="2008-10-16"
          caption="dropdown"
          label="Date of birth"
          class="w-[240px]"
        />
      </form>
      <p id="birthday-changes" class="text-sm text-muted-foreground">{@changes}</p>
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

func openDatePickerBirthday() Example { return &datePickerBirthday{} }

type datePickerBirthday struct {
	value   string
	changes int
}

func (d *datePickerBirthday) handle(e *Event) {
	if e.Name == "changed" {
		d.value = e.get("born_on")
		d.changes++
	}
}

templ (d *datePickerBirthday) view() {
	<div id="example" class="flex flex-col items-start gap-4 p-6">
		<form id="birthday-lists-form" { moja.On("change", moja.Post("changed"))... }>
			@ui.DatePicker(ui.DatePickerProps{
				Control: ui.Control{ID: "birthday", Name: "born_on", Value: d.value},
				Min:     "1925-03-10",
				Max:     "2008-10-16",
				Caption: "dropdown",
				Label:   "Date of birth",
				Class:   "w-[240px]",
			})
		</form>
		<p id="birthday-changes" class="text-sm text-muted-foreground">{ strconv.Itoa(d.changes) }</p>
	</div>
}
```

### Two pickers that limit each other

The end cannot be before the start.

```elixir
defmodule MyAppWeb.DatePickerLinked do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DatePicker

  def mount(socket), do: {:ok, assign(socket, tick: 0, from: "2026-10-05", to: "2026-10-25")}

  def handle_event("range", %{"start" => from, "end" => to}, socket),
    do: {:noreply, assign(socket, from: date(from), to: date(to))}

  def handle_event("move", _params, socket), do: {:noreply, assign(socket, :from, "2026-10-20")}

  # What a form sends need not be a date.
  defp date(value) do
    case Date.from_iso8601(value) do
      {:ok, _date} -> value
      {:error, _} -> nil
    end
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4 p-6">
      <form id="linked-form" phx-change="range" phx-target={@myself} class="flex flex-wrap gap-2">
        <.date_picker
          id="linked-start"
          name="start"
          value={@from}
          max={@to}
          label="From"
          class="w-[240px]"
        />
        <.date_picker
          id="linked-end"
          name="end"
          value={@to}
          min={@from}
          label="To"
          class="w-[240px]"
        />
      </form>
      <.button
        variant="outline"
        size="sm"
        id="linked-move"
        phx-click="move"
        phx-target={@myself}
      >
        Start on October 20
      </.button>
      <p id="linked-state" data-tick={@tick} class="text-sm text-muted-foreground">{@from} {@to}</p>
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
	"time"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDatePickerLinked() Example { return &datePickerLinked{from: "2026-10-05", to: "2026-10-25"} }

type datePickerLinked struct {
	from, to string
	count    int
}

func (d *datePickerLinked) tick(n int) { d.count = n }

func (d *datePickerLinked) handle(e *Event) {
	switch e.Name {
	case "range":
		d.from = datePickerValidISO(e.get("start"))
		d.to = datePickerValidISO(e.get("end"))
	case "move":
		d.from = "2026-10-20"
	}
}

templ (d *datePickerLinked) view() {
	<div id="example" class="flex flex-col items-start gap-4 p-6">
		<form id="linked-form" { moja.On("change", moja.Post("range"))... } class="flex flex-wrap gap-2">
			@ui.DatePicker(ui.DatePickerProps{
				Control: ui.Control{ID: "linked-start", Name: "start", Value: d.from},
				Max:     d.to,
				Label:   "From",
				Class:   "w-[240px]",
			})
			@ui.DatePicker(ui.DatePickerProps{
				Control: ui.Control{ID: "linked-end", Name: "end", Value: d.to},
				Min:     d.from,
				Label:   "To",
				Class:   "w-[240px]",
			})
		</form>
		@ui.Button(ui.ButtonProps{
			Variant: "outline", Size: "sm", ID: "linked-move",
			Attrs: moja.OnClick(moja.Post("move")),
		}) {
			Start on October 20
		}
		<p id="linked-state" data-tick={ strconv.Itoa(d.count) } class="text-sm text-muted-foreground">{ d.from } { d.to }</p>
	</div>
}

func datePickerValidISO(s string) string {
	if _, err := time.Parse("2006-01-02", s); err == nil && len(s) == 10 {
		return s
	}
	return ""
}
```

### Date and time

One value for the day and the time, as a NaiveDateTime takes it.

```elixir
defmodule MyAppWeb.DatePickerDateTime do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DatePicker
  import MyAppWeb.Components.UI.Field

  def mount(socket), do: {:ok, assign(socket, tick: 0, value: "2026-10-16T14:30")}

  def handle_event("changed", %{"value" => value}, socket),
    do: {:noreply, assign(socket, :value, value)}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4 p-6">
      <.field :let={c} id="date-picker-time" name="at" label="Delivery">
        <.date_picker
          {c}
          time
          value={@value}
          on_change="changed"
          target={@myself}
          class="w-[260px]"
        />
      </.field>
      <p class="text-sm text-muted-foreground">
        Sent to the server:
        <code id="date-picker-time-value" class="font-mono text-foreground">{@value}</code>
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
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDatePickerDateTime() Example { return &datePickerDateTime{value: "2026-10-16T14:30"} }

type datePickerDateTime struct {
	value string
}

func (d *datePickerDateTime) handle(e *Event) {
	if e.Name == "changed" {
		d.value = e.get("value")
	}
}

templ (d *datePickerDateTime) view() {
	{{
		field := ui.FieldProps{
			ID:    "date-picker-time",
			Name:  "at",
			Label: "Delivery",
		}
	}}
	<div id="example" class="flex flex-col items-start gap-4 p-6">
		@ui.Field(field) {
			@ui.DatePicker(ui.DatePickerProps{
				Control:  ui.Control{ID: field.Control().ID, Name: field.Control().Name, Value: d.value, Invalid: field.Control().Invalid, DescribedBy: field.Control().DescribedBy},
				Time:     true,
				OnChange: moja.Post("changed"),
				Class:    "w-[260px]",
			})
		}
		<p class="text-sm text-muted-foreground">
			Sent to the server:
			<code id="date-picker-time-value" class="font-mono text-foreground">{ d.value }</code>
		</p>
	</div>
}
```

### In a form

Inside a form, with validation.

```elixir
defmodule MyAppWeb.DatePickerForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DatePicker
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  def mount(socket) do
    {:ok, assign(socket, tick: 0, form: person_form(%{}))}
  end

  def handle_event("validate", %{"person" => params}, socket) do
    {:noreply, assign(socket, :form, person_form(params))}
  end

  def handle_event("save", %{"person" => params}, socket) do
    {:noreply, assign(socket, :form, person_form(params))}
  end

  # "can't be blank" from the host's `errors` domain, as Ecto would give it.
  # The params keep LiveView's `_unused_` keys, so the field shows the error
  # only once the date picker was used or the form submitted.
  defp person_form(params) do
    errors =
      if params != %{} and params["birthday"] in [nil, ""],
        do: [birthday: {"can't be blank", [validation: :required]}],
        else: []

    to_form(params, as: :person, errors: errors)
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.form
        for={@form}
        id="birthday-form"
        phx-change="validate"
        phx-submit="save"
        phx-target={@myself}
        class="grid w-full max-w-sm gap-6"
      >
        <.field :let={c} field={@form[:name]} label="Name">
          <.input {c} placeholder="Your name" />
        </.field>
        <.field
          :let={c}
          field={@form[:birthday]}
          label="Date of birth"
          description="Your date of birth is used to calculate your age."
        >
          <.date_picker {c} max={~D[2026-12-31]} />
        </.field>
        <div>
          <.button type="submit" id="birthday-save">Save</.button>
        </div>
        <p class="text-sm text-muted-foreground">
          Date on the server:
          <span id="birthday-chosen" class="font-medium text-foreground">
            {@form[:birthday].value}
          </span>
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
	"net/url"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDatePickerForm() Example { return &datePickerForm{} }

type datePickerForm struct {
	name     string
	birthday string
	form     url.Values
	showErr  bool
}

func (d *datePickerForm) handle(e *Event) {
	d.name = e.get("person[name]")
	d.birthday = e.get("person[birthday]")
	d.form = e.Form
	switch e.Name {
	case "validate":
		d.showErr = moja.Used(e.Form, "person[birthday]") && d.birthday == ""
	case "save":
		d.showErr = d.birthday == ""
	}
}

templ (d *datePickerForm) view() {
	{{
		nameField := ui.FieldProps{
			ID:    "person_name",
			Name:  "person[name]",
			Value: d.name,
			Label: "Name",
		}
		bdayField := ui.FieldProps{
			ID:          "person_birthday",
			Name:        "person[birthday]",
			Value:       d.birthday,
			Label:       "Date of birth",
			Description: "Your date of birth is used to calculate your age.",
		}
		if d.showErr {
			bdayField.Errors = []string{"can't be blank"}
		}
	}}
	<div id="example" class="p-6">
		<form
			id="birthday-form"
			{ moja.On("change", moja.Post("validate"))... }
			{ moja.On("submit", moja.Post("save"))... }
			class="grid w-full max-w-sm gap-6"
		>
			@ui.Field(nameField) {
				@ui.Input(ui.InputProps{Control: nameField.Control(), Attrs: templ.Attributes{"placeholder": "Your name"}})
			}
			@ui.Field(bdayField) {
				@ui.DatePicker(ui.DatePickerProps{Control: bdayField.Control(), Max: "2026-12-31"})
			}
			<div>
				@ui.Button(ui.ButtonProps{Type: "submit", ID: "birthday-save"}) {
					Save
				}
			</div>
			<p class="text-sm text-muted-foreground">
				Date on the server:
				<span id="birthday-chosen" class="font-medium text-foreground">
					{ d.birthday }
				</span>
			</p>
		</form>
	</div>
}
```

### Range in a form

The first and the last day are two fields of the form.

```elixir
defmodule MyAppWeb.DatePickerRangeForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DatePicker
  import MyAppWeb.Components.UI.Field

  def mount(socket), do: {:ok, assign(socket, tick: 0, form: form(%{}, nil), saved: nil)}

  def handle_event("validate", %{"leave" => params}, socket),
    do: {:noreply, assign(socket, form: form(params, :validate), saved: nil)}

  def handle_event("save", %{"leave" => params}, socket) do
    form = form(params, :validate)
    saved = if form.errors == [], do: {params["starts_on"], params["ends_on"]}
    {:noreply, assign(socket, form: form, saved: saved)}
  end

  defp form(params, action) do
    errors =
      if action && params["starts_on"] in [nil, ""],
        do: [starts_on: {"Choose the days you are away.", []}],
        else: []

    to_form(params, as: :leave, errors: errors)
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.form
        for={@form}
        id="range-form"
        phx-change="validate"
        phx-submit="save"
        phx-target={@myself}
        class="flex w-full max-w-sm flex-col gap-6"
      >
        <.field
          :let={c}
          field={@form[:starts_on]}
          label="Leave"
          description="At most 21 days at a time."
        >
          <.date_picker {c} mode="range" end_field={@form[:ends_on]} max_days={21} />
        </.field>
        <.button type="submit" id="range-form-save" class="self-start">
          Ask for leave
        </.button>
        <p :if={@saved} id="range-form-saved" role="status" class="text-sm text-muted-foreground">
          {elem(@saved, 0)} – {elem(@saved, 1)}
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

func openDatePickerRangeForm() Example { return &datePickerRangeForm{} }

type datePickerRangeForm struct {
	from, to  string
	savedFrom string
	savedTo   string
	hasSaved  bool
	showError bool
}

func (d *datePickerRangeForm) handle(e *Event) {
	d.from = e.get("leave[starts_on]")
	d.to = e.get("leave[ends_on]")
	switch e.Name {
	case "validate":
		d.hasSaved = false
		d.showError = moja.Used(e.Form, "leave[starts_on]") && d.from == ""
	case "save":
		d.showError = d.from == ""
		if !d.showError {
			d.savedFrom, d.savedTo, d.hasSaved = d.from, d.to, true
		} else {
			d.hasSaved = false
		}
	}
}

templ (d *datePickerRangeForm) view() {
	{{
		field := ui.FieldProps{
			ID:          "leave_starts_on",
			Name:        "leave[starts_on]",
			Value:       d.from,
			Label:       "Leave",
			Description: "At most 21 days at a time.",
		}
		if d.showError {
			field.Errors = []string{"Choose the days you are away."}
		}
		var vals []string
		if d.from != "" && d.to != "" {
			vals = []string{d.from, d.to}
		}
	}}
	<div id="example" class="p-6">
		<form
			id="range-form"
			{ moja.On("change", moja.Post("validate"))... }
			{ moja.On("submit", moja.Post("save"))... }
			class="flex w-full max-w-sm flex-col gap-6"
		>
			@ui.Field(field) {
				@ui.DatePicker(ui.DatePickerProps{
					Control: field.Control(),
					Mode:    "range",
					EndName: "leave[ends_on]",
					Values:  vals,
					MaxDays: new(21),
				})
			}
			@ui.Button(ui.ButtonProps{Type: "submit", ID: "range-form-save", Class: "self-start"}) {
				Ask for leave
			}
			if d.hasSaved {
				<p id="range-form-saved" role="status" class="text-sm text-muted-foreground">
					{ d.savedFrom } – { d.savedTo }
				</p>
			}
		</form>
	</div>
}
```

### Value set by the server

The server sets the date.

```elixir
defmodule MyAppWeb.DatePickerServerValue do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DatePicker

  def mount(socket), do: {:ok, assign(socket, tick: 0, value: "2026-10-16", changes: 0)}

  def handle_event("set", %{"date" => value}, socket) do
    {:noreply, assign(socket, :value, if(value == "", do: nil, else: value))}
  end

  # on_change: the person's choice.
  def handle_event("changed", %{"value" => value}, socket) do
    {:noreply, assign(socket, value: value, changes: socket.assigns.changes + 1)}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4 p-6">
      <.date_picker
        id="date-picker-server"
        name="due"
        value={@value}
        label="Due date"
        on_change="changed"
        target={@myself}
        class="w-[240px]"
      />
      <div class="flex flex-wrap gap-2">
        <.button
          variant="outline"
          size="sm"
          id="date-picker-server-set"
          phx-click="set"
          phx-value-date="2026-10-31"
          phx-target={@myself}
        >
          Choose October 31
        </.button>
        <.button
          variant="outline"
          size="sm"
          id="date-picker-server-december"
          phx-click="set"
          phx-value-date="2026-12-05"
          phx-target={@myself}
        >
          Choose December 5
        </.button>
        <.button
          variant="outline"
          size="sm"
          id="date-picker-server-clear"
          phx-click="set"
          phx-value-date=""
          phx-target={@myself}
        >
          Clear
        </.button>
      </div>
      <p class="text-sm text-muted-foreground">
        Value on the server:
        <span id="date-picker-server-value" class="font-medium text-foreground">{@value}</span>
        <span id="date-picker-server-changes" class="sr-only">{@changes}</span>
        <span id="date-picker-server-tick" class="sr-only">{@tick}</span>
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

func openDatePickerServerValue() Example { return &datePickerServerValue{value: "2026-10-16"} }

type datePickerServerValue struct {
	value          string
	changes, count int
}

func (d *datePickerServerValue) tick(n int) { d.count = n }

func (d *datePickerServerValue) handle(e *Event) {
	switch e.Name {
	case "set":
		d.value = e.get("date")
	case "changed":
		d.value = e.get("value")
		d.changes++
	}
}

templ (d *datePickerServerValue) view() {
	<div id="example" class="flex flex-col items-start gap-4 p-6">
		@ui.DatePicker(ui.DatePickerProps{
			Control:  ui.Control{ID: "date-picker-server", Name: "due", Value: d.value},
			Label:    "Due date",
			OnChange: moja.Post("changed"),
			Class:    "w-[240px]",
		})
		<div class="flex flex-wrap gap-2">
			@ui.Button(ui.ButtonProps{
				Variant: "outline", Size: "sm", ID: "date-picker-server-set",
				Attrs: moja.Attrs(moja.OnClick(moja.Post("set")), templ.Attributes{"phx-value-date": "2026-10-31"}),
			}) {
				Choose October 31
			}
			@ui.Button(ui.ButtonProps{
				Variant: "outline", Size: "sm", ID: "date-picker-server-december",
				Attrs: moja.Attrs(moja.OnClick(moja.Post("set")), templ.Attributes{"phx-value-date": "2026-12-05"}),
			}) {
				Choose December 5
			}
			@ui.Button(ui.ButtonProps{
				Variant: "outline", Size: "sm", ID: "date-picker-server-clear",
				Attrs: moja.Attrs(moja.OnClick(moja.Post("set")), templ.Attributes{"phx-value-date": ""}),
			}) {
				Clear
			}
		</div>
		<p class="text-sm text-muted-foreground">
			Value on the server:
			<span id="date-picker-server-value" class="font-medium text-foreground">{ d.value }</span>
			<span id="date-picker-server-changes" class="sr-only">{ strconv.Itoa(d.changes) }</span>
			<span id="date-picker-server-tick" class="sr-only">{ strconv.Itoa(d.count) }</span>
		</p>
	</div>
}
```

### Right to left

The calendar and its button follow the direction.

```elixir
defmodule MyAppWeb.DatePickerRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DatePicker

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="flex justify-center p-6">
      <.date_picker
        id="date-picker-rtl"
        name="due"
        value="2027-03-10"
        label="Due date"
        class="w-60"
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ datePickerRTL() {
	<div id="example" dir="rtl" class="flex justify-center p-6">
		@ui.DatePicker(ui.DatePickerProps{
			Control: ui.Control{ID: "date-picker-rtl", Name: "due", Value: "2027-03-10"},
			Label:   "Due date",
			Class:   "w-60",
		})
	</div>
}
```

## About

shadcn/ui's date picker is a popover around a calendar, and so is this one: UI
SDK's `ui-popover` (the popup, Escape, a press outside, focus return) around
UI SDK's `ui-calendar` (the grid and its keys), with the calendar's classes
and names from `calendar`.

    <.date_picker id="due" name="due" value={@due} />

In a form, pass `field={@form[:due]}`, or spread what `field` yields:

    <.field :let={c} field={@form[:due]} label="Due date">
      <.date_picker {c} />
    </.field>

The value is an ISO date string (`"2026-10-16"`). It is carried by an
`<input hidden>` with the field's name, so `phx-change` and submit receive
it with no hook, and `Phoenix.LiveViewTest`'s `form/3` can set it like any
other field. Choosing a date sends an `input` event from that input. With
`on_change`, the server is also sent `%{"id" => id, "value" => value}`.

The trigger has the box of an `input` (`h-9 rounded-md border`, the same
width and padding), shows the chosen date in the page's language
("16 Oktoba 2026") or the placeholder, and draws Lucide `calendar`. The
popup opens under it, start-aligned, 4 px away. The trigger has the `id`
you give. Its accessible name is the field's label followed by what it
shows ("Due date, 16 October 2026"), through `aria-labelledby` on
`"<id>-label"` (the `label` of `field`, or the `label` attribute, rendered
visually hidden) and `"<id>-text"`, so the visible text is always part of
the name.

The server owns the value. A new `value` reaches the open page through
`data-moja-value` and is not sent back. The inside is rendered once and then
left to UI SDK (`phx-update="ignore"`); the bounds reach it the same way as
the value. When the placeholder, the errors or the presets change, the
wrapper's id changes with them and the picker mounts again.

### Presets

`show_today` adds a "Today" button above the calendar (today in the
browser). Each `:preset` slot adds a button for a date of your own:

    <.date_picker id="due" name="due" show_today>
      <:preset value={Date.add(Date.utc_today(), 7)}>In a week</:preset>
    </.date_picker>

### A range

`mode="range"` chooses a first and a last day, on two months side by side:

    <.date_picker id="stay" mode="range" name="stay" value={{~D[2026-10-12], ~D[2026-10-16]}} />

The popup closes when the last day is chosen, and the server hears once. The
form sends `stay[from]` and `stay[to]`; `end_field` or `end_name` gives the
last day a field of its own, and the name you gave stays the first day's.
`on_change` receives `["2026-10-12", "2026-10-16"]`. `value` takes what the
calendar's range takes, a map with `from` and `to` among them.

`periods` adds ready-made ones beside the calendar, counted from today in the
browser: `today`, `yesterday`, `last_7_days`, `last_30_days`, `this_month`,
`last_month`, `this_year`. Their names are translated. A `:preset` of your own
takes a range as its value.

### A date with a time

`time` puts a time field under the calendar. The value is then a date and a
time, `"2026-10-16T14:30"`, as a `NaiveDateTime` or an `Ecto` field of that
type takes it. The popup stays open after a day is chosen, and its Close button
closes it. `default_time` is the time a first chosen day gets.

For a date years away, such as a date of birth, `caption="dropdown"` adds a
list of months and a list of years (see `calendar`).

## API Reference

### `<.date_picker>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | The trigger button's id. The other ids are derived from it. A label whose id is `"<id>-label"` (as `field` renders) names it. |
| `mode` | `"single" \| "range"` | `"single"` | One date, or a range from a first to a last date. |
| `field` | `Phoenix.HTML.FormField` | `nil` | A form field (`@form[:due]`): gives the name, the value and the errors. |
| `end_field` | `Phoenix.HTML.FormField` | `nil` | In a range, the form field of the last day; `field` is then the first day's. |
| `end_name` | `string` | `nil` | In a range, the name the last day submits under; `name` is then the first day's. |
| `name` | `string` | `nil` | The name the value submits under. |
| `value` | `any` | `nil` | The chosen date: `"2026-10-16"` or a `Date`; `nil` for none. With `time`, `"2026-10-16T14:30"` or a `NaiveDateTime`. In a range, `{from, to}`, `[from, to]` or a `Date.Range`. |
| `placeholder` | `string` | `nil` | Shown while no date is chosen. Defaults to the translated "Pick a date", or "Pick dates" in a range. |
| `label` | `string` | `nil` | The field's name for screen readers, when no visible label names it. Not shown. |
| `min` | `any` | `nil` | The earliest date that can be chosen. |
| `max` | `any` | `nil` | The latest date that can be chosen. |
| `unavailable` | `list` | `[]` | Dates that cannot be chosen (ISO strings, `Date`s or `Date.Range`s). |
| `months` | `integer` | `nil` | How many months are shown side by side. Defaults to 1, or 2 in a range. |
| `min_days` | `integer` | `nil` | The fewest days a range has, both ends counted. |
| `max_days` | `integer` | `nil` | The most days a range has, both ends counted. |
| `periods` | `list` | `[]` | Ready-made ranges beside the calendar: any of `today`, `yesterday`, `last_7_days`, `last_30_days`, `this_month`, `last_month`, `this_year`. |
| `time` | `boolean` | `false` | Adds a time to the date. Not with a range. |
| `default_time` | `string` | `"09:00"` | With `time`, the time a day gets when none was chosen. |
| `caption` | `"label" \| "dropdown"` | `"label"` | `dropdown` lets the person choose the month and the year from two lists, as `calendar`. |
| `week_starts_on` | `nil \| 0 \| 1 \| 2 \| 3 \| 4 \| 5 \| 6` | `nil` | The first day of the week, 0 for Sunday. Defaults to Sunday in English, Monday otherwise. |
| `locale` | `string` | `nil` | The language of the day labels screen readers hear. Defaults to the Gettext locale. |
| `today` | `any` | `nil` | Pins today's date. Defaults to today in the browser. |
| `show_today` | `boolean` | `false` | Adds a "Today" preset above the calendar. |
| `size` | `"default" \| "sm"` | `"default"` |  |
| `side` | `"top" \| "right" \| "bottom" \| "left"` | `"bottom"` | The edge the popup opens on. It flips to the other side when there is no room. |
| `align` | `"start" \| "center" \| "end"` | `"start"` | How the popup lines up along that edge. `start` and `end` follow the page's direction. |
| `disabled` | `boolean` | `false` |  |
| `required` | `boolean` | `false` |  |
| `on_change` | `any` | `nil` | An event name or a `%JS{}`; receives `%{"id" => id, "value" => value}`. |
| `on_open_change` | `any` | `nil` | An event name or a `%JS{}`; receives `%{"id" => id, "open" => boolean}`. |
| `target` | `any` | `nil` | `phx-target` for the events. |
| `class` | `any` | `nil` | Merged into the trigger's classes. |
| `content_class` | `any` | `nil` | Merged into the popup's classes. |
| `rest` | `global` | `—` | Spread on the wrapper, except `aria-describedby` and `aria-invalid`, which go on the trigger. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `preset` | `value` | A preset date, as a button above the calendar; in a range, beside it. |

## API Reference (Go)

### `ui.DatePicker`

`DatePicker(p DatePickerProps)`

DatePicker renders a button that opens a calendar popover to pick a date, range, or date and time.

| Field | Type | Description |
| --- | --- | --- |
| `Control.ID` | `string` | Control.ID is the trigger button's id. Required. |
| `Control.Name` | `string` | The name of the field in the form. |
| `Control.Value` | `string` | The value it shows. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Whether the value is wrong. |
| `Control.Disabled` | `bool` | Whether it is switched off. |
| `Mode` | `string` | "single" (default) or "range". |
| `EndName` | `string` | EndName is the hidden input name for the last day of a range. When empty and Control.Name is set, names default to name+"[from]" and name+"[to]". |
| `Values` | `[]string` | Values holds two ISO dates for range mode. |
| `Placeholder` | `string` | Placeholder is shown when no date is chosen. |
| `Label` | `string` | Label is the visually hidden accessible name when no visible label names the field. |
| `Min` | `string` | Min and Max bound the selectable ISO dates. |
| `Max` | `string` | The latest date that can be chosen. |
| `Unavailable` | `[]string` | Unavailable lists ISO dates that cannot be chosen. |
| `Months` | `int` | Months is how many months are shown side by side (defaults to 1, or 2 in range mode). |
| `MinDays` | `*int` | MinDays and MaxDays limit the length of a range, both ends counted. |
| `MaxDays` | `*int` | The most days a range has, both ends counted. |
| `Periods` | `[]string` | Periods adds ready-made range buttons: today, yesterday, last_7_days, last_30_days, this_month, last_month, this_year. |
| `Time` | `bool` | Time adds a time input under the calendar (not valid with mode="range"). |
| `DefaultTime` | `string` | DefaultTime is the time used when Time is true and no time was given (default "09:00"). |
| `Caption` | `string` | "label" (default) or "dropdown". |
| `WeekStartsOn` | `*int` | WeekStartsOn is 0 (Sunday) through 6 (Saturday); nil follows the locale. |
| `Locale` | `string` | Locale overrides the language for screen-reader day labels. |
| `Today` | `string` | Today pins today's ISO date. |
| `ShowToday` | `bool` | ShowToday adds a "Today" preset button above the calendar. |
| `Size` | `string` | "default" (h-9) or "sm" (h-8). |
| `Side` | `string` | "bottom" (default), "top", "right", or "left". |
| `Align` | `string` | "start" (default), "center", or "end". |
| `Required` | `bool` |  |
| `OnChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `OnOpenChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Presets` | `[]DatePickerPreset` | Presets are custom shortcut buttons. |
| `Class` | `string` | Class is merged into the trigger button; ContentClass into the popup. |
| `ContentClass` | `string` | Merged into the popup's classes. |
| `Attrs` | `templ.Attributes` | Attrs are spread on the wrapper, except aria-describedby and aria-invalid which go on the trigger. |

### `ui.DatePickerPreset`

DatePickerPreset is a shortcut button shown above (or beside, in range mode) the calendar.

| Field | Type | Description |
| --- | --- | --- |
| `Value` | `string` | Value is an ISO date ("2026-10-23") for single mode. |
| `Values` | `[]string` | Values is two ISO dates ([from, to]) for range mode. |
| `Content` | `templ.Component` |  |

## Keyboard

Pattern: Date Picker Dialog

| Key | Action |
| --- | --- |
| `Enter`, `Space` | On the trigger: opens the calendar and focuses the chosen date, or today. On a date: chooses it, closes the calendar and returns focus to the trigger; in a range, the last date does |
| `ArrowLeft`, `ArrowRight` | Moves to the previous or the next day |
| `ArrowUp`, `ArrowDown` | Moves to the same day of the previous or the next week |
| `Home`, `End` | Moves to the first or the last day of the week |
| `PageUp`, `PageDown` | Moves to the same day of the previous or the next month |
| `Shift + PageUp`, `Shift + PageDown` | Moves to the same day of the previous or the next year |
| `Escape` | Drops a range that is only begun; else closes the calendar without choosing and returns focus to the trigger |
| `Tab` | Moves between the presets, the month buttons, the grid and the time |
