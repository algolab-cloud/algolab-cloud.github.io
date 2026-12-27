# Card

Uso wenye mpaka, na kichwa, jina, maelezo, kitendo, maudhui na kijachini.

```elixir
defmodule MyAppWeb.CardBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Card

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex p-6">
      <.card class="w-full max-w-sm">
        <.card_header>
          <.card_title>Balance</.card_title>
          <.card_description>
            Outstanding on the main account
          </.card_description>
        </.card_header>
        <.card_content>
          <p class="text-2xl font-semibold tabular-nums">{"TZS 1,240,000"}</p>
        </.card_content>
        <.card_footer class="gap-2">
          <.button>Pay now</.button>
          <.button variant="outline">Statement</.button>
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add card
```

## Matumizi

```heex
<.card>
  <.card_header>
    <.card_title>Salio</.card_title>
    <.card_description>Deni kwenye akaunti</.card_description>
  </.card_header>
  <.card_content>TZS 1,240,000</.card_content>
</.card>
```

## Muundo

```text
card
├─ card_header
│  ├─ card_title
│  ├─ card_description
│  └─ card_action
├─ card_content
└─ card_footer
```

Tumia sehemu unazohitaji tu.

## Ufikikaji

Kichwa ni `div`. Kikiwa ni kichwa cha ukurasa, ongeza `role="heading"` na `aria-level`.

## Mifano

### Na kitendo

card_action hukaa mwishoni mwa kichwa.

```elixir
defmodule MyAppWeb.CardAction do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Card

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full justify-center p-6">
      <.card class="w-full max-w-sm">
        <.card_header class="border-b">
          <.card_title>Team members</.card_title>
          <.card_description>
            Three people can edit this account.
          </.card_description>
          <.card_action>
            <.button variant="link">Invite</.button>
          </.card_action>
        </.card_header>
        <.card_content class="grid gap-2 text-sm">
          <p>{"Amina Juma"}</p>
          <p>{"Baraka Mushi"}</p>
          <p>{"Neema Kileo"}</p>
        </.card_content>
        <.card_footer class="border-t">
          <p class="text-sm text-muted-foreground">
            Updated today
          </p>
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

### Na picha

Picha juu ya kadi, hadi ukingoni.

```elixir
defmodule MyAppWeb.CardImage do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Badge

  # A small landscape drawn here, so the example needs no network.
  defp scene do
    svg =
      ~s|<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 160 90">| <>
        ~s|<rect width="160" height="90" fill="hsl(205 40% 82%)"/>| <>
        ~s|<circle cx="122" cy="24" r="12" fill="hsl(45 80% 85%)"/>| <>
        ~s|<path d="M0 90 48 36l34 36 24-22 54 40z" fill="hsl(150 25% 38%)"/></svg>|

    "data:image/svg+xml," <> URI.encode(svg, &URI.char_unreserved?/1)
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-6">
      <.card class="w-full max-w-sm overflow-hidden pt-0">
        <img src={scene()} alt="" class="aspect-video w-full object-cover" />
        <.card_header>
          <.card_title>Field visit</.card_title>
          <.card_description>
            Saturday, 9:00, at the north site.
          </.card_description>
          <.card_action>
            <.badge variant="secondary">New</.badge>
          </.card_action>
        </.card_header>
        <.card_footer>
          <.button class="w-full">Join the visit</.button>
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

### Kadi ndogo

Nafasi ndogo na kichwa kidogo, kwa ukurasa wenye kadi nyingi.

```elixir
defmodule MyAppWeb.CardSize do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Card

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full justify-center p-6">
      <.card size="sm" class="w-full max-w-xs">
        <.card_header>
          <.card_title>Small card</.card_title>
          <.card_description>
            The same parts, closer together.
          </.card_description>
        </.card_header>
        <.card_content class="text-sm">
          Use it where several cards share a row.
        </.card_content>
        <.card_footer>
          <.button variant="outline" size="sm" class="w-full">Open</.button>
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

### Nafasi

Kigezo kimoja hubadili nafasi ya juu, kati na kando ya sehemu.

```elixir
defmodule MyAppWeb.CardSpacing do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full justify-center p-6">
      <.card class="w-full max-w-xs [--card-spacing:0.75rem]">
        <.card_header>
          <.card_title>Compact card</.card_title>
          <.card_description>Less space, more rows.</.card_description>
        </.card_header>
        <.card_content class="grid gap-1 text-sm">
          <p class="flex justify-between">
            <span>Open calls</span><span class="tabular-nums">12</span>
          </p>
          <p class="flex justify-between">
            <span>Missed calls</span><span class="tabular-nums">3</span>
          </p>
        </.card_content>
      </.card>
    </div>
    """
  end
end
```

### Maudhui tu

Kadi yenye maudhui tu.

```elixir
defmodule MyAppWeb.CardPlain do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap gap-4 p-6">
      <.card class="w-56">
        <.card_content>
          <p class="text-sm text-muted-foreground">Sales today</p>
          <p class="text-2xl font-semibold tabular-nums">128</p>
        </.card_content>
      </.card>
      <.card class="w-56">
        <.card_content>
          <p class="text-sm text-muted-foreground">Open invoices</p>
          <p class="text-2xl font-semibold tabular-nums">14</p>
        </.card_content>
      </.card>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Kitendo cha kichwa kinahamia kushoto.

```elixir
defmodule MyAppWeb.CardRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="flex w-full justify-center p-6">
      <.card class="w-full max-w-sm">
        <.card_header>
          <.card_title>Balance</.card_title>
          <.card_description>Owed on the account</.card_description>
          <.card_action>
            <.button variant="link">Details</.button>
          </.card_action>
        </.card_header>
        <.card_content class="text-2xl font-semibold">{"TZS 1,240,000"}</.card_content>
      </.card>
    </div>
    """
  end
end
```

## Kuhusu

HTML tu, hakuna JavaScript. Sehemu saba, kama shadcn/ui new-york v4: `card/1`, `card_header/1`, `card_title/1`, `card_description/1`, `card_action/1`, `card_content/1` na `card_footer/1`. Tumia unazohitaji.

```heex
<.card class="w-96">
  <.card_header>
    <.card_title>Salio</.card_title>
    <.card_description>Kinachodaiwa kwenye akaunti</.card_description>
    <.card_action><.button variant="link">Maelezo</.button></.card_action>
  </.card_header>
  <.card_content>TZS 1,240,000</.card_content>
  <.card_footer class="gap-2">
    <.button>Lipa</.button>
    <.button variant="outline">Taarifa ya akaunti</.button>
  </.card_footer>
</.card>
```

`card_action` iko mwishoni mwa kichwa, kando ya jina na maelezo. Kadi ina `rounded-xl`, mpaka na `shadow-sm`; kigezo kimoja, `--card-spacing`, ndicho nafasi ya juu, chini, kati na kando ya sehemu: 1.5rem, au 1rem kwa `size="sm"`. Weka yako kwa `class="[--card-spacing:1.25rem]"`. Sehemu unayoongeza mwenyewe hujipanga kwa `px-(--card-spacing)`.

Kichwa cha kadi ni `div`, kama kwenye shadcn. Pale ngazi ya kichwa inapohitajika kwa ukurasa, ipe: `<.card_title role="heading" aria-level="2">`.

## Marejeo ya API

### `<.card>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `size` | `"default" \| "sm"` | `"default"` | `sm` ina nafasi ndogo na kichwa kidogo, kwa ukurasa wenye kadi nyingi. Kwenye `card` tu. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. Inatumika kwenye kila sehemu. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengele cha sehemu hiyo. Inatumika kwenye kila sehemu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya sehemu hiyo. |

### `<.card_header>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. Inatumika kwenye kila sehemu. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengele cha sehemu hiyo. Inatumika kwenye kila sehemu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya sehemu hiyo. |

### `<.card_title>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. Inatumika kwenye kila sehemu. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengele cha sehemu hiyo. Inatumika kwenye kila sehemu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya sehemu hiyo. |

### `<.card_description>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. Inatumika kwenye kila sehemu. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengele cha sehemu hiyo. Inatumika kwenye kila sehemu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya sehemu hiyo. |

### `<.card_action>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. Inatumika kwenye kila sehemu. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengele cha sehemu hiyo. Inatumika kwenye kila sehemu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya sehemu hiyo. |

### `<.card_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. Inatumika kwenye kila sehemu. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengele cha sehemu hiyo. Inatumika kwenye kila sehemu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya sehemu hiyo. |

### `<.card_footer>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. Inatumika kwenye kila sehemu. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengele cha sehemu hiyo. Inatumika kwenye kila sehemu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya sehemu hiyo. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Haipati kitovu cha kibodi.
