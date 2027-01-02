# Card

A bordered surface with a header, title, description, action, content and footer.

```elixir
defmodule MyAppWeb.CardBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Card

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex p-6">
      <.card class="w-full max-w-sm">
        <.card_header>
          <.card_title>Balance</.card_title>
          <.card_description>
            Outstanding on the main account
          </.card_description>
        </.card_header>
        <.card_content>
          <p class="text-2xl font-semibold tabular-nums">{"TZS 1,240,000"}</p>
        </.card_content>
        <.card_footer class="gap-2">
          <.button>Pay now</.button>
          <.button variant="outline">Statement</.button>
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ cardBasic() {
	<div id="example" class="flex p-6">
		@ui.Card(ui.CardProps{Class: "w-full max-w-sm"}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					Balance
				}
				@ui.CardDescription(ui.PartProps{}) {
					Outstanding on the main account
				}
			}
			@ui.CardContent(ui.PartProps{}) {
				<p class="text-2xl font-semibold tabular-nums">TZS 1,240,000</p>
			}
			@ui.CardFooter(ui.PartProps{Class: "gap-2"}) {
				@ui.Button(ui.ButtonProps{}) {
					Pay now
				}
				@ui.Button(ui.ButtonProps{Variant: "outline"}) {
					Statement
				}
			}
		}
	</div>
}
```

## Installation

```bash
mix moja_ui.add card
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.card>
  <.card_header>
    <.card_title>Balance</.card_title>
    <.card_description>Owed on the account</.card_description>
  </.card_header>
  <.card_content>TZS 1,240,000</.card_content>
</.card>
```

## Composition

```text
card
├─ card_header
│  ├─ card_title
│  ├─ card_description
│  └─ card_action
├─ card_content
└─ card_footer
```

Use only the parts you need.

## Accessibility

The title is a `div`. Where it is a heading of the page, add `role="heading"` and `aria-level`.

## Examples

### Surfaces

With a shadow, with a line only, as a quiet fill, and as a frame.

```elixir
defmodule MyAppWeb.CardVariants do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card

  defp surfaces do
    [
      {"default", "Shadow"},
      {"outline", "Line"},
      {"muted", "Quiet"},
      {"frame", "Frame"}
    ]
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-3xl gap-6 p-6 sm:grid-cols-2">
      <.card :for={{variant, title} <- surfaces()} variant={variant}>
        <.card_header>
          <.card_title>{title}</.card_title>
          <.card_description>
            Outstanding on the main account
          </.card_description>
        </.card_header>
        <.card_content>
          <p class="text-2xl font-semibold tabular-nums">{"TZS 1,240,000"}</p>
        </.card_content>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ cardVariants() {
	{{
		surfaces := []struct{ variant, title string }{
			{"default", "Shadow"},
			{"outline", "Line"},
			{"muted", "Quiet"},
			{"frame", "Frame"},
		}
	}}
	<div id="example" class="grid w-full max-w-3xl gap-6 p-6 sm:grid-cols-2">
		for _, s := range surfaces {
			@ui.Card(ui.CardProps{Variant: s.variant}) {
				@ui.CardHeader(ui.PartProps{}) {
					@ui.CardTitle(ui.CardTitleProps{}) {
						{ s.title }
					}
					@ui.CardDescription(ui.PartProps{}) {
						Outstanding on the main account
					}
				}
				@ui.CardContent(ui.PartProps{}) {
					<p class="text-2xl font-semibold tabular-nums">TZS 1,240,000</p>
				}
			}
		}
	</div>
}
```

### Panels in a frame

Every card_content is a panel of its own on a muted tray.

```elixir
defmodule MyAppWeb.CardFrame do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.IconTile

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full justify-center p-6">
      <.card variant="frame" class="w-full max-w-md">
        <.card_header class="flex items-center justify-between">
          <.card_title>Ways to pay</.card_title>
          <.card_action>
            <.button variant="outline" size="sm">
              <.icon name="plus" />Add
            </.button>
          </.card_action>
        </.card_header>
        <.card_content class="flex items-center gap-3 text-sm">
          <.icon_tile><.icon name="phone" /></.icon_tile>
          <div class="min-w-0 flex-1">
            <p class="font-medium">Mobile money</p>
            <p class="text-muted-foreground">{"•••• 4821"}</p>
          </div>
          <.badge variant="success">Default</.badge>
        </.card_content>
        <.card_content class="flex items-center gap-3 text-sm">
          <.icon_tile><.icon name="credit-card" /></.icon_tile>
          <div class="min-w-0 flex-1">
            <p class="font-medium">Bank card</p>
            <p class="text-muted-foreground">{"•••• 0934"}</p>
          </div>
          <.badge variant="warning">Expires soon</.badge>
        </.card_content>
        <.card_footer class="text-sm text-muted-foreground">
          Payments are taken on the first of the month.
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ cardFrame() {
	<div id="example" class="flex w-full justify-center p-6">
		@ui.Card(ui.CardProps{Variant: "frame", Class: "w-full max-w-md"}) {
			@ui.CardHeader(ui.PartProps{Class: "flex items-center justify-between"}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					Ways to pay
				}
				@ui.CardAction(ui.PartProps{}) {
					@ui.Button(ui.ButtonProps{Variant: "outline", Size: "sm"}) {
						@ui.Icon(ui.IconProps{Name: "plus"})
						Add
					}
				}
			}
			@ui.CardContent(ui.PartProps{Class: "flex items-center gap-3 text-sm"}) {
				@ui.IconTile(ui.IconTileProps{}) {
					@ui.Icon(ui.IconProps{Name: "phone"})
				}
				<div class="min-w-0 flex-1">
					<p class="font-medium">Mobile money</p>
					<p class="text-muted-foreground">•••• 4821</p>
				</div>
				@ui.Badge(ui.BadgeProps{Variant: "success"}) {
					Default
				}
			}
			@ui.CardContent(ui.PartProps{Class: "flex items-center gap-3 text-sm"}) {
				@ui.IconTile(ui.IconTileProps{}) {
					@ui.Icon(ui.IconProps{Name: "credit-card"})
				}
				<div class="min-w-0 flex-1">
					<p class="font-medium">Bank card</p>
					<p class="text-muted-foreground">•••• 0934</p>
				</div>
				@ui.Badge(ui.BadgeProps{Variant: "warning"}) {
					Expires soon
				}
			}
			@ui.CardFooter(ui.PartProps{Class: "text-sm text-muted-foreground"}) {
				Payments are taken on the first of the month.
			}
		}
	</div>
}
```

### Plan and usage

A figure against its limit, then what it is made of.

```elixir
defmodule MyAppWeb.CardUsage do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Progress

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full justify-center p-6">
      <.card variant="frame" class="w-full max-w-md">
        <.card_header class="flex items-center justify-between">
          <.card_title>Three days left this month</.card_title>
          <.card_action>
            <.button variant="outline" size="sm">Change plan</.button>
          </.card_action>
        </.card_header>
        <.card_content class="grid gap-4">
          <div class="grid gap-2">
            <div class="flex items-baseline justify-between gap-4">
              <span class="text-sm text-muted-foreground">Messages sent</span>
              <span class="font-semibold tabular-nums">{"9,040 / 10,000"}</span>
            </div>
            <.progress value={90.4} label="Messages sent" />
          </div>
          <dl class="grid gap-2 border-t pt-4 text-sm">
            <div class="flex justify-between gap-4">
              <dt class="text-muted-foreground">Reminders</dt>
              <dd class="tabular-nums">{"5,210"}</dd>
            </div>
            <div class="flex justify-between gap-4">
              <dt class="text-muted-foreground">Receipts</dt>
              <dd class="tabular-nums">{"2,730"}</dd>
            </div>
            <div class="flex justify-between gap-4">
              <dt class="text-muted-foreground">Replies</dt>
              <dd class="tabular-nums">{"1,100"}</dd>
            </div>
          </dl>
        </.card_content>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ cardUsage() {
	<div id="example" class="flex w-full justify-center p-6">
		@ui.Card(ui.CardProps{Variant: "frame", Class: "w-full max-w-md"}) {
			@ui.CardHeader(ui.PartProps{Class: "flex items-center justify-between"}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					Three days left this month
				}
				@ui.CardAction(ui.PartProps{}) {
					@ui.Button(ui.ButtonProps{Variant: "outline", Size: "sm"}) {
						Change plan
					}
				}
			}
			@ui.CardContent(ui.PartProps{Class: "grid gap-4"}) {
				<div class="grid gap-2">
					<div class="flex items-baseline justify-between gap-4">
						<span class="text-sm text-muted-foreground">Messages sent</span>
						<span class="font-semibold tabular-nums">9,040 / 10,000</span>
					</div>
					@ui.Progress(ui.ProgressProps{Value: new(90.4), Label: "Messages sent"})
				</div>
				<dl class="grid gap-2 border-t pt-4 text-sm">
					<div class="flex justify-between gap-4">
						<dt class="text-muted-foreground">Reminders</dt>
						<dd class="tabular-nums">5,210</dd>
					</div>
					<div class="flex justify-between gap-4">
						<dt class="text-muted-foreground">Receipts</dt>
						<dd class="tabular-nums">2,730</dd>
					</div>
					<div class="flex justify-between gap-4">
						<dt class="text-muted-foreground">Replies</dt>
						<dd class="tabular-nums">1,100</dd>
					</div>
				</dl>
			}
		}
	</div>
}
```

### Tile, text and a link

A row of cards that each lead somewhere.

```elixir
defmodule MyAppWeb.CardFeature do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.IconTile

  defp features do
    [
      {"send", "Reminders",
       "A message goes out before an invoice is due."},
      {"chart-column", "Reports",
       "See what came in, by week and by month."},
      {"users", "Team",
       "Each person sees only what they need."}
    ]
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-3xl gap-4 p-6 sm:grid-cols-3">
      <.card :for={{icon, title, text} <- features()} variant="outline" size="sm">
        <.card_content class="flex h-full flex-col items-start gap-3 text-sm">
          <.icon_tile variant="soft"><.icon name={icon} /></.icon_tile>
          <p class="font-medium">{title}</p>
          <p class="text-muted-foreground">{text}</p>
          <a
            href="#"
            aria-label={gettext("Read more: %{title}", title: title)}
            class="mt-auto inline-flex items-center gap-1 font-medium text-primary underline-offset-4 hover:underline"
          >
            Read more
            <.icon name="chevron-right" class="size-3.5 rtl:-scale-x-100" />
          </a>
        </.card_content>
      </.card>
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

templ cardFeature() {
	{{
		features := []struct{ icon, title, text string }{
			{"send", "Reminders", "A message goes out before an invoice is due."},
			{"chart-column", "Reports", "See what came in, by week and by month."},
			{"users", "Team", "Each person sees only what they need."},
		}
	}}
	<div id="example" class="grid w-full max-w-3xl gap-4 p-6 sm:grid-cols-3">
		for _, f := range features {
			@ui.Card(ui.CardProps{Variant: "outline", Size: "sm"}) {
				@ui.CardContent(ui.PartProps{Class: "flex h-full flex-col items-start gap-3 text-sm"}) {
					@ui.IconTile(ui.IconTileProps{Variant: "soft"}) {
						@ui.Icon(ui.IconProps{Name: f.icon})
					}
					<p class="font-medium">{ f.title }</p>
					<p class="text-muted-foreground">{ f.text }</p>
					<a
						href="#"
						aria-label={ fmt.Sprintf("Read more: %v", f.title) }
						class="mt-auto inline-flex items-center gap-1 font-medium text-primary underline-offset-4 hover:underline"
					>
						Read more
						@ui.Icon(ui.IconProps{Name: "chevron-right", Class: "size-3.5 rtl:-scale-x-100"})
					</a>
				}
			}
		}
	</div>
}
```

### A deck of cards

Two edges behind the card say that more follow.

```elixir
defmodule MyAppWeb.CardDeck do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Card

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full justify-center p-6 pb-10">
      <div class="relative w-full max-w-sm">
        <div aria-hidden="true" class="absolute inset-x-6 -bottom-4 h-12 rounded-xl border bg-card">
        </div>
        <div aria-hidden="true" class="absolute inset-x-3 -bottom-2 h-12 rounded-xl border bg-card">
        </div>
        <.card class="relative">
          <.card_header>
            <.card_title>Approve a payment</.card_title>
            <.card_description>1 of 3 waiting for you</.card_description>
          </.card_header>
          <.card_content>
            <p class="text-2xl font-semibold tabular-nums">{"TZS 350,000"}</p>
          </.card_content>
          <.card_footer class="gap-2">
            <.button>Approve</.button>
            <.button variant="outline">Later</.button>
          </.card_footer>
        </.card>
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ cardDeck() {
	<div id="example" class="flex w-full justify-center p-6 pb-10">
		<div class="relative w-full max-w-sm">
			<div aria-hidden="true" class="absolute inset-x-6 -bottom-4 h-12 rounded-xl border bg-card"></div>
			<div aria-hidden="true" class="absolute inset-x-3 -bottom-2 h-12 rounded-xl border bg-card"></div>
			@ui.Card(ui.CardProps{Class: "relative"}) {
				@ui.CardHeader(ui.PartProps{}) {
					@ui.CardTitle(ui.CardTitleProps{}) {
						Approve a payment
					}
					@ui.CardDescription(ui.PartProps{}) {
						1 of 3 waiting for you
					}
				}
				@ui.CardContent(ui.PartProps{}) {
					<p class="text-2xl font-semibold tabular-nums">TZS 350,000</p>
				}
				@ui.CardFooter(ui.PartProps{Class: "gap-2"}) {
					@ui.Button(ui.ButtonProps{}) {
						Approve
					}
					@ui.Button(ui.ButtonProps{Variant: "outline"}) {
						Later
					}
				}
			}
		</div>
	</div>
}
```

### With an action

card_action sits at the end of the header.

```elixir
defmodule MyAppWeb.CardAction do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Card

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full justify-center p-6">
      <.card class="w-full max-w-sm">
        <.card_header class="border-b">
          <.card_title>Team members</.card_title>
          <.card_description>
            Three people can edit this account.
          </.card_description>
          <.card_action>
            <.button variant="link">Invite</.button>
          </.card_action>
        </.card_header>
        <.card_content class="grid gap-2 text-sm">
          <p>{"Amina Juma"}</p>
          <p>{"Baraka Mushi"}</p>
          <p>{"Neema Kileo"}</p>
        </.card_content>
        <.card_footer class="border-t">
          <p class="text-sm text-muted-foreground">
            Updated today
          </p>
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ cardAction() {
	<div id="example" class="flex w-full justify-center p-6">
		@ui.Card(ui.CardProps{Class: "w-full max-w-sm"}) {
			@ui.CardHeader(ui.PartProps{Class: "border-b"}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					Team members
				}
				@ui.CardDescription(ui.PartProps{}) {
					Three people can edit this account.
				}
				@ui.CardAction(ui.PartProps{}) {
					@ui.Button(ui.ButtonProps{Variant: "link"}) {
						Invite
					}
				}
			}
			@ui.CardContent(ui.PartProps{Class: "grid gap-2 text-sm"}) {
				<p>Amina Juma</p>
				<p>Baraka Mushi</p>
				<p>Neema Kileo</p>
			}
			@ui.CardFooter(ui.PartProps{Class: "border-t"}) {
				<p class="text-sm text-muted-foreground">
					Updated today
				</p>
			}
		}
	</div>
}
```

### With a picture

A picture at the top of the card, edge to edge.

```elixir
defmodule MyAppWeb.CardImage do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Badge

  # A small landscape drawn here, so the example needs no network.
  defp scene do
    svg =
      ~s|<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 160 90">| <>
        ~s|<rect width="160" height="90" fill="hsl(205 40% 82%)"/>| <>
        ~s|<circle cx="122" cy="24" r="12" fill="hsl(45 80% 85%)"/>| <>
        ~s|<path d="M0 90 48 36l34 36 24-22 54 40z" fill="hsl(150 25% 38%)"/></svg>|

    "data:image/svg+xml," <> URI.encode(svg, &URI.char_unreserved?/1)
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-6">
      <.card class="w-full max-w-sm overflow-hidden pt-0">
        <img src={scene()} alt="" class="aspect-video w-full object-cover" />
        <.card_header>
          <.card_title>Field visit</.card_title>
          <.card_description>
            Saturday, 9:00, at the north site.
          </.card_description>
          <.card_action>
            <.badge variant="secondary">New</.badge>
          </.card_action>
        </.card_header>
        <.card_footer>
          <.button class="w-full">Join the visit</.button>
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import (
	"net/url"
	"strings"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ cardImage() {
	<div id="example" class="flex justify-center p-6">
		@ui.Card(ui.CardProps{Class: "w-full max-w-sm overflow-hidden pt-0"}) {
			<img src={ cardImageScene() } alt="" class="aspect-video w-full object-cover"/>
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					Field visit
				}
				@ui.CardDescription(ui.PartProps{}) {
					Saturday, 9:00, at the north site.
				}
				@ui.CardAction(ui.PartProps{}) {
					@ui.Badge(ui.BadgeProps{Variant: "secondary"}) {
						New
					}
				}
			}
			@ui.CardFooter(ui.PartProps{}) {
				@ui.Button(ui.ButtonProps{Class: "w-full"}) {
					Join the visit
				}
			}
		}
	</div>
}

func cardImageScene() templ.SafeURL {
	svg := `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 160 90">` +
		`<rect width="160" height="90" fill="hsl(205 40% 82%)"/>` +
		`<circle cx="122" cy="24" r="12" fill="hsl(45 80% 85%)"/>` +
		`<path d="M0 90 48 36l34 36 24-22 54 40z" fill="hsl(150 25% 38%)"/></svg>`
	return templ.SafeURL(drawing(svg))
}

// drawing is the address of an SVG picture that stands in the address itself.
func drawing(svg string) string {
	return "data:image/svg+xml," + strings.ReplaceAll(url.QueryEscape(svg), "+", "%20")
}
```

### Small card

Less space and a smaller title, for a page with many cards.

```elixir
defmodule MyAppWeb.CardSize do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Card

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full justify-center p-6">
      <.card size="sm" class="w-full max-w-xs">
        <.card_header>
          <.card_title>Small card</.card_title>
          <.card_description>
            The same parts, closer together.
          </.card_description>
        </.card_header>
        <.card_content class="text-sm">
          Use it where several cards share a row.
        </.card_content>
        <.card_footer>
          <.button variant="outline" size="sm" class="w-full">Open</.button>
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ cardSize() {
	<div id="example" class="flex w-full justify-center p-6">
		@ui.Card(ui.CardProps{Size: "sm", Class: "w-full max-w-xs"}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					Small card
				}
				@ui.CardDescription(ui.PartProps{}) {
					The same parts, closer together.
				}
			}
			@ui.CardContent(ui.PartProps{Class: "text-sm"}) {
				Use it where several cards share a row.
			}
			@ui.CardFooter(ui.PartProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline", Size: "sm", Class: "w-full"}) {
					Open
				}
			}
		}
	</div>
}
```

### Spacing

One variable changes the space above, between and beside the parts.

```elixir
defmodule MyAppWeb.CardSpacing do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full justify-center p-6">
      <.card class="w-full max-w-xs [--card-spacing:0.75rem]">
        <.card_header>
          <.card_title>Compact card</.card_title>
          <.card_description>Less space, more rows.</.card_description>
        </.card_header>
        <.card_content class="grid gap-1 text-sm">
          <p class="flex justify-between">
            <span>Open calls</span><span class="tabular-nums">12</span>
          </p>
          <p class="flex justify-between">
            <span>Missed calls</span><span class="tabular-nums">3</span>
          </p>
        </.card_content>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ cardSpacing() {
	<div id="example" class="flex w-full justify-center p-6">
		@ui.Card(ui.CardProps{Class: "w-full max-w-xs [--card-spacing:0.75rem]"}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					Compact card
				}
				@ui.CardDescription(ui.PartProps{}) {
					Less space, more rows.
				}
			}
			@ui.CardContent(ui.PartProps{Class: "grid gap-1 text-sm"}) {
				<p class="flex justify-between">
					<span>Open calls</span><span class="tabular-nums">12</span>
				</p>
				<p class="flex justify-between">
					<span>Missed calls</span><span class="tabular-nums">3</span>
				</p>
			}
		}
	</div>
}
```

### Content only

A card with content alone.

```elixir
defmodule MyAppWeb.CardPlain do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap gap-4 p-6">
      <.card class="w-56">
        <.card_content>
          <p class="text-sm text-muted-foreground">Sales today</p>
          <p class="text-2xl font-semibold tabular-nums">128</p>
        </.card_content>
      </.card>
      <.card class="w-56">
        <.card_content>
          <p class="text-sm text-muted-foreground">Open invoices</p>
          <p class="text-2xl font-semibold tabular-nums">14</p>
        </.card_content>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ cardPlain() {
	<div id="example" class="flex flex-wrap gap-4 p-6">
		@ui.Card(ui.CardProps{Class: "w-56"}) {
			@ui.CardContent(ui.PartProps{}) {
				<p class="text-sm text-muted-foreground">Sales today</p>
				<p class="text-2xl font-semibold tabular-nums">128</p>
			}
		}
		@ui.Card(ui.CardProps{Class: "w-56"}) {
			@ui.CardContent(ui.PartProps{}) {
				<p class="text-sm text-muted-foreground">Open invoices</p>
				<p class="text-2xl font-semibold tabular-nums">14</p>
			}
		}
	</div>
}
```

### A card that is a link

The link of the title covers the card, and the button stays above it.

```elixir
defmodule MyAppWeb.CardLink do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Button

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-2xl gap-4 sm:grid-cols-2">
      <.card :for={n <- [1042, 1043]} interactive size="sm">
        <.card_header>
          <.card_title href={"#order-#{n}"}>
            {gettext("Order %{number}", number: n)}
          </.card_title>
          <.card_description>Order placed and paid.</.card_description>
          <.card_action>
            <.button size="sm" variant="outline">Track</.button>
          </.card_action>
        </.card_header>
      </.card>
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

templ cardLink() {
	<div id="example" class="grid w-full max-w-2xl gap-4 sm:grid-cols-2">
		for _, n := range []int{1042, 1043} {
			@ui.Card(ui.CardProps{Interactive: true, Size: "sm"}) {
				@ui.CardHeader(ui.PartProps{}) {
					@ui.CardTitle(ui.CardTitleProps{Href: "#order-" + cardItoa(n)}) {
						{ fmt.Sprintf("Order %v", n) }
					}
					@ui.CardDescription(ui.PartProps{}) {
						Order placed and paid.
					}
					@ui.CardAction(ui.PartProps{}) {
						@ui.Button(ui.ButtonProps{Size: "sm", Variant: "outline"}) {
							Track
						}
					}
				}
			}
		}
	</div>
}

func cardItoa(n int) string {
	switch n {
	case 1042:
		return "1042"
	case 1043:
		return "1043"
	default:
		return ""
	}
}
```

### A card that stands out

A coloured line for the one to notice. The words say why.

```elixir
defmodule MyAppWeb.CardTones do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-3xl gap-4 sm:grid-cols-3">
      <.card
        :for={
          {tone, title, text} <- [
            {"primary", "Monthly", "Our suggestion"},
            {"success", "Payment", "Paid"},
            {"destructive", "Upload stopped", "Try again"}
          ]
        }
        tone={tone}
        size="sm"
        animate
      >
        <.card_header>
          <.card_title>{title}</.card_title>
          <.card_description>{text}</.card_description>
        </.card_header>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ cardTones() {
	{{
		tones := []struct{ tone, title, text string }{
			{"primary", "Monthly", "Our suggestion"},
			{"success", "Payment", "Paid"},
			{"destructive", "Upload stopped", "Try again"},
		}
	}}
	<div id="example" class="grid w-full max-w-3xl gap-4 sm:grid-cols-3">
		for _, t := range tones {
			@ui.Card(ui.CardProps{Tone: t.tone, Size: "sm", Animate: true}) {
				@ui.CardHeader(ui.PartProps{}) {
					@ui.CardTitle(ui.CardTitleProps{}) {
						{ t.title }
					}
					@ui.CardDescription(ui.PartProps{}) {
						{ t.text }
					}
				}
			}
		}
	</div>
}
```

### Movement under the pointer

The first goes up a little, and a light follows the pointer on the second. The keyboard does the same.

```elixir
defmodule MyAppWeb.CardHover do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.IconTile

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-2xl gap-4 p-4 sm:grid-cols-2">
      <.card :for={hover <- ["lift", "light"]} id={"card-#{hover}"} hover={hover} size="sm">
        <.card_header>
          <.card_title href={"#card-#{hover}"}>
            Order placed and paid.
          </.card_title>
          <.card_description>Added to the main account</.card_description>
          <.card_action>
            <.icon_tile hover="tilt" variant="soft"><.icon name="package" /></.icon_tile>
          </.card_action>
        </.card_header>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ cardHover() {
	<div id="example" class="grid w-full max-w-2xl gap-4 p-4 sm:grid-cols-2">
		for _, hover := range []string{"lift", "light"} {
			@ui.Card(ui.CardProps{ID: "card-" + hover, Hover: hover, Size: "sm"}) {
				@ui.CardHeader(ui.PartProps{}) {
					@ui.CardTitle(ui.CardTitleProps{Href: "#card-" + hover}) {
						Order placed and paid.
					}
					@ui.CardDescription(ui.PartProps{}) {
						Added to the main account
					}
					@ui.CardAction(ui.PartProps{}) {
						@ui.IconTile(ui.IconTileProps{Hover: "tilt", Variant: "soft"}) {
							@ui.Icon(ui.IconProps{Name: "package"})
						}
					}
				}
			}
		}
	</div>
}
```

### Right to left

The header action moves to the left.

```elixir
defmodule MyAppWeb.CardRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="flex w-full justify-center p-6">
      <.card class="w-full max-w-sm">
        <.card_header>
          <.card_title>Balance</.card_title>
          <.card_description>Owed on the account</.card_description>
          <.card_action>
            <.button variant="link">Details</.button>
          </.card_action>
        </.card_header>
        <.card_content class="text-2xl font-semibold">{"TZS 1,240,000"}</.card_content>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ cardRTL() {
	<div id="example" dir="rtl" class="flex w-full justify-center p-6">
		@ui.Card(ui.CardProps{Class: "w-full max-w-sm"}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					Balance
				}
				@ui.CardDescription(ui.PartProps{}) {
					Owed on the account
				}
				@ui.CardAction(ui.PartProps{}) {
					@ui.Button(ui.ButtonProps{Variant: "link"}) {
						Details
					}
				}
			}
			@ui.CardContent(ui.PartProps{Class: "text-2xl font-semibold"}) {
				TZS 1,240,000
			}
		}
	</div>
}
```

## About

Markup only, no JavaScript, apart from `hover="light"`. Seven parts, as in shadcn/ui new-york v4:
`card/1`, `card_header/1`, `card_title/1`, `card_description/1`,
`card_action/1`, `card_content/1` and `card_footer/1`. Use the ones you need.

    <.card class="w-96">
      <.card_header>
        <.card_title>Balance</.card_title>
        <.card_description>Outstanding on the account</.card_description>
        <.card_action><.button variant="link">Details</.button></.card_action>
      </.card_header>
      <.card_content>TZS 1,240,000</.card_content>
      <.card_footer class="gap-2">
        <.button>Pay</.button>
        <.button variant="outline">Statement</.button>
      </.card_footer>
    </.card>

`card_action` sits at the end of the header, beside the title and the
description. A card is `rounded-xl` with a border and `shadow-sm`.

`variant` changes the surface: `outline` has no shadow, `muted` is a quiet fill
with no line, and `frame` is a muted tray in which every `card_content` is a
raised panel, with the header and the footer on the tray:

    <.card variant="frame">
      <.card_header><.card_title>Plan</.card_title></.card_header>
      <.card_content>First panel</.card_content>
      <.card_content>Second panel</.card_content>
    </.card>

`hover` lets the card move under the pointer, and the same with the keyboard focus in it:
`lift` raises it a little, and `light` lets a soft light follow the pointer. `light` has a
small script and needs an `id`. A card with `overflow-hidden` should not lift: clip the
picture in it.

    <.card id="order-1042" hover="light">…</.card>

`tone` outlines a card that stands out, such as one you suggest: `primary`,
`success` or `destructive`. Say why in words too. `animate` lets the card come in
when it first shows, for one that is added while the person looks.

### A card that is a link

Give `card_title` a `navigate`, `patch` or `href` and its link covers the whole
card. With `interactive` the card answers the pointer: its line and its shadow
grow a little stronger. It stays where it is.

    <.card interactive>
      <.card_header>
        <.card_title navigate="/orders/1042">Order 1042</.card_title>
        <.card_action><.button size="sm">Track</.button></.card_action>
      </.card_header>
    </.card>

Buttons in `card_action` and `card_footer` stay above that link. A control elsewhere in
the card needs `class="relative z-10"`.

A `card_content` with `class="p-0"` lets a list or a table fill its panel.

One variable, `--card-spacing`, is the space above, below, between and beside
the parts: 1.5rem, or 1rem with `size="sm"` (1rem and 0.75rem in a `frame`). Set your own with
`class="[--card-spacing:1.25rem]"`. A part you add yourself lines up with
`px-(--card-spacing)`, and `-mx-(--card-spacing)` takes something inside a part
to the card's edges.

The title is a `div`, as in shadcn. Where a heading level matters to the page,
give it one: `<.card_title role="heading" aria-level="2">`.

## API Reference

### `<.card>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `variant` | `"default" \| "outline" \| "muted" \| "frame"` | `"default"` | The surface. `frame`: a muted tray with every `card_content` as a raised panel. |
| `tone` | `"none" \| "primary" \| "success" \| "destructive"` | `"none"` | Outlines a card that stands out from its neighbours. |
| `interactive` | `boolean` | `false` | The line and the shadow answer the pointer. For a card whose title is a link. |
| `hover` | `"none" \| "lift" \| "light"` | `"none"` | Movement under the pointer and with the keyboard focus. `light` needs an `id`. |
| `id` | `string` | `nil` | Needed by `hover="light"`. |
| `animate` | `boolean` | `false` | The card comes in when it first shows. |
| `size` | `"default" \| "sm"` | `"default"` | `sm`: less space and a smaller title, for a dense page. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.card_header>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.card_title>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `navigate` | `string` | `nil` | The title links to a new LiveView. |
| `patch` | `string` | `nil` | The title patches the current LiveView. |
| `href` | `string` | `nil` | The title is a plain link. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.card_description>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.card_action>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.card_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.card_footer>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## API Reference (Go)

### `ui.Card`

`Card(p CardProps)`

Card is a bordered surface that groups related content.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | Needed by `hover="light"`. |
| `Variant` | `string` | default, outline (no shadow), muted (a quiet fill) or frame (a tray in which every CardContent is a raised panel). |
| `Size` | `string` | default, or sm for a dense page. |
| `Tone` | `string` | Tone outlines a card that stands out: none, primary, success, destructive. |
| `Hover` | `string` | Hover lets the card move under the pointer and with the focus in it: none, lift, or light (a soft light follows the pointer; for its script it needs ID). |
| `Interactive` | `bool` | Interactive lets the line and the shadow answer the pointer. For a card whose title is a link. |
| `Animate` | `bool` | Animate lets the card come in when it first shows. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.CardHeader`

`CardHeader(p PartProps)`

CardHeader holds the title, the description and the action.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.CardTitle`

`CardTitle(p CardTitleProps)`

CardTitle is a div, as in shadcn. Where a heading level matters to the page, give it role and aria-level in Attrs.

| Field | Type | Description |
| --- | --- | --- |
| `Href` | `string` | The title is a plain link. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.CardDescription`

`CardDescription(p PartProps)`

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.CardAction`

`CardAction(p PartProps)`

CardAction sits at the end of the header, beside the title.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.CardContent`

`CardContent(p PartProps)`

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.CardFooter`

`CardFooter(p PartProps)`

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: none

No keys of its own. It is not focusable.
