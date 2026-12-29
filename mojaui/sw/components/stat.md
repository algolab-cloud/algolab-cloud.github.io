# Stat

Takwimu yenye jina, badiliko, maelezo na grafu ndogo ndani ya mstari, wazi kwa kawaida na yenye fremu ukiomba.

```elixir
defmodule MyAppWeb.StatOpen do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Stat

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <.stat_band id={"#{@id}-band"} cols={4}>
        <.stat
          id={"#{@id}-calls"}
          label="Calls today"
          value="128"
          delta="12%"
          delta_dir="up"
          spark={[12, 18, 15, 22, 30, 28, 34]}
          spark_label="Calls, last seven days"
          note="Answered by the line"
        />
        <.stat
          id={"#{@id}-missed"}
          label="Missed"
          value="9"
          delta="3%"
          delta_dir="down"
          delta_good="down"
          spark={[14, 12, 13, 10, 11, 9, 9]}
          spark_label="Missed calls, last seven days"
        />
        <.stat
          id={"#{@id}-answer"}
          label="Answer rate"
          value="94.2"
          unit="%"
          tone="accent"
          spark={[88, 90, 91, 90, 93, 94, 94]}
        />
        <.stat
          id={"#{@id}-busy"}
          label="Lines busy"
          value="12"
          of="16"
          delta="1"
          delta_dir="flat"
        />
      </.stat_band>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add stat
```

## Matumizi

```heex
<.stat_band>
  <.stat label="Simu za leo" value="214" delta="+12" delta_dir="up" note="tangu jana" />
</.stat_band>
```

## Muundo

```text
stat_band
└── stat (:action)
sparkline
```

## Takwimu za kweli

Weka `delta_good` ili namba inayoshuka bado iweze kuwa habari njema. Ipe kila `sparkline/1` `label` inayosema inaonyesha nini.

## Mifano

### Mkanda wenye fremu

Takwimu zile zile ndani ya fremu moja.

```elixir
defmodule MyAppWeb.StatFramed do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Stat

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <.stat_band id={"#{@id}-band"} cols={3} framed>
        <.stat
          label="Revenue"
          prefix="TZS"
          value="4,210,000"
          delta="8%"
          delta_dir="up"
        />
        <.stat
          label="Refunds"
          prefix="TZS"
          value="120,000"
          delta="2%"
          delta_dir="up"
          delta_good="down"
          tone="alert"
        />
        <.stat
          label="Average call"
          value="3.4"
          unit="min"
        />
      </.stat_band>
    </div>
    """
  end
end
```

### Grafu ndogo peke yake

Chati ndogo ya mstari isiyo na mihimili.

```elixir
defmodule MyAppWeb.StatSparkline do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Stat

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full flex-col gap-4 p-6">
      <div class="flex items-center gap-4 text-sm">
        <span class="w-32 text-muted-foreground">With area</span>
        <.sparkline
          id={"#{@id}-area"}
          points={[3, 5, 4, 8, 6, 9, 12]}
          width={160}
          label="Rising, from 3 to 12"
          class="text-chart-1"
        />
      </div>
      <div class="flex items-center gap-4 text-sm">
        <span class="w-32 text-muted-foreground">Line only</span>
        <.sparkline
          id={"#{@id}-line"}
          points={[9, 7, 8, 4, 5, 2]}
          width={160}
          area={false}
          label="Falling, from 9 to 2"
          class="text-destructive"
        />
      </div>
    </div>
    """
  end
end
```

### Takwimu za moja kwa moja

Tarakimu zinazunguka hadi thamani mpya, na grafu inajichora.

```elixir
defmodule MyAppWeb.StatLive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Stat

  @impl true
  def update(assigns, socket),
    do: {:ok, socket |> assign(assigns) |> assign_new(:calls, fn -> 128 end)}

  @impl true
  def handle_event("call", _params, socket),
    do: {:noreply, update(socket, :calls, &(&1 + 17))}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xl gap-4 p-6">
      <.stat_band id={"#{@id}-band"} cols={2}>
        <.stat
          id={"#{@id}-calls"}
          animate
          label="Calls today"
          value={@calls}
          delta="12%"
          delta_dir="up"
          spark={[12, 18, 15, 22, 30, 28, 34]}
        />
        <.stat
          id={"#{@id}-revenue"}
          animate
          label="Revenue"
          prefix="TZS"
          value={@calls * 2350}
          spark={[30, 28, 34, 31, 40, 44, 52]}
        />
      </.stat_band>
      <.button
        variant="outline"
        size="sm"
        class="justify-self-start"
        phx-click="call"
        phx-target={@myself}
      >
        Add calls
      </.button>
    </div>
    """
  end
end
```

### Mwendo chini ya kielekezi

Namba iliyo chini ya kielekezi inakua kidogo.

```elixir
defmodule MyAppWeb.StatHover do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Stat

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.stat_band id={"#{@id}-band"} cols={3} framed>
        <.stat label="Calls today" value="128" hover="grow" />
        <.stat label="Missed" value="9" hover="grow" />
        <.stat
          label="Answer rate"
          value="94.2"
          unit="%"
          tone="accent"
          hover="grow"
        />
      </.stat_band>
    </div>
    """
  end
end
```

## Kuhusu

HTML tu, hakuna JavaScript. Takwimu ni wazi kwa kawaida: hakuna fremu wala kadi, ni jina, nambari na, ukitoa `spark`, grafu nyembamba kando yake. `stat_band` huweka takwimu kadhaa kwenye safu; `framed` huchora mpaka na mistari myembamba ya kutenganisha.

```heex
<.stat_band id="overview" cols={4}>
  <.stat label="Simu za leo" value="128" delta="12%" delta_dir="up"
    spark={[12, 18, 15, 22, 30, 28]} spark_label="Simu, siku sita zilizopita" />
  <.stat label="Zilizokosa" value="9" delta="3%" delta_dir="down" delta_good="down" />
  <.stat label="Laini zinazotumika" value="12" of="16" />
</.stat_band>
```

Nambari ni za upana sawa (tabular). `prefix` na `unit` huwekwa ndogo kabla na baada ya nambari (`TZS`, `%`); `of` ni kikomo ("12 kati ya 16").

Badiliko hupakwa rangi kulingana na kama ni habari njema: `delta_dir` husema nambari ilielekea wapi na `delta_good` ni upande gani ni mzuri. Rangi si ishara pekee: mshale huchorwa, na visoma-skrini husikia "Juu 12%" au `delta_label`.

`sparkline` pia ni ya umma. Ni mstari mwembamba (pamoja na eneo hafifu hiari) juu ya nambari, unaoishia kwenye nukta. Hupata rangi yake kutoka `currentColor`. Ni pambo isipokuwa ukitoa `label`, ambayo huifanya picha yenye jina hilo.

`hover="grow"` huacha namba ikue kidogo kielekezi kikiwa juu ya kipimo, au kibodi ikiwa kwenye kiungo chake. Kipimo chenyewe hakisogei.

## Marejeo ya API

### `<.stat_band>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `cols` | `2 \| 3 \| 4 \| 5 \| 6` | `4` | Columns from the md width up. |
| `framed` | `boolean` | `false` | Draw a border and thin dividers around the stats. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.stat>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `label` (Inahitajika) | `string` | `—` |  |
| `value` (Inahitajika) | `any` | `—` | A display string or a number (thousands are grouped). `nil` shows a dash. |
| `prefix` | `string` | `nil` | Set small before the number, such as a currency. |
| `unit` | `string` | `nil` | Set small after the number, such as `%` or `ms`. |
| `of` | `string` | `nil` | A limit, set small after the number ("of 16"). |
| `of_label` | `string` | `nil` | The word before the limit. Defaults to "of". |
| `note` | `string` | `nil` | One quiet line that puts the number in context. |
| `delta` | `string` | `nil` | A change such as `12%`. The arrow is drawn for you. |
| `delta_dir` | `"up" \| "down" \| "flat"` | `"flat"` |  |
| `delta_good` | `"up" \| "down"` | `"up"` | Which direction is good news, so the change gets the right colour. |
| `delta_label` | `string` | `nil` | The change in words for screen readers. Defaults to "Up 12%" or "Down 12%". |
| `spark` | `list` | `nil` | Numbers for a small graph beside the figure. |
| `spark_label` | `string` | `nil` | Names the graph for screen readers. |
| `tone` | `"default" \| "accent" \| "alert" \| "muted"` | `"default"` | `accent` colours the one figure that matters, `alert` marks a problem. |
| `animate` | `boolean` | `false` | tarakimu zinazunguka thamani inapobadilika, na grafu inajichora. Inahitaji `id`. |
| `hover` | `"none" \| "grow"` | `"none"` | `none` au `grow`: namba inakua kidogo chini ya kielekezi. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `action` |  | A small link under the figure. |

### `<.sparkline>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `points` (Inahitajika) | `list` | `—` | Numbers, with `nil` for a missing one. |
| `width` | `integer` | `120` |  |
| `height` | `integer` | `32` |  |
| `area` | `boolean` | `true` | Fill faintly under the line. |
| `label` | `string` | `nil` | Gives the graph a name. Without it the graph is decorative. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Hakuna chochote hapa kinachopata kitovu.
