# Carousel

Slides that scroll and snap, with previous and next buttons, in a row or a column, that can go round and move by themselves.

```elixir
defmodule MyAppWeb.CarouselBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Carousel

  def render(assigns) do
    ~H"""
    <div id={@id} data-tick={@tick} class="flex w-full min-w-0 items-center justify-center p-6 px-16">
      <.carousel
        id="carousel-basic"
        label="Photos"
        class="w-full min-w-0 max-w-xs"
      >
        <.carousel_content>
          <.carousel_item :for={n <- 1..5}>
            <div class="p-1">
              <div class="flex aspect-square items-center justify-center rounded-xl border bg-card p-6 text-card-foreground shadow-sm">
                <span class="text-4xl font-semibold">{n}</span>
              </div>
            </div>
          </.carousel_item>
        </.carousel_content>
        <.carousel_previous />
        <.carousel_next />
      </.carousel>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add carousel
```

## Usage

```heex
<.carousel id="photos" label="Photos" class="mx-12 max-w-xs">
  <.carousel_content>
    <.carousel_item :for={n <- 1..3}>{n}</.carousel_item>
  </.carousel_content>
  <.carousel_previous />
  <.carousel_next />
</.carousel>
```

The buttons sit outside the carousel, so leave room with `mx-12`.

## Composition

```text
carousel
├─ carousel_content
│  └─ carousel_item
├─ carousel_play
├─ carousel_previous
└─ carousel_next
```

## Options

```heex
<.carousel id="photos" label="Photos" loop per_view={2} class="md:[--per-view:3]">…</.carousel>
<.carousel id="photos" label="Photos" value={@slide} align="center" on_change="moved">…</.carousel>
<.carousel id="photos" label="Photos" autoplay={5000}>…<.carousel_play /></.carousel>
```

## Accessibility

Name the carousel with `label`. It moves on its own only with `autoplay`; then put a `carousel_play` inside, so that everyone can stop it.

## Carousel or scroll area

A carousel stops on whole slides. A `scroll_area` scrolls freely.

## Examples

### Several slides

Several slides at once with basis classes.

```elixir
defmodule MyAppWeb.CarouselSizes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Carousel

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full min-w-0 items-center justify-center p-6 px-16">
      <.carousel
        id="carousel-sizes"
        label="Gallery"
        class="w-full min-w-0 max-w-sm [--carousel-gap:0.25rem]"
      >
        <.carousel_content>
          <.carousel_item :for={n <- 1..6} class="basis-1/3">
            <div class="p-1">
              <div class="flex aspect-square items-center justify-center rounded-xl border bg-card p-6 text-card-foreground shadow-sm">
                <span class="text-3xl font-semibold">{n}</span>
              </div>
            </div>
          </.carousel_item>
        </.carousel_content>
        <.carousel_previous />
        <.carousel_next />
      </.carousel>
    </div>
    """
  end
end
```

### Spacing

The gap between slides is a padding on each item and a negative margin on the row.

```elixir
defmodule MyAppWeb.CarouselSpacing do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Carousel

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full min-w-0 justify-center p-6 px-16">
      <.carousel id="carousel-spacing" label="Numbers" class="w-full max-w-xs">
        <.carousel_content class="-ms-2">
          <.carousel_item :for={n <- 1..8} class="basis-1/3 ps-2">
            <div class="flex aspect-square items-center justify-center rounded-xl border text-xl font-semibold">
              {n}
            </div>
          </.carousel_item>
        </.carousel_content>
        <.carousel_previous />
        <.carousel_next />
      </.carousel>
    </div>
    """
  end
end
```

### Round and round

After the last slide comes the first. Three are in view, one on a phone.

```elixir
defmodule MyAppWeb.CarouselLoop do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Carousel

  def render(assigns) do
    ~H"""
    <div id={@id} data-tick={@tick} class="flex w-full min-w-0 justify-center p-6 px-16">
      <.carousel
        id="carousel-loop"
        label="Photos in a circle"
        loop
        class="w-full min-w-0 max-w-md sm:[--per-view:3]"
      >
        <.carousel_content>
          <.carousel_item :for={n <- 1..6}>
            <div class="p-1">
              <div class="flex aspect-square items-center justify-center rounded-xl border bg-card p-6 text-card-foreground shadow-sm">
                <span class="text-3xl font-semibold">{n}</span>
              </div>
            </div>
          </.carousel_item>
        </.carousel_content>
        <.carousel_previous />
        <.carousel_next />
      </.carousel>
    </div>
    """
  end
end
```

### Start and centre

It starts at the third slide, in the middle. The server moves it with a button.

```elixir
defmodule MyAppWeb.CarouselStart do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Carousel
  import MyAppWeb.Components.UI.Button

  def mount(socket), do: {:ok, assign(socket, tick: 0, slide: 2)}

  def handle_event("moved", %{"value" => slide}, socket),
    do: {:noreply, assign(socket, :slide, slide)}

  def handle_event("first", _params, socket), do: {:noreply, assign(socket, :slide, 0)}

  def render(assigns) do
    ~H"""
    <div
      id={@id}
      data-tick={@tick}
      class="flex w-full min-w-0 flex-col items-center gap-4 p-6 px-16"
    >
      <.carousel
        id="carousel-start"
        label="Strip of photos"
        value={@slide}
        align="center"
        on_change="moved"
        target={@myself}
        class="w-full min-w-0 max-w-sm"
      >
        <.carousel_content>
          <.carousel_item :for={n <- 1..5} class="basis-3/5">
            <div class="p-1">
              <div class="flex aspect-square items-center justify-center rounded-xl border bg-card p-6 text-card-foreground shadow-sm">
                <span class="text-3xl font-semibold">{n}</span>
              </div>
            </div>
          </.carousel_item>
        </.carousel_content>
        <.carousel_previous />
        <.carousel_next />
      </.carousel>
      <div class="flex items-center gap-3">
        <p id="carousel-start-slide" class="text-sm text-muted-foreground tabular-nums">
          {gettext("Slide %{number} of 5", number: @slide + 1)}
        </p>
        <.button
          id="carousel-start-first"
          variant="outline"
          size="sm"
          phx-click="first"
          phx-target={@myself}
        >
          Back to the first
        </.button>
      </div>
    </div>
    """
  end
end
```

### Moves by itself

Three seconds a slide. It waits under the mouse and the focus, and the button stops it.

```elixir
defmodule MyAppWeb.CarouselAutoplay do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Carousel

  def render(assigns) do
    ~H"""
    <div id={@id} data-tick={@tick} class="flex w-full min-w-0 justify-center p-6 px-16">
      <.carousel
        id="carousel-autoplay"
        label="Photos that change by themselves"
        autoplay={3000}
        loop
        class="w-full min-w-0 max-w-xs"
      >
        <.carousel_content>
          <.carousel_item :for={n <- 1..5}>
            <div class="p-1">
              <div class="flex aspect-square items-center justify-center rounded-xl border bg-card p-6 text-card-foreground shadow-sm">
                <span class="text-3xl font-semibold">{n}</span>
              </div>
            </div>
          </.carousel_item>
        </.carousel_content>
        <.carousel_play />
        <.carousel_previous />
        <.carousel_next />
      </.carousel>
    </div>
    """
  end
end
```

### Vertical

Slides in a column.

```elixir
defmodule MyAppWeb.CarouselVertical do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Carousel

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center justify-center px-6 py-16">
      <.carousel
        id="carousel-vertical"
        orientation="vertical"
        label="News"
        class="w-full max-w-xs [--carousel-gap:0.25rem]"
      >
        <.carousel_content class="h-[200px]">
          <.carousel_item :for={n <- 1..5} class="basis-1/2">
            <div class="p-1">
              <div class="flex items-center justify-center rounded-xl border bg-card p-6 text-card-foreground shadow-sm">
                <span class="text-3xl font-semibold">{n}</span>
              </div>
            </div>
          </.carousel_item>
        </.carousel_content>
        <.carousel_previous />
        <.carousel_next />
      </.carousel>
    </div>
    """
  end
end
```

### Slide index to the server

The server is told which slide is in view.

```elixir
defmodule MyAppWeb.CarouselServerIndex do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Carousel

  def mount(socket), do: {:ok, assign(socket, tick: 0, index: 0, changes: 0)}

  def handle_event("moved", %{"value" => index}, socket) do
    {:noreply, assign(socket, index: index, changes: socket.assigns.changes + 1)}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full min-w-0 flex-col items-center gap-4 p-6 px-16">
      <.carousel
        id="carousel-server"
        label="Reports"
        class="w-full min-w-0 max-w-xs"
        on_change="moved"
        target={@myself}
      >
        <.carousel_content>
          <.carousel_item :for={n <- 1..5}>
            <div class="p-1">
              <div class="flex aspect-square items-center justify-center rounded-xl border bg-card p-6 text-card-foreground shadow-sm">
                <span class="text-4xl font-semibold">{n}</span>
              </div>
            </div>
          </.carousel_item>
        </.carousel_content>
        <.carousel_previous />
        <.carousel_next />
      </.carousel>
      <p id="carousel-server-index" class="text-sm text-muted-foreground">
        {gettext("Slide %{index}, %{changes} updates",
          index: @index,
          changes: @changes
        )}
      </p>
    </div>
    """
  end
end
```

### Right to left

Slides run from right to left.

```elixir
defmodule MyAppWeb.CarouselRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Carousel

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="flex w-full min-w-0 items-center justify-center p-6 px-16">
      <.carousel
        id="carousel-rtl"
        label="Photos from right to left"
        class="w-full min-w-0 max-w-xs"
      >
        <.carousel_content>
          <.carousel_item :for={n <- 1..5}>
            <div class="p-1">
              <div class="flex aspect-square items-center justify-center rounded-xl border bg-card p-6 text-card-foreground shadow-sm">
                <span class="text-4xl font-semibold">{n}</span>
              </div>
            </div>
          </.carousel_item>
        </.carousel_content>
        <.carousel_previous />
        <.carousel_next />
      </.carousel>
    </div>
    """
  end
end
```

## About

Markup plus a colocated hook (`phx-hook=".Carousel"`), no UI SDK. The slides
sit in a row (or a column) that scrolls with CSS scroll-snap, so a swipe, the
wheel and a trackpad all work and always stop on a slide. The hook only does
what CSS cannot: it moves one slide for the buttons and the arrow keys,
disables the buttons at the ends, and labels each slide "1 of 5".

`on_change` is sent when the slide in view changes, however it changed —
a button, the arrow keys, a swipe or a wheel. It receives
`%{"id" => id, "value" => index}` with the 0-based index of the new slide.
Nothing is sent while the attribute is not set, and changing it sends no
event back.

- `value` is the slide to show, counted from 0. It is where the carousel
  starts, and the server moves it by changing it.
- `per_view` shows several slides at once, `1` to `6`. For another number on
  another screen set the variable by class: `class="md:[--per-view:3]"`.
- `align="center"` rests a slide in the middle, with its neighbours beside it.
- `loop` goes round: after the last slide comes the first. It needs two slides
  more than are in view; with fewer, the buttons scroll back instead.

### Moving by itself

`autoplay` is the time each slide stays, in milliseconds. It waits while the
mouse is over the carousel, while the focus is inside it, while a finger is on
it and while the page is hidden, and it does not start for a person who asked
for reduced motion. Content that moves needs a way to stop it, also on a
phone, so put a `carousel_play` button inside: it stops the slides until it is
pressed again. Do not put the only copy of anything important on a slide.

    <.carousel id="photos" label={gettext("Photos")} class="mx-12 w-full max-w-xs">
      <.carousel_content>
        <.carousel_item :for={photo <- @photos}>…</.carousel_item>
      </.carousel_content>
      <.carousel_previous />
      <.carousel_next />
    </.carousel>

Pass `orientation="vertical"` for a column (give `carousel_content` a height,
for example `class="h-[200px]"`). Put `basis-1/2` or `basis-1/3` on a
`carousel_item` to show several slides at once. The buttons sit outside the
carousel, as in shadcn, so leave room for them (`mx-12`). `dir="rtl"` works
as on any element: the slides run right to left, "previous" is on the right
and the arrow keys swap.

The root is `role="region"` with `aria-roledescription="carousel"`, and every
slide is `role="group"` with `aria-roledescription="slide"` and an
`aria-label` such as "2 of 5" (in Kiswahili "2 kati ya 5"). Give the carousel
a `label`, so it has a name. A slide with its own `label` keeps it.

The scrolling row is a tab stop (`tabindex="0"`), because it can scroll and a
keyboard user must be able to reach it. Arrow keys inside the carousel move
one slide, except in a text field.

## API Reference

### `<.carousel>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | Required: the hook finds its slides and buttons by it. |
| `orientation` | `"horizontal" \| "vertical"` | `"horizontal"` | `vertical` stacks the slides in a column; give `carousel_content` a height. |
| `label` | `string` | `nil` | The accessible name of the region (`aria-label`), for example "Photos". |
| `value` | `integer` | `nil` | The slide to show, from 0. Changing it moves the carousel, and sends no event back. |
| `per_view` | `1 \| 2 \| 3 \| 4 \| 5 \| 6` | `1` | How many slides are in view. A `basis-…` class on a `carousel_item` wins. |
| `align` | `"start" \| "center"` | `"start"` | Where a slide rests: at the start, or in the middle. |
| `loop` | `boolean` | `false` | After the last slide comes the first. |
| `autoplay` | `integer` | `nil` | Moves on by itself after so many milliseconds. Put a `carousel_play` inside. |
| `on_change` | `any` | `nil` | An event name or a `%JS{}`, sent when the slide in view changes: `%{"id" => id, "value" => index}`. |
| `target` | `any` | `nil` | `phx-target` for `on_change`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the root: `dir`, `aria-labelledby` (instead of `label`), `data-*`. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.carousel_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the inner row of slides. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.carousel_item>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | Replaces the "1 of 5" label of this slide. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.carousel_previous>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | The accessible name. Defaults to "Previous slide" in the page's language. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.carousel_next>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | The accessible name. Defaults to "Next slide" in the page's language. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.carousel_play>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `stop_label` | `string` | `nil` | Its name while the slides move. Defaults to "Stop the slides" in the page's language. |
| `play_label` | `string` | `nil` | Its name while they stand. Defaults to "Play the slides" in the page's language. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## Keyboard

Pattern: Carousel

| Key | Action |
| --- | --- |
| `Tab` | Moves between the slides' row and the buttons |
| `Enter` | Activates the focused button: previous, next, or play and stop |
| `Space` | Activates the focused button: previous, next, or play and stop |
| `ArrowRight` | Shows the next slide (the previous one in `dir="rtl"`); vertical: `ArrowDown` |
| `ArrowLeft` | Shows the previous slide (the next one in `dir="rtl"`); vertical: `ArrowUp` |
