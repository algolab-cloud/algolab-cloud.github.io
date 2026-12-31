# Scheduler

Ubao wa kupangia: watu, vyumba au magari kwenye safu na muda kwa upana, wenye nafasi za kuhamisha, kurefusha na kuchora, na kazi zinazosubiri kupangwa.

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

## Usakinishaji

```bash
mix moja_ui.add scheduler
```

## Matumizi

```heex
<.scheduler
  id="crew"
  label="Timu"
  resources={@people}
  events={@jobs}
  date={@date}
  view={@view}
  on_navigate="show"
  on_move="move"
/>
```

Safu na nafasi ni orodha mbili za ramani. Nafasi isiyo na `start` inasubiri kwenye orodha kando ya ubao:

```elixir
people = [
  %{value: "amina", label: "Amina Said", note: "Fundi", group: "Umeme", hours: {8, 17}, days: 1..5},
  %{value: "baraka", label: "Baraka John", off: [%{start: ~D[2027-03-04], end: ~D[2027-03-05], label: "Likizo"}]}
]

jobs = [
  %{value: "1", label: "Nyaya za duka", resource: "amina", start: ~N[2027-03-03 08:00:00], end: ~N[2027-03-03 15:00:00]},
  %{value: "2", label: "Kukagua mita", minutes: 180}
]
```

Ubao unatuma matukio tu. Hakuna kinachobadilika mpaka ujibu:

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

Pakia nafasi zinazoonekana tu: `period/3` inatoa siku ya kwanza na ya mwisho ya mwonekano.

## Muundo

```text
scheduler
├── :actions (mwishoni mwa upau)
├── :resource, :let={resource} (jina la safu)
├── :event, :let={event} (kilichomo kwenye nafasi)
└── :empty (kukiwa hakuna safu)
```

## Nafasi mpya

Kwa `on_slot_select` muda ulio wazi unabonyezwa, au unachorwa kwa kuburuta. `refuse` inasema mara moja safu ikiwa imechukuliwa au haipo:

```heex
<.scheduler
  id="rooms"
  label="Vyumba"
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
  # Fungua fomu, au andika nafasi.
end
```

## Mifano

### Vyumba kwa siku

Bonyeza nafasi, au buruta juu yake, kuweka nafasi mpya. Ukumbi unachukua mbili kwa wakati; vingine vinakataa wakati uliochukuliwa.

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

### Magari kwa mwezi

Siku nzima, kwenye safu fupi. Gari lililo kwenye matengenezo haliwezi kukodishwa.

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

### Seva inakataa

Kivinjari kinakuruhusu kuiachia popote, lakini seva inatunza meza kwa kundi moja kwa wakati. Nafasi isiyotosha inarudi.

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

### Mionekano na urefu

`variant` ni `soft`, `outline` au `edge`, na `size` ni `sm`, `default` au `lg`. Kilichomo kwenye nafasi kinaweza kuwa chako pia.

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

### Kutazama tu

Bila matukio ya seva hakuna kinachosogea. Nafasi mbili zisizotoshana zimewekwa alama.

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

## Kuhusu

```heex
<.scheduler id="crew" label="Timu" resources={@people} events={@jobs} date={@date} view={@view}
  on_navigate="show" on_move="move" />
```

```elixir
def handle_event("show", %{"date" => date, "view" => view}, socket),
  do: {:noreply, assign(socket, date: date, view: view)}

def handle_event("move", params, socket),
  do: {:noreply, update(socket, :jobs, &move(&1, params))}
```

Kwa shajara ya mtu mmoja tumia `event_calendar`, na kwa kazi zinazosubiriana `gantt`.

### Safu

`resources` ni orodha ya ramani: `value` ya pekee na `label`; `note`, mstari wa pili; `group`, safu za kundi moja ziko pamoja chini ya jina lake, linalozikunja; `avatar` (`true` kwa herufi za kwanza, au anwani ya picha) au `icon`; `hours`, saa za kazi kama `{8, 17}`, na `days`, siku za wiki kama `1..5`; `off`, orodha ya ramani zenye `start`, `end` na `label`, kama likizo; na `capacity`, nafasi ngapi zinatosha kwa wakati mmoja. Kawaida ni 1. Muda uliofungwa una mistari ya mshazari.

### Nafasi

`events` ni orodha ya ramani: `value` ya pekee, `label` na `resource`, yaani `value` ya safu yake; `start` na `end` (`NaiveDateTime`, `DateTime` au maandishi ya ISO; `Date` mbili ni siku nzima; bila `end` ni saa moja); `category` au `tone`; `note`, `icon` na `badge`; na `disabled`, isiyohamishika.

Isiyo na `start` inasubiri kupangwa. Iko kwenye orodha kando ya ubao, ina urefu wa `minutes`, na inaburutwa kwenda kwenye safu, au kurudi. `waiting` inasema orodha hiyo inaonekana lini.

Nafasi za safu moja zinazogongana ziko moja chini ya nyingine. Zikizidi `capacity` zina alama ya onyo.

### Mionekano

`day` inaonyesha saa kutoka `first_hour` hadi `last_hour`, `week` siku saba, `weeks` kumi na nne na `month` mwezi. `views` inasema mtu anaweza kuchagua ipi. `on_navigate` inatumwa na `date` na `view`; bila hiyo vitufe hivyo havipo. `period/3` inasema siku za kupakia.

### Kupanga

Kwa `on_move` nafasi inaburutwa kwenda muda au safu nyingine, na ncha zake zinairefusha au kuifupisha: kwa dakika za `step` kwenye siku, kwa nusu saa kwenye wiki, na kwa siku nzima kwenye mionekano mirefu. Tukio lina `item`, `resource`, `start`, `end` na `all_day`, au `waiting` ikirudi kwenye orodha, na `move/2` inaliandika kwenye orodha yako. Seva isipoihamisha, inarudi. Badiliko la seva katikati ya kuburuta halilikatishi.

`refuse={~w(overlap off)}` inasema wakati wa kuburuta kwamba safu imechukuliwa, au haipo. Kivinjari kinajua kilicho kwenye skrini tu, kwa hiyo uliza `free?/3` kwenye seva pia.

`on_slot_select` inatumwa na `resource`, `start` na `end` kwa muda ulio wazi unaobonyezwa au kuchorwa. `on_select` inatumwa na `item`, na `on_resource_select` na `resource`.

`load` inaonyesha chini ya kila jina kiasi cha muda wake kilichowekewa nafasi.

## Marejeo ya API

### `<.scheduler>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | kitambulisho cha ubao. |
| `label` (Inahitajika) | `string` | `—` | jina la ubao kwa kisoma skrini. |
| `resources` (Inahitajika) | `list` | `—` | safu. |
| `events` | `list` | `[]` | nafasi. |
| `date` | `any` | `nil` | siku yoyote ya kipindi kinachoonyeshwa. Kawaida ni leo. |
| `view` | `"day" \| "week" \| "weeks" \| "month"` | `"week"` | `day`, `week`, `weeks` au `month`. |
| `views` | `list` | `["day", "week", "weeks", "month"]` | mionekano ambayo mtu anaweza kuchagua. Mmoja unaficha chaguo. |
| `now` | `any` | `nil` | saa ya sasa kwenye ukanda wa saa wa mtu. Kawaida ni saa ya seva. |
| `now_line` | `boolean` | `true` | mstari wa saa ya sasa. |
| `categories` | `list` | `[]` | ramani zenye `value`, `label` na `tone`. |
| `legend` | `boolean` | `true` | makundi na rangi zake chini ya ubao. |
| `first_hour` | `integer` | `7` |  |
| `last_hour` | `integer` | `19` | 24 is midnight. |
| `step` | `integer` | `15` | nafasi inasogea kwa dakika ngapi kwenye siku. |
| `slot_minutes` | `integer` | `60` | urefu wa muda ulio wazi unaobonyezwa. |
| `weekends` | `boolean` | `true` | kama Jumamosi na Jumapili zinaonyeshwa. |
| `week_starts_on` | `nil \| 0 \| 1 \| 2 \| 3 \| 4 \| 5 \| 6` | `nil` | 0 ni Jumapili. Kawaida ni Jumapili kwa Kiingereza na Jumatatu kwingine. |
| `time_format` | `"24" \| "12"` | `"24"` | `24` au `12`. |
| `size` | `"sm" \| "default" \| "lg"` | `"default"` | urefu wa nafasi: `sm`, `default` au `lg`. |
| `variant` | `"soft" \| "outline" \| "edge"` | `"soft"` | `soft`, `outline` au `edge`. |
| `name_width` | `string` | `"12rem"` | upana wa safu wima ya majina. |
| `name_label` | `string` | `nil` | kichwa juu ya majina. |
| `column_width` | `integer` | `nil` | upana mdogo kabisa wa saa au siku, kwa pikseli. |
| `load` | `boolean` | `false` | inaonyesha kila safu imejaa kiasi gani. |
| `conflicts` | `boolean` | `true` | inaweka alama kwenye nafasi zisizotoshana. |
| `waiting` | `"auto" \| "always" \| "none"` | `"auto"` | orodha ya zisizopangwa: `auto`, `always` au `none`. |
| `waiting_label` | `string` | `nil` | kichwa cha orodha hiyo. |
| `movable` | `boolean` | `true` | kwa `on_move`: nafasi zinahamishwa. |
| `resizable` | `boolean` | `true` | kwa `on_move`: nafasi zinarefushwa au kufupishwa. |
| `refuse` | `list` | `[]` | kisichowezekana kwa kuburuta: `overlap`, na `off`, nje ya saa za safu. |
| `on_navigate` | `any` | `nil` | jina la tukio au `%JS{}`; inapokea `date` na `view`. |
| `on_select` | `any` | `nil` | jina la tukio au `%JS{}`; inapokea `item`. |
| `on_slot_select` | `any` | `nil` | jina la tukio au `%JS{}`; inapokea `resource`, `start` na `end`. |
| `on_resource_select` | `any` | `nil` | jina la tukio au `%JS{}`; inapokea `resource`. |
| `on_move` | `any` | `nil` | jina la tukio au `%JS{}`; inapokea `item`, `resource`, `start`, `end` na `all_day`, au `item` na `waiting`. |
| `target` | `any` | `nil` | `phx-target` ya matukio. |
| `loading` | `boolean` | `false` | nafasi ziko njiani: zimefifia. |
| `class` | `any` | `nil` | `max-h-96` inafanya safu zisogee chini ya kichwa. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye ubao. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `resource` |  | jina la safu badala ya `label` yake; `:let` ni ramani uliyoitoa. |
| `event` |  | kilichomo kwenye nafasi; `:let` ni ramani uliyoitoa. |
| `actions` |  | mwisho wa upau, kama kitufe cha nafasi mpya. |
| `empty` |  | mahali pa safu kukiwa hakuna. |

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Tab` | Inapita kwenye upau, majina, nafasi, muda ulio wazi na orodha. Nafasi ni kituo kimoja, na muda ulio wazi pia |
| `ArrowLeft`, `ArrowRight` | Inakwenda nafasi iliyotangulia au inayofuata kwenye safu; kwenye muda ulio wazi, hatua moja nyuma au mbele |
| `ArrowUp`, `ArrowDown` | Inakwenda safu ya juu au ya chini |
| `Home`, `End` | Inakwenda nafasi ya kwanza au ya mwisho ya safu; kwenye muda ulio wazi, muda wa kwanza au wa mwisho |
| `Enter`, `Space` | Inachagua nafasi au muda ulio wazi |
| `Shift + ArrowLeft`, `Shift + ArrowRight` | Inahamisha nafasi kwa hatua moja; kwenye muda ulio wazi, inaurefusha au kuufupisha |
| `Shift + ArrowUp`, `Shift + ArrowDown` | Inahamisha nafasi kwenda safu ya juu au ya chini |
| `Alt + Shift + ArrowLeft`, `Alt + Shift + ArrowRight` | Inahamisha mwisho wa nafasi kwa hatua moja |
| `Shift + Delete` | Inarudisha nafasi kwenye orodha |
| `Shift + ArrowDown` kwenye orodha | Inapanga nafasi kwenye safu ya kwanza yenye nafasi |
| `Escape` | Inamaliza kuburuta, na nafasi inarudi |
