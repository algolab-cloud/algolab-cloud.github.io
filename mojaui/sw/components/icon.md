# Icon

Aikoni ya Lucide ndani ya ukurasa kwa majina ambayo maktaba yenyewe inatumia, au darasa la aikoni la programu yako kama hero-x-mark.

```elixir
defmodule MyAppWeb.IconBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col gap-6 p-6">
      <div class="flex items-center gap-4">
        <span class="w-24 text-sm text-muted-foreground">
          Default size
        </span>
        <.icon name="check" />
        <.icon name="chevron-down" />
        <.icon name="search" />
        <.icon name="x" />
      </div>
      <div class="flex items-center gap-4">
        <span class="w-24 text-sm text-muted-foreground">
          Larger
        </span>
        <.icon name="circle-check" class="size-6" />
        <.icon name="triangle-alert" class="size-6" />
        <.icon name="info" class="size-6" />
      </div>
      <div class="flex items-center gap-4">
        <span class="w-24 text-sm text-muted-foreground">
          Colour
        </span>
        <.icon name="circle-check" class="text-success" />
        <.icon name="triangle-alert" class="text-warning" />
        <.icon name="circle-alert" class="text-destructive" />
      </div>
      <div class="flex items-center gap-4">
        <span class="w-24 text-sm text-muted-foreground">
          Spinning
        </span>
        <.icon name="loader-circle" class="motion-safe:animate-spin" />
      </div>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add icon
```

## Matumizi

`icon/1` inachora aikoni za Lucide ambazo maktaba yenyewe inazitumia. Jina lingine lolote linawekwa kama darasa la CSS, kwa hiyo seti yako ya aikoni inafanya kazi pia.

```heex
<.icon name="bell" />
<.icon name="check" class="size-6" />
```

## Ufikivu

Aikoni zimefichwa kwa visoma skrini. Sema maana kwa maandishi, au kwenye `label` ya kitufe kinachozizunguka.

## Mifano

### Ndani ya vitufe

Kitufe kinapanga ukubwa na nafasi ya aikoni. Kitufe chenye aikoni tu kinahitaji lebo.

```elixir
defmodule MyAppWeb.IconButtons do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap gap-2">
      <.button><.icon name="upload" />Upload</.button>
      <.button variant="outline"><.icon name="download" />Download</.button>
      <.button variant="outline" size="icon" label="Settings"><.icon name="settings" /></.button>
    </div>
    """
  end
end
```

### Ukubwa

Kawaida ni pikseli 16. Darasa la ukubwa linaibadilisha.

```elixir
defmodule MyAppWeb.IconSizes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-6">
      <.icon name="bell" class="size-3" />
      <.icon name="bell" />
      <.icon name="bell" class="size-6" />
      <.icon name="bell" class="size-8" />
    </div>
    """
  end
end
```

### Rangi

Aikoni zinachukua rangi ya maandishi yaliyo karibu.

```elixir
defmodule MyAppWeb.IconColours do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid gap-2 text-sm">
      <p class="flex items-center gap-2 text-success">
        <.icon name="circle-check" />Delivered
      </p>
      <p class="flex items-center gap-2 text-destructive">
        <.icon name="circle-x" />Failed
      </p>
      <p class="flex items-center gap-2 text-muted-foreground">
        <.icon name="info" />Waiting
      </p>
    </div>
    """
  end
end
```

## Kuhusu

Ni HTML tu, bila JavaScript. Kila kijenzi kingine kinaitegemea, kwa hiyo programu mpya haihitaji kuweka aikoni zozote kwanza.

Jina lililo katika seti iliyojengwa ndani huchora SVG ya [Lucide](https://lucide.dev) ndani ya ukurasa (`lucide-static` 1.94.0, leseni ya ISC): `<.icon name="chevron-down" />`. Jina la ndani linakubaliwa pia likiwa na kiambishi `lucide-`, kwa hiyo `lucide-check` na `check` huchora aikoni ile ile. Jina lingine lolote huwekwa kwenye `span` tupu kama darasa la CSS, hivyo madarasa ya aikoni ya programu yako yanafanya kazi: `<.icon name="hero-x-mark" />`.

Ukubwa wa kawaida ni `size-4 shrink-0`. `class` ya mtumiaji huunganishwa mwisho, kwa hiyo `class="size-6"` hubadilisha ukubwa. Aikoni ni za mapambo tu: zina `aria-hidden="true"`. Aikoni ikiwa ndiyo maudhui pekee ya kidhibiti, `label` inahitajika kwenye kidhibiti hicho.

Ongeza aikoni kwenye seti iliyojengwa ndani pamoja na kijenzi kinachoihitaji tu.

## Marejeo ya API

### `<.icon>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `name` (Inahitajika) | `string` | `—` | Jina la Lucide lililojengwa ndani (`check`, `lucide-check`), au darasa lolote la CSS (`hero-x-mark`) kwa seti ya aikoni ya programu yako. |
| `class` | `any` | `nil` | Huunganishwa baada ya `size-4 shrink-0`, kwa hiyo mtumiaji ndiye anayeshinda. |
| `rest` | `global` | `—` | Huwekwa kwenye `svg` au `span`. `aria-hidden` ni `"true"` kwa chaguo-msingi. |

## Kibodi

Mtindo: hakuna

Haina kitufe chake chenyewe. Haipati kitovu cha kibodi.
