# Calendar

Gridi ya mwezi ya kuchagua tarehe moja, tarehe kadhaa au kipindi.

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

## Usakinishaji

```bash
mix moja_ui.add calendar
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.calendar id="due" value={@due} on_change="due_changed" />
```

`value` ni tarehe ya ISO au `Date`. `month` huchagua mwezi unaoonyeshwa kwanza.

```heex
<.calendar id="stay" mode="range" months={2} value={@stay} on_change="stay_changed" />
```

`mode="multiple"` na `mode="range"` hupokea na kutuma orodha ya tarehe: `["2026-10-12", "2026-10-16"]`. Kipindi kinaweza pia kuwa `Date.Range` au `{from, to}`. Seva huarifiwa mara moja, siku zote mbili za mwisho zikichaguliwa.

## Ufikikaji

Gridi ni kituo kimoja cha tab: mishale husogea kwa siku na wiki, `PageUp` na `PageDown` kwa mwezi. Katika kipindi, `Escape` huondoa siku ya kwanza ambayo bado haina ya mwisho. `show_week_numbers` pia huipa kila safu jina kwa visoma skrini.

## Calendar au date picker

Tumia `calendar` mwezi ukitakiwa ubaki kwenye ukurasa. Tumia `date_picker` kwa sehemu inayoufungua, na `date_input` watu wanapoandika tarehe.

## Mifano

### Kipindi

Ubonyezaji wa kwanza huanza kipindi na wa pili hukimaliza. Seva huarifiwa mara moja, kikikamilika.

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

### Siku kadhaa

Kila ubonyezaji huchagua siku au huiondoa. Thamani ni orodha ya tarehe.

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

### Mwezi na mwaka

caption="dropdown" hutoa orodha za miezi na miaka, kwa tarehe za mbali.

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

### Chaguo za haraka

Vitufe chini ya kalenda huweka thamani kwenye seva.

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

### Tarehe na saa

Siku kutoka kalenda na saa kutoka sehemu ya saa ya kawaida.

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

### Siku zilizochukuliwa

unavailable inaorodhesha siku zinazoonyeshwa zimekatwa na haziwezi kuchaguliwa.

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

### Kipindi chenye mipaka

Ukaaji wa siku 2 hadi 7 usioweza kupita juu ya siku zilizokwisha kuchukuliwa.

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

### Namba za wiki

Namba ya wiki ya ISO iko kabla ya kila wiki.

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

### Mipaka na tarehe zisizopatikana

Siku nje ya kipindi na wikendi haziwezi kuchaguliwa.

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

### Seli kubwa

Ukubwa wa seli ni kigezo kimoja cha CSS, --cell-size.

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

### Thamani iliyowekwa na seva

Seva inaweka na kusoma tarehe iliyochaguliwa.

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

### Siku za duara

Siku kama miduara, kwa tarehe moja na kwa kipindi.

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

### Kulia kwenda kushoto

Wiki inaenda kutoka kulia kwenda kushoto.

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

## Kuhusu

Tabia yake (gridi, kibodi, kubadilisha mwezi, `min`, `max` na tarehe zisizopatikana) inatoka kwa `ui-calendar` ya UI SDK; muundo na madarasa ni ya `calendar` ya shadcn/ui.

```heex
<.calendar id="due" value={@due} on_change="due_changed" />
```

`value` ni tarehe ya ISO (`"2026-10-16"`) au `Date`; `nil` kama hakuna. `min`, `max` na `month` hupokea maumbo hayo hayo (`month` pia kama `"2026-10"`). Ukiweka `on_change`, seva hupokea `%{"id" => id, "value" => "2026-10-16"}` mtu anapochagua tarehe.

Seva ndiyo inayomiliki thamani. `value` mpya hufika kwenye ukurasa ulio wazi kupitia `data-moja-value` na hairudishwi kwa seva. Sehemu ya ndani huchorwa mara moja kisha huachiwa UI SDK (`phx-update="ignore"`); `min`, `max` na tarehe zisizopatikana hufika kwa njia hiyo hiyo ya thamani. Mwezi au lugha ikibadilika, kitambulisho cha kifuniko hubadilika pamoja nayo na kalenda huchorwa upya.

### Siku kadhaa na vipindi

`mode="multiple"` humruhusu mtu kuchagua na kuondoa siku nyingi, na `mode="range"` huchukua siku ya kwanza na ya mwisho:

```heex
<.calendar id="stay" mode="range" months={2} value={@stay} on_change="stay_changed" />
```

Orodha huingia na kutoka: `["2026-10-12", "2026-10-16"]`, kwa mpangilio. Kipindi husomwa pia kutoka `Date.Range`, jozi ya `{from, to}` na ramani yenye `from` na `to`. Seva huarifiwa kipindi kikikamilika; `Escape` huacha kipindi kilichoanzwa tu. `min_days` na `max_days` huweka urefu wake, siku za pande zote zikihesabiwa, na hakipiti juu ya siku isiyopatikana bila `allow_unavailable`.

`months` huonyesha miezi kadhaa bega kwa bega, na kwenye simu mmoja chini ya mwingine. `show_week_numbers` huandika namba ya ISO 8601 kabla ya kila wiki, na kuisoma kwa visoma skrini kama jina la safu.

### Lugha

Majina ya miezi na majina mafupi ya siku juu ya gridi hutoka kwa `dgettext("moja_ui", …)`, kwa hiyo hufuata lugha ya Gettext ya ukurasa, kamwe si Kiingereza cha UI SDK. UI SDK huandika majina ya kila siku yanayosomwa na visoma skrini kwa `Intl` ya kivinjari katika lugha hiyo hiyo (`locale`, ambayo chaguo-msingi ni lugha ya Gettext). Wiki huanza Jumatatu, isipokuwa kwa Kiingereza, ambapo huanza Jumapili kama shadcn/ui; tumia `week_starts_on` (0 ni Jumapili) kuchagua.

Kwa kisanduku kinachofungua kalenda, tumia `date_picker`.

## Marejeo ya API

### `<.calendar>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | Kitambulisho cha kalenda. Kitambulisho cha kifuniko hutokana nacho. |
| `mode` | `"single" \| "multiple" \| "range"` | `"single"` | `single` siku moja, `multiple` siku nyingi, au `range` kipindi kutoka siku ya kwanza hadi ya mwisho. |
| `value` | `any` | `nil` | Tarehe iliyochaguliwa: `"2026-10-16"` au `Date`; `nil` kama hakuna. Orodha yake kwa `multiple`; `[from, to]`, `{from, to}` au `Date.Range` kwa `range`. |
| `month` | `any` | `nil` | Mwezi unaoonyeshwa kwanza (`"2026-10"`, au tarehe ndani yake). Chaguo-msingi ni mwezi wa thamani, la sivyo wa leo. |
| `months` | `integer` | `1` | Miezi mingapi inaonyeshwa bega kwa bega. |
| `page_by` | `"month" \| "page"` | `"month"` | Kama vitufe vya mwezi hugeuza mwezi mmoja (`month`) au yote inayoonyeshwa (`page`). |
| `min` | `any` | `nil` | Tarehe ya mapema zaidi inayoweza kuchaguliwa. Vitufe husimama hapo. |
| `max` | `any` | `nil` | Tarehe ya mwisho inayoweza kuchaguliwa. |
| `unavailable` | `list` | `[]` | Tarehe zisizoweza kuchaguliwa (maandishi ya ISO, `Date` au `Date.Range`). Bado hupata kitovu, ili watumiaji wa kibodi wazisikie. |
| `min_days` | `integer` | `nil` | Siku chache zaidi za kipindi, pande zote zikihesabiwa. |
| `max_days` | `integer` | `nil` | Siku nyingi zaidi za kipindi, pande zote zikihesabiwa. |
| `allow_unavailable` | `boolean` | `false` | Huruhusu kipindi kupita juu ya siku zisizopatikana. Bado haziwezi kuwa mwanzo au mwisho. |
| `disabled` | `boolean` | `false` | Hakuna kinachopata kitovu wala kuchaguliwa. |
| `show_outside_days` | `boolean` | `true` | Huonyesha siku za miezi ya kabla na baada pembeni, kama shadcn/ui. |
| `fixed_weeks` | `boolean` | `false` | Safu sita za wiki kila mara, ili urefu usibadilike. |
| `day_shape` | `"square" \| "round"` | `"square"` | Umbo la siku: `square` (pembe za kitufe) au `round` (duara; kwenye kipindi ukanda pia una ncha za duara). |
| `show_week_numbers` | `boolean` | `false` | Huandika namba ya wiki ya ISO 8601 kabla ya kila wiki. |
| `caption` | `"label" \| "dropdown"` | `"label"` | `dropdown` humwezesha mtu kuchagua mwezi na mwaka kutoka orodha mbili. |
| `week_starts_on` | `nil \| 0 \| 1 \| 2 \| 3 \| 4 \| 5 \| 6` | `nil` | Siku ya kwanza ya wiki, 0 ni Jumapili. Chaguo-msingi ni Jumapili kwa Kiingereza, Jumatatu kwa lugha nyingine. |
| `locale` | `string` | `nil` | Lugha ya majina ya siku yanayosomwa na visoma skrini. Chaguo-msingi ni lugha ya Gettext. |
| `today` | `any` | `nil` | Huweka tarehe ya leo (inayowekewa `aria-current`). Chaguo-msingi ni leo kwenye kivinjari. |
| `on_change` | `any` | `nil` | Jina la tukio au `%JS{}`; hupokea `%{"id" => id, "value" => value}`. |
| `target` | `any` | `nil` | `phx-target` kwa `on_change`. |
| `class` | `any` | `nil` | Huunganishwa na madarasa ya kalenda. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye kifuniko. |

### `<.calendar_element>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | Kitambulisho cha kalenda. Kitambulisho cha kifuniko hutokana nacho. |
| `mode` | `string` | `"single"` | `single` siku moja, `multiple` siku nyingi, au `range` kipindi kutoka siku ya kwanza hadi ya mwisho. |
| `value` | `any` | `nil` | Tarehe iliyochaguliwa: `"2026-10-16"` au `Date`; `nil` kama hakuna. Orodha yake kwa `multiple`; `[from, to]`, `{from, to}` au `Date.Range` kwa `range`. |
| `month` | `string` | `nil` | Mwezi unaoonyeshwa kwanza (`"2026-10"`, au tarehe ndani yake). Chaguo-msingi ni mwezi wa thamani, la sivyo wa leo. |
| `months` | `integer` | `1` | Miezi mingapi inaonyeshwa bega kwa bega. |
| `page_by` | `string` | `"month"` | Kama vitufe vya mwezi hugeuza mwezi mmoja (`month`) au yote inayoonyeshwa (`page`). |
| `min_days` | `integer` | `nil` | Siku chache zaidi za kipindi, pande zote zikihesabiwa. |
| `max_days` | `integer` | `nil` | Siku nyingi zaidi za kipindi, pande zote zikihesabiwa. |
| `allow_unavailable` | `boolean` | `false` | Huruhusu kipindi kupita juu ya siku zisizopatikana. Bado haziwezi kuwa mwanzo au mwisho. |
| `show_week_numbers` | `boolean` | `false` | Huandika namba ya wiki ya ISO 8601 kabla ya kila wiki. |
| `phone_month` | `boolean` | `false` | One month on a phone, however many `months` says: a popup has no room for two. |
| `min` | `string` | `nil` | Tarehe ya mapema zaidi inayoweza kuchaguliwa. Vitufe husimama hapo. |
| `max` | `string` | `nil` | Tarehe ya mwisho inayoweza kuchaguliwa. |
| `unavailable` | `list` | `[]` | Tarehe zisizoweza kuchaguliwa (maandishi ya ISO, `Date` au `Date.Range`). Bado hupata kitovu, ili watumiaji wa kibodi wazisikie. |
| `disabled` | `boolean` | `false` | Hakuna kinachopata kitovu wala kuchaguliwa. |
| `show_outside_days` | `boolean` | `true` | Huonyesha siku za miezi ya kabla na baada pembeni, kama shadcn/ui. |
| `fixed_weeks` | `boolean` | `false` | Safu sita za wiki kila mara, ili urefu usibadilike. |
| `day_shape` | `string` | `"square"` | Umbo la siku: `square` (pembe za kitufe) au `round` (duara; kwenye kipindi ukanda pia una ncha za duara). |
| `caption` | `string` | `"label"` | `dropdown` humwezesha mtu kuchagua mwezi na mwaka kutoka orodha mbili. |
| `week_starts_on` (Inahitajika) | `integer` | `—` | Siku ya kwanza ya wiki, 0 ni Jumapili. Chaguo-msingi ni Jumapili kwa Kiingereza, Jumatatu kwa lugha nyingine. |
| `locale` (Inahitajika) | `string` | `—` | Lugha ya majina ya siku yanayosomwa na visoma skrini. Chaguo-msingi ni lugha ya Gettext. |
| `today` | `string` | `nil` | Huweka tarehe ya leo (inayowekewa `aria-current`). Chaguo-msingi ni leo kwenye kivinjari. |
| `class` | `any` | `nil` | Huunganishwa na madarasa ya kalenda. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye kifuniko. |

## Marejeo ya API (Go)

### `ui.Calendar`

`Calendar(p CalendarProps)`

Calendar is a month grid to choose a date, several dates, or a range from.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Kitambulisho cha kalenda. Kitambulisho cha kifuniko hutokana nacho. |
| `Mode` | `string` | `single` siku moja, `multiple` siku nyingi, au `range` kipindi kutoka siku ya kwanza hadi ya mwisho. |
| `Value` | `string` | Value is the chosen ISO date ("2026-10-16") for single mode. |
| `Values` | `[]string` | Values are the chosen ISO dates for multiple or range mode. |
| `Month` | `string` | Mwezi unaoonyeshwa kwanza (`"2026-10"`, au tarehe ndani yake). Chaguo-msingi ni mwezi wa thamani, la sivyo wa leo. |
| `Months` | `int` | Miezi mingapi inaonyeshwa bega kwa bega. |
| `PageBy` | `string` | Kama vitufe vya mwezi hugeuza mwezi mmoja (`month`) au yote inayoonyeshwa (`page`). |
| `Min` | `string` | Tarehe ya mapema zaidi inayoweza kuchaguliwa. Vitufe husimama hapo. |
| `Max` | `string` | Tarehe ya mwisho inayoweza kuchaguliwa. |
| `Unavailable` | `[]string` | Tarehe zisizoweza kuchaguliwa (maandishi ya ISO, `Date` au `Date.Range`). Bado hupata kitovu, ili watumiaji wa kibodi wazisikie. |
| `MinDays` | `*int` | Siku chache zaidi za kipindi, pande zote zikihesabiwa. |
| `MaxDays` | `*int` | Siku nyingi zaidi za kipindi, pande zote zikihesabiwa. |
| `AllowUnavailable` | `bool` | Huruhusu kipindi kupita juu ya siku zisizopatikana. Bado haziwezi kuwa mwanzo au mwisho. |
| `Disabled` | `bool` | Hakuna kinachopata kitovu wala kuchaguliwa. |
| `HideOutsideDays` | `bool` | HideOutsideDays hides days of the months before and after at the edges. |
| `FixedWeeks` | `bool` | Safu sita za wiki kila mara, ili urefu usibadilike. |
| `DayShape` | `string` | Umbo la siku: `square` (pembe za kitufe) au `round` (duara; kwenye kipindi ukanda pia una ncha za duara). |
| `ShowWeekNumbers` | `bool` | Huandika namba ya wiki ya ISO 8601 kabla ya kila wiki. |
| `Caption` | `string` | `dropdown` humwezesha mtu kuchagua mwezi na mwaka kutoka orodha mbili. |
| `WeekStartsOn` | `*int` | Siku ya kwanza ya wiki, 0 ni Jumapili. Chaguo-msingi ni Jumapili kwa Kiingereza, Jumatatu kwa lugha nyingine. |
| `Locale` | `string` | Lugha ya majina ya siku yanayosomwa na visoma skrini. Chaguo-msingi ni lugha ya Gettext. |
| `Today` | `string` | Huweka tarehe ya leo (inayowekewa `aria-current`). Chaguo-msingi ni leo kwenye kivinjari. |
| `OnChange` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
| `Class` | `string` | Huunganishwa na madarasa ya kalenda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: Date Picker Dialog (gridi)

| Kitufe | Kitendo |
| --- | --- |
| `ArrowLeft`, `ArrowRight` | Huenda siku iliyotangulia au inayofuata, hadi mwezi unaofuata inapohitajika |
| `ArrowUp`, `ArrowDown` | Huenda siku ile ile ya wiki iliyotangulia au inayofuata |
| `Home`, `End` | Huenda siku ya kwanza au ya mwisho ya wiki |
| `PageUp`, `PageDown` | Huenda siku ile ile ya mwezi uliotangulia au unaofuata |
| `Shift + PageUp`, `Shift + PageDown` | Huenda siku ile ile ya mwaka uliotangulia au unaofuata |
| `Enter`, `Space` | Huchagua siku yenye kitovu; katika kipindi, ya kwanza kisha ya mwisho |
| `Escape` | Huacha kipindi ambacho siku yake ya mwisho haijachaguliwa |
| `Tab` | Huhama kati ya vitufe vya mwezi na gridi; gridi ni kituo kimoja cha Tab |
