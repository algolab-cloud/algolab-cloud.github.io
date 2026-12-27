# Segmented

Chaguo kwenye njia ya kijivu kama viungo au vitufe, kikundi cha vitufe vya kipindi, na nukta ya moja kwa moja.

```elixir
defmodule MyAppWeb.SegmentedBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Segmented

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)
    query = socket.assigns[:query] || %{}
    view = if query["view"] in ~w(all missed), do: query["view"], else: "all"
    {:ok, assign(socket, query: query, view: view, mode: socket.assigns[:mode] || "day")}
  end

  @impl true
  def handle_event("mode", %{"value" => v}, socket), do: {:noreply, assign(socket, :mode, v)}

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns,
        links:
          for {v, l} <- [
                {"all", "All"},
                {"missed", "Missed"}
              ] do
            %{
              value: v,
              label: l,
              patch:
                "?" <>
                  URI.encode_query(Map.put(Map.take(assigns.query, ~w(theme locale)), "view", v))
            }
          end,
        buttons: [
          %{value: "day", label: "Day"},
          %{value: "week", label: "Week"}
        ]
      )

    ~H"""
    <div id={@id} class="flex flex-col items-start gap-6 p-6">
      <.segmented_tabs
        id="seg-links"
        label="Calls"
        items={@links}
        value={@view}
      />
      <p id="seg-view" class="text-sm text-muted-foreground">{@view}</p>
      <.segmented_tabs
        id="seg-buttons"
        label="View period"
        items={@buttons}
        value={@mode}
        on_change="mode"
        target={@myself}
      />
      <p id="seg-mode" class="text-sm text-muted-foreground">{@mode}</p>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add segmented
```

## Matumizi

```heex
<.range_buttons label="Kipindi" items={[%{value: "7", label: "Siku 7"}, %{value: "30", label: "Siku 30"}]} value="7" on_change="range" />
```

`segmented_tabs/1` inapokea vipengee vile vile kwa kubadilisha mionekano.

## Segmented, tabs au toggle group

Tumia hivi seva inapomiliki chaguo na kuchora upya maudhui. `tabs/1` inabadilisha paneli ambazo tayari zipo kwenye ukurasa.

## Mifano

### Juu ya takwimu

Vitufe vya kipindi vinabadilisha takwimu inayoonyeshwa na seva.

```elixir
defmodule MyAppWeb.SegmentedDashboard do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Segmented

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:range, fn -> "7" end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.card>
        <.card_header>
          <.card_title>Calls answered</.card_title>
          <.card_action>
            <.range_buttons
              id={"#{@id}-range"}
              label="Period"
              items={[
                %{value: "7", label: "7 days"},
                %{value: "30", label: "30 days"}
              ]}
              value={@range}
              on_change="range"
              target={@myself}
            />
          </.card_action>
        </.card_header>
        <.card_content>
          <p class="text-3xl font-semibold tabular-nums" role="status">
            {if @range == "7", do: "214", else: "908"}
          </p>
        </.card_content>
      </.card>
    </div>
    """
  end

  @impl true
  def handle_event("range", %{"value" => value}, socket),
    do: {:noreply, assign(socket, :range, value)}
end
```

### Vitufe vya kipindi na nukta ya moja kwa moja

Vitufe vidogo vya kuchagua kipindi, na nukta kwa data ya moja kwa moja.

```elixir
defmodule MyAppWeb.SegmentedRange do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Segmented

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, range: "14")}

  @impl true
  def handle_event("range", %{"value" => v}, socket), do: {:noreply, assign(socket, :range, v)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.range_buttons
        id="range-buttons"
        label="Range"
        items={[
          %{value: "7", label: "7D"},
          %{value: "14", label: "14D"},
          %{value: "30", label: "30D"}
        ]}
        value={@range}
        on_change="range"
        target={@myself}
      />
      <.live_dot id="live-text" class="text-sm">Live</.live_dot>
      <.live_dot id="live-bare" />
    </div>
    """
  end
end
```

## Kuhusu

Maandishi ya HTML tu. `items` ni ramani zenye `:value`, `:label` (iliyotafsiriwa na mwito) na, kwa `segmented_tabs/1`, `:patch`. Kila kipengee kikiwa na `:patch`, ni `<nav>` ya viungo na kilichochaguliwa kina `aria-current="page"`. Bila `:patch`, ni kikundi cha vitufe vinavyotuma `on_change` na kilichochaguliwa kina `aria-pressed="true"`. `label` ni jina la nav au kikundi na linahitajika.

`live_dot/1` ni nukta ndogo yenye mpigo laini unaosimama kwa wanaopunguza mwendo. Bila maandishi yake, husomwa "Moja kwa moja".

## Marejeo ya API

### `<.segmented_tabs>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `items` (Inahitajika) | `list` | `—` | ramani zenye `:value`, `:label` na, kwa viungo, `:patch`. |
| `value` | `any` | `nil` | thamani ya kipengee kilichochaguliwa. |
| `label` | `string` | `nil` | jina la nav au kikundi. Linahitajika. |
| `on_change` | `any` | `nil` | jina la tukio au `%JS{}` kwa vitufe. |
| `target` | `any` | `nil` | `phx-target` ya `on_change`. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

### `<.range_buttons>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `items` (Inahitajika) | `list` | `—` | ramani zenye `:value` na `:label`. |
| `value` | `any` | `nil` | thamani iliyochaguliwa. |
| `label` | `string` | `nil` | jina la kikundi. Linahitajika. |
| `on_change` | `any` | `nil` | jina la tukio au `%JS{}`, hutumwa na `value`. |
| `target` | `any` | `nil` | `phx-target` ya `on_change`. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

### `<.live_dot>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | husomwa kama hakuna maandishi. Kawaida ni "Moja kwa moja". |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` |  | maandishi karibu na nukta. |

## Kibodi

Mtindo: hakuna

Hakuna vitufe vyake. `Tab` huhama kati ya viungo au vitufe; `Enter` na `Space` huchagua.
