# Badge

Lebo ndogo katika aina sita, inayokuwa kiungo ukiweka navigate, patch au href.

```elixir
defmodule MyAppWeb.BadgeVariants do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.badge>Default</.badge>
      <.badge variant="secondary">Secondary</.badge>
      <.badge variant="destructive">Destructive</.badge>
      <.badge variant="outline">Outline</.badge>
      <.badge variant="ghost">Ghost</.badge>
      <.badge variant="link">Link</.badge>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add badge
```

## Matumizi

```heex
<.badge variant="secondary">Rasimu</.badge>
```

Kwa `navigate`, `patch` au `href` alama inakuwa kiungo.

## Ufikikaji

Andika hali kwa maneno. Rangi na ikoni husaidia, lakini zisiwe ishara pekee.

## Alama au kitufe

Badge inaweka lebo kwenye kitu. Kwa kitendo tumia `button`.

## Mifano

### Na aikoni

Ikoni kabla ya maandishi.

```elixir
defmodule MyAppWeb.BadgeIcon do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.badge variant="secondary">
        <.icon name="circle-check" />Verified
      </.badge>
      <.badge variant="outline">
        <.icon name="info" />Typography
      </.badge>
      <.badge>Jogging</.badge>
      <.badge variant="destructive" class="tabular-nums">8</.badge>
    </div>
    """
  end
end
```

### Na kizunguko

Kwa kazi ambayo bado inaendelea.

```elixir
defmodule MyAppWeb.BadgeWithSpinner do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Spinner

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-3 p-6">
      <.badge>
        <.spinner class="size-3" label="Syncing" />Syncing
      </.badge>
      <.badge variant="secondary">
        <.spinner class="size-3" label="Sending" />Sending
      </.badge>
      <.badge variant="outline">
        <.spinner class="size-3" label="Checking" />Checking
      </.badge>
    </div>
    """
  end
end
```

### Kama kiungo

Alama inayoenda mahali ni kiungo halisi.

```elixir
defmodule MyAppWeb.BadgeLink do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.badge navigate="/components/badge">Navigate</.badge>
      <.badge href="/docs/installation" variant="secondary">
        Plain link
      </.badge>
      <.badge href="/docs/installation" variant="outline">
        Outline link
      </.badge>
    </div>
    """
  end
end
```

### Rangi za hali

Rangi za mandhari za mafanikio, onyo na taarifa kupitia class.

```elixir
defmodule MyAppWeb.BadgeCustomColors do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-3 p-6">
      <.badge variant="outline" class="border-success/30 bg-success/10">
        <.icon name="circle-check" class="text-success" />Paid
      </.badge>
      <.badge variant="outline" class="border-warning/40 bg-warning/10">
        <.icon name="circle-alert" class="text-warning" />Due soon
      </.badge>
      <.badge variant="outline" class="border-info/30 bg-info/10">
        <.icon name="info" class="text-info" />In review
      </.badge>
      <.badge variant="outline" class="border-destructive/30 bg-destructive/10">
        <.icon name="triangle-alert" class="text-destructive" />Overdue
      </.badge>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Ikoni inaanzia upande wa kulia.

```elixir
defmodule MyAppWeb.BadgeRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="flex flex-wrap items-center gap-3 p-6">
      <.badge><.icon name="circle-check" />Verified</.badge>
      <.badge variant="secondary">Draft</.badge>
      <.badge variant="destructive">Overdue</.badge>
    </div>
    """
  end
end
```

## Kuhusu

HTML tu, hakuna JavaScript. Inatoa `<span>`, au kiungo ukiweka `navigate`, `patch` au `href`, na madarasa yale yale. Aina ni za shadcn/ui new-york v4, lakini pembe zake ni `rounded-sm` (6 px kwa `--radius` ya kawaida), si duara kama huko, kwa hiyo zinafuata pembe za mandhari yako.

```heex
<.badge>Mpya</.badge>
<.badge variant="secondary">Rasimu</.badge>
<.badge variant="destructive">Imechelewa</.badge>
<.badge variant="outline"><.icon name="circle-check" />Imethibitishwa</.badge>
<.badge navigate="/payments?filter=late">Zilizochelewa</.badge>
```

Beji haina rangi zake kwa hali za bidhaa. Neno kama "imelipwa" au "inasubiri" ni `variant` ya kawaida lenye maandishi yako, ili maktaba ibaki bila msamiati wa bidhaa yoyote. Beji iliyo kiungo inapata kitovu cha kibodi na muhtasari wa kitovu wa mandhari; aikoni ndani yake ni `size-3`.

Maandishi yako kwenye mstari wenye urefu sawa na herufi (`text-xs`, px 16), bila sanduku la kukata lililo bana kuliko hilo, kwa hiyo mikia ya herufi kama g, j, p, q na y haikatwi kamwe.

## Marejeo ya API

### `<.badge>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `variant` | `"default" \| "secondary" \| "destructive" \| "outline" \| "ghost" \| "link"` | `"default"` | mwonekano: `default`, `secondary`, `destructive`, `outline`, `ghost` au `link`. |
| `navigate` | `string` | `nil` | unatoa kiungo kinachohamia LiveView mpya. |
| `patch` | `string` | `nil` | unatoa kiungo kinachosasisha LiveView ya sasa. |
| `href` | `string` | `nil` | unatoa kiungo cha kawaida. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `span` au kiungo: `id`, `title`, `aria-*`, `phx-*`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maandishi ya beji. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Beji iliyo kiungo hufikiwa kwa `Tab` na kufuatwa kwa `Enter`.
