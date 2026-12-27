# Data List

Orodha ya rekodi zilizopangwa kwa skrini nyembamba, yenye kichwa, thamani, jozi za ukweli na sehemu ya chini.

```elixir
defmodule MyAppWeb.DataListBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DataList

  def render(assigns) do
    ~H"""
    <div id={@id} class="max-w-md p-6">
      <.data_list id="list-boxed">
        <.data_list_item
          title="INV-1042"
          value="TZS 120,000"
          sub="2 Dec"
          patch="?id=1042"
          current
        >
          <:meta label="Customer">{"Asha"}</:meta>
          <:meta label="Channel">{"M-Pesa"}</:meta>
          <:footer_start>Paid</:footer_start>
          <:footer_end>10:42</:footer_end>
        </.data_list_item>
        <.data_list_item
          title="INV-1041"
          value="TZS 45,000"
          sub="1 Dec"
          patch="?id=1041"
        >
          <:meta label="Customer">{"Juma"}</:meta>
          <:footer_end>16:05</:footer_end>
        </.data_list_item>
      </.data_list>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add data_list
```

## Matumizi

```heex
<.data_list id="calls">
  <.data_list_item title="Neema Kileo" value="2:14" />
</.data_list>
```

Kila kipengee kinachukua kichwa, thamani, `sub`, `:meta` na sehemu za chini.

## Muundo

```text
data_list
└─ data_list_item
```

## Ufikikaji

Kwa `navigate` au `patch` kichwa ni kiungo; mstari uliofunguliwa unawekwa `current`.

## Data list au data table

Tumia `data_list` kwa rekodi zinazosomwa moja moja, na `data_table` kulinganisha safu.

## Mifano

### Kumbukumbu ya simu

Nani alipiga, ilichukua muda gani na ikawaje.

```elixir
defmodule MyAppWeb.DataListCalls do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DataList
  import MyAppWeb.Components.UI.Badge

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md p-6">
      <.data_list id="data-list-calls">
        <.data_list_item
          title="Neema Kileo"
          value="2:14"
          sub="10 minutes ago"
        >
          <:meta label="Branch">Central</:meta>
          <:footer_start>
            <.badge variant="secondary">Answered</.badge>
          </:footer_start>
          <:footer_end>09:12</:footer_end>
        </.data_list_item>
        <.data_list_item
          title="+255 700 000 000"
          value="0:00"
          sub="1 hour ago"
        >
          <:meta label="Branch">North</:meta>
          <:footer_start>
            <.badge variant="destructive">Missed</.badge>
          </:footer_start>
          <:footer_end>08:20</:footer_end>
        </.data_list_item>
      </.data_list>
    </div>
    """
  end
end
```

### Wazi, bila fremu

Orodha ileile bila fremu.

```elixir
defmodule MyAppWeb.DataListOpen do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DataList

  def render(assigns) do
    ~H"""
    <div id={@id} class="max-w-md p-6">
      <.data_list id="list-open" framed={false}>
        <.data_list_item
          title="INV-1042"
          value="TZS 120,000"
          sub="2 Dec"
          patch="?id=1042"
        >
          <:meta label="Customer">{"Asha"}</:meta>
        </.data_list_item>
        <.data_list_item title="INV-1041" value="TZS 45,000" sub="1 Dec">
          <:meta label="Customer">{"Juma"}</:meta>
        </.data_list_item>
      </.data_list>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Majina yanaanzia kulia na thamani zinaishia kushoto.

```elixir
defmodule MyAppWeb.DataListRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DataList
  import MyAppWeb.Components.UI.Badge

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-md p-6">
      <.data_list id="data-list-rtl">
        <.data_list_item
          title="Neema Kileo"
          value="2:14"
          sub="10 minutes ago"
        >
          <:meta label="Branch">Central</:meta>
          <:footer_start>
            <.badge variant="secondary">Answered</.badge>
          </:footer_start>
          <:footer_end>09:12</:footer_end>
        </.data_list_item>
        <.data_list_item
          title="+255 700 000 000"
          value="0:00"
          sub="1 hour ago"
        >
          <:meta label="Branch">North</:meta>
          <:footer_start>
            <.badge variant="destructive">Missed</.badge>
          </:footer_start>
          <:footer_end>08:20</:footer_end>
        </.data_list_item>
      </.data_list>
    </div>
    """
  end
end
```

## Kuhusu

Maandishi ya HTML tu. Haijifichi yenyewe: iunganishe na `table`, ipe orodha `class="md:hidden"` na jedwali `max-md:hidden`. Kila kipengee kina jina na thamani mwishoni, mstari mdogo, jozi za `:meta` kwa safu mbili, sehemu ya chini yenye upande wa mwanzo na wa mwisho, na `:body` ya upana kamili. Kipengee chenye `navigate`, `patch` au `href` kina kiungo kwenye jina kinachofunika kipengee chote.

`framed` (kawaida `true`) huchora mpaka na pembe za `rounded-xl`; kwa `framed={false}` kuna mistari tu kati ya vipengee. Kwa orodha tupu, onyesha `empty`.

## Marejeo ya API

### `<.data_list>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `framed` | `boolean` | `true` | huchora mpaka. `false` ni wazi. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `<ul>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | `data_list_item`. |

### `<.data_list_item>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `title` (Inahitajika) | `string` | `—` | jina. |
| `value` | `string` | `nil` | huonyeshwa mwisho wa mstari wa jina. |
| `sub` | `string` | `nil` | mstari mdogo chini ya jina. |
| `current` | `boolean` | `false` | rekodi iliyochaguliwa. Huweka `aria-current`. |
| `navigate` | `string` | `nil` | jina linaunganisha na LiveView mpya. |
| `patch` | `string` | `nil` | jina linasasisha LiveView ya sasa. |
| `href` | `string` | `nil` | jina ni kiungo cha kawaida. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `<li>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `meta` | `label` | jina (`label`) na thamani, mbili kwa safu. |
| `footer_start` |  | upande wa mwanzo wa sehemu ya chini. |
| `footer_end` |  | upande wa mwisho wa sehemu ya chini. |
| `body` |  | yaliyomo ya upana kamili chini ya sehemu ya chini. |

## Kibodi

Mtindo: hakuna

Hakuna vitufe vyake. `Tab` huhama kati ya viungo vya vipengee.
