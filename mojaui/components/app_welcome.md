# App Welcome

The first page of a new account: a few steps, how far the person is, and where to find help.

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

## Installation

```bash
mix moja_ui.add app_welcome
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Examples

### Every step done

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

### While the steps load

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

## About

A block. The host says which steps are done. The first one that is not
is the step to take now: it stands out, with what it is for and its button.

    <.app_welcome id="welcome" title="Welcome, Asha" steps={@steps} on_skip="skip">
      <:help>…links…</:help>
      <:ready><.button navigate="/">Open the app</.button></:ready>
    </.app_welcome>

A step is `%{id: …, title: …, action: "Add a product"}` with `navigate`, `patch`
or `href`, and optionally `description`, `icon`, `done` and `note`, such as
"2 minutes". Without a link, `on_step` sends its `id`.

When every step is done the block says so and shows `:ready`.

## API Reference

### `<.app_welcome>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | Part ids are derived from it. |
| `title` (Required) | `string` | `—` | The page's heading. |
| `description` | `string` | `nil` | A line under the title. |
| `steps` (Required) | `list` | `—` | The steps, in order. |
| `on_step` | `any` | `nil` | Sends the `id` of a step that has no link. |
| `on_skip` | `any` | `nil` | Shows "Do this later" and sends this event. |
| `target` | `any` | `nil` | `phx-target` for the events. |
| `ready_title` | `string` | `nil` | Defaults to "Everything is ready". |
| `loading` | `boolean` | `false` | Placeholders in place of the steps. |
| `class` | `any` | `nil` | Merged into the classes of the whole block. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `logo` |  | A mark above the title. |
| `help` |  | Under the steps: where to find help. |
| `ready` |  | What to do next, once every step is done. |

## API Reference (Go)

### `ui.AppWelcome`

`AppWelcome(p AppWelcomeProps)`

AppWelcome renders an onboarding checklist with progress, next-step highlight, and ready banner.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | ID is required; part ids derive from it. |
| `Title` | `string` | Title is required. |
| `Description` | `string` | A line under the title. |
| `Steps` | `[]AppWelcomeStep` | The steps, in order. |
| `OnStep` | `moja.JS` | Sends the `id` of a step that has no link. |
| `OnSkip` | `moja.JS` | Shows "Do this later" and sends this event. |
| `ReadyTitle` | `string` | Defaults to "Everything is ready". |
| `Loading` | `bool` | Placeholders in place of the steps. |
| `Logo` | `templ.Component` | A mark above the title. |
| `Help` | `templ.Component` | Under the steps: where to find help. |
| `Ready` | `templ.Component` | What to do next, once every step is done. |
| `Class` | `string` | Merged into the classes of the whole block. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.AppWelcomeStep`

AppWelcomeStep is one onboarding step in AppWelcome.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Title` | `string` |  |
| `Description` | `string` |  |
| `Action` | `string` |  |
| `Icon` | `string` |  |
| `Note` | `string` |  |
| `Done` | `bool` |  |
| `Href` | `string` | Where it leads. |
| `Patch` | `string` |  |

## Keyboard

Pattern: none

No keys of its own. `Tab` moves through the steps' buttons and the links.
