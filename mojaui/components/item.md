# Item

A flexible row with media, a title, a description and actions, which can be a link.

```elixir
defmodule MyAppWeb.ItemList do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Item
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-lg p-6">
      <.item_group role="list">
        <div role="listitem">
          <.item>
            <.item_media variant="icon"><.icon name="bell" /></.item_media>
            <.item_content>
              <.item_title>Notifications</.item_title>
              <.item_description>
                Choose what we tell you about, and how.
              </.item_description>
            </.item_content>
            <.item_actions>
              <.button size="sm" variant="outline">Manage</.button>
            </.item_actions>
          </.item>
        </div>
        <.item_separator />
        <div role="listitem">
          <.item>
            <.item_media variant="icon"><.icon name="mail" /></.item_media>
            <.item_content>
              <.item_title>Email digest</.item_title>
              <.item_description>
                One summary each Monday.
              </.item_description>
            </.item_content>
            <.item_actions>
              <.button size="sm" variant="outline">Manage</.button>
            </.item_actions>
          </.item>
        </div>
      </.item_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ itemList() {
	<div id="example" class="w-full max-w-lg p-6">
		@ui.ItemGroup(ui.PartProps{Attrs: templ.Attributes{"role": "list"}}) {
			<div role="listitem">
				@ui.Item(ui.ItemProps{}) {
					@ui.ItemMedia(ui.ItemMediaProps{Variant: "icon"}) {
						@ui.Icon(ui.IconProps{Name: "bell"})
					}
					@ui.ItemContent(ui.PartProps{}) {
						@ui.ItemTitle(ui.PartProps{}) {
							Notifications
						}
						@ui.ItemDescription(ui.PartProps{}) {
							Choose what we tell you about, and how.
						}
					}
					@ui.ItemActions(ui.PartProps{}) {
						@ui.Button(ui.ButtonProps{Size: "sm", Variant: "outline"}) {
							Manage
						}
					}
				}
			</div>
			@ui.ItemSeparator(ui.PartProps{})
			<div role="listitem">
				@ui.Item(ui.ItemProps{}) {
					@ui.ItemMedia(ui.ItemMediaProps{Variant: "icon"}) {
						@ui.Icon(ui.IconProps{Name: "mail"})
					}
					@ui.ItemContent(ui.PartProps{}) {
						@ui.ItemTitle(ui.PartProps{}) {
							Email digest
						}
						@ui.ItemDescription(ui.PartProps{}) {
							One summary each Monday.
						}
					}
					@ui.ItemActions(ui.PartProps{}) {
						@ui.Button(ui.ButtonProps{Size: "sm", Variant: "outline"}) {
							Manage
						}
					}
				}
			</div>
		}
	</div>
}
```

## Installation

```bash
mix moja_ui.add item
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

`item/1` lays out one row: media, content and actions. Give it `navigate`, `patch` or `href` to make the whole row a link.

```heex
<.item variant="outline">
  <.item_content>
    <.item_title>Notifications</.item_title>
    <.item_description>Choose what we tell you about.</.item_description>
  </.item_content>
  <.item_actions>Manage</.item_actions>
</.item>
```

## Composition

```text
item_group
├── item
│   ├── item_header
│   ├── item_media
│   ├── item_content
│   │   ├── item_title
│   │   └── item_description
│   ├── item_actions
│   └── item_footer
└── item_separator
```

## Item or field

Use `item/1` to show something. Use `field/1` when the row holds a form control with a label and an error.

## Examples

### Variants and sizes

A bordered or filled row that stands on its own.

```elixir
defmodule MyAppWeb.ItemOutline do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Item
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-lg flex-col gap-4 p-6">
      <.item variant="outline">
        <.item_content>
          <.item_title>Outline</.item_title>
          <.item_description>A border, no fill.</.item_description>
        </.item_content>
        <.item_actions>
          <.button size="sm">Open</.button>
        </.item_actions>
      </.item>
      <.item variant="muted">
        <.item_content>
          <.item_title>Muted</.item_title>
          <.item_description>A soft fill.</.item_description>
        </.item_content>
        <.item_actions>
          <.button size="sm" variant="outline">Open</.button>
        </.item_actions>
      </.item>
      <.item variant="outline" size="sm">
        <.item_media><.icon name="circle-check" class="text-success" /></.item_media>
        <.item_content>
          <.item_title>Small, with an icon</.item_title>
        </.item_content>
      </.item>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ itemOutline() {
	<div id="example" class="flex w-full max-w-lg flex-col gap-4 p-6">
		@ui.Item(ui.ItemProps{Variant: "outline"}) {
			@ui.ItemContent(ui.PartProps{}) {
				@ui.ItemTitle(ui.PartProps{}) {
					Outline
				}
				@ui.ItemDescription(ui.PartProps{}) {
					A border, no fill.
				}
			}
			@ui.ItemActions(ui.PartProps{}) {
				@ui.Button(ui.ButtonProps{Size: "sm"}) {
					Open
				}
			}
		}
		@ui.Item(ui.ItemProps{Variant: "muted"}) {
			@ui.ItemContent(ui.PartProps{}) {
				@ui.ItemTitle(ui.PartProps{}) {
					Muted
				}
				@ui.ItemDescription(ui.PartProps{}) {
					A soft fill.
				}
			}
			@ui.ItemActions(ui.PartProps{}) {
				@ui.Button(ui.ButtonProps{Size: "sm", Variant: "outline"}) {
					Open
				}
			}
		}
		@ui.Item(ui.ItemProps{Variant: "outline", Size: "sm"}) {
			@ui.ItemMedia(ui.ItemMediaProps{}) {
				@ui.Icon(ui.IconProps{Name: "circle-check", Class: "text-success"})
			}
			@ui.ItemContent(ui.PartProps{}) {
				@ui.ItemTitle(ui.PartProps{}) {
					Small, with an icon
				}
			}
		}
	</div>
}
```

### Variants

Default, outline and muted.

```elixir
defmodule MyAppWeb.ItemVariants do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Item

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-md gap-4">
      <.item
        :for={
          {variant, name, note} <- [
            {"default", "Default",
             "No border, for lists inside a card."},
            {"outline", "Outline",
             "A border to set one row apart."},
            {"muted", "Muted",
             "A quiet fill for secondary content."}
          ]
        }
        variant={variant}
      >
        <.item_content>
          <.item_title>{name}</.item_title>
          <.item_description>{note}</.item_description>
        </.item_content>
      </.item>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ itemVariants() {
	{{
		variants := []struct{ variant, name, note string }{
			{"default", "Default", "No border, for lists inside a card."},
			{"outline", "Outline", "A border to set one row apart."},
			{"muted", "Muted", "A quiet fill for secondary content."},
		}
	}}
	<div id="example" class="grid w-full max-w-md gap-4">
		for _, v := range variants {
			@ui.Item(ui.ItemProps{Variant: v.variant}) {
				@ui.ItemContent(ui.PartProps{}) {
					@ui.ItemTitle(ui.PartProps{}) {
						{ v.name }
					}
					@ui.ItemDescription(ui.PartProps{}) {
						{ v.note }
					}
				}
			}
		}
	</div>
}
```

### Size

The small size for dense lists.

```elixir
defmodule MyAppWeb.ItemSizes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Item

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-md gap-4">
      <.item variant="outline">
        <.item_media><.icon name="circle-check" /></.item_media>
        <.item_content>
          <.item_title>Payment received</.item_title>
        </.item_content>
      </.item>
      <.item variant="outline" size="sm">
        <.item_media><.icon name="circle-check" /></.item_media>
        <.item_content>
          <.item_title>Payment received, small</.item_title>
        </.item_content>
      </.item>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ itemSizes() {
	<div id="example" class="grid w-full max-w-md gap-4">
		@ui.Item(ui.ItemProps{Variant: "outline"}) {
			@ui.ItemMedia(ui.ItemMediaProps{}) {
				@ui.Icon(ui.IconProps{Name: "circle-check"})
			}
			@ui.ItemContent(ui.PartProps{}) {
				@ui.ItemTitle(ui.PartProps{}) {
					Payment received
				}
			}
		}
		@ui.Item(ui.ItemProps{Variant: "outline", Size: "sm"}) {
			@ui.ItemMedia(ui.ItemMediaProps{}) {
				@ui.Icon(ui.IconProps{Name: "circle-check"})
			}
			@ui.ItemContent(ui.PartProps{}) {
				@ui.ItemTitle(ui.PartProps{}) {
					Payment received, small
				}
			}
		}
	</div>
}
```

### Icon

An icon in a small box before the text.

```elixir
defmodule MyAppWeb.ItemIcon do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Item

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.item variant="outline">
        <.item_media variant="icon"><.icon name="triangle-alert" /></.item_media>
        <.item_content>
          <.item_title>New sign-in to your account</.item_title>
          <.item_description>
            From a browser we have not seen before.
          </.item_description>
        </.item_content>
        <.item_actions>
          <.button size="sm" variant="outline">Review</.button>
        </.item_actions>
      </.item>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ itemIcon() {
	<div id="example" class="w-full max-w-md">
		@ui.Item(ui.ItemProps{Variant: "outline"}) {
			@ui.ItemMedia(ui.ItemMediaProps{Variant: "icon"}) {
				@ui.Icon(ui.IconProps{Name: "triangle-alert"})
			}
			@ui.ItemContent(ui.PartProps{}) {
				@ui.ItemTitle(ui.PartProps{}) {
					New sign-in to your account
				}
				@ui.ItemDescription(ui.PartProps{}) {
					From a browser we have not seen before.
				}
			}
			@ui.ItemActions(ui.PartProps{}) {
				@ui.Button(ui.ButtonProps{Size: "sm", Variant: "outline"}) {
					Review
				}
			}
		}
	</div>
}
```

### Avatar

Initials or a picture for a person or a team.

```elixir
defmodule MyAppWeb.ItemAvatar do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Avatar
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Item

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-md gap-4">
      <.item variant="outline">
        <.item_media>
          <.avatar>
            <.avatar_fallback>{"FD"}</.avatar_fallback>
          </.avatar>
        </.item_media>
        <.item_content>
          <.item_title>Front desk</.item_title>
          <.item_description>
            Answering calls until 18:00.
          </.item_description>
        </.item_content>
        <.item_actions>
          <.button size="icon-sm" variant="ghost" label="Add a person"><.icon name="plus" /></.button>
        </.item_actions>
      </.item>
      <.item variant="outline">
        <.item_media>
          <.avatar_group>
            <.avatar>
              <.avatar_fallback>{"SA"}</.avatar_fallback>
            </.avatar>
            <.avatar>
              <.avatar_fallback>{"DL"}</.avatar_fallback>
            </.avatar>
            <.avatar>
              <.avatar_fallback>{"AC"}</.avatar_fallback>
            </.avatar>
          </.avatar_group>
        </.item_media>
        <.item_content>
          <.item_title>Three teams</.item_title>
          <.item_description>
            Sales, delivery and accounts.
          </.item_description>
        </.item_content>
      </.item>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ itemAvatar() {
	<div id="example" class="grid w-full max-w-md gap-4">
		@ui.Item(ui.ItemProps{Variant: "outline"}) {
			@ui.ItemMedia(ui.ItemMediaProps{}) {
				@ui.Avatar(ui.AvatarProps{}) {
					@ui.AvatarFallback(ui.PartProps{}) {
						FD
					}
				}
			}
			@ui.ItemContent(ui.PartProps{}) {
				@ui.ItemTitle(ui.PartProps{}) {
					Front desk
				}
				@ui.ItemDescription(ui.PartProps{}) {
					Answering calls until 18:00.
				}
			}
			@ui.ItemActions(ui.PartProps{}) {
				@ui.Button(ui.ButtonProps{Size: "icon-sm", Variant: "ghost", Label: "Add a person"}) {
					@ui.Icon(ui.IconProps{Name: "plus"})
				}
			}
		}
		@ui.Item(ui.ItemProps{Variant: "outline"}) {
			@ui.ItemMedia(ui.ItemMediaProps{}) {
				@ui.AvatarGroup(ui.AvatarGroupProps{}) {
					@ui.Avatar(ui.AvatarProps{}) {
						@ui.AvatarFallback(ui.PartProps{}) {
							SA
						}
					}
					@ui.Avatar(ui.AvatarProps{}) {
						@ui.AvatarFallback(ui.PartProps{}) {
							DL
						}
					}
					@ui.Avatar(ui.AvatarProps{}) {
						@ui.AvatarFallback(ui.PartProps{}) {
							AC
						}
					}
				}
			}
			@ui.ItemContent(ui.PartProps{}) {
				@ui.ItemTitle(ui.PartProps{}) {
					Three teams
				}
				@ui.ItemDescription(ui.PartProps{}) {
					Sales, delivery and accounts.
				}
			}
		}
	</div>
}
```

### Image

A square picture, for a product or a file preview.

```elixir
defmodule MyAppWeb.ItemImage do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Item

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:art, fn ->
       "data:image/svg+xml," <>
         URI.encode(
           ~s(<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 40 40"><rect width="40" height="40" fill="slategray"/><circle cx="14" cy="14" r="6" fill="gainsboro"/><path d="M0 40l16-16 8 8 6-6 10 10v4z" fill="lightsteelblue"/></svg>)
         )
     end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.item_group role="list">
        <div
          :for={
            {name, note, price} <- [
              {"Ceramic mug", "In stock: 24",
               "TZS 12,000"},
              {"Cotton tote", "In stock: 8", "TZS 18,500"}
            ]
          }
          role="listitem"
        >
          <.item>
            <.item_media variant="image"><img src={@art} alt="" /></.item_media>
            <.item_content>
              <.item_title>{name}</.item_title>
              <.item_description>{note}</.item_description>
            </.item_content>
            <.item_content>
              <.item_description>{price}</.item_description>
            </.item_content>
          </.item>
        </div>
      </.item_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ itemImage() {
	{{
		art := itemImageArt
		products := []struct{ name, note, price string }{
			{"Ceramic mug", "In stock: 24", "TZS 12,000"},
			{"Cotton tote", "In stock: 8", "TZS 18,500"},
		}
	}}
	<div id="example" class="w-full max-w-md">
		@ui.ItemGroup(ui.PartProps{Attrs: templ.Attributes{"role": "list"}}) {
			for _, p := range products {
				<div role="listitem">
					@ui.Item(ui.ItemProps{}) {
						@ui.ItemMedia(ui.ItemMediaProps{Variant: "image"}) {
							<img src={ art } alt=""/>
						}
						@ui.ItemContent(ui.PartProps{}) {
							@ui.ItemTitle(ui.PartProps{}) {
								{ p.name }
							}
							@ui.ItemDescription(ui.PartProps{}) {
								{ p.note }
							}
						}
						@ui.ItemContent(ui.PartProps{}) {
							@ui.ItemDescription(ui.PartProps{}) {
								{ p.price }
							}
						}
					}
				</div>
			}
		}
	</div>
}

// An SVG picture, written out as an address.
const itemImageArt = templ.SafeURL("data:image/svg+xml," +
	`%3Csvg%20xmlns=%22http://www.w3.org/2000/svg%22%20viewBox=%220%200%2040%2040%22%3E%3Crect%20width=%2240%22%20height=%2240%22%20fill=%22slategray%22/%3E%3Ccircle%20cx=%2214%22%20cy=%2214%22%20r=%226%22%20fill=%22gainsboro%22/%3E%3Cpath%20d=%22M0%2040l16-16%208%208%206-6%2010%2010v4z%22%20fill=%22lightsteelblue%22/%3E%3C/svg%3E`)
```

### Group

Several items with separators read as one list.

```elixir
defmodule MyAppWeb.ItemGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Avatar
  import MyAppWeb.Components.UI.Item

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.item_group role="list">
        <div
          :for={
            {mark, name, note, last} <- [
              {"SA", "Sales", "4 people online", false},
              {"DL", "Delivery", "2 people online",
               false},
              {"AC", "Accounts", "Nobody online", true}
            ]
          }
          role="listitem"
        >
          <.item>
            <.item_media>
              <.avatar>
                <.avatar_fallback>{mark}</.avatar_fallback>
              </.avatar>
            </.item_media>
            <.item_content>
              <.item_title>{name}</.item_title>
              <.item_description>{note}</.item_description>
            </.item_content>
          </.item>
          <.item_separator :if={!last} />
        </div>
      </.item_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ itemGroup() {
	{{
		rows := []struct {
			mark, name, note string
			last             bool
		}{
			{"SA", "Sales", "4 people online", false},
			{"DL", "Delivery", "2 people online", false},
			{"AC", "Accounts", "Nobody online", true},
		}
	}}
	<div id="example" class="w-full max-w-md">
		@ui.ItemGroup(ui.PartProps{Attrs: templ.Attributes{"role": "list"}}) {
			for _, row := range rows {
				<div role="listitem">
					@ui.Item(ui.ItemProps{}) {
						@ui.ItemMedia(ui.ItemMediaProps{}) {
							@ui.Avatar(ui.AvatarProps{}) {
								@ui.AvatarFallback(ui.PartProps{}) {
									{ row.mark }
								}
							}
						}
						@ui.ItemContent(ui.PartProps{}) {
							@ui.ItemTitle(ui.PartProps{}) {
								{ row.name }
							}
							@ui.ItemDescription(ui.PartProps{}) {
								{ row.note }
							}
						}
					}
					if !row.last {
						@ui.ItemSeparator(ui.PartProps{})
					}
				</div>
			}
		}
	</div>
}
```

### Header and footer

A full-width row above or below the main content.

```elixir
defmodule MyAppWeb.ItemHeader do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Item

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-md gap-4 sm:grid-cols-2">
      <.item
        :for={
          {name, state, note} <- [
            {"Morning round", "On the way",
             "6 stops, 2 left"},
            {"Evening round", "Planned",
             "4 stops"}
          ]
        }
        variant="outline"
      >
        <.item_header>
          <.badge variant="secondary">{state}</.badge>
        </.item_header>
        <.item_content>
          <.item_title>{name}</.item_title>
        </.item_content>
        <.item_footer><span class="text-sm text-muted-foreground">{note}</span></.item_footer>
      </.item>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ itemHeader() {
	{{
		rounds := []struct{ name, state, note string }{
			{"Morning round", "On the way", "6 stops, 2 left"},
			{"Evening round", "Planned", "4 stops"},
		}
	}}
	<div id="example" class="grid w-full max-w-md gap-4 sm:grid-cols-2">
		for _, r := range rounds {
			@ui.Item(ui.ItemProps{Variant: "outline"}) {
				@ui.ItemHeader(ui.PartProps{}) {
					@ui.Badge(ui.BadgeProps{Variant: "secondary"}) {
						{ r.state }
					}
				}
				@ui.ItemContent(ui.PartProps{}) {
					@ui.ItemTitle(ui.PartProps{}) {
						{ r.name }
					}
				}
				@ui.ItemFooter(ui.PartProps{}) {
					<span class="text-sm text-muted-foreground">{ r.note }</span>
				}
			}
		}
	</div>
}
```

### Links

A whole row can be a link.

```elixir
defmodule MyAppWeb.ItemLinks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Item
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-lg flex-col gap-4 p-6">
      <.item variant="outline" href="#plain">
        <.item_content>
          <.item_title>A plain link</.item_title>
          <.item_description>The whole row is the link.</.item_description>
        </.item_content>
        <.item_actions>
          <.icon name="chevron-right" class="rtl:-scale-x-100" />
        </.item_actions>
      </.item>
      <.item variant="outline" navigate="/components/item">
        <.item_content>
          <.item_title>Another link</.item_title>
          <.item_description>It dims on hover.</.item_description>
        </.item_content>
        <.item_actions>
          <.icon name="chevron-right" class="rtl:-scale-x-100" />
        </.item_actions>
      </.item>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ itemLinks() {
	<div id="example" class="flex w-full max-w-lg flex-col gap-4 p-6">
		@ui.Item(ui.ItemProps{Variant: "outline", Href: "#plain"}) {
			@ui.ItemContent(ui.PartProps{}) {
				@ui.ItemTitle(ui.PartProps{}) {
					A plain link
				}
				@ui.ItemDescription(ui.PartProps{}) {
					The whole row is the link.
				}
			}
			@ui.ItemActions(ui.PartProps{}) {
				@ui.Icon(ui.IconProps{Name: "chevron-right", Class: "rtl:-scale-x-100"})
			}
		}
		@ui.Item(ui.ItemProps{Variant: "outline", Href: "/components/item"}) {
			@ui.ItemContent(ui.PartProps{}) {
				@ui.ItemTitle(ui.PartProps{}) {
					Another link
				}
				@ui.ItemDescription(ui.PartProps{}) {
					It dims on hover.
				}
			}
			@ui.ItemActions(ui.PartProps{}) {
				@ui.Icon(ui.IconProps{Name: "chevron-right", Class: "rtl:-scale-x-100"})
			}
		}
	</div>
}
```

### Dropdown

A menu in the actions of a row.

```elixir
defmodule MyAppWeb.ItemDropdown do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Item

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.item variant="outline">
        <.item_content>
          <.item_title>Invoice 1042</.item_title>
          <.item_description>Due on Friday.</.item_description>
        </.item_content>
        <.item_actions>
          <.dropdown_menu id={"#{@id}-menu"}>
            <.dropdown_menu_trigger>
              <button
                type="button"
                aria-label="Invoice actions"
                class="inline-flex size-8 items-center justify-center rounded-md hover:bg-accent"
              >
                <.icon name="ellipsis" />
              </button>
            </.dropdown_menu_trigger>
            <.dropdown_menu_content align="end">
              <.dropdown_menu_item>Send a reminder</.dropdown_menu_item>
              <.dropdown_menu_item>Download</.dropdown_menu_item>
              <.dropdown_menu_separator />
              <.dropdown_menu_item variant="destructive">
                Cancel invoice
              </.dropdown_menu_item>
            </.dropdown_menu_content>
          </.dropdown_menu>
        </.item_actions>
      </.item>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ itemDropdown() {
	<div id="example" class="w-full max-w-md">
		@ui.Item(ui.ItemProps{Variant: "outline"}) {
			@ui.ItemContent(ui.PartProps{}) {
				@ui.ItemTitle(ui.PartProps{}) {
					Invoice 1042
				}
				@ui.ItemDescription(ui.PartProps{}) {
					Due on Friday.
				}
			}
			@ui.ItemActions(ui.PartProps{}) {
				@ui.DropdownMenu(ui.DropdownMenuProps{ID: "example-menu"}) {
					@ui.DropdownMenuTrigger(ui.DropdownMenuTriggerProps{}) {
						<button
							type="button"
							aria-label="Invoice actions"
							class="inline-flex size-8 items-center justify-center rounded-md hover:bg-accent"
						>
							@ui.Icon(ui.IconProps{Name: "ellipsis"})
						</button>
					}
					@ui.DropdownMenuContent(ui.DropdownMenuContentProps{Align: "end"}) {
						@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
							Send a reminder
						}
						@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
							Download
						}
						@ui.DropdownMenuSeparator(ui.PartProps{})
						@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Variant: "destructive"}) {
							Cancel invoice
						}
					}
				}
			}
		}
	</div>
}
```

### Movement under the pointer

The first row goes up a little. In the second, the arrow moves and the icon turns.

```elixir
defmodule MyAppWeb.ItemHover do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Item
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.IconTile

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-lg flex-col gap-4 p-6">
      <.item variant="outline" href="#lift" hover="lift">
        <.item_content>
          <.item_title>A plain link</.item_title>
          <.item_description>The whole row is the link.</.item_description>
        </.item_content>
      </.item>
      <.item variant="outline" href="#nudge" hover="nudge">
        <.item_media>
          <.icon_tile hover="tilt"><.icon name="bell" /></.icon_tile>
        </.item_media>
        <.item_content>
          <.item_title>Another link</.item_title>
          <.item_description>The whole row is the link.</.item_description>
        </.item_content>
        <.item_actions>
          <.icon name="chevron-right" class="rtl:-scale-x-100" />
        </.item_actions>
      </.item>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ itemHover() {
	<div id="example" class="flex w-full max-w-lg flex-col gap-4 p-6">
		@ui.Item(ui.ItemProps{Variant: "outline", Href: "#lift", Hover: "lift"}) {
			@ui.ItemContent(ui.PartProps{}) {
				@ui.ItemTitle(ui.PartProps{}) {
					A plain link
				}
				@ui.ItemDescription(ui.PartProps{}) {
					The whole row is the link.
				}
			}
		}
		@ui.Item(ui.ItemProps{Variant: "outline", Href: "#nudge", Hover: "nudge"}) {
			@ui.ItemMedia(ui.ItemMediaProps{}) {
				@ui.IconTile(ui.IconTileProps{Hover: "tilt"}) {
					@ui.Icon(ui.IconProps{Name: "bell"})
				}
			}
			@ui.ItemContent(ui.PartProps{}) {
				@ui.ItemTitle(ui.PartProps{}) {
					Another link
				}
				@ui.ItemDescription(ui.PartProps{}) {
					The whole row is the link.
				}
			}
			@ui.ItemActions(ui.PartProps{}) {
				@ui.Icon(ui.IconProps{Name: "chevron-right", Class: "rtl:-scale-x-100"})
			}
		}
	</div>
}
```

### Right to left

Media starts at the right and actions end at the left.

```elixir
defmodule MyAppWeb.ItemRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Item

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="w-full max-w-md">
      <.item variant="outline">
        <.item_media variant="icon"><.icon name="bell" /></.item_media>
        <.item_content>
          <.item_title>{"التنبيهات"}</.item_title>
          <.item_description>{"اختر ما نخبرك به."}</.item_description>
        </.item_content>
        <.item_actions><.button size="sm" variant="outline">{"إدارة"}</.button></.item_actions>
      </.item>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ itemRTL() {
	<div id="example" dir="rtl" lang="ar" class="w-full max-w-md">
		@ui.Item(ui.ItemProps{Variant: "outline"}) {
			@ui.ItemMedia(ui.ItemMediaProps{Variant: "icon"}) {
				@ui.Icon(ui.IconProps{Name: "bell"})
			}
			@ui.ItemContent(ui.PartProps{}) {
				@ui.ItemTitle(ui.PartProps{}) {
					التنبيهات
				}
				@ui.ItemDescription(ui.PartProps{}) {
					اختر ما نخبرك به.
				}
			}
			@ui.ItemActions(ui.PartProps{}) {
				@ui.Button(ui.ButtonProps{Size: "sm", Variant: "outline"}) {
					إدارة
				}
			}
		}
	</div>
}
```

## About

Markup only, no JavaScript. shadcn/ui new-york v4's `item` and its parts. An
item is a flexible row with an optional media tile, a title and description,
and actions at the end.

    <.item_group>
      <.item variant="outline">
        <.item_media variant="icon"><.icon name="bell" /></.item_media>
        <.item_content>
          <.item_title>Notifications</.item_title>
          <.item_description>Choose what we tell you about.</.item_description>
        </.item_content>
        <.item_actions><.button size="sm" variant="outline">Open</.button></.item_actions>
      </.item>
      <.item_separator />
      <.item navigate="/billing">…</.item>
    </.item_group>

### Links

`navigate`, `patch` or `href` makes the whole item a link, as on
`Phoenix.Component.link/1`: the same classes on an `<a>`, which dims on hover
(`hover:bg-accent/50`). A link item should not hold another link or a button.
shadcn does this with `asChild`.

`hover="lift"` raises the row a little, and `hover="nudge"` moves the arrow at its end:

    <.item navigate="/billing" hover="nudge">
      <.item_content>…</.item_content>
      <.item_actions><.icon name="chevron-right" class="rtl:-scale-x-100" /></.item_actions>
    </.item>

### Lists

`item_group` is a plain container. shadcn gives it `role="list"`, but a list
may contain only `listitem`s, and an item is a `div` or a link, which axe
reports as a broken list. To announce a list, put `role="list"` on the group
and wrap every item in an element with `role="listitem"` (do not put the role
on a link item: it would replace the link).

## API Reference

### `<.item>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `variant` | `"default" \| "outline" \| "muted"` | `"default"` |  |
| `size` | `"default" \| "sm"` | `"default"` | `default` is `p-4`; `sm` is `px-4 py-3`. |
| `hover` | `"none" \| "lift" \| "nudge"` | `"none"` | Movement under the pointer: the row goes up a little, or the arrow at its end moves. |
| `navigate` | `string` | `nil` | Makes the item a link that navigates (a new LiveView). |
| `patch` | `string` | `nil` | Makes the item a link that patches the current LiveView. |
| `href` | `string` | `nil` | Makes the item a plain link. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the item or the link: `id`, `phx-click`, `aria-*`, `target`. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.item_media>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `variant` | `"default" \| "icon" \| "image"` | `"default"` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | An icon or an `img`. |

### `<.item_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | An `item_title` and an `item_description`. |

### `<.item_title>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.item_description>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.item_actions>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | Buttons or links at the end of the row. |

### `<.item_header>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.item_footer>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.item_group>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The items and separators. |

### `<.item_separator>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## API Reference (Go)

### `ui.Item`

`Item(p ItemProps)`

Item renders a row, or a link when Href or Patch is given.

| Field | Type | Description |
| --- | --- | --- |
| `Variant` | `string` | default, outline or muted. |
| `Size` | `string` | default or sm. |
| `Hover` | `string` | none, lift or nudge. |
| `Href` | `string` | Href renders the item as a link. |
| `Patch` | `string` | Patch renders the item as an htmx patch link. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ItemMedia`

`ItemMedia(p ItemMediaProps)`

ItemMedia holds an icon, avatar or image at the start of an Item.

| Field | Type | Description |
| --- | --- | --- |
| `Variant` | `string` | default, icon or image. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ItemContent`

`ItemContent(p PartProps)`

ItemContent holds the ItemTitle and ItemDescription.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ItemTitle`

`ItemTitle(p PartProps)`

ItemTitle is the primary line of an Item.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ItemDescription`

`ItemDescription(p PartProps)`

ItemDescription is the secondary line under ItemTitle.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ItemActions`

`ItemActions(p PartProps)`

ItemActions holds buttons or links at the end of an Item.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ItemHeader`

`ItemHeader(p PartProps)`

ItemHeader spans the full width above the row content.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ItemFooter`

`ItemFooter(p PartProps)`

ItemFooter spans the full width below the row content.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ItemGroup`

`ItemGroup(p PartProps)`

ItemGroup stacks items and separators vertically.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ItemSeparator`

`ItemSeparator(p PartProps)`

ItemSeparator draws a decorative line between two items.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: none

No keys of its own. A plain item is not focusable; a link item is a link, and
