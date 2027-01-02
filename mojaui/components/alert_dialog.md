# Alert Dialog

A question over the page that must be answered before the person goes on, such as confirming a deletion.

```elixir
defmodule MyAppWeb.AlertDialogBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AlertDialog
  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.alert_dialog id="alert-basic">
        <.alert_dialog_trigger for="alert-basic" variant="outline">
          Delete account
        </.alert_dialog_trigger>
        <.alert_dialog_content for="alert-basic">
          <.alert_dialog_header>
            <.alert_dialog_title for="alert-basic">
              Are you absolutely sure?
            </.alert_dialog_title>
            <.alert_dialog_description for="alert-basic">
              This action cannot be undone. This will permanently delete your account and remove your data from our servers.
            </.alert_dialog_description>
          </.alert_dialog_header>
          <.alert_dialog_footer>
            <.alert_dialog_cancel for="alert-basic">
              <.button variant="outline">Cancel</.button>
            </.alert_dialog_cancel>
            <.alert_dialog_action for="alert-basic">
              <.button variant="destructive">Delete</.button>
            </.alert_dialog_action>
          </.alert_dialog_footer>
        </.alert_dialog_content>
      </.alert_dialog>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ alertDialogBasic() {
	<div id="example">
		@ui.AlertDialog(ui.AlertDialogProps{ID: "alert-basic"}) {
			@ui.AlertDialogTrigger(ui.AlertDialogTriggerProps{For: "alert-basic", Variant: "outline"}) {
				Delete account
			}
			@ui.AlertDialogContent(ui.AlertDialogContentProps{For: "alert-basic"}) {
				@ui.AlertDialogHeader(ui.PartProps{}) {
					@ui.AlertDialogTitle(ui.AlertDialogPartProps{For: "alert-basic"}) {
						Are you absolutely sure?
					}
					@ui.AlertDialogDescription(ui.AlertDialogPartProps{For: "alert-basic"}) {
						This action cannot be undone. This will permanently delete your account and remove your data from our servers.
					}
				}
				@ui.AlertDialogFooter(ui.PartProps{}) {
					@ui.AlertDialogCancel(ui.AlertDialogPartProps{For: "alert-basic"}) {
						@ui.Button(ui.ButtonProps{Variant: "outline"}) {
							Cancel
						}
					}
					@ui.AlertDialogAction(ui.AlertDialogPartProps{For: "alert-basic"}) {
						@ui.Button(ui.ButtonProps{Variant: "destructive"}) {
							Delete
						}
					}
				}
			}
		}
	</div>
}
```

## Installation

```bash
mix moja_ui.add alert_dialog
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.alert_dialog id="delete">
  <.alert_dialog_trigger for="delete" variant="destructive">Delete</.alert_dialog_trigger>
  <.alert_dialog_content for="delete">
    <.alert_dialog_header>
      <.alert_dialog_title for="delete">Delete this file?</.alert_dialog_title>
      <.alert_dialog_description for="delete">This cannot be undone.</.alert_dialog_description>
    </.alert_dialog_header>
    <.alert_dialog_footer>
      <.alert_dialog_cancel for="delete"><.button variant="outline">Cancel</.button></.alert_dialog_cancel>
      <.alert_dialog_action for="delete"><.button variant="destructive">Delete</.button></.alert_dialog_action>
    </.alert_dialog_footer>
  </.alert_dialog_content>
</.alert_dialog>
```

## Composition

```text
alert_dialog
├─ alert_dialog_trigger
└─ alert_dialog_content
   ├─ alert_dialog_header
   │  ├─ alert_dialog_title
   │  └─ alert_dialog_description
   └─ alert_dialog_footer
      ├─ alert_dialog_cancel
      └─ alert_dialog_action
```

## Accessibility

Focus opens on Cancel, so pressing `Enter` by habit does no harm. Name the thing being changed in the title.

## Alert dialog or dialog

An alert dialog asks one question and cannot be dismissed by clicking outside. For forms and anything the person may leave, use `dialog`.

## Examples

### Destructive

A red icon and a red action for deleting.

```elixir
defmodule MyAppWeb.AlertDialogDestructive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AlertDialog
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.alert_dialog id="alert-destructive">
        <.alert_dialog_trigger for="alert-destructive" variant="destructive">
          Delete conversation
        </.alert_dialog_trigger>
        <.alert_dialog_content for="alert-destructive" size="sm">
          <.alert_dialog_header>
            <div class="mx-auto mb-2 flex size-12 items-center justify-center rounded-lg bg-destructive/10 text-destructive">
              <.icon name="triangle-alert" class="size-6" />
            </div>
            <.alert_dialog_title for="alert-destructive">
              Delete this conversation?
            </.alert_dialog_title>
            <.alert_dialog_description for="alert-destructive">
              The messages and their files are removed for good.
            </.alert_dialog_description>
          </.alert_dialog_header>
          <.alert_dialog_footer>
            <.alert_dialog_cancel for="alert-destructive">
              <.button variant="outline">Cancel</.button>
            </.alert_dialog_cancel>
            <.alert_dialog_action for="alert-destructive">
              <.button variant="destructive">Delete</.button>
            </.alert_dialog_action>
          </.alert_dialog_footer>
        </.alert_dialog_content>
      </.alert_dialog>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ alertDialogDestructive() {
	<div id="example" class="p-6">
		@ui.AlertDialog(ui.AlertDialogProps{ID: "alert-destructive"}) {
			@ui.AlertDialogTrigger(ui.AlertDialogTriggerProps{For: "alert-destructive", Variant: "destructive"}) {
				Delete conversation
			}
			@ui.AlertDialogContent(ui.AlertDialogContentProps{For: "alert-destructive", Size: "sm"}) {
				@ui.AlertDialogHeader(ui.PartProps{}) {
					<div class="mx-auto mb-2 flex size-12 items-center justify-center rounded-lg bg-destructive/10 text-destructive">
						@ui.Icon(ui.IconProps{Name: "triangle-alert", Class: "size-6"})
					</div>
					@ui.AlertDialogTitle(ui.AlertDialogPartProps{For: "alert-destructive"}) {
						Delete this conversation?
					}
					@ui.AlertDialogDescription(ui.AlertDialogPartProps{For: "alert-destructive"}) {
						The messages and their files are removed for good.
					}
				}
				@ui.AlertDialogFooter(ui.PartProps{}) {
					@ui.AlertDialogCancel(ui.AlertDialogPartProps{For: "alert-destructive"}) {
						@ui.Button(ui.ButtonProps{Variant: "outline"}) {
							Cancel
						}
					}
					@ui.AlertDialogAction(ui.AlertDialogPartProps{For: "alert-destructive"}) {
						@ui.Button(ui.ButtonProps{Variant: "destructive"}) {
							Delete
						}
					}
				}
			}
		}
	</div>
}
```

### Small

size="sm" gives a narrow dialog with two equal buttons, good for a yes or no.

```elixir
defmodule MyAppWeb.AlertDialogSmall do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AlertDialog
  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.alert_dialog id="alert-small">
        <.alert_dialog_trigger for="alert-small" variant="outline">
          Allow notifications
        </.alert_dialog_trigger>
        <.alert_dialog_content for="alert-small" size="sm">
          <.alert_dialog_header>
            <.alert_dialog_title for="alert-small">
              Allow notifications?
            </.alert_dialog_title>
            <.alert_dialog_description for="alert-small">
              We tell you when a call is waiting.
            </.alert_dialog_description>
          </.alert_dialog_header>
          <.alert_dialog_footer>
            <.alert_dialog_cancel for="alert-small">
              <.button variant="outline">Not now</.button>
            </.alert_dialog_cancel>
            <.alert_dialog_action for="alert-small">
              <.button>Allow</.button>
            </.alert_dialog_action>
          </.alert_dialog_footer>
        </.alert_dialog_content>
      </.alert_dialog>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ alertDialogSmall() {
	<div id="example" class="p-6">
		@ui.AlertDialog(ui.AlertDialogProps{ID: "alert-small"}) {
			@ui.AlertDialogTrigger(ui.AlertDialogTriggerProps{For: "alert-small", Variant: "outline"}) {
				Allow notifications
			}
			@ui.AlertDialogContent(ui.AlertDialogContentProps{For: "alert-small", Size: "sm"}) {
				@ui.AlertDialogHeader(ui.PartProps{}) {
					@ui.AlertDialogTitle(ui.AlertDialogPartProps{For: "alert-small"}) {
						Allow notifications?
					}
					@ui.AlertDialogDescription(ui.AlertDialogPartProps{For: "alert-small"}) {
						We tell you when a call is waiting.
					}
				}
				@ui.AlertDialogFooter(ui.PartProps{}) {
					@ui.AlertDialogCancel(ui.AlertDialogPartProps{For: "alert-small"}) {
						@ui.Button(ui.ButtonProps{Variant: "outline"}) {
							Not now
						}
					}
					@ui.AlertDialogAction(ui.AlertDialogPartProps{For: "alert-small"}) {
						@ui.Button(ui.ButtonProps{}) {
							Allow
						}
					}
				}
			}
		}
	</div>
}
```

### With an icon

An icon above the title shows at a glance what is being asked.

```elixir
defmodule MyAppWeb.AlertDialogMedia do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AlertDialog
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.alert_dialog id="alert-media">
        <.alert_dialog_trigger for="alert-media" variant="outline">
          Share file
        </.alert_dialog_trigger>
        <.alert_dialog_content for="alert-media">
          <.alert_dialog_header>
            <div class="mb-2 flex size-12 items-center justify-center justify-self-center rounded-lg bg-muted sm:justify-self-start">
              <.icon name="file-text" class="size-6" />
            </div>
            <.alert_dialog_title for="alert-media">
              Share this file?
            </.alert_dialog_title>
            <.alert_dialog_description for="alert-media">
              Everyone in the team will be able to read it.
            </.alert_dialog_description>
          </.alert_dialog_header>
          <.alert_dialog_footer>
            <.alert_dialog_cancel for="alert-media">
              <.button variant="outline">Cancel</.button>
            </.alert_dialog_cancel>
            <.alert_dialog_action for="alert-media">
              <.button>Share</.button>
            </.alert_dialog_action>
          </.alert_dialog_footer>
        </.alert_dialog_content>
      </.alert_dialog>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ alertDialogMedia() {
	<div id="example" class="p-6">
		@ui.AlertDialog(ui.AlertDialogProps{ID: "alert-media"}) {
			@ui.AlertDialogTrigger(ui.AlertDialogTriggerProps{For: "alert-media", Variant: "outline"}) {
				Share file
			}
			@ui.AlertDialogContent(ui.AlertDialogContentProps{For: "alert-media"}) {
				@ui.AlertDialogHeader(ui.PartProps{}) {
					<div class="mb-2 flex size-12 items-center justify-center justify-self-center rounded-lg bg-muted sm:justify-self-start">
						@ui.Icon(ui.IconProps{Name: "file-text", Class: "size-6"})
					</div>
					@ui.AlertDialogTitle(ui.AlertDialogPartProps{For: "alert-media"}) {
						Share this file?
					}
					@ui.AlertDialogDescription(ui.AlertDialogPartProps{For: "alert-media"}) {
						Everyone in the team will be able to read it.
					}
				}
				@ui.AlertDialogFooter(ui.PartProps{}) {
					@ui.AlertDialogCancel(ui.AlertDialogPartProps{For: "alert-media"}) {
						@ui.Button(ui.ButtonProps{Variant: "outline"}) {
							Cancel
						}
					}
					@ui.AlertDialogAction(ui.AlertDialogPartProps{For: "alert-media"}) {
						@ui.Button(ui.ButtonProps{}) {
							Share
						}
					}
				}
			}
		}
	</div>
}
```

### Small with an icon

The narrow dialog with a centred icon.

```elixir
defmodule MyAppWeb.AlertDialogSmallMedia do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AlertDialog
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.alert_dialog id="alert-small-media">
        <.alert_dialog_trigger for="alert-small-media" variant="outline">
          Sign out
        </.alert_dialog_trigger>
        <.alert_dialog_content for="alert-small-media" size="sm">
          <.alert_dialog_header>
            <div class="mx-auto mb-2 flex size-12 items-center justify-center rounded-lg bg-muted">
              <.icon name="log-out" class="size-6" />
            </div>
            <.alert_dialog_title for="alert-small-media">
              Sign out?
            </.alert_dialog_title>
            <.alert_dialog_description for="alert-small-media">
              You will need your password to come back.
            </.alert_dialog_description>
          </.alert_dialog_header>
          <.alert_dialog_footer>
            <.alert_dialog_cancel for="alert-small-media">
              <.button variant="outline">Stay</.button>
            </.alert_dialog_cancel>
            <.alert_dialog_action for="alert-small-media">
              <.button>Sign out</.button>
            </.alert_dialog_action>
          </.alert_dialog_footer>
        </.alert_dialog_content>
      </.alert_dialog>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ alertDialogSmallMedia() {
	<div id="example" class="p-6">
		@ui.AlertDialog(ui.AlertDialogProps{ID: "alert-small-media"}) {
			@ui.AlertDialogTrigger(ui.AlertDialogTriggerProps{For: "alert-small-media", Variant: "outline"}) {
				Sign out
			}
			@ui.AlertDialogContent(ui.AlertDialogContentProps{For: "alert-small-media", Size: "sm"}) {
				@ui.AlertDialogHeader(ui.PartProps{}) {
					<div class="mx-auto mb-2 flex size-12 items-center justify-center rounded-lg bg-muted">
						@ui.Icon(ui.IconProps{Name: "log-out", Class: "size-6"})
					</div>
					@ui.AlertDialogTitle(ui.AlertDialogPartProps{For: "alert-small-media"}) {
						Sign out?
					}
					@ui.AlertDialogDescription(ui.AlertDialogPartProps{For: "alert-small-media"}) {
						You will need your password to come back.
					}
				}
				@ui.AlertDialogFooter(ui.PartProps{}) {
					@ui.AlertDialogCancel(ui.AlertDialogPartProps{For: "alert-small-media"}) {
						@ui.Button(ui.ButtonProps{Variant: "outline"}) {
							Stay
						}
					}
					@ui.AlertDialogAction(ui.AlertDialogPartProps{For: "alert-small-media"}) {
						@ui.Button(ui.ButtonProps{}) {
							Sign out
						}
					}
				}
			}
		}
	</div>
}
```

### An action that runs on the server

The action runs on the server and is enabled only when the project's name is typed.

```elixir
defmodule MyAppWeb.AlertDialogLiveAction do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AlertDialog
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @project "garden"

  def mount(socket) do
    {:ok, assign(socket, tick: 0, open: false, typed: "", deleted: 0, project: @project)}
  end

  def handle_event("open-change", %{"open" => open}, socket) do
    # A fresh question each time it opens. Not on close: the action's own
    # click and the close may reach the server in either order.
    {:noreply, assign(socket, open: open, typed: if(open, do: "", else: socket.assigns.typed))}
  end

  def handle_event("type", %{"confirm" => %{"name" => typed}}, socket) do
    {:noreply, assign(socket, :typed, typed)}
  end

  def handle_event("delete", _params, socket) do
    if socket.assigns.typed == socket.assigns.project do
      {:noreply, assign(socket, deleted: socket.assigns.deleted + 1)}
    else
      {:noreply, socket}
    end
  end

  def render(assigns) do
    assigns = assign(assigns, :matches, assigns.typed == assigns.project)

    ~H"""
    <div id={@id} class="flex flex-col items-start gap-3">
      <.alert_dialog id="alert-live" open={@open} on_open_change="open-change" target={@myself}>
        <.alert_dialog_trigger for="alert-live" variant="destructive">
          Delete project
        </.alert_dialog_trigger>
        <.alert_dialog_content for="alert-live">
          <.alert_dialog_header>
            <.alert_dialog_title for="alert-live">
              {gettext("Delete the project %{name}?", name: @project)}
            </.alert_dialog_title>
            <.alert_dialog_description for="alert-live">
              Its files are deleted for everyone. Type its name to confirm.
            </.alert_dialog_description>
          </.alert_dialog_header>
          <form id="alert-live-form" phx-change="type" phx-target={@myself}>
            <.field
              :let={c}
              id="alert-live-name"
              name="confirm[name]"
              value={@typed}
              label="Project name"
            >
              <.input {c} autocomplete="off" />
            </.field>
          </form>
          <p id="alert-live-tick" class="text-xs text-muted-foreground">
            {gettext("Server updates: %{count}", count: @tick)}
          </p>
          <.alert_dialog_footer>
            <.alert_dialog_cancel for="alert-live">
              <.button variant="outline">Cancel</.button>
            </.alert_dialog_cancel>
            <.alert_dialog_action for="alert-live">
              <.button
                id="alert-live-delete"
                variant="destructive"
                disabled={!@matches}
                phx-click="delete"
                phx-target={@myself}
              >
                Delete
              </.button>
            </.alert_dialog_action>
          </.alert_dialog_footer>
        </.alert_dialog_content>
      </.alert_dialog>
      <p id="alert-live-state" class="text-sm text-muted-foreground">
        {if @open,
          do: "The server sees the dialog open.",
          else: "The server sees the dialog closed."}
      </p>
      <p id="alert-live-deleted" class="text-sm text-muted-foreground">
        {gettext("Deleted on the server: %{count}", count: @deleted)}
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

func openAlertDialogLiveAction() Example { return &alertDialogLiveAction{project: "garden"} }

type alertDialogLiveAction struct {
	count   int
	open    bool
	typed   string
	deleted int
	project string
}

func (a *alertDialogLiveAction) tick(n int) { a.count = n }

func (a *alertDialogLiveAction) handle(e *Event) {
	switch e.Name {
	case "open-change":
		a.open = e.get("open") == "true"
		if a.open {
			a.typed = ""
		}
	case "type":
		a.typed = e.get("confirm[name]")
	case "delete":
		if a.typed == a.project {
			a.deleted++
		}
	}
}

templ (a *alertDialogLiveAction) view() {
	{{ matches := a.typed == a.project }}
	{{ name := ui.FieldProps{ID: "alert-live-name", Name: "confirm[name]", Value: a.typed, Label: "Project name"} }}
	<div id="example" class="flex flex-col items-start gap-3">
		@ui.AlertDialog(ui.AlertDialogProps{ID: "alert-live", Open: a.open, OnOpenChange: moja.Post("open-change")}) {
			@ui.AlertDialogTrigger(ui.AlertDialogTriggerProps{For: "alert-live", Variant: "destructive"}) {
				Delete project
			}
			@ui.AlertDialogContent(ui.AlertDialogContentProps{For: "alert-live"}) {
				@ui.AlertDialogHeader(ui.PartProps{}) {
					@ui.AlertDialogTitle(ui.AlertDialogPartProps{For: "alert-live"}) {
						{ fmt.Sprintf("Delete the project %v?", a.project) }
					}
					@ui.AlertDialogDescription(ui.AlertDialogPartProps{For: "alert-live"}) {
						Its files are deleted for everyone. Type its name to confirm.
					}
				}
				<form id="alert-live-form" { moja.On("change", moja.Post("type"))... }>
					@ui.Field(name) {
						@ui.Input(ui.InputProps{Control: name.Control(), Attrs: templ.Attributes{"autocomplete": "off"}})
					}
				</form>
				<p id="alert-live-tick" class="text-xs text-muted-foreground">
					{ fmt.Sprintf("Server updates: %v", a.count) }
				</p>
				@ui.AlertDialogFooter(ui.PartProps{}) {
					@ui.AlertDialogCancel(ui.AlertDialogPartProps{For: "alert-live"}) {
						@ui.Button(ui.ButtonProps{Variant: "outline"}) {
							Cancel
						}
					}
					@ui.AlertDialogAction(ui.AlertDialogPartProps{For: "alert-live"}) {
						@ui.Button(ui.ButtonProps{
							ID:       "alert-live-delete",
							Variant:  "destructive",
							Disabled: !matches,
							Attrs:    moja.OnClick(moja.Post("delete")),
						}) {
							Delete
						}
					}
				}
			}
		}
		<p id="alert-live-state" class="text-sm text-muted-foreground">
			if a.open {
				The server sees the dialog open.
			} else {
				The server sees the dialog closed.
			}
		</p>
		<p id="alert-live-deleted" class="text-sm text-muted-foreground">
			{ fmt.Sprintf("Deleted on the server: %v", a.deleted) }
		</p>
	</div>
}
```

### Opened by the server

The server opens the question by assigning open.

```elixir
defmodule MyAppWeb.AlertDialogServerOpen do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AlertDialog
  import MyAppWeb.Components.UI.Button

  def mount(socket), do: {:ok, assign(socket, tick: 0, open: false, user_closes: 0)}

  def handle_event("server-open", _params, socket), do: {:noreply, assign(socket, :open, true)}
  def handle_event("server-close", _params, socket), do: {:noreply, assign(socket, :open, false)}

  def handle_event("open-change", %{"open" => open}, socket) do
    closes = socket.assigns.user_closes + if(open, do: 0, else: 1)
    {:noreply, assign(socket, open: open, user_closes: closes)}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-3">
      <div class="flex flex-wrap gap-2">
        <.button
          id="alert-server-open"
          variant="outline"
          phx-click="server-open"
          phx-target={@myself}
        >
          Open from the server
        </.button>
        <.button
          id="alert-server-open-client"
          variant="ghost"
          phx-click={MojaUI.JS.open("#alert-server")}
        >
          Open in the browser
        </.button>
      </div>
      <.alert_dialog id="alert-server" open={@open} on_open_change="open-change" target={@myself}>
        <.alert_dialog_trigger for="alert-server" variant="outline">
          Open
        </.alert_dialog_trigger>
        <.alert_dialog_content for="alert-server">
          <.alert_dialog_header>
            <.alert_dialog_title for="alert-server">
              Leave without saving?
            </.alert_dialog_title>
            <.alert_dialog_description for="alert-server">
              {gettext("Server updates: %{count}", count: @tick)}
            </.alert_dialog_description>
          </.alert_dialog_header>
          <.alert_dialog_footer>
            <.alert_dialog_cancel for="alert-server">
              <.button variant="outline">Stay</.button>
            </.alert_dialog_cancel>
            <.button
              id="alert-server-close"
              variant="outline"
              phx-click="server-close"
              phx-target={@myself}
            >
              Close from the server
            </.button>
            <.button id="alert-server-close-client" phx-click={MojaUI.JS.close("#alert-server")}>
              Close in the browser
            </.button>
          </.alert_dialog_footer>
        </.alert_dialog_content>
      </.alert_dialog>
      <p id="alert-server-state" class="text-sm text-muted-foreground">
        {if @open,
          do: "The server sees the dialog open.",
          else: "The server sees the dialog closed."}
      </p>
      <p id="alert-server-closes" class="text-sm text-muted-foreground">
        {gettext("Closed by the person: %{count}", count: @user_closes)}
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

func openAlertDialogServerOpen() Example { return &alertDialogServerOpen{} }

type alertDialogServerOpen struct {
	open   bool
	closes int
	count  int
}

func (a *alertDialogServerOpen) tick(n int) { a.count = n }

func (a *alertDialogServerOpen) handle(e *Event) {
	switch e.Name {
	case "server-open":
		a.open = true
	case "server-close":
		a.open = false
	case "open-change":
		a.open = e.get("open") == "true"
		if !a.open {
			a.closes++
		}
	}
}

templ (a *alertDialogServerOpen) view() {
	<div id="example" class="flex flex-col items-start gap-3">
		<div class="flex flex-wrap gap-2">
			@ui.Button(ui.ButtonProps{
				ID:      "alert-server-open",
				Variant: "outline",
				Attrs:   moja.OnClick(moja.Post("server-open")),
			}) {
				Open from the server
			}
			@ui.Button(ui.ButtonProps{
				ID:      "alert-server-open-client",
				Variant: "ghost",
				Attrs:   moja.OnClick(moja.Open("alert-server")),
			}) {
				Open in the browser
			}
		</div>
		@ui.AlertDialog(ui.AlertDialogProps{ID: "alert-server", Open: a.open, OnOpenChange: moja.Post("open-change")}) {
			@ui.AlertDialogTrigger(ui.AlertDialogTriggerProps{For: "alert-server", Variant: "outline"}) {
				Open
			}
			@ui.AlertDialogContent(ui.AlertDialogContentProps{For: "alert-server"}) {
				@ui.AlertDialogHeader(ui.PartProps{}) {
					@ui.AlertDialogTitle(ui.AlertDialogPartProps{For: "alert-server"}) {
						Leave without saving?
					}
					@ui.AlertDialogDescription(ui.AlertDialogPartProps{For: "alert-server"}) {
						{ fmt.Sprintf("Server updates: %v", a.count) }
					}
				}
				@ui.AlertDialogFooter(ui.PartProps{}) {
					@ui.AlertDialogCancel(ui.AlertDialogPartProps{For: "alert-server"}) {
						@ui.Button(ui.ButtonProps{Variant: "outline"}) {
							Stay
						}
					}
					@ui.Button(ui.ButtonProps{
						ID:      "alert-server-close",
						Variant: "outline",
						Attrs:   moja.OnClick(moja.Post("server-close")),
					}) {
						Close from the server
					}
					@ui.Button(ui.ButtonProps{
						ID:    "alert-server-close-client",
						Attrs: moja.OnClick(moja.Close("alert-server")),
					}) {
						Close in the browser
					}
				}
			}
		}
		<p id="alert-server-state" class="text-sm text-muted-foreground">
			if a.open {
				The server sees the dialog open.
			} else {
				The server sees the dialog closed.
			}
		</p>
		<p id="alert-server-closes" class="text-sm text-muted-foreground">
			{ fmt.Sprintf("Closed by the person: %v", a.closes) }
		</p>
	</div>
}
```

### Right to left

The text starts on the right and the buttons take the mirrored order.

```elixir
defmodule MyAppWeb.AlertDialogRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AlertDialog
  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="p-6">
      <.alert_dialog id="alert-rtl">
        <.alert_dialog_trigger for="alert-rtl" variant="outline">
          Cancel the order
        </.alert_dialog_trigger>
        <.alert_dialog_content for="alert-rtl" dir="rtl">
          <.alert_dialog_header>
            <.alert_dialog_title for="alert-rtl">
              Cancel the order?
            </.alert_dialog_title>
            <.alert_dialog_description for="alert-rtl">
              The kitchen has not started on it yet.
            </.alert_dialog_description>
          </.alert_dialog_header>
          <.alert_dialog_footer>
            <.alert_dialog_cancel for="alert-rtl">
              <.button variant="outline">Keep it</.button>
            </.alert_dialog_cancel>
            <.alert_dialog_action for="alert-rtl">
              <.button>Cancel the order</.button>
            </.alert_dialog_action>
          </.alert_dialog_footer>
        </.alert_dialog_content>
      </.alert_dialog>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ alertDialogRTL() {
	<div id="example" dir="rtl" class="p-6">
		@ui.AlertDialog(ui.AlertDialogProps{ID: "alert-rtl"}) {
			@ui.AlertDialogTrigger(ui.AlertDialogTriggerProps{For: "alert-rtl", Variant: "outline"}) {
				Cancel the order
			}
			@ui.AlertDialogContent(ui.AlertDialogContentProps{For: "alert-rtl", Attrs: templ.Attributes{"dir": "rtl"}}) {
				@ui.AlertDialogHeader(ui.PartProps{}) {
					@ui.AlertDialogTitle(ui.AlertDialogPartProps{For: "alert-rtl"}) {
						Cancel the order?
					}
					@ui.AlertDialogDescription(ui.AlertDialogPartProps{For: "alert-rtl"}) {
						The kitchen has not started on it yet.
					}
				}
				@ui.AlertDialogFooter(ui.PartProps{}) {
					@ui.AlertDialogCancel(ui.AlertDialogPartProps{For: "alert-rtl"}) {
						@ui.Button(ui.ButtonProps{Variant: "outline"}) {
							Keep it
						}
					}
					@ui.AlertDialogAction(ui.AlertDialogPartProps{For: "alert-rtl"}) {
						@ui.Button(ui.ButtonProps{}) {
							Cancel the order
						}
					}
				}
			}
		}
	</div>
}
```

## About

Built on UI SDK's alert dialog (`import "moja_ui/alert_dialog"`). Its content
stays live, as in `dialog`. Unlike a dialog it has the `alertdialog` role, a
press outside never closes it, and it opens with focus on the cancel button,
the least destructive answer.

    <.alert_dialog id="delete-account" open={@confirming} on_open_change="confirming">
      <.alert_dialog_trigger for="delete-account" variant="destructive">
        Delete account
      </.alert_dialog_trigger>
      <.alert_dialog_content for="delete-account">
        <.alert_dialog_header>
          <.alert_dialog_title for="delete-account">Delete your account?</.alert_dialog_title>
          <.alert_dialog_description for="delete-account">
            This cannot be undone.
          </.alert_dialog_description>
        </.alert_dialog_header>
        <.alert_dialog_footer>
          <.alert_dialog_cancel for="delete-account">
            <.button variant="outline">Cancel</.button>
          </.alert_dialog_cancel>
          <.alert_dialog_action for="delete-account">
            <.button variant="destructive" phx-click="delete">Delete</.button>
          </.alert_dialog_action>
        </.alert_dialog_footer>
      </.alert_dialog_content>
    </.alert_dialog>

Every part takes `for`, the `id` of its `alert_dialog`, and derives its own
id from it (`delete-account-content`, `delete-account-title`…), because UI
SDK needs a stable server-rendered `id` on every part.

`alert_dialog_cancel` and `alert_dialog_action` wrap the caller's button, as
shadcn's `asChild` does. Both close the dialog. The action's button keeps its
own `phx-click`, so the action is an ordinary LiveView event; the close that
follows reaches `on_open_change` as `open: false`. Focus starts on the
cancel button wherever it is in the footer.

`alert_dialog_title` is required inside `alert_dialog_content`: UI SDK points
the content's `aria-labelledby` at it. `alert_dialog_description` becomes
`aria-describedby`; give one, since the question needs its consequence.

### Opening and closing

- The person opens it with the trigger, and closes it with Escape, the cancel
  button or the action button. A press outside does nothing.
- The server owns `open`. Changing it opens or closes the dialog without an
  event coming back. `MojaUI.JS.open("#delete-account")` and
  `MojaUI.JS.close("#delete-account")` do the same in the browser only.
- When the person opens or closes it, `on_open_change` receives
  `%{"id" => "delete-account", "open" => false}`.

## API Reference

### `<.alert_dialog>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | The alert dialog's id. Every part takes it as `for` and derives its own id from it. |
| `open` | `boolean` | `false` | Whether it is open. The server owns it; changing it sends no event back. |
| `on_open_change` | `any` | `nil` | Event name or `%JS{}`, sent when the person opens or closes it: `%{"id" => id, "open" => boolean}`. |
| `target` | `any` | `nil` | `phx-target` for `on_open_change`. |
| `class` | `any` | `nil` | Merged onto the wrapper, which is `display: contents`. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.alert_dialog_trigger>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `alert_dialog` this part belongs to. |
| `variant` | `string` | `"default"` | The button's variant, as on `button`: `default`, `destructive`, `outline`… |
| `size` | `string` | `"default"` | The button's size, as on `button`. |
| `label` | `string` | `nil` | The button's name for assistive technology. Required when it shows only an icon. |
| `class` | `any` | `nil` | Merged onto the button. |
| `rest` | `global` | `—` | Spread on the button. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The button's content. |

### `<.alert_dialog_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `alert_dialog` this part belongs to. |
| `size` | `"default" \| "sm"` | `"default"` | `sm` is a narrow dialog whose two buttons share the footer's width. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.alert_dialog_cancel>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `alert_dialog` this part belongs to. |
| `id` | `string` | `nil` | Defaults to `"<for>-cancel"`. Focus starts on the button inside it. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | One button (`<.button variant="outline">` or `<button>`), which closes the dialog. |

### `<.alert_dialog_action>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `alert_dialog` this part belongs to. |
| `id` | `string` | `nil` | Defaults to `"<for>-action"`. Give each further action in one dialog its own. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | One button, which closes the dialog. Its own `phx-click` (or a `type="submit"` with `form`) does the work. |

### `<.alert_dialog_header>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.alert_dialog_footer>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.alert_dialog_title>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `alert_dialog` this part belongs to. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.alert_dialog_description>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `alert_dialog` this part belongs to. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## API Reference (Go)

### `ui.AlertDialog`

`AlertDialog(p AlertDialogProps)`

AlertDialog is a question over the page that must be answered before going on.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Open` | `bool` | Whether it is open. The server owns it; changing it sends no event back. |
| `OnOpenChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Class` | `string` | Merged onto the wrapper, which is `display: contents`. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.AlertDialogTrigger`

`AlertDialogTrigger(p AlertDialogTriggerProps)`

AlertDialogTrigger is the button that opens the alert dialog.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `ID` of the component that this is a part of. |
| `Variant` | `string` |  |
| `Size` | `string` |  |
| `Label` | `string` | The button's name for assistive technology. Required when it shows only an icon. |
| `Class` | `string` | Merged onto the button. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.AlertDialogContent`

`AlertDialogContent(p AlertDialogContentProps)`

AlertDialogContent is the window. It needs an AlertDialogTitle inside.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `ID` of the component that this is a part of. |
| `Size` | `string` | default or sm. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.AlertDialogCancel`

`AlertDialogCancel(p AlertDialogPartProps)`

AlertDialogCancel wraps the cancel button. Focus starts on it.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `ID` of the component that this is a part of. |
| `ID` | `string` | Defaults to `"<for>-cancel"`. Focus starts on the button inside it. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.AlertDialogAction`

`AlertDialogAction(p AlertDialogPartProps)`

AlertDialogAction wraps the confirming action button.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `ID` of the component that this is a part of. |
| `ID` | `string` | Defaults to `"<for>-action"`. Give each further action in one dialog its own. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.AlertDialogHeader`

`AlertDialogHeader(p PartProps)`

AlertDialogHeader groups the title and description.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.AlertDialogFooter`

`AlertDialogFooter(p PartProps)`

AlertDialogFooter holds the cancel and action buttons.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.AlertDialogTitle`

`AlertDialogTitle(p AlertDialogPartProps)`

AlertDialogTitle names the alert dialog.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `ID` of the component that this is a part of. |
| `ID` | `string` | The id of the element. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.AlertDialogDescription`

`AlertDialogDescription(p AlertDialogPartProps)`

AlertDialogDescription describes the consequence of the action.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `ID` of the component that this is a part of. |
| `ID` | `string` | The id of the element. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: Alert Dialog

| Key | Action |
| --- | --- |
| `Tab` | Moves focus to the next focusable element inside the dialog; from the last one, to the first |
| `Shift + Tab` | Moves focus to the previous focusable element inside the dialog; from the first one, to the last |
| `Escape` | Closes the dialog and returns focus to the trigger |
