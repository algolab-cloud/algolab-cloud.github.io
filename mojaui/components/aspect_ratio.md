# Aspect Ratio

A box that keeps a width-to-height ratio, such as 16/9, for an image or a video.

```elixir
defmodule MyAppWeb.AspectRatioImage do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AspectRatio

  # A picture drawn in the page, so the example needs no network.
  defp picture do
    svg =
      ~s|<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 160 90" preserveAspectRatio="xMidYMid slice">| <>
        ~s|<rect width="160" height="90" fill="hsl(215 25% 62%)"/>| <>
        ~s|<circle cx="120" cy="25" r="10" fill="hsl(45 90% 85%)"/>| <>
        ~s|<path d="M0 90 50 40l30 30 25-20 55 40z" fill="hsl(215 30% 38%)"/></svg>|

    "data:image/svg+xml," <> URI.encode(svg, &URI.char_unreserved?/1)
  end

  def render(assigns) do
    assigns = assign(assigns, :picture, picture())

    ~H"""
    <div id={@id} class="w-full max-w-md p-6">
      <.aspect_ratio ratio="16/9" class="overflow-hidden rounded-lg bg-muted">
        <img
          src={@picture}
          alt="Hills under a pale sun"
          class="size-full object-cover"
        />
      </.aspect_ratio>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add aspect_ratio
```

## Usage

```heex
<.aspect_ratio ratio="16/9" class="overflow-hidden rounded-lg bg-muted">
  <img src="/images/cover.jpg" alt="A cover picture" class="size-full object-cover" />
</.aspect_ratio>
```

`ratio` is width over height, such as `"16/9"`, `"4/3"` or `"1/1"`. Set the width on the box; the height follows.

## Accessibility

The box adds no meaning of its own, so give the image inside it its own `alt` text.

## Examples

### Square and 4/3

The same box as a square and as 4 by 3.

```elixir
defmodule MyAppWeb.AspectRatioSquare do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AspectRatio

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-start gap-6 p-6">
      <div class="w-40">
        <.aspect_ratio
          ratio="1/1"
          id={"#{@id}-square"}
          class="rounded-lg bg-muted text-sm text-foreground"
        >
          <span class="absolute inset-0 flex items-center justify-center">1/1</span>
        </.aspect_ratio>
      </div>
      <div class="w-56">
        <.aspect_ratio
          ratio="4/3"
          id={"#{@id}-four-three"}
          class="rounded-lg bg-muted text-sm text-foreground"
        >
          <span class="absolute inset-0 flex items-center justify-center">4/3</span>
        </.aspect_ratio>
      </div>
    </div>
    """
  end
end
```

### Portrait

A tall ratio such as 9 by 16, for a phone photo or a story.

```elixir
defmodule MyAppWeb.AspectRatioPortrait do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AspectRatio
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-48 p-6">
      <.aspect_ratio ratio="9/16" class="overflow-hidden rounded-lg bg-muted">
        <div class="flex size-full items-center justify-center text-muted-foreground">
          <.icon name="image" class="size-8" />
          <span class="sr-only">Portrait placeholder</span>
        </div>
      </.aspect_ratio>
    </div>
    """
  end
end
```

### Right to left

The box keeps its ratio in either direction.

```elixir
defmodule MyAppWeb.AspectRatioRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AspectRatio
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-sm p-6">
      <.aspect_ratio ratio="16/9" class="overflow-hidden rounded-lg bg-muted">
        <div class="flex size-full items-center justify-center gap-2 text-sm text-muted-foreground">
          <.icon name="image" />
          Cover picture
        </div>
      </.aspect_ratio>
    </div>
    """
  end
end
```

## About

Markup only, no JavaScript. It sets the CSS `aspect-ratio` property on a block
as wide as its parent, so the height follows the width. Nothing is measured in
the browser.

    <.aspect_ratio ratio="16/9" class="overflow-hidden rounded-lg bg-muted">
      <img src={@cover} alt={@title} class="size-full object-cover" />
    </.aspect_ratio>

`ratio` is a width and a height written `"16/9"`, `"4/3"` or `"1/1"`, or one
number (`"1.5"`, `1.5`). Anything else raises an `ArgumentError`, because the
value goes into a `style` attribute. The content is not sized for you: give an
image `size-full` and `object-cover`, or `object-contain` to keep all of it.

## API Reference

### `<.aspect_ratio>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `ratio` | `any` | `"16/9"` | The width and height as `"16/9"`, or one number such as `"1.5"` or `1.5`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## Keyboard

Pattern: none

No keys of its own. It is not focusable.
