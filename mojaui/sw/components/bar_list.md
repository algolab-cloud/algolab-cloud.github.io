# Bar List

Orodha ya paa za mlalo zilizopangwa kwa cheo, zenye thamani na sehemu ya kila safu, wazi kwa kawaida.

```elixir
defmodule MyAppWeb.BarListBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.BarList

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.bar_list
        id={"#{@id}-list"}
        title="Who answered today"
        note="Calls"
        items={[
          %{label: "AI assistant", value: 42, tone: "primary"},
          %{label: "Neema Mushi", value: 31},
          %{label: "Juma Salim", value: 18},
          %{label: "Asha Komba", value: 9}
        ]}
      />
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add bar_list
```

## Matumizi

```heex
<.bar_list
  id="channels"
  title="Simu kwa njia"
  items={[%{label: "Simu", value: 18}, %{label: "Wavuti", value: 7}]}
/>
```

Kila kipengee kinachukua `:label`, `:value`, na kwa hiari `:display` na `:tone`.

## Ufikikaji

Kichwa kinaipa orodha jina na kila mstari una thamani na sehemu yake kama maandishi; pau ni mapambo.

## Bar list au chati

Tumia `bar_list` kupanga vitu vichache vyenye majina. Tumia `chart` kwa mwenendo wa muda.

## Mifano

### Yenye fremu, thamani za maandishi

Orodha yenye mpaka ambayo thamani zake zimeandikwa kama pesa.

```elixir
defmodule MyAppWeb.BarListFramed do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.BarList

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.bar_list
        id={"#{@id}-list"}
        framed
        title="Revenue by line"
        items={[
          %{label: "Support", value: 1_200_000, display: "TZS 1.2M"},
          %{label: "Sales", value: 800_000, display: "TZS 0.8M"},
          %{label: "Billing", value: 300_000, display: "TZS 0.3M"}
        ]}
      />
    </div>
    """
  end
end
```

### Imesasishwa na seva

Kila bonyezo huongeza simu kwenye seva, na pau zinahamia sehemu zake mpya.

```elixir
defmodule MyAppWeb.BarListLive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.BarList
  import MyAppWeb.Components.UI.Button

  def mount(socket), do: {:ok, assign(socket, tick: 0, phone: 18)}

  def handle_event("call", _params, socket), do: {:noreply, update(socket, :phone, &(&1 + 1))}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-xl flex-col gap-4 p-6">
      <.bar_list
        id="bar-list-live"
        title="Calls by channel"
        items={[
          %{label: "Phone", value: @phone, tone: "chart-1"},
          %{label: "App", value: 12, tone: "chart-2"},
          %{label: "Web", value: 7, tone: "chart-3"}
        ]}
      />
      <.button variant="outline" size="sm" class="self-start" phx-click="call" phx-target={@myself}>
        Add a phone call
      </.button>
    </div>
    """
  end
end
```

### Hakuna data

Kinachoonekana wakati hakuna cha kupanga.

```elixir
defmodule MyAppWeb.BarListEmpty do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.BarList

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.bar_list id={"#{@id}-list"} title="Call topics" items={[]} />
    </div>
    """
  end
end
```

### Mwendo chini ya kielekezi

Pau nyingine zinafifia unaposoma moja.

```elixir
defmodule MyAppWeb.BarListHover do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.BarList

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.bar_list
        id={"#{@id}-list"}
        hover="dim"
        title="Who answered today"
        note="Calls"
        items={[
          %{label: "AI assistant", value: 42, tone: "primary"},
          %{label: "Neema Mushi", value: 31},
          %{label: "Juma Salim", value: 18},
          %{label: "Asha Komba", value: 9}
        ]}
      />
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Pau zinaanzia kulia.

```elixir
defmodule MyAppWeb.BarListRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.BarList

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-xl p-6">
      <.bar_list
        id="bar-list-rtl"
        title="Top pages"
        items={[
          %{label: "Prices", value: 120},
          %{label: "Contact", value: 74},
          %{label: "Help", value: 33}
        ]}
      />
    </div>
    """
  end
end
```

## Kuhusu

HTML tu, hakuna JavaScript. Wazi kwa kawaida (bila fremu); `framed` huchora mpaka. Njia ni `rounded-full`, nambari ni za upana sawa, na paa pana zaidi ni thamani kubwa zaidi.

```heex
<.bar_list
  id="who-answered"
  title="Nani alipokea leo"
  note="Simu"
  items={[
    %{label: "Neema Mushi", value: 3},
    %{label: "Msaidizi wa AI", value: 5, tone: "primary", display: "simu 5"}
  ]}
/>
```

Kila kipengele ni ramani yenye `:label` na `:value` (nambari), na hiari `:display` (thamani kama maandishi, mfano "TZS 1.2M") na `:tone` (`"chart-1"` hadi `"chart-5"`, au `"primary"`). Sehemu ni sehemu ya thamani katika jumla ya thamani zote. Bila vipengele, `empty` huonyeshwa badala ya orodha.

`title` ni kichwa na pia jina la orodha kwa teknolojia saidizi. Paa ni pambo: thamani na sehemu ziko kwenye maandishi kando yake.

`hover="dim"` hufifisha pau nyingine kielekezi kikiwa kwenye mstari. Maneno yanabaki kama yalivyo.

## Marejeo ya API

### `<.bar_list>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `title` (Inahitajika) | `string` | `—` | The heading, also the list's accessible name. |
| `note` | `string` | `nil` | Text at the end of the heading, such as the unit. |
| `items` (Inahitajika) | `list` | `—` | Maps of `:label`, `:value`, and optionally `:display` and `:tone`. |
| `show_share` | `boolean` | `true` | Show each row's share of the total. |
| `framed` | `boolean` | `false` | Draw a border around the list. |
| `empty` | `string` | `nil` | Shown when there are no items. Defaults to "No data". |
| `class` | `any` | `nil` |  |
| `animate` | `boolean` | `false` | pau zinajaa kutoka mwanzo orodha inapoonekana mara ya kwanza. |
| `hover` | `"none" \| "dim"` | `"none"` | `none` au `dim`: pau nyingine zinafifia kielekezi kikiwa kwenye mstari. |
| `rest` | `global` | `—` |  |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Hakuna chochote hapa kinachopata kitovu.
