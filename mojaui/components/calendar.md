# Calendar

A month grid to choose a date, several dates or a range from.

```elixir
defmodule MyAppWeb.CalendarBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Calendar

  def mount(socket), do: {:ok, assign(socket, tick: 0, value: "2026-10-16")}

  def handle_event("changed", %{"value" => value}, socket) do
    {:noreply, assign(socket, :value, value)}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4 p-6">
      <.calendar
        id="calendar-basic"
        value={@value}
        on_change="changed"
        target={@myself}
        class="rounded-md border shadow-sm"
      />
      <p class="text-sm text-muted-foreground">
        Due date:
        <span id="calendar-basic-value" class="font-medium text-foreground">{@value}</span>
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

func openCalendarBasic() Example { return &calendarBasic{value: "2026-10-16"} }

type calendarBasic struct{ value string }

func (c *calendarBasic) handle(e *Event) {
	if e.Name == "changed" {
		c.value = e.get("value")
	}
}

templ (c *calendarBasic) view() {
	<div id="example" class="flex flex-col items-start gap-4 p-6">
		@ui.Calendar(ui.CalendarProps{
			ID:       "calendar-basic",
			Value:    c.value,
			OnChange: moja.Post("changed"),
			Class:    "rounded-md border shadow-sm",
		})
		<p class="text-sm text-muted-foreground">
			Due date:
			<span id="calendar-basic-value" class="font-medium text-foreground">{ c.value }</span>
		</p>
	</div>
}
```

## Installation

```bash
mix moja_ui.add calendar
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.calendar id="due" value={@due} on_change="due_changed" />
```

`value` is an ISO date string or a `Date`. `month` picks the month shown first.

```heex
<.calendar id="stay" mode="range" months={2} value={@stay} on_change="stay_changed" />
```

`mode="multiple"` and `mode="range"` take and send a list of dates: `["2026-10-12", "2026-10-16"]`. A range may also be a `Date.Range` or `{from, to}`. The server hears of a range once, when both ends are chosen.

## Accessibility

The grid is one tab stop: the arrows move by day and week, `PageUp` and `PageDown` by month. In a range, `Escape` drops a first day that has no last day yet. `show_week_numbers` also names each row for screen readers.

## Calendar or date picker

Use `calendar` when the month should stay on the page. Use `date_picker` for a field that opens it, and `date_input` when people type the date.

## Examples

### Range

The first press starts the range and the second ends it. The server hears of it once, when it is whole.

```elixir
defmodule MyAppWeb.CalendarRange do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Calendar

  def mount(socket), do: {:ok, assign(socket, tick: 0, value: {"2026-10-12", "2026-11-06"})}

  def handle_event("changed", %{"value" => value}, socket),
    do: {:noreply, assign(socket, :value, value)}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-center gap-4 p-6">
      <.calendar
        id="calendar-range"
        mode="range"
        months={2}
        value={@value}
        on_change="changed"
        target={@myself}
        class="rounded-md border shadow-sm"
      />
      <p class="text-sm text-muted-foreground" data-tick={@tick}>
        Nights:
        <span id="calendar-range-value" class="font-medium text-foreground tabular-nums">
          {nights(@value)}
        </span>
      </p>
    </div>
    """
  end

  defp nights({from, to}), do: nights([from, to])

  defp nights([from, to]),
    do: Date.diff(Date.from_iso8601!(to), Date.from_iso8601!(from))

  defp nights(nil), do: 0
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

func openCalendarRange() Example {
	return &calendarRange{value: []string{"2026-10-12", "2026-11-06"}}
}

type calendarRange struct {
	value []string
	count int
}

func (c *calendarRange) tick(n int) { c.count = n }

func (c *calendarRange) handle(e *Event) {
	if e.Name == "changed" {
		c.value = e.all("value")
	}
}

templ (c *calendarRange) view() {
	<div id="example" class="flex flex-col items-center gap-4 p-6">
		@ui.Calendar(ui.CalendarProps{
			ID:       "calendar-range",
			Mode:     "range",
			Months:   2,
			Values:   c.value,
			OnChange: moja.Post("changed"),
			Class:    "rounded-md border shadow-sm",
		})
		<p class="text-sm text-muted-foreground" data-tick={ strconv.Itoa(c.count) }>
			Nights:
			<span id="calendar-range-value" class="font-medium text-foreground tabular-nums">
				{ strconv.Itoa(calendarNights(c.value)) }
			</span>
		</p>
	</div>
}

func calendarNights(value []string) int {
	if len(value) != 2 {
		return 0
	}
	from, err1 := time.Parse("2006-01-02", value[0])
	to, err2 := time.Parse("2006-01-02", value[1])
	if err1 != nil || err2 != nil {
		return 0
	}
	return int(to.Sub(from).Hours() / 24)
}
```

### Several days

Each press turns a day on or off. The value is a list of dates.

```elixir
defmodule MyAppWeb.CalendarMultiple do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Calendar

  def mount(socket),
    do: {:ok, assign(socket, tick: 0, days: ["2026-10-06", "2026-10-08", "2026-10-13"])}

  def handle_event("changed", %{"value" => days}, socket),
    do: {:noreply, assign(socket, :days, days || [])}

  def handle_event("clear", _params, socket), do: {:noreply, assign(socket, :days, [])}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-center gap-4 p-6">
      <.calendar
        id="calendar-multiple"
        mode="multiple"
        month="2026-10"
        value={@days}
        on_change="changed"
        target={@myself}
        class="rounded-md border shadow-sm"
      />
      <div class="flex items-center gap-4 text-sm text-muted-foreground">
        <p>
          Shifts this month:
          <span id="calendar-multiple-count" class="font-medium text-foreground tabular-nums">
            {length(@days)}
          </span>
        </p>
        <.button
          id="calendar-multiple-clear"
          variant="outline"
          size="sm"
          phx-click="clear"
          phx-target={@myself}
        >
          Clear all
        </.button>
      </div>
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

func openCalendarMultiple() Example {
	return &calendarMultiple{days: []string{"2026-10-06", "2026-10-08", "2026-10-13"}}
}

type calendarMultiple struct{ days []string }

func (c *calendarMultiple) handle(e *Event) {
	switch e.Name {
	case "changed":
		c.days = e.all("value")
	case "clear":
		c.days = nil
	}
}

templ (c *calendarMultiple) view() {
	<div id="example" class="flex flex-col items-center gap-4 p-6">
		@ui.Calendar(ui.CalendarProps{
			ID:       "calendar-multiple",
			Mode:     "multiple",
			Month:    "2026-10",
			Values:   c.days,
			OnChange: moja.Post("changed"),
			Class:    "rounded-md border shadow-sm",
		})
		<div class="flex items-center gap-4 text-sm text-muted-foreground">
			<p>
				Shifts this month:
				<span id="calendar-multiple-count" class="font-medium text-foreground tabular-nums">
					{ strconv.Itoa(len(c.days)) }
				</span>
			</p>
			@ui.Button(ui.ButtonProps{
				ID:      "calendar-multiple-clear",
				Variant: "outline",
				Size:    "sm",
				Attrs:   moja.OnClick(moja.Post("clear")),
			}) {
				Clear all
			}
		</div>
	</div>
}
```

### Month and year

caption="dropdown" gives lists of months and years, for dates far away.

```elixir
defmodule MyAppWeb.CalendarMonthYear do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Calendar

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-6">
      <.calendar
        id="calendar-month-year"
        value="1994-06-14"
        caption="dropdown"
        min="1930-01-01"
        max="2012-12-31"
        class="rounded-md border shadow-sm"
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ calendarMonthYear() {
	<div id="example" class="flex justify-center p-6">
		@ui.Calendar(ui.CalendarProps{
			ID:      "calendar-month-year",
			Value:   "1994-06-14",
			Caption: "dropdown",
			Min:     "1930-01-01",
			Max:     "2012-12-31",
			Class:   "rounded-md border shadow-sm",
		})
	</div>
}
```

### Presets

Buttons under the calendar set the value on the server.

```elixir
defmodule MyAppWeb.CalendarPresets do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Calendar
  import MyAppWeb.Components.UI.Card

  def mount(socket), do: {:ok, assign(socket, tick: 0, value: nil)}

  def handle_event("changed", %{"value" => value}, socket),
    do: {:noreply, assign(socket, :value, value)}

  def handle_event("jump", %{"days" => days}, socket) do
    date = Date.add(Date.utc_today(), String.to_integer(days))
    {:noreply, assign(socket, :value, Date.to_iso8601(date))}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-6">
      <.card class="w-fit gap-3 py-3">
        <.card_content class="px-3">
          <.calendar id="calendar-presets" value={@value} on_change="changed" target={@myself} />
        </.card_content>
        <.card_footer class="flex max-w-64 flex-wrap gap-2 border-t px-3 pt-3">
          <.button
            :for={
              {label, days} <- [
                {"Today", 0},
                {"Tomorrow", 1},
                {"In a week", 7}
              ]
            }
            variant="outline"
            size="sm"
            phx-click="jump"
            phx-value-days={days}
            phx-target={@myself}
          >
            {label}
          </.button>
        </.card_footer>
      </.card>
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

func openCalendarPresets() Example { return &calendarPresets{} }

type calendarPresets struct{ value string }

func (c *calendarPresets) handle(e *Event) {
	switch e.Name {
	case "changed":
		c.value = e.get("value")
	case "jump":
		date := moja.Now(e.ctx).AddDate(0, 0, e.int("days"))
		c.value = date.Format("2006-01-02")
	}
}

templ (c *calendarPresets) view() {
	{{
		presets := []struct {
			label string
			days  int
		}{
			{"Today", 0},
			{"Tomorrow", 1},
			{"In a week", 7},
		}
	}}
	<div id="example" class="flex justify-center p-6">
		@ui.Card(ui.CardProps{Class: "w-fit gap-3 py-3"}) {
			@ui.CardContent(ui.PartProps{Class: "px-3"}) {
				@ui.Calendar(ui.CalendarProps{
					ID:       "calendar-presets",
					Value:    c.value,
					OnChange: moja.Post("changed"),
				})
			}
			@ui.CardFooter(ui.PartProps{Class: "flex max-w-64 flex-wrap gap-2 border-t px-3 pt-3"}) {
				for _, preset := range presets {
					@ui.Button(ui.ButtonProps{
						Variant: "outline",
						Size:    "sm",
						Attrs:   moja.Attrs(moja.OnClick(moja.Post("jump")), templ.Attributes{"phx-value-days": strconv.Itoa(preset.days)}),
					}) {
						{ preset.label }
					}
				}
			}
		}
	</div>
}
```

### Date and time

A day from the calendar and a time from a native time field.

```elixir
defmodule MyAppWeb.CalendarDateTime do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Calendar
  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-6">
      <.card class="w-fit gap-3 py-3">
        <.card_content class="px-3">
          <.calendar id="calendar-date-time" />
        </.card_content>
        <.card_footer class="grid gap-3 border-t px-3 pt-3">
          <.field
            :let={c}
            id="calendar-date-time-start"
            name="start"
            label="Starts at"
          >
            <.input {c} type="time" value="09:00" />
          </.field>
          <.field
            :let={c}
            id="calendar-date-time-end"
            name="end"
            label="Ends at"
          >
            <.input {c} type="time" value="11:00" />
          </.field>
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ calendarDateTime() {
	{{
		start := ui.FieldProps{ID: "calendar-date-time-start", Name: "start", Label: "Starts at"}
		end := ui.FieldProps{ID: "calendar-date-time-end", Name: "end", Label: "Ends at"}
	}}
	<div id="example" class="flex justify-center p-6">
		@ui.Card(ui.CardProps{Class: "w-fit gap-3 py-3"}) {
			@ui.CardContent(ui.PartProps{Class: "px-3"}) {
				@ui.Calendar(ui.CalendarProps{ID: "calendar-date-time"})
			}
			@ui.CardFooter(ui.PartProps{Class: "grid gap-3 border-t px-3 pt-3"}) {
				@ui.Field(start) {
					@ui.Input(ui.InputProps{Control: ui.Control{ID: start.ID, Name: start.Name, Value: "09:00"}, Type: "time"})
				}
				@ui.Field(end) {
					@ui.Input(ui.InputProps{Control: ui.Control{ID: end.ID, Name: end.Name, Value: "11:00"}, Type: "time"})
				}
			}
		}
	</div>
}
```

### Booked days

unavailable lists days that are shown struck through and cannot be chosen.

```elixir
defmodule MyAppWeb.CalendarBooked do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Calendar

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-6">
      <.calendar
        id="calendar-booked"
        month="2027-03"
        value="2027-03-10"
        unavailable={["2027-03-15", "2027-03-16", "2027-03-17", "2027-03-22", "2027-03-23"]}
        class="rounded-md border shadow-sm"
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ calendarBooked() {
	<div id="example" class="flex justify-center p-6">
		@ui.Calendar(ui.CalendarProps{
			ID:          "calendar-booked",
			Month:       "2027-03",
			Value:       "2027-03-10",
			Unavailable: []string{"2027-03-15", "2027-03-16", "2027-03-17", "2027-03-22", "2027-03-23"},
			Class:       "rounded-md border shadow-sm",
		})
	</div>
}
```

### Range with limits

A stay of 2 to 7 days that cannot run over the days that are already booked.

```elixir
defmodule MyAppWeb.CalendarRangeLimits do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Calendar

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-6">
      <.calendar
        id="calendar-limits"
        mode="range"
        month="2027-03"
        value={Date.range(~D[2027-03-09], ~D[2027-03-12])}
        min_days={2}
        max_days={7}
        unavailable={[Date.range(~D[2027-03-15], ~D[2027-03-17]), "2027-03-26"]}
        class="rounded-md border shadow-sm"
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ calendarRangeLimits() {
	<div id="example" class="flex justify-center p-6">
		@ui.Calendar(ui.CalendarProps{
			ID:          "calendar-limits",
			Mode:        "range",
			Month:       "2027-03",
			Values:      []string{"2027-03-09", "2027-03-12"},
			MinDays:     new(2),
			MaxDays:     new(7),
			Unavailable: []string{"2027-03-15", "2027-03-16", "2027-03-17", "2027-03-26"},
			Class:       "rounded-md border shadow-sm",
		})
	</div>
}
```

### Week numbers

The ISO week number stands before each week.

```elixir
defmodule MyAppWeb.CalendarWeekNumbers do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Calendar

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-6">
      <.calendar
        id="calendar-weeks"
        month="2026-12"
        value="2026-12-16"
        week_starts_on={1}
        show_week_numbers
        class="rounded-md border shadow-sm"
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ calendarWeekNumbers() {
	<div id="example" class="flex justify-center p-6">
		@ui.Calendar(ui.CalendarProps{
			ID:              "calendar-weeks",
			Month:           "2026-12",
			Value:           "2026-12-16",
			WeekStartsOn:    new(1),
			ShowWeekNumbers: true,
			Class:           "rounded-md border shadow-sm",
		})
	</div>
}
```

### Bounds and unavailable dates

Days outside the range and weekends cannot be chosen.

```elixir
defmodule MyAppWeb.CalendarMinMax do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Calendar

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4 p-6">
      <p id="calendar-bounds-hint" class="max-w-sm text-sm text-muted-foreground">
        Only dates from October 5 to November 20 can be chosen; weekend bookings on October 17 and 18 are full.
      </p>
      <.calendar
        id="calendar-bounds"
        value="2026-10-16"
        min="2026-10-05"
        max={~D[2026-11-20]}
        unavailable={["2026-10-17", ~D[2026-10-18]]}
        aria-describedby="calendar-bounds-hint"
        class="rounded-md border shadow-sm"
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ calendarMinMax() {
	<div id="example" class="flex flex-col items-start gap-4 p-6">
		<p id="calendar-bounds-hint" class="max-w-sm text-sm text-muted-foreground">
			Only dates from October 5 to November 20 can be chosen; weekend bookings on October 17 and 18 are full.
		</p>
		@ui.Calendar(ui.CalendarProps{
			ID:          "calendar-bounds",
			Value:       "2026-10-16",
			Min:         "2026-10-05",
			Max:         "2026-11-20",
			Unavailable: []string{"2026-10-17", "2026-10-18"},
			Attrs:       templ.Attributes{"aria-describedby": "calendar-bounds-hint"},
			Class:       "rounded-md border shadow-sm",
		})
	</div>
}
```

### Larger cells

The cell size is one CSS variable, --cell-size.

```elixir
defmodule MyAppWeb.CalendarCellSize do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Calendar

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center-safe overflow-x-auto p-6">
      <.calendar
        id="calendar-cell-size"
        class="rounded-md border shadow-sm [--cell-size:--spacing(9)] sm:[--cell-size:--spacing(10)]"
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ calendarCellSize() {
	<div id="example" class="flex justify-center-safe overflow-x-auto p-6">
		@ui.Calendar(ui.CalendarProps{
			ID:    "calendar-cell-size",
			Class: "rounded-md border shadow-sm [--cell-size:--spacing(9)] sm:[--cell-size:--spacing(10)]",
		})
	</div>
}
```

### Value set by the server

The server sets and reads the chosen date.

```elixir
defmodule MyAppWeb.CalendarServerValue do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Calendar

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
      <.calendar
        id="calendar-server"
        value={@value}
        month="2026-10"
        on_change="changed"
        target={@myself}
        class="rounded-md border shadow-sm"
      />
      <div class="flex flex-wrap gap-2">
        <.button
          variant="outline"
          size="sm"
          id="calendar-server-set"
          phx-click="set"
          phx-value-date="2026-10-31"
          phx-target={@myself}
        >
          Choose October 31
        </.button>
        <.button
          variant="outline"
          size="sm"
          id="calendar-server-clear"
          phx-click="set"
          phx-value-date=""
          phx-target={@myself}
        >
          Clear
        </.button>
      </div>
      <p class="text-sm text-muted-foreground">
        Value on the server:
        <span id="calendar-server-value" class="font-medium text-foreground">{@value}</span>
        <span id="calendar-server-changes" class="sr-only">{@changes}</span>
        <span id="calendar-server-tick" class="sr-only">{@tick}</span>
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

func openCalendarServerValue() Example { return &calendarServer{value: "2026-10-16"} }

type calendarServer struct {
	value          string
	changes, count int
}

func (c *calendarServer) tick(n int) { c.count = n }

func (c *calendarServer) handle(e *Event) {
	switch e.Name {
	case "set":
		c.value = e.get("date")
	case "changed":
		c.value = e.get("value")
		c.changes++
	}
}

templ (c *calendarServer) view() {
	<div id="example" class="flex flex-col items-start gap-4 p-6">
		@ui.Calendar(ui.CalendarProps{
			ID:       "calendar-server",
			Value:    c.value,
			Month:    "2026-10",
			OnChange: moja.Post("changed"),
			Class:    "rounded-md border shadow-sm",
		})
		<div class="flex flex-wrap gap-2">
			@ui.Button(ui.ButtonProps{
				Variant: "outline",
				Size:    "sm",
				ID:      "calendar-server-set",
				Attrs:   moja.Attrs(moja.OnClick(moja.Post("set")), templ.Attributes{"phx-value-date": "2026-10-31"}),
			}) {
				Choose October 31
			}
			@ui.Button(ui.ButtonProps{
				Variant: "outline",
				Size:    "sm",
				ID:      "calendar-server-clear",
				Attrs:   moja.Attrs(moja.OnClick(moja.Post("set")), templ.Attributes{"phx-value-date": ""}),
			}) {
				Clear
			}
		</div>
		<p class="text-sm text-muted-foreground">
			Value on the server:
			<span id="calendar-server-value" class="font-medium text-foreground">{ c.value }</span>
			<span id="calendar-server-changes" class="sr-only">{ strconv.Itoa(c.changes) }</span>
			<span id="calendar-server-tick" class="sr-only">{ strconv.Itoa(c.count) }</span>
		</p>
	</div>
}
```

### Round days

The days as circles, for one date and for a range.

```elixir
defmodule MyAppWeb.CalendarRound do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Calendar

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-start gap-6 p-6">
      <.calendar
        id="calendar-round"
        value="2026-10-16"
        day_shape="round"
        class="rounded-md border shadow-sm"
      />
      <.calendar
        id="calendar-round-range"
        mode="range"
        value={["2026-10-13", "2026-10-22"]}
        day_shape="round"
        class="rounded-md border shadow-sm"
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ calendarRound() {
	<div id="example" class="flex flex-wrap items-start gap-6 p-6">
		@ui.Calendar(ui.CalendarProps{
			ID:       "calendar-round",
			Value:    "2026-10-16",
			DayShape: "round",
			Class:    "rounded-md border shadow-sm",
		})
		@ui.Calendar(ui.CalendarProps{
			ID:       "calendar-round-range",
			Mode:     "range",
			Values:   []string{"2026-10-13", "2026-10-22"},
			DayShape: "round",
			Class:    "rounded-md border shadow-sm",
		})
	</div>
}
```

### Right to left

The week runs from right to left.

```elixir
defmodule MyAppWeb.CalendarRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Calendar

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="flex justify-center p-6">
      <.calendar
        id="calendar-rtl"
        month="2027-03"
        value="2027-03-10"
        class="rounded-md border shadow-sm"
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ calendarRtl() {
	<div id="example" dir="rtl" class="flex justify-center p-6">
		@ui.Calendar(ui.CalendarProps{
			ID:    "calendar-rtl",
			Month: "2027-03",
			Value: "2027-03-10",
			Class: "rounded-md border shadow-sm",
		})
	</div>
}
```

## About

The behaviour (the grid, the keyboard, month paging, `min`, `max` and
unavailable dates) comes from UI SDK's `ui-calendar`; the markup and the
classes are shadcn/ui's `calendar`.

    <.calendar id="due" value={@due} on_change="due_changed" />

`value` is an ISO date string (`"2026-10-16"`), or a `Date`; `nil` for none.
`min`, `max` and `month` take the same forms (`month` as `"2026-10"` too).
With `on_change`, the server is sent `%{"id" => id, "value" => "2026-10-16"}`
when the person picks a date.

`day_shape="round"` draws the days as circles; in a range the band between the two ends
has round ends too.

### Several dates and ranges

`mode="multiple"` lets the person turn any number of days on and off, and
`mode="range"` takes a first and a last day:

    <.calendar id="stay" mode="range" months={2} value={@stay} on_change="stay_changed" />

A list goes in and comes out: `["2026-10-12", "2026-10-16"]`, in order. A
range is also read from a `Date.Range`, a `{from, to}` pair and a map with
`from` and `to`. The server hears of a range once both its ends are chosen;
`Escape` drops a range that is only begun. `min_days` and `max_days` limit its
length, both ends counted, and it never runs over an unavailable day unless
`allow_unavailable` is set.

`months` shows several months side by side, under each other on a phone.
`show_week_numbers` writes the ISO 8601 number before each week, and says it
to screen readers as the name of the row.

The server owns the value. A new `value` reaches the open page through
`data-moja-value` and is not sent back. The inside is rendered once and then
left to UI SDK (`phx-update="ignore"`); `min`, `max` and the unavailable
dates reach it the same way as the value. When the month or the language
changes, the wrapper's id changes with it and the calendar mounts again.

### Language

Month names and the short weekday names in the grid's header come from
`dgettext("moja_ui", …)`, so they follow the page's Gettext locale, never UI
SDK's English. UI SDK formats the screen-reader labels of each day with the
browser's `Intl` in the same locale (`locale`, which defaults to the Gettext
locale). The week starts on Monday, except in English, where it starts on
Sunday as in shadcn/ui; set `week_starts_on` (0 is Sunday) to choose.

For a field that opens a calendar, use `date_picker`.

### Far away dates

`caption="dropdown"` puts a list of months and a list of years in the
caption, as shadcn/ui's `captionLayout="dropdown"`: a date of birth is two
choices away instead of hundreds of presses. The years run from `min` to
`max`; without them, from 100 years back to 10 years ahead. They are native
lists, so a phone shows its own wheel.

## API Reference

### `<.calendar>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | The calendar's id. The wrapper's id is derived from it. |
| `mode` | `"single" \| "multiple" \| "range"` | `"single"` | One day, any number of days, or a range from a first to a last day. |
| `value` | `any` | `nil` | The chosen date: `"2026-10-16"` or a `Date`; `nil` for none. A list of them for `multiple`; `[from, to]`, `{from, to}` or a `Date.Range` for `range`. |
| `month` | `any` | `nil` | The month shown first (`"2026-10"`, or a date in it). Defaults to the value's month, else today's. |
| `months` | `integer` | `1` | How many months are shown side by side. |
| `page_by` | `"month" \| "page"` | `"month"` | Whether the month buttons turn one month, or all the months shown. |
| `min` | `any` | `nil` | The earliest date that can be chosen. Keys stop there. |
| `max` | `any` | `nil` | The latest date that can be chosen. |
| `unavailable` | `list` | `[]` | Dates that cannot be chosen (ISO strings, `Date`s or `Date.Range`s). They stay focusable, so keyboard users hear them. |
| `min_days` | `integer` | `nil` | The fewest days a range has, both ends counted. |
| `max_days` | `integer` | `nil` | The most days a range has, both ends counted. |
| `allow_unavailable` | `boolean` | `false` | Lets a range run over unavailable days. They still cannot be its ends. |
| `disabled` | `boolean` | `false` | Nothing can be focused or chosen. |
| `show_outside_days` | `boolean` | `true` | Shows the days of the months before and after at the edges, as shadcn/ui does. |
| `fixed_weeks` | `boolean` | `false` | Always six week rows, so the height never changes. |
| `day_shape` | `"square" \| "round"` | `"square"` | The shape of a day: the corners of a button, or a circle. |
| `show_week_numbers` | `boolean` | `false` | Writes the ISO 8601 week number before each week. |
| `caption` | `"label" \| "dropdown"` | `"label"` | `dropdown` lets the person choose the month and the year from two lists. |
| `week_starts_on` | `nil \| 0 \| 1 \| 2 \| 3 \| 4 \| 5 \| 6` | `nil` | The first day of the week, 0 for Sunday. Defaults to Sunday in English, Monday otherwise. |
| `locale` | `string` | `nil` | The language of the day labels screen readers hear. Defaults to the Gettext locale. |
| `today` | `any` | `nil` | Pins today's date (marked with `aria-current`). Defaults to today in the browser. |
| `on_change` | `any` | `nil` | An event name or a `%JS{}`; receives `%{"id" => id, "value" => value}`. |
| `target` | `any` | `nil` | `phx-target` for `on_change`. |
| `class` | `any` | `nil` | Merged into the calendar's classes. |
| `rest` | `global` | `—` | Spread on the wrapper. |

### `<.calendar_element>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` |  |
| `mode` | `string` | `"single"` |  |
| `value` | `any` | `nil` |  |
| `month` | `string` | `nil` |  |
| `months` | `integer` | `1` |  |
| `page_by` | `string` | `"month"` |  |
| `min_days` | `integer` | `nil` |  |
| `max_days` | `integer` | `nil` |  |
| `allow_unavailable` | `boolean` | `false` |  |
| `show_week_numbers` | `boolean` | `false` |  |
| `phone_month` | `boolean` | `false` | One month on a phone, however many `months` says: a popup has no room for two. |
| `min` | `string` | `nil` |  |
| `max` | `string` | `nil` |  |
| `unavailable` | `list` | `[]` |  |
| `disabled` | `boolean` | `false` |  |
| `show_outside_days` | `boolean` | `true` |  |
| `fixed_weeks` | `boolean` | `false` |  |
| `day_shape` | `string` | `"square"` |  |
| `caption` | `string` | `"label"` |  |
| `week_starts_on` (Required) | `integer` | `—` |  |
| `locale` (Required) | `string` | `—` |  |
| `today` | `string` | `nil` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## API Reference (Go)

### `ui.Calendar`

`Calendar(p CalendarProps)`

Calendar is a month grid to choose a date, several dates, or a range from.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | ID is required. Part ids are derived from it. |
| `Mode` | `string` | single (default), multiple, or range. |
| `Value` | `string` | Value is the chosen ISO date ("2026-10-16") for single mode. |
| `Values` | `[]string` | Values are the chosen ISO dates for multiple or range mode. |
| `Month` | `string` | Month is the first month shown ("2026-10" or an ISO date). Defaults to the value's month, else today's. |
| `Months` | `int` | Months is how many months are shown side by side (default 1). |
| `PageBy` | `string` | month (default) or page. |
| `Min` | `string` | Min and Max bound the selectable dates (ISO dates). |
| `Max` | `string` | The latest date that can be chosen. |
| `Unavailable` | `[]string` | Unavailable lists ISO dates that cannot be chosen. |
| `MinDays` | `*int` | MinDays and MaxDays limit the length of a range, both ends counted. |
| `MaxDays` | `*int` | The most days a range has, both ends counted. |
| `AllowUnavailable` | `bool` | AllowUnavailable lets a range run over unavailable days. |
| `Disabled` | `bool` | Nothing can be focused or chosen. |
| `HideOutsideDays` | `bool` | HideOutsideDays hides days of the months before and after at the edges. |
| `FixedWeeks` | `bool` | FixedWeeks always draws six week rows. |
| `DayShape` | `string` | square (default) or round. |
| `ShowWeekNumbers` | `bool` | ShowWeekNumbers writes the ISO 8601 week number before each week. |
| `Caption` | `string` | label (default) or dropdown. |
| `WeekStartsOn` | `*int` | WeekStartsOn is 0 for Sunday through 6 for Saturday. Nil defaults to Sunday in English, Monday otherwise. |
| `Locale` | `string` | Locale overrides the language for screen-reader day labels. Defaults to moja.Locale(ctx). |
| `Today` | `string` | Today pins today's ISO date. |
| `OnChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Class` | `string` | Class is merged onto <ui-calendar>; Attrs are spread on the wrapper. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: Date Picker Dialog (the grid)

| Key | Action |
| --- | --- |
| `ArrowLeft`, `ArrowRight` | Moves to the previous or the next day, into the next month when needed |
| `ArrowUp`, `ArrowDown` | Moves to the same day of the previous or the next week |
| `Home`, `End` | Moves to the first or the last day of the week |
| `PageUp`, `PageDown` | Moves to the same day of the previous or the next month |
| `Shift + PageUp`, `Shift + PageDown` | Moves to the same day of the previous or the next year |
| `Enter`, `Space` | Chooses the focused day; in a range, its first day and then its last |
| `Escape` | Drops a range whose last day is not chosen yet |
| `Tab` | Moves between the month buttons, the month and year lists and the grid; the grid is one tab stop |
