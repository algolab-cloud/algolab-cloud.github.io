# Empty

Cha kuonyesha pale orodha au ukurasa hauna kitu bado: aikoni, kichwa, mstari wa maelezo na kitendo.

```elixir
defmodule MyAppWeb.EmptyInbox do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Empty
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full p-6">
      <.empty class="border">
        <.empty_header>
          <.empty_media variant="icon"><.icon name="inbox" class="size-6" /></.empty_media>
          <.empty_title>Your inbox is empty</.empty_title>
          <.empty_description>
            New messages will show up here. You can also
            <a href="#compose">write the first one</a>.
          </.empty_description>
        </.empty_header>
        <.empty_content>
          <div class="flex flex-wrap justify-center gap-2">
            <.button>Write a message</.button>
            <.button variant="outline">Import messages</.button>
          </div>
        </.empty_content>
      </.empty>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add empty
```

## Matumizi

```heex
<.empty>
  <.empty_header>
    <.empty_title>Hakuna ujumbe</.empty_title>
    <.empty_description>Ujumbe mpya utaonekana hapa.</.empty_description>
  </.empty_header>
</.empty>
```

## Muundo

```text
empty
├─ empty_header
│  ├─ empty_media
│  ├─ empty_title
│  └─ empty_description
└─ empty_content
```

## Ufikikaji

Sema kinachokosekana na cha kufanya.

## Mifano

### Ya mstari

Mpaka wa mistari unaonyesha mahali pa kuweka au kuongeza kitu.

```elixir
defmodule MyAppWeb.EmptyOutline do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Empty
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.empty class="border border-dashed">
        <.empty_header>
          <.empty_media variant="icon"><.icon name="upload" class="size-6" /></.empty_media>
          <.empty_title>No files yet</.empty_title>
          <.empty_description>
            Upload a file to share it with the team.
          </.empty_description>
        </.empty_header>
        <.empty_content>
          <.button variant="outline" size="sm">Upload a file</.button>
        </.empty_content>
      </.empty>
    </div>
    """
  end
end
```

### Na mandharinyuma

Mandhari laini badala ya mpaka.

```elixir
defmodule MyAppWeb.EmptyBackground do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Empty
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.empty class="bg-muted/50">
        <.empty_header>
          <.empty_media variant="icon"><.icon name="bell" class="size-6" /></.empty_media>
          <.empty_title>No notifications</.empty_title>
          <.empty_description>You are up to date.</.empty_description>
        </.empty_header>
        <.empty_content>
          <.button variant="outline" size="sm">Refresh</.button>
        </.empty_content>
      </.empty>
    </div>
    """
  end
end
```

### Na avatar

Mtu ambaye skrini inamhusu.

```elixir
defmodule MyAppWeb.EmptyAvatar do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Empty
  import MyAppWeb.Components.UI.Avatar
  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.empty>
        <.empty_header>
          <.empty_media>
            <.avatar size="lg">
              <.avatar_fallback>{"NK"}</.avatar_fallback>
            </.avatar>
          </.empty_media>
          <.empty_title>Neema is offline</.empty_title>
          <.empty_description>
            Leave a message and they will see it later.
          </.empty_description>
        </.empty_header>
        <.empty_content>
          <.button size="sm">Leave a message</.button>
        </.empty_content>
      </.empty>
    </div>
    """
  end
end
```

### Na kundi la avatar

Mwaliko wa kujaza timu tupu.

```elixir
defmodule MyAppWeb.EmptyAvatarGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Empty
  import MyAppWeb.Components.UI.Avatar
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.empty>
        <.empty_header>
          <.empty_media>
            <.avatar_group>
              <.avatar>
                <.avatar_fallback>{"AJ"}</.avatar_fallback>
              </.avatar>
              <.avatar>
                <.avatar_fallback>{"BM"}</.avatar_fallback>
              </.avatar>
              <.avatar>
                <.avatar_fallback>{"NK"}</.avatar_fallback>
              </.avatar>
            </.avatar_group>
          </.empty_media>
          <.empty_title>No one in this team</.empty_title>
          <.empty_description>
            Invite your colleagues to answer calls with you.
          </.empty_description>
        </.empty_header>
        <.empty_content>
          <.button size="sm"><.icon name="plus" />Invite</.button>
        </.empty_content>
      </.empty>
    </div>
    """
  end
end
```

### Na sehemu ya kutafuta

Tafuta tena bila kuondoka kwenye skrini tupu.

```elixir
defmodule MyAppWeb.EmptyInputGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Empty
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.empty>
        <.empty_header>
          <.empty_media variant="icon"><.icon name="search" class="size-6" /></.empty_media>
          <.empty_title>Page not found</.empty_title>
          <.empty_description>
            Search for what you need instead.
          </.empty_description>
        </.empty_header>
        <.empty_content>
          <.input_group class="sm:w-3/4">
            <.input_group_addon><.icon name="search" /></.input_group_addon>
            <.input_group_input
              aria-label="Search"
              placeholder="Search pages…"
            />
          </.input_group>
        </.empty_content>
      </.empty>
    </div>
    """
  end
end
```

### Hakuna matokeo

Baada ya utafutaji usiopata kitu, na njia ya kurudi.

```elixir
defmodule MyAppWeb.EmptyNoResults do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Empty
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full p-6">
      <.empty class="border">
        <.empty_header>
          <.empty_media variant="icon"><.icon name="search" class="size-6" /></.empty_media>
          <.empty_title>No results found</.empty_title>
          <.empty_description>
            Nothing matches your filters. Try fewer words, or clear them.
          </.empty_description>
        </.empty_header>
        <.empty_content>
          <.button variant="outline">Clear filters</.button>
        </.empty_content>
      </.empty>
    </div>
    """
  end
end
```

### Ndogo inayoingia

Fremu ya vistari, nafasi ndogo, mchoro wa vigae vitatu, na sehemu zinazoingia moja baada ya nyingine.

```elixir
defmodule MyAppWeb.EmptyLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Empty
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-2xl gap-4 sm:grid-cols-2">
      <.empty variant="outline" size="sm" animate>
        <.empty_header>
          <.empty_media variant="stack"><.icon name="file-text" class="size-6" /></.empty_media>
          <.empty_title>No files yet</.empty_title>
          <.empty_description>
            Upload a file to share it with the team.
          </.empty_description>
        </.empty_header>
        <.empty_content>
          <.button variant="outline" size="sm">Upload a file</.button>
        </.empty_content>
      </.empty>
      <.empty variant="muted" size="sm">
        <.empty_header>
          <.empty_media variant="icon"><.icon name="bell" class="size-6" /></.empty_media>
          <.empty_title>No reminders today</.empty_title>
          <.empty_description>
            New ones show up here in the morning.
          </.empty_description>
        </.empty_header>
      </.empty>
    </div>
    """
  end
end
```

### Mwendo chini ya kielekezi

Vigae vilivyo nyuma ya ikoni vinatanuka kielekezi kikiwa juu ya kisanduku.

```elixir
defmodule MyAppWeb.EmptyHover do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Empty
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.empty variant="outline" size="sm">
        <.empty_header>
          <.empty_media variant="stack" hover="spread">
            <.icon name="file-text" class="size-6" />
          </.empty_media>
          <.empty_title>No files yet</.empty_title>
          <.empty_description>
            Upload a file to share it with the team.
          </.empty_description>
        </.empty_header>
        <.empty_content>
          <.button variant="outline" size="sm">Upload a file</.button>
        </.empty_content>
      </.empty>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Maudhui ya katikati yanasomwa kutoka kulia.

```elixir
defmodule MyAppWeb.EmptyRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Empty
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-xl p-6">
      <.empty>
        <.empty_header>
          <.empty_media variant="icon"><.icon name="inbox" class="size-6" /></.empty_media>
          <.empty_title>No messages</.empty_title>
          <.empty_description>New messages show here.</.empty_description>
        </.empty_header>
        <.empty_content>
          <.button size="sm">Write a message</.button>
        </.empty_content>
      </.empty>
    </div>
    """
  end
end
```

## Kuhusu

Maandishi ya HTML tu, hakuna JavaScript. Sehemu za `empty` za shadcn/ui new-york v4: fremu ya mistari ya vipande, kigae cha picha ukipenda, kichwa, mstari wa maelezo na vitendo vinavyomtoa mtu kwenye hali tupu.

```heex
<.empty>
  <.empty_header>
    <.empty_media variant="icon"><.icon name="inbox" class="size-6" /></.empty_media>
    <.empty_title>Hakuna ujumbe bado</.empty_title>
    <.empty_description>Ujumbe mpya utaonekana hapa.</.empty_description>
  </.empty_header>
  <.empty_content>
    <.button>Andika ujumbe</.button>
  </.empty_content>
</.empty>
```

`empty_description` ni mstari chini ya kichwa, yaani `description` ya mpango (CONVENTIONS.md 5.1), unaoandikwa kama maudhui ya sehemu, kama `card_description` na `dialog_description`. Pitisha maandishi kupitia `dgettext`. Viungo ndani yake vimepigiwa mstari.

`empty_media` ina aina mbili: `default` (bila usuli, kwa picha ya kuchora au kikundi cha avatar) na `icon`, kigae cha `size-10` chenye `rounded-lg bg-muted` kinachoipa aikoni ndani yake `size-6`. `icon/1` inachora `size-4` isipoambiwa vinginevyo, jambo ambalo kanuni hiyo haligusi, kwa hiyo mpe aikoni `class="size-6"`. Aikoni peke yake ni mapambo (`aria-hidden`), kwa hiyo kichwa ndicho kinachobeba maana.

`empty_title` ni `div`, kama shadcn, si kichwa cha HTML: ukurasa unaamua kiwango cha kichwa. Kifunike, au weka `role="heading" aria-level="2"` pale kichwa kinapohitajika.

`variant` huipa sehemu fremu: `outline` (vistari, mahali pa kuweka au kuongeza kitu) au `muted` (rangi tulivu). `size="sm"` huchukua nafasi ndogo, kwa kadi au safu wima. Ukiwa na `animate` sehemu zake huingia moja baada ya nyingine inapoonekana mara ya kwanza:

```heex
<.empty variant="outline" size="sm" animate>…</.empty>
```

`empty_media variant="stack"` ni mchoro mdogo: aikoni yako kwenye kigae, na vigae viwili zaidi nyuma yake.

## Marejeo ya API

### `<.empty>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `variant` | `"default" \| "outline" \| "muted"` | `"default"` | fremu ya `empty`: hakuna (`default`), vistari (`outline`), au rangi tulivu (`muted`). |
| `size` | `"default" \| "sm"` | `"default"` | `sm` huchukua nafasi ndogo, kwa kadi au safu wima. |
| `animate` | `boolean` | `false` | sehemu huingia moja baada ya nyingine inapoonekana mara ya kwanza. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengele. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya sehemu. |

### `<.empty_header>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengele. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya sehemu. |

### `<.empty_media>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `variant` | `"default" \| "icon" \| "stack"` | `"default"` | `default` (bila usuli), `icon` (kigae chenye `bg-muted`) au `stack` (vigae vitatu, aikoni ikiwa mbele). |
| `hover` | `"none" \| "spread"` | `"none"` | `none` au `spread`: vigae vya `stack` vinatanuka kielekezi kikiwa kwenye hali tupu. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | aikoni, picha au kikundi cha avatar. |

### `<.empty_title>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengele. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya sehemu. |

### `<.empty_description>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | mstari chini ya kichwa. Viungo ndani yake vimepigiwa mstari. |

### `<.empty_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | vitendo, kama kitufe au kiungo. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Haipati kitovu cha kibodi; vitendo vilivyo ndani yake vinapata.
