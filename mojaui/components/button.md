# Button

A button, or a link that looks like one, in six variants and eight sizes, with a loading state and labels that report back.

```elixir
defmodule MyAppWeb.ButtonDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button>Send quote</.button>
      <.button variant="outline">Save draft</.button>
      <.button variant="ghost">Discard</.button>
      <.button variant="outline" size="icon" label="More options"><.icon name="ellipsis" /></.button>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ buttonDemo() {
	<div id="example" class="flex flex-wrap items-center justify-center gap-3 p-6">
		@ui.Button(ui.ButtonProps{}) {
			Send quote
		}
		@ui.Button(ui.ButtonProps{Variant: "outline"}) {
			Save draft
		}
		@ui.Button(ui.ButtonProps{Variant: "ghost"}) {
			Discard
		}
		@ui.Button(ui.ButtonProps{Variant: "outline", Size: "icon", Label: "More options"}) {
			@ui.Icon(ui.IconProps{Name: "ellipsis"})
		}
	</div>
}
```

## Installation

```bash
mix moja_ui.add button
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.button variant="outline">Save</.button>
```

`variant` and `size` pick the look; `loading` shows a spinner.

Use `state` when a person waits for an answer, such as after Save: the label says what is going on and how it ended. Set it back to `idle` after about two seconds. For work that takes longer or can be left alone, use a toast.

## Accessibility

An icon-only button needs `label`. A button that goes to a page should be a link: pass `navigate`, `patch` or `href`. The theme decides the pointer cursor, not the component.

## Button or toggle

A `button` does something once. A `toggle` stays on or off.

## Examples

### Sizes

xs, sm, the default and lg.

```elixir
defmodule MyAppWeb.ButtonSizes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.button size="xs" variant="outline">Extra small</.button>
      <.button size="sm" variant="outline">Small</.button>
      <.button size="default" variant="outline">Default</.button>
      <.button size="lg" variant="outline">Large</.button>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ buttonSizes() {
	<div id="example" class="flex flex-wrap items-center gap-4 p-6">
		@ui.Button(ui.ButtonProps{Size: "xs", Variant: "outline"}) {
			Extra small
		}
		@ui.Button(ui.ButtonProps{Size: "sm", Variant: "outline"}) {
			Small
		}
		@ui.Button(ui.ButtonProps{Size: "default", Variant: "outline"}) {
			Default
		}
		@ui.Button(ui.ButtonProps{Size: "lg", Variant: "outline"}) {
			Large
		}
	</div>
}
```

### Default

The primary action of a screen. Use one.

```elixir
defmodule MyAppWeb.ButtonDefault do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button variant="default">Create order</.button>
      <.button variant="default" disabled>Disabled</.button>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ buttonDefault() {
	<div id="example" class="flex flex-wrap items-center justify-center gap-3 p-6">
		@ui.Button(ui.ButtonProps{Variant: "default"}) {
			Create order
		}
		@ui.Button(ui.ButtonProps{Variant: "default", Disabled: true}) {
			Disabled
		}
	</div>
}
```

### Outline

A secondary action with a border.

```elixir
defmodule MyAppWeb.ButtonOutline do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button variant="outline">Export</.button>
      <.button variant="outline" disabled>Disabled</.button>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ buttonOutline() {
	<div id="example" class="flex flex-wrap items-center justify-center gap-3 p-6">
		@ui.Button(ui.ButtonProps{Variant: "outline"}) {
			Export
		}
		@ui.Button(ui.ButtonProps{Variant: "outline", Disabled: true}) {
			Disabled
		}
	</div>
}
```

### Secondary

A filled but quiet action.

```elixir
defmodule MyAppWeb.ButtonSecondary do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button variant="secondary">Preview</.button>
      <.button variant="secondary" disabled>Disabled</.button>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ buttonSecondary() {
	<div id="example" class="flex flex-wrap items-center justify-center gap-3 p-6">
		@ui.Button(ui.ButtonProps{Variant: "secondary"}) {
			Preview
		}
		@ui.Button(ui.ButtonProps{Variant: "secondary", Disabled: true}) {
			Disabled
		}
	</div>
}
```

### Ghost

No surface until hovered, for toolbars and rows.

```elixir
defmodule MyAppWeb.ButtonGhost do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button variant="ghost">Skip for now</.button>
      <.button variant="ghost" disabled>Disabled</.button>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ buttonGhost() {
	<div id="example" class="flex flex-wrap items-center justify-center gap-3 p-6">
		@ui.Button(ui.ButtonProps{Variant: "ghost"}) {
			Skip for now
		}
		@ui.Button(ui.ButtonProps{Variant: "ghost", Disabled: true}) {
			Disabled
		}
	</div>
}
```

### Destructive

For actions that remove something.

```elixir
defmodule MyAppWeb.ButtonDestructive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button variant="destructive">Delete account</.button>
      <.button variant="destructive" disabled>Disabled</.button>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ buttonDestructive() {
	<div id="example" class="flex flex-wrap items-center justify-center gap-3 p-6">
		@ui.Button(ui.ButtonProps{Variant: "destructive"}) {
			Delete account
		}
		@ui.Button(ui.ButtonProps{Variant: "destructive", Disabled: true}) {
			Disabled
		}
	</div>
}
```

### Link

A button that looks like a text link.

```elixir
defmodule MyAppWeb.ButtonTextLink do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button variant="link">Read the terms</.button>
      <.button variant="link" disabled>Disabled</.button>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ buttonTextLink() {
	<div id="example" class="flex flex-wrap items-center justify-center gap-3 p-6">
		@ui.Button(ui.ButtonProps{Variant: "link"}) {
			Read the terms
		}
		@ui.Button(ui.ButtonProps{Variant: "link", Disabled: true}) {
			Disabled
		}
	</div>
}
```

### Icon

Square buttons with an icon alone. Each needs a label.

```elixir
defmodule MyAppWeb.ButtonIcon do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col gap-6 p-6">
      <div class="flex flex-wrap items-center gap-4">
        <.button size="icon-xs" variant="outline" label="Add item">
          <.icon name="plus" />
        </.button>
        <.button size="icon-sm" variant="outline" label="Add item">
          <.icon name="plus" />
        </.button>
        <.button size="icon" variant="outline" label="Add item">
          <.icon name="plus" />
        </.button>
        <.button size="icon-lg" variant="outline" label="Add item">
          <.icon name="plus" />
        </.button>
        <.button size="icon" variant="ghost" label="More options">
          <.icon name="ellipsis" />
        </.button>
      </div>
      <div class="flex flex-wrap items-center gap-4">
        <.button>
          <.icon name="plus" />
          New item
        </.button>
        <.button variant="secondary">
          Next
          <.icon name="arrow-right" class="rtl:-scale-x-100" />
        </.button>
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ buttonIcon() {
	<div id="example" class="flex flex-col gap-6 p-6">
		<div class="flex flex-wrap items-center gap-4">
			@ui.Button(ui.ButtonProps{Size: "icon-xs", Variant: "outline", Label: "Add item"}) {
				@ui.Icon(ui.IconProps{Name: "plus"})
			}
			@ui.Button(ui.ButtonProps{Size: "icon-sm", Variant: "outline", Label: "Add item"}) {
				@ui.Icon(ui.IconProps{Name: "plus"})
			}
			@ui.Button(ui.ButtonProps{Size: "icon", Variant: "outline", Label: "Add item"}) {
				@ui.Icon(ui.IconProps{Name: "plus"})
			}
			@ui.Button(ui.ButtonProps{Size: "icon-lg", Variant: "outline", Label: "Add item"}) {
				@ui.Icon(ui.IconProps{Name: "plus"})
			}
			@ui.Button(ui.ButtonProps{Size: "icon", Variant: "ghost", Label: "More options"}) {
				@ui.Icon(ui.IconProps{Name: "ellipsis"})
			}
		</div>
		<div class="flex flex-wrap items-center gap-4">
			@ui.Button(ui.ButtonProps{}) {
				@ui.Icon(ui.IconProps{Name: "plus"})
				New item
			}
			@ui.Button(ui.ButtonProps{Variant: "secondary"}) {
				Next
				@ui.Icon(ui.IconProps{Name: "arrow-right", Class: "rtl:-scale-x-100"})
			}
		</div>
	</div>
}
```

### With an icon

An icon before or after the text.

```elixir
defmodule MyAppWeb.ButtonWithIcon do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button><.icon name="plus" />New contact</.button>
      <.button variant="outline"><.icon name="download" />Download</.button>
      <.button variant="secondary">Next step<.icon
        name="arrow-right"
        class="rtl:-scale-x-100"
      /></.button>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ buttonWithIcon() {
	<div id="example" class="flex flex-wrap items-center justify-center gap-3 p-6">
		@ui.Button(ui.ButtonProps{}) {
			@ui.Icon(ui.IconProps{Name: "plus"})
			New contact
		}
		@ui.Button(ui.ButtonProps{Variant: "outline"}) {
			@ui.Icon(ui.IconProps{Name: "download"})
			Download
		}
		@ui.Button(ui.ButtonProps{Variant: "secondary"}) {
			Next step
			@ui.Icon(ui.IconProps{Name: "arrow-right", Class: "rtl:-scale-x-100"})
		}
	</div>
}
```

### Loading

loading shows a spinner and stops a second press.

```elixir
defmodule MyAppWeb.ButtonLoading do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.button loading>Saving</.button>
      <.button loading variant="outline">Saving</.button>
      <.button loading variant="secondary" size="sm">Saving</.button>
      <.button loading variant="destructive">Deleting</.button>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ buttonLoading() {
	<div id="example" class="flex flex-wrap items-center gap-4 p-6">
		@ui.Button(ui.ButtonProps{Loading: true}) {
			Saving
		}
		@ui.Button(ui.ButtonProps{Loading: true, Variant: "outline"}) {
			Saving
		}
		@ui.Button(ui.ButtonProps{Loading: true, Variant: "secondary", Size: "sm"}) {
			Saving
		}
		@ui.Button(ui.ButtonProps{Loading: true, Variant: "destructive"}) {
			Deleting
		}
	</div>
}
```

### A button that reports back

state changes the label in place, and the button keeps its width.

```elixir
defmodule MyAppWeb.ButtonStates do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket), do: {:ok, assign(socket, save: "idle", send: "idle")}

  # The "work" is a timer: what the button says follows the server.
  @impl true
  def update(%{step: {button, state}} = assigns, socket) do
    if state != "idle", do: next(assigns.id, button, "idle", 1800)
    {:ok, assign(socket, button, state)}
  end

  def update(assigns, socket), do: {:ok, assign(socket, assigns)}

  @impl true
  def handle_event("save", _params, socket) do
    next(socket.assigns.id, :save, "success", 1400)
    {:noreply, assign(socket, save: "loading")}
  end

  def handle_event("send", _params, socket) do
    next(socket.assigns.id, :send, "error", 1400)
    {:noreply, assign(socket, send: "loading")}
  end

  defp next(id, button, state, after_ms),
    do: send_update_after(__MODULE__, [id: id, step: {button, state}], after_ms)

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.button
        id="button-state-save"
        state={@save}
        loading_label="Saving"
        phx-click="save"
        phx-target={@myself}
      >
        Save changes
      </.button>
      <.button
        id="button-state-send"
        variant="outline"
        state={@send}
        loading_label="Sending"
        error_label="Not sent"
        phx-click="send"
        phx-target={@myself}
      >
        <.icon name="send" />Send receipt
      </.button>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"time"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openButtonStates() Example { return &buttonStates{save: "idle", send: "idle"} }

type buttonStates struct {
	save, send string
}

func (b *buttonStates) handle(e *Event) {
	switch e.Name {
	case "save":
		b.save = "loading"
		e.after(1400*time.Millisecond, "step", map[string]any{"button": "save", "state": "success"})
	case "send":
		b.send = "loading"
		e.after(1400*time.Millisecond, "step", map[string]any{"button": "send", "state": "error"})
	case "step":
		button, state := e.get("button"), e.get("state")
		switch button {
		case "save":
			b.save = state
		case "send":
			b.send = state
		}
		if state != "idle" {
			e.after(1800*time.Millisecond, "step", map[string]any{"button": button, "state": "idle"})
		}
	}
}

templ (b *buttonStates) view() {
	<div id="example" class="flex flex-wrap items-center gap-4 p-6">
		@ui.Button(ui.ButtonProps{
			ID:           "button-state-save",
			State:        b.save,
			LoadingLabel: "Saving",
			Attrs:        moja.OnClick(moja.Post("save")),
		}) {
			Save changes
		}
		@ui.Button(ui.ButtonProps{
			ID:           "button-state-send",
			Variant:      "outline",
			State:        b.send,
			LoadingLabel: "Sending",
			ErrorLabel:   "Not sent",
			Attrs:        moja.OnClick(moja.Post("send")),
		}) {
			@ui.Icon(ui.IconProps{Name: "send"})
			Send receipt
		}
	</div>
}
```

### Button group

Related actions joined into one control.

```elixir
defmodule MyAppWeb.ButtonButtonGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.ButtonGroup
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button_group label="Message actions">
        <.button variant="outline">Reply</.button>
        <.button variant="outline">Forward</.button>
        <.button variant="outline" size="icon" label="More options"><.icon name="ellipsis" /></.button>
      </.button_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ buttonButtonGroup() {
	<div id="example" class="flex flex-wrap items-center justify-center gap-3 p-6">
		@ui.ButtonGroup(ui.ButtonGroupProps{Label: "Message actions"}) {
			@ui.Button(ui.ButtonProps{Variant: "outline"}) {
				Reply
			}
			@ui.Button(ui.ButtonProps{Variant: "outline"}) {
				Forward
			}
			@ui.Button(ui.ButtonProps{Variant: "outline", Size: "icon", Label: "More options"}) {
				@ui.Icon(ui.IconProps{Name: "ellipsis"})
			}
		}
	</div>
}
```

### As a link

With navigate, patch or href the button is a real link.

```elixir
defmodule MyAppWeb.ButtonLink do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.button navigate="/components/button">Navigate</.button>
      <.button href="/docs/installation" variant="outline">
        Plain link
      </.button>
      <.button href="/docs/installation" variant="link">
        Text link
      </.button>
      <.button href="/docs/installation" variant="secondary" disabled>
        Disabled link
      </.button>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ buttonLink() {
	<div id="example" class="flex flex-wrap items-center gap-4 p-6">
		@ui.Button(ui.ButtonProps{Href: "/components/button"}) {
			Navigate
		}
		@ui.Button(ui.ButtonProps{Href: "/docs/installation", Variant: "outline"}) {
			Plain link
		}
		@ui.Button(ui.ButtonProps{Href: "/docs/installation", Variant: "link"}) {
			Text link
		}
		@ui.Button(ui.ButtonProps{Href: "/docs/installation", Variant: "secondary", Disabled: true}) {
			Disabled link
		}
	</div>
}
```

### Variants

All six variants side by side.

```elixir
defmodule MyAppWeb.ButtonVariants do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.button variant="default">Default</.button>
      <.button variant="secondary">Secondary</.button>
      <.button variant="destructive">Destructive</.button>
      <.button variant="outline">Outline</.button>
      <.button variant="ghost">Ghost</.button>
      <.button variant="link">Link</.button>
      <.button disabled>Disabled</.button>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ buttonVariants() {
	<div id="example" class="flex flex-wrap items-center gap-4 p-6">
		@ui.Button(ui.ButtonProps{Variant: "default"}) {
			Default
		}
		@ui.Button(ui.ButtonProps{Variant: "secondary"}) {
			Secondary
		}
		@ui.Button(ui.ButtonProps{Variant: "destructive"}) {
			Destructive
		}
		@ui.Button(ui.ButtonProps{Variant: "outline"}) {
			Outline
		}
		@ui.Button(ui.ButtonProps{Variant: "ghost"}) {
			Ghost
		}
		@ui.Button(ui.ButtonProps{Variant: "link"}) {
			Link
		}
		@ui.Button(ui.ButtonProps{Disabled: true}) {
			Disabled
		}
	</div>
}
```

### Movement under the pointer

An arrow that leads on, and one that leads back. Rest the pointer on them, or use Tab.

```elixir
defmodule MyAppWeb.ButtonHover do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button variant="outline" hover="nudge-back">
        <.icon name="arrow-left" class="rtl:-scale-x-100" />Back
      </.button>
      <.button hover="nudge">
        Next step<.icon name="arrow-right" class="rtl:-scale-x-100" />
      </.button>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ buttonHover() {
	<div id="example" class="flex flex-wrap items-center justify-center gap-3 p-6">
		@ui.Button(ui.ButtonProps{Variant: "outline", Hover: "nudge-back"}) {
			@ui.Icon(ui.IconProps{Name: "arrow-left", Class: "rtl:-scale-x-100"})
			Back
		}
		@ui.Button(ui.ButtonProps{Hover: "nudge"}) {
			Next step
			@ui.Icon(ui.IconProps{Name: "arrow-right", Class: "rtl:-scale-x-100"})
		}
	</div>
}
```

### Right to left

Icons stay on the leading side and arrows flip.

```elixir
defmodule MyAppWeb.ButtonRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="flex flex-wrap items-center gap-3 p-6">
      <.button><.icon name="plus" />New contact</.button>
      <.button variant="outline">Next step<.icon
        name="arrow-right"
        class="rtl:-scale-x-100"
      /></.button>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ buttonRTL() {
	<div id="example" dir="rtl" class="flex flex-wrap items-center gap-3 p-6">
		@ui.Button(ui.ButtonProps{}) {
			@ui.Icon(ui.IconProps{Name: "plus"})
			New contact
		}
		@ui.Button(ui.ButtonProps{Variant: "outline"}) {
			Next step
			@ui.Icon(ui.IconProps{Name: "arrow-right", Class: "rtl:-scale-x-100"})
		}
	</div>
}
```

## About

Markup only, no JavaScript. It renders a `<button>`, or a link when
`navigate`, `patch` or `href` is given, with the same classes. Variants and
sizes are shadcn/ui new-york v4's.

    <.button>Save</.button>
    <.button variant="outline" size="sm" phx-click="refresh">Refresh</.button>
    <.button variant="destructive" loading={@deleting}>Delete</.button>
    <.button navigate="/payments">View payments</.button>
    <.button size="icon" label="Close"><.icon name="x" /></.button>

A disabled link has no `href` and carries `aria-disabled="true"`, because a
link has no `disabled` state of its own. `loading` disables the button, sets
`aria-busy="true"` and puts a spinner and the word "Loading" (for screen
readers) before the content.

For work the server does, `state` lets the button report back. The label changes
in place, from yours to "Loading", then "Done" or "Failed", and the button keeps
the width of its longest label. The server sets the state, and sets it back to
`idle` when the answer has been read:

    <.button state={@save} loading_label="Saving" phx-click="save">Save changes</.button>

A press makes the button a little smaller while it is held. `--motion: 0` in the
theme, or a person's own setting for less motion, turns both movements off.

`hover="nudge"` moves the last icon a little along the line while the pointer or the
keyboard focus is on the button, for an arrow that leads on. `nudge-back` moves the
first one back. Both turn round in right-to-left text:

    <.button hover="nudge">Next<.icon name="arrow-right" class="rtl:-scale-x-100" /></.button>

An icon size (`icon`, `icon-xs`, `icon-sm`, `icon-lg`) has no visible text, so
`label` is required there: it becomes the `aria-label`. Rendering without it
raises an `ArgumentError`.

`button_variants/1` returns the same classes as a string, so another component
(a pagination link, a dialog action) can borrow them.

## API Reference

### `<.button>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `"button" \| "submit" \| "reset"` | `"button"` | The `type` of the `<button>`. Ignored when the button renders a link. |
| `variant` | `"default" \| "destructive" \| "outline" \| "secondary" \| "ghost" \| "link"` | `"default"` |  |
| `size` | `"default" \| "xs" \| "sm" \| "lg" \| "icon" \| "icon-xs" \| "icon-sm" \| "icon-lg"` | `"default"` | `icon`, `icon-xs`, `icon-sm` and `icon-lg` are squares and need `label`. |
| `hover` | `"none" \| "nudge" \| "nudge-back"` | `"none"` | Under the pointer the last icon moves a little on, or the first one a little back. |
| `navigate` | `string` | `nil` | Renders a link that navigates (a new LiveView). |
| `patch` | `string` | `nil` | Renders a link that patches the current LiveView. |
| `href` | `string` | `nil` | Renders a plain link. |
| `loading` | `boolean` | `false` | Disables the button, sets `aria-busy` and shows a spinner and a hidden "Loading" before the content. |
| `state` | `nil \| "idle" \| "loading" \| "success" \| "error"` | `nil` | For a button that reports back: the label changes in place, and the width stays that of the longest one. `loading` also disables the button. The server owns it. |
| `loading_label` | `string` | `nil` | Shown in the state `loading`. Defaults to "Loading". |
| `success_label` | `string` | `nil` | Shown in the state `success`. Defaults to "Done". |
| `error_label` | `string` | `nil` | Shown in the state `error`. Defaults to "Failed". |
| `disabled` | `boolean` | `false` | A link has no `href` and `aria-disabled="true"` while disabled. |
| `label` | `string` | `nil` | The accessible name (`aria-label`). Required for the icon sizes. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the `button` or the link: `phx-click`, `form`, `name`, `value`, `aria-*`. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## API Reference (Go)

### `ui.Button`

`Button(p ButtonProps)`

Button is a button, or with Href or Patch a link that looks like one.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Type` | `string` | Type is the button's type: button (the default), submit or reset. |
| `Variant` | `string` | default, destructive, outline, secondary, ghost or link. |
| `Size` | `string` | default, xs, sm, lg, or a square: icon, icon-xs, icon-sm, icon-lg. |
| `Hover` | `string` | Hover moves the last icon on (nudge) or the first one back (nudge-back). |
| `Href` | `string` | Href makes it a link that looks like a button. |
| `Patch` | `string` | Patch is a link that changes the query of the page that is open. |
| `Loading` | `bool` | Loading disables the button and shows a spinner before the content. |
| `State` | `string` | State is for a button that reports back: idle, loading, success or error. The label changes in place and the width stays that of the longest one. |
| `LoadingLabel` | `string` | Shown in the state `loading`. Defaults to "Loading". |
| `SuccessLabel` | `string` | Shown in the state `success`. Defaults to "Done". |
| `ErrorLabel` | `string` | Shown in the state `error`. Defaults to "Failed". |
| `Disabled` | `bool` | A link has no `href` and `aria-disabled="true"` while disabled. |
| `Label` | `string` | Label is the accessible name. An icon size needs one. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | Attrs are spread on the button or the link: hx-post, form, name, aria-*. |

### `ui.ButtonClasses`

`ButtonClasses(variant, size string) (string, error)`

ButtonClasses gives a button's classes to something else that looks like one.

## Keyboard

Pattern: Button

| Key | Action |
| --- | --- |
| `Enter` | Activates the button, or follows the link |
| `Space` | Activates the button (a link is not activated by it) |
