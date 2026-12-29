# Gantt

Mpango kwenye mstari wa muda: kazi na sehemu zake, maendeleo, hatua muhimu, ipi inasubiri ipi, na tarehe zilizopangwa dhidi ya halisi.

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

## Usakinishaji

```bash
mix moja_ui.add gantt
```

## Matumizi

Ipe `id`, `label` na orodha ya kazi. Seva hupata mstari wa muda, pau na mistari kati yake.

```heex
<.gantt
  id="move"
  label="Kuhamisha ofisi"
  tasks={[
    %{id: "pack", label: "Kufunga", start: ~D[2026-10-05], end: ~D[2026-10-09], progress: 60},
    %{id: "carry", label: "Kubeba", start: ~D[2026-10-12], end: ~D[2026-10-13], after: ["pack"]},
    %{id: "open", label: "Kufungua", start: ~D[2026-10-14], milestone: true, after: ["carry"]}
  ]}
/>
```

## Muundo

Mistari hutoka kwenye `tasks`; nafasi hubadilisha kilichomo.

```text
gantt
├── :actions            mwisho wa upau juu ya chati
├── :name               jina la kazi
├── :col                safu kando ya majina
├── :bar                kilicho kwenye pau
├── :tooltip_content    kidokezo cha pau
└── :empty              pasipo kazi
```

```heex
<.gantt id="move" label="Kuhamisha ofisi" tasks={@tasks} on_scale_change="scale" scale={@scale}>
  <:actions><.button phx-click="new">Kazi mpya</.button></:actions>
  <:col :let={row} label="Nani">{row.task[:who]}</:col>
</.gantt>
```

Upau huenda leo, skrini moja ya muda mbele au nyuma, na huonyesha menyu ya vipimo ukiwa na `on_scale_change`:

```elixir
def handle_event("scale", %{"value" => scale}, socket),
  do: {:noreply, assign(socket, scale: scale)}
```

`controls={false}` huacha upau.

## Kubadilisha kwa mkono

`on_change` huwaruhusu watu kusogeza na kuvuta pau, na kuweka maendeleo. Ongeza `narrow="timeline"` ikiwa wafanye hivyo kwenye simu pia: orodha inayoonyeshwa hapo kwa kawaida haiwezi kubadilishwa.

```heex
<.gantt id="move" label="Kuhamisha ofisi" tasks={@tasks} on_change="change" narrow="timeline" />
```

Kuachia hutuma tukio moja. Hifadhi badiliko kwa `put_change/2`, ya moduli hiyohiyo. Kulikataa, acha kazi zilivyo: pau hurudi yenyewe.

```elixir
def handle_event("change", %{"end" => last} = params, socket) do
  if last > "2026-10-30" do
    {:noreply, put_flash(socket, :error, "Yote yaishe kufikia tarehe 30 Oktoba.")}
  else
    {:noreply, update(socket, :tasks, &put_change(&1, params))}
  end
end
```

Tukio hutoka kwenye kivinjari. Hakikisha kwenye seva kwamba mtu huyu anaruhusiwa kubadilisha kazi hii; `put_change/2` haiangalii `locked`.

## Tarehe

`end` ni siku ya mwisho ya kazi, si siku inayofuata. Kazi ya siku moja ina `start` na `end` sawa. Kwenye tukio zote mbili ni maneno ya ISO, kama `"2026-10-13"`.

Mstari wa leo hufuata siku ya seva kwa UTC. Toa `today` kutumia siku ya mahali alipo mtu.

## Mifano

### Iliyopangwa na halisi

Mpango wa ujenzi kwa miezi. Mstari mwembamba chini ya kila pau ni mpango wa kwanza; kazi inayochelewa kuisha huwekewa alama.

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

### Nani yuko huru

Pau kadhaa kwenye mstari mmoja kwa kila mtu. Kazi zinazogongana huwekwa moja chini ya nyingine.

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

### Ibadilishe kwa mkono

Sogeza pau, vuta ncha zake au weka maendeleo yake. Seva hukataa kinachoisha baada ya tarehe 30 Oktoba.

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

### Ndogo, kwa kutazama haraka

Mistari mifupi, rangi kamili na majina kando ya pau, kwa mwaka mzima kwa robo.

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

### Bado hakuna kitu, na inapakia

Kinachoonekana kabla ya kuwa na kazi, na zinapokuwa njiani.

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

### Kulia kwenda kushoto

Muda huenda kutoka kulia kwenda kushoto.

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

## Kuhusu

```heex
<.gantt id="plan" label="Kuhamisha ofisi" tasks={@tasks} />
```

Seva hupata kila kitu kutoka kwenye orodha ya kazi: muda unaoonekana, pau, muhtasari na mistari kati ya kazi. Hook iliyo ndani ya kijenzi (`phx-hook=".Gantt"`) hufungua na kufunga matawi, husogeza ukurasa pembeni, na husogeza pau mtu anapoishika.

### Kazi

`tasks` ni orodha ya ramani (funguo za atomu au maneno):

- `id` (ya kipekee) na `label`;
- `start` na `end`: `Date` au neno la ISO. `end` ni siku ya mwisho, kwa hiyo kazi ya siku moja ina tarehe ileile mara mbili;
- `progress`: 0 hadi 100;
- `children`: sehemu za kazi. Pau yake basi ni muhtasari: kutoka mwanzo wa kwanza hadi mwisho wa mwisho;
- `milestone: true`: hatua muhimu, huchorwa kama almasi kwenye `start`;
- `after`: `id` za kazi ambazo lazima ziishe kabla hii haijaanza;
- `planned`: `{mwanzo, mwisho}` ilivyopangwa mara ya kwanza, huchorwa ukiwa na `baseline`;
- `tone`: `chart-1` hadi `chart-5`, `primary`, `success`, `destructive` au `muted`;
- `tentative: true`: bado haina uhakika, huchorwa kwa michirizi na mstari uliokatika;
- `locked: true`: haiwezi kubadilishwa kwa mkono;
- `bars`: pau kadhaa kwenye mstari mmoja, kama kazi za mtu mmoja. Zinazogongana hupata njia zao wenyewe.

Kazi isiyo na tarehe ni mstari usio na pau.

### Mstari wa muda

`scale` ni `day`, `week`, `month` au `quarter`. Muda unaoonekana hutokana na kazi; weka `from` na `to` kuuchagua. Siku za mapumziko (`days_off` na `holidays`) hutiwa kivuli kwa siku na wiki. Tarehe huandikwa kwa lugha ya ukurasa.

### Upau

Upau ni uleule wa `event_calendar`: kitufe cha kwenda leo, kipimo kama menyu, mishale miwili ya kwenda skrini moja ya muda mbele au nyuma, na miezi inayoonekana. Menyu iko ukiwa na `on_scale_change`, inayopata `%{"value" => scale}`. Nafasi `:actions` iko mwishoni. `controls={false}` huacha yote isipokuwa nafasi hiyo. `show/2` huenda kwenye tarehe au kazi kutoka kwenye kitufe chako.

### Kinachohitaji kuangaliwa

Kazi inayoanza kabla ile inayoisubiri haijaisha hupata alama ya onyo, na mstari kati yao huwa mwekundu na uliokatika. Vivyo hivyo kazi inayochelewa kuliko ilivyopangwa, au iliyopaswa kuisha kabla ya leo. Maneno yako kwenye kidokezo na husomwa. `marks={false}` huizima.

### Kwenye ukurasa mwembamba

Chini ya 32rem chati huwa orodha yenye tarehe kwa maneno. `narrow="timeline"` hubakiza mstari wa muda, pamoja na safu ndogo ya majina; ichague pau zinapobadilishwa kwa mkono.

### Kubadilisha kwa mkono

Ukiwa na `on_change` pau inaweza kusogezwa, kuvutwa ncha zote mbili, na maendeleo yake kuwekwa; `editable` husema ni yapi kati ya haya. Hatua ni siku, au wiki kwa vipimo viwili vikubwa (`snap`). Kwenye skrini ya kugusa pau hushikwa baada ya kubonyeza kidogo, ili ukurasa uendelee kusogea.

Kuachia hutuma tukio moja. Pau hubaki ilipowekwa hadi seva ijibu, kisha huonyesha seva inachosema. Kwa hiyo badiliko hukataliwa kwa kutofanya chochote.

```elixir
def handle_event("change", params, socket),
  do: {:noreply, update(socket, :tasks, &MojaUI.Components.Gantt.put_change(&1, params))}
```

`params` ina `id`, `value` (kazi), `change` (`move`, `start`, `end` au `progress`), `start`, `end` na `progress`. Hutoka kwenye kivinjari: hakikisha mtu ana ruhusa. Badiliko la seva katikati ya kusogeza halikatishi.

### Nafasi

`:name`, `:bar` na `:tooltip_content` hupata ramani yenye `task` (ramani yako), `start`, `end`, `progress`, `summary`, `milestone` na `notes` (kinachohitaji kuangaliwa, kwa maneno). `:col` huongeza safu kando ya majina.

## Marejeo ya API

### `<.gantt>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | `id` za mistari na pau hutokana nayo. |
| `label` | `string` | `nil` | jina la chati kwa kisoma skrini. Inahitajika isipokuwa `aria-labelledby` imetolewa. |
| `tasks` (Inahitajika) | `list` | `—` | kazi na sehemu zake. |
| `scale` | `"day" \| "week" \| "month" \| "quarter"` | `"week"` | `day`, `week`, `month` au `quarter`. |
| `from` | `any` | `nil` | siku ya kwanza inayoonekana. Hutokana na kazi ikiachwa. |
| `to` | `any` | `nil` | siku ya mwisho inayoonekana. Hutokana na kazi ikiachwa. |
| `today` | `any` | `nil` | siku ya mstari wa leo: tarehe, `nil` kwa siku ya seva (UTC), `false` bila mstari. |
| `scroll_to` | `any` | `"today"` | kinachoonekana kwanza: `today`, `start` au tarehe. |
| `days_off` | `list` | `[6, 7]` | siku za wiki zenye kivuli, 1 ni Jumatatu hadi 7 Jumapili. `[]` kwa kutokuwa nazo. |
| `holidays` | `list` | `[]` | siku nyingine zenye kivuli, kama tarehe. |
| `week_starts_on` | `integer` | `nil` | siku ya kwanza ya wiki, 0 ni Jumapili. |
| `day_width` | `integer` | `nil` | upana wa siku kwa pikseli, badala ya ule wa kipimo. |
| `size` | `"sm" \| "default" \| "lg"` | `"default"` | kimo cha mistari: `sm`, `default` au `lg`. |
| `variant` | `"soft" \| "solid"` | `"soft"` | `soft`: pau nyepesi yenye mstari kuizunguka. `solid`: rangi kamili, jina likiwa kando. |
| `bar_label` | `"auto" \| "inside" \| "beside" \| "none"` | `"auto"` | mahali pa jina: `auto`, `inside`, `beside` au `none`. |
| `baseline` | `boolean` | `false` | huchora kilichopangwa kama mstari mwembamba chini ya kila pau. |
| `links` | `boolean` | `true` | huchora mistari kati ya kazi. |
| `marks` | `boolean` | `true` | huweka alama kwenye kazi zilizochelewa au zinazoanza mapema mno. |
| `tooltip` | `boolean` | `true` | huonyesha tarehe na zaidi pau inapoelekezwa. |
| `narrow` | `"list" \| "timeline"` | `"list"` | chini ya 32rem: `list` au `timeline`. |
| `name_label` | `string` | `nil` | kichwa cha safu ya majina. Kawaida ni "Kazi". |
| `name_width` | `string` | `"14rem"` | upana wa safu ya majina. |
| `open` | `list` | `nil` | `id` za kazi zilizofunguliwa, seva inapozitunza. Ikiachwa, zote huwa wazi mwanzoni. |
| `on_open_change` | `any` | `nil` | jina la tukio au `%JS{}`; hupata `%{"id" => id, "open" => ids}`. |
| `value` | `any` | `nil` | `id` ya kazi iliyochaguliwa. |
| `on_select` | `any` | `nil` | jina la tukio au `%JS{}` la kubofya au `Enter` kwenye kazi. |
| `on_change` | `any` | `nil` | jina la tukio au `%JS{}`. Huruhusu watu kubadilisha pau. |
| `editable` | `list` | `["move", "resize", "progress"]` | kinachoweza kubadilishwa: `move`, `resize` na `progress`. |
| `snap` | `integer` | `nil` | hatua moja ni siku ngapi. Kawaida 1, na 7 kwa `month` na `quarter`. |
| `controls` | `boolean` | `true` | huonyesha upau juu ya chati. |
| `scales` | `list` | `["day", "week", "month", "quarter"]` | vipimo ambavyo menyu hutoa. |
| `shortcuts` | `boolean` | `true` | kama kitufe cha kibodi huchagua kipimo ukiwa ndani ya chati. |
| `on_scale_change` | `any` | `nil` | jina la tukio au `%JS{}`; huonyesha menyu ya vipimo. |
| `target` | `any` | `nil` | `phx-target` ya matukio. |
| `loading` | `boolean` | `false` | kazi ziko njiani: mistari ya kushikilia nafasi. |
| `class` | `any` | `nil` | madarasa ya ziada kwenye fremu. `max-h-96` hufanya mistari isogee chini ya kichwa. |
| `rest` | `global` | `—` | sifa nyingine kwenye kifuniko. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `name` |  | jina la kazi, badala ya `label`. |
| `bar` |  | kilicho kwenye pau, badala ya `label`. |
| `tooltip_content` |  | kidokezo cha pau. |
| `actions` |  | mwisho wa upau, kama kitufe cha kazi mpya. |
| `empty` |  | huonyeshwa pasipo kazi. |
| `col` | `label`, `width`, `class` | safu kando ya majina, yenye `label`, `width` na `class`. |

## Kibodi

Mtindo: Treegrid

| Kitufe | Kitendo |
| --- | --- |
| `ArrowDown`, `ArrowUp` | Husogea kwenye kazi inayofuata au iliyotangulia |
| `ArrowRight` | Hufungua kazi yenye sehemu, au huingia kwenye sehemu yake ya kwanza (kushoto kwa maandishi ya kulia kwenda kushoto) |
| `ArrowLeft` | Hufunga kazi yenye sehemu, au hurudi kwenye kazi inayoimiliki (kulia kwa maandishi ya kulia kwenda kushoto) |
| `Home`, `End` | Husogea kwenye kazi ya kwanza au ya mwisho |
| `Enter` | Kwenye kazi, huleta pau yake ionekane na huichagua |
| `Tab` | Kutoka kwenye kazi hadi pau yake, inapoweza kubadilishwa |
| `Space`, `Enter` | Kwenye pau, huishika; tena, huiweka chini |
| `ArrowLeft`, `ArrowRight` | Husogeza pau iliyoshikwa; pamoja na `Shift` mwisho wake, pamoja na `Alt` mwanzo wake |
| `ArrowUp`, `ArrowDown` | Hubadilisha maendeleo ya pau iliyoshikwa |
| `Escape` | Huirudisha pau iliyoshikwa, huficha kidokezo au hufunga menyu |
| `D`, `W`, `M`, `Q` | Huonyesha siku, wiki, miezi au robo mwaka |
