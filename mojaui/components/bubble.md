# Bubble

The coloured box a chat message is written on, with variants and reactions.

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

## Installation

```bash
mix moja_ui.add bubble
```

## Usage

```heex
<.bubble align="end">
  <.bubble_content>On my way.</.bubble_content>
</.bubble>
```

`variant` picks the surface and `align` the side.

## Composition

```text
bubble_group
└─ bubble
   ├─ bubble_content
   └─ bubble_reactions
```

## Accessibility

Label reaction buttons with words. Do not let the side or the colour be the only sign of who wrote; put the name near it.

## Bubble or message

A `bubble` is only the surface. `message` adds the avatar, the name and the time.

## Examples

### Variants

The seven surfaces, from primary to a plain ghost for long text.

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

### Alignment

align="start" or "end" puts a bubble on its side of the column.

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

### Group

Several messages from one person sit close together.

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

### Link and button

A bubble as a link or a button, for quick replies.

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

### Reactions

Emoji or buttons pinned to a corner of the bubble.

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

### Show more

A long message is cut short until the person asks for the rest.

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

### With a tooltip

A hint on the reaction says who reacted.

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

### With details

A button in the bubble opens the details beside it.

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

### Right to left

The start side is on the right.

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

## About

Markup only, no JavaScript. The look is shadcn/ui new-york v4's `bubble` and
its parts:

    <.bubble>
      <.bubble_content>On my way.</.bubble_content>
      <.bubble_reactions>👍</.bubble_reactions>
    </.bubble>

A bubble is as wide as its content up to 80 % of the column. Inside a
`message` with `align="end"` — or with its own `align="end"` — it sits at
the end edge; `variant="ghost"` ignores the width cap so the text can span
the column.

`variant` is `default` (primary), `secondary`, `muted`, `tinted` (a light
wash of the primary colour), `outline`, `ghost` (no box at all, for long
text that should read like a paragraph) and `destructive`.

`bubble_content` is the box itself. With `navigate`, `patch` or `href` it
renders a link, with `type` a button — the whole box becomes the click
target, for quick replies and similar. `bubble_reactions` is a small box
of emoji or buttons pinned to a corner of the bubble (`side` `top` or
`bottom`, `align` `start` or `end`); it drops its own padding when the
children are buttons.

`bubble_group` is for bubbles without the rest of a message — a run of
boxes, for instance in a picker.

## API Reference

### `<.bubble_group>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | `bubble` parts. |

### `<.bubble>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `variant` | `"default" \| "secondary" \| "muted" \| "tinted" \| "outline" \| "ghost" \| "destructive"` | `"default"` |  |
| `align` | `"start" \| "end"` | `"start"` | `end` pins the bubble to the end edge of the column. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | `bubble_content` and `bubble_reactions`. |

### `<.bubble_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `navigate` | `string` | `nil` | Renders a link that navigates (a new LiveView). |
| `patch` | `string` | `nil` | Renders a link that patches the current LiveView. |
| `href` | `string` | `nil` | Renders a plain link. |
| `type` | `string` | `nil` | Renders a `<button>` of this type (`button`, `submit`, `reset`) instead of a `div`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the `div`, the link or the button: `phx-click`, `aria-*`. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The message text. |

### `<.bubble_reactions>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `side` | `"top" \| "bottom"` | `"bottom"` | The bubble edge the reactions overlap. |
| `align` | `"start" \| "end"` | `"end"` | The corner the reactions pin to. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | Emoji, or `button`s of emoji. |

## Keyboard

Pattern: none

No keys of its own. A bubble that is a link or a button is reached with
