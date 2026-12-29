# Sortable

Safu, vigae au vitu vilivyopangwa ndani ya vingine ambavyo mtu anavipanga upya, kwa kipanya, kidole au kibodi.

```elixir
defmodule MyAppWeb.SortableBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Sortable

  @impl true
  def update(assigns, socket),
    do: {:ok, socket |> assign(assigns) |> assign_new(:steps, &steps/0)}

  @impl true
  def handle_event("reorder", params, socket),
    do: {:noreply, update(socket, :steps, &reorder(&1, params))}

  defp steps do
    [
      %{
        id: "welcome",
        name: "Welcome message",
        note: "Sent at once"
      },
      %{
        id: "papers",
        name: "Ask for the papers",
        note: "After one day"
      },
      %{
        id: "call",
        name: "Call the customer",
        note: "After three days"
      },
      %{
        id: "contract",
        name: "Send the contract",
        note: "When the papers are in"
      }
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="mx-auto w-full max-w-md">
      <.sortable
        id="steps"
        label="Steps"
        on_change="reorder"
        target={@myself}
      >
        <:item :for={step <- @steps} value={step.id} label={step.name}>
          <p class="truncate font-medium">{step.name}</p>
          <p class="truncate text-xs text-muted-foreground">{step.note}</p>
        </:item>
      </.sortable>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add sortable
```

## Matumizi

Kipe kila kitu `value` na `label`, jina linalosomwa kwa sauti.

```heex
<.sortable id="steps" label="Hatua" on_change="reorder">
  <:item :for={step <- @steps} value={step.id} label={step.name}>{step.name}</:item>
</.sortable>
```

## Jibu tukio

Ukiachia, `on_change` inatumwa mara moja. Bila jibu kitu kinateleza kurudi, kwa hiyo andika mpangilio mpya:

```elixir
def handle_event("reorder", params, socket),
  do: {:noreply, update(socket, :steps, &MojaUI.Components.Sortable.reorder(&1, params))}
```

`reorder/3` inatafuta thamani kwenye `:id`; toa ufunguo mwingine kama hoja ya tatu.

## Muundo

```text
sortable
├── :item (moja kwa kila kitu)
│   └── sortable_handle, kwa handle="custom" tu
└── :empty
```

```heex
<.sortable id="songs" label="Nyimbo" handle="custom" on_change="reorder">
  <:item :for={song <- @songs} value={song.id} label={song.name}>
    <.sortable_handle for="songs" label={song.name} />
    {song.name}
  </:item>
</.sortable>
```

## Kataa badiliko

Acha orodha ilivyokuwa, na kitu kinarudi. Eleza sababu kando ya orodha au kwa taarifa. Mpangilio unatoka kwenye kivinjari, kwa hiyo hakikisha hapo kwamba mtu huyo anaruhusiwa kuubadilisha.

## Mifano

### Vigae

Vigae vinavyoshuka mstari; kipana kinachukua nafasi ya viwili.

```elixir
defmodule MyAppWeb.SortableGrid do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Sortable

  @impl true
  def update(assigns, socket),
    do: {:ok, socket |> assign(assigns) |> assign_new(:tiles, &tiles/0)}

  @impl true
  def handle_event("reorder", params, socket),
    do: {:noreply, update(socket, :tiles, &reorder(&1, params))}

  defp tiles do
    [
      %{id: "sales", icon: "chart-column", name: "Sales", wide: true},
      %{id: "orders", icon: "shopping-cart", name: "Orders", wide: false},
      %{id: "people", icon: "users", name: "People", wide: false},
      %{id: "files", icon: "folder", name: "Files", wide: false},
      %{id: "messages", icon: "mail", name: "Messages", wide: false},
      %{id: "stock", icon: "package", name: "Stock", wide: true}
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="mx-auto w-full max-w-xl">
      <.sortable
        id="tiles"
        label="Tiles"
        layout="grid"
        handle="item"
        indicator="gap"
        list_class="grid-cols-2 gap-3 sm:grid-cols-4"
        on_change="reorder"
        target={@myself}
      >
        <:item
          :for={tile <- @tiles}
          value={tile.id}
          label={tile.name}
          class={["min-h-24 items-start", tile.wide && "col-span-2"]}
        >
          <.icon name={tile.icon} class="mb-3 text-muted-foreground" />
          <p class="truncate font-medium">{tile.name}</p>
        </:item>
      </.sortable>
    </div>
    """
  end
end
```

### Vitu ndani ya vingine

Ukurasa unaenda na kurasa zilizo chini yake. Buruta kando, au tumia mishale ya kushoto na kulia, kubadilisha kina chake.

```elixir
defmodule MyAppWeb.SortableNested do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Sortable

  @impl true
  def update(assigns, socket),
    do: {:ok, socket |> assign(assigns) |> assign_new(:pages, &pages/0)}

  @impl true
  def handle_event("reorder", params, socket),
    do: {:noreply, update(socket, :pages, &reorder(&1, params))}

  defp pages do
    [
      %{id: "home", depth: 0, name: "Home"},
      %{id: "products", depth: 0, name: "Products"},
      %{id: "solar", depth: 1, name: "Solar panels"},
      %{id: "batteries", depth: 1, name: "Batteries"},
      %{id: "help", depth: 0, name: "Help"},
      %{id: "contact", depth: 1, name: "Contact"}
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="mx-auto w-full max-w-md">
      <.sortable
        id="pages"
        label="Pages"
        size="sm"
        max_depth={2}
        on_change="reorder"
        target={@myself}
      >
        <:item :for={page <- @pages} value={page.id} label={page.name} depth={page.depth}>
          <span class="flex items-center gap-2">
            <.icon name="file-text" class="text-muted-foreground" />
            <span class="truncate">{page.name}</span>
          </span>
        </:item>
      </.sortable>
    </div>
    """
  end
end
```

### Mionekano

Kisanduku kimoja chenye mistari, kishikio mwishoni na mstari unaoonyesha mahali papya; na safu ya kawaida.

```elixir
defmodule MyAppWeb.SortableLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Sortable

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:columns, fn ->
       [
         %{id: "name", name: "Name"},
         %{id: "phone", name: "Phone"},
         %{id: "town", name: "Town"},
         %{id: "balance", name: "Balance"}
       ]
     end)}
  end

  @impl true
  def handle_event("reorder", params, socket),
    do: {:noreply, update(socket, :columns, &reorder(&1, params))}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="mx-auto grid w-full max-w-md gap-6">
      <.sortable
        id="lines"
        label="Columns"
        variant="lines"
        handle="end"
        indicator="line"
        on_change="reorder"
        target={@myself}
      >
        <:item :for={column <- @columns} value={column.id} label={column.name}>
          {column.name}
        </:item>
      </.sortable>
      <.sortable
        id="row"
        label="Columns, side by side"
        layout="row"
        size="sm"
        on_change="reorder"
        target={@myself}
      >
        <:item :for={column <- @columns} value={column.id} label={column.name}>
          {column.name}
        </:item>
      </.sortable>
    </div>
    """
  end
end
```

### Shika popote

Safu nzima ni kishikio, na kitufe chake bado kinafanya kazi. Ya kwanza inabaki palepale.

```elixir
defmodule MyAppWeb.SortableWholeItem do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Sortable

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:songs, fn ->
       [
         %{id: 1, name: "Opening words", fixed: true},
         %{id: 2, name: "Morning song", fixed: false},
         %{id: 3, name: "News in brief", fixed: false},
         %{id: 4, name: "Listeners call in", fixed: false}
       ]
     end)}
  end

  @impl true
  def handle_event("reorder", params, socket),
    do: {:noreply, update(socket, :songs, &reorder(&1, params))}

  def handle_event("remove", %{"id" => id}, socket),
    do:
      {:noreply, update(socket, :songs, fn songs -> Enum.reject(songs, &("#{&1.id}" == id)) end)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="mx-auto w-full max-w-md">
      <.sortable
        id="songs"
        label="Programme"
        handle="item"
        on_change="reorder"
        target={@myself}
      >
        <:item :for={song <- @songs} value={song.id} label={song.name} disabled={song.fixed}>
          <span class="flex items-center gap-2">
            <span class="flex-1 truncate">{song.name}</span>
            <.icon :if={song.fixed} name="lock" class="text-muted-foreground" />
            <.button
              :if={!song.fixed}
              variant="ghost"
              size="icon-sm"
              phx-click="remove"
              phx-value-id={song.id}
              phx-target={@myself}
              label={gettext("Remove %{name}", name: song.name)}
            >
              <.icon name="x" />
            </.button>
          </span>
        </:item>
        <:empty>Nothing planned.</:empty>
      </.sortable>
    </div>
    """
  end
end
```

### Badiliko ambalo seva inakataa

Malipo lazima yatangulie usafirishaji. Mpangilio mwingine unarudi ulivyokuwa.

```elixir
defmodule MyAppWeb.SortableRefused do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Sortable

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:refused, fn -> false end)
     |> assign_new(:steps, fn ->
       [
         %{id: "order", name: "Order placed"},
         %{id: "payment", name: "Payment"},
         %{id: "delivery", name: "Delivery"}
       ]
     end)}
  end

  @impl true
  def handle_event("reorder", params, socket) do
    steps = reorder(socket.assigns.steps, params)
    place = &Enum.find_index(steps, fn step -> step.id == &1 end)

    if place.("payment") < place.("delivery"),
      do: {:noreply, assign(socket, steps: steps, refused: false)},
      else: {:noreply, assign(socket, refused: true)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="mx-auto grid w-full max-w-md gap-3">
      <.sortable
        id="rules"
        label="Steps"
        on_change="reorder"
        target={@myself}
      >
        <:item :for={step <- @steps} value={step.id} label={step.name}>{step.name}</:item>
      </.sortable>
      <p role="status" class="min-h-5 text-sm text-destructive">
        {if @refused, do: "Payment comes before delivery."}
      </p>
    </div>
    """
  end
end
```

### Mabadiliko ukiwa umeshika

Seva inabadilisha orodha kila sekunde. Unachoshika kinabaki mkononi mwako.

```elixir
defmodule MyAppWeb.SortableLive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Sortable

  @impl true
  def mount(socket), do: {:ok, assign(socket, :tick, 0)}

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:tick, fn -> 0 end)
     |> assign_new(:queue, fn ->
       for n <- 1..5, do: %{id: n, name: gettext("Ticket %{number}", number: n)}
     end)}
  end

  @impl true
  def handle_event("reorder", params, socket),
    do: {:noreply, update(socket, :queue, &reorder(&1, params))}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="mx-auto w-full max-w-md">
      <.sortable
        id="queue"
        label="Queue"
        on_change="reorder"
        target={@myself}
      >
        <:item :for={ticket <- @queue} value={ticket.id} label={ticket.name}>
          <span class="flex justify-between gap-2">
            {ticket.name}
            <span class="text-muted-foreground tabular-nums">
              {gettext("%{count} s", count: @tick + ticket.id)}
            </span>
          </span>
        </:item>
      </.sortable>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Vishikio, kina na vitufe vya mishale vinageuka.

```elixir
defmodule MyAppWeb.SortableRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Sortable

  @impl true
  def update(assigns, socket),
    do: {:ok, socket |> assign(assigns) |> assign_new(:steps, &steps/0)}

  @impl true
  def handle_event("reorder", params, socket),
    do: {:noreply, update(socket, :steps, &reorder(&1, params))}

  defp steps do
    [
      %{
        depth: 0,
        id: "welcome",
        name: "Welcome message",
        note: "Sent at once"
      },
      %{
        depth: 0,
        id: "papers",
        name: "Ask for the papers",
        note: "After one day"
      },
      %{
        depth: 0,
        id: "call",
        name: "Call the customer",
        note: "After three days"
      },
      %{
        depth: 0,
        id: "contract",
        name: "Send the contract",
        note: "When the papers are in"
      }
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="mx-auto w-full max-w-md">
      <.sortable
        id="steps-rtl"
        label="Steps"
        max_depth={1}
        on_change="reorder"
        target={@myself}
      >
        <:item :for={step <- @steps} value={step.id} label={step.name} depth={step.depth}>
          <p class="truncate font-medium">{step.name}</p>
          <p class="truncate text-xs text-muted-foreground">{step.note}</p>
        </:item>
      </.sortable>
    </div>
    """
  end
end
```

## Kuhusu

```heex
<.sortable id="steps" label="Hatua" on_change="reorder">
  <:item :for={step <- @steps} value={step.id} label={step.name}>{step.name}</:item>
</.sortable>
```

Seva inamiliki mpangilio. Ukiachia, `on_change` inatumwa mara moja, na orodha inabaki kama ulivyoiacha mpaka seva ijibu. Jibu likiwa na mpangilio mwingine, au ule wa zamani, vitu vinateleza kwenda huko. Kwa hiyo unakataa badiliko kwa kutofanya chochote.

```elixir
def handle_event("reorder", params, socket),
  do: {:noreply, update(socket, :steps, &MojaUI.Components.Sortable.reorder(&1, params))}
```

`params` ina `id`, `value` (thamani zote kwa mpangilio mpya), `item` (kilichohamishwa) na `index` (nafasi yake mpya, kuanzia 0). Zinatoka kwenye kivinjari: `reorder/3` inapanga vitu vyako mwenyewe tu, lakini hakikisha mtu huyo anaruhusiwa.

`layout="list"` ni kimoja chini ya kingine, `row` ni kando kwa kando na `grid` ni vigae vinavyoshuka mstari. Weka idadi ya safu wima za `grid` kwa `list_class`, kama `list_class="grid-cols-3"`.

`handle="start"` na `end` zinachora kishikio kwenye kila kitu. Kwa `handle="item"` kitu kizima ndicho kishikio; kwenye skrini ya kugusa baada ya kubonyeza kwa muda mfupi, ili ukurasa uendelee kusogea. Kwa `handle="custom"` weka `sortable_handle` unapotaka.

`indicator="placeholder"` inahamisha nakala iliyofifia, `gap` inaonyesha kisanduku kitupu, na `line` haihamishi kitu mpaka uachie, inachora mstari tu.

Kwa vitu ndani ya vingine, toa orodha moja bapa, kila kimoja na `depth` yake (0 ni juu kabisa), na weka `max_depth`. Kitu kinaenda na vilivyo chini yake. Tukio lina pia `depth` na `parent`, na `reorder/3` inaandika kina kipya.

Badiliko la seva katikati ya uhamisho haliukatishi. Kitu chenyewe kikiondolewa, uhamisho unaisha. Vitu vya stream ya LiveView haviwezi kutolewa hapa.

## Marejeo ya API

### `<.sortable>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya vitu vinatokana nacho. |
| `label` | `string` | `nil` | jina la orodha kwa kisoma skrini. Linahitajika bila `aria-labelledby`. |
| `on_change` | `any` | `nil` | jina la tukio au `%JS{}`; inapokea `id`, `value`, `item` na `index`. |
| `target` | `any` | `nil` | `phx-target` ya `on_change`. |
| `layout` | `"list" \| "row" \| "grid"` | `"list"` | `list`, `row` au `grid`. |
| `handle` | `"start" \| "end" \| "item" \| "custom"` | `"start"` | kishikio mwanzoni (`start`), mwishoni (`end`), kitu kizima (`item`) au chako (`custom`). |
| `indicator` | `"placeholder" \| "gap" \| "line"` | `"placeholder"` | kinachoonyesha mahali papya: `placeholder`, `gap` au `line`. |
| `variant` | `"cards" \| "lines" \| "plain"` | `"cards"` | kila kitu ni kadi (`cards`), kisanduku kimoja chenye mistari (`lines`) au bila mwonekano (`plain`). |
| `size` | `"default" \| "sm"` | `"default"` | `sm` ina nafasi ndogo. |
| `max_depth` | `integer` | `0` | kina cha juu cha vitu ndani ya vingine. 0 ni orodha bapa. |
| `indent` | `integer` | `24` | ngazi moja inaingia ndani kiasi gani, kwa pikseli. |
| `disabled` | `boolean` | `false` | hakuna kinachohamishika; vishikio vinafichwa. |
| `class` | `any` | `nil` | kwenye kifungashio. |
| `list_class` | `any` | `nil` | kwenye orodha, kama `grid-cols-4` au `gap-1`. |
| `item_class` | `any` | `nil` | kwenye kila kitu. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kifungashio. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `item` (Inahitajika) | `value`, `label`, `depth`, `disabled`, `class` | kitu kimoja, chenye `value`, `label`, na ukitaka `depth`, `disabled` na `class`. |
| `empty` |  | kinachoonekana kukiwa hakuna vitu. |

### `<.sortable_handle>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `sortable`. |
| `label` (Inahitajika) | `string` | `—` | jina la kitu. |
| `disabled` | `boolean` | `false` | kishikio hakifanyi kazi. |
| `on_focus` | `boolean` | `false` | kinaonekana kikiwa na fokasi tu, kwenye kona ya kitu. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `button`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` |  | aikoni nyingine badala ya kishikio. |

### `<.move_area>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | kitambulisho cha kifungashio. |
| `indicator` | `"placeholder" \| "gap" \| "line"` | `"placeholder"` | kama kwenye `sortable`. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | orodha zenye sifa za `list_attrs/2` na vitu vyenye `item_attrs/3`. |

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Space`, `Enter` | Kwenye kishikio, inachukua kitu; tena, inakiweka chini |
| `ArrowUp`, `ArrowDown` | Inahamisha kitu juu au chini; kwenye vigae, kwa mstari |
| `ArrowLeft`, `ArrowRight` | Inakihamisha kando; kwa vitu ndani ya vingine, inabadilisha kina |
| `Home`, `End` | Inakipeleka nafasi ya kwanza au ya mwisho |
| `Escape` | Inakirudisha kilipokuwa, hata wakati wa kuburuta |
| `Tab` | Inakirudisha na kuendelea mbele |
