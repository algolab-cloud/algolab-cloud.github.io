# Hover Card

A preview of what a link leads to, shown on hover and keyboard focus after a short delay.

```elixir
defmodule MyAppWeb.HoverCardBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.HoverCard
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="text-sm">
      <div class="flex items-center gap-1">
        <span>Written by</span>
        <.hover_card id="hover-card-basic">
          <.hover_card_trigger>
            <a
              id="hover-card-basic-link"
              href="#amani"
              class="font-medium underline underline-offset-4"
            >
              {"@amani"}
            </a>
          </.hover_card_trigger>
          <.hover_card_content class="w-80">
            <div class="flex justify-between gap-4">
              <span
                aria-hidden="true"
                class="flex size-10 shrink-0 items-center justify-center rounded-full bg-muted text-sm font-medium"
              >
                {"AM"}
              </span>
              <div class="space-y-1">
                <h4 class="text-sm font-semibold">{"@amani"}</h4>
                <p class="text-sm">
                  Amani Mushi designs forms and writes about them.
                </p>
                <div class="flex items-center gap-2 pt-2 text-xs text-muted-foreground">
                  <.icon name="calendar" class="size-4" />
                  <span>Joined December 2021</span>
                </div>
              </div>
            </div>
          </.hover_card_content>
        </.hover_card>
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ hoverCardBasic() {
	<div id="example" class="text-sm">
		<div class="flex items-center gap-1">
			<span>Written by</span>
			@ui.HoverCard(ui.HoverCardProps{ID: "hover-card-basic"}) {
				@ui.HoverCardTrigger(ui.PartProps{}) {
					<a
						id="hover-card-basic-link"
						href="#amani"
						class="font-medium underline underline-offset-4"
					>
						{ "@amani" }
					</a>
				}
				@ui.HoverCardContent(ui.HoverCardContentProps{Class: "w-80"}) {
					<div class="flex justify-between gap-4">
						<span
							aria-hidden="true"
							class="flex size-10 shrink-0 items-center justify-center rounded-full bg-muted text-sm font-medium"
						>
							AM
						</span>
						<div class="space-y-1">
							<h4 class="text-sm font-semibold">{ "@amani" }</h4>
							<p class="text-sm">
								Amani Mushi designs forms and writes about them.
							</p>
							<div class="flex items-center gap-2 pt-2 text-xs text-muted-foreground">
								@ui.Icon(ui.IconProps{Name: "calendar", Class: "size-4"})
								<span>Joined December 2021</span>
							</div>
						</div>
					</div>
				}
			}
		</div>
	</div>
}
```

## Installation

```bash
mix moja_ui.add hover_card
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

A `hover_card/1` previews what is behind a link. The trigger should be a real link or button, so the card also opens from the keyboard.

```heex
<.hover_card id="profile">
  <.hover_card_trigger>
    <a href="/team">Front desk</a>
  </.hover_card_trigger>
  <.hover_card_content>Answering calls until 18:00.</.hover_card_content>
</.hover_card>
```

## Composition

```text
hover_card
├── hover_card_trigger
└── hover_card_content
```

## Hover card, tooltip or popover

A tooltip names a control in a few words. A hover card previews where a link leads. A popover holds things to press or fill in. Never put the only copy of something important in a hover card: touch screens may not show it.

## Examples

### Delays

Set how long it waits before opening and before closing.

```elixir
defmodule MyAppWeb.HoverCardDelays do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.HoverCard
  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, open: false)}

  @impl true
  def handle_event("server-open", _params, socket), do: {:noreply, assign(socket, :open, true)}
  def handle_event("server-close", _params, socket), do: {:noreply, assign(socket, :open, false)}

  def handle_event("open-change", %{"open" => open}, socket),
    do: {:noreply, assign(socket, :open, open)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid gap-6 text-sm">
      <div class="flex flex-wrap items-center gap-6">
        <.hover_card
          :for={{key, label, delay, close_delay} <- cards()}
          id={"hover-card-#{key}"}
          delay={delay}
          close_delay={close_delay}
        >
          <.hover_card_trigger>
            <a
              id={"hover-card-#{key}-link"}
              href={"##{key}"}
              class="font-medium underline underline-offset-4"
            >
              {label}
            </a>
          </.hover_card_trigger>
          <.hover_card_content>
            <p>
              {gettext("Opens after %{open} ms, closes %{close} ms after you leave.",
                open: delay,
                close: close_delay
              )}
            </p>
          </.hover_card_content>
        </.hover_card>
      </div>
      <div class="flex flex-wrap items-center gap-4">
        <.hover_card
          id="hover-card-server"
          open={@open}
          on_open_change="open-change"
          target={@myself}
        >
          <.hover_card_trigger>
            <a
              id="hover-card-server-link"
              href="#server"
              class="font-medium underline underline-offset-4"
            >
              Server card
            </a>
          </.hover_card_trigger>
          <.hover_card_content>
            <p>The server can open this card too.</p>
          </.hover_card_content>
        </.hover_card>
        <.button
          id="hover-card-server-open"
          variant="outline"
          size="sm"
          phx-click="server-open"
          phx-target={@myself}
        >
          Open from the server
        </.button>
        <.button
          id="hover-card-server-close"
          variant="outline"
          size="sm"
          phx-click="server-close"
          phx-target={@myself}
        >
          Close from the server
        </.button>
      </div>
      <p id="hover-card-server-state" class="text-muted-foreground">
        {if @open,
          do: "The server sees the card open.",
          else: "The server sees the card closed."}
      </p>
      <p id="hover-card-tick" class="text-xs text-muted-foreground">
        {gettext("Server updates: %{count}", count: @tick)}
      </p>
    </div>
    """
  end

  defp cards do
    [
      {"instant", "No delay", 0, 0},
      {"default", "Default delay", 700, 300},
      {"slow", "Long delay", 1200, 600}
    ]
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openHoverCardDelays() Example { return &hoverCardDelays{} }

type hoverCardDelays struct {
	count int
	open  bool
}

func (h *hoverCardDelays) tick(n int) { h.count = n }

func (h *hoverCardDelays) handle(e *Event) {
	switch e.Name {
	case "server-open":
		h.open = true
	case "server-close":
		h.open = false
	case "open-change":
		h.open = e.get("open") == "true"
	}
}

templ (h *hoverCardDelays) view() {
	{{
		cards := []struct {
			key, label        string
			delay, closeDelay int
		}{
			{"instant", "No delay", 0, 0},
			{"default", "Default delay", 700, 300},
			{"slow", "Long delay", 1200, 600},
		}
	}}
	<div id="example" class="grid gap-6 text-sm">
		<div class="flex flex-wrap items-center gap-6">
			for _, c := range cards {
				@ui.HoverCard(ui.HoverCardProps{
					ID:         "hover-card-" + c.key,
					Delay:      new(c.delay),
					CloseDelay: new(c.closeDelay),
				}) {
					@ui.HoverCardTrigger(ui.PartProps{}) {
						<a
							id={ "hover-card-" + c.key + "-link" }
							href={ "#" + c.key }
							class="font-medium underline underline-offset-4"
						>
							{ c.label }
						</a>
					}
					@ui.HoverCardContent(ui.HoverCardContentProps{}) {
						<p>
							{ fmt.Sprintf("Opens after %v ms, closes %v ms after you leave.", c.delay, c.closeDelay) }
						</p>
					}
				}
			}
		</div>
		<div class="flex flex-wrap items-center gap-4">
			@ui.HoverCard(ui.HoverCardProps{
				ID:           "hover-card-server",
				Open:         h.open,
				OnOpenChange: moja.Post("open-change"),
			}) {
				@ui.HoverCardTrigger(ui.PartProps{}) {
					<a
						id="hover-card-server-link"
						href="#server"
						class="font-medium underline underline-offset-4"
					>
						Server card
					</a>
				}
				@ui.HoverCardContent(ui.HoverCardContentProps{}) {
					<p>The server can open this card too.</p>
				}
			}
			@ui.Button(ui.ButtonProps{
				ID:      "hover-card-server-open",
				Variant: "outline",
				Size:    "sm",
				Attrs:   moja.OnClick(moja.Post("server-open")),
			}) {
				Open from the server
			}
			@ui.Button(ui.ButtonProps{
				ID:      "hover-card-server-close",
				Variant: "outline",
				Size:    "sm",
				Attrs:   moja.OnClick(moja.Post("server-close")),
			}) {
				Close from the server
			}
		</div>
		<p id="hover-card-server-state" class="text-muted-foreground">
			if h.open {
				The server sees the card open.
			} else {
				The server sees the card closed.
			}
		</p>
		<p id="hover-card-tick" class="text-xs text-muted-foreground">
			{ fmt.Sprintf("Server updates: %v", h.count) }
		</p>
	</div>
}
```

### Positioning

The card can open on any side and line up with the start, middle or end of its trigger.

```elixir
defmodule MyAppWeb.HoverCardPositioning do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.HoverCard

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-20">
      <.hover_card
        :for={
          {align, label} <- [
            {"start", "Align start"},
            {"center", "Align centre"},
            {"end", "Align end"}
          ]
        }
        id={"#{@id}-#{align}"}
        delay={100}
      >
        <.hover_card_trigger>
          <.button variant="outline">{label}</.button>
        </.hover_card_trigger>
        <.hover_card_content align={align} side="top">
          <p class="text-sm">This card sits above its button.</p>
        </.hover_card_content>
      </.hover_card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ hoverCardPositioning() {
	{{
		items := []struct{ align, label string }{
			{"start", "Align start"},
			{"center", "Align centre"},
			{"end", "Align end"},
		}
	}}
	<div id="example" class="flex flex-wrap items-center justify-center gap-3 p-20">
		for _, item := range items {
			@ui.HoverCard(ui.HoverCardProps{ID: "example-" + item.align, Delay: new(100)}) {
				@ui.HoverCardTrigger(ui.PartProps{}) {
					@ui.Button(ui.ButtonProps{Variant: "outline"}) {
						{ item.label }
					}
				}
				@ui.HoverCardContent(ui.HoverCardContentProps{Align: item.align, Side: "top"}) {
					<p class="text-sm">This card sits above its button.</p>
				}
			}
		}
	</div>
}
```

### Sides

Open above, below or beside the trigger. It moves to another side when there is no room.

```elixir
defmodule MyAppWeb.HoverCardSides do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.HoverCard

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-24">
      <.hover_card
        :for={
          {side, label} <- [
            {"left", "Left"},
            {"top", "Top"},
            {"bottom", "Bottom"},
            {"right", "Right"}
          ]
        }
        id={"#{@id}-#{side}"}
        delay={100}
      >
        <.hover_card_trigger>
          <.button variant="outline">{label}</.button>
        </.hover_card_trigger>
        <.hover_card_content side={side} class="w-48">
          <p class="text-sm font-medium">Delivery window</p>
          <p class="text-sm text-muted-foreground">
            Between 9:00 and 12:00.
          </p>
        </.hover_card_content>
      </.hover_card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ hoverCardSides() {
	{{
		items := []struct{ side, label string }{
			{"left", "Left"},
			{"top", "Top"},
			{"bottom", "Bottom"},
			{"right", "Right"},
		}
	}}
	<div id="example" class="flex flex-wrap items-center justify-center gap-3 p-24">
		for _, item := range items {
			@ui.HoverCard(ui.HoverCardProps{ID: "example-" + item.side, Delay: new(100)}) {
				@ui.HoverCardTrigger(ui.PartProps{}) {
					@ui.Button(ui.ButtonProps{Variant: "outline"}) {
						{ item.label }
					}
				}
				@ui.HoverCardContent(ui.HoverCardContentProps{Side: item.side, Class: "w-48"}) {
					<p class="text-sm font-medium">Delivery window</p>
					<p class="text-sm text-muted-foreground">
						Between 9:00 and 12:00.
					</p>
				}
			}
		}
	</div>
}
```

### Moved along its trigger

The end of the card is lined up with the end of the link, then moved by 8 px.

```elixir
defmodule MyAppWeb.HoverCardPosition do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.HoverCard

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-6 pt-40">
      <.hover_card id="hover-position">
        <.hover_card_trigger>
          <a href="#arusha" class="text-sm font-medium underline underline-offset-4">
            Branch in Arusha
          </a>
        </.hover_card_trigger>
        <.hover_card_content side="top" align="end" align_offset={8} class="w-60">
          <p class="text-sm font-medium">Branch in Arusha</p>
          <p class="text-sm text-muted-foreground">
            Open from 08:00 to 17:00.
          </p>
        </.hover_card_content>
      </.hover_card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ hoverCardPosition() {
	<div id="example" class="flex justify-center p-6 pt-40">
		@ui.HoverCard(ui.HoverCardProps{ID: "hover-position"}) {
			@ui.HoverCardTrigger(ui.PartProps{}) {
				<a href="#arusha" class="text-sm font-medium underline underline-offset-4">
					Branch in Arusha
				</a>
			}
			@ui.HoverCardContent(ui.HoverCardContentProps{Side: "top", Align: "end", AlignOffset: 8, Class: "w-60"}) {
				<p class="text-sm font-medium">Branch in Arusha</p>
				<p class="text-sm text-muted-foreground">
					Open from 08:00 to 17:00.
				</p>
			}
		}
	</div>
}
```

### Sizes

Small for a line or two, large for a profile.

```elixir
defmodule MyAppWeb.HoverCardSizes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.HoverCard

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-8 text-sm">
      <.hover_card
        :for={
          {size, name} <- [
            {"sm", "Small"},
            {"default", "Medium"},
            {"lg", "Large"}
          ]
        }
        id={"hover-card-size-#{size}"}
        delay={100}
      >
        <.hover_card_trigger>
          <a
            id={"hover-card-size-#{size}-link"}
            href="#amani"
            class="font-medium underline underline-offset-4"
          >
            {name}
          </a>
        </.hover_card_trigger>
        <.hover_card_content size={size}>
          <p class="font-semibold">{"@amani"}</p>
          <p class="text-muted-foreground">
            Amani Mushi designs forms and writes about them.
          </p>
        </.hover_card_content>
      </.hover_card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ hoverCardSizes() {
	{{
		sizes := []struct{ size, name string }{
			{"sm", "Small"},
			{"default", "Medium"},
			{"lg", "Large"},
		}
	}}
	<div id="example" class="flex flex-wrap items-center gap-8 text-sm">
		for _, s := range sizes {
			@ui.HoverCard(ui.HoverCardProps{ID: "hover-card-size-" + s.size, Delay: new(100)}) {
				@ui.HoverCardTrigger(ui.PartProps{}) {
					<a
						id={ "hover-card-size-" + s.size + "-link" }
						href="#amani"
						class="font-medium underline underline-offset-4"
					>
						{ s.name }
					</a>
				}
				@ui.HoverCardContent(ui.HoverCardContentProps{Size: s.size}) {
					<p class="font-semibold">{ "@amani" }</p>
					<p class="text-muted-foreground">
						Amani Mushi designs forms and writes about them.
					</p>
				}
			}
		}
	</div>
}
```

### Right to left

In a right-to-left block the card and its text follow the reading direction.

```elixir
defmodule MyAppWeb.HoverCardRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.HoverCard

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="flex justify-center p-16">
      <.hover_card id={"#{@id}-card"}>
        <.hover_card_trigger>
          <.button variant="link">{"مركز المساعدة"}</.button>
        </.hover_card_trigger>
        <.hover_card_content class="w-64">
          <p class="text-sm font-semibold">{"مركز المساعدة"}</p>
          <p class="text-sm text-muted-foreground">{"إجابات قصيرة عن الأسئلة الأكثر تكرارًا."}</p>
        </.hover_card_content>
      </.hover_card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ hoverCardRTL() {
	<div id="example" dir="rtl" lang="ar" class="flex justify-center p-16">
		@ui.HoverCard(ui.HoverCardProps{ID: "example-card"}) {
			@ui.HoverCardTrigger(ui.PartProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "link"}) {
					مركز المساعدة
				}
			}
			@ui.HoverCardContent(ui.HoverCardContentProps{Class: "w-64"}) {
				<p class="text-sm font-semibold">مركز المساعدة</p>
				<p class="text-sm text-muted-foreground">إجابات قصيرة عن الأسئلة الأكثر تكرارًا.</p>
			}
		}
	</div>
}
```

## About

Built on UI SDK's `ui-hover-card`. Shapes and classes are shadcn/ui new-york
v4's.

    <.hover_card id="author-card">
      <.hover_card_trigger>
        <.link navigate="/people/amani">@amani</.link>
      </.hover_card_trigger>
      <.hover_card_content>
        <p class="text-sm font-semibold">Amani Mushi</p>
        <p class="text-sm">Designs forms and writes about them.</p>
      </.hover_card_content>
    </.hover_card>

`hover_card_trigger` wraps the caller's own link, which stays a link:
pressing it follows it. The card opens when the pointer rests on the link for
`delay` ms, or when keyboard focus stays on it as long, and closes
`close_delay` ms after the pointer leaves both the link and the card. The
pointer can cross the gap onto the card without closing it. `Escape` closes
it and leaves focus on the link.

The card sits under the link (`side="bottom"`), its start edge lined up with
the link's (`align="start"`), 4 px away (`side_offset`).

`size` on the content is its width and its space: `sm` for a line or two, `default`,
or `lg` for a profile with a picture.

The wrapper is `phx-update="ignore"`, so a patch never strips what UI SDK
wrote. When the server changes what is inside, the wrapper's id carries a
short hash of it, so LiveView mounts the widget again. The element keeps
`id={@id}`, so `MojaUI.JS.open("#author-card")` and tests use the id you
wrote.

A hover card only adds a preview. Touch screens have no hover and a screen
reader may never open it, so everything in it must also be on the page the
link goes to. Use a popover for content someone must reach.

## API Reference

### `<.hover_card>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | The card's id. The element keeps it; the wrapper adds a hash. |
| `open` | `boolean` | `false` | Whether the card is open. The server owns it; changing it sends no event back. |
| `on_open_change` | `any` | `nil` | Event name or `%JS{}`, sent when the person opens or closes it: `%{"id" => id, "open" => boolean}`. |
| `target` | `any` | `nil` | `phx-target` for `on_open_change`. |
| `delay` | `integer` | `700` | Milliseconds the pointer rests on the link, or focus stays on it, before the card opens (shadcn's 700). |
| `close_delay` | `integer` | `300` | Milliseconds before the card closes once the pointer leaves the link and the card. |
| `class` | `any` | `nil` | Merged after `inline-flex` on the wrapper. |
| `rest` | `global` | `—` | Spread on the wrapper. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | `hover_card_trigger` and `hover_card_content`. |

### `<.hover_card_trigger>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The caller's own link (`<.link>` or `<a href>`), which stays a link. |

### `<.hover_card_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `side` | `"top" \| "right" \| "bottom" \| "left"` | `"bottom"` | The link's edge it opens on. It flips to the other side when there is no room. |
| `align` | `"start" \| "center" \| "end"` | `"start"` | How it lines up with the link along that edge. `start` and `end` follow `dir`. |
| `side_offset` | `integer` | `4` | Pixels between the link and the card. |
| `align_offset` | `integer` | `0` | Moves it along that edge, in px. |
| `size` | `"sm" \| "default" \| "lg"` | `"default"` | The width and the space inside: 13, 16 or 20rem wide. |
| `class` | `any` | `nil` | Merged with the card's classes; yours win (`w-80`). |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## API Reference (Go)

### `ui.HoverCard`

`HoverCard(p HoverCardProps)`

HoverCard wraps a link trigger and its preview card.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The card's id. The element keeps it; the wrapper adds a hash. |
| `Open` | `bool` | Whether the card is open. The server owns it; changing it sends no event back. |
| `OnOpenChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Delay` | `*int` | Delay in milliseconds before opening (700 by default when nil). |
| `CloseDelay` | `*int` | CloseDelay in milliseconds before closing (300 by default when nil). |
| `Class` | `string` | Merged after `inline-flex` on the wrapper. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.HoverCardTrigger`

`HoverCardTrigger(p PartProps)`

HoverCardTrigger wraps the caller's link.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.HoverCardContent`

`HoverCardContent(p HoverCardContentProps)`

HoverCardContent is the floating preview panel.

| Field | Type | Description |
| --- | --- | --- |
| `Side` | `string` | bottom (the default), top, right or left. |
| `Align` | `string` | start (the default), center or end. |
| `SideOffset` | `*int` | SideOffset defaults to 4 px when nil. |
| `AlignOffset` | `int` | Moves it along that edge, in px. |
| `Size` | `string` | default, sm or lg. |
| `Class` | `string` | Merged with the card's classes; yours win (`w-80`). |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: none (a link with a preview)

| Key | Action |
| --- | --- |
| `Tab` | On the link: opens the card after `delay`. With the card open: moves into it |
| `Enter` | Follows the link |
| `Escape` | Closes the card. Focus stays on the link |
