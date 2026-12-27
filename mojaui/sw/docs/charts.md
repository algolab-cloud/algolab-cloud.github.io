# Chati

Kuna njia mbili. Chati ndogo zinachorwa na seva kwa HTML ya kawaida. Kubwa zaidi, zenye maelezo yanayofuata kipanya, zinachorwa ndani ya kivinjari na Apache ECharts.

| Unataka | Tumia | JavaScript |
|---|---|---|
| Nguzo kwa saa au siku | [time_chart](/mojaui/sw/components/time_chart/) | Hakuna |
| Majina yenye mstari kila moja | [bar_list](/mojaui/sw/components/bar_list/) | Hakuna |
| Hatua ambazo watu wanapungua njiani | [funnel_chart](/mojaui/sw/components/funnel_chart/) | Hakuna |
| Takwimu yenye mstari mdogo kando | [stat](/mojaui/sw/components/stat/) | Hakuna |
| Mistari, maeneo, pie, rada, tooltip | [chart](/mojaui/sw/components/chart/) | ECharts, kutoka npm |

## Chati ya kwanza

```sh
mix moja_ui.add time_chart
```

```heex
<.time_chart
  id="orders-by-day"
  title="Orders by day"
  x_label="Day"
  series={[%{name: "Shop", color: "chart-1"}, %{name: "Online", color: "chart-2"}]}
  data={[
    %{label: "Mon", values: [12, 5]},
    %{label: "Tue", values: [18, 7]},
    %{label: "Wed", values: [9, 11]}
  ]}
/>
```

Kila kipengee cha `data` ni nguzo moja, chenye thamani kwa kila mfululizo. Ni hayo tu: inafanya kazi kabla script yoyote haijapakiwa.

```elixir
defmodule MyAppWeb.TimeChartCallsByHour do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.TimeChart

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-3xl p-6">
      <.time_chart
        id={"#{@id}-chart"}
        title="Today's calls by hour"
        x_label="Hour"
        every={2}
        note="Calls"
        series={[
          %{name: "Staff", color: "chart-1"},
          %{name: "AI", color: "chart-3"},
          %{name: "Missed", color: "destructive", hatch: true}
        ]}
        data={[
          %{label: "08", values: [2, 1, 0]},
          %{label: "09", values: [5, 3, 1]},
          %{label: "10", values: [7, 5, 2]},
          %{label: "11", values: [6, 6, 1]},
          %{label: "12", values: [4, 4, 3]},
          %{label: "13", values: [3, 5, 2]},
          %{label: "14", values: [6, 7, 1]},
          %{label: "15", values: [8, 6, 0]},
          %{label: "16", values: [5, 4, 1]},
          %{label: "17", values: [2, 3, 0]}
        ]}
        cap={%{value: 16, label: "16 channels"}}
      />
    </div>
    """
  end
end
```

## Leta ECharts

Kijenzi cha `chart` kinachora kwa ECharts, ambayo unaiongeza mwenyewe. Hivyo programu isiyo na chati kama hizo haibebi chochote chake.

```sh
mix moja_ui.add chart
npm install echarts --prefix assets
```

Tengeneza faili `assets/js/echarts.js` yenye sehemu unazotumia:

```js
import * as echarts from "echarts/core"
import {BarChart, LineChart} from "echarts/charts"
import {GridComponent, TooltipComponent, LegendComponent} from "echarts/components"
import {SVGRenderer} from "echarts/renderers"

echarts.use([BarChart, LineChart, GridComponent, TooltipComponent, LegendComponent, SVGRenderer])
window.echarts = echarts
```

Na iingize ndani ya `assets/js/app.js`:

```js
import "./moja_ui"
import "./echarts"
```

Kwa pie, ongeza `PieChart` kwenye orodha zote mbili, kwa rada `RadarChart` na `RadarComponent`. Maktaba ikikosekana, ukurasa bado unafanya kazi: mahali pa chati panaonyesha ujumbe mfupi, na konsoli ya kivinjari inasema cha kuongeza.

### Kwenye kurasa zenye chati tu

ECharts ni sehemu kubwa ya JavaScript ya programu. Ili ipakuliwe tu penye chati, ifanye faili yake yenyewe.

1. Ndani ya `config/config.exs`, ipe esbuild faili zote mbili: `js/app.js js/echarts.js --bundle …`.
2. Ndani ya `app.js`, andika `import "./load_echarts"` mahali pa `import "./echarts"`, na utengeneze faili hiyo:

```js
// assets/js/load_echarts.js
const src = document.currentScript?.dataset.echarts || "/assets/js/echarts.js"
let loading

window.loadEcharts = () =>
  (loading ??= new Promise((resolve, reject) => {
    const script = document.createElement("script")
    script.src = src
    script.onload = resolve
    script.onerror = () => {
      loading = null
      script.remove()
      reject(new Error(`${src} did not load`))
    }
    document.head.append(script)
  }))
```

3. Ndani ya `root.html.heex`, sema faili iko wapi, kwenye tagi ya script ya `app.js`:

```heex
<script
  defer
  phx-track-static
  type="text/javascript"
  src={~p"/assets/js/app.js"}
  data-echarts={~p"/assets/js/echarts.js"}
>
</script>
```

Chati ya kwanza inaita `window.loadEcharts` na kuchorwa faili ikishafika. Kisanduku cha chati kina urefu wake tangu mwanzo, kwa hiyo hakuna kinachosogea kwenye ukurasa. Chini ya sera ya usalama wa maudhui, `script-src 'self'` inatosha. Programu inayoweka `window.echarts` yenyewe haihitaji haya.

## Eleza chati

`options` ni chaguo za ECharts zikiwa map ya Elixir. Mfano wowote wa maelezo yake unaweza kuandikwa hivi, ilimradi hauna function ndani yake.

```heex
<.chart
  id="temperature"
  label="Temperature, last 12 readings"
  class="h-72"
  headers={["Reading", "Degrees"]}
  rows={Enum.map(@readings, &[&1.at, &1.value])}
  options={temperature(@readings)}
/>
```

```elixir
defp temperature(readings) do
  %{
    tooltip: %{trigger: "axis"},
    xAxis: %{type: "category", data: Enum.map(readings, & &1.at)},
    yAxis: %{type: "value"},
    series: [
      %{
        name: "Degrees",
        type: "line",
        smooth: true,
        data: Enum.map(readings, & &1.value),
        lineStyle: %{color: "var(--chart-3)"},
        itemStyle: %{color: "var(--chart-3)"}
      }
    ]
  }
end
```

- **Urefu.** Uweke kwa `class`. Upana unafuata ukurasa.
- **Rangi.** Ziache na mfululizo utachukua `--chart-1` hadi `--chart-5`. Au andika kigeu cha mandhari kama hapo juu. Zinabadilika na hali ya giza.
- **Namba.** `axisLabel: %{formatterKind: "compact"}` inaandika 12K kwa 12000, na `"percent"` inaandika asilimia. Ndani ya tooltip ni `valueKind`.
- **Thamani zinazokosekana.** `nil` inaacha pengo kwenye mstari.

## Data inayobadilika

Badilisha assign, na chati inahamia kwenye thamani mpya. Hakuna hook ya kuandika.

```elixir
def mount(_params, _session, socket) do
  if connected?(socket), do: :timer.send_interval(2_000, :reading)
  {:ok, assign(socket, readings: for(n <- 1..12, do: %{at: n, value: 20 + rem(n * 7, 11)}))}
end

def handle_info(:reading, socket) do
  next = %{at: List.last(socket.assigns.readings).at + 1, value: Enum.random(15..35)}
  {:noreply, update(socket, :readings, &Enum.take(&1 ++ [next], -12))}
end
```

Katika programu halisi ujumbe unatoka `Phoenix.PubSub` jambo linapotokea. Chaguo zote zinakwenda kwenye kivinjari kila badiliko, kwa hiyo weka nukta zinazotosha upana: mia chache, si elfu kumi. Zijumlishe kwa saa au siku ndani ya hifadhidata.

```elixir
defmodule MyAppWeb.ChartLive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Chart
  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, values: [8, 14, 11, 19, 16])}

  @impl true
  def update(assigns, socket), do: {:ok, assign(socket, assigns)}

  @impl true
  def handle_event("more", _params, socket) do
    values =
      Enum.take(socket.assigns.values ++ [rem(length(socket.assigns.values) * 7, 13) + 10], -8)

    {:noreply, assign(socket, :values, values)}
  end

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :days, Enum.to_list(1..length(assigns.values)))

    ~H"""
    <div id={@id} class="flex w-full max-w-2xl flex-col gap-4 p-6">
      <.button
        id={"#{@id}-more"}
        variant="outline"
        size="sm"
        phx-click="more"
        phx-target={@myself}
        class="self-start"
      >
        Add a reading
      </.button>
      <.chart
        id={"#{@id}-chart"}
        label="Readings"
        headers={["Reading", "Value"]}
        rows={Enum.zip_with(@days, @values, fn d, v -> [d, v] end)}
        options={
          %{
            tooltip: %{trigger: "axis"},
            xAxis: %{type: "category", boundaryGap: false, data: @days},
            yAxis: %{type: "value"},
            series: [
              %{
                name: "Value",
                type: "line",
                data: @values,
                smooth: true,
                areaStyle: %{opacity: 0.12}
              }
            ]
          }
        }
      />
    </div>
    """
  end
end
```

## Kwa wasioweza kuiona

Chati ni picha. `label` inasema inaonyesha nini na inahitajika. Toa `headers` na `rows` pia: zinakuwa jedwali linalosomwa na wasomaji wa skrini tu, lenye namba zenyewe. `time_chart` inatengeneza jedwali hilo yenyewe.

Usiache rangi peke yake ibebe maana. Taja mfululizo kwenye maelezo ya chati, na katika `time_chart` upe mmoja wao `hatch: true` ili uwe na mistari.

## Zaidi

Kurasa za [Chati](/mojaui/sw/charts/area/) zinaonyesha moja ya kila aina na msimbo wake.
