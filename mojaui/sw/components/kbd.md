# Kbd

Kitufe cha kibodi, peke yake au katika mchanganyiko, kama kinavyoandikwa kwenye kidokezo au menyu.

```elixir
defmodule MyAppWeb.KbdKeys do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Kbd

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-2 p-6">
      <.kbd>{"Esc"}</.kbd>
      <.kbd>{"Tab"}</.kbd>
      <.kbd>{"Enter"}</.kbd>
      <.kbd>{"Space"}</.kbd>
      <.kbd>{"/"}</.kbd>
      <.kbd>{"?"}</.kbd>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add kbd
```

## Matumizi

`kbd/1` inachora kitufe kimoja. `kbd_group/1` inaweka pamoja vitufe vya njia ya mkato.

```heex
<.kbd_group>
  <.kbd>Ctrl</.kbd>
  <.kbd>K</.kbd>
</.kbd_group>
```

## Muundo

```text
kbd_group
└── kbd
```

## Ufikivu

Kitufe kikionyesha alama, kipe `label` yenye jina lake. `kbd` inaonyesha njia ya mkato tu; msimbo wako bado lazima uishughulikie.

## Mifano

### Mchanganyiko

Vitufe vinavyobonyezwa pamoja.

```elixir
defmodule MyAppWeb.KbdCombination do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Kbd
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-6 p-6">
      <.kbd_group>
        <.kbd label="Command"><.icon name="command" class="size-3" /></.kbd>
        <.kbd>{"K"}</.kbd>
      </.kbd_group>
      <.kbd_group>
        <.kbd>{"Ctrl"}</.kbd>
        <.kbd>{"Shift"}</.kbd>
        <.kbd>{"P"}</.kbd>
      </.kbd_group>
      <.kbd_group>
        <.kbd>{"Alt"}</.kbd>
        <.kbd label="Left arrow">
          <.icon name="arrow-left" class="size-3 rtl:-scale-x-100" />
        </.kbd>
      </.kbd_group>
    </div>
    """
  end
end
```

### Kikundi

Weka pamoja vitufe vya njia moja ya mkato.

```elixir
defmodule MyAppWeb.KbdGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Kbd

  @impl true
  def render(assigns) do
    ~H"""
    <p id={@id} class="text-sm text-muted-foreground">
      Save with
      <.kbd_group>
        <.kbd>{"Ctrl"}</.kbd><.kbd>{"S"}</.kbd>
      </.kbd_group>
      and search with
      <.kbd_group>
        <.kbd>{"Ctrl"}</.kbd><.kbd>{"K"}</.kbd>
      </.kbd_group>
    </p>
    """
  end
end
```

### Ndani ya kidokezo

Njia ya mkato kando ya kitendo chake.

```elixir
defmodule MyAppWeb.KbdHint do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Kbd

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-6 p-6">
      <p class="text-sm text-muted-foreground">
        Press
        <.kbd_group>
          <.kbd>{"Ctrl"}</.kbd><.kbd>{"K"}</.kbd>
        </.kbd_group>
        to open the search.
      </p>
      <%!-- A static copy of a tooltip's surface: a kbd takes the colours of
           `[data-slot=tooltip-content]`. The real tooltip is the tooltip component. --%>
      <div
        data-slot="tooltip-content"
        class="inline-flex items-center gap-2 rounded-md bg-foreground px-3 py-1.5 text-xs text-background"
      >
        Save
        <.kbd_group>
          <.kbd>{"Ctrl"}</.kbd><.kbd>{"S"}</.kbd>
        </.kbd_group>
      </div>
    </div>
    """
  end
end
```

### Kitufe

Kitufe cha kibodi ndani ya kitufe kinaonyesha njia yake ya mkato.

```elixir
defmodule MyAppWeb.KbdButton do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Kbd

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex gap-2">
      <.button variant="outline">Accept
      <.kbd>{"Enter"}</.kbd></.button>
      <.button variant="outline">Cancel
      <.kbd>{"Esc"}</.kbd></.button>
    </div>
    """
  end
end
```

### Kidokezo

Kidokezo kinaweza kutaja kitendo na njia yake ya mkato.

```elixir
defmodule MyAppWeb.KbdTooltip do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Kbd
  import MyAppWeb.Components.UI.Tooltip

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-12">
      <.tooltip id={"#{@id}-tip"}>
        <.tooltip_trigger>
          <.button size="icon" variant="outline" label="Copy"><.icon name="copy" /></.button>
        </.tooltip_trigger>
        <.tooltip_content>
          Copy
          <.kbd>{"Ctrl C"}</.kbd>
        </.tooltip_content>
      </.tooltip>
    </div>
    """
  end
end
```

### Kikundi cha sehemu ya kuandika

Njia ya mkato ya kufungua utafutaji, ndani ya kisanduku cha utafutaji.

```elixir
defmodule MyAppWeb.KbdInputGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup
  import MyAppWeb.Components.UI.Kbd

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs">
      <.input_group>
        <.input_group_addon><.icon name="search" /></.input_group_addon>
        <.input_group_input
          name="q"
          aria-label="Search"
          placeholder="Search…"
        />
        <.input_group_addon align="inline-end">
          <.kbd_group>
            <.kbd>{"Ctrl"}</.kbd><.kbd>{"K"}</.kbd>
          </.kbd_group>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Majina ya vitufe yanabaki yalivyo huku sentensi ikisomwa kulia kwenda kushoto.

```elixir
defmodule MyAppWeb.KbdRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Kbd

  @impl true
  def render(assigns) do
    ~H"""
    <p id={@id} dir="rtl" lang="ar" class="text-sm text-muted-foreground">
      {"للحفظ اضغط"}
      <.kbd_group>
        <.kbd>{"Ctrl"}</.kbd><.kbd>{"S"}</.kbd>
      </.kbd_group>
    </p>
    """
  end
end
```

## Kuhusu

Maandishi ya HTML tu, hakuna JavaScript. `kbd/1` ni kitufe kimoja, `kbd_group/1` ni mchanganyiko wa vitufe. Madarasa ni ya shadcn/ui new-york v4, pamoja na rangi inazochukua ndani ya tooltip (`[data-slot=tooltip-content]`).

```heex
Bonyeza <.kbd_group><.kbd>Ctrl</.kbd><.kbd>K</.kbd></.kbd_group> kutafuta.

<.kbd label="Command"><.icon name="command" class="size-3" /></.kbd>
```

Kitufe chenye aikoni tu hakina maandishi kwa kisoma-skrini, kwa hiyo kipe `label`: inasomwa badala ya aikoni, na haionekani kwa macho. `icon/1` inachora `size-4` isipoambiwa vinginevyo, kwa hiyo weka `class="size-3"` kupata aikoni ya 12 px ya vitufe vya shadcn.

`kbd_group` yenyewe ni `<kbd>`, kwa hiyo mchanganyiko unasomeka kama pembejeo moja, kama HTML inavyoeleza.

## Marejeo ya API

### `<.kbd>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | maandishi kwa kisoma-skrini, badala ya aikoni. Hayaonekani kwa macho. Yaweke kitufe kikionyesha aikoni tu. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `kbd`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kitufe: jina lake, alama au aikoni. |

### `<.kbd_group>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | vitufe viwili au zaidi vya `kbd`. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Haipati kitovu cha kibodi.
