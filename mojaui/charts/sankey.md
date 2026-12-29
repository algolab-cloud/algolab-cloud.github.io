# Flow charts

## Where the money goes

```elixir
defmodule MyAppWeb.ChartSankeyBudget do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    flows = [
      {"Sales", "Income", 82},
      {"Repairs", "Income", 24},
      {"Training", "Income", 14},
      {"Income", "Wages", 52},
      {"Income", "Rent", 18},
      {"Income", "Goods", 31},
      {"Income", "Savings", 19}
    ]

    names = flows |> Enum.flat_map(fn {from, to, _} -> [from, to] end) |> Enum.uniq()

    assigns =
      assign(assigns,
        headers: [
          "Comes from",
          "Goes to",
          "Amount"
        ],
        rows: Enum.map(flows, &Tuple.to_list/1),
        options: %{
          tooltip: %{trigger: "item"},
          series: [
            %{
              type: "sankey",
              data: Enum.map(names, &%{name: &1}),
              links:
                Enum.map(flows, fn {from, to, value} ->
                  %{source: from, target: to, value: value}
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
            class="h-72"
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          19 of every 120 are put aside.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

## From channel to answer

```elixir
defmodule MyAppWeb.ChartSankeyColumns do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    flows = [
      {"Phone", "Assistant", 140},
      {"Phone", "Staff", 172},
      {"Chat", "Assistant", 190},
      {"Chat", "Staff", 78},
      {"Web chat", "Assistant", 130},
      {"Web chat", "Staff", 44},
      {"SMS", "Staff", 146},
      {"Assistant", "Solved", 392},
      {"Assistant", "Called back", 68},
      {"Staff", "Solved", 381},
      {"Staff", "Called back", 59}
    ]

    names = flows |> Enum.flat_map(fn {from, to, _} -> [from, to] end) |> Enum.uniq()

    assigns =
      assign(assigns,
        headers: [
          "Comes from",
          "Goes to",
          "Calls"
        ],
        rows: Enum.map(flows, &Tuple.to_list/1),
        options: %{
          tooltip: %{trigger: "item"},
          series: [
            %{
              type: "sankey",
              right: 104,
              label: %{width: 84, overflow: "break"},
              data: Enum.map(names, &%{name: &1}),
              links:
                Enum.map(flows, fn {from, to, value} ->
                  %{source: from, target: to, value: value}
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
            class="h-72"
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Point at a name to follow its calls to the end.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

## Where orders come from and how they end

```elixir
defmodule MyAppWeb.ChartSankeyOrders do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Chart

  @impl true
  def render(assigns) do
    flows = [
      {"Website", "Delivered", 258},
      {"Website", "Returned", 28},
      {"Website", "Cancelled", 14},
      {"Phone orders", "Delivered", 176},
      {"Phone orders", "Returned", 11},
      {"Phone orders", "Cancelled", 23},
      {"Shop", "Delivered", 124},
      {"Shop", "Returned", 6}
    ]

    names = flows |> Enum.flat_map(fn {from, to, _} -> [from, to] end) |> Enum.uniq()

    assigns =
      assign(assigns,
        headers: [
          "Comes from",
          "Goes to",
          "Orders"
        ],
        rows: Enum.map(flows, &Tuple.to_list/1),
        options: %{
          tooltip: %{trigger: "item"},
          series: [
            %{
              type: "sankey",
              data: Enum.map(names, &%{name: &1}),
              links:
                Enum.map(flows, fn {from, to, value} ->
                  %{source: from, target: to, value: value}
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
            class="h-72"
            label={description()}
            headers={@headers}
            rows={@rows}
            options={@options}
          />
        </.card_content>
        <.card_footer class="text-sm">
          Most cancelled orders were made by phone.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```
