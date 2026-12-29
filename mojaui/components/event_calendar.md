# Event Calendar

Events in a month, a week, a day, a list or lanes, which a person can choose, move, stretch and draw.

```elixir
defmodule MyAppWeb.EventCalendarBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.EventCalendar

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:events, fn -> events() end)
     |> assign_new(:date, fn -> ~D[2027-03-10] end)
     |> assign_new(:view, fn -> "month" end)}
  end

  @impl true
  def handle_event("show", %{"date" => date, "view" => view}, socket),
    do: {:noreply, assign(socket, date: date, view: view)}

  defp events do
    [
      %{
        value: "fair",
        label: "Farm fair",
        category: "field",
        start: ~D[2027-03-09],
        end: ~D[2027-03-11],
        note: "Show ground"
      },
      %{
        value: "leave",
        label: "One of us on leave",
        category: "away",
        start: ~D[2027-03-12],
        end: ~D[2027-03-16]
      },
      %{
        value: "standup",
        label: "Morning meeting",
        category: "office",
        start: ~N[2027-03-10 08:30:00],
        end: ~N[2027-03-10 09:00:00]
      },
      %{
        value: "visit",
        label: "Visit the north farm",
        category: "field",
        start: ~N[2027-03-10 09:30:00],
        end: ~N[2027-03-10 12:00:00],
        note: "Two hours by road"
      },
      %{
        value: "call",
        label: "Call the bank",
        category: "office",
        start: ~N[2027-03-10 10:00:00],
        end: ~N[2027-03-10 11:00:00]
      },
      %{
        value: "stock",
        label: "Count the stock",
        category: "office",
        start: ~N[2027-03-10 10:30:00],
        end: ~N[2027-03-10 13:00:00]
      },
      %{
        value: "pay",
        label: "Pay day",
        category: "office",
        start: ~D[2027-03-08]
      },
      %{
        value: "order",
        label: "Order the seed",
        category: "office",
        start: ~N[2027-03-08 10:00:00],
        end: ~N[2027-03-08 11:30:00]
      },
      %{
        value: "training",
        label: "Training",
        category: "field",
        start: ~N[2027-03-12 09:00:00],
        end: ~N[2027-03-12 12:00:00]
      },
      %{
        value: "delivery",
        label: "Seed delivery",
        category: "field",
        start: ~N[2027-03-23 07:00:00],
        end: ~N[2027-03-23 08:00:00]
      }
    ]
  end

  defp categories do
    [
      %{value: "office", label: "Office", tone: "chart-1"},
      %{value: "field", label: "In the field", tone: "chart-3"},
      %{value: "away", label: "Away", tone: "chart-2"}
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.event_calendar
        id="diary-basic"
        label="Diary"
        events={@events}
        date={@date}
        view={@view}
        now={~N[2027-03-10 10:20:00]}
        on_navigate="show"
        target={@myself}
        categories={categories()}
      />
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add event_calendar
```

## Usage

```heex
<.event_calendar
  id="diary"
  label="Diary"
  date={@date}
  view={@view}
  events={@events}
  on_navigate="show"
/>
```

The arrows and the views only send `on_navigate`. Nothing changes until you answer:

```elixir
def handle_event("show", %{"date" => date, "view" => view}, socket),
  do: {:noreply, assign(socket, date: date, view: view)}
```

An event with times has a `NaiveDateTime`; one of whole days has a `Date`, and its `end` is its last day.

```elixir
[
  %{value: "1", label: "Morning meeting", start: ~N[2027-03-10 09:00:00], end: ~N[2027-03-10 10:30:00]},
  %{value: "2", label: "Training", start: ~D[2027-03-12], end: ~D[2027-03-13]}
]
```

Load only the events on screen: `period/3` gives the first and the last day of a view.

## Composition

```text
event_calendar
├── :actions (at the end of the bar)
├── :event, :let={event} (by the hour, and agenda)
├── :lane, :let={lane} (the heading of a lane)
└── :footer (in a row below)
```

## Move events

With `on_move` an event can be dragged, or moved with `Shift` and the arrow keys:

```heex
<.event_calendar
  id="diary"
  label="Diary"
  date={@date}
  view="week"
  events={@events}
  on_navigate="show"
  on_move="move"
/>
```

```elixir
def handle_event("move", params, socket),
  do: {:noreply, update(socket, :events, &MojaUI.Components.EventCalendar.move(&1, params))}
```

The two ends are dragged too, or moved with `Alt + Shift` and `Ctrl + Shift` and the arrow keys; the same event is sent. `resizable={false}` turns that off.

To refuse a move, leave `events` as they were: the event goes back. Say why beside the calendar or in a toast.

## Load what is shown

Fetch the events of the days on screen, and hold their place meanwhile:

```elixir
def handle_event("show", %{"date" => date, "view" => view}, socket) do
  {from, to} = MojaUI.Components.EventCalendar.period(view, date)

  {:noreply,
   socket
   |> assign(date: date, view: view, events: [], loading: true)
   |> start_async(:events, fn -> Diary.events(from, to) end)}
end

def handle_async(:events, {:ok, events}, socket),
  do: {:noreply, assign(socket, events: events, loading: false)}
```

```heex
<.event_calendar id="diary" label="Diary" events={@events} loading={@loading} on_navigate="show" />
```

## Look of an event

A colour comes from `tone`, or from the event's `category`, which also makes the legend. A dot stands before the text; `icon` or `avatars` take its place, and `badge` is at the end:

```elixir
[
  %{value: "1", label: "Drawings", tone: "chart-5", icon: "palette", start: ~D[2027-03-10], end: ~D[2027-03-12]},
  %{value: "2", label: "Review", avatars: [%{name: "Amina Juma"}], start: ~N[2027-03-10 11:00:00]},
  %{value: "3", label: "Call", badge: "30m", start: ~N[2027-03-10 14:00:00]}
]
```

## Settings

`on_settings` adds the button "Settings". You keep a map and spread it on the component:

```heex
<.event_calendar id="diary" label="Diary" events={@events} on_settings="settings" {@settings} />
```

```elixir
def handle_event("settings", params, socket),
  do: {:noreply, update(socket, :settings, &MojaUI.Components.EventCalendar.settings(&1, params))}
```

Start with `%{}`, or with what the person chose the last time. Each setting is an attribute too, so `week_numbers` or `weekends={false}` work without the button.

## The present time

Give `now` in the person's own time zone. Without it the line shows the time of the server.

## Events that repeat

Give the event a rule. `weekdays` go from 1, Monday, to 7:

```elixir
%{
  value: "standup",
  label: "Morning meeting",
  start: ~N[2027-03-01 08:30:00],
  end: ~N[2027-03-01 09:00:00],
  repeat: %{every: "week", weekdays: [1, 3], until: ~D[2027-06-30]}
}
```

A move then has `repeat_day`. Keep the message and ask, or decide yourself:

```elixir
def handle_event("move", %{"repeat_day" => _day} = params, socket),
  do: {:noreply, assign(socket, asked: params)}

def handle_event("answer", %{"which" => which}, socket) when which in ["one", "all"] do
  events = EventCalendar.move(socket.assigns.events, socket.assigns.asked, repeat: which)
  {:noreply, assign(socket, events: events, asked: nil)}
end
```

For a reminder or a report, `MojaUI.Repeat.expand(events, from, to)` gives the same days.

## Lanes

```heex
<.event_calendar
  id="rooms"
  label="Rooms"
  view="lanes"
  events={@events}
  lanes={[%{value: "hall", label: "Hall", note: "60 seats"}, %{value: "store", label: "Store room"}]}
  on_move="move"
/>
```

An event says where it is with `lane: "hall"`, and a move sends the new `lane`.

## Time zones

Elixir knows only UTC. For any other zone, add a time zone database to your app, such as the package `tz`, and name it in `config/config.exs`:

```elixir
config :elixir, :time_zone_database, Tz.TimeZoneDatabase
```

Then `time_zone="Africa/Nairobi"` shows every `DateTime` by the clock there. Without a database this raises an error that says what is missing.

## Examples

### Everything in one box

The menu beside "Today" has all the views and their keys. "Settings" changes what is shown and what can be moved; the server keeps it.

```elixir
defmodule MyAppWeb.EventCalendarTeam do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.EventCalendar

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:events, fn -> events() end)
     |> assign_new(:date, fn -> ~D[2026-12-29] end)
     |> assign_new(:view, fn -> "month" end)
     |> assign_new(:settings, fn -> %{time_format: "12"} end)}
  end

  @impl true
  def handle_event("show", %{"date" => date, "view" => view}, socket),
    do: {:noreply, assign(socket, date: date, view: view)}

  def handle_event("move", params, socket),
    do: {:noreply, update(socket, :events, &move(&1, params))}

  def handle_event("settings", params, socket),
    do: {:noreply, update(socket, :settings, &settings(&1, params))}

  def handle_event("add", params, socket) do
    new = %{
      value: "new-#{length(socket.assigns.events)}",
      label: "New event",
      tone: "chart-1",
      lane: params["lane"] || "north",
      all_day: params["all_day"] == "true",
      start: params["start"] || ~N[2026-12-29 13:00:00],
      end: params["end"] || ~N[2026-12-29 14:00:00]
    }

    {:noreply, update(socket, :events, &(&1 ++ [new]))}
  end

  defp events do
    [
      %{
        value: "meeting",
        label: "Morning meeting",
        lane: "north",
        start: ~N[2026-12-28 09:00:00],
        end: ~N[2026-12-28 09:30:00]
      },
      %{
        value: "plans",
        label: "Review the plans",
        tone: "chart-5",
        lane: "south",
        avatars: [
          %{name: "Amina Juma", tone: "chart-5"},
          %{name: "Baraka Mushi", tone: "chart-3"}
        ],
        start: ~N[2026-12-29 11:00:00],
        end: ~N[2026-12-29 12:00:00]
      },
      %{
        value: "visit",
        label: "Visit the farm",
        tone: "chart-3",
        lane: "office",
        start: ~N[2026-12-30 15:00:00],
        end: ~N[2026-12-30 16:00:00]
      },
      %{
        value: "order",
        label: "Order the seed",
        tone: "chart-1",
        lane: "north",
        start: ~N[2026-12-31 10:00:00],
        end: ~N[2026-12-31 11:30:00]
      },
      %{
        value: "call",
        label: "Call the bank",
        tone: "chart-2",
        lane: "south",
        badge: "30m",
        start: ~N[2027-01-01 14:00:00],
        end: ~N[2027-01-01 15:00:00]
      },
      %{
        value: "fair",
        label: "Farm fair",
        tone: "chart-4",
        start: ~D[2026-12-31],
        end: ~D[2027-01-01]
      },
      %{
        value: "training",
        label: "Training",
        tone: "info",
        lane: "office",
        start: ~N[2027-01-05 09:30:00],
        end: ~N[2027-01-05 10:30:00]
      },
      %{
        value: "stock",
        label: "Count the stock",
        tone: "success",
        lane: "north",
        start: ~N[2027-01-13 13:00:00],
        end: ~N[2027-01-13 14:30:00]
      }
    ]
  end

  defp lanes do
    [
      %{value: "north", label: "North farm"},
      %{value: "south", label: "South farm"},
      %{value: "office", label: "Office"}
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.event_calendar
        id="diary-team"
        label="Diary"
        events={@events}
        lanes={lanes()}
        date={@date}
        view={@view}
        now={~N[2026-12-29 07:42:00]}
        on_navigate="show"
        on_move="move"
        on_slot_select="add"
        on_settings="settings"
        target={@myself}
        {@settings}
      >
        <:actions>
          <.button size="sm" phx-click="add" phx-target={@myself}>
            <.icon name="plus" /> New event
          </.button>
        </:actions>
      </.event_calendar>
    </div>
    """
  end
end
```

### Projects over many days

A picture in place of the dot. Drag an end of a bar to make the project longer or shorter.

```elixir
defmodule MyAppWeb.EventCalendarProjects do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.EventCalendar

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:events, fn -> events() end)
     |> assign_new(:date, fn -> ~D[2026-12-29] end)}
  end

  @impl true
  def handle_event("show", %{"date" => date}, socket), do: {:noreply, assign(socket, date: date)}

  def handle_event("move", params, socket),
    do: {:noreply, update(socket, :events, &move(&1, params))}

  def handle_event("add", %{"days" => days}, socket) do
    long = if days == "3", do: 2, else: 0

    new = %{
      value: "new-#{length(socket.assigns.events)}",
      label:
        if(long == 0,
          do: "Goal",
          else: "New project"
        ),
      category: "plan",
      icon: if(long == 0, do: "star", else: "globe"),
      start: ~D[2026-12-29],
      end: Date.add(~D[2026-12-29], long)
    }

    {:noreply, socket |> assign(date: ~D[2026-12-29]) |> update(:events, &(&1 ++ [new]))}
  end

  defp events do
    [
      %{
        value: "welcome",
        label: "Welcome new members",
        category: "plan",
        icon: "globe",
        start: ~D[2026-12-26],
        end: ~D[2026-12-28]
      },
      %{
        value: "drawings",
        label: "Drawings for the shop",
        category: "design",
        icon: "palette",
        start: ~D[2026-12-29],
        end: ~D[2026-12-31]
      },
      %{
        value: "pump",
        label: "New water pump",
        category: "build",
        icon: "file-code",
        start: ~D[2026-12-30],
        end: ~D[2027-01-02]
      },
      %{
        value: "radio",
        label: "On the radio",
        category: "tell",
        icon: "bell",
        start: ~D[2026-12-31],
        end: ~D[2027-01-01]
      },
      %{
        value: "sign",
        label: "A new sign",
        category: "design",
        icon: "palette",
        start: ~D[2027-01-05],
        end: ~D[2027-01-06]
      },
      %{
        value: "market",
        label: "Market week",
        category: "tell",
        icon: "bell",
        start: ~D[2027-01-06],
        end: ~D[2027-01-09]
      }
    ]
  end

  defp kinds do
    [
      %{value: "design", label: "Design", tone: "chart-5"},
      %{value: "build", label: "Building work", tone: "chart-1"},
      %{value: "tell", label: "Telling people", tone: "chart-2"},
      %{value: "plan", label: "Planning", tone: "chart-3"}
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.event_calendar
        id="diary-projects"
        label="Projects"
        events={@events}
        categories={kinds()}
        date={@date}
        views={["month"]}
        week_starts_on={1}
        now={~N[2026-12-29 07:42:00]}
        on_navigate="show"
        on_move="move"
        target={@myself}
      >
        <:actions>
          <.button
            size="sm"
            variant="outline"
            phx-click="add"
            phx-value-days="1"
            phx-target={@myself}
          >
            <.icon name="star" /> Goal
          </.button>
          <.button size="sm" phx-click="add" phx-value-days="3" phx-target={@myself}>
            <.icon name="plus" /> New project
          </.button>
        </:actions>
      </.event_calendar>
    </div>
    """
  end
end
```

### A day for four rooms

The four states have a colour each, and the legend is in the row below. A time that is taken is refused while you drag.

```elixir
defmodule MyAppWeb.EventCalendarRooms do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.EventCalendar

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:events, fn -> events() end)
     |> assign_new(:date, fn -> ~D[2026-12-29] end)}
  end

  @impl true
  def handle_event("show", %{"date" => date}, socket), do: {:noreply, assign(socket, date: date)}

  # The browser only knows what is on screen, so the server looks too.
  def handle_event("move", params, socket) do
    if free?(socket.assigns.events, params),
      do: {:noreply, update(socket, :events, &move(&1, params))},
      else: {:noreply, socket}
  end

  def handle_event("add", params, socket) do
    params =
      Map.merge(
        %{"lane" => "104", "start" => "2026-12-29T09:00:00", "end" => "2026-12-29T10:00:00"},
        params
      )

    new = %{
      value: "new-#{length(socket.assigns.events)}",
      label: "New booking",
      category: "in",
      lane: params["lane"],
      all_day: params["all_day"] == "true",
      start: params["start"],
      end: params["end"]
    }

    if free?(socket.assigns.events, params),
      do: {:noreply, update(socket, :events, &(&1 ++ [new]))},
      else: {:noreply, socket}
  end

  # ISO 8601 times of one form are in order as text.
  defp free?(events, params) do
    not Enum.any?(events, fn event ->
      event.value != params["item"] and event.lane == params["lane"] and
        text(event.start) < params["end"] and params["start"] < text(event.end)
    end)
  end

  defp text(%NaiveDateTime{} = at), do: NaiveDateTime.to_iso8601(at)
  defp text(at), do: to_string(at)

  defp events do
    [
      %{
        value: "a",
        label: "Taken by a guest",
        category: "taken",
        lane: "101",
        start: ~N[2026-12-29 08:00:00],
        end: ~N[2026-12-29 10:00:00]
      },
      %{
        value: "b",
        label: "Guest leaves",
        category: "out",
        lane: "101",
        start: ~N[2026-12-29 10:00:00],
        end: ~N[2026-12-29 10:30:00]
      },
      %{
        value: "c",
        label: "Cleaning",
        category: "clean",
        lane: "101",
        start: ~N[2026-12-29 10:30:00],
        end: ~N[2026-12-29 12:00:00]
      },
      %{
        value: "d",
        label: "Guest arrives",
        category: "in",
        lane: "101",
        start: ~N[2026-12-29 14:00:00],
        end: ~N[2026-12-29 15:00:00]
      },
      %{
        value: "e",
        label: "Taken by a group",
        category: "taken",
        lane: "102",
        start: ~N[2026-12-29 08:00:00],
        end: ~N[2026-12-29 16:00:00]
      },
      %{
        value: "f",
        label: "Guest leaves",
        category: "out",
        lane: "103",
        start: ~N[2026-12-29 11:00:00],
        end: ~N[2026-12-29 11:30:00]
      },
      %{
        value: "g",
        label: "Deep clean",
        category: "clean",
        lane: "103",
        start: ~N[2026-12-29 11:30:00],
        end: ~N[2026-12-29 13:00:00]
      },
      %{
        value: "h",
        label: "Guest arrives",
        category: "in",
        lane: "103",
        start: ~N[2026-12-29 15:00:00],
        end: ~N[2026-12-29 16:00:00]
      },
      %{
        value: "i",
        label: "Cleaning",
        category: "clean",
        lane: "104",
        start: ~N[2026-12-29 08:00:00],
        end: ~N[2026-12-29 09:30:00]
      },
      %{
        value: "j",
        label: "Guest arrives",
        category: "in",
        lane: "104",
        start: ~N[2026-12-29 10:00:00],
        end: ~N[2026-12-29 11:00:00]
      },
      %{
        value: "k",
        label: "Taken by a guest",
        category: "taken",
        lane: "104",
        start: ~N[2026-12-29 11:00:00],
        end: ~N[2026-12-29 20:00:00]
      }
    ]
  end

  defp rooms do
    for number <- 101..104,
        do: %{
          value: to_string(number),
          label: gettext("Room %{number}", number: number)
        }
  end

  defp states do
    [
      %{value: "taken", label: "Taken", tone: "success"},
      %{value: "out", label: "Guest leaves", tone: "chart-4"},
      %{value: "clean", label: "Cleaning", tone: "chart-3"},
      %{value: "in", label: "Guest arrives", tone: "chart-1"}
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.event_calendar
        id="diary-rooms"
        label="Rooms"
        events={@events}
        lanes={rooms()}
        categories={states()}
        date={@date}
        view="lanes"
        views={["lanes"]}
        now={~N[2026-12-29 07:42:00]}
        first_hour={8}
        last_hour={20}
        time_format="12"
        overlap={false}
        on_navigate="show"
        on_move="move"
        on_slot_select="add"
        target={@myself}
      >
        <:actions>
          <.button size="sm" phx-click="add" phx-target={@myself}>
            <.icon name="plus" /> New booking
          </.button>
        </:actions>
      </.event_calendar>
    </div>
    """
  end
end
```

### Book by dragging

Drag over free time, or hold Shift and press the arrow keys, then Enter. What an event shows is your own.

```elixir
defmodule MyAppWeb.EventCalendarAppointments do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Avatar
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.EventCalendar

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:events, fn -> events() end)
     |> assign_new(:date, fn -> ~D[2026-12-29] end)
     |> assign_new(:view, fn -> "day" end)}
  end

  @impl true
  def handle_event("show", %{"date" => date, "view" => view}, socket),
    do: {:noreply, assign(socket, date: date, view: view)}

  def handle_event("book", params, socket) do
    params =
      Map.merge(%{"start" => "2026-12-29T13:00:00", "end" => "2026-12-29T13:45:00"}, params)

    with {:ok, start} <- NaiveDateTime.from_iso8601(params["start"]),
         {:ok, finish} <- NaiveDateTime.from_iso8601(params["end"]),
         true <- free?(socket.assigns.events, start, finish) do
      new = %{
        value: "new-#{length(socket.assigns.events)}",
        label: "New appointment",
        what: "First visit",
        tone: "chart-3",
        start: start,
        end: finish
      }

      {:noreply, update(socket, :events, &(&1 ++ [new]))}
    else
      _taken_or_a_whole_day -> {:noreply, socket}
    end
  end

  defp free?(events, start, finish) do
    not Enum.any?(events, fn event ->
      NaiveDateTime.compare(event.start, finish) == :lt and
        NaiveDateTime.compare(start, event.end) == :lt
    end)
  end

  defp events do
    [
      %{
        value: "one",
        label: "Amina Juma",
        what: "First visit",
        tone: "chart-5",
        start: ~N[2026-12-29 09:00:00],
        end: ~N[2026-12-29 09:45:00]
      },
      %{
        value: "two",
        label: "Baraka Mushi",
        what: "Follow-up",
        tone: "chart-1",
        start: ~N[2026-12-29 11:00:00],
        end: ~N[2026-12-29 11:45:00]
      },
      %{
        value: "three",
        label: "Neema Kileo",
        what: "Eye test",
        tone: "chart-2",
        start: ~N[2026-12-29 14:00:00],
        end: ~N[2026-12-29 15:00:00]
      },
      %{
        value: "four",
        label: "Juma Ally",
        what: "Exercise",
        tone: "chart-4",
        start: ~N[2026-12-29 16:00:00],
        end: ~N[2026-12-29 17:00:00]
      }
    ]
  end

  defp initials(name), do: name |> String.split() |> Enum.map_join(&String.first/1)

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.event_calendar
        id="diary-appointments"
        label="Appointments"
        events={@events}
        date={@date}
        view={@view}
        views={["day", "week", "month", "agenda"]}
        now={~N[2026-12-29 07:42:00]}
        time_format="12"
        first_hour={9}
        last_hour={18}
        interval={30}
        slot_minutes={15}
        overlap={false}
        on_navigate="show"
        on_slot_select="book"
        target={@myself}
      >
        <:actions>
          <.button
            size="sm"
            variant="outline"
            phx-click="show"
            phx-value-date={@date}
            phx-value-view="agenda"
            phx-target={@myself}
          >
            <.icon name="list-checks" /> Agenda
          </.button>
          <.button size="sm" phx-click="book" phx-target={@myself}>
            <.icon name="plus" /> New appointment
          </.button>
        </:actions>
        <:event :let={event}>
          <span class="flex min-w-0 items-start gap-1.5">
            <.avatar size="sm" class="size-5!" aria-hidden="true">
              <.avatar_fallback class="bg-[color-mix(in_oklab,var(--tone)_65%,var(--foreground))] text-[0.5rem]! font-semibold text-background">
                {initials(event.label)}
              </.avatar_fallback>
            </.avatar>
            <span class="min-w-0">
              <span class="block truncate font-medium">{event.label}</span>
              <span class="block truncate text-[0.6875rem] text-foreground/70">{event.what}</span>
            </span>
          </span>
        </:event>
        <:footer>
          Drag over free time to book an appointment. A time that is taken is refused.
        </:footer>
      </.event_calendar>
    </div>
    """
  end
end
```

### A form for a new event

Press a day, the plus on it or "Add event". Press an event to change it or take it off.

```elixir
defmodule MyAppWeb.EventCalendarAdd do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Dialog
  import MyAppWeb.Components.UI.EventCalendar
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.NativeSelect

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:events, fn -> events() end)
     |> assign_new(:date, fn -> ~D[2026-12-29] end)
     |> assign_new(:view, fn -> "month" end)
     |> assign_new(:draft, fn -> nil end)}
  end

  @impl true
  def handle_event("show", %{"date" => date, "view" => view}, socket),
    do: {:noreply, assign(socket, date: date, view: view)}

  def handle_event("new", params, socket) do
    draft = %{
      value: nil,
      label: "",
      tone: "chart-1",
      day: String.slice(params["start"] || "2026-12-29", 0, 10),
      time:
        if(params["all_day"] == "false", do: String.slice(params["start"], 11, 5), else: "09:00")
    }

    {:noreply, assign(socket, draft: draft)}
  end

  def handle_event("open", %{"item" => item}, socket) do
    event = Enum.find(socket.assigns.events, &(&1.value == item))

    draft = %{
      value: item,
      label: event.label,
      tone: event.tone,
      day: event.start |> NaiveDateTime.to_date() |> to_string(),
      time: event.start |> NaiveDateTime.to_time() |> to_string() |> String.slice(0, 5)
    }

    {:noreply, assign(socket, draft: draft)}
  end

  def handle_event("save", %{"label" => label, "tone" => tone} = params, socket) do
    with {:ok, start} <- NaiveDateTime.from_iso8601("#{params["day"]}T#{params["time"]}:00"),
         true <- String.trim(label) != "" and tone in Enum.map(tones(), &elem(&1, 1)) do
      event = %{
        value: socket.assigns.draft.value || "new-#{length(socket.assigns.events)}",
        label: label,
        tone: tone,
        start: start,
        end: NaiveDateTime.add(start, 3600)
      }

      {:noreply,
       socket |> update(:events, &[event | without(&1, event.value)]) |> assign(draft: nil)}
    else
      _not_filled_in -> {:noreply, socket}
    end
  end

  def handle_event("delete", _params, socket) do
    value = socket.assigns.draft.value
    {:noreply, socket |> update(:events, &without(&1, value)) |> assign(draft: nil)}
  end

  def handle_event("dialog", %{"open" => open}, socket),
    do: {:noreply, if(open, do: socket, else: assign(socket, draft: nil))}

  defp without(events, value), do: Enum.reject(events, &(&1.value == value))

  defp events do
    [
      %{
        value: "kickoff",
        label: "Call the bank",
        tone: "chart-1",
        start: ~N[2026-12-28 10:00:00],
        end: ~N[2026-12-28 11:00:00]
      },
      %{
        value: "talk",
        label: "Interview",
        tone: "chart-5",
        start: ~N[2026-12-29 14:00:00],
        end: ~N[2026-12-29 15:00:00]
      },
      %{
        value: "meeting",
        label: "Morning meeting",
        tone: "chart-2",
        start: ~N[2026-12-30 09:00:00],
        end: ~N[2026-12-30 09:30:00]
      },
      %{
        value: "plans",
        label: "Review the plans",
        tone: "chart-3",
        start: ~N[2026-12-31 11:00:00],
        end: ~N[2026-12-31 12:00:00]
      },
      %{
        value: "visit",
        label: "Visit the farm",
        tone: "chart-4",
        start: ~N[2027-01-01 13:00:00],
        end: ~N[2027-01-01 14:00:00]
      },
      %{
        value: "stock",
        label: "Count the stock",
        tone: "chart-5",
        start: ~N[2027-01-01 16:00:00],
        end: ~N[2027-01-01 17:00:00]
      }
    ]
  end

  defp tones do
    [
      {"Blue", "chart-1"},
      {"Orange", "chart-2"},
      {"Green", "chart-3"},
      {"Pink", "chart-4"},
      {"Purple", "chart-5"}
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.event_calendar
        id="diary-add"
        label="Diary"
        events={@events}
        date={@date}
        view={@view}
        now={~N[2026-12-29 07:42:00]}
        time_format="12"
        add_button
        on_navigate="show"
        on_select="open"
        on_slot_select="new"
        target={@myself}
      >
        <:actions>
          <.button id="diary-add-new" size="sm" phx-click="new" phx-target={@myself}>
            <.icon name="plus" /> Add event
          </.button>
        </:actions>
      </.event_calendar>
      <.dialog id="diary-form" open={@draft != nil} on_open_change="dialog" target={@myself}>
        <.dialog_content for="diary-form">
          <.dialog_header>
            <.dialog_title for="diary-form">
              {if @draft && @draft.value,
                do: "Change the event",
                else: "Add event"}
            </.dialog_title>
          </.dialog_header>
          <form
            :if={@draft}
            id={"diary-form-#{@draft.value || "new"}"}
            phx-submit="save"
            phx-target={@myself}
            class="grid gap-4"
          >
            <.field id="diary-form-label" label="Name">
              <.input id="diary-form-label" name="label" value={@draft.label} required />
            </.field>
            <div class="grid gap-4 sm:grid-cols-2">
              <.field id="diary-form-day" label="Day">
                <.input id="diary-form-day" type="date" name="day" value={@draft.day} required />
              </.field>
              <.field id="diary-form-time" label="Time">
                <.input id="diary-form-time" type="time" name="time" value={@draft.time} required />
              </.field>
            </div>
            <.field id="diary-form-tone" label="Colour">
              <.native_select
                id="diary-form-tone"
                name="tone"
                value={@draft.tone}
                options={tones()}
              />
            </.field>
            <.dialog_footer>
              <.button
                :if={@draft.value}
                variant="outline"
                class="sm:me-auto"
                phx-click="delete"
                phx-target={@myself}
              >
                Delete
              </.button>
              <.button type="submit">Save</.button>
            </.dialog_footer>
          </form>
        </.dialog_content>
      </.dialog>
    </div>
    """
  end
end
```

### A week by the hour

Events that overlap lie partly over each other, whole days are in the row above, and a line shows the present time.

```elixir
defmodule MyAppWeb.EventCalendarWeek do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.EventCalendar

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:events, fn -> events() end)
     |> assign_new(:date, fn -> ~D[2027-03-10] end)
     |> assign_new(:view, fn -> "week" end)}
  end

  @impl true
  def handle_event("show", %{"date" => date, "view" => view}, socket),
    do: {:noreply, assign(socket, date: date, view: view)}

  defp events do
    [
      %{
        value: "fair",
        label: "Farm fair",
        category: "field",
        start: ~D[2027-03-09],
        end: ~D[2027-03-11],
        note: "Show ground"
      },
      %{
        value: "leave",
        label: "One of us on leave",
        category: "away",
        start: ~D[2027-03-12],
        end: ~D[2027-03-16]
      },
      %{
        value: "standup",
        label: "Morning meeting",
        category: "office",
        start: ~N[2027-03-10 08:30:00],
        end: ~N[2027-03-10 09:00:00]
      },
      %{
        value: "visit",
        label: "Visit the north farm",
        category: "field",
        start: ~N[2027-03-10 09:30:00],
        end: ~N[2027-03-10 12:00:00],
        note: "Two hours by road"
      },
      %{
        value: "call",
        label: "Call the bank",
        category: "office",
        start: ~N[2027-03-10 10:00:00],
        end: ~N[2027-03-10 11:00:00]
      },
      %{
        value: "stock",
        label: "Count the stock",
        category: "office",
        start: ~N[2027-03-10 10:30:00],
        end: ~N[2027-03-10 13:00:00]
      },
      %{
        value: "pay",
        label: "Pay day",
        category: "office",
        start: ~D[2027-03-08]
      },
      %{
        value: "order",
        label: "Order the seed",
        category: "office",
        start: ~N[2027-03-08 10:00:00],
        end: ~N[2027-03-08 11:30:00]
      },
      %{
        value: "training",
        label: "Training",
        category: "field",
        start: ~N[2027-03-12 09:00:00],
        end: ~N[2027-03-12 12:00:00]
      },
      %{
        value: "delivery",
        label: "Seed delivery",
        category: "field",
        start: ~N[2027-03-23 07:00:00],
        end: ~N[2027-03-23 08:00:00]
      }
    ]
  end

  defp categories do
    [
      %{value: "office", label: "Office", tone: "chart-1"},
      %{value: "field", label: "In the field", tone: "chart-3"},
      %{value: "away", label: "Away", tone: "chart-2"}
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.event_calendar
        id="diary-week"
        label="Diary"
        events={@events}
        date={@date}
        view={@view}
        now={~N[2027-03-10 11:45:00]}
        on_navigate="show"
        target={@myself}
        categories={categories()}
      />
    </div>
    """
  end
end
```

### Choose an event or a free time

Press an event, or a free time to begin a new one there. The arrow keys go through the free times.

```elixir
defmodule MyAppWeb.EventCalendarChoose do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.EventCalendar

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:events, fn -> events() end)
     |> assign_new(:date, fn -> ~D[2027-03-10] end)
     |> assign_new(:view, fn -> "day" end)
     |> assign_new(:said, fn -> nil end)}
  end

  @impl true
  def handle_event("show", %{"date" => date, "view" => view}, socket),
    do: {:noreply, assign(socket, date: date, view: view)}

  def handle_event("choose", %{"item" => item}, socket) do
    event = Enum.find(socket.assigns.events, &(&1.value == item))
    {:noreply, assign(socket, said: gettext("Chosen: %{name}", name: event.label))}
  end

  # The new event is two free times long; a real app opens a form here.
  def handle_event("begin", %{"start" => start} = params, socket) do
    {whole, start} =
      if params["all_day"] == "true",
        do: {true, Date.from_iso8601!(start)},
        else: {false, NaiveDateTime.from_iso8601!(start)}

    new = %{
      value: "new-#{length(socket.assigns.events)}",
      label: "New event",
      category: "away",
      all_day: whole,
      start: start
    }

    {:noreply,
     socket
     |> update(:events, &(&1 ++ [new]))
     |> assign(said: "A new event was added.")}
  end

  defp events do
    [
      %{
        value: "fair",
        label: "Farm fair",
        category: "field",
        start: ~D[2027-03-09],
        end: ~D[2027-03-11],
        note: "Show ground"
      },
      %{
        value: "leave",
        label: "One of us on leave",
        category: "away",
        start: ~D[2027-03-12],
        end: ~D[2027-03-16]
      },
      %{
        value: "standup",
        label: "Morning meeting",
        category: "office",
        start: ~N[2027-03-10 08:30:00],
        end: ~N[2027-03-10 09:00:00]
      },
      %{
        value: "visit",
        label: "Visit the north farm",
        category: "field",
        start: ~N[2027-03-10 09:30:00],
        end: ~N[2027-03-10 12:00:00],
        note: "Two hours by road"
      },
      %{
        value: "call",
        label: "Call the bank",
        category: "office",
        start: ~N[2027-03-10 10:00:00],
        end: ~N[2027-03-10 11:00:00]
      },
      %{
        value: "stock",
        label: "Count the stock",
        category: "office",
        start: ~N[2027-03-10 10:30:00],
        end: ~N[2027-03-10 13:00:00]
      },
      %{
        value: "pay",
        label: "Pay day",
        category: "office",
        start: ~D[2027-03-08]
      },
      %{
        value: "order",
        label: "Order the seed",
        category: "office",
        start: ~N[2027-03-08 10:00:00],
        end: ~N[2027-03-08 11:30:00]
      },
      %{
        value: "training",
        label: "Training",
        category: "field",
        start: ~N[2027-03-12 09:00:00],
        end: ~N[2027-03-12 12:00:00]
      },
      %{
        value: "delivery",
        label: "Seed delivery",
        category: "field",
        start: ~N[2027-03-23 07:00:00],
        end: ~N[2027-03-23 08:00:00]
      }
    ]
  end

  defp categories do
    [
      %{value: "office", label: "Office", tone: "chart-1"},
      %{value: "field", label: "In the field", tone: "chart-3"},
      %{value: "away", label: "Away", tone: "chart-2"}
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.event_calendar
        id="diary-choose"
        label="Diary"
        events={@events}
        date={@date}
        view={@view}
        now={~N[2027-03-10 10:20:00]}
        on_navigate="show"
        target={@myself}
        categories={categories()}
        on_select="choose"
        on_slot_select="begin"
        class="h-112"
      />
      <p role="status" class="mt-3 min-h-5 text-sm text-muted-foreground">{@said}</p>
    </div>
    """
  end
end
```

### Move an event

Drag an event to another time or day, or hold Shift and press the arrow keys on it.

```elixir
defmodule MyAppWeb.EventCalendarMove do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.EventCalendar

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:events, fn -> events() end)
     |> assign_new(:date, fn -> ~D[2027-03-10] end)
     |> assign_new(:view, fn -> "week" end)}
  end

  @impl true
  def handle_event("show", %{"date" => date, "view" => view}, socket),
    do: {:noreply, assign(socket, date: date, view: view)}

  def handle_event("move", params, socket),
    do: {:noreply, update(socket, :events, &move(&1, params))}

  defp events do
    [
      %{
        value: "fair",
        label: "Farm fair",
        category: "field",
        start: ~D[2027-03-09],
        end: ~D[2027-03-11],
        note: "Show ground"
      },
      %{
        value: "leave",
        label: "One of us on leave",
        category: "away",
        start: ~D[2027-03-12],
        end: ~D[2027-03-16]
      },
      %{
        value: "standup",
        label: "Morning meeting",
        category: "office",
        start: ~N[2027-03-10 08:30:00],
        end: ~N[2027-03-10 09:00:00]
      },
      %{
        value: "visit",
        label: "Visit the north farm",
        category: "field",
        start: ~N[2027-03-10 09:30:00],
        end: ~N[2027-03-10 12:00:00],
        note: "Two hours by road"
      },
      %{
        value: "call",
        label: "Call the bank",
        category: "office",
        start: ~N[2027-03-10 10:00:00],
        end: ~N[2027-03-10 11:00:00]
      },
      %{
        value: "stock",
        label: "Count the stock",
        category: "office",
        start: ~N[2027-03-10 10:30:00],
        end: ~N[2027-03-10 13:00:00]
      },
      %{
        value: "pay",
        label: "Pay day",
        category: "office",
        start: ~D[2027-03-08]
      },
      %{
        value: "order",
        label: "Order the seed",
        category: "office",
        start: ~N[2027-03-08 10:00:00],
        end: ~N[2027-03-08 11:30:00]
      },
      %{
        value: "training",
        label: "Training",
        category: "field",
        start: ~N[2027-03-12 09:00:00],
        end: ~N[2027-03-12 12:00:00]
      },
      %{
        value: "delivery",
        label: "Seed delivery",
        category: "field",
        start: ~N[2027-03-23 07:00:00],
        end: ~N[2027-03-23 08:00:00]
      }
    ]
  end

  defp categories do
    [
      %{value: "office", label: "Office", tone: "chart-1"},
      %{value: "field", label: "In the field", tone: "chart-3"},
      %{value: "away", label: "Away", tone: "chart-2"}
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.event_calendar
        id="diary-move"
        label="Diary"
        events={@events}
        date={@date}
        view={@view}
        now={~N[2027-03-10 11:45:00]}
        on_navigate="show"
        target={@myself}
        categories={categories()}
        on_move="move"
      />
    </div>
    """
  end
end
```

### A move the server refuses

Nothing may be planned on a Sunday; such an event goes back.

```elixir
defmodule MyAppWeb.EventCalendarRefused do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.EventCalendar

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:events, fn -> events() end)
     |> assign_new(:date, fn -> ~D[2027-03-10] end)
     |> assign_new(:view, fn -> "month" end)
     |> assign_new(:said, fn -> nil end)}
  end

  @impl true
  def handle_event("show", %{"date" => date, "view" => view}, socket),
    do: {:noreply, assign(socket, date: date, view: view)}

  def handle_event("move", %{"start" => start} = params, socket) do
    day = start |> String.slice(0, 10) |> Date.from_iso8601!()

    if Date.day_of_week(day) == 7,
      do:
        {:noreply, assign(socket, said: "The office is closed on Sunday.")},
      else: {:noreply, socket |> assign(said: nil) |> update(:events, &move(&1, params))}
  end

  defp events do
    [
      %{
        value: "fair",
        label: "Farm fair",
        category: "field",
        start: ~D[2027-03-09],
        end: ~D[2027-03-11],
        note: "Show ground"
      },
      %{
        value: "leave",
        label: "One of us on leave",
        category: "away",
        start: ~D[2027-03-12],
        end: ~D[2027-03-16]
      },
      %{
        value: "standup",
        label: "Morning meeting",
        category: "office",
        start: ~N[2027-03-10 08:30:00],
        end: ~N[2027-03-10 09:00:00]
      },
      %{
        value: "visit",
        label: "Visit the north farm",
        category: "field",
        start: ~N[2027-03-10 09:30:00],
        end: ~N[2027-03-10 12:00:00],
        note: "Two hours by road"
      },
      %{
        value: "call",
        label: "Call the bank",
        category: "office",
        start: ~N[2027-03-10 10:00:00],
        end: ~N[2027-03-10 11:00:00]
      },
      %{
        value: "stock",
        label: "Count the stock",
        category: "office",
        start: ~N[2027-03-10 10:30:00],
        end: ~N[2027-03-10 13:00:00]
      },
      %{
        value: "pay",
        label: "Pay day",
        category: "office",
        start: ~D[2027-03-08]
      },
      %{
        value: "order",
        label: "Order the seed",
        category: "office",
        start: ~N[2027-03-08 10:00:00],
        end: ~N[2027-03-08 11:30:00]
      },
      %{
        value: "training",
        label: "Training",
        category: "field",
        start: ~N[2027-03-12 09:00:00],
        end: ~N[2027-03-12 12:00:00]
      },
      %{
        value: "delivery",
        label: "Seed delivery",
        category: "field",
        start: ~N[2027-03-23 07:00:00],
        end: ~N[2027-03-23 08:00:00]
      }
    ]
  end

  defp categories do
    [
      %{value: "office", label: "Office", tone: "chart-1"},
      %{value: "field", label: "In the field", tone: "chart-3"},
      %{value: "away", label: "Away", tone: "chart-2"}
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.event_calendar
        id="diary-refused"
        label="Diary"
        events={@events}
        date={@date}
        view={@view}
        now={~N[2027-03-10 10:20:00]}
        on_navigate="show"
        target={@myself}
        categories={categories()}
        on_move="move"
        week_starts_on={1}
      />
      <p role="status" class="mt-3 min-h-5 text-sm text-destructive">{@said}</p>
    </div>
    """
  end
end
```

### A list of days

Only the days that have something. What an event shows is up to you.

```elixir
defmodule MyAppWeb.EventCalendarAgenda do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.EventCalendar

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:events, fn -> events() end)
     |> assign_new(:date, fn -> ~D[2027-03-10] end)
     |> assign_new(:view, fn -> "agenda" end)}
  end

  @impl true
  def handle_event("show", %{"date" => date, "view" => view}, socket),
    do: {:noreply, assign(socket, date: date, view: view)}

  defp events do
    [
      %{
        value: "fair",
        label: "Farm fair",
        category: "field",
        start: ~D[2027-03-09],
        end: ~D[2027-03-11],
        note: "Show ground"
      },
      %{
        value: "leave",
        label: "One of us on leave",
        category: "away",
        start: ~D[2027-03-12],
        end: ~D[2027-03-16]
      },
      %{
        value: "standup",
        label: "Morning meeting",
        category: "office",
        start: ~N[2027-03-10 08:30:00],
        end: ~N[2027-03-10 09:00:00]
      },
      %{
        value: "visit",
        label: "Visit the north farm",
        category: "field",
        start: ~N[2027-03-10 09:30:00],
        end: ~N[2027-03-10 12:00:00],
        note: "Two hours by road"
      },
      %{
        value: "call",
        label: "Call the bank",
        category: "office",
        start: ~N[2027-03-10 10:00:00],
        end: ~N[2027-03-10 11:00:00]
      },
      %{
        value: "stock",
        label: "Count the stock",
        category: "office",
        start: ~N[2027-03-10 10:30:00],
        end: ~N[2027-03-10 13:00:00]
      },
      %{
        value: "pay",
        label: "Pay day",
        category: "office",
        start: ~D[2027-03-08]
      },
      %{
        value: "order",
        label: "Order the seed",
        category: "office",
        start: ~N[2027-03-08 10:00:00],
        end: ~N[2027-03-08 11:30:00]
      },
      %{
        value: "training",
        label: "Training",
        category: "field",
        start: ~N[2027-03-12 09:00:00],
        end: ~N[2027-03-12 12:00:00]
      },
      %{
        value: "delivery",
        label: "Seed delivery",
        category: "field",
        start: ~N[2027-03-23 07:00:00],
        end: ~N[2027-03-23 08:00:00]
      }
    ]
  end

  defp categories do
    [
      %{value: "office", label: "Office", tone: "chart-1"},
      %{value: "field", label: "In the field", tone: "chart-3"},
      %{value: "away", label: "Away", tone: "chart-2"}
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.event_calendar
        id="diary-agenda"
        label="Diary"
        events={@events}
        date={@date}
        view={@view}
        now={~N[2027-03-10 10:20:00]}
        on_navigate="show"
        target={@myself}
        categories={categories()}
        agenda_days={14}
        views={["agenda", "month"]}
      >
        <:event :let={event}>
          <span class="font-medium">{event.label}</span>
          <span :if={event[:note]} class="block text-xs text-muted-foreground">{event.note}</span>
        </:event>
      </.event_calendar>
    </div>
    """
  end
end
```

### Dots in place of bars

Plain text after a dot, six weeks in every month, and the week starts on Saturday.

```elixir
defmodule MyAppWeb.EventCalendarDots do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.EventCalendar

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:events, fn -> events() end)
     |> assign_new(:date, fn -> ~D[2027-03-10] end)
     |> assign_new(:view, fn -> "month" end)}
  end

  @impl true
  def handle_event("show", %{"date" => date, "view" => view}, socket),
    do: {:noreply, assign(socket, date: date, view: view)}

  defp events do
    [
      %{
        value: "fair",
        label: "Farm fair",
        category: "field",
        start: ~D[2027-03-09],
        end: ~D[2027-03-11],
        note: "Show ground"
      },
      %{
        value: "leave",
        label: "One of us on leave",
        category: "away",
        start: ~D[2027-03-12],
        end: ~D[2027-03-16]
      },
      %{
        value: "standup",
        label: "Morning meeting",
        category: "office",
        start: ~N[2027-03-10 08:30:00],
        end: ~N[2027-03-10 09:00:00]
      },
      %{
        value: "visit",
        label: "Visit the north farm",
        category: "field",
        start: ~N[2027-03-10 09:30:00],
        end: ~N[2027-03-10 12:00:00],
        note: "Two hours by road"
      },
      %{
        value: "call",
        label: "Call the bank",
        category: "office",
        start: ~N[2027-03-10 10:00:00],
        end: ~N[2027-03-10 11:00:00]
      },
      %{
        value: "stock",
        label: "Count the stock",
        category: "office",
        start: ~N[2027-03-10 10:30:00],
        end: ~N[2027-03-10 13:00:00]
      },
      %{
        value: "pay",
        label: "Pay day",
        category: "office",
        start: ~D[2027-03-08]
      },
      %{
        value: "order",
        label: "Order the seed",
        category: "office",
        start: ~N[2027-03-08 10:00:00],
        end: ~N[2027-03-08 11:30:00]
      },
      %{
        value: "training",
        label: "Training",
        category: "field",
        start: ~N[2027-03-12 09:00:00],
        end: ~N[2027-03-12 12:00:00]
      },
      %{
        value: "delivery",
        label: "Seed delivery",
        category: "field",
        start: ~N[2027-03-23 07:00:00],
        end: ~N[2027-03-23 08:00:00]
      }
    ]
  end

  defp categories do
    [
      %{value: "office", label: "Office", tone: "chart-1"},
      %{value: "field", label: "In the field", tone: "chart-3"},
      %{value: "away", label: "Away", tone: "chart-2"}
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.event_calendar
        id="diary-dots"
        label="Diary"
        events={@events}
        date={@date}
        view={@view}
        now={~N[2027-03-10 10:20:00]}
        on_navigate="show"
        target={@myself}
        categories={categories()}
        marker="dot"
        max_events={2}
        fixed_weeks
        week_starts_on={6}
        views={["month"]}
      />
    </div>
    """
  end
end
```

### Working days, on a 12 hour clock

Monday to Friday from 7 to 6, with lower hours.

```elixir
defmodule MyAppWeb.EventCalendarWorkHours do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.EventCalendar

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:events, fn -> events() end)
     |> assign_new(:date, fn -> ~D[2027-03-10] end)
     |> assign_new(:view, fn -> "week" end)}
  end

  @impl true
  def handle_event("show", %{"date" => date, "view" => view}, socket),
    do: {:noreply, assign(socket, date: date, view: view)}

  defp events do
    [
      %{
        value: "fair",
        label: "Farm fair",
        category: "field",
        start: ~D[2027-03-09],
        end: ~D[2027-03-11],
        note: "Show ground"
      },
      %{
        value: "leave",
        label: "One of us on leave",
        category: "away",
        start: ~D[2027-03-12],
        end: ~D[2027-03-16]
      },
      %{
        value: "standup",
        label: "Morning meeting",
        category: "office",
        start: ~N[2027-03-10 08:30:00],
        end: ~N[2027-03-10 09:00:00]
      },
      %{
        value: "visit",
        label: "Visit the north farm",
        category: "field",
        start: ~N[2027-03-10 09:30:00],
        end: ~N[2027-03-10 12:00:00],
        note: "Two hours by road"
      },
      %{
        value: "call",
        label: "Call the bank",
        category: "office",
        start: ~N[2027-03-10 10:00:00],
        end: ~N[2027-03-10 11:00:00]
      },
      %{
        value: "stock",
        label: "Count the stock",
        category: "office",
        start: ~N[2027-03-10 10:30:00],
        end: ~N[2027-03-10 13:00:00]
      },
      %{
        value: "pay",
        label: "Pay day",
        category: "office",
        start: ~D[2027-03-08]
      },
      %{
        value: "order",
        label: "Order the seed",
        category: "office",
        start: ~N[2027-03-08 10:00:00],
        end: ~N[2027-03-08 11:30:00]
      },
      %{
        value: "training",
        label: "Training",
        category: "field",
        start: ~N[2027-03-12 09:00:00],
        end: ~N[2027-03-12 12:00:00]
      },
      %{
        value: "delivery",
        label: "Seed delivery",
        category: "field",
        start: ~N[2027-03-23 07:00:00],
        end: ~N[2027-03-23 08:00:00]
      }
    ]
  end

  defp categories do
    [
      %{value: "office", label: "Office", tone: "chart-1"},
      %{value: "field", label: "In the field", tone: "chart-3"},
      %{value: "away", label: "Away", tone: "chart-2"}
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.event_calendar
        id="diary-work-hours"
        label="Diary"
        events={@events}
        date={@date}
        view={@view}
        now={~N[2027-03-10 10:20:00]}
        on_navigate="show"
        target={@myself}
        categories={categories()}
        weekends={false}
        first_hour={7}
        last_hour={18}
        hour_height={40}
        time_format="12"
        class="h-auto"
      />
    </div>
    """
  end
end
```

### Events that repeat

Every week, on the second Wednesday or on the last day of the month, with one day left out. Move one, and choose whether the others go along.

```elixir
defmodule MyAppWeb.EventCalendarRepeating do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.EventCalendar

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:events, fn -> events() end)
     |> assign_new(:date, fn -> ~D[2027-03-10] end)
     |> assign_new(:view, fn -> "month" end)
     |> assign_new(:asked, fn -> nil end)}
  end

  @impl true
  def handle_event("show", %{"date" => date, "view" => view}, socket),
    do: {:noreply, assign(socket, date: date, view: view)}

  # `repeat_day` says that there are others: ask first. Until then the event is where it was.
  def handle_event("move", %{"repeat_day" => _day} = params, socket),
    do: {:noreply, assign(socket, asked: params)}

  def handle_event("move", params, socket),
    do: {:noreply, update(socket, :events, &move(&1, params))}

  def handle_event("answer", %{"which" => which}, %{assigns: %{asked: %{} = asked}} = socket) do
    socket = assign(socket, asked: nil)

    if which in ["one", "all"],
      do: {:noreply, update(socket, :events, &move(&1, asked, repeat: which))},
      else: {:noreply, socket}
  end

  def handle_event("answer", _params, socket), do: {:noreply, socket}

  defp events do
    [
      %{
        value: "standup",
        label: "Morning meeting",
        tone: "chart-1",
        start: ~N[2027-01-04 08:30:00],
        end: ~N[2027-01-04 09:00:00],
        # Every Monday and Thursday, but not on this one.
        repeat: %{every: "week", weekdays: [1, 4], except: [~D[2027-03-18]]}
      },
      %{
        value: "training",
        label: "Training",
        tone: "chart-3",
        start: ~N[2027-01-13 14:00:00],
        end: ~N[2027-01-13 16:00:00],
        repeat: %{
          every: "month",
          nth: 2,
          weekday: 3,
          # Later than the others, this once.
          changed: %{
            ~D[2027-03-10] => %{start: ~N[2027-03-10 15:00:00], end: ~N[2027-03-10 17:00:00]}
          }
        }
      },
      %{
        value: "pay",
        label: "Pay day",
        tone: "success",
        start: ~D[2027-01-31],
        repeat: %{every: "month", day: 31, short: "last"}
      },
      %{
        value: "delivery",
        label: "Seed delivery",
        tone: "chart-2",
        start: ~N[2027-03-23 07:00:00],
        end: ~N[2027-03-23 08:00:00]
      }
    ]
  end

  defp name(events, asked), do: Enum.find(events, &(&1.value == asked["item"])).label

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full flex-col gap-3">
      <.event_calendar
        id="diary-repeating"
        label="Diary"
        events={@events}
        date={@date}
        view={@view}
        now={~N[2027-03-10 10:20:00]}
        week_starts_on={1}
        on_navigate="show"
        on_move="move"
        target={@myself}
      />
      <div
        :if={@asked}
        id="diary-ask"
        role="group"
        aria-labelledby="diary-ask-title"
        class="flex flex-wrap items-center gap-2 rounded-lg border bg-card p-3 text-sm"
      >
        <p id="diary-ask-title" class="me-auto">
          {gettext("%{name} repeats. What do you want to move?",
            name: name(@events, @asked)
          )}
        </p>
        <.button
          id="diary-ask-one"
          phx-click="answer"
          phx-value-which="one"
          phx-target={@myself}
          phx-mounted={Phoenix.LiveView.JS.focus()}
        >
          Only this one
        </.button>
        <.button
          id="diary-ask-all"
          variant="outline"
          phx-click="answer"
          phx-value-which="all"
          phx-target={@myself}
        >
          All of them
        </.button>
        <.button
          id="diary-ask-none"
          variant="ghost"
          phx-click="answer"
          phx-value-which="none"
          phx-target={@myself}
        >
          Cancel
        </.button>
      </div>
    </div>
    """
  end
end
```

### A lane for each room

Drag an event to another room, or hold Shift and press the arrow keys. The kitchen is closed and takes none.

```elixir
defmodule MyAppWeb.EventCalendarLanes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.EventCalendar

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:events, fn -> events() end)
     |> assign_new(:date, fn -> ~D[2027-03-10] end)
     |> assign_new(:view, fn -> "lanes" end)
     |> assign_new(:said, fn -> nil end)}
  end

  @impl true
  def handle_event("show", %{"date" => date, "view" => view}, socket),
    do: {:noreply, assign(socket, date: date, view: view)}

  def handle_event(event, %{"lane" => "kitchen"}, socket) when event in ["move", "begin"],
    do: {:noreply, assign(socket, said: "The kitchen is closed today.")}

  def handle_event("move", params, socket),
    do: {:noreply, socket |> assign(said: nil) |> update(:events, &move(&1, params))}

  def handle_event("begin", %{"start" => start, "end" => finish, "lane" => lane}, socket) do
    new = %{
      value: "new-#{length(socket.assigns.events)}",
      label: "New event",
      start: start,
      end: finish,
      lane: lane
    }

    {:noreply, socket |> assign(said: nil) |> update(:events, &(&1 ++ [new]))}
  end

  defp events do
    [
      %{
        value: "standup",
        label: "Morning meeting",
        tone: "chart-1",
        lane: "meeting",
        start: ~N[2027-03-10 08:30:00],
        end: ~N[2027-03-10 09:00:00]
      },
      %{
        value: "training",
        label: "Training",
        tone: "chart-3",
        lane: "hall",
        start: ~N[2027-03-10 09:00:00],
        end: ~N[2027-03-10 12:00:00],
        note: "Bring a pen"
      },
      %{
        value: "stock",
        label: "Count the stock",
        tone: "chart-1",
        lane: "store",
        start: ~N[2027-03-10 10:00:00],
        end: ~N[2027-03-10 11:30:00]
      },
      %{
        value: "clean",
        label: "Deep clean",
        tone: "muted",
        lane: "kitchen",
        disabled: true,
        start: ~D[2027-03-10]
      },
      %{
        value: "interview",
        label: "Interview",
        tone: "chart-2",
        start: ~N[2027-03-10 13:00:00],
        end: ~N[2027-03-10 14:00:00]
      }
    ]
  end

  defp rooms do
    [
      %{
        value: "hall",
        label: "Hall",
        note: "60 seats"
      },
      %{
        value: "meeting",
        label: "Meeting room",
        note: "8 seats"
      },
      %{
        value: "store",
        label: "Store room",
        note: "Ground floor"
      },
      %{
        value: "kitchen",
        label: "Kitchen",
        note: "Closed"
      }
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.event_calendar
        id="diary-lanes"
        label="Rooms"
        events={@events}
        lanes={rooms()}
        date={@date}
        view={@view}
        views={["lanes", "month"]}
        now={~N[2027-03-10 10:20:00]}
        on_navigate="show"
        on_move="move"
        on_slot_select="begin"
        target={@myself}
      />
      <p role="status" class="mt-3 min-h-5 text-sm text-destructive">{@said}</p>
    </div>
    """
  end
end
```

### A week with two lanes a day

Every day is divided into the lanes, and the hours stay while you scroll sideways. The heading of a lane is your own.

```elixir
defmodule MyAppWeb.EventCalendarLanesWeek do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.EventCalendar

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:events, fn -> events() end)
     |> assign_new(:date, fn -> ~D[2027-03-10] end)
     |> assign_new(:view, fn -> "week" end)}
  end

  @impl true
  def handle_event("show", %{"date" => date, "view" => view}, socket),
    do: {:noreply, assign(socket, date: date, view: view)}

  def handle_event("move", params, socket),
    do: {:noreply, update(socket, :events, &move(&1, params))}

  defp events do
    [
      %{
        value: "visit",
        label: "Visit the north farm",
        lane: "van",
        tone: "chart-3",
        start: ~N[2027-03-08 09:00:00],
        end: ~N[2027-03-08 12:00:00]
      },
      %{
        value: "delivery",
        label: "Seed delivery",
        lane: "lorry",
        tone: "chart-1",
        start: ~N[2027-03-08 08:00:00],
        end: ~N[2027-03-08 10:00:00],
        repeat: %{every: "week", weekdays: [1, 3]}
      },
      %{
        value: "service",
        label: "In for repair",
        lane: "van",
        tone: "muted",
        start: ~D[2027-03-10],
        end: ~D[2027-03-11]
      }
    ]
  end

  defp cars do
    [
      %{value: "van", label: "Van", dot: "bg-chart-3"},
      %{value: "lorry", label: "Lorry", dot: "bg-chart-1"}
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.event_calendar
        id="diary-lanes-week"
        label="Vehicles"
        events={@events}
        lanes={cars()}
        lane_width={112}
        date={@date}
        view={@view}
        views={["day", "week"]}
        lanes_in={["day", "week"]}
        weekends={false}
        first_hour={6}
        last_hour={18}
        scroll_to={7}
        now={~N[2027-03-10 10:20:00]}
        on_navigate="show"
        on_move="move"
        target={@myself}
      >
        <:lane :let={car}>
          <span class="flex min-w-0 items-center gap-1.5 text-xs">
            <span aria-hidden="true" class={["size-2 shrink-0 rounded-full", car.dot]}></span>
            <span class="truncate">{car.label}</span>
          </span>
        </:lane>
      </.event_calendar>
    </div>
    """
  end
end
```

### In the time zone of the reader

The events are kept in UTC and shown by the clock of the chosen place. For your own zones your app needs a time zone database, because Elixir knows only UTC.

```elixir
defmodule MyAppWeb.EventCalendarTimeZone do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.EventCalendar
  import MyAppWeb.Components.UI.Segmented

  # Your app has a real database for every zone: `config :elixir, :time_zone_database, Tz.TimeZoneDatabase`.
  # This small one knows three places without summer time, so that the example needs no package.
  defmodule Zones do
    @moduledoc false
    @behaviour Calendar.TimeZoneDatabase

    @zones %{
      "Africa/Lagos" => {3600, "WAT"},
      "Africa/Nairobi" => {10_800, "EAT"},
      "Asia/Kolkata" => {19_800, "IST"}
    }

    @impl true
    def time_zone_period_from_utc_iso_days(_at, zone), do: period(zone)

    @impl true
    def time_zone_periods_from_wall_datetime(_at, zone), do: period(zone)

    defp period(zone) do
      case @zones do
        %{^zone => {offset, name}} ->
          {:ok, %{utc_offset: offset, std_offset: 0, zone_abbr: name}}

        _other ->
          {:error, :time_zone_not_found}
      end
    end
  end

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:events, fn -> events() end)
     |> assign_new(:date, fn -> ~D[2027-03-10] end)
     |> assign_new(:view, fn -> "week" end)
     |> assign_new(:zone, fn -> "Africa/Nairobi" end)}
  end

  @impl true
  def handle_event("show", %{"date" => date, "view" => view}, socket),
    do: {:noreply, assign(socket, date: date, view: view)}

  def handle_event("zone", %{"zone" => zone}, socket)
      when zone in ["Africa/Lagos", "Africa/Nairobi", "Asia/Kolkata"],
      do: {:noreply, assign(socket, zone: zone)}

  def handle_event("move", params, socket) do
    {:noreply, update(socket, :events, &move(&1, params, time_zone_database: Zones))}
  end

  defp events do
    [
      %{
        value: "call",
        label: "Call the bank",
        tone: "chart-1",
        start: ~U[2027-03-10 08:00:00Z],
        end: ~U[2027-03-10 09:00:00Z]
      },
      %{
        value: "standup",
        label: "Morning meeting",
        tone: "chart-3",
        start: ~U[2027-03-01 05:30:00Z],
        end: ~U[2027-03-01 06:15:00Z],
        # Half past eight in Nairobi, whoever looks at it.
        repeat: %{every: "week", weekdays: [1, 2, 4], time_zone: "Africa/Nairobi"}
      },
      %{
        value: "fair",
        label: "Farm fair",
        tone: "chart-2",
        start: ~D[2027-03-12],
        end: ~D[2027-03-13]
      }
    ]
  end

  defp places do
    [
      {"Africa/Lagos", "Lagos"},
      {"Africa/Nairobi", "Nairobi"},
      {"Asia/Kolkata", "Kolkata"}
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full flex-col gap-3">
      <.segmented_tabs
        label="Time zone"
        value={@zone}
        items={
          for {zone, name} <- places() do
            %{
              value: zone,
              label: name,
              rest: %{"phx-click": "zone", "phx-value-zone": zone, "phx-target": @myself}
            }
          end
        }
      />
      <.event_calendar
        id="diary-time-zone"
        label="Diary"
        events={@events}
        date={@date}
        view={@view}
        time_zone={@zone}
        time_zone_database={Zones}
        now={~U[2027-03-10 07:20:00Z]}
        on_navigate="show"
        on_move="move"
        target={@myself}
      />
    </div>
    """
  end
end
```

### Events on their way

The calendar is there at once and the events follow. Go to another month: the place of the events is held until they arrive.

```elixir
defmodule MyAppWeb.EventCalendarLoading do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.EventCalendar

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok, if(socket.assigns[:date], do: socket, else: load(socket, ~D[2027-03-10], "month"))}
  end

  @impl true
  def handle_event("show", %{"date" => date, "view" => view}, socket),
    do: {:noreply, load(socket, Date.from_iso8601!(date), view)}

  # In your app this asks the database for the days of `period/3`. The texts are made before
  # the task starts: it is a process of its own, and does not know the reader's language.
  defp load(socket, date, view) do
    {from, to} = period(view, date)
    series = series()

    socket
    |> assign(date: date, view: view, events: [], loading: true)
    |> start_async(:events, fn ->
      Process.sleep(1200)
      MojaUI.Repeat.expand(series, from, to)
    end)
  end

  @impl true
  def handle_async(:events, {:ok, events}, socket),
    do: {:noreply, assign(socket, events: events, loading: false)}

  defp series do
    [
      %{
        value: "standup",
        label: "Morning meeting",
        start: ~N[2027-01-04 08:30:00],
        end: ~N[2027-01-04 09:00:00],
        repeat: %{every: "week", weekdays: [1, 3]}
      },
      %{
        value: "pay",
        label: "Pay day",
        tone: "chart-3",
        start: ~D[2027-01-31],
        repeat: %{every: "month", short: "last"}
      }
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.event_calendar
        id="diary-loading"
        label="Diary"
        events={@events}
        date={@date}
        view={@view}
        loading={@loading}
        now={~N[2027-03-10 10:20:00]}
        on_navigate="show"
        target={@myself}
      />
    </div>
    """
  end
end
```

### Changes while you hold it

The server changes a name every second. The event stays in your hand.

```elixir
defmodule MyAppWeb.EventCalendarLive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.EventCalendar

  @impl true
  def mount(socket), do: {:ok, assign(socket, :tick, 0)}

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:events, fn -> events() end)
     |> assign_new(:date, fn -> ~D[2027-03-10] end)
     |> assign_new(:view, fn -> "week" end)
     |> assign_new(:tick, fn -> 0 end)}
  end

  @impl true
  def handle_event("show", %{"date" => date, "view" => view}, socket),
    do: {:noreply, assign(socket, date: date, view: view)}

  def handle_event("move", params, socket),
    do: {:noreply, update(socket, :events, &move(&1, params))}

  defp events do
    [
      %{
        value: "a",
        label: "a",
        tone: "chart-1",
        start: ~N[2027-03-09 09:00:00],
        end: ~N[2027-03-09 10:00:00]
      },
      %{
        value: "b",
        label: "b",
        tone: "chart-3",
        start: ~N[2027-03-10 09:00:00],
        end: ~N[2027-03-10 11:00:00]
      }
    ]
  end

  defp named(events, tick),
    do:
      Enum.map(
        events,
        &%{&1 | label: gettext("Meeting %{name}", name: "#{&1.value} #{tick}")}
      )

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.event_calendar
        id="diary-live"
        label="Diary"
        events={named(@events, @tick)}
        date={@date}
        view={@view}
        now={~N[2027-03-10 10:20:00]}
        on_navigate="show"
        target={@myself}
        on_move="move"
      />
    </div>
    """
  end
end
```

### Right to left

The week runs from right to left, and so do the bars and the arrow keys.

```elixir
defmodule MyAppWeb.EventCalendarRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.EventCalendar

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:events, fn -> events() end)
     |> assign_new(:date, fn -> ~D[2027-03-10] end)
     |> assign_new(:view, fn -> "month" end)}
  end

  @impl true
  def handle_event("show", %{"date" => date, "view" => view}, socket),
    do: {:noreply, assign(socket, date: date, view: view)}

  def handle_event("begin", _params, socket), do: {:noreply, socket}

  def handle_event("move", params, socket),
    do: {:noreply, update(socket, :events, &move(&1, params))}

  defp events do
    [
      %{
        value: "fair",
        label: "Farm fair",
        category: "field",
        start: ~D[2027-03-09],
        end: ~D[2027-03-11],
        note: "Show ground"
      },
      %{
        value: "leave",
        label: "One of us on leave",
        category: "away",
        start: ~D[2027-03-12],
        end: ~D[2027-03-16]
      },
      %{
        value: "standup",
        label: "Morning meeting",
        category: "office",
        start: ~N[2027-03-10 08:30:00],
        end: ~N[2027-03-10 09:00:00]
      },
      %{
        value: "visit",
        label: "Visit the north farm",
        category: "field",
        start: ~N[2027-03-10 09:30:00],
        end: ~N[2027-03-10 12:00:00],
        note: "Two hours by road"
      },
      %{
        value: "call",
        label: "Call the bank",
        category: "office",
        start: ~N[2027-03-10 10:00:00],
        end: ~N[2027-03-10 11:00:00]
      },
      %{
        value: "stock",
        label: "Count the stock",
        category: "office",
        start: ~N[2027-03-10 10:30:00],
        end: ~N[2027-03-10 13:00:00]
      },
      %{
        value: "pay",
        label: "Pay day",
        category: "office",
        start: ~D[2027-03-08]
      },
      %{
        value: "order",
        label: "Order the seed",
        category: "office",
        start: ~N[2027-03-08 10:00:00],
        end: ~N[2027-03-08 11:30:00]
      },
      %{
        value: "training",
        label: "Training",
        category: "field",
        start: ~N[2027-03-12 09:00:00],
        end: ~N[2027-03-12 12:00:00]
      },
      %{
        value: "delivery",
        label: "Seed delivery",
        category: "field",
        start: ~N[2027-03-23 07:00:00],
        end: ~N[2027-03-23 08:00:00]
      }
    ]
  end

  defp categories do
    [
      %{value: "office", label: "Office", tone: "chart-1"},
      %{value: "field", label: "In the field", tone: "chart-3"},
      %{value: "away", label: "Away", tone: "chart-2"}
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full">
      <.event_calendar
        id="diary-rtl"
        label="Diary"
        events={@events}
        date={@date}
        view={@view}
        now={~N[2027-03-10 10:20:00]}
        on_navigate="show"
        target={@myself}
        categories={categories()}
        on_slot_select="begin"
        on_move="move"
      />
    </div>
    """
  end
end
```

## About

<.event_calendar id="diary" label="Diary" date={@date} view={@view} events={@events}
      on_navigate="show" />

    def handle_event("show", %{"date" => date, "view" => view}, socket),
      do: {:noreply, assign(socket, date: date, view: view)}

To choose a date in a form use `calendar` or `date_picker`; this one shows what happens when.
It is 640 px high, and `class` gives it another height, such as `h-full`.

### Events

`events` is a list of maps (atom or string keys). Give those of the period on screen,
see `period/3`; others are left out.

  * `value` (unique) and `label`;
  * `start` and `end`: a `NaiveDateTime`, a `DateTime` (shown in its own time zone) or an ISO
    string. Without `end` it lasts an hour;
  * an event of whole days has a `Date` for `start` and `end`, which is its last day, or
    `all_day: true`;
  * `category`: one of `categories`, which gives the colour and the legend; or `tone`, a
    chart or a status colour of the theme. A colour is never the only sign: the name of the
    category is read out too;
  * before the text there is a dot, or the `icon` that you name, or small `avatars`: maps with
    `name`, and `src` or `tone` if you like. The names are read out;
  * `badge`: a few letters at the end, such as `"30m"`. In a month it takes the place of the time;
  * `note`: a second line, such as a place;
  * `disabled`: it cannot be moved;
  * `repeat`: a rule for an event that comes again, see below;
  * `lane`: one of `lanes`, see below.

### Views

`month` shows as many events as a day has room for, or `max_events`, and then "+2 more", which opens the
rest. On a phone a day shows dots, and pressing it opens the day. `week`, `days` (`day_count` of
them) and `day` place events by the hour, with whole days in a row above. Events that overlap lie partly
over each other, or side by side when they begin together. `agenda` lists `agenda_days` days from
the date. `lanes` is a day with a column for each lane. `views` says which ones the person may choose.

`on_navigate` is sent for the arrows, "Today", the views and the number of a day, always with `date`
(ISO 8601) and `view`. Without it there are no such buttons. The title is a button too: it opens a
month to go to a date from, and sends the same.

While you fetch the events of another month, set `loading`. Without events their place is held, and
events that are there become faint. `period/3` says which days to fetch.

An event whose text or time is cut off shows all of it when it is pointed at or has the focus.

While the focus is in the calendar, and not in a field, the keys that the menu of views shows choose
one: `M`, `W`, `D`, `5`, `A` and `G`. `shortcuts={false}` turns them off.

### Choosing

`on_select` is sent with `item` when an event is pressed. `on_slot_select` makes
every free time a button, and is sent with `start`, `end` and `all_day` (`"true"` or
`"false"`), and with `lanes` the `lane`, to begin a new event there. Drag over free times or days, or
hold `Shift` and press the arrow keys, for a longer one. With `add_button` a day of the month
also has a small button with a plus.

### Moving

With `on_move` an event is dragged to another day or time, by a step of `step` minutes, and
its two ends are dragged to make it longer or shorter. The event has `item`, `start`,
`end` and `all_day`, and `move/2` writes it into your list. The copy waits
at its new place for the answer; if the server does not move the event, it goes back.
A patch in the middle of a drag does not end it. `movable`, `resizable` and `drawable` turn a part off.

`overlap={false}` says while dragging that a time is taken, in the same lane. The browser only knows the
events on screen, so check it on the server too.

### Settings

With `on_settings` the bar has the button "Settings", where a person chooses what is shown, what can be moved and
the clock. The server owns every setting. The event has `setting` and `to`, or `reset`, and `settings/2`
puts it into a map that you spread on the component and may keep for the person:

    <.event_calendar id="diary" … on_settings="settings" {@settings} />

    def handle_event("settings", params, socket),
      do: {:noreply, update(socket, :settings, &settings(&1, params))}

Each one is an attribute too: `weekends`, `week_numbers`, `now_line`, `mark_days_off`,
`add_button`, `week_starts_on`, `movable`, `resizable`, `drawable`, `time_format` and `time_zone`,
and for the hours `first_hour`, `last_hour`, `interval`, `slot_minutes` and `step`.
The time zone is there when you give `time_zones`.

### Events that repeat

Give the event a rule, and it is on every day of it. `MojaUI.Repeat` has all of the
rule, and works the days out for a range of your own:

    %{value: "standup", label: "Morning meeting", start: ~N[2027-03-01 08:30:00],
      repeat: %{every: "week", weekdays: [1, 3], count: 20, except: [~D[2027-03-10]]}}

Give a series whenever its days may be on screen, however long ago it began. Such an event has a
small sign, and "Repeats" is read out. In the slot `event` you have the event of that day, with its
own `start` and `end`; the sign is yours to draw there.

`on_select` and `on_move` then also have `repeat_day`, the day in the series, such as
`"2027-03-10"`. That is how you know that there are others and can ask: this one, or all. Until you
answer the event goes back. `move/3` changes this one day, and with `repeat: "all"` the series.

### Lanes

With `lanes` the view `lanes` has a column for each person, room or vehicle: maps with `value`,
`label` and, if you like, `note`. An event is in the one that its `lane` names; those with none
are in a last column, "Not assigned", which is there only when it is needed. The columns are at least
`lane_width` wide and scroll sideways, and the hours stay. With `lanes_in={["lanes", "week"]}` every day of the
week is divided into the lanes, which suits two or three of them. The other views have no columns, but the
lane is read out there too. The slot `lane` draws a heading of your own.

`on_move` then has `lane`, a string, which is `""` for "Not assigned". To refuse a lane, leave the
events as they were.

### Time zones

With `time_zone`, such as `"Africa/Nairobi"`, every event with a `DateTime`, or an ISO string with an
offset, is shown by the clock of that zone, and the line of the present time too. A
`NaiveDateTime` has no zone and a `Date` is a whole day anywhere: they stay as they are.

**Elixir knows only UTC.** For any other zone your app needs a time zone database, such
as the package `tz`: add it to `mix.exs` and name it in `config/config.exs`:

    config :elixir, :time_zone_database, Tz.TimeZoneDatabase

Without it, and for a zone that it does not know, the calendar raises an `ArgumentError` that says so. So
check a zone that a person typed with `DateTime.now/1` first.

`on_move` and `on_slot_select` send the times of that zone, with `time_zone`. `move/3` turns them
back into the zone that the event is kept in; `MojaUI.Repeat.in_zone/3` does it for one time.

### Time and language

The line of the present time starts from `now`, which you should give in the person's own
time zone; without it the clock of `time_zone` is used, or else the server's. The names of days and months follow the
language of the page, `time_format` is `24` or `12`, and the week starts on Monday, in English
on Sunday, or on `week_starts_on`.

## API Reference

### `<.event_calendar>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` |  |
| `label` (Required) | `string` | `—` | The calendar's name for a screen reader. |
| `events` | `list` | `[]` | The events, see above. |
| `date` | `any` | `nil` | The day that is shown, or any day of the month or the week. Defaults to today. |
| `view` | `"month" \| "week" \| "day" \| "days" \| "agenda" \| "lanes"` | `"month"` |  |
| `views` | `list` | `nil` | The views a person may choose. Defaults to all of them, `lanes` only when there are lanes. One hides the choice. |
| `shortcuts` | `boolean` | `true` | Whether a key chooses a view while the focus is in the calendar. |
| `now` | `any` | `nil` | The present time in the person's time zone. Defaults to the server's clock. |
| `categories` | `list` | `[]` | Maps with `value`, `label` and `tone`; shown as a legend. |
| `marker` | `"box" \| "dot"` | `"box"` | In the month an event is a tinted box, or plain text after a dot. |
| `max_events` | `integer` | `nil` | How many lines a day of the month has. Defaults to as many as there is room for. |
| `week_starts_on` | `nil \| 0 \| 1 \| 2 \| 3 \| 4 \| 5 \| 6` | `nil` | 0 is Sunday. Defaults to Sunday in English and Monday otherwise. |
| `weekends` | `boolean` | `true` | Whether Saturday and Sunday are shown. |
| `week_numbers` | `boolean` | `false` | The ISO number of each week. |
| `now_line` | `boolean` | `true` | The line of the present time. |
| `mark_days_off` | `boolean` | `false` | Whether `days_off` have a light ground. |
| `days_off` | `list` | `[6, 7]` | Days of the week, 1 is Monday, and dates, such as a public holiday. |
| `add_button` | `boolean` | `false` | A button with a plus on every day of the month. Needs `on_slot_select`. |
| `fixed_weeks` | `boolean` | `true` | Six weeks in every month, so that a week keeps its height; with `false` as many as it has. |
| `time_format` | `"24" \| "12"` | `"24"` |  |
| `first_hour` | `integer` | `0` | Where a day begins in the views with hours. |
| `last_hour` | `integer` | `24` | Where it ends. |
| `scroll_to` | `integer` | `7` | The hour that is at the top at first. |
| `hour_height` | `integer` | `64` | The height of an hour, in pixels. |
| `interval` | `15 \| 30 \| 60` | `60` | The minutes between two lines and their times. |
| `slot_minutes` | `15 \| 30 \| 60` | `30` | The length of a free time. |
| `step` | `integer` | `15` | The step of a move, in minutes. |
| `day_count` | `integer` | `5` | How many days the view `days` has. |
| `agenda_days` | `integer` | `30` | How many days `agenda` looks ahead. |
| `lanes` | `list` | `[]` | Maps with `value`, `label` and `note`: a column each in the view `lanes`. |
| `lanes_in` | `list` | `["lanes"]` | The views with hours that are divided into the lanes. |
| `lane_width` | `integer` | `144` | The least width of a lane, in pixels. |
| `time_zone` | `string` | `nil` | Shows the events in this zone, such as `Africa/Nairobi`. Needs a time zone database. |
| `time_zones` | `list` | `[]` | The zones to choose from in the settings: strings or `{label, zone}`. |
| `time_zone_database` | `any` | `nil` | The module of the database. Defaults to the one of your app. |
| `on_navigate` | `any` | `nil` | Event name or `%JS{}`; receives `date` and `view`. |
| `on_select` | `any` | `nil` | Event name or `%JS{}`; receives `item`, and `repeat_day` when it repeats. |
| `on_slot_select` | `any` | `nil` | Event name or `%JS{}`; receives `start`, `end` and `all_day`, and `lane` and `time_zone` when set. |
| `on_move` | `any` | `nil` | Lets a person move and stretch events; receives `item`, `start`, `end` and `all_day`, and `repeat_day`, `lane` and `time_zone` when set. |
| `on_settings` | `any` | `nil` | Event name or `%JS{}`; shows "Settings" and receives `setting` and `to`, or `reset`. See `settings/2`. |
| `movable` | `boolean` | `true` | Whether events can be moved, with `on_move`. |
| `resizable` | `boolean` | `true` | Whether they can be made longer or shorter, with `on_move`. |
| `drawable` | `boolean` | `true` | Whether dragging over free times takes them all, with `on_slot_select`. |
| `overlap` | `boolean` | `true` | With `false` a time that is taken in the same lane is refused while dragging. |
| `target` | `any` | `nil` | `phx-target` for the events. |
| `loading` | `boolean` | `false` | The events are on their way: placeholders, or the old events made faint. |
| `class` | `any` | `nil` | On the frame. Gives another height, such as `h-full`. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `actions` |  | At the end of the bar, such as a button for a new event. |
| `footer` |  | In a row below, after the legend. |
| `event` |  | What an event shows in the views with hours and in `agenda`; `:let` is the event as you gave it. |
| `lane` |  | The heading of a lane; `:let` is the lane as you gave it. |

## Keyboard

Pattern: none

| Key | Action |
| --- | --- |
| `Tab` | Moves between the buttons, the events and, as one stop, the free days or times |
| `ArrowUp`, `ArrowDown` | On a free day, a week back or on; on a free time, the one before or after |
| `ArrowLeft`, `ArrowRight` | Moves to the day before or after |
| `Home`, `End` | Moves to the first or the last free time of the day, or day of the week |
| `Enter`, `Space` | Chooses the event, the day or the time |
| `Shift + ArrowUp`, `Shift + ArrowDown` | Moves an event by one step, in the month by a week; on a free time or day, takes in the next one |
| `Shift + ArrowLeft`, `Shift + ArrowRight` | Moves an event by a day, or to the lane before or after; on a free day, takes in the next one |
| `Alt + Shift + ArrowUp`, `Alt + Shift + ArrowDown` | Moves the end of an event by one step, in the month by a week |
| `Alt + Shift + ArrowLeft`, `Alt + Shift + ArrowRight` | Moves the last day of an event of whole days |
| `Ctrl + Shift + ArrowUp`, `Ctrl + Shift + ArrowDown` | Moves the start of an event by one step, in the month by a week |
| `Ctrl + Shift + ArrowLeft`, `Ctrl + Shift + ArrowRight` | Moves the first day of an event of whole days |
| `M`, `W`, `D`, `5`, `A`, `G` | Shows the month, the week, the day, the days, the agenda or the lanes |
| `Escape` | Ends a drag, and the event goes back; closes a menu or a hint |
