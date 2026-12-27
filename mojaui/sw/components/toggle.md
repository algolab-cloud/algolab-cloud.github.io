# Toggle

Kitufe chenye hali mbili chenye aria-pressed, katika aina mbili na ukubwa tatu.

```elixir
defmodule MyAppWeb.ToggleWithText do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Toggle
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-2 p-6">
      <.toggle id="toggle-text-italic">
        <.icon name="italic" />Italic
      </.toggle>
      <.toggle id="toggle-text-bold" pressed>
        <.icon name="bold" />Bold
      </.toggle>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add toggle
```

## Matumizi

```heex
<.toggle id="bold" label="Nene">B</.toggle>
```

Ipe toggle yenye aikoni tu `label`. Hali yake ya kubonyezwa inatangazwa na visoma skrini.

## Toggle au switch

Toggle ni kitufe kinachobaki kimebonyezwa, kama herufi nene. Swichi inawasha au kuzima mpangilio.

## Mifano

### Aikoni

Kitufe kinachobaki kimebonyezwa, chenye aikoni tu.

```elixir
defmodule MyAppWeb.ToggleIcon do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Toggle
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket), do: {:ok, assign(socket, :tick, 0)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-2 p-6" data-tick={@tick}>
      <.toggle id="toggle-bold" label="Bold"><.icon name="bold" /></.toggle>
      <.toggle id="toggle-italic" label="Italic" pressed>
        <.icon name="italic" />
      </.toggle>
      <.toggle id="toggle-underline" label="Underline">
        <.icon name="underline" />
      </.toggle>
    </div>
    """
  end
end
```

### Ya mstari

Chenye mpaka.

```elixir
defmodule MyAppWeb.ToggleOutline do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Toggle
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-2 p-6">
      <.toggle id="toggle-outline-italic" variant="outline" label="Italic">
        <.icon name="italic" />
      </.toggle>
      <.toggle
        id="toggle-outline-bold"
        variant="outline"
        label="Bold"
        pressed
      >
        <.icon name="bold" />
      </.toggle>
      <.toggle id="toggle-outline-text" variant="outline">
        <.icon name="underline" />Underline
      </.toggle>
    </div>
    """
  end
end
```

### Ukubwa

Ndogo, kawaida na kubwa.

```elixir
defmodule MyAppWeb.ToggleSizes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Toggle
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-2 p-6">
      <.toggle id="toggle-size-sm" size="sm" variant="outline" label="Bold">
        <.icon name="bold" />
      </.toggle>
      <.toggle id="toggle-size-default" variant="outline" label="Bold">
        <.icon name="bold" />
      </.toggle>
      <.toggle id="toggle-size-lg" size="lg" variant="outline" label="Bold">
        <.icon name="bold" />
      </.toggle>
    </div>
    """
  end
end
```

### Imezimwa

Toggle isiyobonyezeka.

```elixir
defmodule MyAppWeb.ToggleDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Toggle
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-2 p-6">
      <.toggle id="toggle-disabled" disabled>
        <.icon name="underline" />Underline
      </.toggle>
      <.toggle id="toggle-disabled-pressed" variant="outline" disabled pressed>
        <.icon name="underline" />Underline
      </.toggle>
    </div>
    """
  end
end
```

### Inamilikiwa na seva

Seva inakibonyeza na kukiachilia.

```elixir
defmodule MyAppWeb.ToggleServerSet do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Toggle
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, pressed: false, changes: 0)}

  @impl true
  def handle_event("change", %{"value" => "bold", "pressed" => pressed}, socket) do
    {:noreply, assign(socket, pressed: pressed == "true", changes: socket.assigns.changes + 1)}
  end

  def handle_event("server-set", %{"pressed" => pressed}, socket),
    do: {:noreply, assign(socket, :pressed, pressed == "true")}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-3 p-6" data-tick={@tick}>
      <.toggle
        id="toggle-server"
        value="bold"
        pressed={@pressed}
        on_change="change"
        target={@myself}
        variant="outline"
        label="Bold"
      >
        <.icon name="bold" />
      </.toggle>
      <div class="flex flex-wrap gap-2">
        <.button
          id="toggle-server-on"
          variant="outline"
          size="sm"
          phx-click="server-set"
          phx-value-pressed="true"
          phx-target={@myself}
        >
          Press from the server
        </.button>
        <.button
          id="toggle-server-off"
          variant="ghost"
          size="sm"
          phx-click="server-set"
          phx-value-pressed="false"
          phx-target={@myself}
        >
          Release from the server
        </.button>
      </div>
      <p id="toggle-server-state" class="text-sm text-muted-foreground">
        {if @pressed,
          do: "The server sees the toggle pressed.",
          else: "The server sees the toggle not pressed."}
      </p>
      <p id="toggle-server-changes" class="text-sm text-muted-foreground">
        {gettext("Changes by the person: %{count}", count: @changes)}
      </p>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Aikoni inakaa kulia kwa neno lake.

```elixir
defmodule MyAppWeb.ToggleRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Toggle

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar">
      <.toggle id={"#{@id}-bold"} variant="outline"><.icon name="bold" />{"عريض"}</.toggle>
    </div>
    """
  end
end
```

## Kuhusu

Maandishi ya HTML tu, hakuna JavaScript yetu. Ni `<button>` yenye `aria-pressed`, ambayo msomaji wa skrini hutangaza kama "kimebonyezwa". Aina na ukubwa ni vya shadcn/ui new-york v4.

```heex
<.toggle label="Nzito" value="bold" on_change="format" target={@myself} pressed={@bold}>
  <.icon name="bold" />
</.toggle>
```

Njia mbili za kumiliki hali:

- Kwa `on_change`, seva ndiyo humiliki. Mbofyo hutuma tukio lenye `%{"value" => value, "pressed" => "true" | "false"}` (hali ambayo mbofyo unaomba, kama maandishi), na kidhibiti chako huweka `pressed`, ambayo uonyeshaji unaofuata huionyesha. Seva inaweza pia kuweka `pressed` yenyewe.
- Bila hiyo, kivinjari ndicho humiliki. `pressed` ni hali ya kuanzia tu: mbofyo hubadilisha `aria-pressed` kwa amri ya JS ya LiveView (`JS.toggle_attribute`), na LiveView huiacha sifa hiyo katika masasisho yanayofuata (`phx-mounted={JS.ignore_attributes("aria-pressed")}`).

Kitufe cha kubadilisha kisicho na maandishi yanayoonekana hakina jina, kwa hiyo kinatoa `ArgumentError` wakati wa kuonyesha isipokuwa kikiwa na `label` (`aria-label` yake).

`toggle_variants/1` hurudisha madarasa yale yale kama maandishi, ili kijenzi kingine kiyatumie.

## Marejeo ya API

### `<.toggle>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `pressed` | `boolean` | `false` | kama kitufe kimewashwa. Hali ya kuanzia, au hali ya seva kwa `on_change`. |
| `value` | `string` | `nil` | `value` ya kitufe. LiveView huituma kama `value` pamoja na tukio, ili kidhibiti kimoja kihudumie vitufe vingi. |
| `on_change` | `any` | `nil` | jina la tukio au `%JS{}`; seva ndiyo humiliki `pressed`. Hupokea `%{"value" => value, "pressed" => "true" \| "false"}`, hali ambayo mbofyo unaomba. |
| `target` | `any` | `nil` | `phx-target` kwa `on_change`. |
| `variant` | `"default" \| "outline"` | `"default"` | mwonekano: `default` au `outline`. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | ukubwa: `default`, `sm` au `lg`. |
| `disabled` | `boolean` | `false` | huzima kitufe. |
| `label` | `string` | `nil` | jina kwa teknolojia saidizi (`aria-label`). Linahitajika kitufe kisipokuwa na maandishi yanayoonekana. |
| `id` | `string` | `nil` | inahitajika bila `on_change` (kivinjari ndicho kinachomiliki hali). |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye `<button>`: `form`, `name`, `aria-*`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya kitufe. |

## Kibodi

Mtindo: Button

| Kitufe | Kitendo |
| --- | --- |
| `Enter`, `Space` | Hubadilisha kitufe kati ya kimebonyezwa na hakijabonyezwa |
