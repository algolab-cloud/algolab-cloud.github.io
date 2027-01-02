# Sheet

Paneli inayoteleza juu ya ukurasa kutoka ukingo mmoja wake, ambayo maudhui yake yanaendelea kusasishwa ikiwa wazi.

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

## Usakinishaji

```bash
mix moja_ui.add sheet
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

Kila sehemu inapokea `for` yenye id ya sheet.

```heex
<.sheet id="details">
  <.sheet_trigger for="details">Maelezo</.sheet_trigger>
  <.sheet_content for="details">
    <.sheet_header>
      <.sheet_title for="details">Oda 1042</.sheet_title>
      <.sheet_description for="details">Imewekwa asubuhi hii.</.sheet_description>
    </.sheet_header>
  </.sheet_content>
</.sheet>
```

## Muundo

```text
sheet
├── sheet_trigger
└── sheet_content
    ├── sheet_header: sheet_title, sheet_description
    ├── sheet_footer
    └── sheet_close
```

## Mifano

### Pande

Inaweza kutoka upande wowote kati ya minne.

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

### Fomu hai

Fomu ndani ya sheet, inayohifadhiwa na seva.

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

### Maudhui marefu

Maudhui marefu yanasogea kati ya kichwa na chini vilivyotulia.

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

### Bila kitufe cha kufunga

Kitufe cha kona kinaweza kuondolewa. Escape na kubonyeza nje bado vinaifunga.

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

### Limefunguliwa na seva

Seva inaifungua na kuifunga.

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

### Kulia kwenda kushoto

Ifungue kutoka kushoto, upande wa mwisho wa ukurasa wa kulia kwenda kushoto.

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

## Kuhusu

Kimejengwa juu ya droo ya UI SDK (`import "moja_ui/drawer"`) yenye `side`. Maudhui yake yanabaki hai, kwa hiyo fomu, safu zinazoingia na masasisho ya seva ndani yake yanafanya kazi ikiwa wazi.

```heex
<.sheet id="filters" side="end" open={@filtering} on_open_change="filtering">
  <.sheet_trigger for="filters" variant="outline">Vichujio</.sheet_trigger>
  <.sheet_content for="filters">
    <.sheet_header>
      <.sheet_title for="filters">Vichujio</.sheet_title>
      <.sheet_description for="filters">Punguza orodha.</.sheet_description>
    </.sheet_header>
    …
    <.sheet_footer>
      <.sheet_close for="filters"><.button variant="outline">Tayari</.button></.sheet_close>
    </.sheet_footer>
  </.sheet_content>
</.sheet>
```

`side` ni `start`, `end` (kwa kawaida), `top` au `bottom`. `start` na `end` hufuata mwelekeo wa ukurasa: kwenye ukurasa wa kulia-kwenda-kushoto `end` ni ukingo wa kushoto. Paneli ina pembe za mraba na inagusa ukingo wake, ikiwa na mpaka wa 1 px upande wa ndani tu. Paneli ya pembeni ni `w-3/4`, isiyozidi `sm:max-w-sm`; ya juu au ya chini ina upana wa ukurasa na urefu wa maudhui yake. Kubadilisha upana, tumia `data-[side=right]:sm:max-w-md` na `data-[side=left]:sm:max-w-md`.

Kila sehemu inapokea `for`, yaani `id` ya `sheet` yake, na kutengeneza `id` yake kutoka kwake (`filters-content`, `filters-title`…), kwa sababu UI SDK inahitaji `id` thabiti kutoka kwa seva kwenye kila sehemu. Maudhui yamo ndani ya eneo (`filters-viewport`) linalotolewa na seva; vinginevyo UI SDK ingeweka eneo lake, na sasisho linalofuata lingeyatoa maudhui humo.

`sheet_title` inahitajika ndani ya `sheet_content`: UI SDK inaelekeza `aria-labelledby` ya maudhui kwake. `sheet_description` inakuwa `aria-describedby`.

### Kufungua na kufunga

- Mtumiaji huifungua kwa kitufe cha kufungua, na huifunga kwa Escape, kubofya nje, kuivuta kuelekea ukingo wake, kitufe cha kufunga pembeni au `sheet_close`.
- Seva ndiyo inayomiliki `open`. Ikibadilisha, paneli hufunguka au hufungwa bila tukio lolote kurudi. `MojaUI.JS.open("#filters")` na `MojaUI.JS.close("#filters")` hufanya hivyo hivyo kwenye kivinjari tu.
- Mtumiaji akiifungua au kuifunga, `on_open_change` inapokea `%{"id" => "filters", "open" => false}`.

## Marejeo ya API

### `<.sheet>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | `id` ya paneli. Kila sehemu inaipokea kama `for` na kutengeneza `id` yake kutoka kwake. |
| `side` | `"start" \| "end" \| "top" \| "bottom"` | `"end"` | ukingo inakotokea. `start` na `end` hufuata mwelekeo wa ukurasa. |
| `open` | `boolean` | `false` | kama paneli iko wazi. Seva ndiyo inayoimiliki; ikibadilisha, hakuna tukio linalorudi. |
| `on_open_change` | `any` | `nil` | jina la tukio au `%JS{}`, linalotumwa mtumiaji akifungua au kufunga: `%{"id" => id, "open" => boolean}`. |
| `target` | `any` | `nil` | `phx-target` ya `on_open_change`. |
| `class` | `any` | `nil` | madarasa ya ziada kwenye kifuniko, ambacho ni `display: contents`. |
| `rest` | `global` | `—` | sifa nyingine kwenye kifuniko. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | sehemu za paneli. |

### `<.sheet_trigger>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `sheet` ambayo sehemu hii ni yake. |
| `variant` | `string` | `"default"` | mwonekano wa kitufe, kama kwenye `button`: `default`, `outline`, `secondary`, `ghost`… |
| `size` | `string` | `"default"` | ukubwa wa kitufe, kama kwenye `button`. |
| `label` | `string` | `nil` | jina la kitufe kwa teknolojia saidizi. Linahitajika kitufe kikionyesha aikoni tu. |
| `class` | `any` | `nil` | madarasa ya ziada kwenye kitufe. |
| `rest` | `global` | `—` | sifa nyingine kwenye kitufe. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya kitufe. |

### `<.sheet_close>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `sheet` ambayo sehemu hii ni yake. |
| `id` | `string` | `nil` | kwa kawaida ni `"<for>-close"`. Kila `sheet_close` nyingine ndani ya paneli moja ipewe `id` yake. |
| `class` | `any` | `nil` | madarasa ya ziada kwenye sehemu. |
| `rest` | `global` | `—` | sifa nyingine kwenye sehemu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kitufe kimoja (`<.button>` au `<button>`), kinachofunga paneli. |

### `<.sheet_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `sheet` ambayo sehemu hii ni yake. |
| `show_close` | `boolean` | `true` | huonyesha kitufe cha kufunga pembeni. |
| `close_label` | `string` | `nil` | jina la kitufe cha kufunga kwa teknolojia saidizi. Kwa kawaida ni neno "Funga" lililotafsiriwa. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine kwenye maudhui. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya paneli. |

### `<.sheet_header>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kichwa na maelezo. |

### `<.sheet_footer>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | vitufe vya mwisho. |

### `<.sheet_title>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `sheet` ambayo sehemu hii ni yake. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kichwa cha paneli. |

### `<.sheet_description>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `sheet` ambayo sehemu hii ni yake. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maelezo ya paneli. |

## Marejeo ya API (Go)

### `ui.Sheet`

`Sheet(p SheetProps)`

Sheet is a slide-over panel anchored to an edge of the viewport.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Side` | `string` | ukingo inakotokea. `start` na `end` hufuata mwelekeo wa ukurasa. |
| `Open` | `bool` | kama paneli iko wazi. Seva ndiyo inayoimiliki; ikibadilisha, hakuna tukio linalorudi. |
| `OnOpenChange` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
| `Class` | `string` | madarasa ya ziada kwenye kifuniko, ambacho ni `display: contents`. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SheetTrigger`

`SheetTrigger(p SheetTriggerProps)`

SheetTrigger is the button that opens the sheet.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `For` | `string` | `id` ya `sheet` ambayo sehemu hii ni yake. |
| `Variant` | `string` |  |
| `Size` | `string` | ukubwa wa kitufe, kama kwenye `button`. |
| `Label` | `string` | jina la kitufe kwa teknolojia saidizi. Linahitajika kitufe kikionyesha aikoni tu. |
| `Class` | `string` | madarasa ya ziada kwenye kitufe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SheetClose`

`SheetClose(p SheetPartProps)`

SheetClose wraps one button, which closes the sheet.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `For` | `string` | `id` ya `sheet` ambayo sehemu hii ni yake. |
| `ID` | `string` | ID replaces the id made from For. A second SheetClose needs one. |
| `Class` | `string` | madarasa ya ziada kwenye sehemu. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SheetContent`

`SheetContent(p SheetContentProps)`

SheetContent is the sliding panel. It needs a SheetTitle inside.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `For` | `string` | `id` ya `sheet` ambayo sehemu hii ni yake. |
| `HideClose` | `bool` |  |
| `CloseLabel` | `string` | jina la kitufe cha kufunga kwa teknolojia saidizi. Kwa kawaida ni neno "Funga" lililotafsiriwa. |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SheetHeader`

`SheetHeader(p PartProps)`

SheetHeader groups the title and description of a Sheet.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SheetFooter`

`SheetFooter(p PartProps)`

SheetFooter holds the actions at the bottom of a Sheet.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SheetTitle`

`SheetTitle(p SheetPartProps)`

SheetTitle names the sheet.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `For` | `string` | `id` ya `sheet` ambayo sehemu hii ni yake. |
| `ID` | `string` | ID replaces the id made from For. A second SheetClose needs one. |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SheetDescription`

`SheetDescription(p SheetPartProps)`

SheetDescription describes the sheet.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `For` | `string` | `id` ya `sheet` ambayo sehemu hii ni yake. |
| `ID` | `string` | ID replaces the id made from For. A second SheetClose needs one. |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: Dialog (Modal)

| Kitufe | Kitendo |
| --- | --- |
| `Tab` | Huhamishia kitovu kwenye kipengele kinachofuata ndani ya paneli; kutoka cha mwisho, hurudi cha kwanza |
| `Shift + Tab` | Huhamishia kitovu kwenye kipengele kilichotangulia ndani ya paneli; kutoka cha kwanza, huenda cha mwisho |
| `Escape` | Hufunga paneli na kurudisha kitovu kwenye kitufe cha kufungua |
