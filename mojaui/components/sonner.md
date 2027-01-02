# Sonner

Toasts: short notices in a corner of the screen from the flash or from push_event, which hide by themselves.

```elixir
defmodule MyAppWeb.SonnerAction do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, archived: 0, undone: 0)}

  # The action's `target` is this component's root, so the Undo event comes
  # back here and not to the page's LiveView.
  @impl true
  def handle_event("archive", _params, socket) do
    {:noreply,
     socket
     |> update(:archived, &(&1 + 1))
     |> MojaUI.Toast.push("Message archived",
       action: [
         label: "Undo",
         event: "undo",
         target: "#" <> socket.assigns.id
       ]
     )}
  end

  def handle_event("undo", %{"id" => _toast_id}, socket) do
    {:noreply, socket |> update(:archived, &max(&1 - 1, 0)) |> update(:undone, &(&1 + 1))}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-3">
      <.button id="sonner-archive" variant="outline" phx-click="archive" phx-target={@myself}>
        Archive message
      </.button>
      <p id="sonner-archived" class="text-sm text-muted-foreground">
        {gettext("Archived: %{count}", count: @archived)}
      </p>
      <p id="sonner-undone" class="text-sm text-muted-foreground">
        {gettext("Undone: %{count}", count: @undone)}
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

func openSonnerAction() Example { return &sonnerAction{} }

type sonnerAction struct{ archived, undone int }

func (s *sonnerAction) handle(e *Event) {
	switch e.Name {
	case "archive":
		s.archived++
		e.then(moja.Toast{
			Title: "Message archived", Action: "Undo", ActionPost: "undo", ActionTarget: "#example",
		}.Show())
	case "undo":
		s.archived = max(s.archived-1, 0)
		s.undone++
	}
}

templ (s *sonnerAction) view() {
	<div id="example" class="flex flex-col items-start gap-3">
		@ui.Button(ui.ButtonProps{ID: "sonner-archive", Variant: "outline", Attrs: moja.OnClick(moja.Post("archive"))}) {
			Archive message
		}
		<p id="sonner-archived" class="text-sm text-muted-foreground">
			{ fmt.Sprintf("Archived: %v", s.archived) }
		</p>
		<p id="sonner-undone" class="text-sm text-muted-foreground">
			{ fmt.Sprintf("Undone: %v", s.undone) }
		</p>
	</div>
}
```

## Installation

```bash
mix moja_ui.add sonner
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

Put one `toaster/1` in your layout, then push toasts from the server.

```heex
<.toaster id="toaster" flash={%{}} />
```

In an event handler: `MojaUI.Toast.push(socket, "Saved", variant: "success")`.

## What to say

A toast disappears. Use it to confirm something done, never for the only copy of an error the person must act on.

## Examples

### Variants

Default, success, info, warning and error.

```elixir
defmodule MyAppWeb.SonnerVariants do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  @impl true
  def handle_event("show", %{"variant" => variant}, socket) do
    {:noreply, MojaUI.Toast.push(socket, text(variant), variant: variant)}
  end

  defp text("default"), do: "Event has been created"
  defp text("success"), do: "Event has been created"
  defp text("info"), do: "Be at the area 10 minutes before the event time"
  defp text("warning"), do: "Event start time cannot be earlier than 8am"
  defp text("error"), do: "Event has not been created"

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-2">
      <.button
        :for={
          {variant, label} <- [
            {"default", "Default"},
            {"success", "Success"},
            {"info", "Info"},
            {"warning", "Warning"},
            {"error", "Error"}
          ]
        }
        id={"sonner-variant-" <> variant}
        variant="outline"
        phx-click="show"
        phx-value-variant={variant}
        phx-target={@myself}
      >
        {label}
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
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSonnerVariants() Example { return sonnerVariants{} }

type sonnerVariants struct{}

func (sonnerVariants) handle(e *Event) {
	text := map[string]string{
		"default": "Event has been created",
		"success": "Event has been created",
		"info":    "Be at the area 10 minutes before the event time",
		"warning": "Event start time cannot be earlier than 8am",
		"error":   "Event has not been created",
	}[e.get("variant")]
	if text != "" {
		e.then(moja.Toast{Title: text, Variant: e.get("variant")}.Show())
	}
}

templ (sonnerVariants) view() {
	<div id="example" class="flex flex-wrap items-center gap-2">
		for _, variant := range [][2]string{
			{"default", "Default"}, {"success", "Success"}, {"info", "Info"},
			{"warning", "Warning"}, {"error", "Error"},
		} {
			@ui.Button(ui.ButtonProps{
				ID: "sonner-variant-" + variant[0], Variant: "outline",
				Attrs: templ.Attributes{"phx-click": "show", "phx-value-variant": variant[0]},
			}) {
				{ variant[1] }
			}
		}
	</div>
}
```

### Loading, then done

A loading toast that turns into the result when the server finishes.

```elixir
defmodule MyAppWeb.SonnerPromiseLike do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, saving: false)}

  # A loading toast first; when the work is done, a toast with the same id
  # replaces it in place. The "work" here is a timer.
  @impl true
  def update(%{saved: true}, socket) do
    {:ok,
     socket
     |> assign(:saving, false)
     |> MojaUI.Toast.push("Settings saved",
       id: "settings-save",
       variant: "success",
       description: "Your changes are live."
     )}
  end

  def update(assigns, socket), do: {:ok, assign(socket, assigns)}

  @impl true
  def handle_event("save", _params, socket) do
    send_update_after(__MODULE__, [id: socket.assigns.id, saved: true], 1500)

    {:noreply,
     socket
     |> assign(:saving, true)
     |> MojaUI.Toast.push("Saving settings…",
       id: "settings-save",
       variant: "loading"
     )}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.button id="sonner-save" phx-click="save" phx-target={@myself} loading={@saving}>
        Save settings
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

func openSonnerPromiseLike() Example { return &sonnerPromiseLike{} }

// While the work goes on, the page asks for its end. The work here is a timer.
type sonnerPromiseLike struct{ saving bool }

func (s *sonnerPromiseLike) handle(e *Event) {
	switch e.Name {
	case "save":
		s.saving = true
		e.then(moja.Toast{Title: "Saving settings…", ID: "settings-save", Variant: "loading"}.Show())
		e.after(1500*time.Millisecond, "saved", nil)
	case "saved":
		s.saving = false
		e.then(moja.Toast{
			Title: "Settings saved", Description: "Your changes are live.", ID: "settings-save", Variant: "success",
		}.Show())
	}
}

templ (s *sonnerPromiseLike) view() {
	<div id="example">
		@ui.Button(ui.ButtonProps{ID: "sonner-save", Loading: s.saving, Attrs: moja.OnClick(moja.Post("save"))}) {
			Save settings
		}
	</div>
}
```

### From push_event

The server pushes a toast from any event.

```elixir
defmodule MyAppWeb.SonnerPushEvent do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  # The raw event, without the MojaUI.Toast helper. Two seconds, so the
  # browser test can watch it hide.
  @impl true
  def handle_event("show", _params, socket) do
    {:noreply,
     push_event(socket, "moja:toast", %{
       title: "Event has been created",
       description: "Sunday, December 03, 2023 at 9:00 AM",
       duration: 2000
     })}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.button id="sonner-push" variant="outline" phx-click="show" phx-target={@myself}>
        Show toast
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

func openSonnerPushEvent() Example { return sonnerPushEvent{} }

type sonnerPushEvent struct{}

func (sonnerPushEvent) handle(e *Event) {
	e.then(moja.Toast{
		Title: "Event has been created", Description: "Sunday, December 03, 2023 at 9:00 AM",
		Duration: 2 * time.Second,
	}.Show())
}

templ (sonnerPushEvent) view() {
	<div id="example">
		@ui.Button(ui.ButtonProps{ID: "sonner-push", Variant: "outline", Attrs: moja.OnClick(moja.Post("show"))}) {
			Show toast
		}
	</div>
}
```

### From the flash

LiveView flash messages shown as toasts.

```elixir
defmodule MyAppWeb.SonnerFlash do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  @impl true
  def handle_event("flash", %{"kind" => kind}, socket) when kind in ~w(info success error) do
    {:noreply,
     socket |> put_flash(kind, message(kind)) |> push_navigate(to: socket.assigns.this_page)}
  end

  def handle_event("save-and-continue", _params, socket) do
    {:noreply,
     socket
     |> put_flash(:success, "Saved. This is the next page.")
     |> push_navigate(to: socket.assigns.next_page)}
  end

  def handle_event("continue", _params, socket),
    do: {:noreply, push_navigate(socket, to: socket.assigns.next_page)}

  defp message("info"), do: "Your profile was updated."
  defp message("success"), do: "The invoice was sent."
  defp message("error"), do: "The payment failed."

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-2">
      <.button
        :for={
          {kind, label} <- [
            {"info", "Info"},
            {"success", "Success"},
            {"error", "Error"}
          ]
        }
        id={"sonner-flash-" <> kind}
        variant="outline"
        phx-click="flash"
        phx-value-kind={kind}
        phx-target={@myself}
      >
        {label}
      </.button>
      <.button id="sonner-flash-save" phx-click="save-and-continue" phx-target={@myself}>
        Save and continue
      </.button>
      <.button id="sonner-flash-continue" variant="ghost" phx-click="continue" phx-target={@myself}>
        Continue without saving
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
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSonnerFlash() Example { return sonnerFlash{} }

// Messages for the page that comes next. On the same page, a toast with the
// answer is enough.
type sonnerFlash struct{}

func (sonnerFlash) handle(e *Event) {
	to := "/next"
	switch e.Name {
	case "flash":
		to = "/"
		switch e.get("kind") {
		case "info":
			e.Flash.Set("info", "Your profile was updated.")
		case "success":
			e.Flash.Set("success", "The invoice was sent.")
		case "error":
			e.Flash.Set("error", "The payment failed.")
		}
	case "save-and-continue":
		e.Flash.Set("success", "Saved. This is the next page.")
	}
	e.then(moja.Visit(to))
}

templ (sonnerFlash) view() {
	<div id="example" class="flex flex-wrap items-center gap-2">
		for _, kind := range [][2]string{{"info", "Info"}, {"success", "Success"}, {"error", "Error"}} {
			@ui.Button(ui.ButtonProps{
				ID: "sonner-flash-" + kind[0], Variant: "outline",
				Attrs: templ.Attributes{"phx-click": "flash", "phx-value-kind": kind[0]},
			}) {
				{ kind[1] }
			}
		}
		@ui.Button(ui.ButtonProps{ID: "sonner-flash-save", Attrs: moja.OnClick(moja.Post("save-and-continue"))}) {
			Save and continue
		}
		@ui.Button(ui.ButtonProps{ID: "sonner-flash-continue", Variant: "ghost", Attrs: moja.OnClick(moja.Post("continue"))}) {
			Continue without saving
		}
	</div>
}
```

## About

Markup plus a colocated hook (`phx-hook=".Sonner"`), no UI SDK. Put one
`toaster` in the app layout, where the flash used to be:

    <.toaster id="toaster" flash={@flash} />

Toasts come from two places:

- **The flash.** `put_flash(socket, :info, "Saved")`, and `:error`,
  `:success` and `:warning` the same way. The server renders the message and
  the hook shows it, then clears the flash with `lv:clear-flash`, so a toast
  already shown is not shown again after a live navigation. A flash set just
  before `push_navigate/2` appears on the next page.
- **An event.** `MojaUI.Toast.push(socket, "Saved", description: "…",
  variant: "success")`, or the event itself:
  `push_event(socket, "moja:toast", %{title: "Saved", variant: "success"})`.
  The payload takes `title`, `description`, `variant` (`default`, `success`,
  `info`, `warning`, `error`, `loading`), `duration` (milliseconds, or
  `"infinity"`), `id` and `action` (`%{label: "Undo", event: "undo"}`, with
  `target`, a CSS selector inside a live component, for `phx-target`). The
  action button sends its `event` with `%{"id" => toast_id}` and closes the
  toast. A toast with the `id` of one already shown replaces it in place,
  so a `loading` toast can turn into a `success` toast.

A toast hides after its `duration` (4 seconds unless set; a `loading` toast
stays until it is replaced). The clock stops while the pointer is over the
toasts or focus is inside them. At most `visible` toasts (3) show at once;
the others wait and show as the first ones close. The region is
`aria-live="polite"`, and `assertive` while an error toast is shown. Motion
is off when the person asks for reduced motion.

The look is shadcn/ui new-york v4's `sonner`: a 356 px card, `rounded-lg`,
`bg-popover`, `shadow-lg`, 14 px between toasts, a Lucide icon per variant.
Each toast also has a close button.

## API Reference

### `<.toaster>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | The region's id. One toaster per page. |
| `flash` | `map` | `%{}` | The LiveView's `@flash`. `info`, `success`, `warning` and `error` become toasts. |
| `position` | `"top-start" \| "top-center" \| "top-end" \| "bottom-start" \| "bottom-center" \| "bottom-end"` | `"bottom-end"` | The corner or edge. `start` and `end` follow the text direction. |
| `duration` | `integer` | `4000` | How long a toast stays, in milliseconds, unless its payload sets `duration`. |
| `visible` | `integer` | `3` | How many toasts show at once. The rest wait. |
| `label` | `string` | `nil` | The region's accessible name. Defaults to "Notifications". |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the region. |

## API Reference (Go)

### `ui.Toaster`

`Toaster(p ToasterProps)`

Toaster is the corner of the page where toasts show.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The region's id. One toaster per page. |
| `Flash` | `map[string]string` | Flash are messages to show when the page opens, such as after a redirect: info, success, warning or error, and the text. The app keeps them in its session and forgets them when it draws the page. |
| `Position` | `string` | bottom-end (the default), bottom-start, bottom-center, top-end, top-start or top-center. |
| `Duration` | `int` | Duration is how long a toast stays, in milliseconds: 4000 by default. |
| `Visible` | `int` | Visible is how many show at once, 3 by default. The rest wait. |
| `Label` | `string` | Label is the name of the region, "Notifications" by default. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: none

| Key | Action |
| --- | --- |
| `Alt + T` | Moves focus to the newest toast |
| `Tab` | Moves between the toasts and their buttons |
| `Escape` | Closes the focused toast and moves focus to the next one, or back to where it was |
| `Enter`, `Space` | On the close button, closes the toast; on the action button, sends the action |
