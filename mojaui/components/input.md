# Input

A single-line text field in shadcn's box, with the form field's id, name, value and error state.

```elixir
defmodule MyAppWeb.InputField do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.field
        :let={c}
        id={"#{@id}-shop"}
        label="Shop name"
        description="Customers see this on every receipt."
      >
        <.input {c} name="shop" placeholder="For example, Corner Supplies" />
      </.field>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputField() {
	{{
		shop := ui.FieldProps{
			ID:          "example-shop",
			Name:        "shop",
			Label:       "Shop name",
			Description: "Customers see this on every receipt.",
		}
	}}
	<div id="example" class="w-full max-w-sm">
		@ui.Field(shop) {
			@ui.Input(ui.InputProps{
				Control: shop.Control(),
				Attrs:   templ.Attributes{"placeholder": "For example, Corner Supplies"},
			})
		}
	</div>
}
```

## Installation

```bash
mix moja_ui.add input
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

Import `input/1`, then give it a form field, or a `name` of its own. Every input needs a name a screen reader can say: a label, a `field/1` around it, or `aria-label`.

```heex
<.label for="email">Email</.label>
<.input id="email" name="email" type="email" autocomplete="email" />
```

## Input or textarea

Use `input/1` for one line. For several lines use `textarea/1`, and for a list of fixed answers use `select/1` or `native_select/1`.

## Examples

### Field group

Several fields stacked with even spacing make a small form.

```elixir
defmodule MyAppWeb.InputFieldGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <.field :let={c} id={"#{@id}-name"} label="Name">
        <.input {c} name="name" autocomplete="name" />
      </.field>
      <.field
        :let={c}
        id={"#{@id}-email"}
        label="Email"
        description="We send the receipt here."
      >
        <.input {c} name="email" type="email" autocomplete="email" />
      </.field>
      <div class="flex gap-2">
        <.button type="button">Save</.button>
        <.button type="button" variant="outline">Cancel</.button>
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputFieldGroup() {
	{{
		name := ui.FieldProps{ID: "example-name", Name: "name", Label: "Name"}
		email := ui.FieldProps{
			ID:          "example-email",
			Name:        "email",
			Label:       "Email",
			Description: "We send the receipt here.",
		}
	}}
	<div id="example" class="grid w-full max-w-sm gap-6">
		@ui.Field(name) {
			@ui.Input(ui.InputProps{Control: name.Control(), Attrs: templ.Attributes{"autocomplete": "name"}})
		}
		@ui.Field(email) {
			@ui.Input(ui.InputProps{Control: email.Control(), Type: "email", Attrs: templ.Attributes{"autocomplete": "email"}})
		}
		<div class="flex gap-2">
			@ui.Button(ui.ButtonProps{Type: "button"}) {
				Save
			}
			@ui.Button(ui.ButtonProps{Type: "button", Variant: "outline"}) {
				Cancel
			}
		</div>
	</div>
}
```

### Input

The default and small heights.

```elixir
defmodule MyAppWeb.InputBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-email"}>Email</.label>
        <.input
          id={"#{@id}-email"}
          type="email"
          autocomplete="email"
          placeholder="name@example.com"
        />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-small"}>Small</.label>
        <.input
          id={"#{@id}-small"}
          size="sm"
          placeholder="A shorter input, h-8"
        />
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputBasic() {
	<div id="example" class="grid w-full max-w-sm gap-6">
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-email"}) {
				Email
			}
			@ui.Input(ui.InputProps{
				Control: ui.Control{ID: "example-email"},
				Type:    "email",
				Attrs: templ.Attributes{
					"autocomplete": "email",
					"placeholder":  "name@example.com",
				},
			})
		</div>
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-small"}) {
				Small
			}
			@ui.Input(ui.InputProps{
				Control: ui.Control{ID: "example-small"},
				Size:    "sm",
				Attrs:   templ.Attributes{"placeholder": "A shorter input, h-8"},
			})
		</div>
	</div>
}
```

### Input types

One component covers the text-like input types of the browser.

```elixir
defmodule MyAppWeb.InputTypes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns, :types, [
        {"text", "Text", "Your name"},
        {"email", "Email", "name@example.com"},
        {"password", "Password",
         "At least 8 characters"},
        {"number", "Number", "0"},
        {"search", "Search", "Search…"},
        {"tel", "Telephone", "+255 700 000 000"},
        {"url", "Website", "https://"},
        {"date", "Date", nil},
        {"time", "Time", nil},
        {"file", "File", nil}
      ])

    ~H"""
    <div id={@id} class="grid w-full max-w-2xl gap-6 sm:grid-cols-2">
      <div :for={{type, label, placeholder} <- @types} class="grid gap-2">
        <.label for={"#{@id}-#{type}"}>{label}</.label>
        <.input id={"#{@id}-#{type}"} type={type} placeholder={placeholder} />
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputTypes() {
	{{
		types := []struct{ typ, label, placeholder string }{
			{"text", "Text", "Your name"},
			{"email", "Email", "name@example.com"},
			{"password", "Password", "At least 8 characters"},
			{"number", "Number", "0"},
			{"search", "Search", "Search…"},
			{"tel", "Telephone", "+255 700 000 000"},
			{"url", "Website", "https://"},
			{"date", "Date", ""},
			{"time", "Time", ""},
			{"file", "File", ""},
		}
	}}
	<div id="example" class="grid w-full max-w-2xl gap-6 sm:grid-cols-2">
		for _, t := range types {
			<div class="grid gap-2">
				@ui.Label(ui.LabelProps{For: "example-" + t.typ}) {
					{ t.label }
				}
				if t.placeholder != "" {
					@ui.Input(ui.InputProps{
						Control: ui.Control{ID: "example-" + t.typ},
						Type:    t.typ,
						Attrs:   templ.Attributes{"placeholder": t.placeholder},
					})
				} else {
					@ui.Input(ui.InputProps{
						Control: ui.Control{ID: "example-" + t.typ},
						Type:    t.typ,
					})
				}
			</div>
		}
	</div>
}
```

### Disabled

A disabled input cannot be focused or changed.

```elixir
defmodule MyAppWeb.InputDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <.input
        id={"#{@id}-bare"}
        disabled
        aria-label="Email"
        placeholder="Email"
      />
      <div class="group grid gap-2" data-disabled="true">
        <.label for={"#{@id}-labelled"}>
          Email, dimmed with its input
        </.label>
        <.input
          id={"#{@id}-labelled"}
          disabled
          value="name@example.com"
        />
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputDisabled() {
	<div id="example" class="grid w-full max-w-sm gap-6">
		@ui.Input(ui.InputProps{
			Control: ui.Control{ID: "example-bare", Disabled: true},
			Attrs: templ.Attributes{
				"aria-label":  "Email",
				"placeholder": "Email",
			},
		})
		<div class="group grid gap-2" data-disabled="true">
			@ui.Label(ui.LabelProps{For: "example-labelled"}) {
				Email, dimmed with its input
			}
			@ui.Input(ui.InputProps{
				Control: ui.Control{ID: "example-labelled", Value: "name@example.com", Disabled: true},
			})
		</div>
	</div>
}
```

### Invalid

An error turns the border to the danger colour and is read out with the input.

```elixir
defmodule MyAppWeb.InputInvalid do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:errors, fn ->
       ["Enter an address like name@example.com."]
     end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.field :let={c} id={"#{@id}-email"} label="Email" errors={@errors}>
        <.input {c} name="email" type="email" value="name@" />
      </.field>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputInvalid() {
	{{
		email := ui.FieldProps{
			ID:     "example-email",
			Name:   "email",
			Value:  "name@",
			Label:  "Email",
			Errors: []string{"Enter an address like name@example.com."},
		}
	}}
	<div id="example" class="w-full max-w-sm">
		@ui.Field(email) {
			@ui.Input(ui.InputProps{Control: email.Control(), Type: "email"})
		}
	</div>
}
```

### File

A file input keeps the browser's own picker inside the same box.

```elixir
defmodule MyAppWeb.InputFile do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.field
        :let={c}
        id={"#{@id}-logo"}
        label="Logo"
        description="PNG or SVG, up to 1 MB."
      >
        <.input {c} name="logo" type="file" accept="image/png,image/svg+xml" />
      </.field>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputFile() {
	{{
		logo := ui.FieldProps{
			ID:          "example-logo",
			Name:        "logo",
			Label:       "Logo",
			Description: "PNG or SVG, up to 1 MB.",
		}
	}}
	<div id="example" class="w-full max-w-sm">
		@ui.Field(logo) {
			@ui.Input(ui.InputProps{
				Control: logo.Control(),
				Type:    "file",
				Attrs:   templ.Attributes{"accept": "image/png,image/svg+xml"},
			})
		}
	</div>
}
```

### Inline with a button

An input and a button on one line, for a search or a sign-up.

```elixir
defmodule MyAppWeb.InputInline do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Input

  @impl true
  def render(assigns) do
    ~H"""
    <form id={@id} class="flex w-full max-w-sm items-center gap-2" onsubmit="return false">
      <.input
        name="email"
        type="email"
        aria-label="Email"
        placeholder="name@example.com"
      />
      <.button type="submit">Subscribe</.button>
    </form>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputInline() {
	<form id="example" class="flex w-full max-w-sm items-center gap-2" onsubmit="return false">
		@ui.Input(ui.InputProps{
			Control: ui.Control{Name: "email"},
			Type:    "email",
			Attrs: templ.Attributes{
				"aria-label":  "Email",
				"placeholder": "name@example.com",
			},
		})
		@ui.Button(ui.ButtonProps{Type: "submit"}) {
			Subscribe
		}
	</form>
}
```

### Grid

Short fields sit side by side and stack on a phone.

```elixir
defmodule MyAppWeb.InputGrid do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-md gap-4 sm:grid-cols-2">
      <.field :let={c} id={"#{@id}-first"} label="First name">
        <.input {c} name="first" autocomplete="given-name" />
      </.field>
      <.field :let={c} id={"#{@id}-last"} label="Last name">
        <.input {c} name="last" autocomplete="family-name" />
      </.field>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputGrid() {
	{{
		first := ui.FieldProps{ID: "example-first", Name: "first", Label: "First name"}
		last := ui.FieldProps{ID: "example-last", Name: "last", Label: "Last name"}
	}}
	<div id="example" class="grid w-full max-w-md gap-4 sm:grid-cols-2">
		@ui.Field(first) {
			@ui.Input(ui.InputProps{Control: first.Control(), Attrs: templ.Attributes{"autocomplete": "given-name"}})
		}
		@ui.Field(last) {
			@ui.Input(ui.InputProps{Control: last.Control(), Attrs: templ.Attributes{"autocomplete": "family-name"}})
		}
	</div>
}
```

### Required

The required attribute is passed to the input. Say it in words too, not with a mark alone.

```elixir
defmodule MyAppWeb.InputRequired do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.field :let={c} id={"#{@id}-phone"} label="Phone number (required)">
        <.input {c} name="phone" type="tel" autocomplete="tel" required />
      </.field>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputRequired() {
	{{ phone := ui.FieldProps{ID: "example-phone", Name: "phone", Label: "Phone number (required)"} }}
	<div id="example" class="w-full max-w-sm">
		@ui.Field(phone) {
			@ui.Input(ui.InputProps{
				Control: phone.Control(),
				Type:    "tel",
				Attrs:   templ.Attributes{"autocomplete": "tel", "required": true},
			})
		}
	</div>
}
```

### With a badge

A badge beside the label marks a field as new or optional.

```elixir
defmodule MyAppWeb.InputBadge do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-2">
      <div class="flex items-center gap-2">
        <.label for={"#{@id}-code"}>Discount code</.label>
        <.badge variant="secondary" class="ms-auto">Optional</.badge>
      </div>
      <.input id={"#{@id}-code"} name="code" />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputBadge() {
	<div id="example" class="grid w-full max-w-sm gap-2">
		<div class="flex items-center gap-2">
			@ui.Label(ui.LabelProps{For: "example-code"}) {
				Discount code
			}
			@ui.Badge(ui.BadgeProps{Variant: "secondary", Class: "ms-auto"}) {
				Optional
			}
		</div>
		@ui.Input(ui.InputProps{Control: ui.Control{ID: "example-code", Name: "code"}})
	</div>
}
```

### Input group

Put an icon, a unit or a button inside the box.

```elixir
defmodule MyAppWeb.InputInputGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.input_group>
        <.input_group_input
          name="q"
          aria-label="Search orders"
          placeholder="Search orders"
        />
        <.input_group_addon><.icon name="search" /></.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputInputGroup() {
	<div id="example" class="w-full max-w-sm">
		@ui.InputGroup(ui.InputGroupProps{}) {
			@ui.InputGroupInput(ui.InputGroupInputProps{
				Control: ui.Control{Name: "q"},
				Attrs: templ.Attributes{
					"aria-label":  "Search orders",
					"placeholder": "Search orders",
				},
			})
			@ui.InputGroupAddon(ui.InputGroupAddonProps{}) {
				@ui.Icon(ui.IconProps{Name: "search"})
			}
		}
	</div>
}
```

### Button group

Join the input and its button into one control.

```elixir
defmodule MyAppWeb.InputButtonGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.ButtonGroup
  import MyAppWeb.Components.UI.Input

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.button_group label="Track a parcel" class="w-full">
        <.input
          name="parcel"
          aria-label="Parcel number"
          placeholder="Parcel number"
        />
        <.button variant="outline">Track</.button>
      </.button_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputButtonGroup() {
	<div id="example" class="w-full max-w-sm">
		@ui.ButtonGroup(ui.ButtonGroupProps{Label: "Track a parcel", Class: "w-full"}) {
			@ui.Input(ui.InputProps{
				Control: ui.Control{Name: "parcel"},
				Attrs: templ.Attributes{
					"aria-label":  "Parcel number",
					"placeholder": "Parcel number",
				},
			})
			@ui.Button(ui.ButtonProps{Variant: "outline"}) {
				Track
			}
		}
	</div>
}
```

### In a form

The server checks as you type and on submit, and shows errors under the field.

```elixir
defmodule MyAppWeb.InputForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:form, fn -> to_form(%{}, as: "contact") end)
     |> assign_new(:saved, fn -> false end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.form
        for={@form}
        id={"#{@id}-form"}
        phx-change="validate"
        phx-submit="save"
        phx-target={@myself}
        class="grid gap-4"
      >
        <.field :let={c} field={@form[:email]} label="Email">
          <.input {c} type="email" />
        </.field>
        <.button type="submit" class="w-fit">Send link</.button>
        <p :if={@saved} role="status" class="text-sm font-medium">
          Check your inbox.
        </p>
      </.form>
    </div>
    """
  end

  @impl true
  def handle_event("validate", %{"contact" => params}, socket),
    do: {:noreply, assign(socket, saved: false, form: check(params))}

  def handle_event("save", %{"contact" => params}, socket) do
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)
    form = check(params)
    {:noreply, assign(socket, form: form, saved: form.errors == [])}
  end

  defp check(params) do
    errors =
      if String.contains?(params["email"] || "", "@"),
        do: [],
        else: [email: {"has invalid format", [validation: :format]}]

    to_form(params, as: "contact", errors: errors)
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"net/url"
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openInputForm() Example { return &inputForm{} }

type inputForm struct {
	email     string
	saved     bool
	form      url.Values
	submitted bool
}

func (f *inputForm) handle(e *Event) {
	f.email = e.get("contact[email]")
	f.form = e.Form
	switch e.Name {
	case "validate":
		f.saved = false
		f.submitted = false
	case "save":
		f.submitted = true
		f.saved = strings.Contains(f.email, "@")
	}
}

templ (f *inputForm) view() {
	{{
		var errs []string
		if (f.submitted || moja.Used(f.form, "contact[email]")) && !strings.Contains(f.email, "@") {
			errs = []string{"has invalid format"}
		}
		email := ui.FieldProps{
			ID:     "contact_email",
			Name:   "contact[email]",
			Value:  f.email,
			Label:  "Email",
			Errors: errs,
		}
	}}
	<div id="example" class="w-full max-w-sm">
		<form
			id="example-form"
			{ moja.On("change", moja.Post("validate"))... }
			{ moja.On("submit", moja.Post("save"))... }
			class="grid gap-4"
		>
			@ui.Field(email) {
				@ui.Input(ui.InputProps{Control: email.Control(), Type: "email"})
			}
			@ui.Button(ui.ButtonProps{Type: "submit", Class: "w-fit"}) {
				Send link
			}
			if f.saved {
				<p role="status" class="text-sm font-medium">
					Check your inbox.
				</p>
			}
		</form>
	</div>
}
```

### Looks

A border, a grey ground or one line below, and two other heights.

```elixir
defmodule MyAppWeb.InputLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-outline"}>Outline</.label>
        <.input
          id={"#{@id}-outline"}
          variant="outline"
          placeholder="Your name"
        />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-filled"}>Filled</.label>
        <.input
          id={"#{@id}-filled"}
          variant="filled"
          placeholder="Your name"
        />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-underline"}>Underline</.label>
        <.input
          id={"#{@id}-underline"}
          variant="underline"
          placeholder="Your name"
        />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-small"}>Small</.label>
        <.input id={"#{@id}-small"} size="sm" placeholder="Your name" />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-large"}>Large</.label>
        <.input id={"#{@id}-large"} size="lg" placeholder="Your name" />
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputLooks() {
	<div id="example" class="grid w-full max-w-sm gap-6">
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-outline"}) {
				Outline
			}
			@ui.Input(ui.InputProps{
				Control: ui.Control{ID: "example-outline"},
				Variant: "outline",
				Attrs:   templ.Attributes{"placeholder": "Your name"},
			})
		</div>
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-filled"}) {
				Filled
			}
			@ui.Input(ui.InputProps{
				Control: ui.Control{ID: "example-filled"},
				Variant: "filled",
				Attrs:   templ.Attributes{"placeholder": "Your name"},
			})
		</div>
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-underline"}) {
				Underline
			}
			@ui.Input(ui.InputProps{
				Control: ui.Control{ID: "example-underline"},
				Variant: "underline",
				Attrs:   templ.Attributes{"placeholder": "Your name"},
			})
		</div>
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-small"}) {
				Small
			}
			@ui.Input(ui.InputProps{
				Control: ui.Control{ID: "example-small"},
				Size:    "sm",
				Attrs:   templ.Attributes{"placeholder": "Your name"},
			})
		</div>
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-large"}) {
				Large
			}
			@ui.Input(ui.InputProps{
				Control: ui.Control{ID: "example-large"},
				Size:    "lg",
				Attrs:   templ.Attributes{"placeholder": "Your name"},
			})
		</div>
	</div>
}
```

### Right to left

Text starts at the right and the label follows it.

```elixir
defmodule MyAppWeb.InputRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="w-full max-w-sm">
      <.field
        :let={c}
        id={"#{@id}-name"}
        label="اسم المتجر"
        description="يظهر على كل إيصال."
      >
        <.input {c} name="shop_ar" placeholder="متجر الزاوية" />
      </.field>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ inputRTL() {
	{{
		shop := ui.FieldProps{
			ID:          "example-name",
			Name:        "shop_ar",
			Label:       "اسم المتجر",
			Description: "يظهر على كل إيصال.",
		}
	}}
	<div id="example" dir="rtl" lang="ar" class="w-full max-w-sm">
		@ui.Field(shop) {
			@ui.Input(ui.InputProps{
				Control: shop.Control(),
				Attrs:   templ.Attributes{"placeholder": "متجر الزاوية"},
			})
		}
	</div>
}
```

## About

Markup only, no JavaScript. It renders a native `<input>`, so the browser's
own editing, autofill, validation and keyboard behaviour all work. It names no
APG pattern.

`type` is one of the text-like types (`text`, `email`, `password`, `number`,
`search`, `tel`, `url`, `date`, `time`, `datetime-local`, `file`). A select, a
checkbox or a multi-line field is its own component.

The box is shadcn's: `h-9 w-full rounded-md border border-input bg-transparent
px-3 py-1 shadow-xs`, the same box as a select trigger, so the two line up in
one column. `size="sm"` gives `h-8`.

`variant` is the look of the box: `outline` (a border, the default), `filled` (a
grey ground) or `underline` (one line below). `size` is `sm`, `default` or `lg`.
The names are the same on `input`, `textarea`, `native_select`, `number_input`,
`password_input` and `phone_input`, so the fields of one form can match.

Pass `field={@form[:email]}` and the id, name and value come from the form
field. When the field has been used and has errors, the input gets
`aria-invalid="true"` and the destructive border. Inside `<.field>` the label,
the description and the error text are wired for you:

    <.field :let={c} field={@form[:email]} label="Email">
      <.input {c} type="email" autocomplete="email" />
    </.field>

A bare input needs a name for assistive technology: a `<.label for={id}>`, or
`aria-label` in the attributes.

Focus: a text field keeps `outline-none` and draws an inset 1.5 px ring in the
full-strength `--ring` colour, instead of shadcn's half-opacity 3 px ring,
which fails the 3:1 contrast WCAG asks of a focus indicator.

## API Reference

### `<.input>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `name` | `string` | `—` | The name the browser sends. With `field`, it comes from the field. |
| `value` | `any` | `—` | The current value. With `field`, it comes from the field. Ignored for `type="file"`. |
| `field` | `Phoenix.HTML.FormField` | `—` | A form field, such as `@form[:email]`. Gives id, name, value and `aria-invalid`. |
| `type` | `"text" \| "email" \| "password" \| "number" \| "search" \| "tel" \| "url" \| "date" \| "time" \| "datetime-local" \| "file"` | `"text"` |  |
| `variant` | `"outline" \| "filled" \| "underline"` | `"outline"` | The look of the box: `outline` has a border, `filled` a grey ground and `underline` one line below. The same names on every text field. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | `default` is `h-9` (36 px), `sm` is `h-8` and `lg` is `h-10`. |
| `disabled` | `boolean` | `false` |  |
| `class` | `any` | `nil` | Merged after the base classes, so the caller wins. |
| `rest` | `global` | `—` | Spread on the `input`: `placeholder`, `autocomplete`, `aria-*` (such as `aria-describedby`), `phx-*`. |

## API Reference (Go)

### `ui.Input`

`Input(p InputProps)`

Input is a single-line text field.

| Field | Type | Description |
| --- | --- | --- |
| `Control.ID` | `string` | The id of the control, which its label points to. |
| `Control.Name` | `string` | The name of the field in the form. |
| `Control.Value` | `string` | The value it shows. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Whether the value is wrong. |
| `Control.Disabled` | `bool` | Whether it is switched off. |
| `Type` | `string` | Type is one of the text-like types of an input. text is the default. |
| `Variant` | `string` | outline, filled or underline. |
| `Size` | `string` | sm, default or lg. |
| `Class` | `string` | Merged after the base classes, so the caller wins. |
| `Attrs` | `templ.Attributes` | Attrs are spread on the input: placeholder, autocomplete, required, hx-*. |

## Keyboard

Pattern: none

No keys of its own. The browser's text editing keys apply.
