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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ aspectRatioImage() {
	<div id="example" class="w-full max-w-md p-6">
		@ui.AspectRatio(ui.AspectRatioProps{Ratio: "16/9", Class: "overflow-hidden rounded-lg bg-muted"}) {
			<img
				src={ templ.SafeURL(aspectRatioPicture) }
				alt="Hills under a pale sun"
				class="size-full object-cover"
			/>
		}
	</div>
}

const aspectRatioPicture = "data:image/svg+xml,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20viewBox%3D%220%200%20160%2090%22%20preserveAspectRatio%3D%22xMidYMid%20slice%22%3E%3Crect%20width%3D%22160%22%20height%3D%2290%22%20fill%3D%22hsl%28215%2025%25%2062%25%29%22%2F%3E%3Ccircle%20cx%3D%22120%22%20cy%3D%2225%22%20r%3D%2210%22%20fill%3D%22hsl%2845%2090%25%2085%25%29%22%2F%3E%3Cpath%20d%3D%22M0%2090%2050%2040l30%2030%2025-20%2055%2040z%22%20fill%3D%22hsl%28215%2030%25%2038%25%29%22%2F%3E%3C%2Fsvg%3E"
```

## Installation

```bash
mix moja_ui.add aspect_ratio
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ aspectRatioSquare() {
	<div id="example" class="flex flex-wrap items-start gap-6 p-6">
		<div class="w-40">
			@ui.AspectRatio(ui.AspectRatioProps{
				Ratio: "1/1",
				Class: "rounded-lg bg-muted text-sm text-foreground",
				Attrs: templ.Attributes{"id": "example-square"},
			}) {
				<span class="absolute inset-0 flex items-center justify-center">1/1</span>
			}
		</div>
		<div class="w-56">
			@ui.AspectRatio(ui.AspectRatioProps{
				Ratio: "4/3",
				Class: "rounded-lg bg-muted text-sm text-foreground",
				Attrs: templ.Attributes{"id": "example-four-three"},
			}) {
				<span class="absolute inset-0 flex items-center justify-center">4/3</span>
			}
		</div>
	</div>
}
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ aspectRatioPortrait() {
	<div id="example" class="w-full max-w-48 p-6">
		@ui.AspectRatio(ui.AspectRatioProps{Ratio: "9/16", Class: "overflow-hidden rounded-lg bg-muted"}) {
			<div class="flex size-full items-center justify-center text-muted-foreground">
				@ui.Icon(ui.IconProps{Name: "image", Class: "size-8"})
				<span class="sr-only">Portrait placeholder</span>
			</div>
		}
	</div>
}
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ aspectRatioRTL() {
	<div id="example" dir="rtl" class="w-full max-w-sm p-6">
		@ui.AspectRatio(ui.AspectRatioProps{Ratio: "16/9", Class: "overflow-hidden rounded-lg bg-muted"}) {
			<div class="flex size-full items-center justify-center gap-2 text-sm text-muted-foreground">
				@ui.Icon(ui.IconProps{Name: "image"})
				Cover picture
			</div>
		}
	</div>
}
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

## API Reference (Go)

### `ui.AspectRatio`

`AspectRatio(p AspectRatioProps)`

AspectRatio renders a box that keeps a width-to-height ratio.

| Field | Type | Description |
| --- | --- | --- |
| `Ratio` | `string` | Ratio is width and height as "16/9", "4/3", "1/1", or a single positive number such as "1.5". |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: none

No keys of its own. It is not focusable.
