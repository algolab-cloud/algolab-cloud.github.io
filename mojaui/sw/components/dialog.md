# Dialog

Dirisha juu ya ukurasa kwa kazi moja maalum, kama fomu fupi, ambalo maudhui yake yanaendelea kusasishwa likiwa wazi.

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

## Usakinishaji

```bash
mix moja_ui.add dialog
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.dialog id="rename">
  <.dialog_trigger for="rename" variant="outline">Badilisha jina</.dialog_trigger>
  <.dialog_content for="rename">
    <.dialog_header>
      <.dialog_title for="rename">Badilisha jina la faili</.dialog_title>
      <.dialog_description for="rename">Kiungo kinabaki vilevile.</.dialog_description>
    </.dialog_header>
  </.dialog_content>
</.dialog>
```

Seva inaweza kumiliki `open`, kwa `on_open_change`.

## Muundo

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

## Ufikikaji

Kitovu kinabaki ndani na kurudi kwenye kitufe. `dialog_title` inahitajika.

## Dialog, drawer au sheet

`dialog` inakaa katikati, `drawer` inapanda kutoka chini na `sheet` inaingia kutoka pembeni.

## Mifano

### Fomu hai

Seva inakagua fomu na kufunga dirisha inapohifadhi.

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

### Kitufe chako cha kufunga

Kitufe cha kona kimezimwa na kitufe cha chini kinalifunga.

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

### Bila kitufe cha kufunga

Bila kitufe cha kona, Escape na kubofya nje bado vinalifunga.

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

### Sehemu ya chini inayobaki

Maudhui yanasogea huku vitendo vikibaki vinaonekana.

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

### Maudhui marefu

Maudhui marefu yanasogea ndani ya dirisha.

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

### Limefunguliwa na seva

Seva inalifungua na kulifunga kwa open.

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

### Safu zinazoingia

Mtiririko ndani yake unaendelea kusasishwa dirisha likiwa wazi.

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

### Kulia kwenda kushoto

Kichwa kinaanzia kulia na kitufe cha kufunga kinahamia kushoto.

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

## Kuhusu

Kimejengwa juu ya dirisha la UI SDK (`import "moja_ui/dialog"`). Maudhui yake yanabaki hai, kwa hiyo fomu, safu zinazoingia na masasisho ya seva ndani yake yanafanya kazi likiwa wazi.

```heex
<.dialog id="edit-profile" open={@editing} on_open_change="editing">
  <.dialog_trigger for="edit-profile" variant="outline">Hariri wasifu</.dialog_trigger>
  <.dialog_content for="edit-profile">
    <.dialog_header>
      <.dialog_title for="edit-profile">Hariri wasifu</.dialog_title>
      <.dialog_description for="edit-profile">Hifadhi ukimaliza.</.dialog_description>
    </.dialog_header>
    …
    <.dialog_footer>
      <.dialog_close for="edit-profile"><.button variant="outline">Ghairi</.button></.dialog_close>
      <.button type="submit" form="profile-form">Hifadhi</.button>
    </.dialog_footer>
  </.dialog_content>
</.dialog>
```

Kila sehemu inapokea `for`, yaani `id` ya `dialog` yake. Vijenzi vya kazi havishirikiani muktadha, na UI SDK inahitaji `id` thabiti kutoka kwa seva kwenye kila sehemu, kwa hiyo kila sehemu inatengeneza `id` yake kutoka kwake: `edit-profile-trigger`, `edit-profile-content`, `edit-profile-title` na kadhalika.

`dialog_trigger` inatoa kitufe chake chenyewe, chenye `variant` na `size` za kitufe (`button_variants/1`), ili kitufe kiwe na `id` kutoka kwa seva (`edit-profile-trigger-button`). Kitufe cha kufungua kisicho na `id`, UI SDK hukipa `id` yake; sasisho linalofuata hukibadilisha kitufe hicho, na dirisha likifungwa kitovu hakiwezi kurudi kwake. `dialog_close` inafunika kitufe chako, ambacho hakihitaji `id`.

`dialog_title` inahitajika ndani ya `dialog_content`: UI SDK inaelekeza `aria-labelledby` ya maudhui kwake, na hilo ndilo jina la dirisha. `dialog_description` si lazima, na inakuwa `aria-describedby`.

### Kufungua na kufunga

- Mtumiaji hulifungua kwa kitufe cha kufungua, na hulifunga kwa Escape, kubofya nje ya dirisha, kitufe cha kufunga pembeni au `dialog_close`.
- Seva ndiyo inayomiliki `open`. Ikibadilisha, dirisha hufunguka au hufungwa bila tukio lolote kurudi kwa seva.
- `MojaUI.JS.open("#edit-profile")` na `MojaUI.JS.close("#edit-profile")` hulifungua na kulifunga kutoka `phx-click` yoyote, kwenye kivinjari tu: kama mabadiliko ya seva, hayatumi `on_open_change`. Yatumie kwa dirisha ambalo seva haifuatilii `open` yake.
- Mtumiaji akilifungua au kulifunga (kitufe cha kufungua, Escape, kubofya nje, kitufe cha kufunga), `on_open_change` inapokea `%{"id" => "edit-profile", "open" => false}`, ili hali ya seva ifuate. Bila `on_open_change` seva haiambiwi.

## Marejeo ya API

### `<.dialog>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | `id` ya dirisha. Kila sehemu inaipokea kama `for` na kutengeneza `id` yake kutoka kwake. |
| `open` | `boolean` | `false` | kama dirisha liko wazi. Seva ndiyo inayoimiliki; ikibadilisha, hakuna tukio linalorudi. |
| `on_open_change` | `any` | `nil` | jina la tukio au `%JS{}`, linalotumwa mtumiaji akifungua au kufunga: `%{"id" => id, "open" => boolean}`. |
| `target` | `any` | `nil` | `phx-target` ya `on_open_change`. |
| `class` | `any` | `nil` | madarasa ya ziada kwenye kifuniko, ambacho ni `display: contents`. |
| `rest` | `global` | `—` | sifa nyingine kwenye kifuniko. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | sehemu za dirisha. |

### `<.dialog_trigger>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `dialog` ambayo sehemu hii ni yake. |
| `variant` | `string` | `"default"` | mwonekano wa kitufe, kama kwenye `button`: `default`, `outline`, `secondary`, `ghost`… |
| `size` | `string` | `"default"` | ukubwa wa kitufe, kama kwenye `button`. |
| `label` | `string` | `nil` | jina la kitufe kwa teknolojia saidizi. Linahitajika kitufe kikionyesha aikoni tu. |
| `class` | `any` | `nil` | madarasa ya ziada kwenye kitufe. |
| `rest` | `global` | `—` | sifa nyingine kwenye kitufe. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya kitufe. |

### `<.dialog_close>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `dialog` ambayo sehemu hii ni yake. |
| `id` | `string` | `nil` | kwa kawaida ni `"<for>-close"`. Kila `dialog_close` nyingine ndani ya dirisha moja ipewe `id` yake. |
| `class` | `any` | `nil` | madarasa ya ziada kwenye sehemu. |
| `rest` | `global` | `—` | sifa nyingine kwenye sehemu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kitufe kimoja (`<.button>` au `<button>`), kinachofunga dirisha. |

### `<.dialog_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `dialog` ambayo sehemu hii ni yake. |
| `show_close` | `boolean` | `true` | huonyesha kitufe cha kufunga pembeni. |
| `close_label` | `string` | `nil` | jina la kitufe cha kufunga kwa teknolojia saidizi. Kwa kawaida ni neno "Funga" lililotafsiriwa. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda (`sm:max-w-md` inachukua nafasi ya `sm:max-w-lg`). |
| `rest` | `global` | `—` | sifa nyingine kwenye maudhui. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya dirisha. |

### `<.dialog_header>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kichwa na maelezo. |

### `<.dialog_footer>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | vitufe vya mwisho. |

### `<.dialog_title>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `dialog` ambayo sehemu hii ni yake. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kichwa cha dirisha. |

### `<.dialog_description>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `dialog` ambayo sehemu hii ni yake. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maelezo ya dirisha. |

## Marejeo ya API (Go)

### `ui.Dialog`

`Dialog(p DialogProps)`

Dialog is a window over the page for a focused task, such as a short form.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Open` | `bool` | kama dirisha liko wazi. Seva ndiyo inayoimiliki; ikibadilisha, hakuna tukio linalorudi. |
| `OnOpenChange` | `moja.JS` | OnOpenChange is sent when the person opens or closes it, with the parameters id and open ("true" or "false"). |
| `Class` | `string` | madarasa ya ziada kwenye kifuniko, ambacho ni `display: contents`. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.DialogTrigger`

`DialogTrigger(p DialogTriggerProps)`

DialogTrigger is the button that opens the dialog.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `For` | `string` | `id` ya `dialog` ambayo sehemu hii ni yake. |
| `Variant` | `string` |  |
| `Size` | `string` | ukubwa wa kitufe, kama kwenye `button`. |
| `Label` | `string` | jina la kitufe kwa teknolojia saidizi. Linahitajika kitufe kikionyesha aikoni tu. |
| `Class` | `string` | madarasa ya ziada kwenye kitufe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.DialogClose`

`DialogClose(p DialogPartProps)`

DialogClose wraps one button, which closes the dialog.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `For` | `string` | `id` ya `dialog` ambayo sehemu hii ni yake. |
| `ID` | `string` | ID replaces the id made from For. A second DialogClose needs one. |
| `Class` | `string` | madarasa ya ziada kwenye sehemu. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.DialogContent`

`DialogContent(p DialogContentProps)`

DialogContent is the window. It needs a DialogTitle inside, which names it.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `For` | `string` | `id` ya `dialog` ambayo sehemu hii ni yake. |
| `HideClose` | `bool` | HideClose leaves out the close button in the corner. |
| `CloseLabel` | `string` | jina la kitufe cha kufunga kwa teknolojia saidizi. Kwa kawaida ni neno "Funga" lililotafsiriwa. |
| `Class` | `string` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda (`sm:max-w-md` inachukua nafasi ya `sm:max-w-lg`). |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.DialogHeader`

`DialogHeader(p PartProps)`

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.DialogFooter`

`DialogFooter(p PartProps)`

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.DialogTitle`

`DialogTitle(p DialogPartProps)`

DialogTitle names the dialog.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `For` | `string` | `id` ya `dialog` ambayo sehemu hii ni yake. |
| `ID` | `string` | ID replaces the id made from For. A second DialogClose needs one. |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.DialogDescription`

`DialogDescription(p DialogPartProps)`

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `For` | `string` | `id` ya `dialog` ambayo sehemu hii ni yake. |
| `ID` | `string` | ID replaces the id made from For. A second DialogClose needs one. |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: Dialog (Modal)

| Kitufe | Kitendo |
| --- | --- |
| `Tab` | Huhamishia kitovu kwenye kipengele kinachofuata ndani ya dirisha; kutoka cha mwisho, hurudi cha kwanza |
| `Shift + Tab` | Huhamishia kitovu kwenye kipengele kilichotangulia ndani ya dirisha; kutoka cha kwanza, huenda cha mwisho |
| `Escape` | Hufunga dirisha na kurudisha kitovu kwenye kitufe cha kufungua |
