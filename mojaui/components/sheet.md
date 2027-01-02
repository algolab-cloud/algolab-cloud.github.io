# Sheet

A panel that slides over the page from one of its edges and keeps its content live while it is open.

```elixir
defmodule MyAppWeb.SheetBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Sheet
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.sheet id="sheet-basic">
        <.sheet_trigger for="sheet-basic" variant="outline">
          Open
        </.sheet_trigger>
        <.sheet_content for="sheet-basic">
          <.sheet_header>
            <.sheet_title for="sheet-basic">Edit profile</.sheet_title>
            <.sheet_description for="sheet-basic">
              Make changes to your profile here. Click save when you're done.
            </.sheet_description>
          </.sheet_header>
          <div class="grid flex-1 auto-rows-min gap-6 px-4">
            <div class="grid gap-3">
              <.label for="sheet-basic-name">Name</.label>
              <.input
                id="sheet-basic-name"
                name="name"
                placeholder="Your name"
              />
            </div>
            <div class="grid gap-3">
              <.label for="sheet-basic-username">Username</.label>
              <.input
                id="sheet-basic-username"
                name="username"
                placeholder="Your username"
              />
            </div>
          </div>
          <.sheet_footer>
            <.button type="submit">Save changes</.button>
            <.sheet_close for="sheet-basic">
              <.button variant="outline" class="w-full">Close</.button>
            </.sheet_close>
          </.sheet_footer>
        </.sheet_content>
      </.sheet>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ sheetBasic() {
	<div id="example">
		@ui.Sheet(ui.SheetProps{ID: "sheet-basic"}) {
			@ui.SheetTrigger(ui.SheetTriggerProps{For: "sheet-basic", Variant: "outline"}) {
				Open
			}
			@ui.SheetContent(ui.SheetContentProps{For: "sheet-basic"}) {
				@ui.SheetHeader(ui.PartProps{}) {
					@ui.SheetTitle(ui.SheetPartProps{For: "sheet-basic"}) {
						Edit profile
					}
					@ui.SheetDescription(ui.SheetPartProps{For: "sheet-basic"}) {
						Make changes to your profile here. Click save when you're done.
					}
				}
				<div class="grid flex-1 auto-rows-min gap-6 px-4">
					<div class="grid gap-3">
						@ui.Label(ui.LabelProps{For: "sheet-basic-name"}) {
							Name
						}
						@ui.Input(ui.InputProps{
							Control: ui.Control{ID: "sheet-basic-name", Name: "name"},
							Attrs:   templ.Attributes{"placeholder": "Your name"},
						})
					</div>
					<div class="grid gap-3">
						@ui.Label(ui.LabelProps{For: "sheet-basic-username"}) {
							Username
						}
						@ui.Input(ui.InputProps{
							Control: ui.Control{ID: "sheet-basic-username", Name: "username"},
							Attrs:   templ.Attributes{"placeholder": "Your username"},
						})
					</div>
				</div>
				@ui.SheetFooter(ui.PartProps{}) {
					@ui.Button(ui.ButtonProps{Type: "submit"}) {
						Save changes
					}
					@ui.SheetClose(ui.SheetPartProps{For: "sheet-basic"}) {
						@ui.Button(ui.ButtonProps{Variant: "outline", Class: "w-full"}) {
							Close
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
mix moja_ui.add sheet
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

Every part takes `for` with the sheet's id.

```heex
<.sheet id="details">
  <.sheet_trigger for="details">Details</.sheet_trigger>
  <.sheet_content for="details">
    <.sheet_header>
      <.sheet_title for="details">Order 1042</.sheet_title>
      <.sheet_description for="details">Placed this morning.</.sheet_description>
    </.sheet_header>
  </.sheet_content>
</.sheet>
```

## Composition

```text
sheet
├── sheet_trigger
└── sheet_content
    ├── sheet_header: sheet_title, sheet_description
    ├── sheet_footer
    └── sheet_close
```

## Examples

### Sides

It can come from any of the four sides.

```elixir
defmodule MyAppWeb.SheetSides do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Sheet
  import MyAppWeb.Components.UI.Button

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns, :sides, [
        {"start", "Start", "From the start edge"},
        {"end", "End", "From the end edge"},
        {"top", "Top", "From the top edge"},
        {"bottom", "Bottom", "From the bottom edge"}
      ])

    ~H"""
    <div id={@id} class="grid grid-cols-2 gap-2">
      <.sheet :for={{side, label, heading} <- @sides} id={"sheet-side-#{side}"} side={side}>
        <.sheet_trigger for={"sheet-side-#{side}"} variant="outline">{label}</.sheet_trigger>
        <.sheet_content for={"sheet-side-#{side}"}>
          <.sheet_header>
            <.sheet_title for={"sheet-side-#{side}"}>
              {heading}
            </.sheet_title>
            <.sheet_description for={"sheet-side-#{side}"}>
              Close it with Escape, the overlay or the button below.
            </.sheet_description>
          </.sheet_header>
          <.sheet_footer>
            <.sheet_close for={"sheet-side-#{side}"}>
              <.button class="w-full">Done</.button>
            </.sheet_close>
          </.sheet_footer>
        </.sheet_content>
      </.sheet>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ sheetSides() {
	{{
		sides := []struct{ side, label, heading string }{
			{"start", "Start", "From the start edge"},
			{"end", "End", "From the end edge"},
			{"top", "Top", "From the top edge"},
			{"bottom", "Bottom", "From the bottom edge"},
		}
	}}
	<div id="example" class="grid grid-cols-2 gap-2">
		for _, s := range sides {
			@ui.Sheet(ui.SheetProps{ID: "sheet-side-" + s.side, Side: s.side}) {
				@ui.SheetTrigger(ui.SheetTriggerProps{For: "sheet-side-" + s.side, Variant: "outline"}) {
					{ s.label }
				}
				@ui.SheetContent(ui.SheetContentProps{For: "sheet-side-" + s.side}) {
					@ui.SheetHeader(ui.PartProps{}) {
						@ui.SheetTitle(ui.SheetPartProps{For: "sheet-side-" + s.side}) {
							{ s.heading }
						}
						@ui.SheetDescription(ui.SheetPartProps{For: "sheet-side-" + s.side}) {
							Close it with Escape, the overlay or the button below.
						}
					}
					@ui.SheetFooter(ui.PartProps{}) {
						@ui.SheetClose(ui.SheetPartProps{For: "sheet-side-" + s.side}) {
							@ui.Button(ui.ButtonProps{Class: "w-full"}) {
								Done
							}
						}
					}
				}
			}
		}
	</div>
}
```

### A live form

A form in a sheet, saved by the server.

```elixir
defmodule MyAppWeb.SheetForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Sheet
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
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

  @impl true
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

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-3">
      <.sheet id="sheet-form" open={@open} on_open_change="open-change" target={@myself}>
        <.sheet_trigger for="sheet-form" variant="outline">
          Invite a member
        </.sheet_trigger>
        <.sheet_content for="sheet-form">
          <.sheet_header>
            <.sheet_title for="sheet-form">Invite a member</.sheet_title>
            <.sheet_description for="sheet-form">
              The form is checked as you type.
            </.sheet_description>
          </.sheet_header>
          <form
            id="sheet-form-form"
            class="grid gap-4 px-4"
            phx-change="validate"
            phx-submit="save"
            phx-target={@myself}
          >
            <.field
              :let={c}
              id="sheet-form-name"
              name="profile[name]"
              value={@params["name"]}
              label="Name"
              errors={List.wrap(@errors["name"])}
            >
              <.input {c} autocomplete="off" />
            </.field>
            <.field
              :let={c}
              id="sheet-form-email"
              name="profile[email]"
              value={@params["email"]}
              label="Email"
              errors={List.wrap(@errors["email"])}
            >
              <.input {c} type="email" autocomplete="off" />
            </.field>
            <p id="sheet-form-tick" class="text-xs text-muted-foreground">
              {gettext("Server updates: %{count}", count: @tick)}
            </p>
          </form>
          <.sheet_footer>
            <.button type="submit" form="sheet-form-form">Send invite</.button>
            <.sheet_close for="sheet-form">
              <.button variant="outline" class="w-full">Cancel</.button>
            </.sheet_close>
          </.sheet_footer>
        </.sheet_content>
      </.sheet>
      <p id="sheet-form-state" class="text-sm text-muted-foreground">
        {if @open,
          do: "The server sees the sheet open.",
          else: "The server sees the sheet closed."}
      </p>
      <p :if={@saved} id="sheet-form-saved" class="text-sm">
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

func openSheetForm() Example { return &sheetForm{} }

type sheetForm struct {
	open        bool
	name, email string
	saved       string
	form        url.Values
	count       int
}

func (s *sheetForm) tick(n int) { s.count = n }

func (s *sheetForm) handle(e *Event) {
	switch e.Name {
	case "open-change":
		s.open = e.get("open") == "true"
	case "validate":
		s.name, s.email, s.form = e.get("profile[name]"), e.get("profile[email]"), e.Form
	case "save":
		s.name, s.email, s.form = e.get("profile[name]"), e.get("profile[email]"), e.Form
		if len(s.errors(e.ctx, true)) == 0 {
			s.open, s.saved, s.form = false, s.name, nil
		}
	}
}

func (s *sheetForm) errors(ctx context.Context, force bool) map[string][]string {
	errs := map[string][]string{}
	name, email := strings.TrimSpace(s.name), strings.TrimSpace(s.email)
	if (force || moja.Used(s.form, "profile[name]")) && utf8.RuneCountInString(name) < 2 {
		errs["name"] = []string{"Name must be at least 2 characters."}
	}
	if (force || moja.Used(s.form, "profile[email]")) && email != "" && !strings.Contains(email, "@") {
		errs["email"] = []string{"Enter a valid email address."}
	}
	return errs
}

templ (s *sheetForm) view() {
	{{ errs := s.errors(ctx, false) }}
	{{ name := ui.FieldProps{ID: "sheet-form-name", Name: "profile[name]", Value: s.name, Label: "Name", Errors: errs["name"]} }}
	{{ email := ui.FieldProps{ID: "sheet-form-email", Name: "profile[email]", Value: s.email, Label: "Email", Errors: errs["email"]} }}
	<div id="example" class="flex flex-col items-start gap-3">
		@ui.Sheet(ui.SheetProps{ID: "sheet-form", Open: s.open, OnOpenChange: moja.Post("open-change")}) {
			@ui.SheetTrigger(ui.SheetTriggerProps{For: "sheet-form", Variant: "outline"}) {
				Invite a member
			}
			@ui.SheetContent(ui.SheetContentProps{For: "sheet-form"}) {
				@ui.SheetHeader(ui.PartProps{}) {
					@ui.SheetTitle(ui.SheetPartProps{For: "sheet-form"}) {
						Invite a member
					}
					@ui.SheetDescription(ui.SheetPartProps{For: "sheet-form"}) {
						The form is checked as you type.
					}
				}
				<form
					id="sheet-form-form"
					class="grid gap-4 px-4"
					{ moja.On("change", moja.Post("validate"))... }
					{ moja.On("submit", moja.Post("save"))... }
				>
					@ui.Field(name) {
						@ui.Input(ui.InputProps{Control: name.Control(), Attrs: templ.Attributes{"autocomplete": "off"}})
					}
					@ui.Field(email) {
						@ui.Input(ui.InputProps{Control: email.Control(), Type: "email", Attrs: templ.Attributes{"autocomplete": "off"}})
					}
					<p id="sheet-form-tick" class="text-xs text-muted-foreground">
						{ fmt.Sprintf("Server updates: %v", s.count) }
					</p>
				</form>
				@ui.SheetFooter(ui.PartProps{}) {
					@ui.Button(ui.ButtonProps{Type: "submit", Attrs: templ.Attributes{"form": "sheet-form-form"}}) {
						Send invite
					}
					@ui.SheetClose(ui.SheetPartProps{For: "sheet-form"}) {
						@ui.Button(ui.ButtonProps{Variant: "outline", Class: "w-full"}) {
							Cancel
						}
					}
				}
			}
		}
		<p id="sheet-form-state" class="text-sm text-muted-foreground">
			if s.open {
				The server sees the sheet open.
			} else {
				The server sees the sheet closed.
			}
		</p>
		if s.saved != "" {
			<p id="sheet-form-saved" class="text-sm">
				{ fmt.Sprintf("Invited %v.", s.saved) }
			</p>
		}
	</div>
}
```

### Long content

Long content scrolls between a fixed head and foot.

```elixir
defmodule MyAppWeb.SheetScroll do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Sheet
  import MyAppWeb.Components.UI.Button

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :sections, 1..12)

    ~H"""
    <div id={@id}>
      <.sheet id="sheet-scroll">
        <.sheet_trigger for="sheet-scroll" variant="outline">
          Read the terms
        </.sheet_trigger>
        <.sheet_content for="sheet-scroll">
          <.sheet_header>
            <.sheet_title for="sheet-scroll">Terms of use</.sheet_title>
            <.sheet_description for="sheet-scroll">
              The text scrolls; the title and the buttons stay.
            </.sheet_description>
          </.sheet_header>
          <div id="sheet-scroll-body" tabindex="0" class="min-h-0 flex-1 overflow-y-auto px-4">
            <section :for={n <- @sections} class="mb-4">
              <h3 class="mb-1 text-sm font-medium">
                {gettext("Section %{number}", number: n)}
              </h3>
              <p class="text-sm leading-relaxed text-muted-foreground">
                Keep your account details correct and up to date. Tell us at once if someone else uses your account. We keep a record of changes so that you can see who did what and when.
              </p>
            </section>
          </div>
          <.sheet_footer>
            <.sheet_close for="sheet-scroll" id="sheet-scroll-accept">
              <.button class="w-full">Accept</.button>
            </.sheet_close>
            <.sheet_close for="sheet-scroll">
              <.button variant="outline" class="w-full">Decline</.button>
            </.sheet_close>
          </.sheet_footer>
        </.sheet_content>
      </.sheet>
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

templ sheetScroll() {
	<div id="example">
		@ui.Sheet(ui.SheetProps{ID: "sheet-scroll"}) {
			@ui.SheetTrigger(ui.SheetTriggerProps{For: "sheet-scroll", Variant: "outline"}) {
				Read the terms
			}
			@ui.SheetContent(ui.SheetContentProps{For: "sheet-scroll"}) {
				@ui.SheetHeader(ui.PartProps{}) {
					@ui.SheetTitle(ui.SheetPartProps{For: "sheet-scroll"}) {
						Terms of use
					}
					@ui.SheetDescription(ui.SheetPartProps{For: "sheet-scroll"}) {
						The text scrolls; the title and the buttons stay.
					}
				}
				<div id="sheet-scroll-body" tabindex="0" class="min-h-0 flex-1 overflow-y-auto px-4">
					for n := range 12 {
						<section class="mb-4">
							<h3 class="mb-1 text-sm font-medium">{ fmt.Sprintf("Section %v", n+1) }</h3>
							<p class="text-sm leading-relaxed text-muted-foreground">
								Keep your account details correct and up to date. Tell us at once if someone else uses your account. We keep a record of changes so that you can see who did what and when.
							</p>
						</section>
					}
				</div>
				@ui.SheetFooter(ui.PartProps{}) {
					@ui.SheetClose(ui.SheetPartProps{For: "sheet-scroll", ID: "sheet-scroll-accept"}) {
						@ui.Button(ui.ButtonProps{Class: "w-full"}) {
							Accept
						}
					}
					@ui.SheetClose(ui.SheetPartProps{For: "sheet-scroll"}) {
						@ui.Button(ui.ButtonProps{Variant: "outline", Class: "w-full"}) {
							Decline
						}
					}
				}
			}
		}
	</div>
}
```

### No close button

The corner button can be left out. Escape and a press outside still close it.

```elixir
defmodule MyAppWeb.SheetNoClose do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Sheet

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.sheet id={"#{@id}-sheet"}>
        <.sheet_trigger for={"#{@id}-sheet"} variant="outline">
          Show opening hours
        </.sheet_trigger>
        <.sheet_content for={"#{@id}-sheet"} show_close={false}>
          <.sheet_header>
            <.sheet_title for={"#{@id}-sheet"}>Opening hours</.sheet_title>
            <.sheet_description for={"#{@id}-sheet"}>
              Monday to Saturday, 08:00 to 18:00.
            </.sheet_description>
          </.sheet_header>
        </.sheet_content>
      </.sheet>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ sheetNoClose() {
	<div id="example">
		@ui.Sheet(ui.SheetProps{ID: "example-sheet"}) {
			@ui.SheetTrigger(ui.SheetTriggerProps{For: "example-sheet", Variant: "outline"}) {
				Show opening hours
			}
			@ui.SheetContent(ui.SheetContentProps{For: "example-sheet", HideClose: true}) {
				@ui.SheetHeader(ui.PartProps{}) {
					@ui.SheetTitle(ui.SheetPartProps{For: "example-sheet"}) {
						Opening hours
					}
					@ui.SheetDescription(ui.SheetPartProps{For: "example-sheet"}) {
						Monday to Saturday, 08:00 to 18:00.
					}
				}
			}
		}
	</div>
}
```

### Opened by the server

The server opens and closes it.

```elixir
defmodule MyAppWeb.SheetServerOpen do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Sheet
  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, open: false, user_closes: 0)}

  @impl true
  def handle_event("server-open", _params, socket), do: {:noreply, assign(socket, :open, true)}
  def handle_event("server-close", _params, socket), do: {:noreply, assign(socket, :open, false)}

  def handle_event("open-change", %{"open" => open}, socket) do
    closes = socket.assigns.user_closes + if(open, do: 0, else: 1)
    {:noreply, assign(socket, open: open, user_closes: closes)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-3">
      <div class="flex flex-wrap gap-2">
        <.button
          id="sheet-server-open"
          variant="outline"
          phx-click="server-open"
          phx-target={@myself}
        >
          Open from the server
        </.button>
        <.button
          id="sheet-server-open-client"
          variant="ghost"
          phx-click={MojaUI.JS.open("#sheet-server")}
        >
          Open in the browser
        </.button>
      </div>
      <.sheet id="sheet-server" open={@open} on_open_change="open-change" target={@myself}>
        <.sheet_trigger for="sheet-server" variant="outline">
          Open
        </.sheet_trigger>
        <.sheet_content for="sheet-server">
          <.sheet_header>
            <.sheet_title for="sheet-server">
              Opened by the server
            </.sheet_title>
            <.sheet_description for="sheet-server">
              {gettext("Server updates: %{count}", count: @tick)}
            </.sheet_description>
          </.sheet_header>
          <.sheet_footer>
            <.button
              id="sheet-server-close"
              variant="outline"
              phx-click="server-close"
              phx-target={@myself}
            >
              Close from the server
            </.button>
            <.button id="sheet-server-close-client" phx-click={MojaUI.JS.close("#sheet-server")}>
              Close in the browser
            </.button>
          </.sheet_footer>
        </.sheet_content>
      </.sheet>
      <p id="sheet-server-state" class="text-sm text-muted-foreground">
        {if @open,
          do: "The server sees the sheet open.",
          else: "The server sees the sheet closed."}
      </p>
      <p id="sheet-server-closes" class="text-sm text-muted-foreground">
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

func openSheetServerOpen() Example { return &sheetServerOpen{} }

type sheetServerOpen struct {
	open   bool
	closes int
	count  int
}

func (s *sheetServerOpen) tick(n int) { s.count = n }

func (s *sheetServerOpen) handle(e *Event) {
	switch e.Name {
	case "server-open":
		s.open = true
	case "server-close":
		s.open = false
	case "open-change":
		s.open = e.get("open") == "true"
		if !s.open {
			s.closes++
		}
	}
}

templ (s *sheetServerOpen) view() {
	<div id="example" class="flex flex-col items-start gap-3">
		<div class="flex flex-wrap gap-2">
			@ui.Button(ui.ButtonProps{
				ID:      "sheet-server-open",
				Variant: "outline",
				Attrs:   moja.OnClick(moja.Post("server-open")),
			}) {
				Open from the server
			}
			@ui.Button(ui.ButtonProps{
				ID:      "sheet-server-open-client",
				Variant: "ghost",
				Attrs:   moja.OnClick(moja.Open("sheet-server")),
			}) {
				Open in the browser
			}
		</div>
		@ui.Sheet(ui.SheetProps{ID: "sheet-server", Open: s.open, OnOpenChange: moja.Post("open-change")}) {
			@ui.SheetTrigger(ui.SheetTriggerProps{For: "sheet-server", Variant: "outline"}) {
				Open
			}
			@ui.SheetContent(ui.SheetContentProps{For: "sheet-server"}) {
				@ui.SheetHeader(ui.PartProps{}) {
					@ui.SheetTitle(ui.SheetPartProps{For: "sheet-server"}) {
						Opened by the server
					}
					@ui.SheetDescription(ui.SheetPartProps{For: "sheet-server"}) {
						{ fmt.Sprintf("Server updates: %v", s.count) }
					}
				}
				@ui.SheetFooter(ui.PartProps{}) {
					@ui.Button(ui.ButtonProps{
						ID:      "sheet-server-close",
						Variant: "outline",
						Attrs:   moja.OnClick(moja.Post("server-close")),
					}) {
						Close from the server
					}
					@ui.Button(ui.ButtonProps{
						ID:    "sheet-server-close-client",
						Attrs: moja.OnClick(moja.Close("sheet-server")),
					}) {
						Close in the browser
					}
				}
			}
		}
		<p id="sheet-server-state" class="text-sm text-muted-foreground">
			if s.open {
				The server sees the sheet open.
			} else {
				The server sees the sheet closed.
			}
		</p>
		<p id="sheet-server-closes" class="text-sm text-muted-foreground">
			{ fmt.Sprintf("Closed by the person: %v", s.closes) }
		</p>
	</div>
}
```

### Right to left

Open it from the left, the end side of a right-to-left page.

```elixir
defmodule MyAppWeb.SheetRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Sheet

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar">
      <.sheet id={"#{@id}-sheet"} side="end">
        <.sheet_trigger for={"#{@id}-sheet"} variant="outline">{"فتح"}</.sheet_trigger>
        <.sheet_content for={"#{@id}-sheet"} close_label="إغلاق">
          <.sheet_header>
            <.sheet_title for={"#{@id}-sheet"}>{"ساعات العمل"}</.sheet_title>
            <.sheet_description for={"#{@id}-sheet"}>{"من الإثنين إلى السبت."}</.sheet_description>
          </.sheet_header>
        </.sheet_content>
      </.sheet>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ sheetRTL() {
	<div id="example" dir="rtl" lang="ar">
		@ui.Sheet(ui.SheetProps{ID: "example-sheet", Side: "end"}) {
			@ui.SheetTrigger(ui.SheetTriggerProps{For: "example-sheet", Variant: "outline"}) {
				فتح
			}
			@ui.SheetContent(ui.SheetContentProps{For: "example-sheet", CloseLabel: "إغلاق"}) {
				@ui.SheetHeader(ui.PartProps{}) {
					@ui.SheetTitle(ui.SheetPartProps{For: "example-sheet"}) {
						ساعات العمل
					}
					@ui.SheetDescription(ui.SheetPartProps{For: "example-sheet"}) {
						من الإثنين إلى السبت.
					}
				}
			}
		}
	</div>
}
```

## About

Built on UI SDK's drawer (`import "moja_ui/drawer"`) with a `side`. It stays
live, so forms, streams and server updates inside it work while it is open.

    <.sheet id="filters" side="end" open={@filtering} on_open_change="filtering">
      <.sheet_trigger for="filters" variant="outline">Filters</.sheet_trigger>
      <.sheet_content for="filters">
        <.sheet_header>
          <.sheet_title for="filters">Filters</.sheet_title>
          <.sheet_description for="filters">Narrow the list.</.sheet_description>
        </.sheet_header>
        …
        <.sheet_footer>
          <.sheet_close for="filters"><.button variant="outline">Done</.button></.sheet_close>
        </.sheet_footer>
      </.sheet_content>
    </.sheet>

`side` is `start`, `end` (the default), `top` or `bottom`. `start` and `end`
follow the page's direction: in a right-to-left page `end` is the left edge.
The sheet is square and flush with its edge, with a 1 px border on its inner
edge only. A side sheet is `w-3/4`, at most `sm:max-w-sm`; a top or bottom
sheet is as wide as the page and as tall as its content. To change the width,
use `data-[side=right]:sm:max-w-md` and `data-[side=left]:sm:max-w-md`.

Every part takes `for`, the `id` of its `sheet`, and derives its own id from
it (`filters-content`, `filters-title`…), because UI SDK needs a stable
server-rendered `id` on every part. The content sits in a viewport rendered
on the server (`filters-viewport`); UI SDK would insert one of its own
otherwise, and the next patch would pull the content out of it.

`sheet_title` is required inside `sheet_content`: UI SDK points the
content's `aria-labelledby` at it. `sheet_description` becomes
`aria-describedby`.

### Opening and closing

- The person opens it with the trigger, and closes it with Escape, a press on
  the overlay, a drag towards its edge, the close button or a `sheet_close`.
- The server owns `open`. Changing it opens or closes the sheet without an
  event coming back. `MojaUI.JS.open("#filters")` and
  `MojaUI.JS.close("#filters")` do the same in the browser only.
- When the person opens or closes it, `on_open_change` receives
  `%{"id" => "filters", "open" => false}`.

## API Reference

### `<.sheet>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | The sheet's id. Every part takes it as `for` and derives its own id from it. |
| `side` | `"start" \| "end" \| "top" \| "bottom"` | `"end"` | The edge it slides from. `start` and `end` follow the page's direction. |
| `open` | `boolean` | `false` | Whether the sheet is open. The server owns it; changing it sends no event back. |
| `on_open_change` | `any` | `nil` | Event name or `%JS{}`, sent when the person opens or closes it: `%{"id" => id, "open" => boolean}`. |
| `target` | `any` | `nil` | `phx-target` for `on_open_change`. |
| `class` | `any` | `nil` | Merged onto the wrapper, which is `display: contents`. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.sheet_trigger>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `sheet` this part belongs to. |
| `variant` | `string` | `"default"` | The button's variant, as on `button`: `default`, `outline`, `secondary`, `ghost`… |
| `size` | `string` | `"default"` | The button's size, as on `button`. |
| `label` | `string` | `nil` | The button's name for assistive technology. Required when it shows only an icon. |
| `class` | `any` | `nil` | Merged onto the button. |
| `rest` | `global` | `—` | Spread on the button. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The button's content. |

### `<.sheet_close>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `sheet` this part belongs to. |
| `id` | `string` | `nil` | Defaults to `"<for>-close"`. Give each further `sheet_close` in one sheet its own. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | One button (`<.button>` or `<button>`), which closes the sheet. |

### `<.sheet_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `sheet` this part belongs to. |
| `show_close` | `boolean` | `true` | Shows the close button in the corner. |
| `close_label` | `string` | `nil` | The close button's name for assistive technology. Defaults to the translated "Close". |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.sheet_header>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.sheet_footer>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.sheet_title>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `sheet` this part belongs to. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.sheet_description>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `sheet` this part belongs to. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## API Reference (Go)

### `ui.Sheet`

`Sheet(p SheetProps)`

Sheet is a slide-over panel anchored to an edge of the viewport.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Side` | `string` | end (the default), start, top or bottom. |
| `Open` | `bool` | Whether the sheet is open. The server owns it; changing it sends no event back. |
| `OnOpenChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Class` | `string` | Merged onto the wrapper, which is `display: contents`. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SheetTrigger`

`SheetTrigger(p SheetTriggerProps)`

SheetTrigger is the button that opens the sheet.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `id` of the `sheet` this part belongs to. |
| `Variant` | `string` |  |
| `Size` | `string` |  |
| `Label` | `string` | The button's name for assistive technology. Required when it shows only an icon. |
| `Class` | `string` | Merged onto the button. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SheetClose`

`SheetClose(p SheetPartProps)`

SheetClose wraps one button, which closes the sheet.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `id` of the `sheet` this part belongs to. |
| `ID` | `string` | ID replaces the id made from For. A second SheetClose needs one. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SheetContent`

`SheetContent(p SheetContentProps)`

SheetContent is the sliding panel. It needs a SheetTitle inside.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `id` of the `sheet` this part belongs to. |
| `HideClose` | `bool` |  |
| `CloseLabel` | `string` | The close button's name for assistive technology. Defaults to the translated "Close". |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SheetHeader`

`SheetHeader(p PartProps)`

SheetHeader groups the title and description of a Sheet.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SheetFooter`

`SheetFooter(p PartProps)`

SheetFooter holds the actions at the bottom of a Sheet.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SheetTitle`

`SheetTitle(p SheetPartProps)`

SheetTitle names the sheet.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `id` of the `sheet` this part belongs to. |
| `ID` | `string` | ID replaces the id made from For. A second SheetClose needs one. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SheetDescription`

`SheetDescription(p SheetPartProps)`

SheetDescription describes the sheet.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `id` of the `sheet` this part belongs to. |
| `ID` | `string` | ID replaces the id made from For. A second SheetClose needs one. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: Dialog (Modal)

| Key | Action |
| --- | --- |
| `Tab` | Moves focus to the next focusable element inside the sheet; from the last one, to the first |
| `Shift + Tab` | Moves focus to the previous focusable element inside the sheet; from the first one, to the last |
| `Escape` | Closes the sheet and returns focus to the trigger |
