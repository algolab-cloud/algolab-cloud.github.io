# Button

Kitufe, au kiungo kinachofanana na kitufe, chenye aina sita, ukubwa nane, hali ya kupakia na maneno yanayotoa taarifa.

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

## Usakinishaji

```bash
mix moja_ui.add button
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.button variant="outline">Hifadhi</.button>
```

`variant` na `size` huchagua mwonekano; `loading` inaonyesha kizunguko.

Tumia `state` mtu anaposubiri jibu, kwa mfano baada ya Hifadhi: maneno husema kinachoendelea na jinsi kilivyoisha. Irudishe `idle` baada ya sekunde mbili hivi. Kwa kazi ndefu zaidi, au isiyohitaji kusubiriwa, tumia toast.

## Ufikikaji

Kitufe chenye ikoni tu kinahitaji `label`. Kitufe kinachoenda ukurasa kiwe kiungo: pitisha `navigate`, `patch` au `href`. Mandhari ndiyo huamua umbo la mshale, si kijenzi.

## Kitufe au toggle

`button` hufanya jambo mara moja. `toggle` hubaki imewashwa au imezimwa.

## Mifano

### Ukubwa

xs, sm, ya kawaida na lg.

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

### Kawaida

Kitendo kikuu cha skrini. Tumia kimoja.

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

### Ya mstari

Kitendo cha pili chenye mpaka.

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

### Ya pili

Kitendo kilichojazwa lakini cha utulivu.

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

### Ya kimya

Hakina mandhari hadi mshale upite, kwa zana na mistari.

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

### Ya hatari

Kwa vitendo vinavyoondoa kitu.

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

### Kiungo

Kitufe kinachoonekana kama kiungo cha maandishi.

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

### Aikoni

Vitufe vya mraba vyenye ikoni tu. Kila kimoja kinahitaji label.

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

### Na aikoni

Ikoni kabla au baada ya maandishi.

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

### Inapakia

loading inaonyesha kizunguko na kuzuia bonyezo la pili.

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

### Kitufe kinachotoa taarifa

state hubadilisha maneno papo hapo, na upana wa kitufe haubadiliki.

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

### Kundi la vitufe

Vitendo vinavyohusiana vilivyounganishwa kuwa kidhibiti kimoja.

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

### Kama kiungo

Kwa navigate, patch au href kitufe ni kiungo halisi.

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

### Aina

Mitindo yote sita kando kwa kando.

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

### Mwendo chini ya kielekezi

Mshale wa kwenda mbele, na wa kurudi nyuma. Weka kielekezi juu yake, au tumia Tab.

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

### Kulia kwenda kushoto

Ikoni zinabaki upande wa mwanzo na mishale inageuka.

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

## Kuhusu

Maandishi ya HTML tu, hakuna JavaScript. Linatoa `<button>`, au kiungo ukiweka `navigate`, `patch` au `href`, na madarasa yale yale. Aina na ukubwa ni vya shadcn/ui new-york v4.

```heex
<.button>Hifadhi</.button>
<.button variant="outline" size="sm" phx-click="refresh">Onyesha upya</.button>
<.button variant="destructive" loading={@deleting}>Futa</.button>
<.button navigate="/payments">Angalia malipo</.button>
<.button size="icon" label="Funga"><.icon name="x" /></.button>
```

Kiungo kilichozimwa hakina `href` na kina `aria-disabled="true"`, kwa sababu kiungo hakina hali ya `disabled`. Ukiweka `loading`, kitufe kinazimwa, kinapata `aria-busy="true"`, na mbele ya maudhui kunaonekana kiashiria cha kuzunguka na neno "Inapakia" (kwa wasomaji wa skrini tu).

Kwa kazi inayofanywa na seva, `state` hukifanya kitufe kitoe taarifa. Maneno hubadilika papo hapo, kutoka yako hadi "Inapakia", kisha "Imekamilika" au "Imeshindwa", na upana wa kitufe hubaki ule wa neno refu zaidi. Seva ndiyo huweka hali, na huirudisha `idle` jibu likishasomwa:

```heex
<.button state={@save} loading_label="Inahifadhi" phx-click="save">Hifadhi mabadiliko</.button>
```

Kitufe hupungua kidogo kinapobonyezwa. `--motion: 0` kwenye mandhari, au mpangilio wa mtu wa kupunguza mwendo, huzima miendo yote miwili.

Ukubwa wa aikoni (`icon`, `icon-xs`, `icon-sm`, `icon-lg`) hauna maandishi yanayoonekana, kwa hiyo `label` inahitajika: inakuwa `aria-label`. Ukiisahau, kuonyesha kitufe kunatoa `ArgumentError`.

`button_variants/1` inarudisha madarasa yale yale kama maandishi, ili kijenzi kingine (kiungo cha kurasa, kitendo cha dirisha) kiyatumie.

`hover="nudge"` husogeza ikoni ya mwisho kidogo mbele kielekezi au kitovu cha kibodi kikiwa kwenye kitufe, kwa mshale wa kwenda mbele. `nudge-back` husogeza ya kwanza kurudi nyuma. Zote hugeuka kwenye maandishi ya kulia kwenda kushoto.

## Marejeo ya API

### `<.button>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `type` | `"button" \| "submit" \| "reset"` | `"button"` | aina ya `<button>`: `button` (kawaida), `submit` au `reset`. Haitumiki kitufe kikiwa kiungo. |
| `variant` | `"default" \| "destructive" \| "outline" \| "secondary" \| "ghost" \| "link"` | `"default"` | mwonekano: `default`, `destructive`, `outline`, `secondary`, `ghost` au `link`. |
| `size` | `"default" \| "xs" \| "sm" \| "lg" \| "icon" \| "icon-xs" \| "icon-sm" \| "icon-lg"` | `"default"` | ukubwa: `default`, `xs`, `sm`, `lg`, `icon`, `icon-xs`, `icon-sm` au `icon-lg`. Ukubwa wa `icon` ni miraba na unahitaji `label`. |
| `hover` | `"none" \| "nudge" \| "nudge-back"` | `"none"` | `none`, `nudge` (ikoni ya mwisho inasogea mbele) au `nudge-back` (ya kwanza inarudi nyuma). |
| `navigate` | `string` | `nil` | unatoa kiungo kinachohamia LiveView mpya. |
| `patch` | `string` | `nil` | unatoa kiungo kinachosasisha LiveView ya sasa. |
| `href` | `string` | `nil` | unatoa kiungo cha kawaida. |
| `loading` | `boolean` | `false` | inazima kitufe, inaweka `aria-busy`, na inaonyesha kiashiria cha kuzunguka na neno la "Inapakia" lililofichwa mbele ya maudhui. |
| `state` | `nil \| "idle" \| "loading" \| "success" \| "error"` | `nil` | hali ya kitufe kinachotoa taarifa: `idle`, `loading`, `success` au `error`. Maneno hubadilika papo hapo, na `loading` pia inazima kitufe. Seva ndiyo inayoimiliki. |
| `loading_label` | `string` | `nil` | maneno ya hali `loading`. Kawaida ni "Inapakia". |
| `success_label` | `string` | `nil` | maneno ya hali `success`. Kawaida ni "Imekamilika". |
| `error_label` | `string` | `nil` | maneno ya hali `error`. Kawaida ni "Imeshindwa". |
| `disabled` | `boolean` | `false` | inazima kitufe. Kiungo kinakosa `href` na kinapata `aria-disabled="true"`. |
| `label` | `string` | `nil` | jina la kitufe kwa teknolojia saidizi (`aria-label`). Inahitajika kwa ukubwa wa aikoni. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `button` au kiungo: `phx-click`, `form`, `name`, `value`, `aria-*`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya kitufe. |

## Marejeo ya API (Go)

### `ui.Button`

`Button(p ButtonProps)`

Button is a button, or with Href or Patch a link that looks like one.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Type` | `string` | Type is the button's type: button (the default), submit or reset. |
| `Variant` | `string` | mwonekano: `default`, `destructive`, `outline`, `secondary`, `ghost` au `link`. |
| `Size` | `string` | ukubwa: `default`, `xs`, `sm`, `lg`, `icon`, `icon-xs`, `icon-sm` au `icon-lg`. Ukubwa wa `icon` ni miraba na unahitaji `label`. |
| `Hover` | `string` | `none`, `nudge` (ikoni ya mwisho inasogea mbele) au `nudge-back` (ya kwanza inarudi nyuma). |
| `Href` | `string` | unatoa kiungo cha kawaida. |
| `Patch` | `string` | Patch is a link that changes the query of the page that is open. |
| `Loading` | `bool` | inazima kitufe, inaweka `aria-busy`, na inaonyesha kiashiria cha kuzunguka na neno la "Inapakia" lililofichwa mbele ya maudhui. |
| `State` | `string` | hali ya kitufe kinachotoa taarifa: `idle`, `loading`, `success` au `error`. Maneno hubadilika papo hapo, na `loading` pia inazima kitufe. Seva ndiyo inayoimiliki. |
| `LoadingLabel` | `string` | maneno ya hali `loading`. Kawaida ni "Inapakia". |
| `SuccessLabel` | `string` | maneno ya hali `success`. Kawaida ni "Imekamilika". |
| `ErrorLabel` | `string` | maneno ya hali `error`. Kawaida ni "Imeshindwa". |
| `Disabled` | `bool` | inazima kitufe. Kiungo kinakosa `href` na kinapata `aria-disabled="true"`. |
| `Label` | `string` | jina la kitufe kwa teknolojia saidizi (`aria-label`). Inahitajika kwa ukubwa wa aikoni. |
| `Class` | `string` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `Attrs` | `templ.Attributes` | Attrs are spread on the button or the link: hx-post, form, name, aria-*. |

### `ui.ButtonClasses`

`ButtonClasses(variant, size string) (string, error)`

ButtonClasses gives a button's classes to something else that looks like one.

## Kibodi

Mtindo: Button

| Kitufe | Kitendo |
| --- | --- |
| `Enter` | Huwasha kitufe, au hufuata kiungo |
| `Space` | Huwasha kitufe (kiungo hakiwashwi na Space) |
