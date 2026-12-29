# Ramani za joto

## Ramani ya joto ya wiki

```elixir
defmodule MyAppWeb.ChartHeatmapHours do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    days = [
      "Mon",
      "Tue",
      "Wed",
      "Thu",
      "Fri",
      "Sat",
      "Sun"
    ]

    hours = Enum.map(8..18, &String.pad_leading("#{&1}", 2, "0"))
    # Made-up numbers: busy in the morning and after four, quiet at the weekend.
    calls =
      for {_, d} <- Enum.with_index(days) do
        for h <- 8..18 do
          peak = 34 - 5 * min(abs(h - 10), abs(h - 16))
          round(max(peak + rem(d * 7 + h * 5, 9), 2) * if(d > 4, do: 0.35, else: 1))
        end
      end

    assigns =
      assign(assigns,
        headers: ["Day" | hours],
        rows: Enum.zip_with(days, calls, &[&1 | &2]),
        options: %{
          tooltip: %{trigger: "item"},
          grid: %{left: 8, right: 0, top: 8, bottom: 44},
          xAxis: %{
            type: "category",
            data: hours,
            axisLine: %{show: false},
            splitLine: %{show: false}
          },
          yAxis: %{
            type: "category",
            data: days,
            inverse: true,
            axisLine: %{show: false},
            splitLine: %{show: false}
          },
          visualMap: %{text: ["Many", "Few"]},
          series: [
            %{
              name: "Calls",
              type: "heatmap",
              data:
                for(
                  {day, row} <- Enum.zip(days, calls),
                  {hour, value} <- Enum.zip(hours, row),
                  do: [hour, day, value]
                )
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
            class="h-72"
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Busiest at ten in the morning and at four in the afternoon.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

## Ramani ya joto ya hatua

```elixir
defmodule MyAppWeb.ChartHeatmapSteps do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    days = [
      "Mon",
      "Tue",
      "Wed",
      "Thu",
      "Fri",
      "Sat",
      "Sun"
    ]

    hours = Enum.map(8..18, &String.pad_leading("#{&1}", 2, "0"))
    # Made-up numbers: busy in the morning and after four, quiet at the weekend.
    calls =
      for {_, d} <- Enum.with_index(days) do
        for h <- 8..18 do
          peak = 34 - 5 * min(abs(h - 10), abs(h - 16))
          round(max(peak + rem(d * 7 + h * 5, 9), 2) * if(d > 4, do: 0.35, else: 1))
        end
      end

    assigns =
      assign(assigns,
        headers: ["Day" | hours],
        rows: Enum.zip_with(days, calls, &[&1 | &2]),
        options: %{
          tooltip: %{trigger: "item"},
          grid: %{left: 8, right: 0, top: 8, bottom: 44},
          xAxis: %{
            type: "category",
            data: hours,
            axisLine: %{show: false},
            splitLine: %{show: false}
          },
          yAxis: %{
            type: "category",
            data: days,
            inverse: true,
            axisLine: %{show: false},
            splitLine: %{show: false}
          },
          visualMap: %{
            type: "piecewise",
            itemWidth: 12,
            itemHeight: 12,
            itemGap: 10,
            text: nil,
            showLabel: true,
            pieces: [
              %{lt: 15, label: "0–14"},
              %{gte: 15, lt: 25, label: "15–24"},
              %{gte: 25, lt: 35, label: "25–34"},
              %{gte: 35, label: "35+"}
            ]
          },
          series: [
            %{
              name: "Calls",
              type: "heatmap",
              data:
                for(
                  {day, row} <- Enum.zip(days, calls),
                  {hour, value} <- Enum.zip(hours, row),
                  do: [hour, day, value]
                ),
              color: "var(--chart-3)"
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
            class="h-72"
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Four steps are easier to name than a sliding scale.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

## Ramani ya joto yenye namba

```elixir
defmodule MyAppWeb.ChartHeatmapValues do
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

    shops = [
      "North",
      "South",
      "East",
      "West"
    ]

    orders = [
      [42, 51, 47, 63, 70, 78],
      [31, 28, 35, 33, 41, 38],
      [58, 62, 66, 71, 69, 84],
      [19, 24, 22, 30, 36, 45]
    ]

    assigns =
      assign(assigns,
        headers: ["Shop" | months],
        rows: Enum.zip_with(shops, orders, &[&1 | &2]),
        options: %{
          tooltip: %{trigger: "item"},
          grid: %{left: 8, right: 0, top: 8, bottom: 6},
          xAxis: %{
            type: "category",
            data: months,
            axisLine: %{show: false},
            splitLine: %{show: false}
          },
          yAxis: %{
            type: "category",
            data: shops,
            inverse: true,
            axisLine: %{show: false},
            splitLine: %{show: false}
          },
          visualMap: %{show: false},
          series: [
            %{
              name: "Orders",
              type: "heatmap",
              itemStyle: %{borderRadius: 6},
              label: %{show: true, fontWeight: 500},
              # White on the full colour, the text colour on the light one.
              data:
                for(
                  {shop, row} <- Enum.zip(shops, orders),
                  {month, value} <- Enum.zip(months, row),
                  do: %{
                    value: [month, shop, value],
                    label: %{color: if(value > 64, do: "white", else: "var(--foreground)")}
                  }
                )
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
            class="h-60"
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          East sells the most, and West has more than doubled.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

## Ramani ya joto ya mwaka

```elixir
defmodule MyAppWeb.ChartHeatmapYear do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    days = [
      "Mon",
      "Tue",
      "Wed",
      "Thu",
      "Fri",
      "Sat",
      "Sun"
    ]

    dates = Date.range(~D[2026-01-01], ~D[2026-12-31])
    # Made-up numbers: a quiet start, a busy end of the year, closed on Sunday.
    orders =
      for {date, i} <- Enum.with_index(dates), into: %{} do
        weekday = Date.day_of_week(date)
        busy = 3 + i / 25 + weekday + rem(i * 7 + div(i, 9) * 3, 5)
        {date, if(weekday == 7, do: 0, else: round(busy))}
      end

    monday = Date.beginning_of_week(~D[2026-01-01])
    weeks = for n <- 0..52, do: Date.add(monday, n * 7)

    assigns =
      assign(assigns,
        headers: ["Week from" | days],
        rows:
          Enum.map(weeks, fn week ->
            [Date.to_iso8601(week) | Enum.map(0..6, &orders[Date.add(week, &1)])]
          end),
        options: %{
          tooltip: %{trigger: "item"},
          calendar: %{
            range: "2026",
            cellSize: ["auto", 15],
            left: 48,
            # The names start with Sunday, whichever day the week starts with.
            dayLabel: %{nameMap: [List.last(days) | Enum.drop(days, -1)]}
          },
          visualMap: %{
            left: 48,
            text: ["Many", "Few"]
          },
          series: [
            %{
              name: "Orders",
              type: "heatmap",
              coordinateSystem: "calendar",
              itemStyle: %{borderRadius: 3},
              data: Enum.map(dates, &[Date.to_iso8601(&1), orders[&1]])
            }
          ]
        }
      )

    ~H"""
    <div id={@id} class="w-full max-w-5xl p-6">
      <.card>
        <.card_header>
          <.card_title>{title()}</.card_title>
          <.card_description>{description()}</.card_description>
        </.card_header>
        <.card_content>
          <p class="mb-2 text-xs text-muted-foreground lg:hidden">
            The year is wider than the screen: scroll sideways.
          </p>
          <div
            tabindex="0"
            role="region"
            aria-label="A year of orders, scrolls sideways"
            class="overflow-x-auto"
          >
            <div class="mx-auto min-w-3xl">
              <.chart
                id={"#{@id}-chart"}
                class="h-44"
                label={description()}
                headers={@headers}
                rows={@rows}
                options={@options}
              />
            </div>
          </div>
        </.card_content>
        <.card_footer class="text-sm">
          Quiet in January, busy in December, closed on Sundays.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```
