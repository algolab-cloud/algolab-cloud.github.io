# Chati za mzunguko

## Paa za mviringo

```elixir
defmodule MyAppWeb.ChartRadialBar do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    names = [
      "Phone",
      "Chat",
      "Web chat",
      "SMS",
      "Other"
    ]

    values = [312, 268, 174, 96, 50]

    assigns =
      assign(assigns,
        headers: ["Channel", "Calls"],
        rows: Enum.zip_with([names, values], & &1),
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{bottom: 0, itemGap: 8},
          angleAxis: %{
            type: "value",
            max: 360,
            axisLabel: %{show: false},
            splitLine: %{show: false},
            axisLine: %{show: false}
          },
          radiusAxis: %{
            type: "category",
            data: names,
            inverse: true,
            axisLabel: %{show: false},
            axisLine: %{show: false},
            splitLine: %{show: false}
          },
          polar: %{radius: ["22%", "78%"], center: ["50%", "43%"]},
          # One series for each ring, so the legend names the colours.
          series:
            names
            |> Enum.zip(values)
            |> Enum.with_index(fn {name, value}, i ->
              %{
                name: name,
                type: "bar",
                stack: "ring",
                coordinateSystem: "polar",
                roundCap: true,
                barWidth: 14,
                data: List.replace_at(List.duplicate(nil, length(names)), i, value),
                showBackground: i == 0,
                backgroundStyle: %{color: "var(--muted)"}
              }
            end)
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
            label="900 calls in June, by channel"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          The phone brings 35% of the calls.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

## Kipimo cha mviringo

```elixir
defmodule MyAppWeb.ChartRadialDial do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns,
        headers: ["Measure", "Value"],
        rows: [["Happy customers", "72%"]],
        options: %{
          series: [
            %{
              type: "gauge",
              radius: "85%",
              startAngle: 220,
              endAngle: -40,
              pointer: %{show: false},
              progress: %{
                show: true,
                overlap: false,
                roundCap: true,
                width: 16,
                itemStyle: %{color: "var(--chart-1)"}
              },
              axisLine: %{roundCap: true, lineStyle: %{width: 16, color: [[1, "var(--muted)"]]}},
              axisTick: %{show: false},
              splitLine: %{show: false},
              axisLabel: %{show: false},
              detail: %{
                formatter: "{value}%",
                fontSize: 32,
                fontWeight: 600,
                color: "var(--foreground)",
                offsetCenter: [0, 0]
              },
              title: %{offsetCenter: [0, "24%"], color: "var(--muted-foreground)", fontSize: 13},
              data: [%{value: 72, name: "happy"}]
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
            label="Happy customers, 72 percent"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">Up from 68% in May.</.card_footer>
      </.card>
    </div>
    """
  end
end
```

## Maendeleo ya mviringo

```elixir
defmodule MyAppWeb.ChartRadialGauge do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns,
        headers: ["Measure", "Value"],
        rows: [["Answer rate", "93%"]],
        options: %{
          series: [
            %{
              type: "gauge",
              radius: "85%",
              startAngle: 90,
              endAngle: -270,
              pointer: %{show: false},
              progress: %{
                show: true,
                overlap: false,
                roundCap: true,
                width: 16,
                itemStyle: %{color: "var(--chart-1)"}
              },
              axisLine: %{roundCap: true, lineStyle: %{width: 16, color: [[1, "var(--muted)"]]}},
              axisTick: %{show: false},
              splitLine: %{show: false},
              axisLabel: %{show: false},
              detail: %{
                formatter: "{value}%",
                fontSize: 32,
                fontWeight: 600,
                color: "var(--foreground)",
                offsetCenter: [0, 0]
              },
              data: [%{value: 93}]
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
            label="Answer rate, 93 percent"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          52 of 754 calls were missed.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

## Paa za mviringo zenye mng'ao

```elixir
defmodule MyAppWeb.ChartRadialGlow do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    names = [
      "Phone",
      "Chat",
      "Web chat"
    ]

    values = [312, 268, 174]

    assigns =
      assign(assigns,
        headers: ["Channel", "Calls"],
        rows: Enum.zip_with([names, values], & &1),
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{bottom: 0, itemGap: 8},
          angleAxis: %{
            type: "value",
            max: 360,
            axisLabel: %{show: false},
            splitLine: %{show: false},
            axisLine: %{show: false}
          },
          radiusAxis: %{
            type: "category",
            data: names,
            inverse: true,
            axisLabel: %{show: false},
            axisLine: %{show: false},
            splitLine: %{show: false}
          },
          polar: %{radius: ["22%", "78%"], center: ["50%", "43%"]},
          # One series for each ring, so the legend names the colours.
          series:
            names
            |> Enum.zip(values)
            |> Enum.with_index(fn {name, value}, i ->
              %{
                name: name,
                type: "bar",
                stack: "ring",
                coordinateSystem: "polar",
                roundCap: true,
                barWidth: 16,
                data: List.replace_at(List.duplicate(nil, length(names)), i, value),
                showBackground: i == 0,
                backgroundStyle: %{color: "var(--muted)"}
              }
            end)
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
            glow
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          The phone leads, and chat is close behind.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

## Paa za mviringo zenye mwinuko wa rangi

```elixir
defmodule MyAppWeb.ChartRadialGradient do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    names = [
      "Phone",
      "Chat",
      "Web chat",
      "SMS",
      "Other"
    ]

    values = [312, 268, 174, 96, 50]

    assigns =
      assign(assigns,
        headers: ["Channel", "Calls"],
        rows: Enum.zip_with([names, values], & &1),
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{bottom: 0, itemGap: 8},
          angleAxis: %{
            type: "value",
            max: 360,
            axisLabel: %{show: false},
            splitLine: %{show: false},
            axisLine: %{show: false}
          },
          radiusAxis: %{
            type: "category",
            data: names,
            inverse: true,
            axisLabel: %{show: false},
            axisLine: %{show: false},
            splitLine: %{show: false}
          },
          polar: %{radius: ["22%", "78%"], center: ["50%", "43%"]},
          # One series for each ring, so the legend names the colours.
          series:
            names
            |> Enum.zip(values)
            |> Enum.with_index(fn {name, value}, i ->
              %{
                name: name,
                type: "bar",
                stack: "ring",
                coordinateSystem: "polar",
                roundCap: true,
                barWidth: 14,
                data: List.replace_at(List.duplicate(nil, length(names)), i, value),
                showBackground: i == 0,
                backgroundStyle: %{color: "var(--muted)"}
              }
            end)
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
            fill="gradient"
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          The phone brings 35% of the calls.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

## Paa za mviringo kwenye gridi

```elixir
defmodule MyAppWeb.ChartRadialGrid do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    names = [
      "Phone",
      "Chat",
      "Web chat",
      "SMS",
      "Other"
    ]

    values = [312, 268, 174, 96, 50]

    assigns =
      assign(assigns,
        headers: ["Channel", "Calls"],
        rows: Enum.zip_with([names, values], & &1),
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{bottom: 0, itemGap: 8},
          angleAxis: %{
            type: "value",
            max: 360,
            axisLabel: %{show: false},
            splitLine: %{show: true},
            axisLine: %{show: false}
          },
          radiusAxis: %{
            type: "category",
            data: names,
            inverse: true,
            axisLabel: %{show: false},
            axisLine: %{show: false},
            splitLine: %{show: true}
          },
          polar: %{radius: ["22%", "78%"], center: ["50%", "43%"]},
          # One series for each ring, so the legend names the colours.
          series:
            names
            |> Enum.zip(values)
            |> Enum.with_index(fn {name, value}, i ->
              %{
                name: name,
                type: "bar",
                stack: "ring",
                coordinateSystem: "polar",
                roundCap: true,
                barWidth: 10,
                data: List.replace_at(List.duplicate(nil, length(names)), i, value),
                showBackground: false,
                backgroundStyle: %{color: "var(--muted)"}
              }
            end)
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
            label="900 calls in June, by channel"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          The phone brings 35% of the calls.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

## Nusu kipimo cha mviringo

```elixir
defmodule MyAppWeb.ChartRadialHalf do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    value = 87

    assigns =
      assign(assigns,
        headers: ["Measure", "Value"],
        rows: [["Sent on time", "87%"]],
        options: %{
          series: [
            %{
              type: "gauge",
              radius: "138%",
              center: ["50%", "88%"],
              startAngle: 180,
              endAngle: 0,
              pointer: %{show: false},
              progress: %{
                show: true,
                overlap: false,
                roundCap: true,
                width: 18,
                itemStyle: %{
                  color: %{
                    type: "linear",
                    x: 0,
                    y: 0,
                    x2: 1,
                    y2: 0,
                    colorStops: [
                      %{offset: 0, color: "var(--chart-3)"},
                      %{offset: 1, color: "var(--chart-1)"}
                    ]
                  }
                }
              },
              axisLine: %{roundCap: true, lineStyle: %{width: 18, color: [[1, "var(--muted)"]]}},
              axisTick: %{show: false},
              splitLine: %{show: false},
              axisLabel: %{show: false},
              detail: %{
                formatter: "{value}%",
                fontSize: 34,
                fontWeight: 600,
                color: "var(--foreground)",
                offsetCenter: [0, "-18%"]
              },
              title: %{offsetCenter: [0, "4%"], color: "var(--muted-foreground)", fontSize: 13},
              data: [%{value: value, name: "sent on time"}]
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
            class="h-52"
            reveal="start"
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Up from 81% in May.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

## Paa za mviringo zenye maandishi

```elixir
defmodule MyAppWeb.ChartRadialLabels do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    names = [
      "Phone",
      "Chat",
      "Web chat",
      "SMS",
      "Other"
    ]

    values = [312, 268, 174, 96, 50]

    assigns =
      assign(assigns,
        headers: ["Channel", "Calls"],
        rows: Enum.zip_with([names, values], & &1),
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{show: false},
          angleAxis: %{
            type: "value",
            max: 360,
            axisLabel: %{show: false},
            splitLine: %{show: false},
            axisLine: %{show: false}
          },
          radiusAxis: %{
            type: "category",
            data: names,
            inverse: true,
            axisLabel: %{show: false},
            axisLine: %{show: false},
            splitLine: %{show: false}
          },
          polar: %{radius: ["22%", "92%"]},
          # One series for each ring, so the legend names the colours.
          series:
            names
            |> Enum.zip(values)
            |> Enum.with_index(fn {name, value}, i ->
              %{
                name: name,
                type: "bar",
                stack: "ring",
                coordinateSystem: "polar",
                roundCap: false,
                barWidth: 18,
                data: List.replace_at(List.duplicate(nil, length(names)), i, value),
                showBackground: i == 0,
                backgroundStyle: %{color: "var(--muted)"},
                label: %{
                  show: true,
                  position: "start",
                  formatter: "{a}",
                  color: "var(--foreground)"
                }
              }
            end)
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
            label="900 calls in June, by channel"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          The phone brings 35% of the calls.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

## Nusu duara iliyorundikwa

```elixir
defmodule MyAppWeb.ChartRadialStacked do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    staff = 354
    assistant = 348

    assigns =
      assign(assigns,
        headers: ["Answered by", "Calls"],
        rows: [
          ["Staff", staff],
          ["Assistant", assistant]
        ],
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{bottom: 0, itemGap: 8},
          angleAxis: %{
            type: "value",
            max: staff + assistant,
            startAngle: 180,
            endAngle: 0,
            show: false
          },
          radiusAxis: %{type: "category", data: ["Jun"], show: false},
          polar: %{radius: ["85%", "125%"], center: ["50%", "72%"]},
          series: [
            %{
              name: "Staff",
              type: "bar",
              stack: "calls",
              coordinateSystem: "polar",
              data: [staff],
              itemStyle: %{borderColor: "var(--card)", borderWidth: 2, borderRadius: 6}
            },
            %{
              name: "Assistant",
              type: "bar",
              stack: "calls",
              coordinateSystem: "polar",
              data: [assistant],
              itemStyle: %{borderColor: "var(--card)", borderWidth: 2, borderRadius: 6}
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
            label="Answered calls, by staff and by the assistant"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          The assistant took half of the calls in June.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```
