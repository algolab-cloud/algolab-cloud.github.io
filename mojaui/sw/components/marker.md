# Marker

Kitenganishi ndani ya gumzo: tarehe, mstari wa hali, safu ya aikoni.

```elixir
defmodule MyAppWeb.MarkerStatus do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Marker
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-lg flex-col gap-4 p-6">
      <.marker role="status">
        <.marker_icon>
          <.icon name="loader-circle" class="animate-spin motion-reduce:animate-none" />
        </.marker_icon>
        <.marker_content>Searching the notes…</.marker_content>
      </.marker>
      <.marker>
        <.marker_icon><.icon name="check" /></.marker_icon>
        <.marker_content>
          {gettext("Notes found · %{count} matches", count: 3)}
        </.marker_content>
      </.marker>
      <.marker href="#results">
        <.marker_icon><.icon name="chevron-right" class="rtl:-scale-x-100" /></.marker_icon>
        <.marker_content>Show all results</.marker_content>
      </.marker>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add marker
```

## Matumizi

```heex
<.marker variant="separator">
  <.marker_content>Leo</.marker_content>
</.marker>
```

Kazi ikiendelea, acha maandishi yang'ae, kisha yabadilishe kazi ikiisha:

```heex
<.marker role="status">
  <.marker_content shimmer={@working}>
    {if @working, do: "Inasoma ankara 12…", else: "Ankara 12 zimesomwa"}
  </.marker_content>
</.marker>
```

## Muundo

```text
marker
├── marker_icon
└── marker_content
```

## Ufikikaji

Mstari unaobadilika wenyewe unahitaji `role="status"`, ili kisoma-skrini kisikie maandishi mapya. Aikoni imefichwa kwake na mng'ao hausemi chochote, kwa hiyo andika kinachotokea kwa maneno. Mng'ao huacha kusogea mtumiaji akiomba mwendo mdogo.

## Mifano

### Kazi inaendelea

Mng'ao mtulivu hupita juu ya maandishi hadi kazi iishe.

```elixir
defmodule MyAppWeb.MarkerShimmer do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Marker

  @impl true
  def update(assigns, socket) do
    {:ok, socket |> assign(assigns) |> assign_new(:working, fn -> true end)}
  end

  @impl true
  def handle_event("toggle", _params, socket) do
    {:noreply, update(socket, :working, &(not &1))}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-lg flex-col items-start gap-4 p-6">
      <.marker role="status">
        <.marker_icon :if={not @working}><.icon name="check" /></.marker_icon>
        <.marker_content shimmer={@working}>
          {if @working,
            do: "Reading 12 invoices…",
            else: "12 invoices read"}
        </.marker_content>
      </.marker>
      <.button
        id={"#{@id}-toggle"}
        variant="outline"
        size="sm"
        phx-click="toggle"
        phx-target={@myself}
      >
        {if @working, do: "Finish", else: "Start again"}
      </.button>
    </div>
    """
  end
end
```

### Aina

Kawaida, kitenganishi na yenye mstari.

```elixir
defmodule MyAppWeb.MarkerVariants do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Marker

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-4">
      <.marker>
        <.marker_content>A quiet note</.marker_content>
      </.marker>
      <.marker variant="separator">
        <.marker_content>A separator</.marker_content>
      </.marker>
      <.marker variant="border">
        <.marker_content>A row with a line under it</.marker_content>
      </.marker>
    </div>
    """
  end
end
```

### Kitenganishi na mpaka

Lebo kati ya mistari miwili inaonyesha siku mpya au sehemu mpya.

```elixir
defmodule MyAppWeb.MarkerSeparator do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Marker

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-lg flex-col gap-6 p-6">
      <.marker variant="separator">
        <.marker_content>Today</.marker_content>
      </.marker>
      <.marker variant="separator">
        <.marker_content>Unread</.marker_content>
      </.marker>
      <.marker variant="border">
        <.marker_content>Session ended</.marker_content>
      </.marker>
    </div>
    """
  end
end
```

### Mstari chini

Mstari chini ya safu unagawa historia ndefu katika sehemu.

```elixir
defmodule MyAppWeb.MarkerBorder do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Marker

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-3">
      <.marker variant="border">
        <.marker_icon><.icon name="calendar" /></.marker_icon>
        <.marker_content>Monday</.marker_content>
      </.marker>
      <p class="text-sm">Order placed and paid.</p>
      <.marker variant="border">
        <.marker_icon><.icon name="calendar" /></.marker_icon>
        <.marker_content>Tuesday</.marker_content>
      </.marker>
      <p class="text-sm">Parcel handed to the driver.</p>
    </div>
    """
  end
end
```

### Na ikoni

Aikoni inaonyesha kilichotokea. Ni mapambo, kwa hiyo maneno ndiyo yanayobeba maana.

```elixir
defmodule MyAppWeb.MarkerWithIcon do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Marker

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-3">
      <.marker :for={
        {name, text} <- [
          {"user", "The chat was given to the front desk"},
          {"file-text", "A receipt was attached"},
          {"circle-check", "The request was closed"}
        ]
      }>
        <.marker_icon><.icon name={name} /></.marker_icon>
        <.marker_content>{text}</.marker_content>
      </.marker>
    </div>
    """
  end
end
```

### Viungo na vitufe

Ukiweka href inakuwa kiungo, ukiweka type inakuwa kitufe.

```elixir
defmodule MyAppWeb.MarkerLinksButtons do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Marker

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:shown, fn -> false end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-3">
      <.marker href="#history">
        <.marker_icon><.icon name="external-link" /></.marker_icon>
        <.marker_content>Open the full history</.marker_content>
      </.marker>
      <.marker type="button" phx-click="toggle" phx-target={@myself} aria-expanded={to_string(@shown)}>
        <.marker_icon><.icon name="info" /></.marker_icon>
        <.marker_content>What changed?</.marker_content>
      </.marker>
      <p :if={@shown} class="text-sm">The delivery day moved to Friday.</p>
    </div>
    """
  end

  @impl true
  def handle_event("toggle", _params, socket), do: {:noreply, update(socket, :shown, &(!&1))}
end
```

### Kulia kwenda kushoto

Aikoni inaanzia kulia.

```elixir
defmodule MyAppWeb.MarkerRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Marker

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="flex w-full max-w-md flex-col gap-3">
      <.marker variant="separator">
        <.marker_content>{"اليوم"}</.marker_content>
      </.marker>
      <.marker>
        <.marker_icon><.icon name="check" /></.marker_icon>
        <.marker_content>{"تم تسليم الطلب"}</.marker_content>
      </.marker>
    </div>
    """
  end
end
```

## Kuhusu

HTML tu, hakuna JavaScript. `variant` ni `default` (safu ya maandiko
hafifu yenye aikoni ya hiari), `separator` (maudhui katikati kati ya mistari
miwili myembamba) na `border` (mstari mwembamba chini ya safu nzima).

```heex
<.marker variant="separator"><.marker_content>Leo</.marker_content></.marker>
<.marker role="status">
  <.marker_icon><.icon name="loader-circle" /></.marker_icon>
  <.marker_content>Inatafuta maelezo…</.marker_content>
</.marker>
```

`shimmer` kwenye `marker_content` hupitisha mng'ao mtulivu juu ya maandishi kazi ikiendelea. Ni mwonekano tu: eleza kinachotokea kwa maneno na uweke `role="status"` kwenye marker, ili kisoma-skrini pia kisikie. Mtumiaji akipunguza mwendo, maandishi hutulia kwa rangi yake ya kawaida. Mwendo unatoka kwenye keyframes za `moja-shimmer` ndani ya `moja_ui.css`; programu yenye nakala ya zamani ya faili hiyo huonyesha maandishi yaliyotulia.

Kwa `navigate`, `patch` au `href` marker hugeuka kiungo — kwa mfano marker
ya "onyesha mitikio yote" — na kwa `type` kitufe. Viungo ndani ya
`marker_content` hupigwa mstari.

`marker_icon` ni aikoni ndogo mwanzoni mwa marker; ni pambo tu
(`aria-hidden="true"`).

## Marejeo ya API

### `<.marker>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `variant` | `"default" \| "separator" \| "border"` | `"default"` |  |
| `navigate` | `string` | `nil` | Renders a link that navigates (a new LiveView). |
| `patch` | `string` | `nil` | Renders a link that patches the current LiveView. |
| `href` | `string` | `nil` | Renders a plain link. |
| `type` | `string` | `nil` | Renders a `<button>` of this type (`button`, `submit`, `reset`) instead of a `div`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the `div`, the link or the button: `phx-click`, `aria-*`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | `marker_icon` and `marker_content`, or any content. |

### `<.marker_icon>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | An `icon`. |

### `<.marker_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `shimmer` | `boolean` | `false` | A calm shine moves over the text, for work in progress. Off with reduced motion. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | The marker text. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Marker iliyo kiungo au kitufe hufikiwa kwa `Tab` na kuamilishwa kwa `Enter` au `Space`, kama kiungo au kitufe chochote.
