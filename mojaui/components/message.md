# Message

One turn in a conversation: an optional avatar, header, bubble and footer.

```elixir
defmodule MyAppWeb.MessageChat do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Message
  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.Marker
  import MyAppWeb.Components.UI.Avatar
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-lg flex-col gap-8 p-6">
      <.marker variant="separator">
        <.marker_content>Today</.marker_content>
      </.marker>
      <.message>
        <.message_avatar>
          <.avatar>
            <.avatar_fallback>{"AJ"}</.avatar_fallback>
          </.avatar>
        </.message_avatar>
        <.message_content>
          <.message_header>
            {gettext("%{name} · %{time}", name: "Amina Juma", time: "09:41")}
          </.message_header>
          <.bubble variant="muted">
            <.bubble_content>
              Morning! Did the notes from the call go out?
            </.bubble_content>
            <.bubble_reactions side="top" align="end">👍</.bubble_reactions>
          </.bubble>
        </.message_content>
      </.message>
      <.message_group>
        <.message align="end">
          <.message_content>
            <.bubble>
              <.bubble_content>
                Just now — check your inbox.
              </.bubble_content>
            </.bubble>
          </.message_content>
        </.message>
        <.message align="end">
          <.message_content>
            <.bubble>
              <.bubble_content>
                There's a section on the rollout.
              </.bubble_content>
            </.bubble>
            <.message_footer>Delivered · 09:44</.message_footer>
          </.message_content>
        </.message>
      </.message_group>
      <.marker role="status">
        <.marker_icon>
          <.icon name="loader-circle" class="animate-spin motion-reduce:animate-none" />
        </.marker_icon>
        <.marker_content>
          {gettext("%{name} is typing", name: "Amina")}
        </.marker_content>
      </.marker>
    </div>
    """
  end
end
```

```templ
package main

import (
	"fmt"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ messageChat() {
	<div id="example" class="flex w-full max-w-lg flex-col gap-8 p-6">
		@ui.Marker(ui.MarkerProps{Variant: "separator"}) {
			@ui.MarkerContent(ui.MarkerContentProps{}) {
				Today
			}
		}
		@ui.Message(ui.MessageProps{}) {
			@ui.MessageAvatar(ui.PartProps{}) {
				@ui.Avatar(ui.AvatarProps{}) {
					@ui.AvatarFallback(ui.PartProps{}) {
						AJ
					}
				}
			}
			@ui.MessageContent(ui.PartProps{}) {
				@ui.MessageHeader(ui.PartProps{}) {
					{ fmt.Sprintf("%v · %v", "Amina Juma", "09:41") }
				}
				@ui.Bubble(ui.BubbleProps{Variant: "muted"}) {
					@ui.BubbleContent(ui.BubbleContentProps{}) {
						Morning! Did the notes from the call go out?
					}
					@ui.BubbleReactions(ui.BubbleReactionsProps{Side: "top", Align: "end"}) {
						👍
					}
				}
			}
		}
		@ui.MessageGroup(ui.MessageGroupProps{}) {
			@ui.Message(ui.MessageProps{Align: "end"}) {
				@ui.MessageContent(ui.PartProps{}) {
					@ui.Bubble(ui.BubbleProps{}) {
						@ui.BubbleContent(ui.BubbleContentProps{}) {
							Just now — check your inbox.
						}
					}
				}
			}
			@ui.Message(ui.MessageProps{Align: "end"}) {
				@ui.MessageContent(ui.PartProps{}) {
					@ui.Bubble(ui.BubbleProps{}) {
						@ui.BubbleContent(ui.BubbleContentProps{}) {
							There's a section on the rollout.
						}
					}
					@ui.MessageFooter(ui.PartProps{}) {
						Delivered · 09:44
					}
				}
			}
		}
		@ui.Marker(ui.MarkerProps{Attrs: templ.Attributes{"role": "status"}}) {
			@ui.MarkerIcon(ui.PartProps{}) {
				@ui.Icon(ui.IconProps{Name: "loader-circle", Class: "animate-spin motion-reduce:animate-none"})
			}
			@ui.MarkerContent(ui.MarkerContentProps{}) {
				{ fmt.Sprintf("%v is typing", "Amina") }
			}
		}
	</div>
}
```

## Installation

```bash
mix moja_ui.add message
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

A `message/1` is one turn in a conversation. `align="end"` puts it on your own side. The words usually sit in a `bubble/1`.

```heex
<.message align="end">
  <.message_content>
    <.bubble><.bubble_content>Your order is ready.</.bubble_content></.bubble>
    <.message_footer>Delivered</.message_footer>
  </.message_content>
</.message>
```

## Composition

```text
message_group
└── message
    ├── message_avatar
    └── message_content
        ├── message_header
        ├── bubble or attachment
        └── message_footer
```

## Accessibility

Give icon-only actions a `label`. Say delivery states in words, not in colour alone.

## Examples

### Avatar

The avatar sits at the bottom of the message, at its own side.

```elixir
defmodule MyAppWeb.MessageAvatar do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Avatar
  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.Message

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-6">
      <.message>
        <.message_avatar>
          <.avatar>
            <.avatar_fallback>{"CU"}</.avatar_fallback>
          </.avatar>
        </.message_avatar>
        <.message_content>
          <.bubble variant="muted">
            <.bubble_content>Is the shop open on Sunday?</.bubble_content>
          </.bubble>
        </.message_content>
      </.message>
      <.message align="end">
        <.message_avatar>
          <.avatar>
            <.avatar_fallback>{"FD"}</.avatar_fallback>
          </.avatar>
        </.message_avatar>
        <.message_content>
          <.bubble>
            <.bubble_content>Yes, from 10:00 to 16:00.</.bubble_content>
          </.bubble>
        </.message_content>
      </.message>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ messageAvatar() {
	<div id="example" class="flex w-full max-w-md flex-col gap-6">
		@ui.Message(ui.MessageProps{}) {
			@ui.MessageAvatar(ui.PartProps{}) {
				@ui.Avatar(ui.AvatarProps{}) {
					@ui.AvatarFallback(ui.PartProps{}) {
						CU
					}
				}
			}
			@ui.MessageContent(ui.PartProps{}) {
				@ui.Bubble(ui.BubbleProps{Variant: "muted"}) {
					@ui.BubbleContent(ui.BubbleContentProps{}) {
						Is the shop open on Sunday?
					}
				}
			}
		}
		@ui.Message(ui.MessageProps{Align: "end"}) {
			@ui.MessageAvatar(ui.PartProps{}) {
				@ui.Avatar(ui.AvatarProps{}) {
					@ui.AvatarFallback(ui.PartProps{}) {
						FD
					}
				}
			}
			@ui.MessageContent(ui.PartProps{}) {
				@ui.Bubble(ui.BubbleProps{}) {
					@ui.BubbleContent(ui.BubbleContentProps{}) {
						Yes, from 10:00 to 16:00.
					}
				}
			}
		}
	</div>
}
```

### Group

Several messages from one sender stay close together.

```elixir
defmodule MyAppWeb.MessageGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.Message

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.message_group>
        <.message :for={
          text <- [
            "The parcel left this morning.",
            "The driver will call first.",
            "Keep your receipt ready."
          ]
        }>
          <.message_content>
            <.bubble variant="muted">
              <.bubble_content>{text}</.bubble_content>
            </.bubble>
          </.message_content>
        </.message>
      </.message_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ messageGroup() {
	{{
		texts := []string{
			"The parcel left this morning.",
			"The driver will call first.",
			"Keep your receipt ready.",
		}
	}}
	<div id="example" class="w-full max-w-md">
		@ui.MessageGroup(ui.MessageGroupProps{}) {
			for _, text := range texts {
				@ui.Message(ui.MessageProps{}) {
					@ui.MessageContent(ui.PartProps{}) {
						@ui.Bubble(ui.BubbleProps{Variant: "muted"}) {
							@ui.BubbleContent(ui.BubbleContentProps{}) {
								{ text }
							}
						}
					}
				}
			}
		}
	</div>
}
```

### Header and footer

Who wrote it goes above, what happened to it goes below.

```elixir
defmodule MyAppWeb.MessageHeaderFooter do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.Message

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.message align="end">
        <.message_content>
          <.message_header>Accounts · 14:05</.message_header>
          <.bubble>
            <.bubble_content>Your statement is ready.</.bubble_content>
          </.bubble>
          <.message_footer>Read</.message_footer>
        </.message_content>
      </.message>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ messageHeaderFooter() {
	<div id="example" class="w-full max-w-md">
		@ui.Message(ui.MessageProps{Align: "end"}) {
			@ui.MessageContent(ui.PartProps{}) {
				@ui.MessageHeader(ui.PartProps{}) {
					Accounts · 14:05
				}
				@ui.Bubble(ui.BubbleProps{}) {
					@ui.BubbleContent(ui.BubbleContentProps{}) {
						Your statement is ready.
					}
				}
				@ui.MessageFooter(ui.PartProps{}) {
					Read
				}
			}
		}
	</div>
}
```

### Actions

Buttons under a reply, each with its own name.

```elixir
defmodule MyAppWeb.MessageActions do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Message

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.message>
        <.message_content>
          <.bubble variant="ghost">
            <.bubble_content>
              Your order can be changed until 17:00 today.
            </.bubble_content>
          </.bubble>
          <.message_footer>
            <.button variant="ghost" size="icon-sm" label="Copy reply"><.icon name="copy" /></.button>
            <.button variant="ghost" size="icon-sm" label="Write it again"><.icon name="rotate-ccw" /></.button>
          </.message_footer>
        </.message_content>
      </.message>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ messageActions() {
	<div id="example" class="w-full max-w-md">
		@ui.Message(ui.MessageProps{}) {
			@ui.MessageContent(ui.PartProps{}) {
				@ui.Bubble(ui.BubbleProps{Variant: "ghost"}) {
					@ui.BubbleContent(ui.BubbleContentProps{}) {
						Your order can be changed until 17:00 today.
					}
				}
				@ui.MessageFooter(ui.PartProps{}) {
					@ui.Button(ui.ButtonProps{Variant: "ghost", Size: "icon-sm", Label: "Copy reply"}) {
						@ui.Icon(ui.IconProps{Name: "copy"})
					}
					@ui.Button(ui.ButtonProps{Variant: "ghost", Size: "icon-sm", Label: "Write it again"}) {
						@ui.Icon(ui.IconProps{Name: "rotate-ccw"})
					}
				}
			}
		}
	</div>
}
```

### Attachment

A file sent with a message.

```elixir
defmodule MyAppWeb.MessageAttachment do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Attachment
  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Message

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.message align="end">
        <.message_content>
          <.attachment>
            <.attachment_media><.icon name="file-text" /></.attachment_media>
            <.attachment_content>
              <.attachment_title>receipt-1042.pdf</.attachment_title>
              <.attachment_description>{"PDF · 120 KB"}</.attachment_description>
            </.attachment_content>
          </.attachment>
          <.bubble>
            <.bubble_content>Here is the receipt.</.bubble_content>
          </.bubble>
        </.message_content>
      </.message>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ messageAttachment() {
	<div id="example" class="w-full max-w-md">
		@ui.Message(ui.MessageProps{Align: "end"}) {
			@ui.MessageContent(ui.PartProps{}) {
				@ui.Attachment(ui.AttachmentProps{}) {
					@ui.AttachmentMedia(ui.AttachmentMediaProps{}) {
						@ui.Icon(ui.IconProps{Name: "file-text"})
					}
					@ui.AttachmentContent(ui.PartProps{}) {
						@ui.AttachmentTitle(ui.PartProps{}) {
							receipt-1042.pdf
						}
						@ui.AttachmentDescription(ui.PartProps{}) {
							PDF · 120 KB
						}
					}
				}
				@ui.Bubble(ui.BubbleProps{}) {
					@ui.BubbleContent(ui.BubbleContentProps{}) {
						Here is the receipt.
					}
				}
			}
		}
	</div>
}
```

### A call transcript

The written record of a call, one turn after another.

```elixir
defmodule MyAppWeb.MessageTranscript do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Message
  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.Marker
  import MyAppWeb.Components.UI.Avatar

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-lg flex-col gap-8 p-6">
      <.marker variant="border">
        <.marker_content>
          Call recording · 12 minutes
        </.marker_content>
      </.marker>
      <.message>
        <.message_avatar>
          <.avatar>
            <.avatar_fallback>{"AJ"}</.avatar_fallback>
          </.avatar>
        </.message_avatar>
        <.message_content>
          <.message_header>
            {gettext("%{name} · %{time}", name: "Amina Juma", time: "00:04")}
          </.message_header>
          <.bubble variant="ghost">
            <.bubble_content>
              Thanks for making the time. I wanted to walk through the rollout plan and check we're still aiming for next Friday.
            </.bubble_content>
          </.bubble>
        </.message_content>
      </.message>
      <.message>
        <.message_avatar>
          <.avatar>
            <.avatar_fallback>{"BM"}</.avatar_fallback>
          </.avatar>
        </.message_avatar>
        <.message_content>
          <.message_header>
            {gettext("%{name} · %{time}", name: "Baraka Mushi", time: "00:31")}
          </.message_header>
          <.bubble variant="ghost">
            <.bubble_content>
              We are. The only open item is the import check — I expect it to land today, then we freeze.
            </.bubble_content>
          </.bubble>
        </.message_content>
      </.message>
      <.marker variant="separator">
        <.marker_content>Highlight</.marker_content>
      </.marker>
      <.message>
        <.message_avatar>
          <.avatar>
            <.avatar_fallback>{"AJ"}</.avatar_fallback>
          </.avatar>
        </.message_avatar>
        <.message_content>
          <.message_header>
            {gettext("%{name} · %{time}", name: "Amina Juma", time: "11:58")}
          </.message_header>
          <.bubble variant="ghost">
            <.bubble_content>
              Great. I'll share the transcript and the action list after the call.
            </.bubble_content>
          </.bubble>
          <.message_footer>End of transcript</.message_footer>
        </.message_content>
      </.message>
    </div>
    """
  end
end
```

```templ
package main

import (
	"fmt"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ messageTranscript() {
	<div id="example" class="flex w-full max-w-lg flex-col gap-8 p-6">
		@ui.Marker(ui.MarkerProps{Variant: "border"}) {
			@ui.MarkerContent(ui.MarkerContentProps{}) {
				Call recording · 12 minutes
			}
		}
		@ui.Message(ui.MessageProps{}) {
			@ui.MessageAvatar(ui.PartProps{}) {
				@ui.Avatar(ui.AvatarProps{}) {
					@ui.AvatarFallback(ui.PartProps{}) {
						AJ
					}
				}
			}
			@ui.MessageContent(ui.PartProps{}) {
				@ui.MessageHeader(ui.PartProps{}) {
					{ fmt.Sprintf("%v · %v", "Amina Juma", "00:04") }
				}
				@ui.Bubble(ui.BubbleProps{Variant: "ghost"}) {
					@ui.BubbleContent(ui.BubbleContentProps{}) {
						Thanks for making the time. I wanted to walk through the rollout plan and check we're still aiming for next Friday.
					}
				}
			}
		}
		@ui.Message(ui.MessageProps{}) {
			@ui.MessageAvatar(ui.PartProps{}) {
				@ui.Avatar(ui.AvatarProps{}) {
					@ui.AvatarFallback(ui.PartProps{}) {
						BM
					}
				}
			}
			@ui.MessageContent(ui.PartProps{}) {
				@ui.MessageHeader(ui.PartProps{}) {
					{ fmt.Sprintf("%v · %v", "Baraka Mushi", "00:31") }
				}
				@ui.Bubble(ui.BubbleProps{Variant: "ghost"}) {
					@ui.BubbleContent(ui.BubbleContentProps{}) {
						We are. The only open item is the import check — I expect it to land today, then we freeze.
					}
				}
			}
		}
		@ui.Marker(ui.MarkerProps{Variant: "separator"}) {
			@ui.MarkerContent(ui.MarkerContentProps{}) {
				Highlight
			}
		}
		@ui.Message(ui.MessageProps{}) {
			@ui.MessageAvatar(ui.PartProps{}) {
				@ui.Avatar(ui.AvatarProps{}) {
					@ui.AvatarFallback(ui.PartProps{}) {
						AJ
					}
				}
			}
			@ui.MessageContent(ui.PartProps{}) {
				@ui.MessageHeader(ui.PartProps{}) {
					{ fmt.Sprintf("%v · %v", "Amina Juma", "11:58") }
				}
				@ui.Bubble(ui.BubbleProps{Variant: "ghost"}) {
					@ui.BubbleContent(ui.BubbleContentProps{}) {
						Great. I'll share the transcript and the action list after the call.
					}
				}
				@ui.MessageFooter(ui.PartProps{}) {
					End of transcript
				}
			}
		}
	</div>
}
```

### Right to left

The other person's messages start at the right, yours end at the left.

```elixir
defmodule MyAppWeb.MessageRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.Message

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="flex w-full max-w-md flex-col gap-4">
      <.message>
        <.message_content>
          <.bubble variant="muted">
            <.bubble_content>{"هل المتجر مفتوح يوم الأحد؟"}</.bubble_content>
          </.bubble>
        </.message_content>
      </.message>
      <.message align="end">
        <.message_content>
          <.bubble>
            <.bubble_content>{"نعم، من العاشرة."}</.bubble_content>
          </.bubble>
        </.message_content>
      </.message>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ messageRTL() {
	<div id="example" dir="rtl" lang="ar" class="flex w-full max-w-md flex-col gap-4">
		@ui.Message(ui.MessageProps{}) {
			@ui.MessageContent(ui.PartProps{}) {
				@ui.Bubble(ui.BubbleProps{Variant: "muted"}) {
					@ui.BubbleContent(ui.BubbleContentProps{}) {
						هل المتجر مفتوح يوم الأحد؟
					}
				}
			}
		}
		@ui.Message(ui.MessageProps{Align: "end"}) {
			@ui.MessageContent(ui.PartProps{}) {
				@ui.Bubble(ui.BubbleProps{}) {
					@ui.BubbleContent(ui.BubbleContentProps{}) {
						نعم، من العاشرة.
					}
				}
			}
		}
	</div>
}
```

## About

Markup only, no JavaScript. The look is shadcn/ui new-york v4's `message` and
its parts:

    <.message>
      <.message_avatar><.avatar><.avatar_fallback>AR</.avatar_fallback></.avatar></.message_avatar>
      <.message_content>
        <.message_header>Amara · 09:41</.message_header>
        <.bubble><.bubble_content>On my way.</.bubble_content></.bubble>
        <.message_footer>Delivered</.message_footer>
      </.message_content>
    </.message>

`align="end"` flips the row so the avatar sits at the end and the bubble
hugs the end edge, the way one's own sent messages do. `message_group`
packs consecutive messages from the same side closer together (`gap-2`);
the parent `message_scroller_content` or a plain column gives the wider
rhythm between turns.

`message_avatar` is a muted round tile while the avatar image loads. When
the message has a footer it lifts itself (`-translate-y-8`) so it keeps
aligning with the bubble rather than the footer's baseline.

`message_header` and `message_footer` carry speaker, time and status in
small muted text; they lose their padding over a `variant="ghost"` bubble
and the footer justifies to the end of an `align="end"` message.

## API Reference

### `<.message_group>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | `message` parts. |

### `<.message>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `align` | `"start" \| "end"` | `"start"` | `end` flips the row: avatar last, bubble at the end edge. Sent messages. |
| `animate` | `boolean` | `false` | Rises into place when it is put in the page, for a message that has just come. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | `message_avatar` and `message_content`. |

### `<.message_avatar>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | An `avatar`. |

### `<.message_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | `message_header`, `bubble` parts and `message_footer`. |

### `<.message_header>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | Speaker, time, context — small muted text. |

### `<.message_footer>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | Time, status — small muted text under the bubble. |

## API Reference (Go)

### `ui.MessageGroup`

`MessageGroup(p MessageGroupProps)`

MessageGroup wraps a run of messages from one speaker.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.Message`

`Message(p MessageProps)`

Message renders one conversation turn with optional avatar, header, bubble and footer.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Align` | `string` | start (the default) or end (flips avatar and bubble to the end edge). |
| `Animate` | `bool` | Animate rises the message into place when added dynamically. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.MessageAvatar`

`MessageAvatar(p PartProps)`

MessageAvatar holds the sender's Avatar beside the bubble.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.MessageContent`

`MessageContent(p PartProps)`

MessageContent holds the header, bubble and footer column next to the avatar.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.MessageHeader`

`MessageHeader(p PartProps)`

MessageHeader renders small muted text above the bubble (speaker and time).

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.MessageFooter`

`MessageFooter(p PartProps)`

MessageFooter renders small muted text under the bubble (time and status).

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: none

No keys of its own. A message is not focusable; interactive content inside
