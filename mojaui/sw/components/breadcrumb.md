# Breadcrumb

Njia ya kuelekea ukurasa wa sasa: viungo, vitenganishi, nukta tatu kwa ngazi zilizofichwa na ukurasa wa sasa.

```elixir
defmodule MyAppWeb.BreadcrumbBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Breadcrumb

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.breadcrumb>
        <.breadcrumb_list>
          <.breadcrumb_item>
            <.breadcrumb_link href="#">Home</.breadcrumb_link>
          </.breadcrumb_item>
          <.breadcrumb_separator />
          <.breadcrumb_item>
            <.breadcrumb_link href="#">Components</.breadcrumb_link>
          </.breadcrumb_item>
          <.breadcrumb_separator />
          <.breadcrumb_item>
            <.breadcrumb_page>Breadcrumb</.breadcrumb_page>
          </.breadcrumb_item>
        </.breadcrumb_list>
      </.breadcrumb>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add breadcrumb
```

## Matumizi

```heex
<.breadcrumb>
  <.breadcrumb_list>
    <.breadcrumb_item><.breadcrumb_link navigate="/">Mwanzo</.breadcrumb_link></.breadcrumb_item>
    <.breadcrumb_separator />
    <.breadcrumb_item><.breadcrumb_page>Mipangilio</.breadcrumb_page></.breadcrumb_item>
  </.breadcrumb_list>
</.breadcrumb>
```

## Muundo

```text
breadcrumb
└─ breadcrumb_list
   ├─ breadcrumb_item
   │  └─ breadcrumb_link | breadcrumb_page | breadcrumb_ellipsis
   └─ breadcrumb_separator
```

## Ufikikaji

`<nav>` ina jina na ukurasa wa sasa una `aria-current="page"`. Vitenganishi vimefichwa kwa visoma skrini.

## Mifano

### Kitenganishi maalum

Maudhui yoyote yanaweza kutenganisha ngazi.

```elixir
defmodule MyAppWeb.BreadcrumbSeparator do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Breadcrumb
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.breadcrumb>
        <.breadcrumb_list>
          <.breadcrumb_item>
            <.breadcrumb_link href="#">Home</.breadcrumb_link>
          </.breadcrumb_item>
          <.breadcrumb_separator>
            <.icon name="slash" class="rtl:-scale-x-100" />
          </.breadcrumb_separator>
          <.breadcrumb_item>
            <.breadcrumb_link href="#">Components</.breadcrumb_link>
          </.breadcrumb_item>
          <.breadcrumb_separator>
            <.icon name="slash" class="rtl:-scale-x-100" />
          </.breadcrumb_separator>
          <.breadcrumb_item>
            <.breadcrumb_page>Breadcrumb</.breadcrumb_page>
          </.breadcrumb_item>
        </.breadcrumb_list>
      </.breadcrumb>
    </div>
    """
  end
end
```

### Na nukta tatu na menyu

Ngazi zilizoachwa, zinazofunguliwa kutoka menyu.

```elixir
defmodule MyAppWeb.BreadcrumbEllipsis do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Breadcrumb
  import MyAppWeb.Components.UI.DropdownMenu

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.breadcrumb>
        <.breadcrumb_list>
          <.breadcrumb_item>
            <.breadcrumb_link href="#">Home</.breadcrumb_link>
          </.breadcrumb_item>
          <.breadcrumb_separator />
          <.breadcrumb_item>
            <.dropdown_menu id="breadcrumb-levels" class="flex items-center">
              <.dropdown_menu_trigger>
                <button
                  type="button"
                  id="breadcrumb-levels-button"
                  class="flex items-center gap-1 rounded-md hover:text-foreground"
                >
                  <.breadcrumb_ellipsis
                    class="size-4"
                    label="Show hidden levels"
                  />
                </button>
              </.dropdown_menu_trigger>
              <.dropdown_menu_content align="start">
                <.dropdown_menu_item href="#">
                  Documentation
                </.dropdown_menu_item>
                <.dropdown_menu_item href="#">Themes</.dropdown_menu_item>
                <.dropdown_menu_item href="#">GitHub</.dropdown_menu_item>
              </.dropdown_menu_content>
            </.dropdown_menu>
          </.breadcrumb_item>
          <.breadcrumb_separator />
          <.breadcrumb_item>
            <.breadcrumb_link href="#">Components</.breadcrumb_link>
          </.breadcrumb_item>
          <.breadcrumb_separator />
          <.breadcrumb_item>
            <.breadcrumb_page>Breadcrumb</.breadcrumb_page>
          </.breadcrumb_item>
        </.breadcrumb_list>
      </.breadcrumb>
    </div>
    """
  end
end
```

### Na menyu

Ngazi inayofungua menyu ya kurasa zinazolingana nayo.

```elixir
defmodule MyAppWeb.BreadcrumbDropdown do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Breadcrumb
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.breadcrumb>
        <.breadcrumb_list>
          <.breadcrumb_item>
            <.breadcrumb_link href="#">Home</.breadcrumb_link>
          </.breadcrumb_item>
          <.breadcrumb_separator />
          <.breadcrumb_item>
            <.dropdown_menu id="breadcrumb-dropdown-menu">
              <.dropdown_menu_trigger>
                <button
                  type="button"
                  id="breadcrumb-dropdown-button"
                  class="flex items-center gap-1 rounded-md hover:text-foreground"
                >
                  Components <.icon name="chevron-down" class="size-3.5" />
                </button>
              </.dropdown_menu_trigger>
              <.dropdown_menu_content align="start">
                <.dropdown_menu_item href="#">Guides</.dropdown_menu_item>
                <.dropdown_menu_item href="#">Blocks</.dropdown_menu_item>
                <.dropdown_menu_item href="#">Charts</.dropdown_menu_item>
              </.dropdown_menu_content>
            </.dropdown_menu>
          </.breadcrumb_item>
          <.breadcrumb_separator />
          <.breadcrumb_item>
            <.breadcrumb_page>Breadcrumb</.breadcrumb_page>
          </.breadcrumb_item>
        </.breadcrumb_list>
      </.breadcrumb>
    </div>
    """
  end
end
```

### Urambazaji wa LiveView

navigate na patch huhama kati ya LiveView bila kupakia ukurasa wote.

```elixir
defmodule MyAppWeb.BreadcrumbLinkComponent do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Breadcrumb

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.breadcrumb label="Documentation path">
        <.breadcrumb_list>
          <.breadcrumb_item>
            <.breadcrumb_link navigate="/">Home</.breadcrumb_link>
          </.breadcrumb_item>
          <.breadcrumb_separator />
          <.breadcrumb_item>
            <.breadcrumb_link navigate="/components/button">Button</.breadcrumb_link>
          </.breadcrumb_item>
          <.breadcrumb_separator />
          <.breadcrumb_item>
            <.breadcrumb_page>Breadcrumb</.breadcrumb_page>
          </.breadcrumb_item>
        </.breadcrumb_list>
      </.breadcrumb>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Njia inasomwa kutoka kulia na mishale inageuka.

```elixir
defmodule MyAppWeb.BreadcrumbRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Breadcrumb

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="p-6">
      <.breadcrumb>
        <.breadcrumb_list>
          <.breadcrumb_item>
            <.breadcrumb_link href="#">Home</.breadcrumb_link>
          </.breadcrumb_item>
          <.breadcrumb_separator />
          <.breadcrumb_item>
            <.breadcrumb_link href="#">Customers</.breadcrumb_link>
          </.breadcrumb_item>
          <.breadcrumb_separator />
          <.breadcrumb_item>
            <.breadcrumb_page>Details</.breadcrumb_page>
          </.breadcrumb_item>
        </.breadcrumb_list>
      </.breadcrumb>
    </div>
    """
  end
end
```

## Kuhusu

Maandishi ya HTML tu, hakuna JavaScript. Unganisha sehemu kama katika shadcn/ui new-york v4:

```heex
<.breadcrumb>
  <.breadcrumb_list>
    <.breadcrumb_item><.breadcrumb_link navigate="/">Mwanzo</.breadcrumb_link></.breadcrumb_item>
    <.breadcrumb_separator />
    <.breadcrumb_item>
      <.breadcrumb_link navigate="/components">Vijenzi</.breadcrumb_link>
    </.breadcrumb_item>
    <.breadcrumb_separator />
    <.breadcrumb_item><.breadcrumb_page>Njia ya ukurasa</.breadcrumb_page></.breadcrumb_item>
  </.breadcrumb_list>
</.breadcrumb>
```

`<nav>` inaitwa "Njia ya ukurasa" (`label` inabadilisha jina). Ukurasa wa sasa ni `breadcrumb_page`, ambao una `aria-current="page"` na si kiungo cha kufuata. Kitenganishi ni kipengee cha orodha chenye `role="presentation"` na `aria-hidden="true"`; kinachora `chevron-right` ya Lucide (inageuzwa katika ukurasa unaosomwa kutoka kulia kwenda kushoto) usipoweka maudhui yako.

`breadcrumb_ellipsis` inawakilisha ngazi ulizoziacha. Inachora `ellipsis` ya Lucide na neno lililofichwa "Zaidi". Iweke ndani ya kifyatuo cha `dropdown_menu` ili watu wafikie ngazi hizo.

## Marejeo ya API

### `<.breadcrumb>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | jina la `<nav>` kwa teknolojia saidizi. Kawaida ni neno lililotafsiriwa la "Njia ya ukurasa". |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `<nav>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | yaliyomo: `breadcrumb_list`. |

### `<.breadcrumb_list>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `<ol>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | vipengee na vitenganishi. |

### `<.breadcrumb_item>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `<li>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kiungo, ukurasa wa sasa au nukta tatu. |

### `<.breadcrumb_link>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `navigate` | `string` | `nil` | unatoa kiungo kinachohamia LiveView mpya. |
| `patch` | `string` | `nil` | unatoa kiungo kinachosasisha LiveView ya sasa. |
| `href` | `string` | `nil` | unatoa kiungo cha kawaida. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kiungo: `phx-click`, `target`, `aria-*`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maandishi ya kiungo. |

### `<.breadcrumb_page>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `<span>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | jina la ukurasa wa sasa. |

### `<.breadcrumb_separator>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `<li>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` |  | kitenganishi chako. Bila maudhui kinachora `chevron-right`. |

### `<.breadcrumb_ellipsis>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | maandishi yaliyofichwa. Kawaida ni neno lililotafsiriwa la "Zaidi". |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `<span>`. |

## Kibodi

Mtindo: Breadcrumb

| Kitufe | Kitendo |
| --- | --- |
| `Tab` | Huhamia kiungo kinachofuata kwenye njia. Ukurasa wa sasa hauna kitovu |
| `Enter` | Hufuata kiungo chenye kitovu |
