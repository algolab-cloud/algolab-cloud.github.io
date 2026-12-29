# Chati mseto

## Paa pamoja na wastani wake

```elixir
defmodule MyAppWeb.ChartComposedAverage do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    months = [
      "Jan",
      "Feb",
      "Mar",
      "Apr",
      "May",
      "Jun",
      "Jul",
      "Aug"
    ]

    answered = [420, 510, 468, 590, 640, 702, 655, 760]
    average = [nil, nil, 466, 523, 566, 644, 666, 706]

    assigns =
      assign(assigns,
        headers: [
          "Month",
          "Answered",
          "Average"
        ],
        rows: Enum.zip_with([months, answered, average], & &1),
        options: %{
          tooltip: %{trigger: "axis", axisPointer: %{type: "shadow"}},
          grid: %{left: 16, right: 16, top: 12, bottom: 32},
          legend: %{bottom: 0},
          xAxis: %{type: "category", data: months, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Answered",
              type: "bar",
              data: answered,
              fill: "gradient",
              barCategoryGap: "30%",
              itemStyle: %{borderRadius: [6, 6, 0, 0]}
            },
            %{
              name: "Average",
              type: "line",
              data: average,
              smooth: true,
              dots: "ring",
              lineStyle: %{width: 2.5}
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-56"
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          The average evens out good and bad months: the calls grow steadily.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

## Paa zilizorundikwa zenye lengo

```elixir
defmodule MyAppWeb.ChartComposedGoal do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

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

    staff = [290, 345, 258, 350, 335, 354]
    assistant = [130, 165, 210, 240, 305, 348]
    goal = [450, 475, 500, 525, 550, 575]

    assigns =
      assign(assigns,
        headers: [
          "Month",
          "Staff",
          "Assistant",
          "Goal"
        ],
        rows: Enum.zip_with([months, staff, assistant, goal], & &1),
        options: %{
          tooltip: %{trigger: "axis", axisPointer: %{type: "shadow"}},
          grid: %{left: 16, right: 16, top: 12, bottom: 32},
          legend: %{bottom: 0},
          xAxis: %{type: "category", data: months, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "Staff",
              type: "bar",
              data: staff,
              stack: "calls",
              barCategoryGap: "30%",
              itemStyle: %{borderColor: "var(--card)", borderWidth: 1, borderRadius: 4}
            },
            %{
              name: "Assistant",
              type: "bar",
              data: assistant,
              stack: "calls",
              fill: "hatched",
              itemStyle: %{borderRadius: 4}
            },
            %{
              name: "Goal",
              type: "line",
              data: goal,
              color: "var(--foreground)",
              step: "middle",
              symbol: "none",
              stroke: "dashed",
              lineStyle: %{width: 1.5}
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-64"
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Over the goal since April, with the help of the assistant.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

## Eneo lenye mstari wa mwaka jana

```elixir
defmodule MyAppWeb.ChartComposedLastYear do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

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

    this_year = [420, 510, 468, 590, 640, 702]
    last_year = [440, 525, 481, 498, 520, 552]

    assigns =
      assign(assigns,
        headers: [
          "Month",
          "This year",
          "Last year"
        ],
        rows: Enum.zip_with([months, this_year, last_year], & &1),
        options: %{
          tooltip: %{trigger: "axis"},
          grid: %{left: 16, right: 16, top: 12, bottom: 32},
          legend: %{bottom: 0},
          xAxis: %{type: "category", data: months, boundaryGap: false, axisLine: %{show: false}},
          yAxis: %{type: "value", splitNumber: 3, axisLabel: %{show: false}},
          series: [
            %{
              name: "This year",
              type: "line",
              data: this_year,
              fill: "gradient",
              smooth: true,
              symbol: "none",
              lineStyle: %{width: 2},
              areaStyle: %{}
            },
            %{
              name: "Last year",
              type: "line",
              data: last_year,
              stroke: "dashed",
              smooth: true,
              symbol: "none",
              lineStyle: %{width: 2}
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <.chart
            id={"#{@id}-chart"}
            class="h-56"
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Above last year since April.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```
