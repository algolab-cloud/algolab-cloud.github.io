# Separator

Mstari mwembamba wa mlalo au wima unaotenganisha maudhui; ni pambo tu isipokuwa useme una maana.

```elixir
defmodule MyAppWeb.SeparatorHorizontal do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Separator

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm p-6">
      <div class="space-y-1">
        <h4 class="text-sm leading-none font-medium">Component library</h4>
        <p class="text-sm text-muted-foreground">
          An open-source set of LiveView components.
        </p>
      </div>
      <.separator class="my-4" />
      <div class="text-sm">
        Read the docs, copy a component, make it yours.
      </div>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add separator
```

## Matumizi

```heex
<.separator />
<.separator orientation="vertical" />
```

## Ufikivu

Kitenganishi ni mapambo kwa kawaida. Weka `decorative={false}` mgawanyiko unapokuwa na maana kwa mtu asiyeuona.

## Mifano

### Wima

Mstari kati ya vitu vilivyo kwenye safu moja.

```elixir
defmodule MyAppWeb.SeparatorVertical do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Separator

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <div class="flex h-5 items-center gap-4 text-sm">
        <div>Blog</div>
        <.separator orientation="vertical" />
        <div>Docs</div>
        <.separator orientation="vertical" />
        <div>Source</div>
      </div>
    </div>
    """
  end
end
```

### Ndani ya menyu ya viungo

Mistari ya wima kati ya viungo vyenye maelezo.

```elixir
defmodule MyAppWeb.SeparatorMenu do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Separator

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-stretch gap-4 text-sm">
      <div>
        <p class="font-medium">Orders</p><p class="text-muted-foreground">
          Today's work
        </p>
      </div>
      <.separator orientation="vertical" class="h-auto" />
      <div>
        <p class="font-medium">Stock</p><p class="text-muted-foreground">
          What is left
        </p>
      </div>
      <.separator orientation="vertical" class="hidden h-auto sm:block" />
      <div class="hidden sm:block">
        <p class="font-medium">Reports</p><p class="text-muted-foreground">
          Each week
        </p>
      </div>
    </div>
    """
  end
end
```

### Ndani ya orodha

Mistari kati ya safu za muhtasari mfupi.

```elixir
defmodule MyAppWeb.SeparatorList do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Separator

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm text-sm">
      <div>
        <div class="flex justify-between py-2">
          <span>Goods</span><span class="tabular-nums">{"TZS 24,000"}</span>
        </div>
        <.separator />
        <div class="flex justify-between py-2">
          <span>Delivery</span><span class="tabular-nums">{"TZS 3,000"}</span>
        </div>
        <.separator />
        <div class="flex justify-between py-2 font-medium">
          <span>Total</span><span class="tabular-nums">{"TZS 27,000"}</span>
        </div>
      </div>
    </div>
    """
  end
end
```

### Si pambo

Kitenganishi ambacho visoma skrini vinakitangaza.

```elixir
defmodule MyAppWeb.SeparatorSemantic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Separator

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-sm flex-col gap-4 p-6 text-sm">
      <p>Settings</p>
      <.separator decorative={false} />
      <p>Account</p>
      <div class="flex h-5 items-center gap-4">
        <span>Profile</span>
        <.separator decorative={false} orientation="vertical" />
        <span>Security</span>
      </div>
    </div>
    """
  end
end
```

### Mistari

Mstari wa kawaida, vistari, nukta, na mstari unaofifia pande zote mbili.

```elixir
defmodule MyAppWeb.SeparatorLines do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Separator

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <.separator />
      <.separator variant="dashed" />
      <.separator variant="dotted" />
      <.separator variant="fade" />
      <div class="flex h-6 items-center justify-center gap-6 text-sm">
        <span>Home</span>
        <.separator orientation="vertical" variant="dashed" />
        <span>Reports</span>
        <.separator orientation="vertical" variant="fade" />
        <span>Sales</span>
      </div>
    </div>
    """
  end
end
```

### Yenye maneno kwenye mstari

Maneno kati ya chaguo mbili, au mwanzoni mwa sehemu mpya ya orodha.

```elixir
defmodule MyAppWeb.SeparatorLabel do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Separator

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <.separator>or</.separator>
      <.separator align="start">Today</.separator>
      <.separator align="end" variant="dashed">Total</.separator>
      <.separator variant="fade">Next step</.separator>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Mstari hauhitaji mabadiliko.

```elixir
defmodule MyAppWeb.SeparatorRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Separator

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="w-full max-w-sm text-sm">
      <p class="font-medium">{"مركز المساعدة"}</p>
      <p class="text-muted-foreground">{"إجابات قصيرة."}</p>
      <.separator class="my-4" />
      <p>{"اتصل بنا في أي وقت."}</p>
    </div>
    """
  end
end
```

## Kuhusu

HTML tu, hakuna JavaScript. Kitenganishi ni pambo kwa kawaida (`role="none"`): ni mstari wa kuona tu, na kisoma-skrini kinauruka. Weka `decorative={false}` kwa mpaka wenye maana, kama ukingo kati ya makundi mawili ya upau wa zana: kinakuwa `role="separator"` chenye `aria-orientation`.

```heex
<.separator />
<.separator class="my-4" />
<div class="flex h-5 items-center gap-4 text-sm">
  <div>Blogu</div>
  <.separator orientation="vertical" />
  <div>Nyaraka</div>
</div>
<.separator decorative={false} orientation="vertical" />
```

Kitenganishi cha mlalo ni `h-px w-full`; cha wima ni `w-px` na `h-full`, kwa hiyo kinahitaji mzazi mwenye urefu (safu ya flex yenye `h-5`, kwa mfano).

`variant` hubadilisha mstari: `dashed`, `dotted`, au `fade`, unaofifia pande zote mbili. Kikiwa na maudhui, ni mstari wenye maneno ndani yake, mahali unapochagua kwa `align`:

```heex
<.separator>au</.separator>
<.separator align="start" variant="dashed">Zamani</.separator>
```

Maneno ni maandishi ya kawaida na husomwa; mistari iliyo kando yake tu ndiyo pambo. Kitenganishi chenye maneno ni cha mlalo tu.

## Marejeo ya API

### `<.separator>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `orientation` | `"horizontal" \| "vertical"` | `"horizontal"` | `horizontal` (kawaida) au `vertical`. |
| `variant` | `"solid" \| "dashed" \| "dotted" \| "fade"` | `"solid"` | mstari: `solid` (kawaida), `dashed`, `dotted` au `fade`, unaofifia pande zote mbili. |
| `align` | `"start" \| "center" \| "end"` | `"center"` | mahali pa maneno: `start`, `center` (kawaida) au `end`. |
| `decorative` | `boolean` | `true` | pambo tu: `role="none"` (kawaida). Ukiweka `false` kinakuwa `role="separator"` chenye `aria-orientation`. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengele. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` |  | maneno ndani ya mstari, kama "au". Kwa mlalo tu. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Haipati kitovu cha kibodi.
