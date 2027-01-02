# App Welcome

Ukurasa wa kwanza wa akaunti mpya: hatua chache, mtu amefika wapi, na mahali pa kupata msaada.

```elixir
defmodule MyAppWeb.AppWelcomeBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AppWelcome
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Item

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, done: ~w(shop))}

  @impl true
  # An example only: a host opens the step's page, and knows when it is done.
  def handle_event("step", %{"id" => id}, socket),
    do: {:noreply, update(socket, :done, &[id | &1])}

  def handle_event("skip", _params, socket), do: {:noreply, socket}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.app_welcome
        id={"#{@id}-block"}
        title="Welcome, Asha"
        description="Four short steps, and the shop is open."
        steps={steps(@done)}
        on_step="step"
        on_skip="skip"
        target={@myself}
      >
        <:ready>
          <.button size="sm">Open the shop</.button>
        </:ready>
        <:help>
          <div class="grid gap-2 sm:grid-cols-2">
            <.item variant="outline" size="sm" href="#guide">
              <.item_media variant="icon"><.icon name="scroll-text" /></.item_media>
              <.item_content>
                <.item_title>Read the guide</.item_title>
                <.item_description>
                  Every step, with pictures.
                </.item_description>
              </.item_content>
            </.item>
            <.item variant="outline" size="sm" href="#ask">
              <.item_media variant="icon"><.icon name="life-buoy" /></.item_media>
              <.item_content>
                <.item_title>Ask us</.item_title>
                <.item_description>A person answers.</.item_description>
              </.item_content>
            </.item>
          </div>
        </:help>
      </.app_welcome>
    </div>
    """
  end

  defp steps(done) do
    [
      %{
        id: "shop",
        title: "Name your shop",
        description: "It stands on every receipt.",
        action: "Give a name",
        icon: "building-2",
        note: "1 minute",
        done: "shop" in done
      },
      %{
        id: "product",
        title: "Add what you sell",
        description: "A name and a price are enough to begin.",
        action: "Add a product",
        icon: "package",
        note: "2 minutes",
        done: "product" in done
      },
      %{
        id: "people",
        title: "Invite the people you work with",
        description: "Each one gets a sign-in of their own.",
        action: "Invite",
        icon: "users",
        note: "1 minute",
        done: "people" in done
      },
      %{
        id: "order",
        title: "Make a first order",
        description: "Try it with a small one. You can delete it after.",
        action: "New order",
        icon: "shopping-cart",
        note: "1 minute",
        done: "order" in done
      }
    ]
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"slices"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openAppWelcomeBasic() Example { return &appWelcomeState{done: []string{"shop"}} }

type appWelcomeState struct {
	done []string
}

func (a *appWelcomeState) handle(e *Event) {
	if e.Name == "step" {
		id := e.get("id")
		if id != "" && !slices.Contains(a.done, id) {
			a.done = append(a.done, id)
		}
	}
}

templ (a *appWelcomeState) view() {
	<div id="example" class="w-full">
		@ui.AppWelcome(ui.AppWelcomeProps{
			ID:          "example-block",
			Title:       "Welcome, Asha",
			Description: "Four short steps, and the shop is open.",
			Steps:       appWelcomeSteps(ctx, a.done),
			OnStep:      moja.Post("step"),
			OnSkip:      moja.Post("skip"),
			Ready:       appWelcomeReadyButton(),
			Help:        appWelcomeHelpLinks(),
		})
	</div>
}

func appWelcomeSteps(ctx context.Context, done []string) []ui.AppWelcomeStep {
	return []ui.AppWelcomeStep{
		{
			ID:          "shop",
			Title:       "Name your shop",
			Description: "It stands on every receipt.",
			Action:      "Give a name",
			Icon:        "building-2",
			Note:        "1 minute",
			Done:        slices.Contains(done, "shop"),
		},
		{
			ID:          "product",
			Title:       "Add what you sell",
			Description: "A name and a price are enough to begin.",
			Action:      "Add a product",
			Icon:        "package",
			Note:        "2 minutes",
			Done:        slices.Contains(done, "product"),
		},
		{
			ID:          "people",
			Title:       "Invite the people you work with",
			Description: "Each one gets a sign-in of their own.",
			Action:      "Invite",
			Icon:        "users",
			Note:        "1 minute",
			Done:        slices.Contains(done, "people"),
		},
		{
			ID:          "order",
			Title:       "Make a first order",
			Description: "Try it with a small one. You can delete it after.",
			Action:      "New order",
			Icon:        "shopping-cart",
			Note:        "1 minute",
			Done:        slices.Contains(done, "order"),
		},
	}
}

templ appWelcomeReadyButton() {
	@ui.Button(ui.ButtonProps{Size: "sm"}) {
		Open the shop
	}
}

templ appWelcomeHelpLinks() {
	<div class="grid gap-2 sm:grid-cols-2">
		@ui.Item(ui.ItemProps{Variant: "outline", Size: "sm", Href: "#guide"}) {
			@ui.ItemMedia(ui.ItemMediaProps{Variant: "icon"}) {
				@ui.Icon(ui.IconProps{Name: "scroll-text"})
			}
			@ui.ItemContent(ui.PartProps{}) {
				@ui.ItemTitle(ui.PartProps{}) {
					Read the guide
				}
				@ui.ItemDescription(ui.PartProps{}) {
					Every step, with pictures.
				}
			}
		}
		@ui.Item(ui.ItemProps{Variant: "outline", Size: "sm", Href: "#ask"}) {
			@ui.ItemMedia(ui.ItemMediaProps{Variant: "icon"}) {
				@ui.Icon(ui.IconProps{Name: "life-buoy"})
			}
			@ui.ItemContent(ui.PartProps{}) {
				@ui.ItemTitle(ui.PartProps{}) {
					Ask us
				}
				@ui.ItemDescription(ui.PartProps{}) {
					A person answers.
				}
			}
		}
	</div>
}
```

## Usakinishaji

```bash
mix moja_ui.add app_welcome
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Mifano

### Hatua zote zimekamilika

```elixir
defmodule MyAppWeb.AppWelcomeReady do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AppWelcome
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Item

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, done: ~w(shop product people order))}

  @impl true
  # An example only: a host opens the step's page, and knows when it is done.
  def handle_event("step", %{"id" => id}, socket),
    do: {:noreply, update(socket, :done, &[id | &1])}

  def handle_event("skip", _params, socket), do: {:noreply, socket}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.app_welcome
        id={"#{@id}-block"}
        title="Welcome, Asha"
        description="Four short steps, and the shop is open."
        steps={steps(@done)}
        on_step="step"
        on_skip="skip"
        target={@myself}
      >
        <:ready>
          <.button size="sm">Open the shop</.button>
        </:ready>
        <:help>
          <div class="grid gap-2 sm:grid-cols-2">
            <.item variant="outline" size="sm" href="#guide">
              <.item_media variant="icon"><.icon name="scroll-text" /></.item_media>
              <.item_content>
                <.item_title>Read the guide</.item_title>
                <.item_description>
                  Every step, with pictures.
                </.item_description>
              </.item_content>
            </.item>
            <.item variant="outline" size="sm" href="#ask">
              <.item_media variant="icon"><.icon name="life-buoy" /></.item_media>
              <.item_content>
                <.item_title>Ask us</.item_title>
                <.item_description>A person answers.</.item_description>
              </.item_content>
            </.item>
          </div>
        </:help>
      </.app_welcome>
    </div>
    """
  end

  defp steps(done) do
    [
      %{
        id: "shop",
        title: "Name your shop",
        description: "It stands on every receipt.",
        action: "Give a name",
        icon: "building-2",
        note: "1 minute",
        done: "shop" in done
      },
      %{
        id: "product",
        title: "Add what you sell",
        description: "A name and a price are enough to begin.",
        action: "Add a product",
        icon: "package",
        note: "2 minutes",
        done: "product" in done
      },
      %{
        id: "people",
        title: "Invite the people you work with",
        description: "Each one gets a sign-in of their own.",
        action: "Invite",
        icon: "users",
        note: "1 minute",
        done: "people" in done
      },
      %{
        id: "order",
        title: "Make a first order",
        description: "Try it with a small one. You can delete it after.",
        action: "New order",
        icon: "shopping-cart",
        note: "1 minute",
        done: "order" in done
      }
    ]
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"slices"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openAppWelcomeReady() Example {
	return &appWelcomeState{done: []string{"shop", "product", "people", "order"}}
}

type appWelcomeState struct {
	done []string
}

func (a *appWelcomeState) handle(e *Event) {
	if e.Name == "step" {
		id := e.get("id")
		if id != "" && !slices.Contains(a.done, id) {
			a.done = append(a.done, id)
		}
	}
}

templ (a *appWelcomeState) view() {
	<div id="example" class="w-full">
		@ui.AppWelcome(ui.AppWelcomeProps{
			ID:          "example-block",
			Title:       "Welcome, Asha",
			Description: "Four short steps, and the shop is open.",
			Steps:       appWelcomeSteps(ctx, a.done),
			OnStep:      moja.Post("step"),
			OnSkip:      moja.Post("skip"),
			Ready:       appWelcomeReadyButton(),
			Help:        appWelcomeHelpLinks(),
		})
	</div>
}

func appWelcomeSteps(ctx context.Context, done []string) []ui.AppWelcomeStep {
	return []ui.AppWelcomeStep{
		{
			ID:          "shop",
			Title:       "Name your shop",
			Description: "It stands on every receipt.",
			Action:      "Give a name",
			Icon:        "building-2",
			Note:        "1 minute",
			Done:        slices.Contains(done, "shop"),
		},
		{
			ID:          "product",
			Title:       "Add what you sell",
			Description: "A name and a price are enough to begin.",
			Action:      "Add a product",
			Icon:        "package",
			Note:        "2 minutes",
			Done:        slices.Contains(done, "product"),
		},
		{
			ID:          "people",
			Title:       "Invite the people you work with",
			Description: "Each one gets a sign-in of their own.",
			Action:      "Invite",
			Icon:        "users",
			Note:        "1 minute",
			Done:        slices.Contains(done, "people"),
		},
		{
			ID:          "order",
			Title:       "Make a first order",
			Description: "Try it with a small one. You can delete it after.",
			Action:      "New order",
			Icon:        "shopping-cart",
			Note:        "1 minute",
			Done:        slices.Contains(done, "order"),
		},
	}
}

templ appWelcomeReadyButton() {
	@ui.Button(ui.ButtonProps{Size: "sm"}) {
		Open the shop
	}
}

templ appWelcomeHelpLinks() {
	<div class="grid gap-2 sm:grid-cols-2">
		@ui.Item(ui.ItemProps{Variant: "outline", Size: "sm", Href: "#guide"}) {
			@ui.ItemMedia(ui.ItemMediaProps{Variant: "icon"}) {
				@ui.Icon(ui.IconProps{Name: "scroll-text"})
			}
			@ui.ItemContent(ui.PartProps{}) {
				@ui.ItemTitle(ui.PartProps{}) {
					Read the guide
				}
				@ui.ItemDescription(ui.PartProps{}) {
					Every step, with pictures.
				}
			}
		}
		@ui.Item(ui.ItemProps{Variant: "outline", Size: "sm", Href: "#ask"}) {
			@ui.ItemMedia(ui.ItemMediaProps{Variant: "icon"}) {
				@ui.Icon(ui.IconProps{Name: "life-buoy"})
			}
			@ui.ItemContent(ui.PartProps{}) {
				@ui.ItemTitle(ui.PartProps{}) {
					Ask us
				}
				@ui.ItemDescription(ui.PartProps{}) {
					A person answers.
				}
			}
		}
	</div>
}
```

### Wakati hatua zinapakia

```elixir
defmodule MyAppWeb.AppWelcomeLoading do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AppWelcome

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.app_welcome
        id={"#{@id}-block"}
        title="Welcome, Asha"
        description="Four short steps, and the shop is open."
        steps={[]}
        loading
      >
      </.app_welcome>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ appWelcomeLoading() {
	<div id="example" class="w-full">
		@ui.AppWelcome(ui.AppWelcomeProps{
			ID:          "example-block",
			Title:       "Welcome, Asha",
			Description: "Four short steps, and the shop is open.",
			Loading:     true,
		})
	</div>
}
```

## Kuhusu

Sehemu tayari. Mfumo wako unasema ni hatua zipi zimekamilika. Ya kwanza isiyokamilika ndiyo ya kufanya sasa: inaonekana zaidi, na sababu yake na kitufe chake.

Hatua ni `%{id: …, title: …, action: "Ongeza bidhaa"}` yenye `navigate`, `patch` au `href`, na kwa hiari `description`, `icon`, `done` na `note`, kama "dakika 2". Bila kiungo, `on_step` hutuma `id` yake.

Hatua zote zikikamilika sehemu inasema hivyo na kuonyesha `:ready`.

## Marejeo ya API

### `<.app_welcome>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya sehemu zake vinatokana nayo. |
| `title` (Inahitajika) | `string` | `—` | kichwa cha ukurasa. |
| `description` | `string` | `nil` | mstari chini ya kichwa. |
| `steps` (Inahitajika) | `list` | `—` | hatua, kwa mpangilio. |
| `on_step` | `any` | `nil` | hutuma `id` ya hatua isiyo na kiungo. |
| `on_skip` | `any` | `nil` | inaonyesha "Nitafanya baadaye" na kutuma tukio hili. |
| `target` | `any` | `nil` | `phx-target` ya matukio. |
| `ready_title` | `string` | `nil` | chaguo-msingi ni "Kila kitu kiko tayari". |
| `loading` | `boolean` | `false` | vishika-nafasi mahali pa hatua. |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele cha juu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `logo` |  | alama juu ya kichwa. |
| `help` |  | chini ya hatua: mahali pa kupata msaada. |
| `ready` |  | cha kufanya baada ya hatua zote kukamilika. |

## Marejeo ya API (Go)

### `ui.AppWelcome`

`AppWelcome(p AppWelcomeProps)`

AppWelcome renders an onboarding checklist with progress, next-step highlight, and ready banner.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | vitambulisho vya sehemu zake vinatokana nayo. |
| `Title` | `string` | kichwa cha ukurasa. |
| `Description` | `string` | mstari chini ya kichwa. |
| `Steps` | `[]AppWelcomeStep` | hatua, kwa mpangilio. |
| `OnStep` | `moja.JS` | hutuma `id` ya hatua isiyo na kiungo. |
| `OnSkip` | `moja.JS` | inaonyesha "Nitafanya baadaye" na kutuma tukio hili. |
| `ReadyTitle` | `string` | chaguo-msingi ni "Kila kitu kiko tayari". |
| `Loading` | `bool` | vishika-nafasi mahali pa hatua. |
| `Logo` | `templ.Component` | alama juu ya kichwa. |
| `Help` | `templ.Component` | chini ya hatua: mahali pa kupata msaada. |
| `Ready` | `templ.Component` | cha kufanya baada ya hatua zote kukamilika. |
| `Class` | `string` | madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.AppWelcomeStep`

AppWelcomeStep is one onboarding step in AppWelcome.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Title` | `string` |  |
| `Description` | `string` |  |
| `Action` | `string` |  |
| `Icon` | `string` |  |
| `Note` | `string` |  |
| `Done` | `bool` |  |
| `Href` | `string` | Kinakoelekeza. |
| `Patch` | `string` |  |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake. `Tab` inapita vitufe vya hatua na viungo.
