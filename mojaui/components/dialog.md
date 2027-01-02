# Dialog

A window over the page for a focused task, such as a short form, that keeps its content live while it is open.

```elixir
defmodule MyAppWeb.DialogBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Dialog
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label

  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.dialog id="dialog-basic">
        <.dialog_trigger for="dialog-basic" variant="outline">
          Edit profile
        </.dialog_trigger>
        <.dialog_content for="dialog-basic" class="sm:max-w-[425px]">
          <.dialog_header>
            <.dialog_title for="dialog-basic">Edit profile</.dialog_title>
            <.dialog_description for="dialog-basic">
              Make changes to your profile here. Click save when you're done.
            </.dialog_description>
          </.dialog_header>
          <div class="grid gap-4">
            <div class="grid gap-3">
              <.label for="dialog-basic-name">Name</.label>
              <.input
                id="dialog-basic-name"
                name="name"
                placeholder="Your name"
              />
            </div>
            <div class="grid gap-3">
              <.label for="dialog-basic-username">Username</.label>
              <.input
                id="dialog-basic-username"
                name="username"
                placeholder="Your username"
              />
            </div>
          </div>
          <.dialog_footer>
            <.dialog_close for="dialog-basic">
              <.button variant="outline">Cancel</.button>
            </.dialog_close>
            <.button type="submit">Save changes</.button>
          </.dialog_footer>
        </.dialog_content>
      </.dialog>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ dialogBasic() {
	<div id="example">
		@ui.Dialog(ui.DialogProps{ID: "dialog-basic"}) {
			@ui.DialogTrigger(ui.DialogTriggerProps{For: "dialog-basic", Variant: "outline"}) {
				Edit profile
			}
			@ui.DialogContent(ui.DialogContentProps{For: "dialog-basic", Class: "sm:max-w-[425px]"}) {
				@ui.DialogHeader(ui.PartProps{}) {
					@ui.DialogTitle(ui.DialogPartProps{For: "dialog-basic"}) {
						Edit profile
					}
					@ui.DialogDescription(ui.DialogPartProps{For: "dialog-basic"}) {
						Make changes to your profile here. Click save when you're done.
					}
				}
				<div class="grid gap-4">
					<div class="grid gap-3">
						@ui.Label(ui.LabelProps{For: "dialog-basic-name"}) {
							Name
						}
						@ui.Input(ui.InputProps{
							Control: ui.Control{ID: "dialog-basic-name", Name: "name"},
							Attrs:   templ.Attributes{"placeholder": "Your name"},
						})
					</div>
					<div class="grid gap-3">
						@ui.Label(ui.LabelProps{For: "dialog-basic-username"}) {
							Username
						}
						@ui.Input(ui.InputProps{
							Control: ui.Control{ID: "dialog-basic-username", Name: "username"},
							Attrs:   templ.Attributes{"placeholder": "Your username"},
						})
					</div>
				</div>
				@ui.DialogFooter(ui.PartProps{}) {
					@ui.DialogClose(ui.DialogPartProps{For: "dialog-basic"}) {
						@ui.Button(ui.ButtonProps{Variant: "outline"}) {
							Cancel
						}
					}
					@ui.Button(ui.ButtonProps{Type: "submit"}) {
						Save changes
					}
				}
			}
		}
	</div>
}
```

## Installation

```bash
mix moja_ui.add dialog
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.dialog id="rename">
  <.dialog_trigger for="rename" variant="outline">Rename</.dialog_trigger>
  <.dialog_content for="rename">
    <.dialog_header>
      <.dialog_title for="rename">Rename the file</.dialog_title>
      <.dialog_description for="rename">The link stays the same.</.dialog_description>
    </.dialog_header>
  </.dialog_content>
</.dialog>
```

The server can own `open`, with `on_open_change`.

## Composition

```text
dialog
├─ dialog_trigger
└─ dialog_content
   ├─ dialog_header
   │  ├─ dialog_title
   │  └─ dialog_description
   └─ dialog_footer
      └─ dialog_close
```

## Accessibility

Focus is kept inside and returns to the trigger. A `dialog_title` is required.

## Dialog, drawer or sheet

A `dialog` sits in the middle, a `drawer` rises from the bottom and a `sheet` slides from a side.

## Examples

### A live form

The server validates the form and closes the dialog when it saves.

```elixir
defmodule MyAppWeb.DialogForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Dialog
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  def mount(socket) do
    {:ok,
     assign(socket,
       tick: 0,
       open: false,
       saved: nil,
       params: %{"name" => "", "email" => ""},
       errors: %{}
     )}
  end

  def handle_event("open-change", %{"open" => open}, socket) do
    {:noreply, assign(socket, :open, open)}
  end

  def handle_event("validate", %{"profile" => params}, socket) do
    # LiveView marks a field nobody has touched yet with `_unused_`, also when it
    # sends the form back after a lost connection. Its error waits.
    errors = Map.reject(validate(params), fn {field, _} -> params["_unused_" <> field] end)
    {:noreply, assign(socket, params: params, errors: errors)}
  end

  def handle_event("save", %{"profile" => params}, socket) do
    case validate(params) do
      errors when errors == %{} ->
        {:noreply, assign(socket, open: false, saved: params["name"], errors: %{})}

      errors ->
        {:noreply, assign(socket, params: params, errors: errors)}
    end
  end

  defp validate(params) do
    name = String.trim(params["name"] || "")
    email = String.trim(params["email"] || "")

    %{}
    |> then(fn e ->
      if String.length(name) < 2,
        do: Map.put(e, "name", "Name must be at least 2 characters."),
        else: e
    end)
    |> then(fn e ->
      if email != "" and not String.contains?(email, "@"),
        do: Map.put(e, "email", "Enter a valid email address."),
        else: e
    end)
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-3">
      <.dialog id="dialog-form" open={@open} on_open_change="open-change" target={@myself}>
        <.dialog_trigger for="dialog-form" variant="outline">
          Invite a member
        </.dialog_trigger>
        <.dialog_content for="dialog-form">
          <.dialog_header>
            <.dialog_title for="dialog-form">Invite a member</.dialog_title>
            <.dialog_description for="dialog-form">
              The form is checked as you type.
            </.dialog_description>
          </.dialog_header>
          <form
            id="dialog-form-form"
            class="grid gap-4"
            phx-change="validate"
            phx-submit="save"
            phx-target={@myself}
          >
            <.field
              :let={c}
              id="dialog-form-name"
              name="profile[name]"
              value={@params["name"]}
              label="Name"
              errors={List.wrap(@errors["name"])}
            >
              <.input {c} autocomplete="off" />
            </.field>
            <.field
              :let={c}
              id="dialog-form-email"
              name="profile[email]"
              value={@params["email"]}
              label="Email"
              errors={List.wrap(@errors["email"])}
            >
              <.input {c} type="email" autocomplete="off" />
            </.field>
            <p id="dialog-form-tick" class="text-xs text-muted-foreground">
              {gettext("Server updates: %{count}", count: @tick)}
            </p>
          </form>
          <.dialog_footer>
            <.dialog_close for="dialog-form">
              <.button variant="outline">Cancel</.button>
            </.dialog_close>
            <.button type="submit" form="dialog-form-form">Send invite</.button>
          </.dialog_footer>
        </.dialog_content>
      </.dialog>
      <p id="dialog-form-state" class="text-sm text-muted-foreground">
        {if @open,
          do: "The server sees the dialog open.",
          else: "The server sees the dialog closed."}
      </p>
      <p :if={@saved} id="dialog-form-saved" class="text-sm">
        {gettext("Invited %{name}.", name: @saved)}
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
	"context"
	"fmt"
	"net/url"
	"strings"
	"unicode/utf8"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDialogForm() Example { return &dialogForm{} }

type dialogForm struct {
	open        bool
	name, email string
	saved       string
	form        url.Values // of the last check or save
	count       int
}

func (d *dialogForm) tick(n int) { d.count = n }

func (d *dialogForm) handle(e *Event) {
	switch e.Name {
	case "open-change":
		d.open = e.get("open") == "true"
		return
	case "save":
		d.name, d.email, d.form = e.get("profile[name]"), e.get("profile[email]"), e.Form
		if len(d.errors(e.ctx)) == 0 {
			d.open, d.saved, d.form = false, d.name, nil
		}
	case "validate":
		d.name, d.email, d.form = e.get("profile[name]"), e.get("profile[email]"), e.Form
	}
}

func (d *dialogForm) errors(ctx context.Context) map[string][]string {
	errs := map[string][]string{}
	name, email := strings.TrimSpace(d.name), strings.TrimSpace(d.email)
	if moja.Used(d.form, "profile[name]") && utf8.RuneCountInString(name) < 2 {
		errs["name"] = []string{"Name must be at least 2 characters."}
	}
	if moja.Used(d.form, "profile[email]") && email != "" && !strings.Contains(email, "@") {
		errs["email"] = []string{"Enter a valid email address."}
	}
	return errs
}

templ (d *dialogForm) view() {
	{{ errs := d.errors(ctx) }}
	{{ name := ui.FieldProps{ID: "dialog-form-name", Name: "profile[name]", Value: d.name, Label: "Name", Errors: errs["name"]} }}
	{{ email := ui.FieldProps{ID: "dialog-form-email", Name: "profile[email]", Value: d.email, Label: "Email", Errors: errs["email"]} }}
	<div id="example" class="flex flex-col items-start gap-3">
		@ui.Dialog(ui.DialogProps{ID: "dialog-form", Open: d.open, OnOpenChange: moja.Post("open-change")}) {
			@ui.DialogTrigger(ui.DialogTriggerProps{For: "dialog-form", Variant: "outline"}) {
				Invite a member
			}
			@ui.DialogContent(ui.DialogContentProps{For: "dialog-form"}) {
				@ui.DialogHeader(ui.PartProps{}) {
					@ui.DialogTitle(ui.DialogPartProps{For: "dialog-form"}) {
						Invite a member
					}
					@ui.DialogDescription(ui.DialogPartProps{For: "dialog-form"}) {
						The form is checked as you type.
					}
				}
				<form
					id="dialog-form-form"
					class="grid gap-4"
					{ moja.On("change", moja.Post("validate"))... }
					{ moja.On("submit", moja.Post("save"))... }
				>
					@ui.Field(name) {
						@ui.Input(ui.InputProps{Control: name.Control(), Attrs: templ.Attributes{"autocomplete": "off"}})
					}
					@ui.Field(email) {
						@ui.Input(ui.InputProps{Control: email.Control(), Type: "email", Attrs: templ.Attributes{"autocomplete": "off"}})
					}
					<p id="dialog-form-tick" class="text-xs text-muted-foreground">
						{ fmt.Sprintf("Server updates: %v", d.count) }
					</p>
				</form>
				@ui.DialogFooter(ui.PartProps{}) {
					@ui.DialogClose(ui.DialogPartProps{For: "dialog-form"}) {
						@ui.Button(ui.ButtonProps{Variant: "outline"}) {
							Cancel
						}
					}
					@ui.Button(ui.ButtonProps{Type: "submit", Attrs: templ.Attributes{"form": "dialog-form-form"}}) {
						Send invite
					}
				}
			}
		}
		<p id="dialog-form-state" class="text-sm text-muted-foreground">
			@seen(d.open)
		</p>
		if d.saved != "" {
			<p id="dialog-form-saved" class="text-sm">
				{ fmt.Sprintf("Invited %v.", d.saved) }
			</p>
		}
	</div>
}

templ seen(open bool) {
	if open {
		The server sees the dialog open.
	} else {
		The server sees the dialog closed.
	}
}
```

### Your own close button

The corner button is turned off and a button in the footer closes it.

```elixir
defmodule MyAppWeb.DialogCustomClose do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Dialog
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Input

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.dialog id="dialog-custom-close">
        <.dialog_trigger for="dialog-custom-close" variant="outline">
          Share link
        </.dialog_trigger>
        <.dialog_content for="dialog-custom-close" show_close={false} class="sm:max-w-md">
          <.dialog_header>
            <.dialog_title for="dialog-custom-close">
              Share link
            </.dialog_title>
            <.dialog_description for="dialog-custom-close">
              Anyone with the link can view.
            </.dialog_description>
          </.dialog_header>
          <.input
            readonly
            value="https://example.com/r/7Q2K"
            aria-label="Link"
          />
          <.dialog_footer class="sm:justify-start">
            <.dialog_close for="dialog-custom-close">
              <.button variant="secondary">Close</.button>
            </.dialog_close>
          </.dialog_footer>
        </.dialog_content>
      </.dialog>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ dialogCustomClose() {
	<div id="example" class="p-6">
		@ui.Dialog(ui.DialogProps{ID: "dialog-custom-close"}) {
			@ui.DialogTrigger(ui.DialogTriggerProps{For: "dialog-custom-close", Variant: "outline"}) {
				Share link
			}
			@ui.DialogContent(ui.DialogContentProps{For: "dialog-custom-close", HideClose: true, Class: "sm:max-w-md"}) {
				@ui.DialogHeader(ui.PartProps{}) {
					@ui.DialogTitle(ui.DialogPartProps{For: "dialog-custom-close"}) {
						Share link
					}
					@ui.DialogDescription(ui.DialogPartProps{For: "dialog-custom-close"}) {
						Anyone with the link can view.
					}
				}
				@ui.Input(ui.InputProps{
					Control: ui.Control{Value: "https://example.com/r/7Q2K"},
					Attrs: templ.Attributes{
						"readonly":   true,
						"aria-label": "Link",
					},
				})
				@ui.DialogFooter(ui.PartProps{Class: "sm:justify-start"}) {
					@ui.DialogClose(ui.DialogPartProps{For: "dialog-custom-close"}) {
						@ui.Button(ui.ButtonProps{Variant: "secondary"}) {
							Close
						}
					}
				}
			}
		}
	</div>
}
```

### No close button

Without the corner button, Escape and the overlay still close it.

```elixir
defmodule MyAppWeb.DialogNoClose do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Dialog

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.dialog id="dialog-no-close">
        <.dialog_trigger for="dialog-no-close" variant="outline">
          What changed
        </.dialog_trigger>
        <.dialog_content for="dialog-no-close" show_close={false}>
          <.dialog_header>
            <.dialog_title for="dialog-no-close">
              What changed
            </.dialog_title>
            <.dialog_description for="dialog-no-close">
              Calls can now be moved to a colleague with one press.
            </.dialog_description>
          </.dialog_header>
        </.dialog_content>
      </.dialog>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ dialogNoClose() {
	<div id="example" class="p-6">
		@ui.Dialog(ui.DialogProps{ID: "dialog-no-close"}) {
			@ui.DialogTrigger(ui.DialogTriggerProps{For: "dialog-no-close", Variant: "outline"}) {
				What changed
			}
			@ui.DialogContent(ui.DialogContentProps{For: "dialog-no-close", HideClose: true}) {
				@ui.DialogHeader(ui.PartProps{}) {
					@ui.DialogTitle(ui.DialogPartProps{For: "dialog-no-close"}) {
						What changed
					}
					@ui.DialogDescription(ui.DialogPartProps{For: "dialog-no-close"}) {
						Calls can now be moved to a colleague with one press.
					}
				}
			}
		}
	</div>
}
```

### Sticky footer

The body scrolls while the actions stay in view.

```elixir
defmodule MyAppWeb.DialogStickyFooter do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Dialog
  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.dialog id="dialog-sticky-footer">
        <.dialog_trigger for="dialog-sticky-footer" variant="outline">
          Terms of service
        </.dialog_trigger>
        <.dialog_content for="dialog-sticky-footer">
          <.dialog_header>
            <.dialog_title for="dialog-sticky-footer">
              Terms of service
            </.dialog_title>
            <.dialog_description for="dialog-sticky-footer">
              Read them before you continue.
            </.dialog_description>
          </.dialog_header>
          <div
            class="max-h-60 overflow-y-auto text-sm"
            tabindex="0"
            role="region"
            aria-label="Terms"
          >
            <p :for={n <- 1..8} class="mb-3">
              {gettext("Clause %{n}. Your data stays yours, and you may export or delete it at any time.",
                n: n
              )}
            </p>
          </div>
          <.dialog_footer>
            <.dialog_close for="dialog-sticky-footer">
              <.button variant="outline">Decline</.button>
            </.dialog_close>
            <.dialog_close for="dialog-sticky-footer" id="dialog-sticky-footer-close-2">
              <.button>Accept</.button>
            </.dialog_close>
          </.dialog_footer>
        </.dialog_content>
      </.dialog>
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

templ dialogStickyFooter() {
	<div id="example" class="p-6">
		@ui.Dialog(ui.DialogProps{ID: "dialog-sticky-footer"}) {
			@ui.DialogTrigger(ui.DialogTriggerProps{For: "dialog-sticky-footer", Variant: "outline"}) {
				Terms of service
			}
			@ui.DialogContent(ui.DialogContentProps{For: "dialog-sticky-footer"}) {
				@ui.DialogHeader(ui.PartProps{}) {
					@ui.DialogTitle(ui.DialogPartProps{For: "dialog-sticky-footer"}) {
						Terms of service
					}
					@ui.DialogDescription(ui.DialogPartProps{For: "dialog-sticky-footer"}) {
						Read them before you continue.
					}
				}
				<div
					class="max-h-60 overflow-y-auto text-sm"
					tabindex="0"
					role="region"
					aria-label="Terms"
				>
					for n := 1; n <= 8; n++ {
						<p class="mb-3">
							{ fmt.Sprintf("Clause %v. Your data stays yours, and you may export or delete it at any time.", n) }
						</p>
					}
				</div>
				@ui.DialogFooter(ui.PartProps{}) {
					@ui.DialogClose(ui.DialogPartProps{For: "dialog-sticky-footer"}) {
						@ui.Button(ui.ButtonProps{Variant: "outline"}) {
							Decline
						}
					}
					@ui.DialogClose(ui.DialogPartProps{For: "dialog-sticky-footer", ID: "dialog-sticky-footer-close-2"}) {
						@ui.Button(ui.ButtonProps{}) {
							Accept
						}
					}
				}
			}
		}
	</div>
}
```

### Long content

A long body scrolls inside the dialog.

```elixir
defmodule MyAppWeb.DialogScroll do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Dialog
  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    assigns = assign(assigns, :sections, 1..12)

    ~H"""
    <div id={@id}>
      <.dialog id="dialog-scroll">
        <.dialog_trigger for="dialog-scroll" variant="outline">
          Read the terms
        </.dialog_trigger>
        <.dialog_content for="dialog-scroll">
          <.dialog_header>
            <.dialog_title for="dialog-scroll">Terms of use</.dialog_title>
            <.dialog_description for="dialog-scroll">
              The text scrolls; the title and the buttons stay.
            </.dialog_description>
          </.dialog_header>
          <div
            id="dialog-scroll-body"
            tabindex="0"
            class="-mx-6 max-h-[50vh] overflow-y-auto px-6"
          >
            <section :for={n <- @sections} class="mb-4">
              <h3 class="mb-1 text-sm font-medium">
                {gettext("Section %{number}", number: n)}
              </h3>
              <p class="text-sm leading-relaxed text-muted-foreground">
                Keep your account details correct and up to date. Tell us at once if someone else uses your account. We keep a record of changes so that you can see who did what and when.
              </p>
            </section>
          </div>
          <.dialog_footer>
            <.dialog_close for="dialog-scroll">
              <.button variant="outline">Decline</.button>
            </.dialog_close>
            <.dialog_close for="dialog-scroll" id="dialog-scroll-accept">
              <.button>Accept</.button>
            </.dialog_close>
          </.dialog_footer>
        </.dialog_content>
      </.dialog>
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

templ dialogScroll() {
	<div id="example">
		@ui.Dialog(ui.DialogProps{ID: "dialog-scroll"}) {
			@ui.DialogTrigger(ui.DialogTriggerProps{For: "dialog-scroll", Variant: "outline"}) {
				Read the terms
			}
			@ui.DialogContent(ui.DialogContentProps{For: "dialog-scroll"}) {
				@ui.DialogHeader(ui.PartProps{}) {
					@ui.DialogTitle(ui.DialogPartProps{For: "dialog-scroll"}) {
						Terms of use
					}
					@ui.DialogDescription(ui.DialogPartProps{For: "dialog-scroll"}) {
						The text scrolls; the title and the buttons stay.
					}
				}
				<div id="dialog-scroll-body" tabindex="0" class="-mx-6 max-h-[50vh] overflow-y-auto px-6">
					for n := range 12 {
						<section class="mb-4">
							<h3 class="mb-1 text-sm font-medium">{ fmt.Sprintf("Section %v", n+1) }</h3>
							<p class="text-sm leading-relaxed text-muted-foreground">
								Keep your account details correct and up to date. Tell us at once if someone else uses your account. We keep a record of changes so that you can see who did what and when.
							</p>
						</section>
					}
				</div>
				@ui.DialogFooter(ui.PartProps{}) {
					@ui.DialogClose(ui.DialogPartProps{For: "dialog-scroll"}) {
						@ui.Button(ui.ButtonProps{Variant: "outline"}) {
							Decline
						}
					}
					@ui.DialogClose(ui.DialogPartProps{For: "dialog-scroll", ID: "dialog-scroll-accept"}) {
						@ui.Button(ui.ButtonProps{}) {
							Accept
						}
					}
				}
			}
		}
	</div>
}
```

### Opened by the server

The server opens and closes it with open.

```elixir
defmodule MyAppWeb.DialogServerOpen do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Dialog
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
          id="dialog-server-open"
          variant="outline"
          phx-click="server-open"
          phx-target={@myself}
        >
          Open from the server
        </.button>
        <.button
          id="dialog-server-open-client"
          variant="ghost"
          phx-click={MojaUI.JS.open("#dialog-server")}
        >
          Open in the browser
        </.button>
      </div>
      <.dialog id="dialog-server" open={@open} on_open_change="open-change" target={@myself}>
        <.dialog_trigger for="dialog-server" variant="outline">
          Open
        </.dialog_trigger>
        <.dialog_content for="dialog-server">
          <.dialog_header>
            <.dialog_title for="dialog-server">
              Opened by the server
            </.dialog_title>
            <.dialog_description for="dialog-server">
              {gettext("Server updates: %{count}", count: @tick)}
            </.dialog_description>
          </.dialog_header>
          <.dialog_footer>
            <.button
              id="dialog-server-close"
              variant="outline"
              phx-click="server-close"
              phx-target={@myself}
            >
              Close from the server
            </.button>
            <.button id="dialog-server-close-client" phx-click={MojaUI.JS.close("#dialog-server")}>
              Close in the browser
            </.button>
          </.dialog_footer>
        </.dialog_content>
      </.dialog>
      <p id="dialog-server-state" class="text-sm text-muted-foreground">
        {if @open,
          do: "The server sees the dialog open.",
          else: "The server sees the dialog closed."}
      </p>
      <p id="dialog-server-closes" class="text-sm text-muted-foreground">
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

func openDialogServerOpen() Example { return &dialogServer{} }

type dialogServer struct {
	open          bool
	closes, count int
}

func (d *dialogServer) tick(n int) { d.count = n }

func (d *dialogServer) handle(e *Event) {
	switch e.Name {
	case "server-open":
		d.open = true
	case "server-close":
		d.open = false
	case "open-change":
		d.open = e.get("open") == "true"
		if !d.open {
			d.closes++
		}
	}
}

templ (d *dialogServer) view() {
	<div id="example" class="flex flex-col items-start gap-3">
		<div class="flex flex-wrap gap-2">
			@ui.Button(ui.ButtonProps{ID: "dialog-server-open", Variant: "outline", Attrs: moja.OnClick(moja.Post("server-open"))}) {
				Open from the server
			}
			@ui.Button(ui.ButtonProps{ID: "dialog-server-open-client", Variant: "ghost", Attrs: moja.OnClick(moja.Open("dialog-server"))}) {
				Open in the browser
			}
		</div>
		@ui.Dialog(ui.DialogProps{ID: "dialog-server", Open: d.open, OnOpenChange: moja.Post("open-change")}) {
			@ui.DialogTrigger(ui.DialogTriggerProps{For: "dialog-server", Variant: "outline"}) {
				Open
			}
			@ui.DialogContent(ui.DialogContentProps{For: "dialog-server"}) {
				@ui.DialogHeader(ui.PartProps{}) {
					@ui.DialogTitle(ui.DialogPartProps{For: "dialog-server"}) {
						Opened by the server
					}
					@ui.DialogDescription(ui.DialogPartProps{For: "dialog-server"}) {
						{ fmt.Sprintf("Server updates: %v", d.count) }
					}
				}
				@ui.DialogFooter(ui.PartProps{}) {
					@ui.Button(ui.ButtonProps{ID: "dialog-server-close", Variant: "outline", Attrs: moja.OnClick(moja.Post("server-close"))}) {
						Close from the server
					}
					@ui.Button(ui.ButtonProps{ID: "dialog-server-close-client", Attrs: moja.OnClick(moja.Close("dialog-server"))}) {
						Close in the browser
					}
				}
			}
		}
		<p id="dialog-server-state" class="text-sm text-muted-foreground">
			@seen(d.open)
		</p>
		<p id="dialog-server-closes" class="text-sm text-muted-foreground">
			{ fmt.Sprintf("Closed by the person: %v", d.closes) }
		</p>
	</div>
}

templ seen(open bool) {
	if open {
		The server sees the dialog open.
	} else {
		The server sees the dialog closed.
	}
}
```

### Rows streamed in

A stream inside keeps updating while the dialog is open.

```elixir
defmodule MyAppWeb.DialogStream do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Dialog

  def mount(socket) do
    {:ok, socket |> assign(tick: 0, count: 0) |> stream(:rows, [])}
  end

  def update(%{tick: tick}, socket) do
    row = %{id: tick, at: tick}

    {:ok,
     socket
     |> assign(tick: tick, count: socket.assigns.count + 1)
     |> stream_insert(:rows, row, at: 0, limit: 20)}
  end

  def update(assigns, socket), do: {:ok, assign(socket, assigns)}

  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.dialog id="dialog-stream">
        <.dialog_trigger for="dialog-stream" variant="outline">
          Show activity
        </.dialog_trigger>
        <.dialog_content for="dialog-stream">
          <.dialog_header>
            <.dialog_title for="dialog-stream">Activity</.dialog_title>
            <.dialog_description for="dialog-stream">
              New rows arrive from the server while the dialog is open.
            </.dialog_description>
          </.dialog_header>
          <ul
            id="dialog-stream-rows"
            tabindex="0"
            aria-labelledby="dialog-stream-title"
            phx-update="stream"
            class="grid max-h-60 gap-1 overflow-y-auto text-sm"
          >
            <li
              :for={{dom_id, row} <- @streams.rows}
              id={dom_id}
              class="rounded-md border px-3 py-2"
            >
              {gettext("Update %{number}", number: row.at)}
            </li>
          </ul>
          <p id="dialog-stream-count" class="text-xs text-muted-foreground">
            {gettext("Server updates: %{count}", count: @count)}
          </p>
        </.dialog_content>
      </.dialog>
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
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDialogStream() Example { return &dialogStream{} }

// A new row comes with each tick. The answer names only that one: the others
// stay on the page (phx-update="stream").
type dialogStream struct{ count int }

func (d *dialogStream) tick(n int) { d.count = n }

templ (d *dialogStream) view() {
	<div id="example">
		@ui.Dialog(ui.DialogProps{ID: "dialog-stream"}) {
			@ui.DialogTrigger(ui.DialogTriggerProps{For: "dialog-stream", Variant: "outline"}) {
				Show activity
			}
			@ui.DialogContent(ui.DialogContentProps{For: "dialog-stream"}) {
				@ui.DialogHeader(ui.PartProps{}) {
					@ui.DialogTitle(ui.DialogPartProps{For: "dialog-stream"}) {
						Activity
					}
					@ui.DialogDescription(ui.DialogPartProps{For: "dialog-stream"}) {
						New rows arrive from the server while the dialog is open.
					}
				}
				<ul
					id="dialog-stream-rows"
					tabindex="0"
					aria-labelledby="dialog-stream-title"
					{ moja.Stream(moja.StreamOptions{Limit: 20})... }
					class="grid max-h-60 gap-1 overflow-y-auto text-sm"
				>
					if d.count > 0 {
						<li
							id={ "rows-" + strconv.Itoa(d.count) }
							{ moja.StreamAt(0)... }
							class="rounded-md border px-3 py-2"
						>
							{ fmt.Sprintf("Update %v", d.count) }
						</li>
					}
				</ul>
				<p id="dialog-stream-count" class="text-xs text-muted-foreground">
					{ fmt.Sprintf("Server updates: %v", d.count) }
				</p>
			}
		}
	</div>
}
```

### Right to left

The title starts on the right and the close button moves to the left.

```elixir
defmodule MyAppWeb.DialogRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Dialog
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Input

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="p-6">
      <.dialog id="dialog-rtl">
        <.dialog_trigger for="dialog-rtl" variant="outline">
          Rename
        </.dialog_trigger>
        <.dialog_content for="dialog-rtl" dir="rtl">
          <.dialog_header>
            <.dialog_title for="dialog-rtl">Rename the file</.dialog_title>
            <.dialog_description for="dialog-rtl">
              The link stays the same.
            </.dialog_description>
          </.dialog_header>
          <.input name="name" value="report.pdf" aria-label="File name" />
          <.dialog_footer>
            <.dialog_close for="dialog-rtl">
              <.button variant="outline">Cancel</.button>
            </.dialog_close>
            <.dialog_close for="dialog-rtl" id="dialog-rtl-close-2">
              <.button>Save</.button>
            </.dialog_close>
          </.dialog_footer>
        </.dialog_content>
      </.dialog>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ dialogRTL() {
	<div id="example" dir="rtl" class="p-6">
		@ui.Dialog(ui.DialogProps{ID: "dialog-rtl"}) {
			@ui.DialogTrigger(ui.DialogTriggerProps{For: "dialog-rtl", Variant: "outline"}) {
				Rename
			}
			@ui.DialogContent(ui.DialogContentProps{For: "dialog-rtl", Attrs: templ.Attributes{"dir": "rtl"}}) {
				@ui.DialogHeader(ui.PartProps{}) {
					@ui.DialogTitle(ui.DialogPartProps{For: "dialog-rtl"}) {
						Rename the file
					}
					@ui.DialogDescription(ui.DialogPartProps{For: "dialog-rtl"}) {
						The link stays the same.
					}
				}
				@ui.Input(ui.InputProps{
					Control: ui.Control{Name: "name", Value: "report.pdf"},
					Attrs:   templ.Attributes{"aria-label": "File name"},
				})
				@ui.DialogFooter(ui.PartProps{}) {
					@ui.DialogClose(ui.DialogPartProps{For: "dialog-rtl"}) {
						@ui.Button(ui.ButtonProps{Variant: "outline"}) {
							Cancel
						}
					}
					@ui.DialogClose(ui.DialogPartProps{For: "dialog-rtl", ID: "dialog-rtl-close-2"}) {
						@ui.Button(ui.ButtonProps{}) {
							Save
						}
					}
				}
			}
		}
	</div>
}
```

## About

Built on UI SDK's dialog (`import "moja_ui/dialog"`). The content stays live,
so forms, streams and server updates inside it work while it is open.

    <.dialog id="edit-profile" open={@editing} on_open_change="editing">
      <.dialog_trigger for="edit-profile" variant="outline">Edit profile</.dialog_trigger>
      <.dialog_content for="edit-profile">
        <.dialog_header>
          <.dialog_title for="edit-profile">Edit profile</.dialog_title>
          <.dialog_description for="edit-profile">Save when you are done.</.dialog_description>
        </.dialog_header>
        …
        <.dialog_footer>
          <.dialog_close for="edit-profile"><.button variant="outline">Cancel</.button></.dialog_close>
          <.button type="submit" form="profile-form">Save</.button>
        </.dialog_footer>
      </.dialog_content>
    </.dialog>

Every part takes `for`, the `id` of its `dialog`. Function components share
no context, and UI SDK needs a stable server-rendered `id` on every part, so
each part derives its own from it: `edit-profile-trigger`,
`edit-profile-content`, `edit-profile-title` and so on.

`dialog_trigger` renders its own button, styled with the button's `variant`
and `size` (`button_variants/1`), so that the button has a server-rendered
`id` (`edit-profile-trigger-button`). UI SDK gives a trigger button without
an `id` one of its own; the next patch then replaces that button, and focus
can no longer return to it when the dialog closes. `dialog_close` wraps the
caller's button, which needs no `id`.

`dialog_title` is required inside `dialog_content`: UI SDK points the
content's `aria-labelledby` at it, which gives the dialog its name.
`dialog_description` is optional and becomes `aria-describedby`.

### Opening and closing

- The person opens it with the trigger, and closes it with Escape, a press on
  the overlay, the close button or a `dialog_close`.
- The server owns `open`. Changing it opens or closes the dialog without an
  event coming back.
- `MojaUI.JS.open("#edit-profile")` and `MojaUI.JS.close("#edit-profile")`
  open and close it from any `phx-click`, in the browser only: like a
  server change, they send no `on_open_change`. Use them for a dialog whose
  `open` the server does not track.
- When the person opens or closes it (the trigger, Escape, the overlay, a
  close button), `on_open_change` receives
  `%{"id" => "edit-profile", "open" => false}`, so the server's state can
  follow. Without `on_open_change` the server is not told.

## API Reference

### `<.dialog>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | The dialog's id. Every part takes it as `for` and derives its own id from it. |
| `open` | `boolean` | `false` | Whether the dialog is open. The server owns it; changing it sends no event back. |
| `on_open_change` | `any` | `nil` | Event name or `%JS{}`, sent when the person opens or closes it: `%{"id" => id, "open" => boolean}`. |
| `target` | `any` | `nil` | `phx-target` for `on_open_change`. |
| `class` | `any` | `nil` | Merged onto the wrapper, which is `display: contents`. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.dialog_trigger>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `dialog` this part belongs to. |
| `variant` | `string` | `"default"` | The button's variant, as on `button`: `default`, `outline`, `secondary`, `ghost`… |
| `size` | `string` | `"default"` | The button's size, as on `button`. |
| `label` | `string` | `nil` | The button's name for assistive technology. Required when it shows only an icon. |
| `class` | `any` | `nil` | Merged onto the button. |
| `rest` | `global` | `—` | Spread on the button. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The button's content. |

### `<.dialog_close>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `dialog` this part belongs to. |
| `id` | `string` | `nil` | Defaults to `"<for>-close"`. Give each further `dialog_close` in one dialog its own. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | One button (`<.button>` or `<button>`), which closes the dialog. |

### `<.dialog_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `dialog` this part belongs to. |
| `show_close` | `boolean` | `true` | Shows the close button in the corner. |
| `close_label` | `string` | `nil` | The close button's name for assistive technology. Defaults to the translated "Close". |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.dialog_header>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.dialog_footer>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.dialog_title>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `dialog` this part belongs to. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.dialog_description>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `dialog` this part belongs to. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## API Reference (Go)

### `ui.Dialog`

`Dialog(p DialogProps)`

Dialog is a window over the page for a focused task, such as a short form.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Open` | `bool` | Open is whether the dialog is open when the page shows it. |
| `OnOpenChange` | `moja.JS` | OnOpenChange is sent when the person opens or closes it, with the parameters id and open ("true" or "false"). |
| `Class` | `string` | Merged onto the wrapper, which is `display: contents`. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.DialogTrigger`

`DialogTrigger(p DialogTriggerProps)`

DialogTrigger is the button that opens the dialog.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `id` of the `dialog` this part belongs to. |
| `Variant` | `string` |  |
| `Size` | `string` |  |
| `Label` | `string` | Label is the accessible name. An icon size needs one. |
| `Class` | `string` | Merged onto the button. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.DialogClose`

`DialogClose(p DialogPartProps)`

DialogClose wraps one button, which closes the dialog.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `id` of the `dialog` this part belongs to. |
| `ID` | `string` | ID replaces the id made from For. A second DialogClose needs one. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.DialogContent`

`DialogContent(p DialogContentProps)`

DialogContent is the window. It needs a DialogTitle inside, which names it.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `id` of the `dialog` this part belongs to. |
| `HideClose` | `bool` | HideClose leaves out the close button in the corner. |
| `CloseLabel` | `string` | CloseLabel is its name for assistive technology, "Close" by default. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.DialogHeader`

`DialogHeader(p PartProps)`

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.DialogFooter`

`DialogFooter(p PartProps)`

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.DialogTitle`

`DialogTitle(p DialogPartProps)`

DialogTitle names the dialog.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `id` of the `dialog` this part belongs to. |
| `ID` | `string` | ID replaces the id made from For. A second DialogClose needs one. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.DialogDescription`

`DialogDescription(p DialogPartProps)`

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `id` of the `dialog` this part belongs to. |
| `ID` | `string` | ID replaces the id made from For. A second DialogClose needs one. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: Dialog (Modal)

| Key | Action |
| --- | --- |
| `Tab` | Moves focus to the next focusable element inside the dialog; from the last one, to the first |
| `Shift + Tab` | Moves focus to the previous focusable element inside the dialog; from the first one, to the last |
| `Escape` | Closes the dialog and returns focus to the trigger |
