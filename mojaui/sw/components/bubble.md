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

## Usakinishaji

```bash
mix moja_ui.add bubble
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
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

## Marejeo ya API (Go)

### `ui.BubbleGroup`

`BubbleGroup(p BubbleGroupProps)`

BubbleGroup stacks several bubbles from one speaker without a message wrapper.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.Bubble`

`Bubble(p BubbleProps)`

Bubble renders the coloured box a chat message sits in.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Variant` | `string` | default, secondary, muted, tinted, outline, ghost or destructive. |
| `Align` | `string` | `end` pins the bubble to the end edge of the column. |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.BubbleContent`

`BubbleContent(p BubbleContentProps)`

BubbleContent is the rounded, coloured box inside a Bubble.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Href` | `string` | Renders a plain link. |
| `Patch` | `string` | Patch renders an htmx patch link. |
| `Type` | `string` | Renders a `<button>` of this type (`button`, `submit`, `reset`) instead of a `div`. |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.BubbleReactions`

`BubbleReactions(p BubbleReactionsProps)`

BubbleReactions pins emoji or reaction buttons to a corner of a Bubble.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Side` | `string` | The bubble edge the reactions overlap. |
| `Align` | `string` | The corner the reactions pin to. |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.BubbleVariants`

`BubbleVariants(variant string) (string, error)`

BubbleVariants returns the bubble class string for a variant.

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Kibonge kilicho kiungo au kitufe hufikiwa kwa `Tab` na kuamilishwa kwa `Enter` au `Space`, kama kiungo au kitufe chochote.
