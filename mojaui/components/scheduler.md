# Scheduler

A planning board: people, rooms or vehicles in rows and time across, with bookings to move, stretch and draw, and jobs that wait to be planned.

```elixir
defmodule MyAppWeb.SchedulerCrew do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Scheduler

  def mount(socket),
    do: {:ok, assign(socket, date: ~D[2026-12-29], view: "week", people: people(), jobs: jobs())}

  def handle_event("show", %{"date" => date, "view" => view}, socket),
    do: {:noreply, assign(socket, date: date, view: view)}

  def handle_event("move", params, socket),
    do: {:noreply, update(socket, :jobs, &move(&1, params))}

  defp people do
    electric = "Electricity"
    water = "Water"

    [
      %{
        value: "amina",
        label: "Amina Said",
        note: "Leads the team",
        group: electric
      },
      %{
        value: "baraka",
        label: "Baraka John",
        note: "Electrician",
        group: electric,
        off: [%{start: ~D[2026-12-31], end: ~D[2027-01-01], label: "Leave"}]
      },
      %{
        value: "eshe",
        label: "Eshe Omari",
        note: "Electrician",
        group: electric
      },
      %{
        value: "daudi",
        label: "Daudi Peter",
        note: "Plumber",
        group: water
      },
      %{
        value: "hadija",
        label: "Hadija Rajabu",
        note: "Plumber",
        group: water
      }
    ]
    |> Enum.map(&Map.merge(%{avatar: true, hours: {8, 17}, days: 1..6}, &1))
  end

  defp jobs do
    [
      job(
        "a",
        "Wire the shop",
        "install",
        "amina",
        ~N[2026-12-28 08:00:00],
        7
      ),
      job("b", "Meter check", "visit", "amina", ~N[2026-12-29 09:00:00], 5),
      job(
        "c",
        "New fuse box",
        "install",
        "baraka",
        ~N[2026-12-28 09:00:00],
        8
      ),
      job(
        "d",
        "Lights at the school",
        "repair",
        "baraka",
        ~N[2026-12-30 08:00:00],
        9
      ),
      job(
        "e",
        "Street lamps",
        "repair",
        "eshe",
        ~N[2026-12-29 10:00:00],
        7
      ),
      job("f", "Safety visit", "visit", "eshe", ~N[2026-12-29 13:00:00], 4),
      job(
        "g",
        "Water tank",
        "install",
        "daudi",
        ~N[2026-12-28 08:00:00],
        9
      ),
      job(
        "h",
        "Leaking pipe",
        "repair",
        "daudi",
        ~N[2026-12-30 08:00:00],
        6
      ),
      job("i", "Two taps", "repair", "hadija", ~N[2026-12-29 08:00:00], 6),
      job(
        "j",
        "Pump service",
        "visit",
        "hadija",
        ~N[2026-12-31 09:00:00],
        8
      ),
      %{
        value: "k",
        label: "Broken socket",
        category: "repair",
        minutes: 240
      },
      %{
        value: "l",
        label: "New kitchen",
        category: "install",
        minutes: 540
      },
      %{
        value: "m",
        label: "Meter reading",
        category: "visit",
        minutes: 180,
        badge: "Urgent"
      }
    ]
  end

  defp job(value, label, category, person, start, hours) do
    %{
      value: value,
      label: label,
      category: category,
      resource: person,
      start: start,
      end: NaiveDateTime.add(start, hours * 3600)
    }
  end

  defp categories do
    [
      %{value: "install", label: "Installation", tone: "chart-1"},
      %{value: "repair", label: "Repair", tone: "chart-2"},
      %{value: "visit", label: "Visit", tone: "chart-4"}
    ]
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-4">
      <.scheduler
        id={"#{@id}-board"}
        label="Jobs of the crew"
        name_label="Crew"
        resources={@people}
        events={@jobs}
        categories={categories()}
        date={@date}
        view={@view}
        now={~N[2026-12-29 10:40:00]}
        week_starts_on={1}
        waiting="always"
        load
        on_navigate="show"
        on_move="move"
        target={@myself}
      />
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add scheduler
```

## Usage

```heex
<.scheduler
  id="crew"
  label="Crew"
  resources={@people}
  events={@jobs}
  date={@date}
  view={@view}
  on_navigate="show"
  on_move="move"
/>
```

The rows and the bookings are two lists of maps. A booking without a `start` waits in the list beside the board:

```elixir
people = [
  %{value: "amina", label: "Amina Said", note: "Electrician", group: "Electricity", hours: {8, 17}, days: 1..5},
  %{value: "baraka", label: "Baraka John", off: [%{start: ~D[2027-03-04], end: ~D[2027-03-05], label: "Leave"}]}
]

jobs = [
  %{value: "1", label: "Wire the shop", resource: "amina", start: ~N[2027-03-03 08:00:00], end: ~N[2027-03-03 15:00:00]},
  %{value: "2", label: "Meter check", minutes: 180}
]
```

The board only sends events. Nothing changes until you answer:

```elixir
def handle_event("show", %{"date" => date, "view" => view}, socket),
  do: {:noreply, assign(socket, date: date, view: view)}

def handle_event("move", params, socket) do
  %{jobs: jobs, people: people} = socket.assigns

  if MojaUI.Components.Scheduler.free?(jobs, people, params),
    do: {:noreply, assign(socket, jobs: MojaUI.Components.Scheduler.move(jobs, params))},
    else: {:noreply, socket}
end
```

Load only the bookings on screen: `period/3` gives the first and the last day of a view.

## Composition

```text
scheduler
├── :actions (at the end of the bar)
├── :resource, :let={resource} (the name of a row)
├── :event, :let={event} (what is in a booking)
└── :empty (when there are no rows)
```

## New bookings

With `on_slot_select` a free time can be pressed, or drawn by dragging. `refuse` says at once when a row is taken or away:

```heex
<.scheduler
  id="rooms"
  label="Rooms"
  resources={@rooms}
  events={@bookings}
  view="day"
  first_hour={8}
  last_hour={18}
  refuse={~w(overlap off)}
  on_slot_select="book"
/>
```

```elixir
def handle_event("book", %{"resource" => room, "start" => from, "end" => to}, socket) do
  # Open a form, or write the booking.
end
```

## Examples

### Rooms for a day

Press a free time, or drag over it, for a new booking. The hall takes two at a time; the others refuse a time that is taken.

```elixir
defmodule MyAppWeb.SchedulerRooms do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Scheduler

  def mount(socket),
    do: {:ok, assign(socket, date: ~D[2026-12-29], view: "day", bookings: bookings(), count: 0)}

  def handle_event("show", %{"date" => date, "view" => view}, socket),
    do: {:noreply, assign(socket, date: date, view: view)}

  # The browser only knows what is on screen, so the server looks too.
  def handle_event("move", params, socket) do
    if free?(socket.assigns.bookings, rooms(), params),
      do: {:noreply, update(socket, :bookings, &move(&1, params))},
      else: {:noreply, socket}
  end

  def handle_event("book", params, socket) do
    %{bookings: bookings, count: count} = socket.assigns

    if free?(bookings, rooms(), params) do
      new = %{
        value: "new-#{count + 1}",
        label: "New booking",
        tone: "primary",
        resource: params["resource"],
        start: params["start"],
        end: params["end"]
      }

      {:noreply, assign(socket, bookings: bookings ++ [new], count: count + 1)}
    else
      {:noreply, socket}
    end
  end

  defp rooms do
    [
      %{
        value: "hall",
        label: "Hall",
        note: "Two groups",
        capacity: 2
      },
      %{
        value: "blue",
        label: "Blue room",
        note: "12 seats"
      },
      %{
        value: "green",
        label: "Green room",
        note: "8 seats",
        off: [
          %{
            start: ~N[2026-12-29 12:00:00],
            end: ~N[2026-12-29 14:00:00],
            label: "Cleaning"
          }
        ]
      },
      %{
        value: "studio",
        label: "Studio",
        note: "4 seats",
        hours: {9, 16}
      }
    ]
  end

  defp bookings do
    [
      booking("a", "Choir", "chart-1", "hall", {9, 0}, {11, 30}),
      booking("b", "Dance class", "chart-3", "hall", {10, 0}, {12, 0}),
      booking("c", "Team meeting", "chart-2", "blue", {8, 30}, {10, 0}),
      booking("d", "Interview", "chart-4", "blue", {13, 0}, {14, 30}),
      booking("e", "Sewing group", "chart-3", "green", {9, 0}, {11, 0}),
      booking("f", "Recording", "chart-5", "studio", {11, 0}, {15, 0})
    ]
  end

  defp booking(value, label, tone, room, {h1, m1}, {h2, m2}) do
    %{
      value: value,
      label: label,
      tone: tone,
      resource: room,
      start: NaiveDateTime.new!(~D[2026-12-29], Time.new!(h1, m1, 0)),
      end: NaiveDateTime.new!(~D[2026-12-29], Time.new!(h2, m2, 0))
    }
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-4">
      <.scheduler
        id={"#{@id}-board"}
        label="Bookings of the rooms"
        name_label="Room"
        resources={rooms()}
        events={@bookings}
        date={@date}
        view={@view}
        views={~w(day week)}
        now={~N[2026-12-29 10:40:00]}
        first_hour={8}
        last_hour={18}
        refuse={~w(overlap off)}
        on_navigate="show"
        on_move="move"
        on_slot_select="book"
        target={@myself}
      />
    </div>
    """
  end
end
```

### Cars for a month

Whole days, in low rows. A car that is away for repair cannot be hired out.

```elixir
defmodule MyAppWeb.SchedulerMonth do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Scheduler

  def mount(socket),
    do: {:ok, assign(socket, date: ~D[2026-12-29], view: "month", hires: hires())}

  def handle_event("show", %{"date" => date, "view" => view}, socket),
    do: {:noreply, assign(socket, date: date, view: view)}

  def handle_event("move", params, socket) do
    if free?(socket.assigns.hires, cars(), params),
      do: {:noreply, update(socket, :hires, &move(&1, params))},
      else: {:noreply, socket}
  end

  defp cars do
    small = "Small cars"
    vans = "Vans"

    [
      %{value: "s1", label: gettext("Small %{n}", n: 1), group: small},
      %{value: "s2", label: gettext("Small %{n}", n: 2), group: small},
      %{
        value: "s3",
        label: gettext("Small %{n}", n: 3),
        group: small,
        off: [
          %{start: ~D[2026-12-10], end: ~D[2026-12-16], label: "Repair"}
        ]
      },
      %{value: "v1", label: gettext("Van %{n}", n: 1), group: vans},
      %{value: "v2", label: gettext("Van %{n}", n: 2), group: vans}
    ]
  end

  defp hires do
    [
      hire("a", "Asha K.", "out", "s1", 1, 5),
      hire("b", "Neema J.", "out", "s1", 8, 15),
      hire("c", "Juma R.", "booked", "s1", 21, 30),
      hire("d", "Rehema S.", "out", "s2", 3, 12),
      hire("e", "Baraka M.", "booked", "s2", 18, 24),
      hire("f", "Amina S.", "out", "s3", 2, 8),
      hire("g", "Daudi P.", "booked", "s3", 19, 28),
      hire("h", "Eshe O.", "out", "v1", 5, 19),
      hire("i", "Goma H.", "booked", "v1", 22, 27),
      hire("j", "Hadija R.", "out", "v2", 9, 11),
      hire("k", "Faraji M.", "booked", "v2", 15, 29)
    ]
  end

  defp hire(value, label, category, car, from, to) do
    %{
      value: value,
      label: label,
      category: category,
      resource: car,
      start: Date.new!(2026, 12, from),
      end: Date.new!(2026, 12, to)
    }
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-4">
      <.scheduler
        id={"#{@id}-board"}
        label="Hired cars"
        name_label="Car"
        resources={cars()}
        events={@hires}
        categories={[
          %{value: "out", label: "Hired out", tone: "chart-2"},
          %{value: "booked", label: "Booked", tone: "chart-1"}
        ]}
        date={@date}
        view={@view}
        views={~w(weeks month)}
        now={~N[2026-12-17 09:00:00]}
        size="sm"
        name_width="9rem"
        refuse={~w(overlap off)}
        on_navigate="show"
        on_move="move"
        target={@myself}
      />
    </div>
    """
  end
end
```

### The server says no

The browser lets you drop it anywhere, but the server keeps a table for one party at a time. A booking that does not fit goes back.

```elixir
defmodule MyAppWeb.SchedulerRefused do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Scheduler

  def mount(socket), do: {:ok, assign(socket, tables: tables(), parties: parties())}

  def handle_event("move", params, socket) do
    if free?(socket.assigns.parties, socket.assigns.tables, params),
      do: {:noreply, update(socket, :parties, &move(&1, params))},
      else: {:noreply, socket}
  end

  defp tables,
    do: for(n <- 1..3, do: %{value: n, label: gettext("Table %{n}", n: n)})

  defp parties do
    [
      %{
        value: "a",
        label: "Asha, 4",
        resource: 1,
        start: ~N[2026-12-29 18:00:00],
        end: ~N[2026-12-29 20:00:00]
      },
      %{
        value: "b",
        label: "Juma, 2",
        resource: 2,
        start: ~N[2026-12-29 18:30:00],
        end: ~N[2026-12-29 20:00:00]
      },
      %{
        value: "c",
        label: "Neema, 6",
        resource: 2,
        start: ~N[2026-12-29 20:30:00],
        end: ~N[2026-12-29 22:30:00]
      },
      %{
        value: "d",
        label: "Fixed",
        resource: 3,
        start: ~N[2026-12-29 19:00:00],
        end: ~N[2026-12-29 21:00:00],
        disabled: true,
        tone: "muted"
      }
    ]
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-4">
      <.scheduler
        id={"#{@id}-board"}
        label="Tables tonight"
        resources={@tables}
        events={@parties}
        date={~D[2026-12-29]}
        view="day"
        now_line={false}
        first_hour={17}
        last_hour={24}
        step={30}
        name_width="7rem"
        variant="edge"
        on_move="move"
        target={@myself}
      />
    </div>
    """
  end
end
```

### Looks and heights

`variant` is `soft`, `outline` or `edge`, and `size` is `sm`, `default` or `lg`. What is in a booking can be yours too.

```elixir
defmodule MyAppWeb.SchedulerLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Scheduler

  defp rows,
    do: [
      %{value: "1", label: "Desk 1"},
      %{value: "2", label: "Desk 2"}
    ]

  defp events do
    [
      event("a", "Loan", "chart-1", "1", 9, 11),
      event("b", "New account", "chart-2", "1", 13, 15),
      event("c", "Card", "chart-4", "2", 10, 12),
      event("d", "Savings", "chart-3", "2", 14, 17)
    ]
  end

  defp event(value, label, tone, row, from, to) do
    %{
      value: value,
      label: label,
      note: "Asha K.",
      tone: tone,
      resource: row,
      start: NaiveDateTime.new!(~D[2026-12-29], Time.new!(from, 0, 0)),
      end: NaiveDateTime.new!(~D[2026-12-29], Time.new!(to, 0, 0))
    }
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full gap-6 p-4">
      <.scheduler
        :for={{variant, size} <- [{"soft", "sm"}, {"outline", "default"}, {"edge", "lg"}]}
        id={"#{@id}-#{variant}"}
        label={variant}
        resources={rows()}
        events={events()}
        date={~D[2026-12-29]}
        view="day"
        now_line={false}
        first_hour={8}
        last_hour={18}
        name_width="8rem"
        variant={variant}
        size={size}
      />
      <.scheduler
        id={"#{@id}-own"}
        label="Your own content"
        resources={rows()}
        events={events()}
        date={~D[2026-12-29]}
        view="day"
        now_line={false}
        first_hour={8}
        last_hour={18}
        name_width="8rem"
        time_format="12"
      >
        <:event :let={event}>
          <span class="block truncate">{event.note}</span>
          <span class="block truncate font-semibold">{event.label}</span>
        </:event>
      </.scheduler>
    </div>
    """
  end
end
```

### Only to look at

Without events for the server nothing moves. Two bookings that do not fit are marked.

```elixir
defmodule MyAppWeb.SchedulerReadonly do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Scheduler

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-4">
      <.scheduler
        id={"#{@id}-board"}
        label="Shifts"
        date={~D[2026-12-29]}
        view="week"
        week_starts_on={1}
        weekends={false}
        now={~N[2026-12-29 10:40:00]}
        time_format="12"
        resources={[
          %{value: "asha", label: "Asha K.", avatar: true},
          %{value: "juma", label: "Juma R.", avatar: true}
        ]}
        events={[
          %{
            value: "a",
            label: "Shop",
            resource: "asha",
            tone: "chart-1",
            start: ~N[2026-12-28 08:00:00],
            end: ~N[2026-12-28 16:00:00]
          },
          %{
            value: "b",
            label: "Office",
            resource: "asha",
            tone: "chart-2",
            start: ~N[2026-12-29 08:00:00],
            end: ~N[2026-12-29 15:00:00]
          },
          %{
            value: "c",
            label: "Shop",
            resource: "asha",
            tone: "chart-1",
            start: ~N[2026-12-29 12:00:00],
            end: ~N[2026-12-29 18:00:00]
          },
          %{
            value: "d",
            label: "Leave",
            resource: "juma",
            tone: "muted",
            start: ~D[2026-12-29],
            end: ~D[2026-12-31]
          }
        ]}
      />
    </div>
    """
  end
end
```

## About

<.scheduler id="crew" label="Crew" resources={@people} events={@jobs} date={@date} view={@view}
      on_navigate="show" on_move="move" />

    def handle_event("show", %{"date" => date, "view" => view}, socket),
      do: {:noreply, assign(socket, date: date, view: view)}

    def handle_event("move", params, socket),
      do: {:noreply, update(socket, :jobs, &move(&1, params))}

For the diary of one person take `event_calendar`, and for tasks that wait for each other `gantt`.

### Rows

`resources` is a list of maps (atom or string keys):

  * `value` (unique) and `label`;
  * `note`: a second line, such as a trade or a number plate;
  * `group`: rows with the same group stand together under its name, which folds them away;
  * `avatar`: `true` for the initials, or the address of a picture; or `icon`;
  * `hours`: when it can be booked, `{8, 17}`, and `days`, the days of the week, such as `1..5`.
    The rest has a hatched ground;
  * `off`: a list of maps with `start`, `end` and `label`, such as leave or a repair;
  * `capacity`: how many bookings fit at one time. Defaults to 1.

### Events

`events` is a list of maps:

  * `value` (unique), `label` and `resource`, the `value` of its row;
  * `start` and `end`: a `NaiveDateTime`, a `DateTime` (shown in its own time zone) or an ISO string. Two
    `Date`s are whole days, and `end` is the last one. Without `end` it lasts an hour;
  * `category`, one of `categories`, or `tone`, a chart or a status colour of the theme. The name of the
    category is read out too;
  * `note`, `icon` and `badge`, a few letters at its end;
  * `disabled`: it cannot be moved.

An event with no `start` waits to be planned. It stands in the list beside the board, `minutes`
long, and is dragged from there into a row, or back again. `waiting` says when the list is there.

Bookings of a row that overlap lie under each other. More of them than its `capacity` have a warning sign.

### Views

`day` shows the hours from `first_hour` to `last_hour`, `week` seven days, `weeks` fourteen and `month` a
month. `views` says which ones a person may choose. `on_navigate` is sent with `date` and
`view`; without it there are no such buttons. `period/3` says which days to fetch.

### Planning

With `on_move` a booking is dragged to another time or row, and its ends make it longer or shorter: by
`step` minutes in a day, by half an hour in a week, and by whole days in the longer views. The event has
`item`, `resource`, `start`, `end` and `all_day`, or `waiting` when it went back to the list, and
`move/2` writes it into yours. The copy waits at its new place for the answer; if the server does not
move the booking, it goes back. A patch in the middle of a drag does not end it.

`refuse={~w(overlap off)}` says while dragging that a row is taken, or not there. The browser only knows
what is on screen, so ask `free?/3` on the server too:

    def handle_event("move", params, socket) do
      if free?(socket.assigns.jobs, socket.assigns.people, params), do: …

`on_slot_select` is sent with `resource`, `start` and `end` for a free time that is pressed, or drawn by
dragging. `on_select` is sent with `item`, and `on_resource_select` with `resource`.

`load` shows under each name how much of its time is booked in the period.

## API Reference

### `<.scheduler>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` |  |
| `label` (Required) | `string` | `—` | The board's name for a screen reader. |
| `resources` (Required) | `list` | `—` | The rows, see above. |
| `events` | `list` | `[]` | The bookings, see above. |
| `date` | `any` | `nil` | Any day of the period that is shown. Defaults to today. |
| `view` | `"day" \| "week" \| "weeks" \| "month"` | `"week"` |  |
| `views` | `list` | `["day", "week", "weeks", "month"]` | The views a person may choose. One hides the choice. |
| `now` | `any` | `nil` | The present time in the person's time zone. Defaults to the server's clock. |
| `now_line` | `boolean` | `true` | The line of the present time. |
| `categories` | `list` | `[]` | Maps with `value`, `label` and `tone`. |
| `legend` | `boolean` | `true` | The categories and their colours under the board. |
| `first_hour` | `integer` | `7` |  |
| `last_hour` | `integer` | `19` | 24 is midnight. |
| `step` | `integer` | `15` | By how many minutes a booking moves in a day. |
| `slot_minutes` | `integer` | `60` | How long a free time is that is pressed. |
| `weekends` | `boolean` | `true` | Whether Saturday and Sunday are shown. |
| `week_starts_on` | `nil \| 0 \| 1 \| 2 \| 3 \| 4 \| 5 \| 6` | `nil` | 0 is Sunday. Defaults to Sunday in English and Monday otherwise. |
| `time_format` | `"24" \| "12"` | `"24"` |  |
| `size` | `"sm" \| "default" \| "lg"` | `"default"` | How high a booking is. |
| `variant` | `"soft" \| "outline" \| "edge"` | `"soft"` | A tinted box, a box with a dot, or a plain box with a coloured edge. |
| `name_width` | `string` | `"12rem"` | How wide the column of names is. |
| `name_label` | `string` | `nil` | The heading over the names. |
| `column_width` | `integer` | `nil` | The least width of an hour or a day, in pixels. |
| `load` | `boolean` | `false` | Shows how much of its time each row is booked. |
| `conflicts` | `boolean` | `true` | Marks bookings that do not fit beside each other. |
| `waiting` | `"auto" \| "always" \| "none"` | `"auto"` | The list of what is not planned: when there is any, always, or never. |
| `waiting_label` | `string` | `nil` | The heading of that list. |
| `movable` | `boolean` | `true` | With `on_move`: bookings move. |
| `resizable` | `boolean` | `true` | With `on_move`: bookings get longer or shorter. |
| `refuse` | `list` | `[]` | What cannot be done by dragging: `overlap`, and `off`, outside the hours of the row. |
| `on_navigate` | `any` | `nil` | Event name or `%JS{}`; receives `date` and `view`. |
| `on_select` | `any` | `nil` | Event name or `%JS{}`; receives `item`. |
| `on_slot_select` | `any` | `nil` | Event name or `%JS{}`; receives `resource`, `start` and `end`. |
| `on_resource_select` | `any` | `nil` | Event name or `%JS{}`; receives `resource`. |
| `on_move` | `any` | `nil` | Event name or `%JS{}`; receives `item`, `resource`, `start`, `end` and `all_day`, or `item` and `waiting`. |
| `target` | `any` | `nil` | `phx-target` for the events. |
| `loading` | `boolean` | `false` | The bookings are on their way: they are faint. |
| `class` | `any` | `nil` | `max-h-96` makes the rows scroll under the head. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `resource` |  | The name of a row, in place of its label; `:let` is the map you gave. |
| `event` |  | What is in a booking; `:let` is the map you gave. |
| `actions` |  | At the end of the bar, such as a button for a new booking. |
| `empty` |  | In place of the rows when there are none. |

## Keyboard

Pattern: none

| Key | Action |
| --- | --- |
| `Tab` | Moves between the bar, the names, the bookings, the free times and the list. The bookings are one stop, and so are the free times |
| `ArrowLeft`, `ArrowRight` | Moves to the booking before or after in the row; on a free time, a step back or on |
| `ArrowUp`, `ArrowDown` | Moves to the row above or below |
| `Home`, `End` | Moves to the first or the last booking of the row; on a free time, to the first or the last time |
| `Enter`, `Space` | Chooses the booking or the free time |
| `Shift + ArrowLeft`, `Shift + ArrowRight` | Moves a booking by a step; on a free time, makes it longer or shorter |
| `Shift + ArrowUp`, `Shift + ArrowDown` | Moves a booking to the row above or below |
| `Alt + Shift + ArrowLeft`, `Alt + Shift + ArrowRight` | Moves the end of a booking by a step |
| `Shift + Delete` | Puts a booking back into the list |
| `Shift + ArrowDown` in the list | Plans the booking in the first row that has room |
| `Escape` | Ends a drag, and the booking goes back |
