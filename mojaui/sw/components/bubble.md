# Bubble

Kisanduku cha rangi ambacho ujumbe wa gumzo huandikiwa, chenye aina na mitikio.

```elixir
defmodule MyAppWeb.BubbleDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Bubble

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-3 p-6">
      <.bubble variant="muted">
        <.bubble_content>
          Hello, is the order still on the way?
        </.bubble_content>
      </.bubble>
      <.bubble align="end">
        <.bubble_content>
          Yes, the driver left ten minutes ago.
        </.bubble_content>
      </.bubble>
      <.bubble variant="muted">
        <.bubble_content>
          Great. Please ring the bell at the gate.
        </.bubble_content>
      </.bubble>
      <.bubble align="end">
        <.bubble_content>I will tell them now.</.bubble_content>
        <.bubble_reactions align="start">👍</.bubble_reactions>
      </.bubble>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add bubble
```

## Matumizi

```heex
<.bubble align="end">
  <.bubble_content>Niko njiani.</.bubble_content>
</.bubble>
```

`variant` inachagua mwonekano na `align` upande.

## Muundo

```text
bubble_group
└─ bubble
   ├─ bubble_content
   └─ bubble_reactions
```

## Ufikikaji

Vipe vitufe vya hisia majina kwa maneno. Usiache upande au rangi iwe ishara pekee ya nani aliandika; weka jina karibu.

## Bubble au message

`bubble` ni mandhari tu. `message` inaongeza avatar, jina na muda.

## Mifano

### Aina

Mitindo saba, kutoka wa msisitizo hadi wa wazi kwa maandishi marefu.

```elixir
defmodule MyAppWeb.BubbleVariants do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Bubble

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-lg flex-col gap-8 p-6">
      <.bubble_group>
        <.bubble
          :for={variant <- ~w(default secondary muted tinted outline ghost destructive)}
          variant={variant}
        >
          <.bubble_content>{label(variant)}</.bubble_content>
        </.bubble>
      </.bubble_group>
      <.bubble variant="tinted" align="end">
        <.bubble_content>Aligned to the end.</.bubble_content>
      </.bubble>
    </div>
    """
  end

  defp label("default"), do: "Default"
  defp label("secondary"), do: "Secondary"
  defp label("muted"), do: "Muted"
  defp label("tinted"), do: "Tinted"
  defp label("outline"), do: "Outline"
  defp label("ghost"), do: "Ghost"
  defp label("destructive"), do: "Destructive"
end
```

### Mpangilio

align="start" au "end" huweka kiputo upande wake wa safu.

```elixir
defmodule MyAppWeb.BubbleAlignment do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Bubble

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-3 p-6">
      <.bubble variant="muted" align="start">
        <.bubble_content>This one is at the start.</.bubble_content>
      </.bubble>
      <.bubble align="end">
        <.bubble_content>This one is at the end.</.bubble_content>
      </.bubble>
    </div>
    """
  end
end
```

### Kikundi

Ujumbe kadhaa wa mtu mmoja unakaa karibu.

```elixir
defmodule MyAppWeb.BubbleGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Bubble

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-4 p-6">
      <.bubble_group>
        <.bubble variant="muted">
          <.bubble_content>I checked the meter.</.bubble_content>
        </.bubble>
        <.bubble variant="muted">
          <.bubble_content>It reads 4,821.</.bubble_content>
        </.bubble>
        <.bubble variant="muted">
          <.bubble_content>I will send a photo.</.bubble_content>
        </.bubble>
      </.bubble_group>
      <.bubble_group>
        <.bubble align="end">
          <.bubble_content>Thank you.</.bubble_content>
        </.bubble>
        <.bubble align="end">
          <.bubble_content>No rush.</.bubble_content>
        </.bubble>
      </.bubble_group>
    </div>
    """
  end
end
```

### Kiungo na kitufe

Kiputo kama kiungo au kitufe, kwa majibu ya haraka.

```elixir
defmodule MyAppWeb.BubbleLink do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Bubble

  def mount(socket) do
    {:ok, assign(socket, picked: nil)}
  end

  def handle_event("pick", %{"reply" => reply}, socket) do
    {:noreply, assign(socket, picked: reply)}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-lg flex-col gap-8 p-6">
      <.bubble variant="muted">
        <.bubble_content>
          Where should we meet?
        </.bubble_content>
      </.bubble>
      <.bubble variant="outline" align="end">
        <.bubble_content type="button" phx-click="pick" phx-value-reply="office" phx-target={@myself}>
          The office
        </.bubble_content>
      </.bubble>
      <.bubble variant="outline" align="end">
        <.bubble_content type="button" phx-click="pick" phx-value-reply="online" phx-target={@myself}>
          A call
        </.bubble_content>
      </.bubble>
      <.bubble variant="outline" align="end">
        <.bubble_content href="#">
          The shared document
        </.bubble_content>
      </.bubble>
      <p :if={@picked} id="bubble-picked" class="text-xs text-muted-foreground">
        {gettext("Picked: %{reply}", reply: @picked)}
      </p>
    </div>
    """
  end
end
```

### Mitikio

Emoji au vitufe vilivyobandikwa kwenye kona ya kiputo.

```elixir
defmodule MyAppWeb.BubbleReactions do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Bubble

  def mount(socket) do
    {:ok, assign(socket, liked: false)}
  end

  def handle_event("like", _params, socket) do
    {:noreply, update(socket, :liked, &(!&1))}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-lg flex-col gap-8 p-6">
      <.bubble variant="muted">
        <.bubble_content>
          The draft is ready for review.
        </.bubble_content>
        <.bubble_reactions>👍 ❤️ 🎉</.bubble_reactions>
      </.bubble>
      <.bubble variant="muted">
        <.bubble_content>
          Can we move the call to Thursday?
        </.bubble_content>
        <.bubble_reactions side="top" align="start">
          <button
            type="button"
            phx-click="like"
            phx-target={@myself}
            aria-label="Thumbs up"
            aria-pressed={@liked}
            class="rounded-sm px-1.5 py-0.5 text-sm transition-colors hover:bg-accent data-[on=true]:bg-accent"
            data-on={@liked}
          >
            👍
          </button>
          <button
            type="button"
            aria-label="Thumbs down"
            class="rounded-sm px-1.5 py-0.5 text-sm transition-colors hover:bg-accent"
          >
            👎
          </button>
        </.bubble_reactions>
      </.bubble>
      <.bubble variant="muted" align="end">
        <.bubble_content>
          Either day works for me.
        </.bubble_content>
        <.bubble_reactions>✅</.bubble_reactions>
      </.bubble>
    </div>
    """
  end
end
```

### Onyesha zaidi

Ujumbe mrefu unakatwa hadi mtu aombe kinachobaki.

```elixir
defmodule MyAppWeb.BubbleCollapsible do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.Collapsible

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md p-6">
      <.bubble variant="muted">
        <.bubble_content>
          The visit is booked for Tuesday morning.
          <.collapsible id="bubble-more">
            <.collapsible_trigger class="mt-1 text-sm font-medium underline underline-offset-4">
              Show more or less
            </.collapsible_trigger>
            <.collapsible_content>
              <p class="mt-2">
                Please have someone at home between 9 and 11, and keep the meter box unlocked so that the technician can reach it.
              </p>
            </.collapsible_content>
          </.collapsible>
        </.bubble_content>
      </.bubble>
    </div>
    """
  end
end
```

### Na kidokezo

Kidokezo kwenye hisia kinasema nani aliitikia.

```elixir
defmodule MyAppWeb.BubbleTooltip do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.Tooltip

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md p-6 pb-10">
      <.bubble variant="muted">
        <.bubble_content>The invoice is paid.</.bubble_content>
        <.bubble_reactions>
          <.tooltip id="bubble-tip">
            <.tooltip_trigger>
              <button
                type="button"
                aria-label={"👍 2 · " <> "Thumbs up from two people"}
                class="rounded-sm px-1.5 py-0.5 text-sm hover:bg-accent"
              >👍 2</button>
            </.tooltip_trigger>
            <.tooltip_content>Amina and Baraka</.tooltip_content>
          </.tooltip>
        </.bubble_reactions>
      </.bubble>
    </div>
    """
  end
end
```

### Na maelezo

Kitufe ndani ya kiputo hufungua maelezo pembeni.

```elixir
defmodule MyAppWeb.BubblePopover do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.Popover

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md p-6">
      <.bubble variant="muted">
        <.bubble_content>
          Your payment did not go through.
        </.bubble_content>
      </.bubble>
      <.popover id="bubble-why">
        <.popover_trigger for="bubble-why" variant="link" class="h-auto px-3 py-1">
          Why?
        </.popover_trigger>
        <.popover_content for="bubble-why" align="start" class="w-64 text-sm">
          The balance on the phone number was too low. Top up and try again.
        </.popover_content>
      </.popover>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Upande wa mwanzo uko kulia.

```elixir
defmodule MyAppWeb.BubbleRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Bubble

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="flex w-full max-w-md flex-col gap-3 p-6">
      <.bubble variant="muted">
        <.bubble_content>Good morning.</.bubble_content>
      </.bubble>
      <.bubble align="end">
        <.bubble_content>Good morning, how can we help?</.bubble_content>
      </.bubble>
    </div>
    """
  end
end
```

## Kuhusu

HTML tu, hakuna JavaScript. Kibonge ni pana kama maudhui yake hadi
asilimia 80 ya safu. Ndani ya `message` ya `align="end"` — au kwa `align`
yake yenyewe — hukaa ukingoni mwa mwisho; `variant="ghost"` hupuuza kikomo
cha upana ili maandiko yajae safu.

```heex
<.bubble variant="muted">
  <.bubble_content>Nipo njiani.</.bubble_content>
  <.bubble_reactions>👍</.bubble_reactions>
</.bubble>
<.bubble variant="outline" align="end">
  <.bubble_content type="button" phx-click="pick">Jibu la haraka</.bubble_content>
</.bubble>
```

`variant` ni `default` (ya msingi), `secondary`, `muted`, `tinted` (mwangaza
mwepesi wa rangi ya msingi), `outline`, `ghost` (hakuna kibonge — maandiko
marefu yanasomwa kama aya) na `destructive`.

`bubble_content` ndicho kibonge chenyewe. Kwa `navigate`, `patch` au `href`
hugeuka kiungo, kwa `type` kitufe — kibonge chote huwa lengo la kubofya, kwa
majibu ya haraka na kadhalika. `bubble_reactions` ni kipande kidogo cha
emoji au vitufe kilichobandikwa kwenye kona ya kibonge (`side` `top` au
`bottom`, `align` `start` au `end`); hupoteza pedi yake watoto wakiwa
vitufe.

`bubble_group` ni kwa mabonge bila `message` — mfululizo wa vipande, kwa
mfano katika kichaguzi.

## Marejeo ya API

### `<.bubble_group>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | `bubble` parts. |

### `<.bubble>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `variant` | `"default" \| "secondary" \| "muted" \| "tinted" \| "outline" \| "ghost" \| "destructive"` | `"default"` |  |
| `align` | `"start" \| "end"` | `"start"` | `end` pins the bubble to the end edge of the column. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | `bubble_content` and `bubble_reactions`. |

### `<.bubble_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `navigate` | `string` | `nil` | Renders a link that navigates (a new LiveView). |
| `patch` | `string` | `nil` | Renders a link that patches the current LiveView. |
| `href` | `string` | `nil` | Renders a plain link. |
| `type` | `string` | `nil` | Renders a `<button>` of this type (`button`, `submit`, `reset`) instead of a `div`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the `div`, the link or the button: `phx-click`, `aria-*`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | The message text. |

### `<.bubble_reactions>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `side` | `"top" \| "bottom"` | `"bottom"` | The bubble edge the reactions overlap. |
| `align` | `"start" \| "end"` | `"end"` | The corner the reactions pin to. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | Emoji, or `button`s of emoji. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Kibonge kilicho kiungo au kitufe hufikiwa kwa `Tab` na kuamilishwa kwa `Enter` au `Space`, kama kiungo au kitufe chochote.
