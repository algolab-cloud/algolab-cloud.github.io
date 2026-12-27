# Filter Chip

Kitufe kinachoonyesha kichujio kimoja na thamani yake, na orodha ya vichujio vinavyotumika kama vitufe vya kuondoa.

```elixir
defmodule MyAppWeb.FilterChipBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FilterChip

  def mount(socket), do: {:ok, assign(socket, tick: 0, status: nil)}

  def handle_event("toggle", _params, socket) do
    {:noreply, assign(socket, :status, if(socket.assigns.status, do: nil, else: "Paid"))}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-2 p-6">
      <.filter_chip
        id="chip-status"
        label="Status"
        value={@status && "Paid"}
        active={@status != nil}
        phx-click="toggle"
        phx-target={@myself}
      />
      <.filter_chip id="chip-date" label="Date range" />
      <.filter_chip id="chip-off" label="Disabled" disabled />
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add filter_chip
```

## Matumizi

```heex
<.filter_chip id="status" label="Hali" value="Imelipwa" active />
```

`active_filters` inaorodhesha vichujio vinavyotumika na njia ya kuviondoa.

## Ufikikaji

Chip inasema jina na thamani yake, kwa hiyo hali haitegemei rangi.

## Mifano

### Vichujio vya haraka

Mstari wa chip zinazowasha na kuzima vichujio.

```elixir
defmodule MyAppWeb.FilterChipToggles do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FilterChip

  def mount(socket), do: {:ok, assign(socket, tick: 0, on: ["missed"])}

  def handle_event("toggle", %{"key" => key}, socket) do
    on = socket.assigns.on
    {:noreply, assign(socket, :on, if(key in on, do: List.delete(on, key), else: [key | on]))}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-2 p-6">
      <.filter_chip
        :for={
          {key, label} <- [
            {"missed", "Missed"},
            {"mine", "Mine"},
            {"today", "Today"}
          ]
        }
        id={"chip-toggle-" <> key}
        label={label}
        active={key in @on}
        phx-click="toggle"
        phx-value-key={key}
        phx-target={@myself}
      />
    </div>
    """
  end
end
```

### Vichujio vinavyotumika

Vichujio vinavyotumika, kila kimoja na njia ya kukiondoa.

```elixir
defmodule MyAppWeb.FilterChipActiveFilters do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FilterChip

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.active_filters
        id="active-filters"
        count={42}
        noun="calls"
        filters={[
          {"Status", "Missed", "?status=missed"},
          {"Phone line", "Sales", "?line=sales"}
        ]}
        clear_path="?"
      />
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Chip zinaanzia kulia.

```elixir
defmodule MyAppWeb.FilterChipRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FilterChip

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="flex flex-wrap items-center gap-2 p-6">
      <.filter_chip
        id="chip-rtl-status"
        label="Status"
        value="Paid"
        active
      />
      <.filter_chip id="chip-rtl-branch" label="Branch" />
    </div>
    """
  end
end
```

## Kuhusu

Maandishi ya HTML tu. `filter_chip/1` ni kidhibiti, kwa hiyo ni kitufe cha `rounded-md` kama vingine, si kidonge. Kina jina, thamani ya sasa ikiwepo na mshale; `active` hukipa mwonekano wa kuchaguliwa. Hakifunguli kitu chenyewe: kiunganishe na `phx-click`, au kiweke ndani ya `dropdown_menu_trigger`.

```heex
<.filter_chip label="Hali" value="Imelipwa" active phx-click="open_status" />
```

`active_filters/1` huonyesha vichujio vinavyotumika kama vitufe vya kuondoa, pamoja na idadi ya matokeo na kiungo cha kufuta. `filters` ni `[{jina, thamani, njia}]`; kila kimoja hubadilisha URL kwenda `njia`. Hakionyeshi kitu kama hakuna kichujio wala `count`.

## Marejeo ya API

### `<.filter_chip>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `label` (Inahitajika) | `string` | `—` | jina la kichujio. |
| `value` | `string` | `nil` | thamani iliyochaguliwa, huonyeshwa baada ya jina. |
| `active` | `boolean` | `false` | kichujio kimewekwa: mwonekano wa kuchaguliwa. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kitufe: `phx-click`, `aria-expanded`, `aria-haspopup`. |

### `<.active_filters>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | kitambulisho. |
| `filters` | `list` | `[]` | `{jina, thamani, njia}` kwa kila kichujio. |
| `clear_path` | `string` | `nil` | njia ya kiungo cha "Futa vichujio". |
| `count` | `integer` | `nil` | idadi ya matokeo. |
| `noun` | `string` | `nil` | kinachohesabiwa. Kawaida ni "matokeo". |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

## Kibodi

Mtindo: hakuna

Hakuna vitufe vyake. `Tab` huhama kati ya vitufe, `Enter` na `Space` huvibonyeza.
