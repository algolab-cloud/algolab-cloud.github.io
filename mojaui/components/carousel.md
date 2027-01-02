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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openCarouselBasic() Example { return &carouselBasic{} }

type carouselBasic struct{ count int }

func (c *carouselBasic) tick(n int) { c.count = n }

templ (c *carouselBasic) view() {
	<div id="example" data-tick={ strconv.Itoa(c.count) } class="flex w-full min-w-0 items-center justify-center p-6 px-16">
		@ui.Carousel(ui.CarouselProps{
			ID:    "carousel-basic",
			Label: "Photos",
			Class: "w-full min-w-0 max-w-xs",
		}) {
			@ui.CarouselContent(ui.PartProps{}) {
				for n := 1; n <= 5; n++ {
					@ui.CarouselItem(ui.CarouselItemProps{}) {
						<div class="p-1">
							<div class="flex aspect-square items-center justify-center rounded-xl border bg-card p-6 text-card-foreground shadow-sm">
								<span class="text-4xl font-semibold">{ strconv.Itoa(n) }</span>
							</div>
						</div>
					}
				}
			}
			@ui.CarouselPrevious(ui.CarouselNavProps{})
			@ui.CarouselNext(ui.CarouselNavProps{})
		}
	</div>
}
```

## Installation

```bash
mix moja_ui.add carousel
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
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

```templ
package main

import (
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ carouselSizes() {
	<div id="example" class="flex w-full min-w-0 items-center justify-center p-6 px-16">
		@ui.Carousel(ui.CarouselProps{
			ID:    "carousel-sizes",
			Label: "Gallery",
			Class: "w-full min-w-0 max-w-sm [--carousel-gap:0.25rem]",
		}) {
			@ui.CarouselContent(ui.PartProps{}) {
				for n := 1; n <= 6; n++ {
					@ui.CarouselItem(ui.CarouselItemProps{Class: "basis-1/3"}) {
						<div class="p-1">
							<div class="flex aspect-square items-center justify-center rounded-xl border bg-card p-6 text-card-foreground shadow-sm">
								<span class="text-3xl font-semibold">{ strconv.Itoa(n) }</span>
							</div>
						</div>
					}
				}
			}
			@ui.CarouselPrevious(ui.CarouselNavProps{})
			@ui.CarouselNext(ui.CarouselNavProps{})
		}
	</div>
}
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

```templ
package main

import (
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ carouselSpacing() {
	<div id="example" class="flex w-full min-w-0 justify-center p-6 px-16">
		@ui.Carousel(ui.CarouselProps{
			ID:    "carousel-spacing",
			Label: "Numbers",
			Class: "w-full max-w-xs",
		}) {
			@ui.CarouselContent(ui.PartProps{Class: "-ms-2"}) {
				for n := 1; n <= 8; n++ {
					@ui.CarouselItem(ui.CarouselItemProps{Class: "basis-1/3 ps-2"}) {
						<div class="flex aspect-square items-center justify-center rounded-xl border text-xl font-semibold">
							{ strconv.Itoa(n) }
						</div>
					}
				}
			}
			@ui.CarouselPrevious(ui.CarouselNavProps{})
			@ui.CarouselNext(ui.CarouselNavProps{})
		}
	</div>
}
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openCarouselLoop() Example { return &carouselLoop{} }

type carouselLoop struct{ count int }

func (c *carouselLoop) tick(n int) { c.count = n }

templ (c *carouselLoop) view() {
	<div id="example" data-tick={ strconv.Itoa(c.count) } class="flex w-full min-w-0 justify-center p-6 px-16">
		@ui.Carousel(ui.CarouselProps{
			ID:    "carousel-loop",
			Label: "Photos in a circle",
			Loop:  true,
			Class: "w-full min-w-0 max-w-md sm:[--per-view:3]",
		}) {
			@ui.CarouselContent(ui.PartProps{}) {
				for n := 1; n <= 6; n++ {
					@ui.CarouselItem(ui.CarouselItemProps{}) {
						<div class="p-1">
							<div class="flex aspect-square items-center justify-center rounded-xl border bg-card p-6 text-card-foreground shadow-sm">
								<span class="text-3xl font-semibold">{ strconv.Itoa(n) }</span>
							</div>
						</div>
					}
				}
			}
			@ui.CarouselPrevious(ui.CarouselNavProps{})
			@ui.CarouselNext(ui.CarouselNavProps{})
		}
	</div>
}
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openCarouselStart() Example { return &carouselStart{slide: 2} }

type carouselStart struct{ slide, count int }

func (c *carouselStart) tick(n int) { c.count = n }

func (c *carouselStart) handle(e *Event) {
	switch e.Name {
	case "moved":
		c.slide = e.int("value")
	case "first":
		c.slide = 0
	}
}

templ (c *carouselStart) view() {
	<div id="example" data-tick={ strconv.Itoa(c.count) } class="flex w-full min-w-0 flex-col items-center gap-4 p-6 px-16">
		@ui.Carousel(ui.CarouselProps{
			ID:       "carousel-start",
			Label:    "Strip of photos",
			Value:    new(c.slide),
			Align:    "center",
			OnChange: moja.Post("moved"),
			Class:    "w-full min-w-0 max-w-sm",
		}) {
			@ui.CarouselContent(ui.PartProps{}) {
				for n := 1; n <= 5; n++ {
					@ui.CarouselItem(ui.CarouselItemProps{Class: "basis-3/5"}) {
						<div class="p-1">
							<div class="flex aspect-square items-center justify-center rounded-xl border bg-card p-6 text-card-foreground shadow-sm">
								<span class="text-3xl font-semibold">{ strconv.Itoa(n) }</span>
							</div>
						</div>
					}
				}
			}
			@ui.CarouselPrevious(ui.CarouselNavProps{})
			@ui.CarouselNext(ui.CarouselNavProps{})
		}
		<div class="flex items-center gap-3">
			<p id="carousel-start-slide" class="text-sm text-muted-foreground tabular-nums">
				{ fmt.Sprintf("Slide %v of 5", c.slide+1) }
			</p>
			@ui.Button(ui.ButtonProps{
				ID:      "carousel-start-first",
				Variant: "outline",
				Size:    "sm",
				Attrs:   moja.OnClick(moja.Post("first")),
			}) {
				Back to the first
			}
		</div>
	</div>
}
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openCarouselAutoplay() Example { return &carouselAutoplay{} }

type carouselAutoplay struct{ count int }

func (c *carouselAutoplay) tick(n int) { c.count = n }

templ (c *carouselAutoplay) view() {
	<div id="example" data-tick={ strconv.Itoa(c.count) } class="flex w-full min-w-0 justify-center p-6 px-16">
		@ui.Carousel(ui.CarouselProps{
			ID:       "carousel-autoplay",
			Label:    "Photos that change by themselves",
			Autoplay: new(3000),
			Loop:     true,
			Class:    "w-full min-w-0 max-w-xs",
		}) {
			@ui.CarouselContent(ui.PartProps{}) {
				for n := 1; n <= 5; n++ {
					@ui.CarouselItem(ui.CarouselItemProps{}) {
						<div class="p-1">
							<div class="flex aspect-square items-center justify-center rounded-xl border bg-card p-6 text-card-foreground shadow-sm">
								<span class="text-3xl font-semibold">{ strconv.Itoa(n) }</span>
							</div>
						</div>
					}
				}
			}
			@ui.CarouselPlay(ui.CarouselPlayProps{})
			@ui.CarouselPrevious(ui.CarouselNavProps{})
			@ui.CarouselNext(ui.CarouselNavProps{})
		}
	</div>
}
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

```templ
package main

import (
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ carouselVertical() {
	<div id="example" class="flex items-center justify-center px-6 py-16">
		@ui.Carousel(ui.CarouselProps{
			ID:          "carousel-vertical",
			Orientation: "vertical",
			Label:       "News",
			Class:       "w-full max-w-xs [--carousel-gap:0.25rem]",
		}) {
			@ui.CarouselContent(ui.PartProps{Class: "h-[200px]"}) {
				for n := 1; n <= 5; n++ {
					@ui.CarouselItem(ui.CarouselItemProps{Class: "basis-1/2"}) {
						<div class="p-1">
							<div class="flex items-center justify-center rounded-xl border bg-card p-6 text-card-foreground shadow-sm">
								<span class="text-3xl font-semibold">{ strconv.Itoa(n) }</span>
							</div>
						</div>
					}
				}
			}
			@ui.CarouselPrevious(ui.CarouselNavProps{})
			@ui.CarouselNext(ui.CarouselNavProps{})
		}
	</div>
}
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openCarouselServerIndex() Example { return &carouselServerIndex{} }

type carouselServerIndex struct{ index, changes int }

func (c *carouselServerIndex) handle(e *Event) {
	if e.Name == "moved" {
		c.index = e.int("value")
		c.changes++
	}
}

templ (c *carouselServerIndex) view() {
	<div id="example" class="flex w-full min-w-0 flex-col items-center gap-4 p-6 px-16">
		@ui.Carousel(ui.CarouselProps{
			ID:       "carousel-server",
			Label:    "Reports",
			Class:    "w-full min-w-0 max-w-xs",
			OnChange: moja.Post("moved"),
		}) {
			@ui.CarouselContent(ui.PartProps{}) {
				for n := 1; n <= 5; n++ {
					@ui.CarouselItem(ui.CarouselItemProps{}) {
						<div class="p-1">
							<div class="flex aspect-square items-center justify-center rounded-xl border bg-card p-6 text-card-foreground shadow-sm">
								<span class="text-4xl font-semibold">{ strconv.Itoa(n) }</span>
							</div>
						</div>
					}
				}
			}
			@ui.CarouselPrevious(ui.CarouselNavProps{})
			@ui.CarouselNext(ui.CarouselNavProps{})
		}
		<p id="carousel-server-index" class="text-sm text-muted-foreground">
			{ fmt.Sprintf("Slide %v, %v updates", c.index, c.changes) }
		</p>
	</div>
}
```

### Dots

A dot for each slide. Press one to go to its slide.

```elixir
defmodule MyAppWeb.CarouselDots do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Carousel

  @impl true
  def mount(socket), do: {:ok, assign(socket, :tick, 0)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} data-tick={@tick} class="w-full max-w-xs p-6">
      <.carousel id="carousel-dots" label="Photos with dots">
        <.carousel_content>
          <.carousel_item :for={n <- 1..5}>
            <div class="flex aspect-video items-center justify-center rounded-xl border bg-card text-card-foreground shadow-sm">
              <span class="text-4xl font-semibold">{n}</span>
            </div>
          </.carousel_item>
        </.carousel_content>
        <.carousel_dots count={5} />
      </.carousel>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openCarouselDots() Example { return &carouselDots{} }

type carouselDots struct{ count int }

func (c *carouselDots) tick(n int) { c.count = n }

templ (c *carouselDots) view() {
	<div id="example" data-tick={ strconv.Itoa(c.count) } class="w-full max-w-xs p-6">
		@ui.Carousel(ui.CarouselProps{
			ID:    "carousel-dots",
			Label: "Photos with dots",
		}) {
			@ui.CarouselContent(ui.PartProps{}) {
				for n := 1; n <= 5; n++ {
					@ui.CarouselItem(ui.CarouselItemProps{}) {
						<div class="flex aspect-video items-center justify-center rounded-xl border bg-card text-card-foreground shadow-sm">
							<span class="text-4xl font-semibold">{ strconv.Itoa(n) }</span>
						</div>
					}
				}
			}
			@ui.CarouselDots(ui.CarouselDotsProps{Count: 5})
		}
	</div>
}
```

### Small pictures

The slide in view stands out, and the small pictures go to the others.

```elixir
defmodule MyAppWeb.CarouselThumbnails do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Carousel

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md p-6">
      <.carousel
        id="carousel-thumbnails"
        label="Photos with small pictures"
        align="center"
        effect="scale"
        class="[--per-view:1.5]"
      >
        <.carousel_content>
          <.carousel_item :for={n <- 1..5}>
            <div class="flex aspect-video items-center justify-center rounded-xl border bg-card text-card-foreground shadow-sm">
              <span class="text-4xl font-semibold">{n}</span>
            </div>
          </.carousel_item>
        </.carousel_content>
        <.carousel_thumbnails>
          <.carousel_thumbnail :for={n <- 1..5} index={n - 1} hover="grow" class="size-10">
            <span class="flex size-full items-center justify-center bg-card text-sm font-medium">
              {n}
            </span>
          </.carousel_thumbnail>
        </.carousel_thumbnails>
      </.carousel>
    </div>
    """
  end
end
```

```templ
package main

import (
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ carouselThumbnails() {
	<div id="example" class="w-full max-w-md p-6">
		@ui.Carousel(ui.CarouselProps{
			ID:     "carousel-thumbnails",
			Label:  "Photos with small pictures",
			Align:  "center",
			Effect: "scale",
			Class:  "[--per-view:1.5]",
		}) {
			@ui.CarouselContent(ui.PartProps{}) {
				for n := 1; n <= 5; n++ {
					@ui.CarouselItem(ui.CarouselItemProps{}) {
						<div class="flex aspect-video items-center justify-center rounded-xl border bg-card text-card-foreground shadow-sm">
							<span class="text-4xl font-semibold">{ strconv.Itoa(n) }</span>
						</div>
					}
				}
			}
			@ui.CarouselThumbnails(ui.CarouselThumbnailsProps{}) {
				for n := 1; n <= 5; n++ {
					@ui.CarouselThumbnail(ui.CarouselThumbnailProps{Index: n - 1, Hover: "grow", Class: "size-10"}) {
						<span class="flex size-full items-center justify-center bg-card text-sm font-medium">
							{ strconv.Itoa(n) }
						</span>
					}
				}
			}
		}
	</div>
}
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

```templ
package main

import (
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ carouselRtl() {
	<div id="example" dir="rtl" class="flex w-full min-w-0 items-center justify-center p-6 px-16">
		@ui.Carousel(ui.CarouselProps{
			ID:    "carousel-rtl",
			Label: "Photos from right to left",
			Class: "w-full min-w-0 max-w-xs",
		}) {
			@ui.CarouselContent(ui.PartProps{}) {
				for n := 1; n <= 5; n++ {
					@ui.CarouselItem(ui.CarouselItemProps{}) {
						<div class="p-1">
							<div class="flex aspect-square items-center justify-center rounded-xl border bg-card p-6 text-card-foreground shadow-sm">
								<span class="text-4xl font-semibold">{ strconv.Itoa(n) }</span>
							</div>
						</div>
					}
				}
			}
			@ui.CarouselPrevious(ui.CarouselNavProps{})
			@ui.CarouselNext(ui.CarouselNavProps{})
		}
	</div>
}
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

### Where you are

`carousel_dots` draws a dot (or a `line`) for each slide and marks the one in view;
a press goes to that slide. `carousel_thumbnails` holds small pictures that do the same:

    <.carousel_dots count={length(@photos)} />

    <.carousel_thumbnails>
      <.carousel_thumbnail :for={{photo, i} <- Enum.with_index(@photos)} index={i}>
        <img src={photo.small} alt="" />
      </.carousel_thumbnail>
    </.carousel_thumbnails>

Both go inside the carousel, after `carousel_content`. With several slides in view the
last ones never come first, so give `count` the places the row can stop at: 5 slides
with 3 in view stop at 3.

`effect` sets the slide in view apart from its neighbours, for a row where they
show: `dim` makes them lighter, `scale` smaller too. It goes well with
`align="center"`.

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
| `effect` | `"none" \| "dim" \| "scale"` | `"none"` | How the neighbours of the slide in view look: lighter, or smaller too. |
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

### `<.carousel_dots>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `count` (Required) | `integer` | `—` | How many dots: the places the row can stop at. |
| `variant` | `"dot" \| "line"` | `"dot"` | A `dot` that grows wide for the slide in view, or a `line` of one width. |
| `label` | `string` | `nil` | The name of the group. Defaults to "Choose a slide" in the page's language. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.carousel_thumbnails>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | The name of the group. Defaults to "Choose a slide" in the page's language. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.carousel_thumbnail>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `index` (Required) | `integer` | `—` | The slide it goes to, counted from 0. |
| `label` | `string` | `nil` | The accessible name. Defaults to "Go to slide 1" in the page's language. |
| `hover` | `"none" \| "grow"` | `"none"` | `grow`: the picture grows a little under the pointer and with the keyboard focus. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | A picture with an empty `alt`. |

### `<.carousel_play>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `stop_label` | `string` | `nil` | Its name while the slides move. Defaults to "Stop the slides" in the page's language. |
| `play_label` | `string` | `nil` | Its name while they stand. Defaults to "Play the slides" in the page's language. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## API Reference (Go)

### `ui.Carousel`

`Carousel(p CarouselProps)`

Carousel is a region that holds slides and navigation controls.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | ID is required by the hook. |
| `Orientation` | `string` | horizontal (default) or vertical. |
| `Label` | `string` | Label is aria-label on the carousel region. |
| `Value` | `*int` | Value is the 0-based slide index to show. Changing it moves the carousel without sending an event back. |
| `PerView` | `int` | PerView is how many slides are visible at once (1..6, default 1). |
| `Align` | `string` | start (default) or center. |
| `Effect` | `string` | none (default), dim, or scale. |
| `Loop` | `bool` | Loop wraps around after the last slide. |
| `Autoplay` | `*int` | Autoplay advances slides automatically after this many milliseconds. |
| `OnChange` | `moja.JS` | OnChange is sent when the slide in view changes, with parameters id and value. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.CarouselContent`

`CarouselContent(p PartProps)`

CarouselContent is the scrolling row or column of slides.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.CarouselItem`

`CarouselItem(p CarouselItemProps)`

CarouselItem is one slide inside CarouselContent.

| Field | Type | Description |
| --- | --- | --- |
| `Label` | `string` | Label replaces the browser-generated "1 of 5" aria-label. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.CarouselPrevious`

`CarouselPrevious(p CarouselNavProps)`

CarouselPrevious is the button that moves to the previous slide.

| Field | Type | Description |
| --- | --- | --- |
| `Label` | `string` | The accessible name. Defaults to "Previous slide" in the page's language. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.CarouselNext`

`CarouselNext(p CarouselNavProps)`

CarouselNext is the button that moves to the next slide.

| Field | Type | Description |
| --- | --- | --- |
| `Label` | `string` | The accessible name. Defaults to "Next slide" in the page's language. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.CarouselDots`

`CarouselDots(p CarouselDotsProps)`

CarouselDots draws a dot or line for each slide stop.

| Field | Type | Description |
| --- | --- | --- |
| `Count` | `int` | How many dots: the places the row can stop at. |
| `Variant` | `string` | dot (default) or line. |
| `Label` | `string` | The name of the group. Defaults to "Choose a slide" in the page's language. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.CarouselThumbnails`

`CarouselThumbnails(p CarouselThumbnailsProps)`

CarouselThumbnails is a group of small preview buttons for the slides.

| Field | Type | Description |
| --- | --- | --- |
| `Label` | `string` | The name of the group. Defaults to "Choose a slide" in the page's language. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.CarouselThumbnail`

`CarouselThumbnail(p CarouselThumbnailProps)`

CarouselThumbnail is a preview button that jumps to slide Index.

| Field | Type | Description |
| --- | --- | --- |
| `Index` | `int` | The slide it goes to, counted from 0. |
| `Label` | `string` | The accessible name. Defaults to "Go to slide 1" in the page's language. |
| `Hover` | `string` | none (default) or grow. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.CarouselPlay`

`CarouselPlay(p CarouselPlayProps)`

CarouselPlay toggles autoplay on a carousel.

| Field | Type | Description |
| --- | --- | --- |
| `StopLabel` | `string` | Its name while the slides move. Defaults to "Stop the slides" in the page's language. |
| `PlayLabel` | `string` | Its name while they stand. Defaults to "Play the slides" in the page's language. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: Carousel

| Key | Action |
| --- | --- |
| `Tab` | Moves between the slides' row and the buttons |
| `Enter` | Activates the focused button: previous, next, a dot, a small picture, or play and stop |
| `Space` | Activates the focused button: previous, next, a dot, a small picture, or play and stop |
| `ArrowRight` | Shows the next slide (the previous one in `dir="rtl"`); vertical: `ArrowDown` |
| `ArrowLeft` | Shows the previous slide (the next one in `dir="rtl"`); vertical: `ArrowUp` |
