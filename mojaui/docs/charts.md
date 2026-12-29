# Charts

There are two ways. Small charts are drawn by the server in plain HTML. Larger ones, with a tooltip that follows the pointer, are drawn in the browser by Apache ECharts.

| You want | Use | JavaScript |
|---|---|---|
| Columns over hours or days | [time_chart](/mojaui/components/time_chart/) | None |
| Names with a bar each | [bar_list](/mojaui/components/bar_list/) | None |
| Steps that lose people on the way | [funnel_chart](/mojaui/components/funnel_chart/) | None |
| A figure with a small line beside it | [stat](/mojaui/components/stat/) | None |
| Lines, areas, pies, radar, a tooltip | [chart](/mojaui/components/chart/) | ECharts, from npm |

## A first chart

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

Each entry of `data` is one column, with a value for each series. That is all: it works before any script has loaded.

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

## Bring in ECharts

The `chart` component draws with ECharts, which you add yourself. An app without such charts then carries none of it.

```sh
mix moja_ui.add chart
npm install echarts --prefix assets
```

Make a file `assets/js/echarts.js` with the parts you use:

```js
import * as echarts from "echarts/core"
import {BarChart, LineChart} from "echarts/charts"
import {GridComponent, TooltipComponent, LegendComponent} from "echarts/components"
import {SVGRenderer} from "echarts/renderers"

echarts.use([BarChart, LineChart, GridComponent, TooltipComponent, LegendComponent, SVGRenderer])
window.echarts = echarts
```

And import it in `assets/js/app.js`:

```js
import "./moja_ui"
import "./echarts"
```

For a pie, add `PieChart` to both lists, for a radar `RadarChart` and `RadarComponent`. If the library is missing, the page still works: the chart's place shows a short message, and the browser's console says what to add.

### Only on the pages that show a chart

ECharts is a large part of an app's JavaScript. To download it only where a chart is, make it a file of its own.

1. In `config/config.exs`, give esbuild both files: `js/app.js js/echarts.js --bundle …`.
2. In `app.js`, write `import "./load_echarts"` in place of `import "./echarts"`, and make that file:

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

3. In `root.html.heex`, say where the file is, on the script tag of `app.js`:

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

The first chart calls `window.loadEcharts` and draws when the file is there. The chart's box has its height from the start, so nothing on the page moves. Under a content security policy, `script-src 'self'` is enough. An app that sets `window.echarts` itself needs none of this.

## Describe the chart

`options` is an ECharts option as an Elixir map. Any example from its documentation can be written this way, as long as it has no functions in it.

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

- **Height.** Give it with `class`. The width follows the page.
- **Colours.** Leave them out and the series take `--chart-1` to `--chart-5`. Or write a variable of the theme as above. They change with dark mode.
- **Numbers.** `axisLabel: %{formatterKind: "compact"}` writes 12K for 12000, and `"percent"` writes a percentage. In a tooltip it is `valueKind`.
- **Missing values.** `nil` leaves a gap in a line.

## Choose a look

The look of a chart is a set of names, so there is no option map to learn and a user's choice can be stored. A name on the chart holds for every series; the same name inside one series holds for that one.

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

| You want | Write |
|---|---|
| Bars, areas or slices that are not one flat colour | `fill`: `gradient`, `fade`, `duotone`, `outline`, `blocks` |
| Series that stay apart without colour, on paper too | `fill`: `dots`, `lines`, `hatched`, `checks` |
| Another line | `stroke`: `dashed`, `flowing`; `dots`: `dot`, `ring`, `square`, `diamond`, `halo`; `glow` |
| To say that the last values can still change | `pending: 1` in the series |
| The chart to come into view with a movement | `reveal`: `start`, `end`, `center`, `edges`, `up`, `sweep` |
| The reader to see one series, or the time until now | `highlight`, `trace` |
| The reader to zoom in | `brush` |
| Two charts to show the same day together | the same `group` on both |
| A waiting picture until the numbers are there | `loading={@loading}` |

`reveal` uncovers the finished drawing, so no moment of it shows a wrong value. It runs once, when the chart is first seen, and not at all for a reader who asked for less movement.

`brush` needs one more part of ECharts: add `DataZoomComponent` to both lists in `echarts.js`. For a heatmap add `HeatmapChart`, `VisualMapComponent` and, by day, `CalendarComponent`; for a flow, `SankeyChart`.

A line can also run through several colours: `lineStyle: %{color: %{type: "linear", x: 0, y: 0, x2: 1, y2: 0, colorStops: [%{offset: 0, color: "var(--chart-1)"}, %{offset: 1, color: "var(--chart-3)"}]}}`.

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

### When a mark is pressed

```heex
<.chart … on_select="month" />
```

```elixir
def handle_event("month", %{"index" => index}, socket) do
  {:noreply, assign(socket, month: index)}
end
```

The event brings `series`, `name`, `value` and `index`. In a LiveComponent add `target={@myself}`. A chart has no keys, so offer the same choice in a table or a select.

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

## Live data

Change the assign, and the chart moves to the new values. There is no hook to write.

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

In a real app the message comes from `Phoenix.PubSub` when something happens. The whole option goes to the browser on each change, so keep the points to what fits the width: a few hundred, not ten thousand. Add them up by hour or day in the database.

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

## For people who cannot see it

A chart is a picture. `label` says what it shows and is required. Give `headers` and `rows` as well: they become a table that only screen readers read, with the numbers themselves. `time_chart` makes that table by itself.

Do not let colour alone carry the meaning. Name the series in a legend, and in `time_chart` give one of them `hatch: true` for stripes.

## More

The [Charts](/mojaui/charts/area/) pages show one of each kind with its code.
