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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ bubbleDemo() {
	<div id="example" class="flex w-full max-w-md flex-col gap-3 p-6">
		@ui.Bubble(ui.BubbleProps{Variant: "muted"}) {
			@ui.BubbleContent(ui.BubbleContentProps{}) {
				Hello, is the order still on the way?
			}
		}
		@ui.Bubble(ui.BubbleProps{Align: "end"}) {
			@ui.BubbleContent(ui.BubbleContentProps{}) {
				Yes, the driver left ten minutes ago.
			}
		}
		@ui.Bubble(ui.BubbleProps{Variant: "muted"}) {
			@ui.BubbleContent(ui.BubbleContentProps{}) {
				Great. Please ring the bell at the gate.
			}
		}
		@ui.Bubble(ui.BubbleProps{Align: "end"}) {
			@ui.BubbleContent(ui.BubbleContentProps{}) {
				I will tell them now.
			}
			@ui.BubbleReactions(ui.BubbleReactionsProps{Align: "start"}) {
				👍
			}
		}
	</div>
}
```

## Installation

```bash
mix moja_ui.add bubble
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ bubbleVariants() {
	{{
		variants := []struct{ name, label string }{
			{"default", "Default"},
			{"secondary", "Secondary"},
			{"muted", "Muted"},
			{"tinted", "Tinted"},
			{"outline", "Outline"},
			{"ghost", "Ghost"},
			{"destructive", "Destructive"},
		}
	}}
	<div id="example" class="flex w-full max-w-lg flex-col gap-8 p-6">
		@ui.BubbleGroup(ui.BubbleGroupProps{}) {
			for _, v := range variants {
				@ui.Bubble(ui.BubbleProps{Variant: v.name}) {
					@ui.BubbleContent(ui.BubbleContentProps{}) {
						{ v.label }
					}
				}
			}
		}
		@ui.Bubble(ui.BubbleProps{Variant: "tinted", Align: "end"}) {
			@ui.BubbleContent(ui.BubbleContentProps{}) {
				Aligned to the end.
			}
		}
	</div>
}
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ bubbleAlignment() {
	<div id="example" class="flex w-full max-w-md flex-col gap-3 p-6">
		@ui.Bubble(ui.BubbleProps{Variant: "muted", Align: "start"}) {
			@ui.BubbleContent(ui.BubbleContentProps{}) {
				This one is at the start.
			}
		}
		@ui.Bubble(ui.BubbleProps{Align: "end"}) {
			@ui.BubbleContent(ui.BubbleContentProps{}) {
				This one is at the end.
			}
		}
	</div>
}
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ bubbleGroup() {
	<div id="example" class="flex w-full max-w-md flex-col gap-4 p-6">
		@ui.BubbleGroup(ui.BubbleGroupProps{}) {
			@ui.Bubble(ui.BubbleProps{Variant: "muted"}) {
				@ui.BubbleContent(ui.BubbleContentProps{}) {
					I checked the meter.
				}
			}
			@ui.Bubble(ui.BubbleProps{Variant: "muted"}) {
				@ui.BubbleContent(ui.BubbleContentProps{}) {
					It reads 4,821.
				}
			}
			@ui.Bubble(ui.BubbleProps{Variant: "muted"}) {
				@ui.BubbleContent(ui.BubbleContentProps{}) {
					I will send a photo.
				}
			}
		}
		@ui.BubbleGroup(ui.BubbleGroupProps{}) {
			@ui.Bubble(ui.BubbleProps{Align: "end"}) {
				@ui.BubbleContent(ui.BubbleContentProps{}) {
					Thank you.
				}
			}
			@ui.Bubble(ui.BubbleProps{Align: "end"}) {
				@ui.BubbleContent(ui.BubbleContentProps{}) {
					No rush.
				}
			}
		}
	</div>
}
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openBubbleLink() Example { return &bubbleLink{} }

type bubbleLink struct {
	picked string
}

func (b *bubbleLink) handle(e *Event) {
	if e.Name == "pick" {
		b.picked = e.get("reply")
	}
}

templ (b *bubbleLink) view() {
	<div id="example" class="flex w-full max-w-lg flex-col gap-8 p-6">
		@ui.Bubble(ui.BubbleProps{Variant: "muted"}) {
			@ui.BubbleContent(ui.BubbleContentProps{}) {
				Where should we meet?
			}
		}
		@ui.Bubble(ui.BubbleProps{Variant: "outline", Align: "end"}) {
			@ui.BubbleContent(ui.BubbleContentProps{
				Type:  "button",
				Attrs: moja.Attrs(moja.OnClick(moja.Post("pick")), templ.Attributes{"phx-value-reply": "office"}),
			}) {
				The office
			}
		}
		@ui.Bubble(ui.BubbleProps{Variant: "outline", Align: "end"}) {
			@ui.BubbleContent(ui.BubbleContentProps{
				Type:  "button",
				Attrs: moja.Attrs(moja.OnClick(moja.Post("pick")), templ.Attributes{"phx-value-reply": "online"}),
			}) {
				A call
			}
		}
		@ui.Bubble(ui.BubbleProps{Variant: "outline", Align: "end"}) {
			@ui.BubbleContent(ui.BubbleContentProps{Href: "#"}) {
				The shared document
			}
		}
		if b.picked != "" {
			<p id="bubble-picked" class="text-xs text-muted-foreground">
				{ fmt.Sprintf("Picked: %v", b.picked) }
			</p>
		}
	</div>
}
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openBubbleReactions() Example { return &bubbleReactions{} }

type bubbleReactions struct {
	liked bool
}

func (b *bubbleReactions) handle(e *Event) {
	if e.Name == "like" {
		b.liked = !b.liked
	}
}

templ (b *bubbleReactions) view() {
	<div id="example" class="flex w-full max-w-lg flex-col gap-8 p-6">
		@ui.Bubble(ui.BubbleProps{Variant: "muted"}) {
			@ui.BubbleContent(ui.BubbleContentProps{}) {
				The draft is ready for review.
			}
			@ui.BubbleReactions(ui.BubbleReactionsProps{}) {
				👍 ❤️ 🎉
			}
		}
		@ui.Bubble(ui.BubbleProps{Variant: "muted"}) {
			@ui.BubbleContent(ui.BubbleContentProps{}) {
				Can we move the call to Thursday?
			}
			@ui.BubbleReactions(ui.BubbleReactionsProps{Side: "top", Align: "start"}) {
				<button
					type="button"
					{ moja.OnClick(moja.Post("like"))... }
					aria-label="Thumbs up"
					aria-pressed?={ b.liked }
					class="rounded-sm px-1.5 py-0.5 text-sm transition-colors hover:bg-accent data-[on=true]:bg-accent"
					data-on?={ b.liked }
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
			}
		}
		@ui.Bubble(ui.BubbleProps{Variant: "muted", Align: "end"}) {
			@ui.BubbleContent(ui.BubbleContentProps{}) {
				Either day works for me.
			}
			@ui.BubbleReactions(ui.BubbleReactionsProps{}) {
				✅
			}
		}
	</div>
}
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ bubbleCollapsible() {
	<div id="example" class="w-full max-w-md p-6">
		@ui.Bubble(ui.BubbleProps{Variant: "muted"}) {
			@ui.BubbleContent(ui.BubbleContentProps{}) {
				The visit is booked for Tuesday morning.
				@ui.Collapsible(ui.CollapsibleProps{ID: "bubble-more"}) {
					@ui.CollapsibleTrigger(ui.CollapsibleTriggerProps{Class: "mt-1 text-sm font-medium underline underline-offset-4"}) {
						Show more or less
					}
					@ui.CollapsibleContent(ui.PartProps{}) {
						<p class="mt-2">
							Please have someone at home between 9 and 11, and keep the meter box unlocked so that the technician can reach it.
						</p>
					}
				}
			}
		}
	</div>
}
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ bubbleTooltip() {
	<div id="example" class="w-full max-w-md p-6 pb-10">
		@ui.Bubble(ui.BubbleProps{Variant: "muted"}) {
			@ui.BubbleContent(ui.BubbleContentProps{}) {
				The invoice is paid.
			}
			@ui.BubbleReactions(ui.BubbleReactionsProps{}) {
				@ui.Tooltip(ui.TooltipProps{ID: "bubble-tip"}) {
					@ui.TooltipTrigger(ui.PartProps{}) {
						<button
							type="button"
							aria-label={ "👍 2 · " + "Thumbs up from two people" }
							class="rounded-sm px-1.5 py-0.5 text-sm hover:bg-accent"
						>👍 2</button>
					}
					@ui.TooltipContent(ui.TooltipContentProps{}) {
						Amina and Baraka
					}
				}
			}
		}
	</div>
}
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ bubblePopover() {
	<div id="example" class="w-full max-w-md p-6">
		@ui.Bubble(ui.BubbleProps{Variant: "muted"}) {
			@ui.BubbleContent(ui.BubbleContentProps{}) {
				Your payment did not go through.
			}
		}
		@ui.Popover(ui.PopoverProps{ID: "bubble-why"}) {
			@ui.PopoverTrigger(ui.PopoverTriggerProps{For: "bubble-why", Variant: "link", Class: "h-auto px-3 py-1"}) {
				Why?
			}
			@ui.PopoverContent(ui.PopoverContentProps{For: "bubble-why", Align: "start", Class: "w-64 text-sm"}) {
				The balance on the phone number was too low. Top up and try again.
			}
		}
	</div>
}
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ bubbleRTL() {
	<div id="example" dir="rtl" class="flex w-full max-w-md flex-col gap-3 p-6">
		@ui.Bubble(ui.BubbleProps{Variant: "muted"}) {
			@ui.BubbleContent(ui.BubbleContentProps{}) {
				Good morning.
			}
		}
		@ui.Bubble(ui.BubbleProps{Align: "end"}) {
			@ui.BubbleContent(ui.BubbleContentProps{}) {
				Good morning, how can we help?
			}
		}
	</div>
}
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

## API Reference (Go)

### `ui.BubbleGroup`

`BubbleGroup(p BubbleGroupProps)`

BubbleGroup stacks several bubbles from one speaker without a message wrapper.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.Bubble`

`Bubble(p BubbleProps)`

Bubble renders the coloured box a chat message sits in.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Variant` | `string` | default, secondary, muted, tinted, outline, ghost or destructive. |
| `Align` | `string` | start (default) or end. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.BubbleContent`

`BubbleContent(p BubbleContentProps)`

BubbleContent is the rounded, coloured box inside a Bubble.

| Field | Type | Description |
| --- | --- | --- |
| `Href` | `string` | Href renders a link. |
| `Patch` | `string` | Patch renders an htmx patch link. |
| `Type` | `string` | Type renders a button: button, submit or reset. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.BubbleReactions`

`BubbleReactions(p BubbleReactionsProps)`

BubbleReactions pins emoji or reaction buttons to a corner of a Bubble.

| Field | Type | Description |
| --- | --- | --- |
| `Side` | `string` | bottom (default) or top. |
| `Align` | `string` | end (default) or start. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.BubbleVariants`

`BubbleVariants(variant string) (string, error)`

BubbleVariants returns the bubble class string for a variant.

## Keyboard

Pattern: none

No keys of its own. A bubble that is a link or a button is reached with
