# Date Picker

Sehemu inayofungua kalenda ili kuchagua tarehe, kipindi cha tarehe au tarehe pamoja na saa.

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

## Usakinishaji

```bash
mix moja_ui.add date_picker
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.date_picker id="due" name="due" label="Tarehe ya mwisho" />
```

Ongeza `:preset` kwa chaguo za kawaida.

## Kipindi

```heex
<.date_picker id="stay" name="stay" mode="range" periods={~w(this_month last_month)} label="Ukaaji" />
```

Fomu hutuma `stay[from]` na `stay[to]`. Ukiwa na changeset, ipe kila siku ya mwisho sehemu yake: `field={@form[:starts_on]} end_field={@form[:ends_on]}`. Dirisha hufungwa siku ya mwisho ikichaguliwa.

## Tarehe na saa

```heex
<.date_picker id="at" name="at" time label="Usafirishaji" />
```

Thamani ni `"2026-10-16T14:30"`, ambayo sehemu ya `:naive_datetime` huipokea ilivyo.

## Muundo

```text
date_picker
└─ :preset
```

## Ufikikaji

Ipe `label`; kitufe kinasoma tarehe iliyochaguliwa.

## Mifano

### Kipindi

Siku ya kwanza na ya mwisho kutoka miezi miwili. Dirisha hufungwa siku ya mwisho ikichaguliwa.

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

### Vipindi vilivyo tayari

Vipindi vinavyotumika zaidi kwenye ripoti, kuanzia leo, na kimoja chako mwishoni.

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

### Na machaguo ya haraka

Njia za mkato za chaguo za kawaida.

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

### Orodha za miezi na miaka

Orodha za mwezi na mwaka kwa tarehe za zamani.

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

### Vichagua viwili vinavyopimana

Mwisho hauwezi kuwa kabla ya mwanzo.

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

### Tarehe na saa

Thamani moja ya siku na saa, kama NaiveDateTime inavyoipokea.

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

### Ndani ya fomu

Ndani ya fomu, yenye ukaguzi.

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

### Kipindi ndani ya fomu

Siku ya kwanza na ya mwisho ni sehemu mbili za fomu.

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

### Thamani iliyowekwa na seva

Seva inaweka tarehe.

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

### Kulia kwenda kushoto

Kalenda na kitufe chake vinafuata mwelekeo.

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

## Kuhusu

Kichagua tarehe cha shadcn/ui ni popover inayozunguka kalenda, na hiki pia ni hivyo: `ui-popover` ya UI SDK (dirisha dogo, Escape, kubonyeza nje, kurudisha kitovu) inayozunguka `ui-calendar` ya UI SDK (gridi na vitufe vyake), na madarasa na majina ya kalenda kutoka `calendar`.

```heex
<.date_picker id="due" name="due" value={@due} />
```

Ndani ya fomu, tumia `field={@form[:due]}`, au sambaza kile ambacho `field` hutoa:

```heex
<.field :let={c} field={@form[:due]} label="Tarehe ya mwisho">
  <.date_picker {c} />
</.field>
```

Thamani ni tarehe ya ISO (`"2026-10-16"`). Hubebwa na `<input hidden>` yenye jina la sehemu ya fomu, kwa hiyo `phx-change` na kutuma fomu huipokea bila hook, na `form/3` ya `Phoenix.LiveViewTest` inaweza kuiweka kama sehemu nyingine yoyote. Kuchagua tarehe hutuma tukio la `input` kutoka kwenye kisanduku hicho. Ukiweka `on_change`, seva pia hupokea `%{"id" => id, "value" => value}`.

Kitufe cha kufungua kina umbo la `input` (`h-9 rounded-md border`, upana na nafasi za ndani zile zile), huonyesha tarehe iliyochaguliwa kwa lugha ya ukurasa ("16 Oktoba 2026") au maandishi ya kishikilia nafasi, na huchora `calendar` ya Lucide. Dirisha hufunguka chini yake, likianzia ukingo ule ule, px 4 mbali. Kitufe kina `id` unayotoa. Jina lake kwa visoma skrini ni lebo ya sehemu ikifuatiwa na kile kinachoonyesha ("Tarehe ya mwisho, 16 Oktoba 2026"), kupitia `aria-labelledby` kwenye `"<id>-label"` (`label` ya `field`, au sifa ya `label`, isiyoonekana) na `"<id>-text"`, kwa hiyo maandishi yanayoonekana huwa sehemu ya jina kila mara.

Seva ndiyo inayomiliki thamani. `value` mpya hufika kwenye ukurasa ulio wazi kupitia `data-moja-value` na hairudishwi kwa seva. Sehemu ya ndani huchorwa mara moja kisha huachiwa UI SDK (`phx-update="ignore"`); mipaka hufika kwa njia hiyo hiyo ya thamani. Maandishi ya kishikilia nafasi, makosa au machaguo ya haraka yakibadilika, kitambulisho cha kifuniko hubadilika pamoja nayo na kichagua huchorwa upya.

### Machaguo ya haraka

`show_today` huongeza kitufe cha "Leo" juu ya kalenda (leo kwenye kivinjari). Kila slot ya `:preset` huongeza kitufe cha tarehe yako mwenyewe:

```heex
<.date_picker id="due" name="due" show_today>
  <:preset value={Date.add(Date.utc_today(), 7)}>Baada ya wiki moja</:preset>
</.date_picker>
```

### Kipindi

`mode="range"` huchagua siku ya kwanza na ya mwisho, kwenye miezi miwili bega kwa bega:

```heex
<.date_picker id="stay" mode="range" name="stay" value={{~D[2026-10-12], ~D[2026-10-16]}} />
```

Dirisha hufungwa siku ya mwisho ikichaguliwa, na seva huarifiwa mara moja. Fomu hutuma `stay[from]` na `stay[to]`; `end_field` au `end_name` huipa siku ya mwisho sehemu yake, na jina ulilotoa hubaki la siku ya kwanza. `on_change` hupokea `["2026-10-12", "2026-10-16"]`.

`periods` huongeza vipindi vilivyo tayari kando ya kalenda, vinavyohesabiwa kuanzia leo kwenye kivinjari: `today`, `yesterday`, `last_7_days`, `last_30_days`, `this_month`, `last_month`, `this_year`. Majina yake yametafsiriwa. `:preset` yako mwenyewe hupokea kipindi kama thamani.

### Tarehe na saa

`time` huweka sehemu ya saa chini ya kalenda. Thamani huwa tarehe na saa, `"2026-10-16T14:30"`, kama `NaiveDateTime` au sehemu ya `Ecto` ya aina hiyo inavyoipokea. Dirisha hubaki wazi siku ikichaguliwa, na kitufe chake cha Funga hulifunga. `default_time` ni saa inayopewa siku ya kwanza kuchaguliwa.

## Marejeo ya API

### `<.date_picker>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | Kitambulisho cha kitufe cha kufungua. Vitambulisho vingine hutokana nacho. Lebo yenye kitambulisho `"<id>-label"` (kama `field` inavyoichora) hukipa jina. |
| `mode` | `"single" \| "range"` | `"single"` | Tarehe moja (`single`), au kipindi (`range`). |
| `field` | `Phoenix.HTML.FormField` | `nil` | Sehemu ya fomu (`@form[:due]`): hutoa jina, thamani na makosa. |
| `end_field` | `Phoenix.HTML.FormField` | `nil` | Katika kipindi, sehemu ya fomu ya siku ya mwisho; `field` huwa ya siku ya kwanza. |
| `end_name` | `string` | `nil` | Katika kipindi, jina ambalo siku ya mwisho hutumwa nalo; `name` huwa la siku ya kwanza. |
| `name` | `string` | `nil` | Jina ambalo thamani hutumwa nalo. |
| `value` | `any` | `nil` | Tarehe iliyochaguliwa: `"2026-10-16"` au `Date`; `nil` kama hakuna. Ukiwa na `time`, `"2026-10-16T14:30"` au `NaiveDateTime`. Katika kipindi, `{from, to}`, `[from, to]` au `Date.Range`. |
| `placeholder` | `string` | `nil` | Huonyeshwa wakati hakuna tarehe iliyochaguliwa. Chaguo-msingi ni "Chagua tarehe" kwa lugha ya ukurasa. |
| `label` | `string` | `nil` | Jina la sehemu kwa visoma skrini, pale hakuna lebo inayoonekana. Halionyeshwi. |
| `min` | `any` | `nil` | Tarehe ya mapema zaidi inayoweza kuchaguliwa. |
| `max` | `any` | `nil` | Tarehe ya mwisho inayoweza kuchaguliwa. |
| `unavailable` | `list` | `[]` | Tarehe zisizoweza kuchaguliwa (maandishi ya ISO, `Date` au `Date.Range`). |
| `months` | `integer` | `nil` | Miezi mingapi inaonyeshwa bega kwa bega. Chaguo-msingi ni 1, au 2 katika kipindi. |
| `min_days` | `integer` | `nil` | Siku chache zaidi za kipindi, pande zote zikihesabiwa. |
| `max_days` | `integer` | `nil` | Siku nyingi zaidi za kipindi, pande zote zikihesabiwa. |
| `periods` | `list` | `[]` | Vipindi vilivyo tayari kando ya kalenda. |
| `time` | `boolean` | `false` | Huongeza saa kwenye tarehe. Si kwa kipindi. |
| `default_time` | `string` | `"09:00"` | Ukiwa na `time`, saa inayopewa siku pale ambapo hakuna iliyochaguliwa. |
| `caption` | `"label" \| "dropdown"` | `"label"` | `dropdown` humwezesha mtu kuchagua mwezi na mwaka kutoka orodha mbili, kama `calendar`. |
| `week_starts_on` | `nil \| 0 \| 1 \| 2 \| 3 \| 4 \| 5 \| 6` | `nil` | Siku ya kwanza ya wiki, 0 ni Jumapili. Chaguo-msingi ni Jumapili kwa Kiingereza, Jumatatu kwa lugha nyingine. |
| `locale` | `string` | `nil` | Lugha ya majina ya siku yanayosomwa na visoma skrini. Chaguo-msingi ni lugha ya Gettext. |
| `today` | `any` | `nil` | Huweka tarehe ya leo. Chaguo-msingi ni leo kwenye kivinjari. |
| `show_today` | `boolean` | `false` | Huongeza kitufe cha "Leo" juu ya kalenda. |
| `size` | `"default" \| "sm"` | `"default"` | `default` (urefu wa 36 px) au `sm` (32 px). |
| `side` | `"top" \| "right" \| "bottom" \| "left"` | `"bottom"` | ukingo ambapo orodha hufunguka: `top`, `right`, `bottom` (kawaida) au `left`. Hugeuka upande wa pili nafasi ikikosekana. |
| `align` | `"start" \| "center" \| "end"` | `"start"` | jinsi inavyojipanga kwenye ukingo huo: `start` (kawaida), `center` au `end`. |
| `disabled` | `boolean` | `false` | Huzima kichagua: hakipati kitovu wala hakibadiliki, na thamani yake haitumwi. |
| `required` | `boolean` | `false` | Fomu haitumwi mpaka tarehe ichaguliwe. |
| `on_change` | `any` | `nil` | Jina la tukio au `%JS{}`; hupokea `%{"id" => id, "value" => value}`. |
| `on_open_change` | `any` | `nil` | Jina la tukio au `%JS{}`; hupokea `%{"id" => id, "open" => boolean}`. |
| `target` | `any` | `nil` | `phx-target` kwa matukio. |
| `class` | `any` | `nil` | Huunganishwa na madarasa ya kitufe cha kufungua. |
| `content_class` | `any` | `nil` | Huunganishwa na madarasa ya dirisha. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye kifuniko, isipokuwa `aria-describedby` na `aria-invalid`, ambazo huwekwa kwenye kitufe. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `preset` | `value` | Tarehe ya haraka, kama kitufe juu ya kalenda. `value` ni tarehe inayochaguliwa: `"2026-10-23"` au `Date`. |

## Marejeo ya API (Go)

### `ui.DatePicker`

`DatePicker(p DatePickerProps)`

DatePicker renders a button that opens a calendar popover to pick a date, range, or date and time.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Control.ID` | `string` | Control.ID is the trigger button's id. Required. |
| `Control.Name` | `string` | Jina la sehemu kwenye fomu. |
| `Control.Value` | `string` | Thamani inayoonyesha. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Kama thamani ina kosa. |
| `Control.Disabled` | `bool` | Kama kimezimwa. |
| `Mode` | `string` | Tarehe moja (`single`), au kipindi (`range`). |
| `EndName` | `string` | Katika kipindi, jina ambalo siku ya mwisho hutumwa nalo; `name` huwa la siku ya kwanza. |
| `Values` | `[]string` | Values holds two ISO dates for range mode. |
| `Placeholder` | `string` | Huonyeshwa wakati hakuna tarehe iliyochaguliwa. Chaguo-msingi ni "Chagua tarehe" kwa lugha ya ukurasa. |
| `Label` | `string` | Jina la sehemu kwa visoma skrini, pale hakuna lebo inayoonekana. Halionyeshwi. |
| `Min` | `string` | Tarehe ya mapema zaidi inayoweza kuchaguliwa. |
| `Max` | `string` | Tarehe ya mwisho inayoweza kuchaguliwa. |
| `Unavailable` | `[]string` | Tarehe zisizoweza kuchaguliwa (maandishi ya ISO, `Date` au `Date.Range`). |
| `Months` | `int` | Miezi mingapi inaonyeshwa bega kwa bega. Chaguo-msingi ni 1, au 2 katika kipindi. |
| `MinDays` | `*int` | Siku chache zaidi za kipindi, pande zote zikihesabiwa. |
| `MaxDays` | `*int` | Siku nyingi zaidi za kipindi, pande zote zikihesabiwa. |
| `Periods` | `[]string` | Vipindi vilivyo tayari kando ya kalenda. |
| `Time` | `bool` | Huongeza saa kwenye tarehe. Si kwa kipindi. |
| `DefaultTime` | `string` | Ukiwa na `time`, saa inayopewa siku pale ambapo hakuna iliyochaguliwa. |
| `Caption` | `string` | `dropdown` humwezesha mtu kuchagua mwezi na mwaka kutoka orodha mbili, kama `calendar`. |
| `WeekStartsOn` | `*int` | Siku ya kwanza ya wiki, 0 ni Jumapili. Chaguo-msingi ni Jumapili kwa Kiingereza, Jumatatu kwa lugha nyingine. |
| `Locale` | `string` | Lugha ya majina ya siku yanayosomwa na visoma skrini. Chaguo-msingi ni lugha ya Gettext. |
| `Today` | `string` | Huweka tarehe ya leo. Chaguo-msingi ni leo kwenye kivinjari. |
| `ShowToday` | `bool` | Huongeza kitufe cha "Leo" juu ya kalenda. |
| `Size` | `string` | `default` (urefu wa 36 px) au `sm` (32 px). |
| `Side` | `string` | ukingo ambapo orodha hufunguka: `top`, `right`, `bottom` (kawaida) au `left`. Hugeuka upande wa pili nafasi ikikosekana. |
| `Align` | `string` | jinsi inavyojipanga kwenye ukingo huo: `start` (kawaida), `center` au `end`. |
| `Required` | `bool` | Fomu haitumwi mpaka tarehe ichaguliwe. |
| `OnChange` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
| `OnOpenChange` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
| `Presets` | `[]DatePickerPreset` | Presets are custom shortcut buttons. |
| `Class` | `string` | Huunganishwa na madarasa ya kitufe cha kufungua. |
| `ContentClass` | `string` | Huunganishwa na madarasa ya dirisha. |
| `Attrs` | `templ.Attributes` | Attrs are spread on the wrapper, except aria-describedby and aria-invalid which go on the trigger. |

### `ui.DatePickerPreset`

DatePickerPreset is a shortcut button shown above (or beside, in range mode) the calendar.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Value` | `string` | Value is an ISO date ("2026-10-23") for single mode. |
| `Values` | `[]string` | Values is two ISO dates ([from, to]) for range mode. |
| `Content` | `templ.Component` |  |

## Kibodi

Mtindo: Date Picker Dialog

| Kitufe | Kitendo |
| --- | --- |
| `Enter`, `Space` | Kwenye kitufe: hufungua kalenda na kuweka kitovu kwenye tarehe iliyochaguliwa, au leo. Kwenye tarehe: huichagua, hufunga kalenda na kurudisha kitovu kwenye kitufe; katika kipindi, tarehe ya mwisho ndiyo hufanya hivyo |
| `ArrowLeft`, `ArrowRight` | Huenda siku iliyotangulia au inayofuata |
| `ArrowUp`, `ArrowDown` | Huenda siku ile ile ya wiki iliyotangulia au inayofuata |
| `Home`, `End` | Huenda siku ya kwanza au ya mwisho ya wiki |
| `PageUp`, `PageDown` | Huenda siku ile ile ya mwezi uliotangulia au unaofuata |
| `Shift + PageUp`, `Shift + PageDown` | Huenda siku ile ile ya mwaka uliotangulia au unaofuata |
| `Escape` | Huacha kipindi kilichoanzwa tu; la sivyo hufunga kalenda bila kuchagua na kurudisha kitovu kwenye kitufe |
| `Tab` | Huhama kati ya machaguo ya haraka, vitufe vya mwezi, gridi na saa |
