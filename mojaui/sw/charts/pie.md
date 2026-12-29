# Chati za duara

## Pai

```elixir
defmodule MyAppWeb.ChartPieBasic do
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
          series: [
            %{
              name: "Calls",
              type: "pie",
              radius: "85%",
              itemStyle: %{borderColor: "var(--card)", borderWidth: 2},
              label: %{show: false},
              data:
                Enum.zip_with(names, values, fn name, value -> %{name: name, value: value} end)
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

## Donati yenye chaguo la njia

```elixir
defmodule MyAppWeb.ChartPieInteractive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart
  import MyAppWeb.Components.UI.NativeSelect

  @keys ~w(phone chat web sms other)

  @impl true
  def mount(socket), do: {:ok, assign(socket, channel: "phone")}

  @impl true
  def handle_event("channel", %{"channel" => channel}, socket) when channel in @keys,
    do: {:noreply, assign(socket, channel: channel)}

  @impl true
  def render(assigns) do
    channels = [
      {"phone", "Phone", 312},
      {"chat", "Chat", 268},
      {"web", "Web chat", 174},
      {"sms", "SMS", 96},
      {"other", "Other", 50}
    ]

    {_, _, calls} = List.keyfind(channels, assigns.channel, 0)

    assigns =
      assign(assigns,
        choices: Enum.map(channels, fn {key, name, _} -> {name, key} end),
        headers: ["Channel", "Calls"],
        rows: Enum.map(channels, fn {_, name, value} -> [name, value] end),
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{show: false},
          series: [
            %{
              name: "Calls",
              type: "pie",
              radius: ["52%", "78%"],
              selectedMode: "single",
              selectedOffset: 10,
              itemStyle: %{borderColor: "var(--card)", borderWidth: 2},
              label: %{
                show: false,
                position: "center",
                formatter: "{number|#{calls}}\n{unit|#Calls}",
                rich: %{
                  number: %{
                    fontSize: 30,
                    fontWeight: 700,
                    lineHeight: 36,
                    color: "var(--foreground)"
                  },
                  unit: %{fontSize: 12, color: "var(--muted-foreground)"}
                }
              },
              data:
                Enum.map(channels, fn {key, name, value} ->
                  chosen? = key == assigns.channel
                  %{name: name, value: value, selected: chosen?, label: %{show: chosen?}}
                end)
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
        <.card_content class="flex flex-col gap-4">
          <form id={"#{@id}-form"} phx-change="channel" phx-target={@myself}>
            <.native_select
              id={"#{@id}-channel"}
              name="channel"
              size="sm"
              aria-label="Channel"
              value={@channel}
              options={@choices}
            />
          </form>
          <.chart
            id={"#{@id}-chart"}
            class="h-64"
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
      </.card>
    </div>
    """
  end
end
```

## Pai yenye namba

```elixir
defmodule MyAppWeb.ChartPieLabels do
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
          series: [
            %{
              name: "Calls",
              type: "pie",
              radius: "72%",
              itemStyle: %{borderColor: "var(--card)", borderWidth: 2},
              label: %{formatter: "{c}", color: "var(--foreground)"},
              labelLine: %{length: 8, length2: 6},
              data:
                Enum.zip_with(names, values, fn name, value -> %{name: name, value: value} end)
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

## Pai yenye ufunguo

```elixir
defmodule MyAppWeb.ChartPieLegend do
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
          series: [
            %{
              name: "Calls",
              type: "pie",
              radius: "70%",
              center: ["50%", "42%"],
              itemStyle: %{borderColor: "var(--card)", borderWidth: 2},
              label: %{show: false},
              data:
                Enum.zip_with(names, values, fn name, value -> %{name: name, value: value} end)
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

## Pai yenye majina

```elixir
defmodule MyAppWeb.ChartPieNames do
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
          series: [
            %{
              name: "Calls",
              type: "pie",
              radius: "60%",
              itemStyle: %{borderColor: "var(--card)", borderWidth: 2},
              label: %{formatter: "{b}", color: "var(--foreground)"},
              labelLine: %{length: 6, length2: 4},
              data:
                Enum.zip_with(names, values, fn name, value -> %{name: name, value: value} end)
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

## Pai yenye michoro

```elixir
defmodule MyAppWeb.ChartPiePatterns do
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
          series: [
            %{
              name: "Calls",
              type: "pie",
              radius: "74%",
              center: ["50%", "42%"],
              padAngle: 2,
              label: %{show: false},
              # A pattern for each slice, so a print without colour can be read too.
              data:
                Enum.zip_with([names, values, ~w(solid hatched dots lines checks)], fn [
                                                                                         name,
                                                                                         value,
                                                                                         fill
                                                                                       ] ->
                  %{name: name, value: value, fill: fill}
                end)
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
          The phone brings 35% of the calls.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

## Pai isiyo na mistari kati

```elixir
defmodule MyAppWeb.ChartPiePlain do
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
          series: [
            %{
              name: "Calls",
              type: "pie",
              radius: "85%",
              label: %{show: false},
              data:
                Enum.zip_with(names, values, fn name, value -> %{name: name, value: value} end)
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

## Pai la waridi

```elixir
defmodule MyAppWeb.ChartPieRose do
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
          series: [
            %{
              name: "Calls",
              type: "pie",
              radius: ["15%", "74%"],
              center: ["50%", "42%"],
              roseType: "area",
              itemStyle: %{borderColor: "var(--card)", borderWidth: 2, borderRadius: 4},
              label: %{show: false},
              data:
                Enum.zip_with(names, values, fn name, value -> %{name: name, value: value} end)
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

## Pai ya duara mbili

```elixir
defmodule MyAppWeb.ChartPieStacked do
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

    may = [330, 190, 120, 88, 60]
    june = [312, 268, 174, 96, 50]

    slices = fn values ->
      Enum.zip_with(names, values, fn name, value -> %{name: name, value: value} end)
    end

    assigns =
      assign(assigns,
        headers: [
          "Channel",
          "May",
          "Jun"
        ],
        rows: Enum.zip_with([names, may, june], & &1),
        options: %{
          tooltip: %{trigger: "item"},
          legend: %{show: false},
          series: [
            %{
              name: "May",
              type: "pie",
              radius: "48%",
              itemStyle: %{borderColor: "var(--card)", borderWidth: 2},
              label: %{show: false},
              data: slices.(may)
            },
            %{
              name: "Jun",
              type: "pie",
              radius: ["56%", "85%"],
              itemStyle: %{borderColor: "var(--card)", borderWidth: 2},
              label: %{show: false},
              data: slices.(june)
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
            label="Calls by channel, May inside and June outside"
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Chat grew the most, from 190 to 268.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```
