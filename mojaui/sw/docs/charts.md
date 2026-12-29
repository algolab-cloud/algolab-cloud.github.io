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

## Chagua mwonekano

Mwonekano wa chati ni seti ya majina, kwa hiyo hakuna map ya chaguo ya kujifunza, na chaguo la mtumiaji linaweza kuhifadhiwa. Jina kwenye chati linahusu mfululizo wote; jina hilo hilo ndani ya mfululizo mmoja linauhusu huo tu.

```heex
<.chart
  id="calls"
  label="Calls by month"
  class="h-72"
  fill="gradient"
  reveal="start"
  legend="bottom"
  tooltip="glass"
  highlight
  options={
    %{
      tooltip: %{trigger: "axis"},
      xAxis: %{type: "category", data: @months},
      yAxis: %{type: "value"},
      series: [
        %{name: "Answered", type: "bar", data: @answered, pending: 1},
        %{name: "Missed", type: "bar", data: @missed, fill: "hatched"}
      ]
    }
  }
/>
```

| Unataka | Andika |
|---|---|
| Pau, maeneo au vipande visivyo vya rangi moja tu | `fill`: `gradient`, `fade`, `duotone`, `outline`, `blocks` |
| Mfululizo unaotofautika bila rangi, hata kwenye karatasi | `fill`: `dots`, `lines`, `hatched`, `checks` |
| Mstari mwingine | `stroke`: `dashed`, `flowing`; `dots`: `dot`, `ring`, `square`, `diamond`, `halo`; `glow` |
| Kusema kwamba thamani za mwisho zinaweza kubadilika | `pending: 1` ndani ya mfululizo |
| Chati ionekane kwa mwendo | `reveal`: `start`, `end`, `center`, `edges`, `up`, `sweep` |
| Msomaji aone mfululizo mmoja, au muda hadi sasa | `highlight`, `trace` |
| Msomaji akuze sehemu | `brush` |
| Chati mbili zionyeshe siku ile ile pamoja | `group` ile ile kwa zote mbili |
| Picha ya kusubiri hadi nambari zifike | `loading={@loading}` |

`reveal` hufunua mchoro uliokamilika, kwa hiyo hakuna wakati unaoonyesha thamani isiyo sahihi. Hufanyika mara moja, chati inapoonekana kwa mara ya kwanza, na haifanyiki kabisa kwa msomaji aliyeomba mwendo mdogo.

`brush` inahitaji sehemu moja zaidi ya ECharts: ongeza `DataZoomComponent` kwenye orodha zote mbili za `echarts.js`. Kwa heatmap ongeza `HeatmapChart`, `VisualMapComponent` na, kwa siku, `CalendarComponent`; kwa mtiririko, `SankeyChart`.

Mstari unaweza pia kupita rangi kadhaa: `lineStyle: %{color: %{type: "linear", x: 0, y: 0, x2: 1, y2: 0, colorStops: [%{offset: 0, color: "var(--chart-1)"}, %{offset: 1, color: "var(--chart-3)"}]}}`.

```elixir
defmodule MyAppWeb.ChartPlayground do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart
  import MyAppWeb.Components.UI.CodeBlock
  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.NativeSelect
  import MyAppWeb.Components.UI.Segmented
  import MyAppWeb.Components.UI.Switch

  @kinds ~w(area bar line pie radar)
  # What each choice may be. The first is what the chart does without it.
  @choices [
    fill: ~w(solid gradient fade duotone outline dots lines hatched checks blocks),
    stroke: ~w(solid dashed flowing),
    dots: ~w(none dot ring square diamond halo),
    legend: ~w(bottom top start end none),
    legend_shape: ~w(dot square bar ring),
    tooltip: ~w(card glass inverse none),
    background: ~w(none dots grid lines checks),
    reveal: ~w(none start end center edges up sweep)
  ]
  @start %{
    "fill" => "gradient",
    "stroke" => "solid",
    "dots" => "none",
    "legend" => "bottom",
    "legend_shape" => "dot",
    "tooltip" => "glass",
    "background" => "dots",
    "reveal" => "start",
    "glow" => "false",
    "highlight" => "false"
  }

  @impl true
  def mount(socket), do: {:ok, assign(socket, kind: "area", look: @start, run: 0)}

  @impl true
  def handle_event("kind", %{"value" => kind}, socket) when kind in @kinds,
    do: {:noreply, assign(socket, kind: kind)}

  def handle_event("look", params, socket) do
    before = socket.assigns.look
    look = Map.merge(before, Map.filter(params, &allowed?/1))
    # The entrance is played once for each chart, so another one needs a new chart.
    run = if look["reveal"] == before["reveal"], do: 0, else: 1
    {:noreply, assign(socket, look: look, run: socket.assigns.run + run)}
  end

  def handle_event("again", _params, socket),
    do: {:noreply, assign(socket, run: socket.assigns.run + 1)}

  defp allowed?({name, value}) when name in ~w(glow highlight), do: value in ~w(true false)

  defp allowed?({name, value}),
    do: Enum.any?(@choices, &(to_string(elem(&1, 0)) == name and value in elem(&1, 1)))

  # Which choices do something for which kind of chart.
  defp off?(kind, :fill), do: kind == "line"
  defp off?(kind, :stroke), do: kind in ~w(bar pie)
  defp off?(kind, :dots), do: kind in ~w(bar pie)
  defp off?(_kind, _name), do: false

  @impl true
  def render(assigns) do
    %{kind: kind, look: look} = assigns

    months = [
      "Jan",
      "Feb",
      "Mar",
      "Apr",
      "May",
      "Jun"
    ]

    series = [
      {"Staff", [290, 345, 258, 350, 335, 354]},
      {"Assistant", [130, 165, 210, 240, 305, 348]},
      {"Partners", [84, 72, 96, 118, 104, 131]}
    ]

    assigns =
      assign(assigns,
        kinds:
          for {value, label} <- [
                {"area", "Area"},
                {"bar", "Bar"},
                {"line", "Line"},
                {"pie", "Pie"},
                {"radar", "Radar"}
              ] do
            %{value: value, label: label}
          end,
        selects:
          for {name, values} <- @choices do
            {name, name_of(name), Enum.map(values, &{word(name, &1), &1}), off?(kind, name)}
          end,
        headers: ["Month" | Enum.map(series, &elem(&1, 0))],
        rows: Enum.zip_with([months | Enum.map(series, &elem(&1, 1))], & &1),
        options: options(kind, look["legend"], months, series),
        code: code(kind, look)
      )

    ~H"""
    <div id={@id} class="w-full p-6">
      <.card class="gap-0 overflow-hidden py-0">
        <div class="flex flex-wrap items-center justify-between gap-4 border-b px-6 py-4">
          <.card_header class="flex-1 basis-64 px-0">
            <.card_title>{title()}</.card_title>
            <.card_description>{description()}</.card_description>
          </.card_header>
          <.segmented_tabs
            id={"#{@id}-kind"}
            label="Kind of chart"
            items={@kinds}
            value={@kind}
            on_change="kind"
            target={@myself}
          />
        </div>
        <div class="grid md:grid-cols-[minmax(0,1fr)_20rem] lg:grid-cols-[minmax(0,1fr)_22rem]">
          <div class="flex min-w-0 flex-col justify-between gap-6 p-6">
            <.chart
              id={"#{@id}-chart-#{@run}"}
              class="h-80 md:h-100"
              label="Answered calls, January to June"
              headers={@headers}
              rows={@rows}
              options={@options}
              fill={@look["fill"]}
              stroke={@look["stroke"]}
              dots={@look["dots"]}
              glow={@look["glow"] == "true"}
              highlight={@look["highlight"] == "true"}
              legend={@look["legend"]}
              legend_shape={@look["legend_shape"]}
              tooltip={@look["tooltip"]}
              background={@look["background"]}
              reveal={@look["reveal"]}
            />
            <.code_block
              id={"#{@id}-code"}
              code={@code}
              wrap
              size="sm"
              copy_label="Copy the line"
            />
          </div>
          <form
            id={"#{@id}-look"}
            phx-change="look"
            phx-submit="look"
            phx-target={@myself}
            class="grid content-start gap-3 border-t p-6 md:border-s md:border-t-0"
          >
            <div
              :for={{name, label, options, off} <- @selects}
              class="grid grid-cols-[6.5rem_minmax(0,1fr)] items-center gap-3"
            >
              <.label for={"#{@id}-#{name}"} class="text-xs">{label}</.label>
              <.native_select
                id={"#{@id}-#{name}"}
                name={name}
                size="sm"
                value={@look[to_string(name)]}
                options={options}
                disabled={off}
                wrapper_class="w-full"
              />
            </div>
            <div
              :for={
                {name, label} <- [
                  {"glow", "Glow"},
                  {"highlight", "Dim the others"}
                ]
              }
              class="grid h-8 grid-cols-[6.5rem_minmax(0,1fr)] items-center gap-3"
            >
              <.label for={"#{@id}-#{name}"} class="text-xs">{label}</.label>
              <.switch id={"#{@id}-#{name}"} name={name} size="sm" checked={@look[name] == "true"} />
            </div>
            <.button
              id={"#{@id}-again"}
              variant="outline"
              size="sm"
              class="mt-1"
              disabled={@look["reveal"] == "none"}
              phx-click="again"
              phx-target={@myself}
            >
              Play again
            </.button>
          </form>
        </div>
      </.card>
    </div>
    """
  end

  defp name_of(:fill), do: "Fill"
  defp name_of(:stroke), do: "Stroke"
  defp name_of(:dots), do: "Dots"
  defp name_of(:legend), do: "Legend"
  defp name_of(:legend_shape), do: "Legend marks"
  defp name_of(:tooltip), do: "Tooltip"
  defp name_of(:background), do: "Background"
  defp name_of(:reveal), do: "Entrance"

  # From which side it comes, not where it stands.
  defp word(:reveal, "start"), do: "From the start side"
  defp word(:reveal, "end"), do: "From the end side"
  defp word(_name, value), do: word(value)

  defp word("solid"), do: "Solid"
  defp word("gradient"), do: "Gradient"
  defp word("fade"), do: "Fade"
  defp word("duotone"), do: "Two tones"
  defp word("outline"), do: "Outline"
  defp word("dots"), do: "Dots"
  defp word("lines"), do: "Lines"
  defp word("hatched"), do: "Stripes"
  defp word("checks"), do: "Checks"
  defp word("blocks"), do: "Blocks"
  defp word("dashed"), do: "Dashed"
  defp word("flowing"), do: "Flowing"
  defp word("none"), do: "None"
  defp word("dot"), do: "Dot"
  defp word("ring"), do: "Ring"
  defp word("square"), do: "Square"
  defp word("halo"), do: "Halo"
  defp word("diamond"), do: "Diamond"
  defp word("bar"), do: "Bar"
  defp word("grid"), do: "Grid"
  defp word("bottom"), do: "Below"
  defp word("top"), do: "Above"
  defp word("start"), do: "At the start"
  defp word("end"), do: "At the end"
  defp word("center"), do: "From the middle"
  defp word("edges"), do: "From both edges"
  defp word("up"), do: "From below"
  defp word("sweep"), do: "Like a clock hand"
  defp word("card"), do: "Card"
  defp word("glass"), do: "Frosted glass"
  defp word("inverse"), do: "Opposite tone"

  defp options("pie", legend, _months, series) do
    %{
      tooltip: %{trigger: "item"},
      series: [
        %{
          name: "Answered",
          type: "pie",
          radius: ["42%", "72%"],
          center: center(legend),
          padAngle: 3,
          itemStyle: %{borderRadius: 8},
          label: %{show: false},
          data: for({name, calls} <- series, do: %{name: name, value: Enum.sum(calls)})
        }
      ]
    }
  end

  defp options("radar", legend, months, series) do
    %{
      tooltip: %{trigger: "item"},
      radar: %{
        indicator: Enum.map(months, &%{name: &1, max: 360}),
        radius: "60%",
        center: center(legend)
      },
      series: [
        %{
          type: "radar",
          data: for({name, calls} <- series, do: %{name: name, value: calls})
        }
      ]
    }
  end

  defp options(kind, _legend, months, series) do
    %{
      tooltip: %{
        trigger: "axis",
        axisPointer: %{type: if(kind == "bar", do: "shadow", else: "line")}
      },
      xAxis: %{
        type: "category",
        data: months,
        boundaryGap: kind == "bar",
        axisLine: %{show: false}
      },
      yAxis: %{type: "value", splitNumber: 3},
      series: for({name, calls} <- series, do: series(kind, name, calls))
    }
  end

  defp series("bar", name, calls) do
    %{
      name: name,
      type: "bar",
      data: calls,
      barGap: "12%",
      itemStyle: %{borderRadius: [4, 4, 0, 0]}
    }
  end

  defp series(kind, name, calls) do
    line = %{name: name, type: "line", data: calls, smooth: true, lineStyle: %{width: 2}}
    if kind == "area", do: Map.put(line, :areaStyle, %{}), else: line
  end

  # A round chart makes room for its legend by moving its middle.
  defp center("bottom"), do: ["50%", "46%"]
  defp center("top"), do: ["50%", "54%"]
  defp center("start"), do: ["60%", "50%"]
  defp center("end"), do: ["40%", "50%"]
  defp center("none"), do: ["50%", "50%"]

  # Only what differs from the chart's own defaults has to be written.
  defp code(kind, look) do
    names =
      for {name, _} <- @choices,
          value = look[to_string(name)],
          value != default(name),
          not off?(kind, name),
          do: ~s(#{name}="#{value}")

    flags = for name <- ~w(glow highlight), look[name] == "true", do: name

    Enum.join([~s(<.chart id="calls" label="Calls" options={@options}) | names ++ flags], " ") <>
      " />"
  end

  defp default(:legend), do: "auto"
  defp default(:legend_shape), do: "dot"
  defp default(:tooltip), do: "card"
  defp default(:fill), do: "solid"
  defp default(:stroke), do: "solid"
  defp default(_name), do: "none"
end
```

### Alama inapobonyezwa

```heex
<.chart … on_select="month" />
```

```elixir
def handle_event("month", %{"index" => index}, socket) do
  {:noreply, assign(socket, month: index)}
end
```

Tukio huleta `series`, `name`, `value` na `index`. Ndani ya LiveComponent ongeza `target={@myself}`. Chati haina vitufe vya kibodi, kwa hiyo toa chaguo hilo hilo kwenye jedwali au orodha ya kuchagua.

```elixir
defmodule MyAppWeb.ChartSelect do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart
  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.NativeSelect

  # Orders by month, and in each month by shop.
  @orders [
    [42, 31, 58, 19],
    [51, 28, 62, 24],
    [47, 35, 66, 22],
    [63, 33, 71, 30],
    [70, 41, 69, 36],
    [78, 38, 84, 45]
  ]

  @impl true
  def mount(socket), do: {:ok, assign(socket, month: 5)}

  # From the chart, with the number of the bar.
  @impl true
  def handle_event("bar", %{"index" => index}, socket) when index in 0..5,
    do: {:noreply, assign(socket, month: index)}

  # From the list, for the keyboard: a chart has no keys.
  def handle_event("month", %{"month" => month}, socket) when month in ~w(0 1 2 3 4 5),
    do: {:noreply, assign(socket, month: String.to_integer(month))}

  @impl true
  def render(assigns) do
    months = [
      "Jan",
      "Feb",
      "Mar",
      "Apr",
      "May",
      "Jun"
    ]

    shops = [
      "North",
      "South",
      "East",
      "West"
    ]

    totals = Enum.map(@orders, &Enum.sum/1)
    chosen = Enum.at(@orders, assigns.month)

    assigns =
      assign(assigns,
        months: Enum.with_index(months),
        name: Enum.at(months, assigns.month),
        total: Enum.at(totals, assigns.month),
        shops: Enum.zip(shops, chosen),
        headers: ["Month", "Orders"],
        rows: Enum.zip_with([months, totals], & &1),
        options: %{
          tooltip: %{trigger: "axis", axisPointer: %{type: "shadow"}},
          grid: %{left: 16, right: 16, top: 12, bottom: 6},
          xAxis: %{type: "category", data: months, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Orders",
              type: "bar",
              cursor: "pointer",
              barCategoryGap: "28%",
              itemStyle: %{borderRadius: [6, 6, 0, 0]},
              data:
                Enum.with_index(totals, fn total, index ->
                  %{value: total, fill: if(index == assigns.month, do: "solid", else: "outline")}
                end)
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content class="grid gap-8 md:grid-cols-[minmax(0,1fr)_16rem]">
          <.chart
            id={"#{@id}-chart"}
            class="h-64"
            label="Orders by month"
            headers={@headers}
            rows={@rows}
            options={@options}
            on_select="bar"
            target={@myself}
          />
          <div class="flex flex-col gap-4">
            <form id={"#{@id}-form"} phx-change="month" phx-target={@myself} class="grid gap-1.5">
              <.label for={"#{@id}-month"} class="text-xs">Month</.label>
              <.native_select
                id={"#{@id}-month"}
                name="month"
                size="sm"
                value={@month}
                options={@months}
                wrapper_class="w-full"
              />
            </form>
            <div id={"#{@id}-list"} aria-live="polite">
              <p class="text-2xl font-semibold tabular-nums">{@total}</p>
              <p class="text-sm text-muted-foreground">
                {gettext("orders in %{month}", month: @name)}
              </p>
              <dl class="mt-3 divide-y text-sm">
                <div :for={{shop, orders} <- @shops} class="flex justify-between py-2">
                  <dt>{shop}</dt>
                  <dd class="tabular-nums">{orders}</dd>
                </div>
              </dl>
            </div>
          </div>
        </.card_content>
      </.card>
    </div>
    """
  end
end
```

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
