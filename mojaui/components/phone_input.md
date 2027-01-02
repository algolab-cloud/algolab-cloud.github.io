# Phone Input

A phone number with a searchable country list, shown in groups and sent in the international E.164 form.

```elixir
defmodule MyAppWeb.PhoneInputBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.PhoneInput

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xs gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-phone"}>Phone number</.label>
        <.phone_input id={"#{@id}-phone"} name="phone" value="+255712345678" />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-other"}>Another number</.label>
        <.phone_input id={"#{@id}-other"} name="other" placeholder="712 345 678" />
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ phoneInputBasic() {
	<div id="example" class="grid w-full max-w-xs gap-6">
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-phone"}) {
				Phone number
			}
			@ui.PhoneInput(ui.PhoneInputProps{
				Control: ui.Control{ID: "example-phone", Name: "phone", Value: "+255712345678"},
			})
		</div>
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-other"}) {
				Another number
			}
			@ui.PhoneInput(ui.PhoneInputProps{
				Control: ui.Control{ID: "example-other", Name: "other"},
				Attrs:   templ.Attributes{"placeholder": "712 345 678"},
			})
		</div>
	</div>
}
```

## Installation

```bash
mix moja_ui.add phone_input
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.label for="phone">Phone number</.label>
<.phone_input id="phone" name="phone" default_country="TZ" />
```

## The value

The form receives the number with its country code, such as `+255700000000`. Validate it on the server; the input does not promise the number exists.

## Examples

### A short list, another first

Offer only the countries you serve.

```elixir
defmodule MyAppWeb.PhoneInputCountries do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.PhoneInput

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xs gap-2">
      <.label for={"#{@id}-mobile"}>Mobile money number</.label>
      <.phone_input
        id={"#{@id}-mobile"}
        name="mobile"
        default_country="KE"
        countries={~w(KE TZ UG RW)}
      />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ phoneInputCountries() {
	<div id="example" class="grid w-full max-w-xs gap-2">
		@ui.Label(ui.LabelProps{For: "example-mobile"}) {
			Mobile money number
		}
		@ui.PhoneInput(ui.PhoneInputProps{
			Control:        ui.Control{ID: "example-mobile", Name: "mobile"},
			DefaultCountry: "KE",
			Countries:      []string{"KE", "TZ", "UG", "RW"},
		})
	</div>
}
```

### In a form

The server validates the number in a form.

```elixir
defmodule MyAppWeb.PhoneInputForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.PhoneInput

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{"phone" => ""}, as: "booking") end)
     |> assign_new(:saved, fn -> nil end)}
  end

  @impl true
  def handle_event("validate", %{"booking" => params}, socket) do
    {:noreply, assign(socket, form: to_form(params, as: "booking", errors: errors(params)))}
  end

  def handle_event("save", %{"booking" => params}, socket) do
    # A submit counts the field as used, so its error shows.
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)

    case errors(params) do
      [] ->
        {:noreply, assign(socket, saved: params["phone"], form: to_form(params, as: "booking"))}

      errors ->
        {:noreply,
         assign(socket, saved: nil, form: to_form(params, as: "booking", errors: errors))}
    end
  end

  defp errors(%{"phone" => ""}), do: [phone: {"can't be blank", []}]
  defp errors(_params), do: []

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs">
      <.form
        for={@form}
        id={"#{@id}-form"}
        phx-change="validate"
        phx-submit="save"
        phx-target={@myself}
        class="grid gap-6"
      >
        <.field
          :let={c}
          field={@form[:phone]}
          label="Phone number"
          description="We send the receipt to it."
        >
          <.phone_input {c} />
        </.field>
        <.button type="submit" class="w-fit">Save</.button>
        <p :if={@saved} id={"#{@id}-saved"} role="status" class="text-sm font-medium">
          Saved: <span dir="ltr">{@saved}</span>
        </p>
      </.form>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"net/url"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openPhoneInputForm() Example { return &phoneInputForm{} }

type phoneInputForm struct {
	phone, saved string
	submitted    bool
	used         url.Values
}

func (f *phoneInputForm) handle(e *Event) {
	f.used = e.Form
	switch e.Name {
	case "validate":
		f.phone = e.get("booking[phone]")
	case "save":
		f.phone = e.get("booking[phone]")
		f.submitted = true
		if f.phone != "" {
			f.saved = f.phone
		} else {
			f.saved = ""
		}
	}
}

templ (f *phoneInputForm) view() {
	{{
		field := ui.FieldProps{
			ID:          "booking_phone",
			Name:        "booking[phone]",
			Value:       f.phone,
			Label:       "Phone number",
			Description: "We send the receipt to it.",
		}
		if f.phone == "" && (f.submitted || moja.Used(f.used, "booking[phone]")) {
			field.Errors = []string{"can't be blank"}
		}
	}}
	<div id="example" class="w-full max-w-xs">
		<form
			id="example-form"
			{ moja.On("change", moja.Post("validate"))... }
			{ moja.On("submit", moja.Post("save"))... }
			class="grid gap-6"
		>
			@ui.Field(field) {
				@ui.PhoneInput(ui.PhoneInputProps{Control: field.Control()})
			}
			@ui.Button(ui.ButtonProps{Type: "submit", Class: "w-fit"}) {
				Save
			}
			if f.saved != "" {
				<p id="example-saved" role="status" class="text-sm font-medium">
					Saved: <span dir="ltr">{ f.saved }</span>
				</p>
			}
		</form>
	</div>
}
```

### Value set by the server

A number set by the server picks its country.

```elixir
defmodule MyAppWeb.PhoneInputServerValue do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.PhoneInput

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, value: nil, changes: 0)}

  @impl true
  def handle_event("set", %{"to" => value}, socket) do
    {:noreply, assign(socket, :value, if(value == "", do: nil, else: value))}
  end

  # phx-change on the form: the person's typing.
  def handle_event("changed", %{"number" => value}, socket) do
    {:noreply, assign(socket, value: value, changes: socket.assigns.changes + 1)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-xs flex-col gap-4">
      <form id={"#{@id}-form"} phx-change="changed" phx-target={@myself} class="grid gap-2">
        <.label id={"#{@id}-number-label"} for={"#{@id}-number"}>
          Contact number
        </.label>
        <.phone_input id={"#{@id}-number"} name="number" value={@value} />
      </form>
      <div class="flex flex-wrap gap-2">
        <.button
          variant="outline"
          size="sm"
          id={"#{@id}-set"}
          phx-click="set"
          phx-value-to="+254712000111"
          phx-target={@myself}
        >
          Set a Kenyan number
        </.button>
        <.button
          variant="outline"
          size="sm"
          id={"#{@id}-clear"}
          phx-click="set"
          phx-value-to=""
          phx-target={@myself}
        >
          Clear
        </.button>
      </div>
      <p class="text-sm text-muted-foreground">
        Value on the server:
        <span id={"#{@id}-value"} dir="ltr" class="font-medium text-foreground">{@value}</span>
        <span id={"#{@id}-changes"} class="sr-only">{@changes}</span>
        <span id={"#{@id}-tick"} class="sr-only">{@tick}</span>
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
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openPhoneInputServerValue() Example { return &phoneInputServerValue{} }

type phoneInputServerValue struct {
	value          string
	changes, count int
}

func (s *phoneInputServerValue) tick(n int) { s.count = n }

func (s *phoneInputServerValue) handle(e *Event) {
	switch e.Name {
	case "set":
		s.value = e.get("to")
	case "changed":
		s.value = e.get("number")
		s.changes++
	}
}

templ (s *phoneInputServerValue) view() {
	<div id="example" class="flex w-full max-w-xs flex-col gap-4">
		<form id="example-form" { moja.On("change", moja.Post("changed"))... } class="grid gap-2">
			@ui.Label(ui.LabelProps{ID: "example-number-label", For: "example-number"}) {
				Contact number
			}
			@ui.PhoneInput(ui.PhoneInputProps{
				Control: ui.Control{ID: "example-number", Name: "number", Value: s.value},
			})
		</form>
		<div class="flex flex-wrap gap-2">
			@ui.Button(ui.ButtonProps{
				Variant: "outline", Size: "sm", ID: "example-set",
				Attrs: moja.Attrs(moja.OnClick(moja.Post("set")), templ.Attributes{"phx-value-to": "+254712000111"}),
			}) {
				Set a Kenyan number
			}
			@ui.Button(ui.ButtonProps{
				Variant: "outline", Size: "sm", ID: "example-clear",
				Attrs: moja.Attrs(moja.OnClick(moja.Post("set")), templ.Attributes{"phx-value-to": ""}),
			}) {
				Clear
			}
		</div>
		<p class="text-sm text-muted-foreground">
			Value on the server:
			<span id="example-value" dir="ltr" class="font-medium text-foreground">{ s.value }</span>
			<span id="example-changes" class="sr-only">{ strconv.Itoa(s.changes) }</span>
			<span id="example-tick" class="sr-only">{ strconv.Itoa(s.count) }</span>
		</p>
	</div>
}
```

### Looks

The looks of an input.

```elixir
defmodule MyAppWeb.PhoneInputLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.PhoneInput

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-outline"}>Outline</.label>
        <.phone_input
          id={"#{@id}-outline"}
          name="outline"
          variant="outline"
        />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-filled"}>Filled</.label>
        <.phone_input
          id={"#{@id}-filled"}
          name="filled"
          variant="filled"
        />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-underline"}>Underline</.label>
        <.phone_input
          id={"#{@id}-underline"}
          name="underline"
          variant="underline"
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

templ phoneInputLooks() {
	<div id="example" class="grid w-full max-w-sm gap-6">
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-outline"}) {
				Outline
			}
			@ui.PhoneInput(ui.PhoneInputProps{
				Control: ui.Control{ID: "example-outline", Name: "outline"},
				Variant: "outline",
			})
		</div>
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-filled"}) {
				Filled
			}
			@ui.PhoneInput(ui.PhoneInputProps{
				Control: ui.Control{ID: "example-filled", Name: "filled"},
				Variant: "filled",
			})
		</div>
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-underline"}) {
				Underline
			}
			@ui.PhoneInput(ui.PhoneInputProps{
				Control: ui.Control{ID: "example-underline", Name: "underline"},
				Variant: "underline",
			})
		</div>
	</div>
}
```

## About

It is made of a `popover` with a `command` for the country, and a colocated
hook (`.PhoneInput`) for the number. The box is `input`'s: `h-9`,
`rounded-md`, a 1 px border.

    <.field :let={c} field={@form[:phone]} label="Phone number">
      <.phone_input {c} />
    </.field>

`variant` is the look of the box: `outline` (a border, the default), `filled` (a
grey ground) or `underline` (one line below). `size` is `sm`, `default` or `lg`.
The names are the same on `input`, `textarea`, `native_select`, `number_input`,
`password_input` and `phone_input`, so the fields of one form can match.

### The country

`default_country` (a two letter code, `"TZ"`, so `+255`) is chosen while the
field is empty and listed first. A host changes it once with
`config :moja_ui, defaults: [country: "KE"]`, or per field. `countries` limits
the list, in your order. The list holds the countries of East Africa and the
ones people there call most; it is a small table in this component, so add to
it in your copy. It has no flags.

### What the server receives

The value is E.164 (`"+255712345678"`), carried by an `<input hidden>` with
the field's name, so `phx-change` and submit receive it, and
`Phoenix.LiveViewTest`'s `form/3` can set it. The number a person types may
start with the local `0`, or with `+` and the country code, which picks the
country. A number of an impossible length for its country is sent as `""`;
the control says what is wrong under the box and marks itself invalid for
the browser, so the form is not submitted with it. The length is checked, not
whether the number exists.

### Names

The number field has the `id` you give, so a `<label for>` names it. The
country button is named "Country code" and then the code and the country.

### The server owns the value

`value` reaches the page through `data-moja-value` and is written into the
field without an event, so there is no echo. The field is otherwise left alone
by patches, so what a person typed stays.

## API Reference

### `<.phone_input>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | The number field's id, so a `<label for>` names it. Required unless `field` is given. |
| `field` | `Phoenix.HTML.FormField` | `nil` | A form field (`@form[:phone]`): gives the id, name, value and errors. |
| `name` | `string` | `nil` | The name the number is sent under. |
| `value` | `any` | `nil` | The number in E.164 (`"+255712345678"`), or `nil`. |
| `default_country` | `string` | `"TZ"` | The two letter code chosen while the field is empty, and listed first. |
| `countries` | `list` | `nil` | The two letter codes to list, in order. All of the component's when left out. |
| `variant` | `"outline" \| "filled" \| "underline"` | `"outline"` | The look of the box: `outline` has a border, `filled` a grey ground and `underline` one line below. The same names on every text field. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | `default` is `h-9` (36 px), `sm` is `h-8` and `lg` is `h-10`. |
| `disabled` | `boolean` | `false` |  |
| `required` | `boolean` | `false` |  |
| `class` | `any` | `nil` | Merged into the classes of the box. |
| `rest` | `global` | `—` | Spread on the number field: `placeholder`, `aria-*`, `phx-*`. |

## API Reference (Go)

### `ui.PhoneInput`

`PhoneInput(p PhoneInputProps)`

PhoneInput is a phone number field with a searchable country list, shown in groups and submitted in E.164 international form.

| Field | Type | Description |
| --- | --- | --- |
| `Control.ID` | `string` | Control.ID is the number field's id: a Label's For names it. |
| `Control.Name` | `string` | The name of the field in the form. |
| `Control.Value` | `string` | The value it shows. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Whether the value is wrong. |
| `Control.Disabled` | `bool` | Whether it is switched off. |
| `DefaultCountry` | `string` | DefaultCountry is the two-letter ISO code chosen while empty and listed first ("TZ" when empty). |
| `Countries` | `[]string` | Countries limits the list to these two-letter ISO codes, in order. |
| `Variant` | `string` | outline (default), filled or underline. |
| `Size` | `string` | default, sm or lg. |
| `Required` | `bool` |  |
| `Class` | `string` | Class goes to the box, Attrs to the number input. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: Combobox

| Key | Action |
| --- | --- |
| `Enter`, `Space` | On the country button: opens the list, with the search field focused |
| Printable characters | In the search field: filters the countries by name or code |
| `ArrowDown`, `ArrowUp` | Moves the highlight to the next or the previous country |
| `Enter` | Chooses the highlighted country and moves to the number |
| `Escape` | Closes the list and returns focus to the button |
