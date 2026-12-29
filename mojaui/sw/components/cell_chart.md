# Cell Chart

Chati ndogo sana za seli za jedwali: mstari, pau yenye lengo, pete, badiliko, alama na joto.

```elixir
defmodule MyAppWeb.CellChartBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.CellChart

  def render(assigns) do
    ~H"""
    <dl
      id={@id}
      class="grid w-full max-w-md grid-cols-[auto_1fr] items-center gap-x-8 gap-y-4 p-6 text-sm"
    >
      <dt class="text-muted-foreground">Visits</dt>
      <dd>
        <.cell_line
          points={[12, 18, 15, nil, 22, 30, 28]}
          label="Visits, last 7 days"
        />
      </dd>
      <dt class="text-muted-foreground">Budget used</dt>
      <dd><.cell_bar value={640} max={1000} /></dd>
      <dt class="text-muted-foreground">Done</dt>
      <dd><.cell_ring value={45} /></dd>
      <dt class="text-muted-foreground">Change</dt>
      <dd><.cell_change value={12.5} /></dd>
      <dt class="text-muted-foreground">Quality</dt>
      <dd><.cell_score value={4} /></dd>
      <dt class="text-muted-foreground">Orders</dt>
      <dd><.cell_heat value={1240} max={1500} /></dd>
      <dt class="text-muted-foreground">No value</dt>
      <dd><.cell_ring value={nil} /></dd>
    </dl>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add cell_chart
```

## Matumizi

Function sita ndogo, moja kwa kila aina. Chukua zile ambazo jedwali lako linahitaji.

```heex
<.data_table id="campaigns" label="Kampeni" rows={@campaigns}>
  <:col :let={c} label="Kampeni">{c.name}</:col>
  <:col :let={c} label="Matembezi"><.cell_line points={c.visits} label="Matembezi" /></:col>
  <:col :let={c} label="Bajeti iliyotumika"><.cell_bar value={c.spent} max={c.budget} target={c.plan} good="under" /></:col>
  <:col :let={c} label="Imekamilika"><.cell_ring value={c.done} /></:col>
  <:col :let={c} label="Badiliko"><.cell_change value={c.change} /></:col>
  <:col :let={c} label="Ubora"><.cell_score value={c.quality} /></:col>
  <:col :let={c} label="Mauzo"><.cell_heat value={c.sales} max={@most} /></:col>
</.data_table>
```

Zinafanya kazi kwenye seli yoyote au mstari wa maandishi, hata bila `data_table`.

## `max` moja kwa safu wima nzima

Ipe kila `cell_heat` ya safu wima `max` ileile, yaani thamani kubwa kuliko zote. Kila safu ikiwa na `max` yake, rangi haziwezi kulinganishwa. `max` ya 0 inatoa kosa kwa `cell_bar` na `cell_ring`.

## Sema upande upi ni mzuri

Gharama inayopanda si habari njema: tumia `good="down"` kwenye `cell_change`, na `good="under"` kwenye `cell_bar` yenye `target`. Thamani isiyopo ni `nil`, si 0: inaonyesha kistari.

## Mifano

### Pau yenye lengo

Alama ni lengo. Pau iliyo upande usiofaa inapoteza rangi yake, na maneno yanasema hivyo pia.

```elixir
defmodule MyAppWeb.CellChartBars do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.CellChart

  def render(assigns) do
    ~H"""
    <dl
      id={@id}
      class="grid w-full max-w-md grid-cols-[auto_1fr] items-center gap-x-8 gap-y-4 p-6 text-sm"
    >
      <dt class="text-muted-foreground">Target reached</dt>
      <dd><.cell_bar value={86} max={100} target={75} tone="chart-3" /></dd>
      <dt class="text-muted-foreground">Below the target</dt>
      <dd><.cell_bar value={52} max={100} target={75} tone="chart-3" /></dd>
      <dt class="text-muted-foreground">Less is better</dt>
      <dd><.cell_bar value={52} max={100} target={75} good="under" tone="chart-3" /></dd>
      <dt class="text-muted-foreground">Your own text</dt>
      <dd><.cell_bar value={1.2} max={2} display="TZS 1.2M" tone="primary" /></dd>
    </dl>
    """
  end
end
```

### Jedwali la joto

Toa thamani kubwa ileile kwa kila seli, ili rangi zilinganishwe.

```elixir
defmodule MyAppWeb.CellChartHeat do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.CellChart
  import MyAppWeb.Components.UI.Table

  defp hours do
    [
      {"Mon", [4, 18, 31, 12]},
      {"Tue", [6, 22, 27, 9]},
      {"Wed", [3, 25, 38, 14]},
      {"Thu", [0, 16, 29, 20]}
    ]
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-lg p-6">
      <.table label="Orders by hour" lines="none">
        <.table_header>
          <.table_row>
            <.table_head scope="col">Day</.table_head>
            <.table_head :for={hour <- ~w(08:00 11:00 14:00 17:00)} scope="col" class="text-end">
              {hour}
            </.table_head>
          </.table_row>
        </.table_header>
        <.table_body>
          <.table_row :for={{day, counts} <- hours()} class="hover:bg-transparent">
            <.table_cell>{day}</.table_cell>
            <.table_cell :for={count <- counts} class="p-1">
              <.cell_heat value={count} max={38} class="w-full" />
            </.table_cell>
          </.table_row>
        </.table_body>
      </.table>
    </div>
    """
  end
end
```

### Kwenye jedwali la kawaida

Zinafanya kazi kwenye seli yoyote, hata bila data table.

```elixir
defmodule MyAppWeb.CellChartTable do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.CellChart
  import MyAppWeb.Components.UI.Table

  defp shops do
    [
      %{name: "Kariakoo", days: [30, 34, 31, 40, 44], change: 12, done: 91, score: 5},
      %{name: "Mwanza", days: [22, 21, 19, 18, 15], change: -8, done: 48, score: 2},
      %{name: "Arusha", days: [12, 12, 13, 12, 12], change: 0, done: 70, score: 4}
    ]
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-2xl p-6">
      <.table label="Shops">
        <.table_header>
          <.table_row>
            <.table_head scope="col">Shop</.table_head>
            <.table_head scope="col">Orders</.table_head>
            <.table_head scope="col" class="text-end">Change</.table_head>
            <.table_head scope="col">Goal</.table_head>
            <.table_head scope="col">Quality</.table_head>
          </.table_row>
        </.table_header>
        <.table_body>
          <.table_row :for={shop <- shops()}>
            <.table_cell class="font-medium">{shop.name}</.table_cell>
            <.table_cell>
              <.cell_line points={shop.days} label="Orders, last 5 days" />
            </.table_cell>
            <.table_cell class="text-end"><.cell_change value={shop.change} /></.table_cell>
            <.table_cell><.cell_bar value={shop.done} max={100} target={80} /></.table_cell>
            <.table_cell><.cell_score value={shop.score} /></.table_cell>
          </.table_row>
        </.table_body>
      </.table>
    </div>
    """
  end
end
```

## Kuhusu

HTML tu, hakuna JavaScript. Kila moja ni function yake, kwa sababu kila moja inahitaji namba tofauti. Zote zinaandika namba kama maandishi, kwenye skrini au kwa msomaji wa skrini, kwa hiyo umbo au rangi kamwe haisemi peke yake:

```heex
<:col :let={c} label="Visits"><.cell_line points={c.visits} label="Visits, last 7 days" /></:col>
<:col :let={c} label="Spent"><.cell_bar value={c.spent} max={c.budget} target={c.plan} /></:col>
<:col :let={c} label="Done"><.cell_ring value={c.done} max={100} /></:col>
<:col :let={c} label="Change"><.cell_change value={c.change} /></:col>
<:col :let={c} label="Quality"><.cell_score value={c.quality} /></:col>
<:col :let={c} label="Orders"><.cell_heat value={c.orders} max={@most} /></:col>
```

`cell_line` ni mwendo wa thamani: mstari mwembamba na namba ya mwisho kando yake. `cell_bar` ni sehemu ya kitu kizima; kwa `target` alama inasimama mahali thamani inapopaswa kuwa, na maneno yanasema kama imefikiwa. `cell_ring` ni sehemu hiyohiyo kama pete, kwa safu wima nyembamba. `cell_change` ni kupanda au kushuka, kwa mshale na ishara. `cell_score` ni alama kati ya nukta chache. `cell_heat` ni namba juu ya rangi inayokolea kadiri namba inavyokuwa kubwa: toa `max` ileile kwa kila seli ya safu wima.

`display` ni namba unavyoiandika (`"TZS 1.2M"`). Thamani ya `nil` haipo: inaonyesha kistari bila umbo, si sifuri.

## Marejeo ya API

### `<.cell_line>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `points` (Inahitajika) | `list` | `—` | namba, na `nil` kwa inayokosekana. |
| `label` (Inahitajika) | `string` | `—` | mstari unaonyesha nini, kwa msomaji wa skrini. |
| `display` | `string` | `nil` | namba kama maandishi. |
| `show_value` | `boolean` | `true` | inaandika namba ya mwisho kando ya mstari. |
| `width` | `integer` | `72` | upana wa mstari kwa px. |
| `tone` | `"chart-1" \| "chart-2" \| "chart-3" \| "chart-4" \| "chart-5" \| "primary" \| "success" \| "destructive" \| "muted"` | `"chart-1"` | rangi, kutoka tokeni za mandhari. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengee cha nje. |

### `<.cell_bar>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `value` (Inahitajika) | `any` | `—` | namba ya seli. `nil` inaonyesha kistari. |
| `max` (Inahitajika) | `any` | `—` | kitu kizima, au thamani kubwa zaidi ya safu wima. |
| `target` | `any` | `nil` | mahali thamani inapopaswa kuwa: alama kwenye pau. |
| `good` | `"over" \| "under"` | `"over"` | upande au mwelekeo ulio habari njema. |
| `display` | `string` | `nil` | namba kama maandishi. |
| `tone` | `"chart-1" \| "chart-2" \| "chart-3" \| "chart-4" \| "chart-5" \| "primary" \| "success" \| "destructive" \| "muted"` | `"chart-1"` | rangi, kutoka tokeni za mandhari. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengee cha nje. |

### `<.cell_ring>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `value` (Inahitajika) | `any` | `—` | namba ya seli. `nil` inaonyesha kistari. |
| `max` | `any` | `100` | kitu kizima, au thamani kubwa zaidi ya safu wima. |
| `display` | `string` | `nil` | namba kama maandishi. |
| `tone` | `"chart-1" \| "chart-2" \| "chart-3" \| "chart-4" \| "chart-5" \| "primary" \| "success" \| "destructive" \| "muted"` | `"chart-1"` | rangi, kutoka tokeni za mandhari. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengee cha nje. |

### `<.cell_change>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `value` (Inahitajika) | `any` | `—` | namba ya seli. `nil` inaonyesha kistari. |
| `unit` | `string` | `"%"` | kinachoandikwa baada ya namba. |
| `display` | `string` | `nil` | namba kama maandishi. |
| `good` | `"up" \| "down"` | `"up"` | upande au mwelekeo ulio habari njema. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengee cha nje. |

### `<.cell_score>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `value` (Inahitajika) | `any` | `—` | namba ya seli. `nil` inaonyesha kistari. |
| `max` | `integer` | `5` | kitu kizima, au thamani kubwa zaidi ya safu wima. |
| `tone` | `"chart-1" \| "chart-2" \| "chart-3" \| "chart-4" \| "chart-5" \| "primary" \| "success" \| "destructive" \| "muted"` | `"primary"` | rangi, kutoka tokeni za mandhari. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengee cha nje. |

### `<.cell_heat>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `value` (Inahitajika) | `any` | `—` | namba ya seli. `nil` inaonyesha kistari. |
| `max` (Inahitajika) | `any` | `—` | kitu kizima, au thamani kubwa zaidi ya safu wima. |
| `min` | `any` | `0` | thamani isiyo na rangi. |
| `display` | `string` | `nil` | namba kama maandishi. |
| `tone` | `"chart-1" \| "chart-2" \| "chart-3" \| "chart-4" \| "chart-5" \| "primary" \| "success" \| "destructive"` | `"chart-1"` | rangi, kutoka tokeni za mandhari. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengee cha nje. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Hakuna chochote hapa kinachopata fokasi.
