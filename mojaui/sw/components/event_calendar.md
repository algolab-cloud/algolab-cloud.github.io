# Event Calendar

Matukio katika mwezi, wiki, siku, orodha au safu, ambayo mtu anaweza kuyachagua, kuyahamisha, kuyarefusha na kuyachora.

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

## Usakinishaji

```bash
mix moja_ui.add event_calendar
```

## Matumizi

```heex
<.event_calendar
  id="diary"
  label="Shajara"
  date={@date}
  view={@view}
  events={@events}
  on_navigate="show"
/>
```

Mishale na mionekano inatuma `on_navigate` tu. Hakuna kinachobadilika mpaka ujibu:

```elixir
def handle_event("show", %{"date" => date, "view" => view}, socket),
  do: {:noreply, assign(socket, date: date, view: view)}
```

Tukio lenye saa lina `NaiveDateTime`; la siku nzima lina `Date`, na `end` ni siku yake ya mwisho.

```elixir
[
  %{value: "1", label: "Mkutano wa asubuhi", start: ~N[2027-03-10 09:00:00], end: ~N[2027-03-10 10:30:00]},
  %{value: "2", label: "Mafunzo", start: ~D[2027-03-12], end: ~D[2027-03-13]}
]
```

Pakia matukio yanayoonekana tu: `period/3` inatoa siku ya kwanza na ya mwisho ya mwonekano.

## Muundo

```text
event_calendar
├── :actions (mwisho wa upau)
├── :event, :let={event} (mionekano ya saa na ajenda)
├── :lane, :let={lane} (kichwa cha safu)
└── :footer (safu ya chini)
```

## Hamisha matukio

Kwa `on_move` tukio linaweza kuburutwa, au kuhamishwa kwa `Shift` na vitufe vya mishale:

```heex
<.event_calendar
  id="diary"
  label="Shajara"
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

Ncha mbili zinaburutwa pia, au zinahamishwa kwa `Alt + Shift` na `Ctrl + Shift` pamoja na vitufe vya mishale; tukio lilelile linatumwa. `resizable={false}` inazima hilo.

Kukataa uhamisho, acha `events` zilivyokuwa: tukio linarudi. Eleza sababu kando ya kalenda au kwa taarifa.

## Pakia kinachoonekana

Leta matukio ya siku zilizo kwenye skrini, na ushikilie nafasi yake kwa sasa:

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
<.event_calendar id="diary" label="Shajara" events={@events} loading={@loading} on_navigate="show" />
```

## Mwonekano wa tukio

Rangi inatoka kwa `tone`, au kwa `category` ya tukio, ambayo pia inatengeneza ufunguo wa rangi. Nukta iko kabla ya maandishi; `icon` au `avatars` zinachukua nafasi yake, na `badge` iko mwishoni:

```elixir
[
  %{value: "1", label: "Michoro", tone: "chart-5", icon: "palette", start: ~D[2027-03-10], end: ~D[2027-03-12]},
  %{value: "2", label: "Mapitio", avatars: [%{name: "Amina Juma"}], start: ~N[2027-03-10 11:00:00]},
  %{value: "3", label: "Simu", badge: "30m", start: ~N[2027-03-10 14:00:00]}
]
```

## Mipangilio

`on_settings` inaongeza kitufe "Mipangilio". Unatunza ramani na kuipa kalenda:

```heex
<.event_calendar id="diary" label="Shajara" events={@events} on_settings="settings" {@settings} />
```

```elixir
def handle_event("settings", params, socket),
  do: {:noreply, update(socket, :settings, &MojaUI.Components.EventCalendar.settings(&1, params))}
```

Anza na `%{}`, au na chaguo za mtu za mara ya mwisho. Kila mpangilio ni sifa pia, kwa hiyo `week_numbers` au `weekends={false}` zinafanya kazi bila kitufe.

## Saa ya sasa

Toa `now` kwa saa za mahali alipo mtu. Bila hiyo mstari unaonyesha saa ya seva.

## Matukio yanayojirudia

Lipe tukio kanuni. `weekdays` zinaanza na 1, Jumatatu, hadi 7:

```elixir
%{
  value: "standup",
  label: "Mkutano wa asubuhi",
  start: ~N[2027-03-01 08:30:00],
  end: ~N[2027-03-01 09:00:00],
  repeat: %{every: "week", weekdays: [1, 3], until: ~D[2027-06-30]}
}
```

Uhamisho wake una `repeat_day`. Hifadhi ujumbe na uulize, au amua mwenyewe:

```elixir
def handle_event("move", %{"repeat_day" => _day} = params, socket),
  do: {:noreply, assign(socket, asked: params)}

def handle_event("answer", %{"which" => which}, socket) when which in ["one", "all"] do
  events = EventCalendar.move(socket.assigns.events, socket.assigns.asked, repeat: which)
  {:noreply, assign(socket, events: events, asked: nil)}
end
```

Kwa kikumbusho au ripoti, `MojaUI.Repeat.expand(events, from, to)` inatoa siku zilezile.

## Safu

```heex
<.event_calendar
  id="rooms"
  label="Vyumba"
  view="lanes"
  events={@events}
  lanes={[%{value: "hall", label: "Ukumbi", note: "Viti 60"}, %{value: "store", label: "Stoo"}]}
  on_move="move"
/>
```

Tukio linasema liko wapi kwa `lane: "hall"`, na uhamisho unatuma `lane` mpya.

## Kanda za saa

Elixir inajua UTC pekee. Kwa ukanda mwingine, ongeza hifadhidata ya kanda za saa kwenye programu yako, kama kifurushi `tz`, na uitaje kwenye `config/config.exs`:

```elixir
config :elixir, :time_zone_database, Tz.TimeZoneDatabase
```

Kisha `time_zone="Africa/Nairobi"` inaonyesha kila `DateTime` kwa saa ya huko. Bila hifadhidata inatoa kosa linalosema kinachokosekana.

## Mifano

### Kila kitu ndani ya kisanduku kimoja

Menyu iliyo kando ya "Leo" ina mionekano yote na vitufe vyake. "Mipangilio" inabadilisha kinachoonyeshwa na kinachoweza kuhamishwa; seva inakitunza.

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

### Miradi ya siku nyingi

Picha badala ya nukta. Buruta mwisho wa pau kuurefusha au kuufupisha mradi.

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

### Siku ya vyumba vinne

Hali nne zina rangi moja kila moja, na maelezo yako kwenye safu ya chini. Muda uliochukuliwa unakataliwa unapoburuta.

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

### Weka nafasi kwa kuburuta

Buruta juu ya muda ulio wazi, au shikilia Shift na ubonyeze vitufe vya mishale, kisha Enter. Kinachoonyeshwa na tukio ni chako mwenyewe.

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

### Fomu ya tukio jipya

Bonyeza siku, alama ya kuongeza juu yake au "Ongeza tukio". Bonyeza tukio kulibadilisha au kuliondoa.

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

### Wiki kwa saa

Matukio yanayopishana yanafunikana kwa sehemu, siku nzima ziko kwenye safu ya juu, na mstari unaonyesha saa ya sasa.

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

### Chagua tukio au muda ulio wazi

Bonyeza tukio, au muda ulio wazi kuanzisha jipya hapo. Vitufe vya mishale vinapita kwenye muda ulio wazi.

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

### Hamisha tukio

Buruta tukio kwenda muda au siku nyingine, au shikilia Shift na ubonyeze vitufe vya mishale juu yake.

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

### Uhamisho ambao seva inakataa

Hakuna kinachopangwa Jumapili; tukio kama hilo linarudi.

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

### Orodha ya siku

Siku zenye kitu tu. Tukio linaonyesha unachotaka wewe.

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

### Nukta badala ya pau

Maandishi ya kawaida baada ya nukta, wiki sita kila mwezi, na wiki inaanza Jumamosi.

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

### Siku za kazi, kwa saa 12

Jumatatu hadi Ijumaa kuanzia 7 hadi 6, saa zikiwa fupi.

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

### Matukio yanayojirudia

Kila wiki, Jumatano ya pili au siku ya mwisho ya mwezi, siku moja ikiachwa. Hamisha moja, kisha uchague kama mengine yaende nalo.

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

### Safu kwa kila chumba

Buruta tukio kwenda chumba kingine, au shikilia Shift na ubonyeze vitufe vya mishale. Jiko limefungwa na halipokei tukio.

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

### Wiki yenye safu mbili kwa siku

Kila siku imegawanywa kwa safu, na saa zinabaki unaposogeza kando. Kichwa cha safu ni chako mwenyewe.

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

### Kwa ukanda wa saa wa msomaji

Matukio yamehifadhiwa kwa UTC na yanaonyeshwa kwa saa ya mahali palipochaguliwa. Kwa kanda zako programu yako inahitaji hifadhidata ya kanda za saa, kwa sababu Elixir inajua UTC pekee.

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

### Matukio yako njiani

Kalenda iko papo hapo na matukio yanafuata. Nenda mwezi mwingine: nafasi ya matukio inashikiliwa mpaka yafike.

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

### Mabadiliko ukiwa umeshika

Seva inabadilisha jina kila sekunde. Tukio linabaki mkononi mwako.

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

### Kulia kwenda kushoto

Wiki inakwenda kulia kwenda kushoto, na pau na vitufe vya mishale vivyo hivyo.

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

## Kuhusu

```heex
<.event_calendar id="diary" label="Shajara" date={@date} view={@view} events={@events}
  on_navigate="show" />
```

```elixir
def handle_event("show", %{"date" => date, "view" => view}, socket),
  do: {:noreply, assign(socket, date: date, view: view)}
```

Kuchagua tarehe kwenye fomu tumia `calendar` au `date_picker`; hii inaonyesha nini kinatokea lini. Ina urefu wa pikseli 640, na `class` inaipa urefu mwingine, kama `h-full`.

`events` ni orodha ya ramani: `value` ya pekee na `label`; `start` na `end` (`NaiveDateTime`, `DateTime` au maandishi ya ISO; bila `end` ni saa moja); kwa siku nzima `Date`, au `all_day: true`; na ukitaka `category` au `tone`, `note` na `disabled`. Kabla ya maandishi kuna nukta, au `icon` unayoitaja, au `avatars` ndogo: ramani zenye `name`, na ukitaka `src` au `tone`. `badge` ni herufi chache mwishoni, kama `"30m"`. Toa matukio ya kipindi kinachoonekana, tazama `period/3`.

`month` inaonyesha matukio yanayoenea kwenye siku, au `max_events`, kisha "+2 zaidi", inayofungua mengine. Kwenye simu siku inaonyesha nukta, na kuibonyeza kunaifungua. `week`, `days` (siku `day_count`) na `day` zinapanga matukio kwa saa, na ya siku nzima safu ya juu. Tukio ambalo maandishi yake yamekatwa linaonyesha yote likielekezwa au likiwa na fokasi. `agenda` ni orodha ya siku. `lanes` ni siku moja yenye safu kwa kila mtu, chumba au gari.

Ukiwa ndani ya kalenda, na si kwenye sehemu ya kuandika, vitufe vinavyoonyeshwa kwenye menyu vinachagua mwonekano: `M`, `W`, `D`, `5`, `A` na `G`. `shortcuts={false}` inavizima.

Kichwa cha upau ni kitufe pia: kinafungua mwezi wa kuchagua tarehe ya kwenda, na kinatuma `on_navigate`. Ukileta matukio ya mwezi mwingine, weka `loading`: bila matukio nafasi yake inashikiliwa.

`on_select` inatumwa na `item` tukio likibonyezwa. `on_slot_select` inafanya kila muda ulio wazi kuwa kitufe, na inatumwa na `start`, `end` na `all_day`. Buruta juu ya muda au siku kadhaa, au shikilia `Shift` na ubonyeze vitufe vya mishale, kupata muda mrefu zaidi. Kwa `add_button` siku ya mwezi ina pia kitufe kidogo cha kuongeza.

Kwa `on_move` tukio linaburutwa kwenda siku au saa nyingine, na ncha zake mbili zinaburutwa kulirefusha au kulifupisha. Tukio la seva lina `item`, `start`, `end` na `all_day`, na `move/2` inaliandika kwenye orodha yako. Seva isipolihamisha, linarudi. Badiliko la seva katikati ya kuburuta halilikatishi. `movable`, `resizable` na `drawable` zinazima sehemu moja moja. `overlap={false}` inaonyesha ukiburuta kwamba muda umechukuliwa; hakiki kwenye seva pia.

Kwa `on_settings` upau una kitufe "Mipangilio": kinachoonyeshwa, saa za siku na hatua, kinachoweza kuhamishwa na saa. Seva inatunza kila chaguo. Tukio lina `setting` na `to`, au `reset`, na `settings/2` inaliweka kwenye ramani unayoipa kalenda:

```elixir
def handle_event("settings", params, socket),
  do: {:noreply, update(socket, :settings, &settings(&1, params))}
```

```heex
<.event_calendar id="diary" label="Shajara" events={@events} on_settings="settings" {@settings} />
```

Tukio lenye `repeat` linajirudia: `%{every: "week", weekdays: [1, 3], count: 20, except: [~D[2027-03-10]]}`. `every` ni `"day"`, `"week"`, `"month"` au `"year"`; kanuni zote ziko kwenye `MojaUI.Repeat`, ambayo pia inahesabu siku za kipindi unachotaka. Toa mfululizo kila siku zake zinapoweza kuonekana, hata kama ulianza zamani. Tukio hilo lina alama ndogo, na "Linajirudia" inasomwa. `on_select` na `on_move` zinapata pia `repeat_day`, siku yake kwenye mfululizo, ili uweze kuuliza: hili tu, au yote. `move/3` inabadilisha siku hiyo moja, na kwa `repeat: "all"` mfululizo wote.

Kwa `lanes` mwonekano `lanes` una safu kwa kila mtu, chumba au gari: ramani zenye `value`, `label` na ukitaka `note`. `lane` ya tukio inataja safu yake; lisilo na safu liko kwenye safu ya mwisho, "Halijapangiwa", inayoonekana ikihitajika tu. Kwa `lanes_in={["lanes", "week"]}` kila siku ya wiki inagawanywa kwa safu, inayofaa safu mbili au tatu. Safu zinasogea kando na saa zinabaki. `on_move` ina `lane` pia, ambayo ni `""` kwa "Halijapangiwa".

Kwa `time_zone`, kama `"Africa/Nairobi"`, tukio lenye `DateTime` au maandishi ya ISO yenye tofauti ya saa linaonyeshwa kwa saa ya ukanda huo. `NaiveDateTime` na `Date` hazibadiliki. **Elixir inajua UTC pekee.** Kwa ukanda mwingine programu yako inahitaji hifadhidata ya kanda za saa, kama kifurushi `tz`; kiongeze kwenye `mix.exs` na ukitaje kwenye `config/config.exs`:

```elixir
config :elixir, :time_zone_database, Tz.TimeZoneDatabase
```

Bila hiyo, na kwa ukanda usiojulikana, kalenda inatoa `ArgumentError` inayoeleza la kufanya. Hakiki kwanza ukanda ulioandikwa na mtu kwa `DateTime.now/1`. `on_move` na `on_slot_select` zinatuma saa za ukanda huo pamoja na `time_zone`; `move/3` inazirudisha kwenye ukanda wa tukio.

Mstari wa saa ya sasa unaanza na `now`, ambayo utoe kwa saa za mahali alipo mtu; bila hiyo saa ya `time_zone` inatumika, au ya seva.

## Marejeo ya API

### `<.event_calendar>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | kitambulisho cha kalenda. |
| `label` (Inahitajika) | `string` | `—` | jina la kalenda kwa kisoma skrini. |
| `events` | `list` | `[]` | matukio. |
| `date` | `any` | `nil` | siku inayoonyeshwa, au siku yoyote ya mwezi au wiki hiyo. Kawaida ni leo. |
| `view` | `"month" \| "week" \| "day" \| "days" \| "agenda" \| "lanes"` | `"month"` | `month`, `week`, `day`, `days`, `agenda` au `lanes`. |
| `views` | `list` | `nil` | mionekano ambayo mtu anaweza kuchagua. Kawaida ni yote, `lanes` ikiwa kuna safu tu. |
| `shortcuts` | `boolean` | `true` | kama kitufe cha kibodi kinachagua mwonekano ukiwa ndani ya kalenda. |
| `now` | `any` | `nil` | saa ya sasa kwa saa za mahali alipo mtu. |
| `categories` | `list` | `[]` | ramani zenye `value`, `label` na `tone`; zinaonyeshwa kama ufunguo. |
| `marker` | `"box" \| "dot"` | `"box"` | kwenye mwezi tukio ni kisanduku chenye rangi (`box`) au maandishi baada ya nukta (`dot`). |
| `max_events` | `integer` | `nil` | mistari mingapi kwa siku ya mwezi. Kawaida ni inayoenea. |
| `week_starts_on` | `nil \| 0 \| 1 \| 2 \| 3 \| 4 \| 5 \| 6` | `nil` | 0 ni Jumapili. Kawaida ni Jumapili kwa Kiingereza na Jumatatu kwingine. |
| `weekends` | `boolean` | `true` | kama Jumamosi na Jumapili zinaonyeshwa. |
| `week_numbers` | `boolean` | `false` | namba ya ISO ya kila wiki. |
| `now_line` | `boolean` | `true` | mstari wa saa ya sasa. |
| `mark_days_off` | `boolean` | `false` | kama `days_off` zina rangi hafifu nyuma. |
| `days_off` | `list` | `[6, 7]` | siku za wiki, 1 ni Jumatatu, na tarehe, kama sikukuu. |
| `add_button` | `boolean` | `false` | kitufe cha kuongeza kwenye kila siku ya mwezi. Kinahitaji `on_slot_select`. |
| `fixed_weeks` | `boolean` | `true` | wiki sita kila mwezi, ili wiki isibadilike urefu; kwa `false` ni wiki zilizopo. |
| `time_format` | `"24" \| "12"` | `"24"` | `24` au `12`. |
| `first_hour` | `integer` | `0` | siku inaanza saa ngapi kwenye mionekano ya saa. |
| `last_hour` | `integer` | `24` | inaisha saa ngapi. |
| `scroll_to` | `integer` | `7` | saa iliyo juu mwanzoni. |
| `hour_height` | `integer` | `64` | urefu wa saa moja, kwa pikseli. |
| `interval` | `15 \| 30 \| 60` | `60` | dakika kati ya mistari miwili na saa zake. |
| `slot_minutes` | `15 \| 30 \| 60` | `30` | urefu wa muda ulio wazi, kwa dakika. |
| `step` | `integer` | `15` | hatua ya kuhamisha, kwa dakika. |
| `day_count` | `integer` | `5` | mwonekano `days` una siku ngapi. |
| `agenda_days` | `integer` | `30` | `agenda` inaonyesha siku ngapi mbele. |
| `lanes` | `list` | `[]` | ramani zenye `value`, `label` na `note`: safu moja kwa kila moja kwenye mwonekano `lanes`. |
| `lanes_in` | `list` | `["lanes"]` | mionekano ya saa inayogawanywa kwa safu. |
| `lane_width` | `integer` | `144` | upana mdogo kabisa wa safu, kwa pikseli. |
| `time_zone` | `string` | `nil` | inaonyesha matukio kwa ukanda huu, kama `Africa/Nairobi`. Inahitaji hifadhidata ya kanda za saa. |
| `time_zones` | `list` | `[]` | kanda za kuchagua kwenye mipangilio: maandishi au `{jina, ukanda}`. |
| `time_zone_database` | `any` | `nil` | moduli ya hifadhidata. Kawaida ni ile ya programu yako. |
| `on_navigate` | `any` | `nil` | jina la tukio au `%JS{}`; inapokea `date` na `view`. |
| `on_select` | `any` | `nil` | jina la tukio au `%JS{}`; inapokea `item`, na `repeat_day` likijirudia. |
| `on_slot_select` | `any` | `nil` | jina la tukio au `%JS{}`; inapokea `start`, `end` na `all_day`, na `lane` na `time_zone` zikiwekwa. |
| `on_move` | `any` | `nil` | inaruhusu kuhamisha na kurefusha matukio; inapokea `item`, `start`, `end` na `all_day`, na `repeat_day`, `lane` na `time_zone` zikiwepo. |
| `on_settings` | `any` | `nil` | jina la tukio au `%JS{}`; inaonyesha "Mipangilio" na inapokea `setting` na `to`, au `reset`. Tazama `settings/2`. |
| `movable` | `boolean` | `true` | kama matukio yanaweza kuhamishwa. |
| `resizable` | `boolean` | `true` | kama urefu wake unaweza kubadilishwa. |
| `drawable` | `boolean` | `true` | kama kuburuta juu ya muda ulio wazi kunauchukua wote. |
| `overlap` | `boolean` | `true` | kwa `false` muda uliochukuliwa kwenye safu hiyo unakataliwa unapoburuta. |
| `target` | `any` | `nil` | `phx-target` ya matukio. |
| `loading` | `boolean` | `false` | matukio yako njiani: nafasi yake inashikiliwa, au ya zamani yanafifia. |
| `class` | `any` | `nil` | kwenye fremu. Inatoa urefu mwingine, kama `h-full`. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kalenda. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `actions` |  | mwisho wa upau, kama kitufe cha tukio jipya. |
| `footer` |  | kwenye safu ya chini, baada ya ufunguo wa rangi. |
| `event` |  | kinachoonyeshwa na tukio kwenye mionekano ya saa na `agenda`; `:let` ni tukio kama ulivyolitoa. |
| `lane` |  | kichwa cha safu; `:let` ni safu kama ulivyoitoa. |

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Tab` | Inapita kwenye vitufe, matukio na, kama kituo kimoja, siku au muda ulio wazi |
| `ArrowUp`, `ArrowDown` | Kwenye siku iliyo wazi, wiki nyuma au mbele; kwenye muda ulio wazi, uliotangulia au unaofuata |
| `ArrowLeft`, `ArrowRight` | Inakwenda siku iliyotangulia au inayofuata |
| `Home`, `End` | Inakwenda muda wa kwanza au wa mwisho wa siku, au siku ya wiki |
| `Enter`, `Space` | Inachagua tukio, siku au muda |
| `Shift + ArrowUp`, `Shift + ArrowDown` | Inahamisha tukio kwa hatua moja, kwenye mwezi kwa wiki; kwenye muda au siku iliyo wazi, inachukua inayofuata pia |
| `Shift + ArrowLeft`, `Shift + ArrowRight` | Inahamisha tukio kwa siku moja, au kwenda safu iliyotangulia au inayofuata; kwenye siku iliyo wazi, inachukua inayofuata pia |
| `Alt + Shift + ArrowUp`, `Alt + Shift + ArrowDown` | Inahamisha mwisho wa tukio kwa hatua moja, kwenye mwezi kwa wiki |
| `Alt + Shift + ArrowLeft`, `Alt + Shift + ArrowRight` | Inahamisha siku ya mwisho ya tukio la siku nzima |
| `Ctrl + Shift + ArrowUp`, `Ctrl + Shift + ArrowDown` | Inahamisha mwanzo wa tukio kwa hatua moja, kwenye mwezi kwa wiki |
| `Ctrl + Shift + ArrowLeft`, `Ctrl + Shift + ArrowRight` | Inahamisha siku ya kwanza ya tukio la siku nzima |
| `M`, `W`, `D`, `5`, `A`, `G` | Inaonyesha mwezi, wiki, siku, siku kadhaa, ajenda au safu |
| `Escape` | Inamaliza kuburuta, na tukio linarudi; inafunga menyu au kidokezo |
