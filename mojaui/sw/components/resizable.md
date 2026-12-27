# Resizable

Paneli ambazo mtu hubadilisha ukubwa wake kwa kuburuta au kwa vitufe vya mshale, kando kwa kando au juu ya nyingine.

```elixir
defmodule MyAppWeb.ResizableWithHandle do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Resizable

  @impl true
  def mount(socket), do: {:ok, assign(socket, :tick, 0)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} data-tick={@tick} class="p-6">
      <.resizable_panel_group id="resizable-grip" class="min-h-[200px] max-w-md rounded-lg border">
        <.resizable_panel id="resizable-grip-sidebar" default_size={30} min_size={20} max_size={60}>
          <div class="flex h-full items-center justify-center p-6">
            <span class="font-semibold">Sidebar</span>
          </div>
        </.resizable_panel>
        <.resizable_handle with_handle />
        <.resizable_panel id="resizable-grip-content" default_size={70}>
          <div class="flex h-full items-center justify-center p-6">
            <span class="font-semibold">Content</span>
          </div>
        </.resizable_panel>
      </.resizable_panel_group>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add resizable
```

## Matumizi

Lipe kundi na kila paneli `id`. Ukubwa ni asilimia.

```heex
<.resizable_panel_group id="split" class="h-64 rounded-lg border">
  <.resizable_panel id="split-list" default_size={30}>Orodha</.resizable_panel>
  <.resizable_handle with_handle />
  <.resizable_panel id="split-detail" default_size={70}>Maelezo</.resizable_panel>
</.resizable_panel_group>
```

## Muundo

```text
resizable_panel_group
├── resizable_panel
├── resizable_handle
└── resizable_panel
```

## Mifano

### Mlalo

Paneli mbili bega kwa bega ambazo mtu anaweza kuburuta.

```elixir
defmodule MyAppWeb.ResizableHorizontal do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Resizable

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.resizable_panel_group id="resizable-horizontal" class="h-[200px] max-w-md rounded-lg border">
        <.resizable_panel id="resizable-horizontal-one" default_size={25} min_size={10}>
          <div class="flex h-full items-center justify-center p-6">
            <span class="font-semibold">One</span>
          </div>
        </.resizable_panel>
        <.resizable_handle />
        <.resizable_panel id="resizable-horizontal-two" default_size={50}>
          <div class="flex h-full items-center justify-center p-6">
            <span class="font-semibold">Two</span>
          </div>
        </.resizable_panel>
        <.resizable_handle />
        <.resizable_panel id="resizable-horizontal-three" default_size={25} min_size={10}>
          <div class="flex h-full items-center justify-center p-6">
            <span class="font-semibold">Three</span>
          </div>
        </.resizable_panel>
      </.resizable_panel_group>
    </div>
    """
  end
end
```

### Wima

Paneli zilizopangwa juu na chini zenye mstari wa kuburuta.

```elixir
defmodule MyAppWeb.ResizableVertical do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Resizable

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.resizable_panel_group
        id="resizable-vertical"
        orientation="vertical"
        class="h-[200px] max-w-md rounded-lg border"
      >
        <.resizable_panel id="resizable-vertical-header" default_size={25} min_size={10}>
          <div class="flex h-full items-center justify-center p-6">
            <span class="font-semibold">Header</span>
          </div>
        </.resizable_panel>
        <.resizable_handle with_handle />
        <.resizable_panel id="resizable-vertical-content" default_size={75} min_size={20}>
          <div class="flex h-full items-center justify-center p-6">
            <span class="font-semibold">Content</span>
          </div>
        </.resizable_panel>
      </.resizable_panel_group>
    </div>
    """
  end
end
```

### Ndani ya nyingine

Kundi ndani ya paneli linatengeneza maeneo matatu.

```elixir
defmodule MyAppWeb.ResizableNested do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Resizable

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.resizable_panel_group id="resizable-nested" class="min-h-[200px] max-w-md rounded-lg border">
        <.resizable_panel id="resizable-nested-one" default_size={50}>
          <div class="flex h-full items-center justify-center p-6">
            <span class="font-semibold">One</span>
          </div>
        </.resizable_panel>
        <.resizable_handle />
        <.resizable_panel id="resizable-nested-right" default_size={50}>
          <.resizable_panel_group id="resizable-nested-inner" orientation="vertical">
            <.resizable_panel id="resizable-nested-two" default_size={25}>
              <div class="flex h-full items-center justify-center p-6">
                <span class="font-semibold">Two</span>
              </div>
            </.resizable_panel>
            <.resizable_handle />
            <.resizable_panel id="resizable-nested-three" default_size={75}>
              <div class="flex h-full items-center justify-center p-6">
                <span class="font-semibold">Three</span>
              </div>
            </.resizable_panel>
          </.resizable_panel_group>
        </.resizable_panel>
      </.resizable_panel_group>
    </div>
    """
  end
end
```

### Ukubwa wa paneli kwa seva

Seva inaweka na kupokea ukubwa.

```elixir
defmodule MyAppWeb.ResizableServerSizes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Resizable

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, sizes: %{}, pushes: 0)}

  @impl true
  def handle_event("resized", %{"value" => sizes}, socket) do
    {:noreply, assign(socket, sizes: sizes, pushes: socket.assigns.pushes + 1)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col gap-4 p-6">
      <.resizable_panel_group
        id="resizable-server"
        class="h-[200px] max-w-md rounded-lg border"
        on_resize="resized"
        target={@myself}
      >
        <.resizable_panel id="resizable-server-one" default_size={25} min_size={10}>
          <div class="flex h-full items-center justify-center p-6">
            <span class="font-semibold">One</span>
          </div>
        </.resizable_panel>
        <.resizable_handle />
        <.resizable_panel id="resizable-server-two" default_size={50}>
          <div class="flex h-full items-center justify-center p-6">
            <span class="font-semibold">Two</span>
          </div>
        </.resizable_panel>
        <.resizable_handle />
        <.resizable_panel id="resizable-server-three" default_size={25} min_size={10}>
          <div class="flex h-full items-center justify-center p-6">
            <span class="font-semibold">Three</span>
          </div>
        </.resizable_panel>
      </.resizable_panel_group>
      <p id="resizable-server-sizes" class="font-mono text-xs text-muted-foreground">
        {format(@sizes)}
      </p>
      <p id="resizable-server-pushes" class="text-sm text-muted-foreground">
        {gettext("%{pushes} updates from the browser", pushes: @pushes)}
      </p>
    </div>
    """
  end

  defp format(sizes) do
    sizes
    |> Enum.sort()
    |> Enum.map_join(", ", fn {id, size} ->
      "#{String.replace_prefix(id, "resizable-server-", "")}: #{size}"
    end)
  end
end
```

### Kulia kwenda kushoto

Kuburuta na vitufe vya mishale vinafuata mwelekeo wa kusoma.

```elixir
defmodule MyAppWeb.ResizableRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Resizable

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="p-6">
      <.resizable_panel_group id="resizable-rtl" class="h-[200px] max-w-md rounded-lg border">
        <.resizable_panel id="resizable-rtl-one" default_size={30} min_size={10}>
          <div class="flex h-full items-center justify-center p-6">
            <span class="font-semibold">One</span>
          </div>
        </.resizable_panel>
        <.resizable_handle with_handle />
        <.resizable_panel id="resizable-rtl-two" default_size={70}>
          <div class="flex h-full items-center justify-center p-6">
            <span class="font-semibold">Two</span>
          </div>
        </.resizable_panel>
      </.resizable_panel_group>
    </div>
    """
  end
end
```

## Kuhusu

Maandishi ya HTML pamoja na kiunganishi cha ndani ya faili (`phx-hook=".Resizable"`), bila UI SDK. Kikundi huweka paneli zake kwa flexbox; kishikio kati ya paneli mbili ni kitenganishi chenye kitovu kinachosogea kwa vitufe vya mshale au kuburuta, na kiunganishi hushika ukubwa wa paneli, kwa asilimia ya kikundi.

```heex
<.resizable_panel_group id="layout" class="min-h-[200px] max-w-md rounded-lg border">
  <.resizable_panel id="layout-a" default_size={25} min_size={15}>Moja</.resizable_panel>
  <.resizable_handle with_handle />
  <.resizable_panel id="layout-b" default_size={75}>Mbili</.resizable_panel>
</.resizable_panel_group>
```

`orientation="vertical"` huweka paneli juu ya nyingine; mpe kikundi urefu. Paneli huchukua `default_size`, `min_size` na `max_size` kama asilimia za kikundi (mpe kila paneli `default_size`, na ziwe jumla ya 100). Paneli zinahitaji `id`, kwa sababu kishikio hutaja paneli kinayodhibiti kwa `aria-controls`. Paneli zinaweza kuwekwa ndani ya nyingine: kikundi wima kinaweza kukaa ndani ya paneli ya kikundi cha mlalo.

Kishikio ni kitenganishi cha mtindo wa "Window Splitter" wa WAI-ARIA. Kinadhibiti paneli iliyo kabla yake: `aria-valuenow` ni ukubwa wa paneli hiyo kwa asilimia, na `aria-valuemin` na `aria-valuemax` ni mipaka ambayo paneli jirani inaiacha. Kiunganishi huweka hivi vitatu na `aria-controls` kwenye kivinjari na huviweka tena baada ya kila sasisho, kwa hiyo sasisho la seva halirudishi ukubwa alioweka mtu. `dir="rtl"` hufanya kazi: paneli ya kwanza iko kulia, na vitufe vya mshale vinabadilishana.

## Marejeo ya API

### `<.resizable_panel_group>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | Inahitajika: kiunganishi hupata paneli na vishikio vyake kwa kitambulisho hiki. |
| `orientation` | `"horizontal" \| "vertical"` | `"horizontal"` | `horizontal` (kawaida) au `vertical`. `vertical` huweka paneli juu ya nyingine; mpe kikundi urefu. |
| `step` | `integer` | `10` | Asilimia ngapi kishikio kinasogea kwa kubonyeza kitufe cha mshale mara moja (kawaida 10). |
| `on_resize` | `any` | `nil` | An event name or a `%JS{}`, sent when a drag or key step ends: `%{"id" => id, "value" => sizes}`. |
| `target` | `any` | `nil` | `phx-target` for `on_resize`. |
| `class` | `any` | `nil` | Madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | Sifa nyingine zinazowekwa kwenye mzizi: `dir`, `data-*`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | Paneli na vishikio. |

### `<.resizable_panel>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | Inahitajika: kishikio kilicho kabla ya paneli inayofuata kinaitaja. |
| `default_size` | `any` | `nil` | Ukubwa mwanzoni, kwa asilimia. Mpe kila paneli; ziwe jumla ya 100. |
| `min_size` | `any` | `0` | Ukubwa mdogo kabisa, kwa asilimia (nambari). |
| `max_size` | `any` | `100` | Ukubwa mkubwa kabisa, kwa asilimia (nambari). |
| `class` | `any` | `nil` | Madarasa ya ziada. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | Maudhui ya paneli. |

### `<.resizable_handle>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `with_handle` | `boolean` | `false` | Huonyesha kishikio (Lucide `grip-vertical`) kwenye kitenganishi. |
| `label` | `string` | `nil` | Jina la kishikio. Kawaida ni "Badilisha ukubwa" kwa lugha ya ukurasa. |
| `class` | `any` | `nil` | Madarasa ya ziada. |
| `rest` | `global` | `—` | Sifa nyingine. |

## Kibodi

Mtindo: Window Splitter

| Kitufe | Kitendo |
| --- | --- |
| `ArrowRight` | Kwenye kikundi cha mlalo, hukuza paneli iliyo kabla ya kishikio (hupunguza kwa `dir="rtl"`) |
| `ArrowLeft` | Kwenye kikundi cha mlalo, hupunguza paneli hiyo (hukuza kwa `dir="rtl"`) |
| `ArrowDown` | Kwenye kikundi wima, hukuza paneli iliyo juu ya kishikio |
| `ArrowUp` | Kwenye kikundi wima, hupunguza paneli hiyo |
| `Home` | Hupunguza paneli iliyo kabla ya kishikio hadi mpaka wake wa chini |
| `End` | Hukuza paneli hiyo hadi mpaka wake wa juu |
