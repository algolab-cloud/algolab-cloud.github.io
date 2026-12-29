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

### Kutoka kwenye orodha, imekunjwa

Katikati ya njia ndefu hukunjwa. Bonyeza nukta na inafunguka hapo hapo.

```elixir
defmodule MyAppWeb.BreadcrumbTrail do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Breadcrumb

  defp items do
    [
      %{label: "Home", href: "#home"},
      %{label: "Reports", href: "#reports"},
      %{label: "Sales", href: "#sales"},
      %{label: "Northern region", href: "#north"},
      %{label: "Orders by month"}
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid gap-6">
      <.breadcrumb_trail id={"#{@id}-long"} max={3} items={items()} />
      <.breadcrumb_trail
        id={"#{@id}-short"}
        label="Reports"
        separator="slash"
        items={Enum.take(items(), 3)}
      />
    </div>
    """
  end
end
```

### Alama nyingine

Mkwaju, nukta au mshale kati ya ngazi.

```elixir
defmodule MyAppWeb.BreadcrumbSeparators do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Breadcrumb

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid gap-4">
      <.breadcrumb
        :for={{variant, n} <- Enum.with_index(["slash", "dot", "arrow"], 1)}
        label={gettext("Path %{n}", n: n)}
      >
        <.breadcrumb_list>
          <.breadcrumb_item>
            <.breadcrumb_link href="#home">Home</.breadcrumb_link>
          </.breadcrumb_item>
          <.breadcrumb_separator variant={variant} />
          <.breadcrumb_item>
            <.breadcrumb_link href="#reports">Reports</.breadcrumb_link>
          </.breadcrumb_item>
          <.breadcrumb_separator variant={variant} />
          <.breadcrumb_item>
            <.breadcrumb_page>Sales</.breadcrumb_page>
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

`variant` kwenye kitenganishi huchagua alama nyingine: `slash`, `dot` au `arrow`.

### Kutoka kwenye orodha

`breadcrumb_trail` huchora njia nzima kutoka kwenye orodha, na hukunja katikati ya njia ndefu. Kubonyeza nukta tatu hufungua ngazi zilizoachwa na kuweka kitovu kwenye ya kwanza yake, bila kwenda kwenye seva:

```heex
<.breadcrumb_trail
  id="njia"
  max={4}
  items={[
    %{label: "Mwanzo", navigate: "/"},
    %{label: "Ripoti", navigate: "/reports"},
    %{label: "Mauzo"}
  ]}
/>
```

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
| `variant` | `"chevron" \| "slash" \| "dot" \| "arrow"` | `"chevron"` | alama pasipo maudhui: `chevron` (kawaida), `slash`, `dot` au `arrow`. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `<li>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` |  | kitenganishi chako. Bila maudhui kinachora `chevron-right`. |

### `<.breadcrumb_trail>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | inahitajika: nukta tatu na ngazi zilizofichwa hupatikana kwa kitambulisho hiki. |
| `items` (Inahitajika) | `list` | `—` | orodha ya ramani zenye `label` na `navigate`, `patch` au `href`. Ya mwisho ni ukurasa wa sasa. |
| `max` | `integer` | `4` | ngazi ngapi zionekane kwa wingi, pamoja na ya kwanza. Angalau 2. |
| `separator` | `"chevron" \| "slash" \| "dot" \| "arrow"` | `"chevron"` | alama kati ya ngazi mbili: `chevron`, `slash`, `dot` au `arrow`. |
| `label` | `string` | `nil` | jina la `<nav>` kwa teknolojia saidizi. Kawaida ni "Njia ya ukurasa". |
| `expand_label` | `string` | `nil` | jina la kitufe cha nukta tatu. Kawaida ni "Onyesha njia nzima". |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `<nav>`. |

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
| `Enter` | Hufuata kiungo chenye kitovu. Kwenye nukta tatu za `breadcrumb_trail`, hufungua ngazi zilizofichwa |
| `Space` | Kwenye nukta tatu za `breadcrumb_trail`, hufungua ngazi zilizofichwa |
