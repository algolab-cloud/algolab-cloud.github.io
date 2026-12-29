# Pagination

Viungo vya kurasa za orodha, vyenye kilichotangulia, kinachofuata, ukurasa wa sasa na nukta tatu.

```elixir
defmodule MyAppWeb.PaginationEllipsis do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Pagination

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.pagination>
        <.pagination_content>
          <.pagination_item><.pagination_previous href="#" /></.pagination_item>
          <.pagination_item><.pagination_link href="#">1</.pagination_link></.pagination_item>
          <.pagination_item><.pagination_ellipsis /></.pagination_item>
          <.pagination_item><.pagination_link href="#">4</.pagination_link></.pagination_item>
          <.pagination_item>
            <.pagination_link href="#" current>5</.pagination_link>
          </.pagination_item>
          <.pagination_item><.pagination_link href="#">6</.pagination_link></.pagination_item>
          <.pagination_item><.pagination_ellipsis /></.pagination_item>
          <.pagination_item><.pagination_link href="#">10</.pagination_link></.pagination_item>
          <.pagination_item><.pagination_next href="#" /></.pagination_item>
        </.pagination_content>
      </.pagination>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add pagination
```

## Matumizi

Viungo vinapokea `patch`, `navigate` au `href`, ili ukurasa uweze kukaa kwenye anwani.

```heex
<.pagination>
  <.pagination_content>
    <.pagination_item><.pagination_previous patch="?page=1" /></.pagination_item>
    <.pagination_item><.pagination_link patch="?page=2" current>2</.pagination_link></.pagination_item>
    <.pagination_item><.pagination_next patch="?page=3" /></.pagination_item>
  </.pagination_content>
</.pagination>
```

## Muundo

```text
pagination
└── pagination_content
    └── pagination_item
        ├── pagination_previous / pagination_next
        ├── pagination_link
        └── pagination_ellipsis
```

## Mifano

### Msingi

Iliyotangulia, namba za kurasa na inayofuata.

```elixir
defmodule MyAppWeb.PaginationBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Pagination

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.pagination>
        <.pagination_content>
          <.pagination_item><.pagination_previous href="#" /></.pagination_item>
          <.pagination_item><.pagination_link href="#">1</.pagination_link></.pagination_item>
          <.pagination_item>
            <.pagination_link href="#" current>2</.pagination_link>
          </.pagination_item>
          <.pagination_item><.pagination_link href="#">3</.pagination_link></.pagination_item>
          <.pagination_item><.pagination_next href="#" /></.pagination_item>
        </.pagination_content>
      </.pagination>
    </div>
    """
  end
end
```

### Rahisi

Namba tu.

```elixir
defmodule MyAppWeb.PaginationSimple do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Pagination

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.pagination>
        <.pagination_content>
          <.pagination_item :for={n <- 1..5}>
            <.pagination_link href={"#page-#{n}"} current={n == 2}>{n}</.pagination_link>
          </.pagination_item>
        </.pagination_content>
      </.pagination>
    </div>
    """
  end
end
```

### Mishale na safu kwa ukurasa

Kwa jedwali: safu ngapi za kuonyesha, na mishale tu.

```elixir
defmodule MyAppWeb.PaginationIconsOnly do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.NativeSelect
  import MyAppWeb.Components.UI.Pagination

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md items-center justify-between gap-4">
      <label class="flex items-center gap-2 text-sm">
        Rows per page
        <.native_select
          id={"#{@id}-rows"}
          name="rows"
          size="sm"
          options={[10, 25, 50]}
          wrapper_class="w-20"
        />
      </label>
      <.pagination class="mx-0 w-auto">
        <.pagination_content>
          <.pagination_item>
            <.pagination_link
              href="#previous"
              size="icon"
              aria-label="Previous page"
            ><.icon name="chevron-left" class="rtl:rotate-180" /></.pagination_link>
          </.pagination_item>
          <.pagination_item>
            <.pagination_link href="#next" size="icon" aria-label="Next page"><.icon
              name="chevron-right"
              class="rtl:rotate-180"
            /></.pagination_link>
          </.pagination_item>
        </.pagination_content>
      </.pagination>
    </div>
    """
  end
end
```

### Ukurasa wa kwanza na wa mwisho

Kwenye ukurasa wa kwanza na wa mwisho mshale mmoja umezimwa.

```elixir
defmodule MyAppWeb.PaginationDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Pagination

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col gap-6 p-6">
      <.pagination id="first-page" label="First page">
        <.pagination_content>
          <.pagination_item><.pagination_previous disabled /></.pagination_item>
          <.pagination_item>
            <.pagination_link href="#" current>1</.pagination_link>
          </.pagination_item>
          <.pagination_item><.pagination_link href="#">2</.pagination_link></.pagination_item>
          <.pagination_item><.pagination_link href="#">3</.pagination_link></.pagination_item>
          <.pagination_item><.pagination_next href="#" /></.pagination_item>
        </.pagination_content>
      </.pagination>
      <.pagination id="last-page" label="Last page">
        <.pagination_content>
          <.pagination_item><.pagination_previous href="#" /></.pagination_item>
          <.pagination_item><.pagination_link href="#">8</.pagination_link></.pagination_item>
          <.pagination_item><.pagination_link href="#">9</.pagination_link></.pagination_item>
          <.pagination_item>
            <.pagination_link href="#" current>10</.pagination_link>
          </.pagination_item>
          <.pagination_item><.pagination_next disabled /></.pagination_item>
        </.pagination_content>
      </.pagination>
    </div>
    """
  end
end
```

### Unaoendeshwa na URL

Namba ya ukurasa ipo kwenye anwani na viungo vinafanya patch ya LiveView.

```elixir
defmodule MyAppWeb.PaginationPatch do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Pagination

  @total 10

  # The page lives in the URL: `?page=3`. The links `patch`, the LiveView gets
  # the new query and passes it down as `query`, and no page reloads.
  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)
    query = socket.assigns[:query] || %{}
    {:ok, assign(socket, query: query, page: page(query["page"]))}
  end

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :total, @total)

    ~H"""
    <div id={@id} class="flex flex-col gap-4 p-6">
      <p id="patch-status" class="text-center text-sm text-muted-foreground" aria-live="polite">
        {gettext("Page %{page} of %{total}", page: @page, total: @total)}
      </p>
      <.pagination>
        <.pagination_content>
          <.pagination_item>
            <.pagination_previous patch={url(@query, @page - 1)} disabled={@page <= 1} />
          </.pagination_item>
          <.pagination_item :for={entry <- window(@page, @total)}>
            <.pagination_ellipsis :if={entry == :gap} />
            <.pagination_link
              :if={entry != :gap}
              patch={url(@query, entry)}
              current={entry == @page}
            >
              {entry}
            </.pagination_link>
          </.pagination_item>
          <.pagination_item>
            <.pagination_next patch={url(@query, @page + 1)} disabled={@page >= @total} />
          </.pagination_item>
        </.pagination_content>
      </.pagination>
    </div>
    """
  end

  defp page(value) do
    case Integer.parse(to_string(value)) do
      {n, ""} when n in 1..@total -> n
      _ -> 1
    end
  end

  # The first and last page, the current one and its neighbours, and a gap
  # wherever pages are left out.
  defp window(page, total) do
    pages =
      [1, page - 1, page, page + 1, total]
      |> Enum.filter(&(&1 in 1..total))
      |> Enum.uniq()
      |> Enum.sort()

    pages
    |> Enum.chunk_every(2, 1)
    |> Enum.flat_map(fn
      [a, b] when b - a > 2 -> [a, :gap]
      [a, b] when b - a == 2 -> [a, a + 1]
      [a, _] -> [a]
      [a] -> [a]
    end)
  end

  # A query-only link: it keeps the theme and the language of the page.
  defp url(query, page) do
    "?" <> URI.encode_query(Map.put(Map.take(query, ~w(theme locale)), "page", page))
  end
end
```

### Kutoka kwenye idadi ya kurasa

Kijenzi kinaamua kurasa za kuonyesha. Mishale inabaki mahali pake.

```elixir
defmodule MyAppWeb.PaginationPages do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Pagination

  @impl true
  def mount(socket), do: {:ok, assign(socket, page: 4, step: 2)}

  @impl true
  def handle_event("page", %{"page" => page}, socket),
    do: {:noreply, assign(socket, :page, String.to_integer(page))}

  def handle_event("step", %{"page" => page}, socket),
    do: {:noreply, assign(socket, :step, String.to_integer(page))}

  defp look("numbers"), do: "numbers"
  defp look("segmented"), do: "in a tray"
  defp look("compact"), do: "short"
  defp look("dots"), do: "dots"

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full justify-items-center gap-6">
      <.pagination
        :for={variant <- ["numbers", "segmented", "compact"]}
        id={"#{@id}-#{variant}"}
        label={gettext("Pages, %{look}", look: look(variant))}
      >
        <.pagination_pages
          page={@page}
          count={12}
          variant={variant}
          size="sm"
          on_page="page"
          target={@myself}
        />
      </.pagination>
      <.pagination
        id={"#{@id}-dots"}
        label={gettext("Pages, %{look}", look: look("dots"))}
      >
        <.pagination_pages
          page={@step}
          count={5}
          variant="dots"
          on_page="step"
          target={@myself}
        />
      </.pagination>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Iliyotangulia inakaa kulia na mishale inageuka.

```elixir
defmodule MyAppWeb.PaginationRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Pagination

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar">
      <.pagination label="الصفحات">
        <.pagination_content>
          <.pagination_item>
            <.pagination_previous href="#previous" label="السابق" />
          </.pagination_item>
          <.pagination_item :for={n <- 1..3}>
            <.pagination_link href={"#page-#{n}"} current={n == 1}>{n}</.pagination_link>
          </.pagination_item>
          <.pagination_item><.pagination_next href="#next" label="التالي" /></.pagination_item>
        </.pagination_content>
      </.pagination>
    </div>
    """
  end
end
```

## Kuhusu

Maandishi ya HTML tu, hakuna JavaScript. Sehemu ni za shadcn/ui new-york v4, na kiungo cha ukurasa kinatumia madarasa ya `button/1` (`outline` kikiwa ukurasa wa sasa, `ghost` vinginevyo):

```heex
<.pagination>
  <.pagination_content>
    <.pagination_item><.pagination_previous patch="?page=1" /></.pagination_item>
    <.pagination_item><.pagination_link patch="?page=1">1</.pagination_link></.pagination_item>
    <.pagination_item>
      <.pagination_link patch="?page=2" current>2</.pagination_link>
    </.pagination_item>
    <.pagination_item><.pagination_ellipsis /></.pagination_item>
    <.pagination_item><.pagination_next patch="?page=3" /></.pagination_item>
  </.pagination_content>
</.pagination>
```

`<nav>` inaitwa "Kurasa" (`label` inabadilisha jina). Ukurasa wa sasa una `aria-current="page"`. Kila kiungo kinakubali `navigate`, `patch` au `href`, kama `Phoenix.Component.link/1`: ukitumia `patch`, namba ya ukurasa inaweza kukaa kwenye URL na LiveView inaibadilisha katika `handle_params/3`, bila kupakia ukurasa upya.

Kiungo cha kilichotangulia au kinachofuata kisicho na pa kwenda kinakuwa `disabled`: kinabaki mahali pake, kinapoteza `href`, na kina `role="link"` na `aria-disabled="true"`, kwa hiyo hakipati kitovu wala hakifuatwi. Maneno "Iliyotangulia" na "Inayofuata" yanafichwa kwenye skrini nyembamba; kiungo kinabaki na jina lake kwa teknolojia saidizi.

Nukta tatu zina maandishi yaliyofichwa "Kurasa zaidi". Kuamua ni kurasa zipi zionyeshwe ni kazi ya mwito: kijenzi hiki kinachora tu kile unachokipa.

### Kutoka kwenye idadi ya kurasa

`pagination_pages` huamua kurasa za kuonyesha, na huchora yote:

```heex
<.pagination>
  <.pagination_pages page={@page} count={@count} path={&("?page=" <> to_string(&1))} />
</.pagination>
```

Safu huweka idadi yake ya nafasi, kwa hiyo iliyotangulia na inayofuata hubaki mahali pake. Ukiwa na `on_page` badala ya `path` hutuma tukio hilo lenye `page`, kama `data_table`.

`variant` huchagua mwonekano: `numbers`; `segmented`, sinia ambamo alama ya ukurasa wa sasa huteleza hadi unaofuata; `compact`, "Ukurasa wa 2 kati ya 9" kati ya mishale miwili; au `dots`, kwa kurasa chache.

## Marejeo ya API

### `<.pagination>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | jina la `<nav>` kwa teknolojia saidizi. Kawaida ni neno lililotafsiriwa la "Kurasa". |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `<nav>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | yaliyomo: `pagination_content`. |

### `<.pagination_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `<ul>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | vipengee vya orodha. |

### `<.pagination_item>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `<li>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kiungo cha ukurasa, kilichotangulia, kinachofuata au nukta tatu. |

### `<.pagination_link>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `current` | `boolean` | `false` | ukurasa wa sasa: `aria-current="page"` na mwonekano wa `outline`. |
| `size` | `"default" \| "xs" \| "sm" \| "lg" \| "icon" \| "icon-xs" \| "icon-sm" \| "icon-lg"` | `"icon"` | ukubwa wa kitufe. `icon` ni mraba wa 36 px. |
| `disabled` | `boolean` | `false` | hakuna `href`, kuna `aria-disabled="true"` na hakipati kitovu. |
| `navigate` | `string` | `nil` | unatoa kiungo kinachohamia LiveView mpya. |
| `patch` | `string` | `nil` | unatoa kiungo kinachosasisha LiveView ya sasa. |
| `href` | `string` | `nil` | unatoa kiungo cha kawaida. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kiungo: `aria-label`, `phx-click`, `target`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | namba ya ukurasa. |

### `<.pagination_previous>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | jina la kiungo kwa teknolojia saidizi. Kawaida ni "Nenda kwenye ukurasa uliotangulia" (neno linalonekana hufichwa kwenye skrini nyembamba). |
| `disabled` | `boolean` | `false` | hakuna `href`, kuna `aria-disabled="true"` na hakipati kitovu. |
| `navigate` | `string` | `nil` | unatoa kiungo kinachohamia LiveView mpya. |
| `patch` | `string` | `nil` | unatoa kiungo kinachosasisha LiveView ya sasa. |
| `href` | `string` | `nil` | unatoa kiungo cha kawaida. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kiungo. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` |  | hubadilisha neno linaloonekana. Kawaida ni "Iliyotangulia". |

### `<.pagination_next>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | jina la kiungo kwa teknolojia saidizi. Kawaida ni "Nenda kwenye ukurasa unaofuata" (neno linalonekana hufichwa kwenye skrini nyembamba). |
| `disabled` | `boolean` | `false` | hakuna `href`, kuna `aria-disabled="true"` na hakipati kitovu. |
| `navigate` | `string` | `nil` | unatoa kiungo kinachohamia LiveView mpya. |
| `patch` | `string` | `nil` | unatoa kiungo kinachosasisha LiveView ya sasa. |
| `href` | `string` | `nil` | unatoa kiungo cha kawaida. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kiungo. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` |  | hubadilisha neno linaloonekana. Kawaida ni "Inayofuata". |

### `<.pagination_ellipsis>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | maandishi yaliyofichwa. Kawaida ni neno lililotafsiriwa la "Kurasa zaidi". |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `<span>`. |

### `<.pagination_pages>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `page` (Inahitajika) | `integer` | `—` | ukurasa wa sasa, kuanzia 1. |
| `count` (Inahitajika) | `integer` | `—` | idadi ya kurasa. |
| `path` | `any` | `nil` | kazi kutoka ukurasa hadi njia, ambayo viungo husasisha LiveView kwenda huko. |
| `on_page` | `any` | `nil` | jina la tukio au `%JS{}`, badala ya `path`. Hutuma `page`. |
| `target` | `any` | `nil` | `phx-target` ya `on_page`. |
| `variant` | `"numbers" \| "segmented" \| "compact" \| "dots"` | `"numbers"` | mwonekano: `numbers`, `segmented`, `compact` au `dots`. |
| `siblings` | `integer` | `1` | kurasa ngapi zionekane kila upande wa ukurasa wa sasa. |
| `size` | `"default" \| "sm"` | `"default"` | `default` (36 px) au `sm` (32 px). |
| `class` | `any` | `nil` | madarasa ya ziada kwenye orodha. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye orodha. |

## Kibodi

Mtindo: hakuna

Hakuna vitufe vyake. `Tab` huhama kati ya viungo na `Enter` hufuata kiungo. Kiungo kilichozimwa kinarukwa.
