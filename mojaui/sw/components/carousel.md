# Carousel

Slaidi zinazosogea na kusimama mahali pake, zenye vitufe vya iliyotangulia na inayofuata, kwa mlalo au wima, zinazoweza kuzunguka na kusogea zenyewe.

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

## Usakinishaji

```bash
mix moja_ui.add carousel
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.carousel id="photos" label="Picha" class="mx-12 max-w-xs">
  <.carousel_content>
    <.carousel_item :for={n <- 1..3}>{n}</.carousel_item>
  </.carousel_content>
  <.carousel_previous />
  <.carousel_next />
</.carousel>
```

Vitufe viko nje ya carousel, kwa hiyo acha nafasi kwa `mx-12`.

## Muundo

```text
carousel
├─ carousel_content
│  └─ carousel_item
├─ carousel_play
├─ carousel_previous
└─ carousel_next
```

## Chaguo

```heex
<.carousel id="photos" label="Picha" loop per_view={2} class="md:[--per-view:3]">…</.carousel>
<.carousel id="photos" label="Picha" value={@slide} align="center" on_change="moved">…</.carousel>
<.carousel id="photos" label="Picha" autoplay={5000}>…<.carousel_play /></.carousel>
```

## Ufikikaji

Ipe carousel jina kwa `label`. Husogea yenyewe kwa `autoplay` tu; hapo weka `carousel_play` ndani, ili kila mtu aweze kuisimamisha.

## Carousel au scroll area

Carousel husimama kwenye slaidi nzima. `scroll_area` husogea kwa uhuru.

## Mifano

### Slaidi kadhaa

Slaidi kadhaa kwa pamoja kwa madarasa ya basis.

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

### Nafasi

Nafasi kati ya slaidi ni padding kwenye kila kipengee na margin hasi kwenye mstari.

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

### Kuzunguka

Baada ya slaidi ya mwisho huja ya kwanza. Tatu zinaonekana, moja kwenye simu.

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

### Mwanzo na katikati

Huanza kwenye slaidi ya tatu, katikati. Seva huisogeza kwa kitufe.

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

### Husogea yenyewe

Sekunde tatu kwa slaidi. Husubiri chini ya kipanya na kitovu, na kitufe huisimamisha.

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

### Wima

Slaidi katika safu wima.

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

### Ripoti ya slaidi kwa seva

Seva inaambiwa slaidi inayoonekana.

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

### Nukta

Nukta kwa kila slaidi. Bonyeza moja kwenda kwenye slaidi yake.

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

### Picha ndogo

Slaidi inayoonekana inajitokeza, na picha ndogo zinakupeleka kwenye nyingine.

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

### Kulia kwenda kushoto

Slaidi zinaenda kutoka kulia kwenda kushoto.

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

## Kuhusu

Maandishi ya HTML pamoja na kiunganishi cha ndani ya faili (`phx-hook=".Carousel"`), bila UI SDK. Slaidi ziko kwenye safu (au safu wima) inayosogea kwa CSS scroll-snap, kwa hiyo kutelezesha kidole, gurudumu na padi ya kugusa vyote hufanya kazi na kila mara husimama kwenye slaidi. Kiunganishi hufanya tu kile CSS haiwezi: husogeza slaidi moja kwa vitufe na vitufe vya mshale, huzima vitufe kwenye ncha, na huipa kila slaidi jina kama "1 kati ya 5".

```heex
<.carousel id="photos" label="Picha" class="mx-12 w-full max-w-xs">
  <.carousel_content>
    <.carousel_item :for={photo <- @photos}>…</.carousel_item>
  </.carousel_content>
  <.carousel_previous />
  <.carousel_next />
</.carousel>
```

Weka `orientation="vertical"` kwa safu wima (mpe `carousel_content` urefu, kwa mfano `class="h-[200px]"`). Weka `basis-1/2` au `basis-1/3` kwenye `carousel_item` ili kuonyesha slaidi kadhaa kwa pamoja. Vitufe viko nje ya karoseli, kama shadcn, kwa hiyo acha nafasi (`mx-12`). `dir="rtl"` hufanya kazi kama kwenye kipengele chochote: slaidi zinakwenda kutoka kulia kwenda kushoto, "iliyotangulia" iko kulia na vitufe vya mshale vinabadilishana.

Mzizi ni `role="region"` wenye `aria-roledescription="carousel"`, na kila slaidi ni `role="group"` yenye `aria-roledescription="slide"` na `aria-label` kama "2 kati ya 5". Mpe karoseli `label` ili iwe na jina. Slaidi yenye `label` yake huiweka.

Safu inayosogea ni mahali pa kitovu (`tabindex="0"`), kwa sababu inaweza kusogea na mtumiaji wa kibodi lazima aifikie. Vitufe vya mshale ndani ya karoseli husogeza slaidi moja, isipokuwa kwenye sehemu ya kuandika.

Pengo kati ya slaidi ni `--carousel-gap` (1rem). Libadilishe kwenye karoseli, si kwenye sehemu zake: `<.carousel class="[--carousel-gap:0.25rem]">`.

### Uko wapi

`carousel_dots` huchora nukta (au mstari, `line`) kwa kila slaidi na kutia alama inayoonekana; kubonyeza huenda kwenye slaidi hiyo. `carousel_thumbnails` hubeba picha ndogo zinazofanya vivyo hivyo:

```heex
<.carousel_dots count={length(@photos)} />

<.carousel_thumbnails>
  <.carousel_thumbnail :for={{photo, i} <- Enum.with_index(@photos)} index={i}>
    <img src={photo.small} alt="" />
  </.carousel_thumbnail>
</.carousel_thumbnails>
```

Zote huwekwa ndani ya karoseli, baada ya `carousel_content`. Slaidi kadhaa zikionekana kwa pamoja, za mwisho haziji mwanzoni kamwe, kwa hiyo ipe `count` idadi ya mahali safu inaweza kusimama: slaidi 5 zenye 3 zinazoonekana husimama mahali 3.

`effect` huitofautisha slaidi inayoonekana na majirani zake: `dim` huwafanya wafifie, `scale` huwafanya wadogo pia. Inafaa pamoja na `align="center"`.

## Marejeo ya API

### `<.carousel>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | Inahitajika: kiunganishi hupata slaidi na vitufe vyake kwa kitambulisho hiki. |
| `orientation` | `"horizontal" \| "vertical"` | `"horizontal"` | `horizontal` (kawaida) au `vertical`. `vertical` huweka slaidi kwenye safu wima. |
| `label` | `string` | `nil` | Jina la eneo (`aria-label`), kwa mfano "Picha". |
| `value` | `integer` | `nil` | Slaidi ya kuonyesha, kuanzia 0. Ikibadilishwa, karoseli husogea, na hakuna tukio linalorudi. |
| `per_view` | `1 \| 2 \| 3 \| 4 \| 5 \| 6` | `1` | Slaidi ngapi zionekane kwa pamoja, 1 hadi 6. Kwa skrini nyingine: `class="md:[--per-view:3]"`. |
| `align` | `"start" \| "center"` | `"start"` | `start` (kawaida), au `center` ili slaidi itulie katikati. |
| `effect` | `"none" \| "dim" \| "scale"` | `"none"` | Jinsi majirani wa slaidi inayoonekana wanavyoonekana: `none` (kawaida), `dim` au `scale`. |
| `loop` | `boolean` | `false` | Baada ya slaidi ya mwisho huja ya kwanza. |
| `autoplay` | `integer` | `nil` | Husogea yenyewe baada ya milisekunde hizo. Husubiri chini ya kipanya, kitovu kikiwa ndani na ukurasa ukiwa umefichwa, na haianzi kwa mtu aliyeomba mwendo mdogo. Weka `carousel_play` ndani. |
| `on_change` | `any` | `nil` | Jina la tukio au `%JS{}`, hutumwa slaidi inayoonekana ikibadilika: `%{"id" => id, "value" => index}`. `target` ni `phx-target` yake. |
| `target` | `any` | `nil` | `phx-target` for `on_change`. |
| `class` | `any` | `nil` | Madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | Sifa nyingine zinazowekwa kwenye mzizi: `dir`, `aria-labelledby` (badala ya `label`), `data-*`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | `carousel_content`, `carousel_previous` na `carousel_next`. |

### `<.carousel_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Madarasa ya ziada kwenye safu ya ndani, kwa mfano urefu wa karoseli wima. |
| `rest` | `global` | `—` | Sifa nyingine zinazowekwa kwenye safu ya ndani. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | Slaidi (`carousel_item`). |

### `<.carousel_item>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | Hubadilisha jina "1 kati ya 5" la slaidi hii. |
| `class` | `any` | `nil` | Madarasa ya ziada, kwa mfano `basis-1/2`. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | Maudhui ya slaidi. |

### `<.carousel_previous>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | Jina la kitufe. Kawaida ni "Slaidi iliyotangulia" kwa lugha ya ukurasa. |
| `class` | `any` | `nil` | Madarasa ya ziada. |
| `rest` | `global` | `—` | Sifa nyingine. |

### `<.carousel_next>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | Jina la kitufe. Kawaida ni "Slaidi inayofuata" kwa lugha ya ukurasa. |
| `class` | `any` | `nil` | Madarasa ya ziada. |
| `rest` | `global` | `—` | Sifa nyingine. |

### `<.carousel_dots>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `count` (Inahitajika) | `integer` | `—` | Nukta ngapi: idadi ya mahali safu inaweza kusimama. |
| `variant` | `"dot" \| "line"` | `"dot"` | `dot` (kawaida), inayopanuka kwa slaidi inayoonekana, au `line` yenye upana mmoja. |
| `label` | `string` | `nil` | Jina la kikundi. Kawaida ni "Chagua slaidi" kwa lugha ya ukurasa. |
| `class` | `any` | `nil` | Madarasa ya ziada. |
| `rest` | `global` | `—` | Sifa nyingine. |

### `<.carousel_thumbnails>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | Jina la kikundi. Kawaida ni "Chagua slaidi" kwa lugha ya ukurasa. |
| `class` | `any` | `nil` | Madarasa ya ziada. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | `carousel_thumbnail` moja kwa kila slaidi. |

### `<.carousel_thumbnail>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `index` (Inahitajika) | `integer` | `—` | Slaidi inayokwenda, kuanzia 0. |
| `label` | `string` | `nil` | Jina la kitufe. Kawaida ni "Nenda kwenye slaidi 1" kwa lugha ya ukurasa. |
| `hover` | `"none" \| "grow"` | `"none"` | `none` au `grow`: picha inakua kidogo chini ya kielekezi na kwa kitovu cha kibodi. |
| `class` | `any` | `nil` | Madarasa ya ziada. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | Picha yenye `alt` tupu. |

### `<.carousel_play>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `stop_label` | `string` | `nil` | Jina lake slaidi zikisogea. Kawaida ni "Simamisha slaidi". |
| `play_label` | `string` | `nil` | Jina lake zikiwa zimesimama. Kawaida ni "Endesha slaidi". |
| `class` | `any` | `nil` | Madarasa ya ziada. |
| `rest` | `global` | `—` | Sifa nyingine. |

## Marejeo ya API (Go)

### `ui.Carousel`

`Carousel(p CarouselProps)`

Carousel is a region that holds slides and navigation controls.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Inahitajika: kiunganishi hupata slaidi na vitufe vyake kwa kitambulisho hiki. |
| `Orientation` | `string` | `horizontal` (kawaida) au `vertical`. `vertical` huweka slaidi kwenye safu wima. |
| `Label` | `string` | Jina la eneo (`aria-label`), kwa mfano "Picha". |
| `Value` | `*int` | Slaidi ya kuonyesha, kuanzia 0. Ikibadilishwa, karoseli husogea, na hakuna tukio linalorudi. |
| `PerView` | `int` | Slaidi ngapi zionekane kwa pamoja, 1 hadi 6. Kwa skrini nyingine: `class="md:[--per-view:3]"`. |
| `Align` | `string` | `start` (kawaida), au `center` ili slaidi itulie katikati. |
| `Effect` | `string` | Jinsi majirani wa slaidi inayoonekana wanavyoonekana: `none` (kawaida), `dim` au `scale`. |
| `Loop` | `bool` | Baada ya slaidi ya mwisho huja ya kwanza. |
| `Autoplay` | `*int` | Autoplay advances slides automatically after this many milliseconds. |
| `OnChange` | `moja.JS` | OnChange is sent when the slide in view changes, with parameters id and value. |
| `Class` | `string` | Madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.CarouselContent`

`CarouselContent(p PartProps)`

CarouselContent is the scrolling row or column of slides.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | Madarasa ya ziada kwenye safu ya ndani, kwa mfano urefu wa karoseli wima. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.CarouselItem`

`CarouselItem(p CarouselItemProps)`

CarouselItem is one slide inside CarouselContent.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Label` | `string` | Hubadilisha jina "1 kati ya 5" la slaidi hii. |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.CarouselPrevious`

`CarouselPrevious(p CarouselNavProps)`

CarouselPrevious is the button that moves to the previous slide.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Label` | `string` | Jina la kitufe. Kawaida ni "Slaidi iliyotangulia" kwa lugha ya ukurasa. |
| `Class` | `string` | Madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.CarouselNext`

`CarouselNext(p CarouselNavProps)`

CarouselNext is the button that moves to the next slide.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Label` | `string` | Jina la kitufe. Kawaida ni "Slaidi inayofuata" kwa lugha ya ukurasa. |
| `Class` | `string` | Madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.CarouselDots`

`CarouselDots(p CarouselDotsProps)`

CarouselDots draws a dot or line for each slide stop.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Count` | `int` | Nukta ngapi: idadi ya mahali safu inaweza kusimama. |
| `Variant` | `string` | `dot` (kawaida), inayopanuka kwa slaidi inayoonekana, au `line` yenye upana mmoja. |
| `Label` | `string` | Jina la kikundi. Kawaida ni "Chagua slaidi" kwa lugha ya ukurasa. |
| `Class` | `string` | Madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.CarouselThumbnails`

`CarouselThumbnails(p CarouselThumbnailsProps)`

CarouselThumbnails is a group of small preview buttons for the slides.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Label` | `string` | Jina la kikundi. Kawaida ni "Chagua slaidi" kwa lugha ya ukurasa. |
| `Class` | `string` | Madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.CarouselThumbnail`

`CarouselThumbnail(p CarouselThumbnailProps)`

CarouselThumbnail is a preview button that jumps to slide Index.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Index` | `int` | Slaidi inayokwenda, kuanzia 0. |
| `Label` | `string` | Jina la kitufe. Kawaida ni "Nenda kwenye slaidi 1" kwa lugha ya ukurasa. |
| `Hover` | `string` | none (default) or grow. |
| `Class` | `string` | Madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.CarouselPlay`

`CarouselPlay(p CarouselPlayProps)`

CarouselPlay toggles autoplay on a carousel.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `StopLabel` | `string` | Jina lake slaidi zikisogea. Kawaida ni "Simamisha slaidi". |
| `PlayLabel` | `string` | Jina lake zikiwa zimesimama. Kawaida ni "Endesha slaidi". |
| `Class` | `string` | Madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: Carousel

| Kitufe | Kitendo |
| --- | --- |
| `Tab` | Huhamisha kitovu kati ya safu ya slaidi na vitufe |
| `Enter` | Huwasha kitufe chenye kitovu: iliyotangulia, inayofuata, nukta, picha ndogo, au endesha na simamisha |
| `Space` | Huwasha kitufe chenye kitovu: iliyotangulia, inayofuata, nukta, picha ndogo, au endesha na simamisha |
| `ArrowRight` | Huonyesha slaidi inayofuata (iliyotangulia kwa `dir="rtl"`); wima: `ArrowDown` |
| `ArrowLeft` | Huonyesha slaidi iliyotangulia (inayofuata kwa `dir="rtl"`); wima: `ArrowUp` |
