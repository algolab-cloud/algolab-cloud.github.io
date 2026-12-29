# Gantt

A plan on a time line: tasks and their parts, progress, milestones, what waits for what, and planned against real dates.

```elixir
defmodule MyAppWeb.GanttProject do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Gantt

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, scale: "week", chosen: nil)}

  @impl true
  def handle_event("scale", %{"value" => scale}, socket),
    do: {:noreply, assign(socket, scale: scale)}

  def handle_event("choose", %{"value" => task}, socket),
    do: {:noreply, assign(socket, chosen: task)}

  defp tasks do
    [
      %{
        id: "plan",
        label: "Planning",
        children: [
          %{
            id: "ask",
            label: "Ask the readers",
            start: ~D[2026-09-28],
            end: ~D[2026-10-06],
            progress: 100
          },
          %{
            id: "budget",
            label: "Budget",
            start: ~D[2026-10-07],
            end: ~D[2026-10-09],
            progress: 100,
            after: ["ask"]
          },
          %{
            id: "go",
            label: "Go-ahead",
            start: ~D[2026-10-12],
            milestone: true,
            after: ["budget"]
          }
        ]
      },
      %{
        id: "rooms",
        label: "Rooms",
        children: [
          %{
            id: "paint",
            label: "Paint the walls",
            start: ~D[2026-10-13],
            end: ~D[2026-10-20],
            progress: 40,
            after: ["go"],
            tone: "chart-3"
          },
          %{
            id: "shelves",
            label: "Put up the shelves",
            start: ~D[2026-10-19],
            end: ~D[2026-10-28],
            progress: 0,
            after: ["paint"],
            tone: "chart-3"
          },
          %{
            id: "light",
            label: "New lamps",
            start: ~D[2026-10-26],
            end: ~D[2026-10-30],
            after: ["paint"],
            tentative: true,
            tone: "chart-3"
          }
        ]
      },
      %{
        id: "opening",
        label: "Opening",
        children: [
          %{
            id: "books",
            label: "Bring in the books",
            start: ~D[2026-11-02],
            end: ~D[2026-11-10],
            after: ["shelves", "light"],
            tone: "chart-5"
          },
          %{
            id: "invite",
            label: "Invitations",
            start: ~D[2026-10-22],
            end: ~D[2026-10-27],
            after: ["go"],
            tone: "chart-5"
          },
          %{
            id: "open",
            label: "Doors open",
            start: ~D[2026-11-14],
            milestone: true,
            after: ["books", "invite"],
            tone: "chart-5"
          }
        ]
      }
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.gantt
        id="gantt-project"
        label="A new reading room"
        tasks={tasks()}
        scale={@scale}
        today={~D[2026-10-16]}
        on_scale_change="scale"
        value={@chosen}
        on_select="choose"
        target={@myself}
      />
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add gantt
```

## Usage

Give it an `id`, a `label` and a list of tasks. The server works out the time line, the bars and the lines between them.

```heex
<.gantt
  id="move"
  label="Office move"
  tasks={[
    %{id: "pack", label: "Pack", start: ~D[2026-10-05], end: ~D[2026-10-09], progress: 60},
    %{id: "carry", label: "Carry", start: ~D[2026-10-12], end: ~D[2026-10-13], after: ["pack"]},
    %{id: "open", label: "Open", start: ~D[2026-10-14], milestone: true, after: ["carry"]}
  ]}
/>
```

## Composition

The rows come from `tasks`; the slots change what is in them.

```text
gantt
├── :actions            at the end of the bar over the chart
├── :name               the name of a task
├── :col                a column beside the names
├── :bar                what is on a bar
├── :tooltip_content    the tooltip of a bar
└── :empty              when there are no tasks
```

```heex
<.gantt id="move" label="Office move" tasks={@tasks} on_scale_change="scale" scale={@scale}>
  <:actions><.button phx-click="new">New task</.button></:actions>
  <:col :let={row} label="Who">{row.task[:who]}</:col>
</.gantt>
```

The bar goes to today, one screen of time on or back, and shows a menu of scales with `on_scale_change`:

```elixir
def handle_event("scale", %{"value" => scale}, socket),
  do: {:noreply, assign(socket, scale: scale)}
```

`controls={false}` leaves the bar out.

## Change by hand

`on_change` lets people move and stretch the bars and set the progress. Add `narrow="timeline"` if they should do so on a phone too: the list shown there by default cannot be changed.

```heex
<.gantt id="move" label="Office move" tasks={@tasks} on_change="change" narrow="timeline" />
```

Letting go sends one event. Keep the change with `put_change/2`, from the same module. To refuse it, leave the tasks as they are: the bar goes back by itself.

```elixir
def handle_event("change", %{"end" => last} = params, socket) do
  if last > "2026-10-30" do
    {:noreply, put_flash(socket, :error, "All must be done by 30 October.")}
  else
    {:noreply, update(socket, :tasks, &put_change(&1, params))}
  end
end
```

The event comes from the browser. Check on the server that this person may change this task; `put_change/2` does not look at `locked`.

## Dates

`end` is the last day of the task, not the day after it. A task of one day has the same `start` and `end`. In the event both are ISO strings, such as `"2026-10-13"`.

The line for today follows the server's day in UTC. Pass `today` to use the day where the person is.

## Examples

### Planned and real

A building plan in months. The thin line under a bar is the first plan; a task that ends later is marked.

```elixir
defmodule MyAppWeb.GanttConstruction do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Gantt

  defp task(id, label, from, to, planned, more) do
    Map.merge(%{id: id, label: label, start: from, end: to, planned: planned}, Map.new(more))
  end

  defp tasks do
    [
      %{
        id: "ground",
        label: "Ground",
        who: "",
        children: [
          task(
            "clear",
            "Clear the site",
            ~D[2026-05-04],
            ~D[2026-05-22],
            {~D[2026-05-04], ~D[2026-05-22]},
            progress: 100,
            who: "Team A"
          ),
          task(
            "footing",
            "Foundations",
            ~D[2026-05-25],
            ~D[2026-07-10],
            {~D[2026-05-25], ~D[2026-06-26]},
            progress: 100,
            after: ["clear"],
            who: "Team A"
          )
        ]
      },
      %{
        id: "shell",
        label: "Building",
        who: "",
        children: [
          task(
            "walls",
            "Walls",
            ~D[2026-07-13],
            ~D[2026-09-11],
            {~D[2026-06-29], ~D[2026-08-28]},
            progress: 70,
            after: ["footing"],
            tone: "chart-2",
            who: "Team B"
          ),
          task(
            "roof",
            "Roof",
            ~D[2026-09-14],
            ~D[2026-10-09],
            {~D[2026-08-31], ~D[2026-10-09]},
            progress: 0,
            after: ["walls"],
            tone: "chart-2",
            who: "Team B"
          ),
          %{
            id: "dry",
            label: "Roof closed",
            start: ~D[2026-10-12],
            milestone: true,
            after: ["roof"],
            tone: "chart-2",
            who: ""
          }
        ]
      },
      %{
        id: "inside",
        label: "Inside",
        who: "",
        children: [
          task(
            "pipes",
            "Water and power",
            ~D[2026-10-13],
            ~D[2026-11-20],
            {~D[2026-10-12], ~D[2026-11-20]},
            after: ["dry"],
            tone: "chart-3",
            who: "Team C"
          ),
          task(
            "floors",
            "Floors and paint",
            ~D[2026-11-23],
            ~D[2026-12-18],
            {~D[2026-11-23], ~D[2026-12-18]},
            after: ["pipes"],
            tentative: true,
            tone: "chart-3",
            who: "Team C"
          )
        ]
      }
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.gantt
        id="gantt-construction"
        label="A school kitchen"
        tasks={tasks()}
        scale="month"
        size="lg"
        today={~D[2026-08-19]}
        scroll_to="start"
        baseline
        class="max-h-[30rem]"
      >
        <:col :let={row} label="Who" width="5rem">{row.task[:who]}</:col>
        <:col :let={row} label="Done" width="4rem" class="text-end">
          {row.progress && "#{row.progress}%"}
        </:col>
      </.gantt>
    </div>
    """
  end
end
```

### Who is free

Several bars on one row for each person. Work that overlaps stands under each other.

```elixir
defmodule MyAppWeb.GanttCapacity do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Gantt

  defp job(id, label, from, to, tone, more \\ []) do
    Map.merge(%{id: id, label: label, start: from, end: to, tone: tone}, Map.new(more))
  end

  defp people do
    kitchen = "Kitchen"
    stairs = "Stairs"
    garden = "Garden wall"
    leave = "Leave"

    [
      %{
        id: "p1",
        label: "Carpenter 1",
        days: 9,
        bars: [
          job("p1-a", stairs, ~D[2026-10-05], ~D[2026-10-09], "chart-1"),
          job("p1-b", kitchen, ~D[2026-10-12], ~D[2026-10-15], "chart-3")
        ]
      },
      %{
        id: "p2",
        label: "Carpenter 2",
        days: 13,
        bars: [
          job("p2-a", kitchen, ~D[2026-10-05], ~D[2026-10-13], "chart-3"),
          job("p2-b", stairs, ~D[2026-10-12], ~D[2026-10-16], "chart-1"),
          job("p2-c", garden, ~D[2026-10-19], ~D[2026-10-21], "chart-2", tentative: true)
        ]
      },
      %{
        id: "p3",
        label: "Mason",
        days: 6,
        bars: [
          job("p3-a", leave, ~D[2026-10-05], ~D[2026-10-08], "muted"),
          job("p3-b", garden, ~D[2026-10-09], ~D[2026-10-16], "chart-2")
        ]
      },
      %{
        id: "p4",
        label: "Painter",
        days: 0,
        bars: []
      }
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.gantt
        id="gantt-capacity"
        label="Work in October"
        tasks={people()}
        scale="day"
        from={~D[2026-10-05]}
        to={~D[2026-10-30]}
        today={~D[2026-10-07]}
        holidays={[~D[2026-10-20]]}
        scroll_to="start"
        name_label="Person"
        name_width="15rem"
      >
        <:name :let={row}>
          <span class="flex items-center justify-between gap-2">
            <span class="truncate">{row.task.label}</span>
            <span class={[
              "text-xs tabular-nums",
              if(row.task.days > 10,
                do: "font-medium text-destructive",
                else: "text-muted-foreground"
              )
            ]}>
              {gettext("%{days} of 10 days", days: row.task.days)}
            </span>
          </span>
        </:name>
      </.gantt>
    </div>
    """
  end
end
```

### Change it by hand

Move a bar, stretch its ends or set its progress. The server refuses what ends after 30 October.

```elixir
defmodule MyAppWeb.GanttEditable do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Gantt
  import MyAppWeb.Components.UI.Icon

  @last ~D[2026-10-30]

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, tasks: tasks(), refused: nil)}

  @impl true
  def handle_event("change", %{"end" => last} = params, socket) do
    if last > Date.to_iso8601(@last) do
      {:noreply, assign(socket, refused: params["value"])}
    else
      {:noreply, socket |> update(:tasks, &put_change(&1, params)) |> assign(refused: nil)}
    end
  end

  # Something else changes while a bar is held.
  def handle_event("add", _params, socket) do
    extra = %{
      id: "extra",
      label: "Thank the helpers",
      start: ~D[2026-10-29],
      end: ~D[2026-10-30]
    }

    {:noreply, update(socket, :tasks, &Enum.uniq_by(&1 ++ [extra], fn task -> task.id end))}
  end

  def handle_event("reset", _params, socket),
    do: {:noreply, assign(socket, tasks: tasks(), refused: nil)}

  defp tasks do
    [
      %{
        id: "menu",
        label: "Choose the menu",
        start: ~D[2026-10-05],
        end: ~D[2026-10-08],
        progress: 100
      },
      %{
        id: "shop",
        label: "Buy the food",
        start: ~D[2026-10-12],
        end: ~D[2026-10-16],
        progress: 50,
        after: ["menu"],
        tone: "chart-3"
      },
      %{
        id: "cook",
        label: "Cook",
        start: ~D[2026-10-19],
        end: ~D[2026-10-22],
        progress: 0,
        after: ["shop"],
        tone: "chart-2"
      },
      %{
        id: "party",
        label: "The meal",
        start: ~D[2026-10-23],
        milestone: true,
        after: ["cook"],
        tone: "chart-4"
      },
      %{
        id: "hall",
        label: "Hall booked",
        start: ~D[2026-10-21],
        end: ~D[2026-10-24],
        locked: true,
        tone: "muted"
      }
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full gap-3">
      <.gantt
        id="gantt-editable"
        label="A shared meal"
        tasks={@tasks}
        scale="day"
        from={~D[2026-10-02]}
        to={~D[2026-11-06]}
        today={~D[2026-10-14]}
        scroll_to="start"
        narrow="timeline"
        on_change="change"
        target={@myself}
      >
        <:actions>
          <.button id="gantt-editable-add" phx-click="add" phx-target={@myself}>
            <.icon name="plus" /> Add a task
          </.button>
        </:actions>
      </.gantt>
      <div class="flex min-h-6 flex-wrap items-center gap-4 text-sm">
        <p id="gantt-editable-note" role="status" class="me-auto text-destructive">
          {@refused && "All must be done by 30 October. It went back."}
        </p>
        <button
          type="button"
          id="gantt-editable-reset"
          class="min-h-6 rounded-md underline underline-offset-4"
          phx-click="reset"
          phx-target={@myself}
        >
          Start again
        </button>
        <span id="gantt-editable-tick" class="sr-only">{@tick}</span>
      </div>
    </div>
    """
  end
end
```

### Small, for a glance

Low rows, full colours and names beside the bars, over a year in quarters.

```elixir
defmodule MyAppWeb.GanttCompact do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Gantt

  defp tasks do
    [
      {"t1", "New website", ~D[2026-01-12], ~D[2026-04-17], 100, "chart-1"},
      {"t2", "Second shop", ~D[2026-03-02], ~D[2026-08-28], 60, "chart-3"},
      {"t3", "Delivery by bicycle", ~D[2026-06-01], ~D[2026-09-25], 25,
       "chart-2"},
      {"t4", "Staff training", ~D[2026-08-03], ~D[2026-11-13], nil,
       "chart-5"},
      {"t5", "Solar roof", ~D[2026-10-05], ~D[2026-12-18], nil, "chart-4"}
    ]
    |> Enum.map(fn {id, label, from, to, progress, tone} ->
      %{
        id: id,
        label: label,
        start: from,
        end: to,
        progress: progress,
        tone: tone,
        tentative: id == "t5"
      }
    end)
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.gantt
        id="gantt-compact"
        label="This year"
        tasks={tasks()}
        scale="quarter"
        size="sm"
        variant="solid"
        today={~D[2026-07-08]}
        scroll_to="start"
        name_width="11rem"
      />
    </div>
    """
  end
end
```

### Nothing yet, and loading

What shows before there are tasks, and while they are on their way.

```elixir
defmodule MyAppWeb.GanttStates do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Gantt

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full gap-6">
      <.gantt id="gantt-empty" label="An empty plan" tasks={[]}>
        <:empty>
          <div class="grid justify-items-center gap-3 py-8 text-center">
            <p class="font-medium">No tasks yet</p>
            <p class="text-muted-foreground">
              Add the first one and the time line appears.
            </p>
            <.button size="sm">Add a task</.button>
          </div>
        </:empty>
      </.gantt>
      <.gantt id="gantt-loading" label="A plan on its way" tasks={[]} loading />
    </div>
    """
  end
end
```

### Right to left

Time runs from right to left.

```elixir
defmodule MyAppWeb.GanttRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Gantt

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, tasks: tasks())}

  @impl true
  def handle_event("change", params, socket),
    do: {:noreply, update(socket, :tasks, &put_change(&1, params))}

  defp tasks do
    [
      %{
        id: "garden",
        label: "Garden",
        children: [
          %{
            id: "dig",
            label: "Dig the beds",
            start: ~D[2026-10-05],
            end: ~D[2026-10-14],
            progress: 60
          },
          %{
            id: "plant",
            label: "Plant the trees",
            start: ~D[2026-10-19],
            end: ~D[2026-10-30],
            after: ["dig"],
            tone: "chart-3"
          },
          %{
            id: "water",
            label: "First watering",
            start: ~D[2026-10-31],
            milestone: true,
            after: ["plant"],
            tone: "chart-3"
          }
        ]
      }
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full">
      <.gantt
        id="gantt-rtl"
        label="Garden"
        tasks={@tasks}
        today={~D[2026-10-12]}
        scroll_to="start"
        on_change="change"
        target={@myself}
      />
    </div>
    """
  end
end
```

## About

<.gantt id="plan" label="Office move" tasks={@tasks} />

The server works everything out from a list of tasks: the time that is shown, the bars, the
summaries and the lines between tasks. A colocated hook (`phx-hook=".Gantt"`) opens and
closes branches, scrolls, and moves a bar while someone holds it.

### Tasks

`tasks` is a list of maps (atom or string keys):

  * `id` (unique) and `label`;
  * `start` and `end`: a `Date` or an ISO string. The end is the last day, so a task of one
    day has the same date twice;
  * `progress`: 0 to 100;
  * `children`: the parts of the task. Its own bar is then a summary: from the first start to
    the last end, with the progress of the parts by their length;
  * `milestone: true`: a moment, drawn as a diamond on `start`;
  * `after`: the ids of the tasks that must end before this one starts;
  * `planned`: `{start, end}` as it was first planned, drawn with `baseline`;
  * `tone`: `chart-1` to `chart-5`, `primary`, `success`, `destructive` or `muted`;
  * `tentative: true`: not certain yet, drawn with stripes and a broken line;
  * `locked: true`: cannot be changed by hand;
  * `bars`: several bars on one row, such as the jobs of a person. Each is a map like a task.
    Bars that overlap go on lanes of their own.

A task with no dates is a row with no bar.

### The time line

`scale` is `day`, `week`, `month` or `quarter`. The time that shows follows from the tasks; set
`from` and `to` to choose it. Days off (`days_off`, and `holidays`) are shaded in the two finer
scales. Dates are written in the page's language, and the week starts where the language starts it.

### The bar

The bar is the same as over `event_calendar`: a button that goes to today, the scale as a menu,
two arrows that go one screen of time back and on, and the months that show. The menu is there
with `on_scale_change`, which gets `%{"value" => scale}`. The slot `:actions` is at the end.
`controls={false}` leaves out all but that slot. `show/2` goes to a date or a task from a
button of your own.

### What needs a look

A task that starts before one it waits for has ended gets a warning sign, and the line between
them is broken and red. So does a task that ends later than planned, or that should have
ended before today. The words are in the tooltip and are read out. `marks={false}` turns it off.

### On a narrow page

Below 32rem the chart is a list with the dates in words. `narrow="timeline"` keeps the time
line, with a small column of names; choose it when bars are changed by hand.

### Changing by hand

With `on_change` a bar can be moved, stretched at both ends, and its progress set; `editable` says
which of these. The steps are days, or weeks in the two coarser scales (`snap`). On a touch
screen a bar is taken hold of after a short press, so that the page still scrolls.

Letting go sends one event. The bar stays where it was put until the server answers, and
then shows what the server says. So a change is refused by doing nothing.

    def handle_event("change", params, socket),
      do: {:noreply, update(socket, :tasks, &MojaUI.Components.Gantt.put_change(&1, params))}

`params` holds `id`, `value` (the task), `change` (`move`, `start`, `end` or `progress`), `start`, `end`
and `progress`. They come from the browser: check that the person may do it. A change from the server
in the middle of a move does not end it.

### Slots

`:name`, `:bar` and `:tooltip_content` get a map with `task` (your own map), `start`, `end`, `progress`, `summary`,
`milestone` and `notes` (what needs a look, in words). `:col` adds a column beside the names.

## API Reference

### `<.gantt>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | The ids of the rows and the bars derive from it. |
| `label` | `string` | `nil` | The chart's name for a screen reader. Required unless `aria-labelledby` is given. |
| `tasks` (Required) | `list` | `—` | The tasks and their parts; see "Tasks". |
| `scale` | `"day" \| "week" \| "month" \| "quarter"` | `"week"` | How fine the time line is: `day`, `week`, `month` or `quarter`. |
| `from` | `any` | `nil` | The first day that shows. Follows from the tasks if left out. |
| `to` | `any` | `nil` | The last day that shows. Follows from the tasks if left out. |
| `today` | `any` | `nil` | The day of the line for today: a date, `nil` for the server's day (UTC), `false` for no line. |
| `scroll_to` | `any` | `"today"` | What shows first: `today` (or the start, if today is outside the schedule), `start` or a date. |
| `days_off` | `list` | `[6, 7]` | The shaded days of the week, 1 for Monday to 7 for Sunday. `[]` for none. |
| `holidays` | `list` | `[]` | More shaded days, as dates. |
| `week_starts_on` | `integer` | `nil` | The first day of the week, 0 for Sunday. Defaults to Sunday in English, Monday otherwise. |
| `day_width` | `integer` | `nil` | How wide a day is, in pixels, in place of the scale's. |
| `size` | `"sm" \| "default" \| "lg"` | `"default"` | The height of the rows. |
| `variant` | `"soft" \| "solid"` | `"soft"` | `soft`: a light bar with a line around it. `solid`: a full colour, with the label beside it. |
| `bar_label` | `"auto" \| "inside" \| "beside" \| "none"` | `"auto"` | Where the name on a bar is. `auto` puts it inside when there is room, else beside it. |
| `baseline` | `boolean` | `false` | Draws what was `planned` as a thin line under each bar. |
| `links` | `boolean` | `true` | Draws the lines between tasks. |
| `marks` | `boolean` | `true` | Marks tasks that are late or start too early. |
| `tooltip` | `boolean` | `true` | Shows the dates and more when a bar is pointed at. |
| `narrow` | `"list" \| "timeline"` | `"list"` | Below 32rem: a list with the dates in words, or the time line with a small column of names. |
| `name_label` | `string` | `nil` | The heading over the names. Defaults to "Task". |
| `name_width` | `string` | `"14rem"` | How wide the column of names is. |
| `open` | `list` | `nil` | The ids of the open tasks, when the server keeps them. Left out, all are open at first. |
| `on_open_change` | `any` | `nil` | Event name or `%JS{}`; receives `%{"id" => id, "open" => ids}`. |
| `value` | `any` | `nil` | The id of the chosen task. |
| `on_select` | `any` | `nil` | Event name or `%JS{}` for a click or `Enter` on a task; receives `%{"id" => id, "value" => task}`. |
| `on_change` | `any` | `nil` | Event name or `%JS{}`. Lets people change the bars; see "Changing by hand". |
| `editable` | `list` | `["move", "resize", "progress"]` | What can be changed, with `on_change`: any of `move`, `resize` and `progress`. |
| `snap` | `integer` | `nil` | How many days one step is. Defaults to 1, and to 7 in the scales `month` and `quarter`. |
| `controls` | `boolean` | `true` | Shows the bar over the chart; see "The bar". |
| `scales` | `list` | `["day", "week", "month", "quarter"]` | The scales the menu offers. |
| `shortcuts` | `boolean` | `true` | Whether a key chooses a scale while the focus is in the chart. |
| `on_scale_change` | `any` | `nil` | Event name or `%JS{}`; shows the menu of scales and receives `%{"id" => id, "value" => scale}`. |
| `target` | `any` | `nil` | `phx-target` for the events. |
| `loading` | `boolean` | `false` | The tasks are on their way: placeholder rows. |
| `class` | `any` | `nil` | Merged onto the frame. `max-h-96` makes the rows scroll under the head. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `name` |  | The name of a task, in place of its label. `:let` gives the map of "Slots". |
| `bar` |  | What is on a bar, in place of its label. `:let` gives the map of "Slots". |
| `tooltip_content` |  | The tooltip of a bar. `:let` gives the map of "Slots". |
| `actions` |  | At the end of the bar, such as a button for a new task. |
| `empty` |  | Shown when there are no tasks. |
| `col` | `label`, `width`, `class` | A column beside the names. `:let` gives the map of "Slots". |

## Keyboard

Pattern: Treegrid

| Key | Action |
| --- | --- |
| `ArrowDown`, `ArrowUp` | Moves to the next or the previous task |
| `ArrowRight` | Opens a task with parts, or moves to its first part (left in right-to-left) |
| `ArrowLeft` | Closes a task with parts, or moves to the task it belongs to (right in right-to-left) |
| `Home`, `End` | Moves to the first or the last task |
| `Enter` | On a task, brings its bar into view and chooses it |
| `Tab` | From a task to its bar, when it can be changed |
| `Space`, `Enter` | On a bar, picks it up; again, puts it down |
| `ArrowLeft`, `ArrowRight` | Moves the held bar; with `Shift` its end, with `Alt` its start |
| `ArrowUp`, `ArrowDown` | Changes the progress of the held bar |
| `Escape` | Puts the held bar back, hides the tooltip or closes the menu |
| `D`, `W`, `M`, `Q` | Shows days, weeks, months or quarters |
