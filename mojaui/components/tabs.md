# Tabs

Panels of content in one place, shown one at a time by a row of tabs, with panels the server keeps patching; and links in the same shape for tabs that change the URL.

```elixir
defmodule MyAppWeb.TabsBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Tabs
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label

  # No on_change: the selection lives in the browser.
  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-sm flex-col gap-6">
      <.tabs id="tabs-basic" value="account">
        <.tabs_list for="tabs-basic" label="Account settings">
          <.tabs_trigger for="tabs-basic" value="account">
            Account
          </.tabs_trigger>
          <.tabs_trigger for="tabs-basic" value="password">
            Password
          </.tabs_trigger>
        </.tabs_list>
        <.tabs_content for="tabs-basic" value="account" selected>
          <div class="flex flex-col gap-6 rounded-xl border bg-card py-6 text-card-foreground shadow-sm">
            <div class="grid gap-1.5 px-6">
              <h3 class="leading-none font-semibold">Account</h3>
              <p class="text-sm text-muted-foreground">
                Make changes to your account here. Click save when you're done.
              </p>
            </div>
            <div class="grid gap-6 px-6">
              <div class="grid gap-3">
                <.label for="tabs-basic-name">Name</.label>
                <.input id="tabs-basic-name" name="name" />
              </div>
              <div class="grid gap-3">
                <.label for="tabs-basic-username">Username</.label>
                <.input id="tabs-basic-username" name="username" />
              </div>
            </div>
            <div class="flex items-center px-6">
              <.button>Save changes</.button>
            </div>
          </div>
        </.tabs_content>
        <.tabs_content for="tabs-basic" value="password">
          <div class="flex flex-col gap-6 rounded-xl border bg-card py-6 text-card-foreground shadow-sm">
            <div class="grid gap-1.5 px-6">
              <h3 class="leading-none font-semibold">Password</h3>
              <p class="text-sm text-muted-foreground">
                Change your password here. After saving, you'll be logged out.
              </p>
            </div>
            <div class="grid gap-6 px-6">
              <div class="grid gap-3">
                <.label for="tabs-basic-current">Current password</.label>
                <.input id="tabs-basic-current" name="current" type="password" />
              </div>
              <div class="grid gap-3">
                <.label for="tabs-basic-new">New password</.label>
                <.input id="tabs-basic-new" name="new" type="password" />
              </div>
            </div>
            <div class="flex items-center px-6">
              <.button>Save password</.button>
            </div>
          </div>
        </.tabs_content>
      </.tabs>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ tabsBasic() {
	<div id="example" class="flex w-full max-w-sm flex-col gap-6">
		@ui.Tabs(ui.TabsProps{ID: "tabs-basic", Value: "account"}) {
			@ui.TabsList(ui.TabsListProps{For: "tabs-basic", Label: "Account settings"}) {
				@ui.TabsTrigger(ui.TabsTriggerProps{For: "tabs-basic", Value: "account"}) {
					Account
				}
				@ui.TabsTrigger(ui.TabsTriggerProps{For: "tabs-basic", Value: "password"}) {
					Password
				}
			}
			@ui.TabsContent(ui.TabsContentProps{For: "tabs-basic", Value: "account", Selected: true}) {
				<div class="flex flex-col gap-6 rounded-xl border bg-card py-6 text-card-foreground shadow-sm">
					<div class="grid gap-1.5 px-6">
						<h3 class="leading-none font-semibold">Account</h3>
						<p class="text-sm text-muted-foreground">
							Make changes to your account here. Click save when you're done.
						</p>
					</div>
					<div class="grid gap-6 px-6">
						<div class="grid gap-3">
							@ui.Label(ui.LabelProps{For: "tabs-basic-name"}) {
								Name
							}
							@ui.Input(ui.InputProps{Control: ui.Control{ID: "tabs-basic-name", Name: "name"}})
						</div>
						<div class="grid gap-3">
							@ui.Label(ui.LabelProps{For: "tabs-basic-username"}) {
								Username
							}
							@ui.Input(ui.InputProps{Control: ui.Control{ID: "tabs-basic-username", Name: "username"}})
						</div>
					</div>
					<div class="flex items-center px-6">
						@ui.Button(ui.ButtonProps{}) {
							Save changes
						}
					</div>
				</div>
			}
			@ui.TabsContent(ui.TabsContentProps{For: "tabs-basic", Value: "password"}) {
				<div class="flex flex-col gap-6 rounded-xl border bg-card py-6 text-card-foreground shadow-sm">
					<div class="grid gap-1.5 px-6">
						<h3 class="leading-none font-semibold">Password</h3>
						<p class="text-sm text-muted-foreground">
							Change your password here. After saving, you'll be logged out.
						</p>
					</div>
					<div class="grid gap-6 px-6">
						<div class="grid gap-3">
							@ui.Label(ui.LabelProps{For: "tabs-basic-current"}) {
								Current password
							}
							@ui.Input(ui.InputProps{Control: ui.Control{ID: "tabs-basic-current", Name: "current"}, Type: "password"})
						</div>
						<div class="grid gap-3">
							@ui.Label(ui.LabelProps{For: "tabs-basic-new"}) {
								New password
							}
							@ui.Input(ui.InputProps{Control: ui.Control{ID: "tabs-basic-new", Name: "new"}, Type: "password"})
						</div>
					</div>
					<div class="flex items-center px-6">
						@ui.Button(ui.ButtonProps{}) {
							Save password
						}
					</div>
				</div>
			}
		}
	</div>
}
```

## Installation

```bash
mix moja_ui.add tabs
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

The list and each panel take `for` with the tabs' id. Mark the first open panel `selected`.

```heex
<.tabs id="settings" value="account">
  <.tabs_list for="settings" label="Settings">
    <.tabs_trigger for="settings" value="account">Account</.tabs_trigger>
  </.tabs_list>
  <.tabs_content for="settings" value="account" selected>Your account.</.tabs_content>
</.tabs>
```

## Composition

```text
tabs
├── tabs_list
│   └── tabs_trigger
└── tabs_content
```

## Tabs or navigation

Use `nav_tabs/1` when each tab is its own page with an address.

## Examples

### Line

A line under the open tab instead of a filled box.

```elixir
defmodule MyAppWeb.TabsLine do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Tabs

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.tabs id={"#{@id}-tabs"} value="all">
        <.tabs_list for={"#{@id}-tabs"} variant="line" label="Orders">
          <.tabs_trigger for={"#{@id}-tabs"} value="all">All</.tabs_trigger>
          <.tabs_trigger for={"#{@id}-tabs"} value="open">
            Open
          </.tabs_trigger>
          <.tabs_trigger for={"#{@id}-tabs"} value="done">
            Done
          </.tabs_trigger>
        </.tabs_list>
        <.tabs_content for={"#{@id}-tabs"} value="all" selected>
          <p class="py-4 text-sm">12 orders.</p>
        </.tabs_content>
        <.tabs_content for={"#{@id}-tabs"} value="open">
          <p class="py-4 text-sm">3 orders to pack.</p>
        </.tabs_content>
        <.tabs_content for={"#{@id}-tabs"} value="done">
          <p class="py-4 text-sm">9 orders delivered.</p>
        </.tabs_content>
      </.tabs>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ tabsLine() {
	<div id="example" class="w-full max-w-sm">
		@ui.Tabs(ui.TabsProps{ID: "example-tabs", Value: "all"}) {
			@ui.TabsList(ui.TabsListProps{For: "example-tabs", Variant: "line", Label: "Orders"}) {
				@ui.TabsTrigger(ui.TabsTriggerProps{For: "example-tabs", Value: "all"}) {
					All
				}
				@ui.TabsTrigger(ui.TabsTriggerProps{For: "example-tabs", Value: "open"}) {
					Open
				}
				@ui.TabsTrigger(ui.TabsTriggerProps{For: "example-tabs", Value: "done"}) {
					Done
				}
			}
			@ui.TabsContent(ui.TabsContentProps{For: "example-tabs", Value: "all", Selected: true}) {
				<p class="py-4 text-sm">12 orders.</p>
			}
			@ui.TabsContent(ui.TabsContentProps{For: "example-tabs", Value: "open"}) {
				<p class="py-4 text-sm">3 orders to pack.</p>
			}
			@ui.TabsContent(ui.TabsContentProps{For: "example-tabs", Value: "done"}) {
				<p class="py-4 text-sm">9 orders delivered.</p>
			}
		}
	</div>
}
```

### Vertical, manual activation

Tabs down the side.

```elixir
defmodule MyAppWeb.TabsVertical do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Tabs

  # Up and Down move focus; Enter or Space selects. Integrations is disabled.
  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-lg">
      <.tabs id="tabs-vertical" value="general" orientation="vertical" activation="manual">
        <.tabs_list for="tabs-vertical" label="Preferences">
          <.tabs_trigger for="tabs-vertical" value="general">
            General
          </.tabs_trigger>
          <.tabs_trigger for="tabs-vertical" value="security">
            Security
          </.tabs_trigger>
          <.tabs_trigger for="tabs-vertical" value="integrations" disabled>
            Integrations
          </.tabs_trigger>
        </.tabs_list>
        <.tabs_content for="tabs-vertical" value="general" class="text-sm" selected>
          Choose your language, time zone and the page you start on.
        </.tabs_content>
        <.tabs_content for="tabs-vertical" value="security" class="text-sm">
          Manage passkeys, signed-in sessions and recovery codes.
        </.tabs_content>
        <.tabs_content for="tabs-vertical" value="integrations" class="text-sm">
          Connect your calendar and chat apps.
        </.tabs_content>
      </.tabs>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ tabsVertical() {
	<div id="example" class="w-full max-w-lg">
		@ui.Tabs(ui.TabsProps{ID: "tabs-vertical", Value: "general", Orientation: "vertical", Activation: "manual"}) {
			@ui.TabsList(ui.TabsListProps{For: "tabs-vertical", Label: "Preferences"}) {
				@ui.TabsTrigger(ui.TabsTriggerProps{For: "tabs-vertical", Value: "general"}) {
					General
				}
				@ui.TabsTrigger(ui.TabsTriggerProps{For: "tabs-vertical", Value: "security"}) {
					Security
				}
				@ui.TabsTrigger(ui.TabsTriggerProps{For: "tabs-vertical", Value: "integrations", Disabled: true}) {
					Integrations
				}
			}
			@ui.TabsContent(ui.TabsContentProps{For: "tabs-vertical", Value: "general", Class: "text-sm", Selected: true}) {
				Choose your language, time zone and the page you start on.
			}
			@ui.TabsContent(ui.TabsContentProps{For: "tabs-vertical", Value: "security", Class: "text-sm"}) {
				Manage passkeys, signed-in sessions and recovery codes.
			}
			@ui.TabsContent(ui.TabsContentProps{For: "tabs-vertical", Value: "integrations", Class: "text-sm"}) {
				Connect your calendar and chat apps.
			}
		}
	</div>
}
```

### Icons

An icon before each tab name.

```elixir
defmodule MyAppWeb.TabsIcons do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Tabs

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.tabs id={"#{@id}-tabs"} value="calls">
        <.tabs_list for={"#{@id}-tabs"} label="Inbox">
          <.tabs_trigger for={"#{@id}-tabs"} value="calls">
            <.icon name="phone" />Calls
          </.tabs_trigger>
          <.tabs_trigger for={"#{@id}-tabs"} value="messages">
            <.icon name="mail" />Messages
          </.tabs_trigger>
        </.tabs_list>
        <.tabs_content for={"#{@id}-tabs"} value="calls" selected>
          <p class="py-4 text-sm">Two missed calls.</p>
        </.tabs_content>
        <.tabs_content for={"#{@id}-tabs"} value="messages">
          <p class="py-4 text-sm">No new messages.</p>
        </.tabs_content>
      </.tabs>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ tabsIcons() {
	<div id="example" class="w-full max-w-sm">
		@ui.Tabs(ui.TabsProps{ID: "example-tabs", Value: "calls"}) {
			@ui.TabsList(ui.TabsListProps{For: "example-tabs", Label: "Inbox"}) {
				@ui.TabsTrigger(ui.TabsTriggerProps{For: "example-tabs", Value: "calls"}) {
					@ui.Icon(ui.IconProps{Name: "phone"})
					Calls
				}
				@ui.TabsTrigger(ui.TabsTriggerProps{For: "example-tabs", Value: "messages"}) {
					@ui.Icon(ui.IconProps{Name: "mail"})
					Messages
				}
			}
			@ui.TabsContent(ui.TabsContentProps{For: "example-tabs", Value: "calls", Selected: true}) {
				<p class="py-4 text-sm">Two missed calls.</p>
			}
			@ui.TabsContent(ui.TabsContentProps{For: "example-tabs", Value: "messages"}) {
				<p class="py-4 text-sm">No new messages.</p>
			}
		}
	</div>
}
```

### Disabled

A tab that cannot be opened yet.

```elixir
defmodule MyAppWeb.TabsDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Tabs

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.tabs id={"#{@id}-tabs"} value="details">
        <.tabs_list for={"#{@id}-tabs"} label="Order steps">
          <.tabs_trigger for={"#{@id}-tabs"} value="details">
            Details
          </.tabs_trigger>
          <.tabs_trigger for={"#{@id}-tabs"} value="receipt" disabled>
            Receipt
          </.tabs_trigger>
        </.tabs_list>
        <.tabs_content for={"#{@id}-tabs"} value="details" selected>
          <p class="py-4 text-sm">The receipt opens after payment.</p>
        </.tabs_content>
        <.tabs_content for={"#{@id}-tabs"} value="receipt">
          <p class="py-4 text-sm">Receipt</p>
        </.tabs_content>
      </.tabs>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ tabsDisabled() {
	<div id="example" class="w-full max-w-sm">
		@ui.Tabs(ui.TabsProps{ID: "example-tabs", Value: "details"}) {
			@ui.TabsList(ui.TabsListProps{For: "example-tabs", Label: "Order steps"}) {
				@ui.TabsTrigger(ui.TabsTriggerProps{For: "example-tabs", Value: "details"}) {
					Details
				}
				@ui.TabsTrigger(ui.TabsTriggerProps{For: "example-tabs", Value: "receipt", Disabled: true}) {
					Receipt
				}
			}
			@ui.TabsContent(ui.TabsContentProps{For: "example-tabs", Value: "details", Selected: true}) {
				<p class="py-4 text-sm">The receipt opens after payment.</p>
			}
			@ui.TabsContent(ui.TabsContentProps{For: "example-tabs", Value: "receipt"}) {
				<p class="py-4 text-sm">Receipt</p>
			}
		}
	</div>
}
```

### Tab chosen by the server

The server knows which tab is open.

```elixir
defmodule MyAppWeb.TabsServerValue do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Tabs
  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, value: "overview", changes: 0)}

  @impl true
  def handle_event("set", %{"tab" => tab}, socket), do: {:noreply, assign(socket, :value, tab)}

  # on_change: the person's choice.
  def handle_event("changed", %{"value" => value}, socket) do
    {:noreply, assign(socket, value: value, changes: socket.assigns.changes + 1)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-4">
      <.tabs id="tabs-server" value={@value} on_change="changed" target={@myself}>
        <.tabs_list for="tabs-server" label="Report">
          <.tabs_trigger for="tabs-server" value="overview">
            Overview
          </.tabs_trigger>
          <.tabs_trigger for="tabs-server" value="analytics">
            Analytics
          </.tabs_trigger>
          <.tabs_trigger for="tabs-server" value="reports">
            Reports
          </.tabs_trigger>
        </.tabs_list>
        <.tabs_content
          :for={{value, text} <- panels()}
          for="tabs-server"
          value={value}
          selected={value == @value}
          class="rounded-xl border p-4 text-sm"
        >
          <p>{text}</p>
          <p id={"tabs-server-#{value}-tick"} class="text-muted-foreground">
            {gettext("Server updates: %{count}", count: @tick)}
          </p>
        </.tabs_content>
      </.tabs>
      <div class="flex flex-wrap gap-2">
        <.button
          id="tabs-server-set-reports"
          variant="outline"
          size="sm"
          phx-click="set"
          phx-value-tab="reports"
          phx-target={@myself}
        >
          Show reports
        </.button>
        <.button
          id="tabs-server-set-overview"
          variant="outline"
          size="sm"
          phx-click="set"
          phx-value-tab="overview"
          phx-target={@myself}
        >
          Show overview
        </.button>
      </div>
      <p class="text-sm text-muted-foreground">
        Value on the server:
        <span id="tabs-server-value" class="font-medium text-foreground">{@value}</span>
        <span id="tabs-server-changes" class="sr-only">{@changes}</span>
      </p>
    </div>
    """
  end

  defp panels do
    [
      {"overview", "Calls, visitors and sign-ups for the last 30 days."},
      {"analytics", "Where your visitors come from and what they read."},
      {"reports", "Monthly reports, ready to download."}
    ]
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openTabsServerValue() Example { return &tabsServerValue{value: "overview"} }

type tabsServerValue struct {
	count   int
	value   string
	changes int
}

func (t *tabsServerValue) tick(n int) { t.count = n }

func (t *tabsServerValue) handle(e *Event) {
	switch e.Name {
	case "set":
		t.value = e.get("tab")
	case "changed":
		t.value = e.get("value")
		t.changes++
	}
}

templ (t *tabsServerValue) view() {
	{{
		panels := []struct{ value, text string }{
			{"overview", "Calls, visitors and sign-ups for the last 30 days."},
			{"analytics", "Where your visitors come from and what they read."},
			{"reports", "Monthly reports, ready to download."},
		}
	}}
	<div id="example" class="flex w-full max-w-md flex-col gap-4">
		@ui.Tabs(ui.TabsProps{ID: "tabs-server", Value: t.value, OnChange: moja.Post("changed")}) {
			@ui.TabsList(ui.TabsListProps{For: "tabs-server", Label: "Report"}) {
				@ui.TabsTrigger(ui.TabsTriggerProps{For: "tabs-server", Value: "overview"}) {
					Overview
				}
				@ui.TabsTrigger(ui.TabsTriggerProps{For: "tabs-server", Value: "analytics"}) {
					Analytics
				}
				@ui.TabsTrigger(ui.TabsTriggerProps{For: "tabs-server", Value: "reports"}) {
					Reports
				}
			}
			for _, p := range panels {
				@ui.TabsContent(ui.TabsContentProps{
					For:      "tabs-server",
					Value:    p.value,
					Selected: p.value == t.value,
					Class:    "rounded-xl border p-4 text-sm",
				}) {
					<p>{ p.text }</p>
					<p id={ "tabs-server-" + p.value + "-tick" } class="text-muted-foreground">
						{ fmt.Sprintf("Server updates: %v", t.count) }
					</p>
				}
			}
		}
		<div class="flex flex-wrap gap-2">
			@ui.Button(ui.ButtonProps{
				ID:      "tabs-server-set-reports",
				Variant: "outline",
				Size:    "sm",
				Attrs:   moja.Attrs(moja.OnClick(moja.Post("set")), templ.Attributes{"phx-value-tab": "reports"}),
			}) {
				Show reports
			}
			@ui.Button(ui.ButtonProps{
				ID:      "tabs-server-set-overview",
				Variant: "outline",
				Size:    "sm",
				Attrs:   moja.Attrs(moja.OnClick(moja.Post("set")), templ.Attributes{"phx-value-tab": "overview"}),
			}) {
				Show overview
			}
		</div>
		<p class="text-sm text-muted-foreground">
			Value on the server:
			<span id="tabs-server-value" class="font-medium text-foreground">{ t.value }</span>
			<span id="tabs-server-changes" class="sr-only">{ strconv.Itoa(t.changes) }</span>
		</p>
	</div>
}
```

### Panels the server updates

A panel that keeps updating from the server.

```elixir
defmodule MyAppWeb.TabsLivePanel do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Tabs
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, params: %{"note" => ""}, errors: %{})}

  @impl true
  def handle_event("validate", %{"note" => params}, socket) do
    {:noreply, assign(socket, params: params, errors: validate(params))}
  end

  defp validate(%{"note" => note}) do
    if String.length(String.trim(note)) in 1..2,
      do: %{"note" => "A note needs at least 3 characters."},
      else: %{}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.tabs id="tabs-live" value="notes">
        <.tabs_list for="tabs-live" variant="line" label="Call">
          <.tabs_trigger for="tabs-live" value="notes">Notes</.tabs_trigger>
          <.tabs_trigger for="tabs-live" value="activity">
            Activity
          </.tabs_trigger>
        </.tabs_list>
        <.tabs_content for="tabs-live" value="notes" class="pt-2" selected>
          <p id="tabs-live-elapsed" class="mb-4 text-sm text-muted-foreground">
            {gettext("Call time: %{s} s", s: @tick)}
          </p>
          <form id="tabs-live-form" phx-change="validate" phx-target={@myself}>
            <.field
              :let={c}
              id="tabs-live-note"
              name="note[note]"
              value={@params["note"]}
              label="Note"
              errors={List.wrap(@errors["note"])}
            >
              <.input {c} autocomplete="off" />
            </.field>
          </form>
        </.tabs_content>
        <.tabs_content for="tabs-live" value="activity" class="pt-2">
          <ul id="tabs-live-rows" class="grid gap-1 text-sm">
            <li :for={n <- rows(@tick)} id={"tabs-live-row-#{n}"}>
              {gettext("Update %{n}", n: n)}
            </li>
          </ul>
        </.tabs_content>
      </.tabs>
    </div>
    """
  end

  defp rows(tick), do: Enum.to_list(tick..max(tick - 2, 0)//-1)
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"fmt"
	"strconv"
	"strings"
	"unicode/utf8"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openTabsLivePanel() Example { return &tabsLivePanel{} }

type tabsLivePanel struct {
	count int
	note  string
}

func (t *tabsLivePanel) tick(n int) { t.count = n }

func (t *tabsLivePanel) handle(e *Event) {
	if e.Name == "validate" {
		t.note = e.get("note[note]")
	}
}

func (t *tabsLivePanel) errors(ctx context.Context) []string {
	n := utf8.RuneCountInString(strings.TrimSpace(t.note))
	if n >= 1 && n <= 2 {
		return []string{"A note needs at least 3 characters."}
	}
	return nil
}

templ (t *tabsLivePanel) view() {
	{{ note := ui.FieldProps{ID: "tabs-live-note", Name: "note[note]", Value: t.note, Label: "Note", Errors: t.errors(ctx)} }}
	<div id="example" class="w-full max-w-md">
		@ui.Tabs(ui.TabsProps{ID: "tabs-live", Value: "notes"}) {
			@ui.TabsList(ui.TabsListProps{For: "tabs-live", Variant: "line", Label: "Call"}) {
				@ui.TabsTrigger(ui.TabsTriggerProps{For: "tabs-live", Value: "notes"}) {
					Notes
				}
				@ui.TabsTrigger(ui.TabsTriggerProps{For: "tabs-live", Value: "activity"}) {
					Activity
				}
			}
			@ui.TabsContent(ui.TabsContentProps{For: "tabs-live", Value: "notes", Class: "pt-2", Selected: true}) {
				<p id="tabs-live-elapsed" class="mb-4 text-sm text-muted-foreground">
					{ fmt.Sprintf("Call time: %v s", t.count) }
				</p>
				<form id="tabs-live-form" { moja.On("change", moja.Post("validate"))... }>
					@ui.Field(note) {
						@ui.Input(ui.InputProps{Control: note.Control(), Attrs: templ.Attributes{"autocomplete": "off"}})
					}
				</form>
			}
			@ui.TabsContent(ui.TabsContentProps{For: "tabs-live", Value: "activity", Class: "pt-2"}) {
				<ul id="tabs-live-rows" class="grid gap-1 text-sm">
					for _, n := range tabsLiveRows(t.count) {
						<li id={ "tabs-live-row-" + strconv.Itoa(n) }>
							{ fmt.Sprintf("Update %v", n) }
						</li>
					}
				</ul>
			}
		}
	</div>
}

func tabsLiveRows(tick int) []int {
	start := max(tick-2, 0)
	rows := make([]int, 0, tick-start+1)
	for n := tick; n >= start; n-- {
		rows = append(rows, n)
	}
	return rows
}
```

### Links that change the URL

Tab-shaped links for pages with their own address.

```elixir
defmodule MyAppWeb.TabsNav do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Tabs

  # Each link patches the URL (`?section=…`). The example route passes the
  # query to the example as `params`; the current link gets aria-current.
  @impl true
  def render(assigns) do
    assigns = assign(assigns, :section, section(assigns[:params]))

    ~H"""
    <div id={@id} class="flex flex-col gap-4">
      <.nav_tabs id="tabs-nav" label="Settings" value={@section}>
        <:item value="profile" patch="?section=profile">Profile</:item>
        <:item value="billing" patch="?section=billing">Billing</:item>
        <:item value="team" patch="?section=team">Team</:item>
      </.nav_tabs>
      <p id="tabs-nav-section" class="text-sm text-muted-foreground">
        {gettext("Section: %{name}", name: @section)}
      </p>
    </div>
    """
  end

  defp section(%{"section" => s}) when s in ~w(profile billing team), do: s
  defp section(_params), do: "profile"
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"
	"net/url"

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openTabsNav() Example { return &tabsNav{section: "profile"} }

type tabsNav struct{ section string }

func (t *tabsNav) params(query url.Values) {
	switch s := query.Get("section"); s {
	case "profile", "billing", "team":
		t.section = s
	default:
		t.section = "profile"
	}
}

templ (t *tabsNav) view() {
	<div id="example" class="flex flex-col gap-4">
		@ui.NavTabs(ui.NavTabsProps{
			ID:    "tabs-nav",
			Label: "Settings",
			Value: t.section,
			Items: []ui.NavTabsItem{
				{Value: "profile", Patch: "?section=profile", Label: "Profile"},
				{Value: "billing", Patch: "?section=billing", Label: "Billing"},
				{Value: "team", Patch: "?section=team", Label: "Team"},
			},
		})
		<p id="tabs-nav-section" class="text-sm text-muted-foreground">
			{ fmt.Sprintf("Section: %v", t.section) }
		</p>
	</div>
}
```

### Right to left

The first tab is on the right and arrow keys follow.

```elixir
defmodule MyAppWeb.TabsRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Tabs

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="w-full max-w-sm">
      <.tabs id={"#{@id}-tabs"} value="one">
        <.tabs_list for={"#{@id}-tabs"} label="الطلبات">
          <.tabs_trigger for={"#{@id}-tabs"} value="one">{"الكل"}</.tabs_trigger>
          <.tabs_trigger for={"#{@id}-tabs"} value="two">{"مفتوحة"}</.tabs_trigger>
        </.tabs_list>
        <.tabs_content for={"#{@id}-tabs"} value="one" selected>
          <p class="py-4 text-sm">{"كل الطلبات."}</p>
        </.tabs_content>
        <.tabs_content for={"#{@id}-tabs"} value="two">
          <p class="py-4 text-sm">{"الطلبات المفتوحة."}</p>
        </.tabs_content>
      </.tabs>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ tabsRTL() {
	<div id="example" dir="rtl" lang="ar" class="w-full max-w-sm">
		@ui.Tabs(ui.TabsProps{ID: "example-tabs", Value: "one"}) {
			@ui.TabsList(ui.TabsListProps{For: "example-tabs", Label: "الطلبات"}) {
				@ui.TabsTrigger(ui.TabsTriggerProps{For: "example-tabs", Value: "one"}) {
					الكل
				}
				@ui.TabsTrigger(ui.TabsTriggerProps{For: "example-tabs", Value: "two"}) {
					مفتوحة
				}
			}
			@ui.TabsContent(ui.TabsContentProps{For: "example-tabs", Value: "one", Selected: true}) {
				<p class="py-4 text-sm">كل الطلبات.</p>
			}
			@ui.TabsContent(ui.TabsContentProps{For: "example-tabs", Value: "two"}) {
				<p class="py-4 text-sm">الطلبات المفتوحة.</p>
			}
		}
	</div>
}
```

## About

Built on UI SDK's tabs (`import "moja_ui/tabs"`). The panels stay live, so
forms, streams and server updates inside them keep working.

    <.tabs id="account-tabs" value={@tab} on_change="tab">
      <.tabs_list for="account-tabs" label="Account settings">
        <.tabs_trigger for="account-tabs" value="account">Account</.tabs_trigger>
        <.tabs_trigger for="account-tabs" value="password">Password</.tabs_trigger>
      </.tabs_list>
      <.tabs_content for="account-tabs" value="account">…</.tabs_content>
      <.tabs_content for="account-tabs" value="password">…</.tabs_content>
    </.tabs>

Every part takes `for`, the `id` of its `tabs`. Function components share no
context, and UI SDK needs a stable server-rendered `id` on every part, so each
part derives its own from it: `account-tabs-list`,
`account-tabs-trigger-account`, `account-tabs-trigger-account-button`,
`account-tabs-content-account`. A trigger and its panel share one `value`,
which also goes into those ids, so keep values to letters, digits, `-` and
`_` (anything else becomes `-`).

### The selected tab

- The server owns `value`. Changing it selects that tab without an event
  coming back (`pushCount` stays the same).
- When the person selects a tab (a click, or an arrow key with automatic
  activation), `on_change` receives `%{"id" => "account-tabs", "value" => "password"}`,
  so the server's state can follow. Without `on_change` the server is not
  told, and the selection lives in the browser.
- `activation="manual"` moves focus with the arrow keys and selects on
  `Enter` or `Space`, for panels that are slow to show.
- Before the LiveView has connected, UI SDK's elements are not defined yet:
  the triggers show no selection and every panel is hidden, except one with
  `selected`: set it on the panel of `value`, so that it does not come late.

### Links that look like tabs

A row of links that change the URL (`patch` or `navigate`) is navigation, not
a tab list: each link loads its own page. Use `nav_tabs/1` for it. It
renders a `<nav>` with plain links in the same shape, marks the current one
with `aria-current="page"`, and is reached with `Tab` like any other link.

## API Reference

### `<.tabs>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | The tabs' id. Every part takes it as `for` and derives its own id from it. |
| `value` | `any` | `nil` | The selected tab's `value` (a string or an atom). The server owns it; changing it selects that tab and sends no event back. `nil` selects the first enabled tab. |
| `on_change` | `any` | `nil` | Event name or `%JS{}`, sent when the person selects a tab: `%{"id" => id, "value" => value}`. |
| `target` | `any` | `nil` | `phx-target` for `on_change`. |
| `orientation` | `"horizontal" \| "vertical"` | `"horizontal"` | Which arrow keys move between the tabs, and the layout: a row above the panels, or a column beside them. |
| `activation` | `"automatic" \| "manual"` | `"automatic"` | `automatic` selects a tab as the arrow keys reach it. `manual` waits for `Enter` or `Space`. |
| `class` | `any` | `nil` | Merged onto the tabs element, which lays out the list and panels. |
| `rest` | `global` | `—` | Spread on the wrapper, which is `display: contents`. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | One `tabs_list` and the `tabs_content` panels. |

### `<.tabs_list>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `tabs` this part belongs to. |
| `label` | `string` | `nil` | The tab list's name for assistive technology (`aria-label`). Give one when the page has no heading that names the tabs. |
| `variant` | `"default" \| "line"` | `"default"` | `default`: the selected tab sits raised on a muted track. `line`: an underline marks it. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The `tabs_trigger` parts. |

### `<.tabs_trigger>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `tabs` this part belongs to. |
| `value` (Required) | `any` | `—` | Pairs the tab with the `tabs_content` of the same value (a string or an atom). |
| `disabled` | `boolean` | `false` | The tab cannot be selected. It stays reachable with the arrow keys, as APG asks. |
| `class` | `any` | `nil` | Merged onto the tab's button. |
| `rest` | `global` | `—` | Spread on the tab's button. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The tab's text, with an optional icon. |

### `<.tabs_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `tabs` this part belongs to. |
| `value` (Required) | `any` | `—` | The `value` of the `tabs_trigger` this panel belongs to. |
| `selected` | `boolean` | `false` | Shows the panel before the script has come. Set it on the panel of the tabs' `value`; once connected, `value` alone decides. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.nav_tabs>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `label` (Required) | `string` | `—` | The navigation's name for assistive technology (`aria-label` on the `<nav>`). |
| `value` | `any` | `nil` | The `value` of the current item, which gets `aria-current="page"`. |
| `variant` | `"default" \| "line"` | `"default"` | As on `tabs_list`. |
| `class` | `any` | `nil` | Merged onto the row of links. |
| `rest` | `global` | `—` | Spread on the `<nav>`. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `item` (Required) | `value`, `navigate`, `patch`, `href`, `class` | One link. |

## API Reference (Go)

### `ui.Tabs`

`Tabs(p TabsProps)`

Tabs is the root container for a tab list and its panels.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Value` | `string` |  |
| `OnChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Orientation` | `string` | horizontal (the default) or vertical. |
| `Activation` | `string` | automatic (the default) or manual. |
| `Class` | `string` | Class is merged onto <ui-tabs>; Attrs are spread on the wrapper. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.TabsList`

`TabsList(p TabsListProps)`

TabsList holds the TabsTrigger buttons.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `id` of the `tabs` this part belongs to. |
| `Label` | `string` | The tab list's name for assistive technology (`aria-label`). Give one when the page has no heading that names the tabs. |
| `Variant` | `string` | default or line. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.TabsTrigger`

`TabsTrigger(p TabsTriggerProps)`

TabsTrigger is a tab button paired with a TabsContent of the same Value.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `id` of the `tabs` this part belongs to. |
| `Value` | `string` |  |
| `Disabled` | `bool` | The tab cannot be selected. It stays reachable with the arrow keys, as APG asks. |
| `Class` | `string` | Merged onto the tab's button. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.TabsContent`

`TabsContent(p TabsContentProps)`

TabsContent is the panel for the tab with the same Value.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `id` of the `tabs` this part belongs to. |
| `Value` | `string` |  |
| `Selected` | `bool` | Selected shows the panel before the script connects. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.NavTabs`

`NavTabs(p NavTabsProps)`

NavTabs renders a <nav> of links in the shape of a tab list.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Label` | `string` | The navigation's name for assistive technology (`aria-label` on the `<nav>`). |
| `Value` | `string` | The `value` of the current item, which gets `aria-current="page"`. |
| `Variant` | `string` |  |
| `Items` | `[]NavTabsItem` |  |
| `Class` | `string` | Merged onto the row of links. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.NavTabsItem`

NavTabsItem is one link in NavTabs.

| Field | Type | Description |
| --- | --- | --- |
| `Value` | `string` |  |
| `Href` | `string` | Where it leads. |
| `Patch` | `string` |  |
| `Label` | `string` |  |
| `Content` | `templ.Component` |  |
| `Class` | `string` | More classes. They win over its own. |

## Keyboard

Pattern: Tabs

| Key | Action |
| --- | --- |
| `Tab` | Moves focus into the tab list, onto the selected tab; from there, into the selected panel |
| `ArrowRight`, `ArrowLeft` | Move focus to the next or previous tab and select it (horizontal tabs). Focus wraps at both ends |
| `ArrowDown`, `ArrowUp` | Move focus to the next or previous tab and select it (vertical tabs) |
| `Home`, `End` | Move focus to the first or last tab and select it |
| `Enter`, `Space` | Select the focused tab (with `activation="manual"`) |
