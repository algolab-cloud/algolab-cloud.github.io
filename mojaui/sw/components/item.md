# Item

Safu inayoweza kubadilika yenye picha, kichwa, maelezo na vitendo, ambayo inaweza kuwa kiungo.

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

## Usakinishaji

```bash
mix moja_ui.add item
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

`item/1` inapanga safu moja: picha, maudhui na vitendo. Ipe `navigate`, `patch` au `href` ili safu nzima iwe kiungo.

```heex
<.item variant="outline">
  <.item_content>
    <.item_title>Arifa</.item_title>
    <.item_description>Chagua tunachokujulisha.</.item_description>
  </.item_content>
  <.item_actions>Simamia</.item_actions>
</.item>
```

## Muundo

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

## Item au field

Tumia `item/1` kuonyesha kitu. Tumia `field/1` safu inapobeba kidhibiti cha fomu chenye lebo na kosa.

## Mifano

### Aina na ukubwa

Safu yenye mpaka au rangi ya nyuma inayosimama peke yake.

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

### Aina

Kawaida, yenye mpaka na yenye rangi hafifu.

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

### Ukubwa

Ukubwa mdogo kwa orodha zilizobana.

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

### Aikoni

Aikoni ndani ya kisanduku kidogo kabla ya maandishi.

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

### Picha ya mtu

Herufi za kwanza au picha ya mtu au timu.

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

### Picha

Picha ya mraba, kwa bidhaa au hakikisho la faili.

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

### Kikundi

Vipengee kadhaa vyenye vitenganishi vinasomeka kama orodha moja.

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

### Kichwa na chini

Safu ya upana wote juu au chini ya maudhui makuu.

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

### Viungo

Safu nzima inaweza kuwa kiungo.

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

### Menyu

Menyu kwenye vitendo vya safu.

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

### Mwendo chini ya kielekezi

Mstari wa kwanza unapanda kidogo. Kwenye wa pili, mshale unasogea na ikoni inageuka.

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

### Kulia kwenda kushoto

Picha inaanzia kulia na vitendo vinaishia kushoto.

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

## Kuhusu

Maandishi ya HTML tu, hakuna JavaScript. `item` ya shadcn/ui new-york v4 na sehemu zake. Item ni safu inayoweza kubadilika yenye kigae cha picha ukipenda, kichwa na maelezo, na vitendo mwishoni.

```heex
<.item_group>
  <.item variant="outline">
    <.item_media variant="icon"><.icon name="bell" /></.item_media>
    <.item_content>
      <.item_title>Arifa</.item_title>
      <.item_description>Chagua tunachokuambia.</.item_description>
    </.item_content>
    <.item_actions><.button size="sm" variant="outline">Fungua</.button></.item_actions>
  </.item>
  <.item_separator />
  <.item navigate="/billing">…</.item>
</.item_group>
```

### Viungo

`navigate`, `patch` au `href` vinaifanya item nzima kuwa kiungo, kama kwenye `Phoenix.Component.link/1`: madarasa yale yale kwenye `<a>`, inayofifia kielekezi kikipita (`hover:bg-accent/50`). Item ya kiungo isiwe na kiungo kingine au kitufe ndani yake. shadcn hufanya hivi kwa `asChild`.

`hover="lift"` huinua mstari kidogo, na `hover="nudge"` husogeza mshale ulio mwisho wake.

### Orodha

`item_group` ni chombo cha kawaida. shadcn inaipa `role="list"`, lakini orodha inaweza kuwa na `listitem` tu, na item ni `div` au kiungo, ambacho axe huripoti kama orodha iliyovunjika. Ili kutangaza orodha, weka `role="list"` kwenye kikundi na ufunike kila item kwa kipengele chenye `role="listitem"` (usiweke jukumu hilo kwenye item ya kiungo: lingebadilisha kiungo).

## Marejeo ya API

### `<.item>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `variant` | `"default" \| "outline" \| "muted"` | `"default"` | `default`, `outline` au `muted`. |
| `size` | `"default" \| "sm"` | `"default"` | `default` (`p-4`) au `sm` (`px-4 py-3`). |
| `hover` | `"none" \| "lift" \| "nudge"` | `"none"` | mwendo chini ya kielekezi: `none`, `lift` (mstari unapanda kidogo) au `nudge` (mshale wa mwisho unasogea). |
| `navigate` | `string` | `nil` | inafanya item kuwa kiungo kinachohamia LiveView mpya. |
| `patch` | `string` | `nil` | inafanya item kuwa kiungo kinachosasisha LiveView ya sasa. |
| `href` | `string` | `nil` | inafanya item kuwa kiungo cha kawaida. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye item au kiungo: `id`, `phx-click`, `aria-*`, `target`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya item. |

### `<.item_media>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `variant` | `"default" \| "icon" \| "image"` | `"default"` | `default`, `icon` (kigae `size-8`) au `image` (`size-10`). |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | aikoni au `img`. |

### `<.item_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | `item_title` na `item_description`. |

### `<.item_title>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kichwa cha item. |

### `<.item_description>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maelezo ya item. |

### `<.item_actions>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | vitufe au viungo mwishoni mwa safu. |

### `<.item_header>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya safu ya juu. |

### `<.item_footer>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya safu ya chini. |

### `<.item_group>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. Weka `role="list"` hapa kutangaza orodha. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | item na vitenganishi. |

### `<.item_separator>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

## Marejeo ya API (Go)

### `ui.Item`

`Item(p ItemProps)`

Item renders a row, or a link when Href or Patch is given.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Variant` | `string` | `default`, `outline` au `muted`. |
| `Size` | `string` | `default` (`p-4`) au `sm` (`px-4 py-3`). |
| `Hover` | `string` | mwendo chini ya kielekezi: `none`, `lift` (mstari unapanda kidogo) au `nudge` (mshale wa mwisho unasogea). |
| `Href` | `string` | inafanya item kuwa kiungo cha kawaida. |
| `Patch` | `string` | Patch renders the item as an htmx patch link. |
| `Class` | `string` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ItemMedia`

`ItemMedia(p ItemMediaProps)`

ItemMedia holds an icon, avatar or image at the start of an Item.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Variant` | `string` | `default`, `icon` (kigae `size-8`) au `image` (`size-10`). |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ItemContent`

`ItemContent(p PartProps)`

ItemContent holds the ItemTitle and ItemDescription.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ItemTitle`

`ItemTitle(p PartProps)`

ItemTitle is the primary line of an Item.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ItemDescription`

`ItemDescription(p PartProps)`

ItemDescription is the secondary line under ItemTitle.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ItemActions`

`ItemActions(p PartProps)`

ItemActions holds buttons or links at the end of an Item.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ItemHeader`

`ItemHeader(p PartProps)`

ItemHeader spans the full width above the row content.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ItemFooter`

`ItemFooter(p PartProps)`

ItemFooter spans the full width below the row content.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ItemGroup`

`ItemGroup(p PartProps)`

ItemGroup stacks items and separators vertically.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ItemSeparator`

`ItemSeparator(p PartProps)`

ItemSeparator draws a decorative line between two items.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Item ya kawaida haipati kitovu cha kibodi; item ya kiungo ni kiungo, na vitendo vyake ni vitufe au viungo, kwa hiyo `Tab` na `Enter` vinafanya kazi kama kawaida.
