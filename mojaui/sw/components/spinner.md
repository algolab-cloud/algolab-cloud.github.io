# Spinner

Pete inayozunguka inayoonyesha kuwa kitu kinapakiwa, inasomwa kama hali yenye lebo iliyotafsiriwa.

```elixir
defmodule MyAppWeb.SpinnerInline do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Spinner

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-6 p-6">
      <div class="flex items-center gap-2 text-sm text-muted-foreground">
        <.spinner label="Searching" />
        <span aria-hidden="true">Searching</span>
      </div>
      <.button disabled variant="secondary">
        <.spinner label="Saving" />Saving
      </.button>
      <.badge variant="outline">
        <.spinner size="sm" label="Syncing" />Syncing
      </.badge>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add spinner
```

## Matumizi

```heex
<.spinner label="Inapakia oda" />
```

`size` ni `sm`, `default`, `lg` au `xl`.

## Spinner au skeleton

Spinner inasema kazi inaendelea. Skeleton inaonyesha umbo la kinachokuja; itumie kwa maudhui.

## Mifano

### Ukubwa

Ndogo, kawaida, kubwa na kubwa zaidi.

```elixir
defmodule MyAppWeb.SpinnerSizes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Spinner

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-6 p-6">
      <.spinner size="sm" />
      <.spinner />
      <.spinner size="lg" />
      <.spinner size="xl" />
    </div>
    """
  end
end
```

### Kitufe

Kitufe kinachopakia kinaonyesha kizunguko na hakiwezi kubonyezwa tena.

```elixir
defmodule MyAppWeb.SpinnerButton do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap gap-3">
      <.button loading>Saving</.button>
      <.button loading variant="outline">Sending</.button>
      <.button loading variant="secondary">Loading</.button>
    </div>
    """
  end
end
```

### Alama

Kizunguko kidogo ndani ya alama kwa kazi inayoendelea.

```elixir
defmodule MyAppWeb.SpinnerBadge do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Spinner

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap gap-3">
      <.badge><.spinner size="sm" />Syncing</.badge>
      <.badge variant="secondary"><.spinner size="sm" />Checking</.badge>
      <.badge variant="outline"><.spinner size="sm" />Waiting</.badge>
    </div>
    """
  end
end
```

### Kikundi cha sehemu ya kuandika

Kizunguko ndani ya sehemu ya kuandika seva ikitafuta.

```elixir
defmodule MyAppWeb.SpinnerInputGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.InputGroup
  import MyAppWeb.Components.UI.Spinner

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.input_group>
        <.input_group_input
          name="q"
          aria-label="Search"
          placeholder="Search…"
        />
        <.input_group_addon align="inline-end"><.spinner /></.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

### Hali tupu

Eneo zima linalosubiri matokeo yake ya kwanza.

```elixir
defmodule MyAppWeb.SpinnerEmpty do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Empty
  import MyAppWeb.Components.UI.Spinner

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.empty>
        <.empty_header>
          <.empty_media variant="icon"><.spinner /></.empty_media>
          <.empty_title>Preparing your report</.empty_title>
          <.empty_description>
            This can take a minute. You can leave the page.
          </.empty_description>
        </.empty_header>
      </.empty>
    </div>
    """
  end
end
```

### Rangi na kasi

Darasa la rangi ya maandishi linabadilisha rangi; darasa la mwendo linabadilisha kasi.

```elixir
defmodule MyAppWeb.SpinnerCustom do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Spinner

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-6">
      <.spinner size="lg" />
      <.spinner size="lg" class="text-muted-foreground" />
      <.spinner size="lg" class="text-success [animation-duration:2s]" />
    </div>
    """
  end
end
```

### Alama nne

Pete, nukta, paa au gridi, kwa ukubwa ule ule na rangi ya maandishi.

```elixir
defmodule MyAppWeb.SpinnerVariants do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Spinner

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid grid-cols-4 items-center justify-items-center gap-x-10 gap-y-6">
      <%= for size <- ["default", "lg", "xl"], variant <- ["ring", "dots", "bars", "grid"] do %>
        <.spinner variant={variant} size={size} />
      <% end %>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Maneno yanafuata kizunguko kutoka kulia.

```elixir
defmodule MyAppWeb.SpinnerRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Spinner

  @impl true
  def render(assigns) do
    ~H"""
    <p id={@id} dir="rtl" lang="ar" class="flex items-center gap-2 text-sm">
      <.spinner label="جارٍ التحميل" />{"جارٍ تجهيز الطلب"}
    </p>
    """
  end
end
```

## Kuhusu

HTML tu, hakuna JavaScript. Ni aikoni ya Lucide `loader-circle` yenye `animate-spin`, na ni eneo la tangazo: `role="status"` yenye jina, kwa hiyo kisoma-skrini kinatangaza "Inapakia" (kwa Kiingereza, "Loading") linapotokea.

```heex
<.spinner />
<.spinner size="lg" />
<.spinner label="Inahifadhi" />
<.spinner class="text-muted-foreground" />
```

`label` ni jina linalosomwa, na kwa kawaida ni neno lililotafsiriwa la "Inapakia". Sema kinachopakiwa pale unapoweza ("Inahifadhi", "Inatafuta").

Ukubwa ni `sm` (`size-3`), `default` (`size-4`), `lg` (`size-6`) na `xl` (`size-8`). Pete inachukua rangi ya maandishi yanayoizunguka. Chini ya `prefers-reduced-motion` pete inaacha kuzunguka; inabaki kwenye skrini, na jukumu la hali bado linaeleza teknolojia saidizi kinachoendelea.

`variant` huchagua alama nyingine: `dots`, `bars` au `grid`, ambazo sehemu zake hufifia moja baada ya nyingine. Zinachorwa kwenye mraba ule ule wa pete, kwa hiyo `size` yoyote inazifaa. Nazo husimama mtu akiomba mwendo mdogo.

## Marejeo ya API

### `<.spinner>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `variant` | `"ring" \| "dots" \| "bars" \| "grid"` | `"ring"` | alama: pete inayozunguka (`ring`, kawaida), au `dots`, `bars` au `grid` zinazofifia kwa zamu. |
| `size` | `"sm" \| "default" \| "lg" \| "xl"` | `"default"` | ukubwa: `sm`, `default`, `lg` au `xl`. |
| `label` | `string` | `nil` | jina linalosomwa. Kwa kawaida ni neno lililotafsiriwa la "Inapakia". |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye aikoni. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Haipati kitovu cha kibodi.
