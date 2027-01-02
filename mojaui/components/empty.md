# Empty

What to show when a list or a page has nothing in it yet: an icon, a title, a line of text and an action.

```elixir
defmodule MyAppWeb.EmptyInbox do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Empty
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full p-6">
      <.empty class="border">
        <.empty_header>
          <.empty_media variant="icon"><.icon name="inbox" class="size-6" /></.empty_media>
          <.empty_title>Your inbox is empty</.empty_title>
          <.empty_description>
            New messages will show up here. You can also
            <a href="#compose">write the first one</a>.
          </.empty_description>
        </.empty_header>
        <.empty_content>
          <div class="flex flex-wrap justify-center gap-2">
            <.button>Write a message</.button>
            <.button variant="outline">Import messages</.button>
          </div>
        </.empty_content>
      </.empty>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ emptyInbox() {
	<div id="example" class="flex w-full p-6">
		@ui.Empty(ui.EmptyProps{Class: "border"}) {
			@ui.EmptyHeader(ui.PartProps{}) {
				@ui.EmptyMedia(ui.EmptyMediaProps{Variant: "icon"}) {
					@ui.Icon(ui.IconProps{Name: "inbox", Class: "size-6"})
				}
				@ui.EmptyTitle(ui.PartProps{}) {
					Your inbox is empty
				}
				@ui.EmptyDescription(ui.PartProps{}) {
					New messages will show up here. You can also
					<a href="#compose">write the first one</a>.
				}
			}
			@ui.EmptyContent(ui.PartProps{}) {
				<div class="flex flex-wrap justify-center gap-2">
					@ui.Button(ui.ButtonProps{}) {
						Write a message
					}
					@ui.Button(ui.ButtonProps{Variant: "outline"}) {
						Import messages
					}
				</div>
			}
		}
	</div>
}
```

## Installation

```bash
mix moja_ui.add empty
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.empty>
  <.empty_header>
    <.empty_title>No messages</.empty_title>
    <.empty_description>New messages show here.</.empty_description>
  </.empty_header>
</.empty>
```

## Composition

```text
empty
├─ empty_header
│  ├─ empty_media
│  ├─ empty_title
│  └─ empty_description
└─ empty_content
```

## Accessibility

Say what is missing and what to do next.

## Examples

### Outline

A dashed border marks a place to drop or add something.

```elixir
defmodule MyAppWeb.EmptyOutline do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Empty
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.empty class="border border-dashed">
        <.empty_header>
          <.empty_media variant="icon"><.icon name="upload" class="size-6" /></.empty_media>
          <.empty_title>No files yet</.empty_title>
          <.empty_description>
            Upload a file to share it with the team.
          </.empty_description>
        </.empty_header>
        <.empty_content>
          <.button variant="outline" size="sm">Upload a file</.button>
        </.empty_content>
      </.empty>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ emptyOutline() {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.Empty(ui.EmptyProps{Class: "border border-dashed"}) {
			@ui.EmptyHeader(ui.PartProps{}) {
				@ui.EmptyMedia(ui.EmptyMediaProps{Variant: "icon"}) {
					@ui.Icon(ui.IconProps{Name: "upload", Class: "size-6"})
				}
				@ui.EmptyTitle(ui.PartProps{}) {
					No files yet
				}
				@ui.EmptyDescription(ui.PartProps{}) {
					Upload a file to share it with the team.
				}
			}
			@ui.EmptyContent(ui.PartProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline", Size: "sm"}) {
					Upload a file
				}
			}
		}
	</div>
}
```

### With a background

A soft surface in place of a border.

```elixir
defmodule MyAppWeb.EmptyBackground do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Empty
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.empty class="bg-muted/50">
        <.empty_header>
          <.empty_media variant="icon"><.icon name="bell" class="size-6" /></.empty_media>
          <.empty_title>No notifications</.empty_title>
          <.empty_description>You are up to date.</.empty_description>
        </.empty_header>
        <.empty_content>
          <.button variant="outline" size="sm">Refresh</.button>
        </.empty_content>
      </.empty>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ emptyBackground() {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.Empty(ui.EmptyProps{Class: "bg-muted/50"}) {
			@ui.EmptyHeader(ui.PartProps{}) {
				@ui.EmptyMedia(ui.EmptyMediaProps{Variant: "icon"}) {
					@ui.Icon(ui.IconProps{Name: "bell", Class: "size-6"})
				}
				@ui.EmptyTitle(ui.PartProps{}) {
					No notifications
				}
				@ui.EmptyDescription(ui.PartProps{}) {
					You are up to date.
				}
			}
			@ui.EmptyContent(ui.PartProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline", Size: "sm"}) {
					Refresh
				}
			}
		}
	</div>
}
```

### With an avatar

The person the screen is about.

```elixir
defmodule MyAppWeb.EmptyAvatar do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Empty
  import MyAppWeb.Components.UI.Avatar
  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.empty>
        <.empty_header>
          <.empty_media>
            <.avatar size="lg">
              <.avatar_fallback>{"NK"}</.avatar_fallback>
            </.avatar>
          </.empty_media>
          <.empty_title>Neema is offline</.empty_title>
          <.empty_description>
            Leave a message and they will see it later.
          </.empty_description>
        </.empty_header>
        <.empty_content>
          <.button size="sm">Leave a message</.button>
        </.empty_content>
      </.empty>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ emptyAvatar() {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.Empty(ui.EmptyProps{}) {
			@ui.EmptyHeader(ui.PartProps{}) {
				@ui.EmptyMedia(ui.EmptyMediaProps{}) {
					@ui.Avatar(ui.AvatarProps{Size: "lg"}) {
						@ui.AvatarFallback(ui.PartProps{}) {
							NK
						}
					}
				}
				@ui.EmptyTitle(ui.PartProps{}) {
					Neema is offline
				}
				@ui.EmptyDescription(ui.PartProps{}) {
					Leave a message and they will see it later.
				}
			}
			@ui.EmptyContent(ui.PartProps{}) {
				@ui.Button(ui.ButtonProps{Size: "sm"}) {
					Leave a message
				}
			}
		}
	</div>
}
```

### With an avatar group

An invitation to fill an empty team.

```elixir
defmodule MyAppWeb.EmptyAvatarGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Empty
  import MyAppWeb.Components.UI.Avatar
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.empty>
        <.empty_header>
          <.empty_media>
            <.avatar_group>
              <.avatar>
                <.avatar_fallback>{"AJ"}</.avatar_fallback>
              </.avatar>
              <.avatar>
                <.avatar_fallback>{"BM"}</.avatar_fallback>
              </.avatar>
              <.avatar>
                <.avatar_fallback>{"NK"}</.avatar_fallback>
              </.avatar>
            </.avatar_group>
          </.empty_media>
          <.empty_title>No one in this team</.empty_title>
          <.empty_description>
            Invite your colleagues to answer calls with you.
          </.empty_description>
        </.empty_header>
        <.empty_content>
          <.button size="sm"><.icon name="plus" />Invite</.button>
        </.empty_content>
      </.empty>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ emptyAvatarGroup() {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.Empty(ui.EmptyProps{}) {
			@ui.EmptyHeader(ui.PartProps{}) {
				@ui.EmptyMedia(ui.EmptyMediaProps{}) {
					@ui.AvatarGroup(ui.AvatarGroupProps{}) {
						@ui.Avatar(ui.AvatarProps{}) {
							@ui.AvatarFallback(ui.PartProps{}) {
								AJ
							}
						}
						@ui.Avatar(ui.AvatarProps{}) {
							@ui.AvatarFallback(ui.PartProps{}) {
								BM
							}
						}
						@ui.Avatar(ui.AvatarProps{}) {
							@ui.AvatarFallback(ui.PartProps{}) {
								NK
							}
						}
					}
				}
				@ui.EmptyTitle(ui.PartProps{}) {
					No one in this team
				}
				@ui.EmptyDescription(ui.PartProps{}) {
					Invite your colleagues to answer calls with you.
				}
			}
			@ui.EmptyContent(ui.PartProps{}) {
				@ui.Button(ui.ButtonProps{Size: "sm"}) {
					@ui.Icon(ui.IconProps{Name: "plus"})
					Invite
				}
			}
		}
	</div>
}
```

### With a search field

Search again without leaving the empty screen.

```elixir
defmodule MyAppWeb.EmptyInputGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Empty
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.empty>
        <.empty_header>
          <.empty_media variant="icon"><.icon name="search" class="size-6" /></.empty_media>
          <.empty_title>Page not found</.empty_title>
          <.empty_description>
            Search for what you need instead.
          </.empty_description>
        </.empty_header>
        <.empty_content>
          <.input_group class="sm:w-3/4">
            <.input_group_addon><.icon name="search" /></.input_group_addon>
            <.input_group_input
              aria-label="Search"
              placeholder="Search pages…"
            />
          </.input_group>
        </.empty_content>
      </.empty>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ emptyInputGroup() {
	<div id="example" class="w-full max-w-xl p-6">
		@ui.Empty(ui.EmptyProps{}) {
			@ui.EmptyHeader(ui.PartProps{}) {
				@ui.EmptyMedia(ui.EmptyMediaProps{Variant: "icon"}) {
					@ui.Icon(ui.IconProps{Name: "search", Class: "size-6"})
				}
				@ui.EmptyTitle(ui.PartProps{}) {
					Page not found
				}
				@ui.EmptyDescription(ui.PartProps{}) {
					Search for what you need instead.
				}
			}
			@ui.EmptyContent(ui.PartProps{}) {
				@ui.InputGroup(ui.InputGroupProps{Class: "sm:w-3/4"}) {
					@ui.InputGroupAddon(ui.InputGroupAddonProps{}) {
						@ui.Icon(ui.IconProps{Name: "search"})
					}
					@ui.InputGroupInput(ui.InputGroupInputProps{
						Attrs: templ.Attributes{
							"aria-label":  "Search",
							"placeholder": "Search pages…",
						},
					})
				}
			}
		}
	</div>
}
```

### No results

After a search that found nothing, with a way back.

```elixir
defmodule MyAppWeb.EmptyNoResults do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Empty
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full p-6">
      <.empty class="border">
        <.empty_header>
          <.empty_media variant="icon"><.icon name="search" class="size-6" /></.empty_media>
          <.empty_title>No results found</.empty_title>
          <.empty_description>
            Nothing matches your filters. Try fewer words, or clear them.
          </.empty_description>
        </.empty_header>
        <.empty_content>
          <.button variant="outline">Clear filters</.button>
        </.empty_content>
      </.empty>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ emptyNoResults() {
	<div id="example" class="flex w-full p-6">
		@ui.Empty(ui.EmptyProps{Class: "border"}) {
			@ui.EmptyHeader(ui.PartProps{}) {
				@ui.EmptyMedia(ui.EmptyMediaProps{Variant: "icon"}) {
					@ui.Icon(ui.IconProps{Name: "search", Class: "size-6"})
				}
				@ui.EmptyTitle(ui.PartProps{}) {
					No results found
				}
				@ui.EmptyDescription(ui.PartProps{}) {
					Nothing matches your filters. Try fewer words, or clear them.
				}
			}
			@ui.EmptyContent(ui.PartProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline"}) {
					Clear filters
				}
			}
		}
	</div>
}
```

### A small one that comes in

A dashed frame, less room, a drawing of three tiles, and parts that come in one after the other.

```elixir
defmodule MyAppWeb.EmptyLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Empty
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-2xl gap-4 sm:grid-cols-2">
      <.empty variant="outline" size="sm" animate>
        <.empty_header>
          <.empty_media variant="stack"><.icon name="file-text" class="size-6" /></.empty_media>
          <.empty_title>No files yet</.empty_title>
          <.empty_description>
            Upload a file to share it with the team.
          </.empty_description>
        </.empty_header>
        <.empty_content>
          <.button variant="outline" size="sm">Upload a file</.button>
        </.empty_content>
      </.empty>
      <.empty variant="muted" size="sm">
        <.empty_header>
          <.empty_media variant="icon"><.icon name="bell" class="size-6" /></.empty_media>
          <.empty_title>No reminders today</.empty_title>
          <.empty_description>
            New ones show up here in the morning.
          </.empty_description>
        </.empty_header>
      </.empty>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ emptyLooks() {
	<div id="example" class="grid w-full max-w-2xl gap-4 sm:grid-cols-2">
		@ui.Empty(ui.EmptyProps{Variant: "outline", Size: "sm", Animate: true}) {
			@ui.EmptyHeader(ui.PartProps{}) {
				@ui.EmptyMedia(ui.EmptyMediaProps{Variant: "stack"}) {
					@ui.Icon(ui.IconProps{Name: "file-text", Class: "size-6"})
				}
				@ui.EmptyTitle(ui.PartProps{}) {
					No files yet
				}
				@ui.EmptyDescription(ui.PartProps{}) {
					Upload a file to share it with the team.
				}
			}
			@ui.EmptyContent(ui.PartProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline", Size: "sm"}) {
					Upload a file
				}
			}
		}
		@ui.Empty(ui.EmptyProps{Variant: "muted", Size: "sm"}) {
			@ui.EmptyHeader(ui.PartProps{}) {
				@ui.EmptyMedia(ui.EmptyMediaProps{Variant: "icon"}) {
					@ui.Icon(ui.IconProps{Name: "bell", Class: "size-6"})
				}
				@ui.EmptyTitle(ui.PartProps{}) {
					No reminders today
				}
				@ui.EmptyDescription(ui.PartProps{}) {
					New ones show up here in the morning.
				}
			}
		}
	</div>
}
```

### Movement under the pointer

The tiles behind the icon fan out while the pointer is on the box.

```elixir
defmodule MyAppWeb.EmptyHover do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Empty
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.empty variant="outline" size="sm">
        <.empty_header>
          <.empty_media variant="stack" hover="spread">
            <.icon name="file-text" class="size-6" />
          </.empty_media>
          <.empty_title>No files yet</.empty_title>
          <.empty_description>
            Upload a file to share it with the team.
          </.empty_description>
        </.empty_header>
        <.empty_content>
          <.button variant="outline" size="sm">Upload a file</.button>
        </.empty_content>
      </.empty>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ emptyHover() {
	<div id="example" class="w-full max-w-sm">
		@ui.Empty(ui.EmptyProps{Variant: "outline", Size: "sm"}) {
			@ui.EmptyHeader(ui.PartProps{}) {
				@ui.EmptyMedia(ui.EmptyMediaProps{Variant: "stack", Hover: "spread"}) {
					@ui.Icon(ui.IconProps{Name: "file-text", Class: "size-6"})
				}
				@ui.EmptyTitle(ui.PartProps{}) {
					No files yet
				}
				@ui.EmptyDescription(ui.PartProps{}) {
					Upload a file to share it with the team.
				}
			}
			@ui.EmptyContent(ui.PartProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline", Size: "sm"}) {
					Upload a file
				}
			}
		}
	</div>
}
```

### Right to left

Centred content reads from the right.

```elixir
defmodule MyAppWeb.EmptyRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Empty
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-xl p-6">
      <.empty>
        <.empty_header>
          <.empty_media variant="icon"><.icon name="inbox" class="size-6" /></.empty_media>
          <.empty_title>No messages</.empty_title>
          <.empty_description>New messages show here.</.empty_description>
        </.empty_header>
        <.empty_content>
          <.button size="sm">Write a message</.button>
        </.empty_content>
      </.empty>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ emptyRTL() {
	<div id="example" dir="rtl" class="w-full max-w-xl p-6">
		@ui.Empty(ui.EmptyProps{}) {
			@ui.EmptyHeader(ui.PartProps{}) {
				@ui.EmptyMedia(ui.EmptyMediaProps{Variant: "icon"}) {
					@ui.Icon(ui.IconProps{Name: "inbox", Class: "size-6"})
				}
				@ui.EmptyTitle(ui.PartProps{}) {
					No messages
				}
				@ui.EmptyDescription(ui.PartProps{}) {
					New messages show here.
				}
			}
			@ui.EmptyContent(ui.PartProps{}) {
				@ui.Button(ui.ButtonProps{Size: "sm"}) {
					Write a message
				}
			}
		}
	</div>
}
```

## About

Markup only, no JavaScript. shadcn/ui new-york v4's `empty` parts: a dashed
frame with an optional media tile, a title, a line of text and the actions
that get the person out of the empty state.

    <.empty>
      <.empty_header>
        <.empty_media variant="icon"><.icon name="inbox" class="size-6" /></.empty_media>
        <.empty_title>No messages yet</.empty_title>
        <.empty_description>New messages will show up here.</.empty_description>
      </.empty_header>
      <.empty_content>
        <.button>Write a message</.button>
      </.empty_content>
    </.empty>

`empty_description` is the line under the title, written as
the part's content as in `card_description`
and `dialog_description`. Pass the text through `dgettext`. Links in it are
underlined.

`empty_media` has two variants: `default` (no background, for an illustration
or an avatar group) and `icon`, a `size-10` tile with `rounded-lg bg-muted`
that sizes an icon inside it to `size-6`. `icon/1` draws `size-4` unless told
otherwise, which that rule leaves alone, so pass `class="size-6"` to the icon.
An icon on its own is decorative (`aria-hidden`), so the title carries the
meaning.

`variant` gives the area a frame: `outline` (dashed, a place to drop or add
something) or `muted` (a quiet fill). `size="sm"` takes less room, for a card or a
column. With `animate` its parts come in one after the other when it first shows, which
suits a list that has just been emptied:

    <.empty variant="outline" size="sm" animate>…</.empty>

`empty_media variant="stack"` is a small drawing: your icon on a tile, with two
more tiles fanned out behind it.

`empty_title` is a `div`, as in shadcn, not a heading: the page decides the
heading level. Wrap it or pass `role="heading" aria-level="2"` where a heading
is wanted.

## API Reference

### `<.empty>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `variant` | `"default" \| "outline" \| "muted"` | `"default"` | The frame: none, a dashed line, or a quiet fill. |
| `size` | `"default" \| "sm"` | `"default"` | `sm` takes less room, for a card or a column. |
| `animate` | `boolean` | `false` | The parts come in one after the other when it first shows. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.empty_header>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The media, the title and the description. |

### `<.empty_media>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `variant` | `"default" \| "icon" \| "stack"` | `"default"` | Nothing around it, an `icon` tile, or a `stack` of three tiles with the icon in front. |
| `hover` | `"none" \| "spread"` | `"none"` | `spread`: the tiles of a `stack` fan out while the pointer is on the empty state. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | An icon, an image or an avatar group. |

### `<.empty_title>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.empty_description>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The line under the title. Links in it are underlined. |

### `<.empty_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The actions, such as a button or a link. |

## API Reference (Go)

### `ui.Empty`

`Empty(p EmptyProps)`

Empty shows what a list, table or page displays when there is nothing yet.

| Field | Type | Description |
| --- | --- | --- |
| `Variant` | `string` | default (none), outline (dashed border) or muted (quiet fill). |
| `Size` | `string` | default, or sm for a card or narrow column. |
| `Animate` | `bool` | Animate staggers the parts in when it first shows. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.EmptyHeader`

`EmptyHeader(p PartProps)`

EmptyHeader groups the media, title and description.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.EmptyMedia`

`EmptyMedia(p EmptyMediaProps)`

EmptyMedia renders an icon tile, a stack of tiles, or plain media.

| Field | Type | Description |
| --- | --- | --- |
| `Variant` | `string` | default (plain), icon (muted tile) or stack (three fanned tiles). |
| `Hover` | `string` | none (default) or spread (only valid with Variant "stack"). |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.EmptyTitle`

`EmptyTitle(p PartProps)`

EmptyTitle is the title of an Empty state.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.EmptyDescription`

`EmptyDescription(p PartProps)`

EmptyDescription is the line under the title; links inside are underlined.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.EmptyContent`

`EmptyContent(p PartProps)`

EmptyContent holds the actions of an Empty state.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: none

No keys of its own. It is not focusable; the actions inside it are.
