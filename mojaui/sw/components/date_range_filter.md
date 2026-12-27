# Date Range Filter

Kichagua kipindi chenye tarehe za kuanzia na hadi kwa kipindi maalum, kwenye safu moja ya zana.

```elixir
defmodule MyAppWeb.DateRangeFilterBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DateRangeFilter
  alias MyAppWeb.Components.UI.Calendar

  def mount(socket) do
    {:ok,
     assign(socket,
       tick: 0,
       preset: "last_month",
       from: ~D[2026-09-01],
       to: ~D[2026-09-30],
       event_count: 0
     )}
  end

  def handle_event("date_range", %{"date_range" => params}, socket) do
    preset = params["range"] || socket.assigns.preset

    {from, to} =
      case preset do
        "this_month" -> {~D[2026-10-01], ~D[2026-10-31]}
        "last_month" -> {~D[2026-09-01], ~D[2026-09-30]}
        _ -> {parse(params["from"], socket.assigns.from), parse(params["to"], socket.assigns.to)}
      end

    {:noreply,
     assign(socket,
       preset: preset,
       from: from,
       to: to,
       event_count: socket.assigns.event_count + 1
     )}
  end

  defp in_words(date), do: Calendar.format_date(Date.to_iso8601(date), Calendar.date_pattern())

  defp parse(nil, default), do: default

  defp parse(iso, default) do
    case Date.from_iso8601(iso) do
      {:ok, d} -> d
      _ -> default
    end
  end

  def render(assigns) do
    assigns =
      assign(assigns,
        options: [
          {"This month", "this_month"},
          {"Last month", "last_month"},
          {"Custom", "custom"}
        ]
      )

    ~H"""
    <div id={@id} class="p-6">
      <.date_range_filter
        id="range-filter"
        preset={@preset}
        from={@from}
        to={@to}
        options={@options}
        summary={"#{in_words(@from)} - #{in_words(@to)}"}
        on_change="date_range"
        target={@myself}
      />
      <p id="range-state" class="mt-4 text-sm text-muted-foreground">
        {@preset} {@from} {@to}
      </p>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add date_range_filter
```

## Matumizi

```heex
<.date_range_filter
  id="range"
  preset={@preset}
  from={@from}
  to={@to}
  options={[{"Mwezi huu", "month"}, {"Maalum", "custom"}]}
  on_change="range"
/>
```

Seva inageuza chaguo kuwa `from` na `to`.

## Ufikikaji

Kila kidhibiti kina jina lake; fanya `summary` iwe fupi.

## Mifano

### Kipindi maalum

Vichagua viwili vinawekeana mipaka ili kipindi kisirudi nyuma.

```elixir
defmodule MyAppWeb.DateRangeFilterCustom do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DateRangeFilter

  def mount(socket), do: {:ok, assign(socket, tick: 0, preset: "custom")}

  def handle_event("range", %{"date_range" => params}, socket),
    do: {:noreply, assign(socket, :preset, params["range"] || socket.assigns.preset)}

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.date_range_filter
        id="date-range-custom"
        preset={@preset}
        from={~D[2027-03-01]}
        to={~D[2027-03-31]}
        options={[
          {"Today", "today"},
          {"This week", "week"},
          {"This month", "month"},
          {"Custom", "custom"}
        ]}
        on_change="range"
        target={@myself}
      />
    </div>
    """
  end
end
```

### Na muhtasari

Kipindi kikiandikwa kwa maneno baada ya vidhibiti.

```elixir
defmodule MyAppWeb.DateRangeFilterSummary do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DateRangeFilter

  def mount(socket), do: {:ok, assign(socket, tick: 0, preset: "month")}

  def handle_event("range", %{"date_range" => params}, socket),
    do: {:noreply, assign(socket, :preset, params["range"] || socket.assigns.preset)}

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.date_range_filter
        id="date-range-summary"
        preset={@preset}
        from={~D[2027-03-01]}
        to={~D[2027-03-31]}
        options={[
          {"Today", "today"},
          {"This week", "week"},
          {"This month", "month"},
          {"Custom", "custom"}
        ]}
        summary="1 to 31 March 2027"
        on_change="range"
        target={@myself}
      />
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Vidhibiti vinaanzia kulia.

```elixir
defmodule MyAppWeb.DateRangeFilterRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DateRangeFilter

  def mount(socket), do: {:ok, assign(socket, tick: 0, preset: "month")}

  def handle_event("range", %{"date_range" => params}, socket),
    do: {:noreply, assign(socket, :preset, params["range"] || socket.assigns.preset)}

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="p-6">
      <.date_range_filter
        id="date-range-rtl"
        preset={@preset}
        from={~D[2027-03-01]}
        to={~D[2027-03-31]}
        options={[
          {"Today", "today"},
          {"This week", "week"},
          {"This month", "month"},
          {"Custom", "custom"}
        ]}
        on_change="range"
        target={@myself}
      />
    </div>
    """
  end
end
```

## Kuhusu

Kimejengwa juu ya `select` na `date_picker`. Kichagua cha vipindi vilivyowekwa (Mwezi huu, Mwezi uliopita, ..., Maalum), tarehe za kuanzia na hadi kipindi kikiwa `custom`, na `summary` inayoonyesha kipindi kwa maneno. Kila badiliko hutuma `on_change` na `%{"date_range" => %{"range" => ..., "from" => ..., "to" => ...}}`; kipindi kinakaa kwenye URL, si hapa.

## Marejeo ya API

### `<.date_range_filter>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | kitambulisho. |
| `preset` (Inahitajika) | `string` | `—` | thamani ya kipindi kilichochaguliwa. `"custom"` huonyesha vichagua tarehe. |
| `from` | `any` | `nil` | siku ya kwanza, `Date` au maandishi ya ISO. |
| `to` | `any` | `nil` | siku ya mwisho, `Date` au maandishi ya ISO. |
| `options` (Inahitajika) | `list` | `—` | vipindi vya `{jina, thamani}`, `custom` ikiwemo. |
| `summary` | `string` | `nil` | kipindi kwa maneno, huonyeshwa baada ya vidhibiti. |
| `on_change` | `any` | `"date_range"` | jina la tukio au `%JS{}`, kwa `phx-change` na `phx-submit`. |
| `target` | `any` | `nil` | `phx-target` ya tukio. |
| `label` | `string` | `nil` | jina la kichagua. Kawaida ni "Kipindi cha tarehe". |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye fomu. |

## Kibodi

Mtindo: hakuna

Hakuna vitufe vyake. Kichagua na vichagua tarehe hufuata vitufe vyao.
