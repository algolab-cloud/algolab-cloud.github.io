# Password Input

A password field with show and hide, a Caps Lock notice and an optional strength line whose level the server gives.

```elixir
defmodule MyAppWeb.PasswordInputBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.PasswordInput

  @impl true
  def mount(socket), do: {:ok, assign(socket, :tick, 0)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-current"}>Password</.label>
        <.password_input id={"#{@id}-current"} name="password" />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-small"}>Door code word</.label>
        <.password_input
          id={"#{@id}-small"}
          name="code_word"
          size="sm"
          autocomplete="off"
          value="acacia"
        />
      </div>
      <span class="sr-only" id={"#{@id}-tick"}>{@tick}</span>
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

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openPasswordInputBasic() Example { return &passwordInputBasic{} }

type passwordInputBasic struct {
	count int
}

func (p *passwordInputBasic) tick(n int) { p.count = n }

templ (p *passwordInputBasic) view() {
	<div id="example" class="grid w-full max-w-sm gap-6">
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-current"}) {
				Password
			}
			@ui.PasswordInput(ui.PasswordInputProps{
				Control: ui.Control{ID: "example-current", Name: "password"},
			})
		</div>
		<div class="grid gap-2">
			@ui.Label(ui.LabelProps{For: "example-small"}) {
				Door code word
			}
			@ui.PasswordInput(ui.PasswordInputProps{
				Control: ui.Control{ID: "example-small", Name: "code_word", Value: "acacia"},
				Size:    "sm",
				Attrs:   templ.Attributes{"autocomplete": "off"},
			})
		</div>
		<span class="sr-only" id="example-tick">{ strconv.Itoa(p.count) }</span>
	</div>
}
```

## Installation

```bash
mix moja_ui.add password_input
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.label for="password">Password</.label>
<.password_input id="password" name="password" autocomplete="current-password" />
```

## Strength

`strength` draws the bar. Work it out on the server, from the value your form receives.

## Accessibility

The show button says what it will do. Keep `autocomplete` right so password managers work: `current-password` to sign in, `new-password` to choose one.

## Examples

### Strength from the server

The server judges the password and the bar shows the result.

```elixir
defmodule MyAppWeb.PasswordInputStrength do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.PasswordInput

  @impl true
  def mount(socket) do
    {:ok, assign(socket, tick: 0, form: to_form(%{"password" => ""}, as: "signup"))}
  end

  @impl true
  def handle_event("check", %{"signup" => params}, socket) do
    {:noreply, assign(socket, :form, to_form(params, as: "signup"))}
  end

  # A stand-in for the host's own judgement.
  defp strength(""), do: 0

  defp strength(password) do
    kinds = Enum.count([~r/\p{Ll}/u, ~r/\p{Lu}/u, ~r/\d/, ~r/[^\p{L}\d]/u], &(password =~ &1))

    cond do
      String.length(password) < 8 -> 1
      kinds < 2 -> 2
      String.length(password) < 12 or kinds < 3 -> 3
      true -> 4
    end
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.form for={@form} id={"#{@id}-form"} phx-change="check" phx-target={@myself}>
        <.field
          :let={c}
          field={@form[:password]}
          label="New password"
          description="At least 8 characters."
        >
          <.password_input
            {c}
            autocomplete="new-password"
            strength={strength(to_string(@form[:password].value))}
          />
        </.field>
      </.form>
      <span class="sr-only" id={"#{@id}-tick"}>{@tick}</span>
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
	"unicode"
	"unicode/utf8"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openPasswordInputStrength() Example { return &passwordInputStrength{} }

type passwordInputStrength struct {
	password string
	count    int
}

func (p *passwordInputStrength) tick(n int) { p.count = n }

func (p *passwordInputStrength) handle(e *Event) {
	if e.Name == "check" {
		p.password = e.get("signup[password]")
	}
}

templ (p *passwordInputStrength) view() {
	{{
		field := ui.FieldProps{
			ID:          "signup_password",
			Name:        "signup[password]",
			Value:       p.password,
			Label:       "New password",
			Description: "At least 8 characters.",
		}
		level := passwordInputJudge(p.password)
	}}
	<div id="example" class="w-full max-w-sm">
		<form id="example-form" { moja.On("change", moja.Post("check"))... }>
			@ui.Field(field) {
				@ui.PasswordInput(ui.PasswordInputProps{
					Control:  field.Control(),
					Strength: new(level),
					Attrs:    templ.Attributes{"autocomplete": "new-password"},
				})
			}
		</form>
		<span class="sr-only" id="example-tick">{ strconv.Itoa(p.count) }</span>
	</div>
}

func passwordInputCheckKinds(s string) (lower, upper, digit, other bool) {
	for _, r := range s {
		switch {
		case unicode.IsLower(r):
			lower = true
		case unicode.IsUpper(r):
			upper = true
		case r >= '0' && r <= '9':
			digit = true
		case !unicode.IsLetter(r):
			other = true
		}
	}
	return
}

func passwordInputJudge(password string) int {
	if password == "" {
		return 0
	}
	lower, upper, digit, other := passwordInputCheckKinds(password)
	kinds := 0
	for _, b := range []bool{lower, upper, digit, other} {
		if b {
			kinds++
		}
	}
	n := utf8.RuneCountInString(password)
	switch {
	case n < 8:
		return 1
	case kinds < 2:
		return 2
	case n < 12 || kinds < 3:
		return 3
	default:
		return 4
	}
}
```

### In a form

In a form with server validation.

```elixir
defmodule MyAppWeb.PasswordInputForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.PasswordInput

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, saved: false, form: empty())}

  @impl true
  def handle_event("validate", %{"account" => params}, socket) do
    {:noreply, assign(socket, saved: false, form: changed_form(params))}
  end

  def handle_event("save", %{"account" => params}, socket) do
    # A submit counts the field as used, so its error shows.
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)

    case errors(params) do
      [] -> {:noreply, assign(socket, saved: true, form: empty())}
      _ -> {:noreply, assign(socket, saved: false, form: changed_form(params))}
    end
  end

  defp empty, do: to_form(%{"password" => ""}, as: "account")
  defp changed_form(params), do: to_form(params, as: "account", errors: errors(params))

  defp errors(%{"password" => password}) do
    if String.length(password) < 8,
      do: [password: {"should be at least %{count} character(s)", [count: 8]}],
      else: []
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
        <.field :let={c} field={@form[:password]} label="New password">
          <.password_input {c} autocomplete="new-password" />
        </.field>
        <.button type="submit" class="w-fit">Save</.button>
        <p :if={@saved} id={"#{@id}-saved"} role="status" class="text-sm font-medium">
          Password changed.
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
	"fmt"
	"unicode/utf8"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openPasswordInputForm() Example { return &passwordInputForm{} }

type passwordInputForm struct {
	password string
	used     bool
	saved    bool
}

func (p *passwordInputForm) handle(e *Event) {
	p.password = e.get("account[password]")
	switch e.Name {
	case "validate":
		p.saved = false
		p.used = moja.Used(e.Form, "account[password]")
	case "save":
		if utf8.RuneCountInString(p.password) < 8 {
			p.saved = false
			p.used = true
		} else {
			p.saved = true
			p.password = ""
			p.used = false
		}
	}
}

templ (p *passwordInputForm) view() {
	{{
		field := ui.FieldProps{
			ID:    "account_password",
			Name:  "account[password]",
			Value: p.password,
			Label: "New password",
		}
	}}
	if p.used && utf8.RuneCountInString(p.password) < 8 {
		{{ field.Errors = []string{fmt.Sprintf("should be at least %v character(s)", 8)} }}
	}
	<div id="example" class="w-full max-w-sm">
		<form
			id="example-form"
			{ moja.On("change", moja.Post("validate"))... }
			{ moja.On("submit", moja.Post("save"))... }
			class="grid gap-4"
		>
			@ui.Field(field) {
				@ui.PasswordInput(ui.PasswordInputProps{
					Control: field.Control(),
					Attrs:   templ.Attributes{"autocomplete": "new-password"},
				})
			}
			@ui.Button(ui.ButtonProps{Type: "submit", Class: "w-fit"}) {
				Save
			}
			if p.saved {
				<p id="example-saved" role="status" class="text-sm font-medium">
					Password changed.
				</p>
			}
		</form>
	</div>
}
```

### Disabled

A field that cannot be used.

```elixir
defmodule MyAppWeb.PasswordInputDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.PasswordInput

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-2">
      <.label for={"#{@id}-password"}>Password</.label>
      <.password_input id={"#{@id}-password"} name="password" value="acacia" disabled />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ passwordInputDisabled() {
	<div id="example" class="grid w-full max-w-sm gap-2">
		@ui.Label(ui.LabelProps{For: "example-password"}) {
			Password
		}
		@ui.PasswordInput(ui.PasswordInputProps{
			Control: ui.Control{ID: "example-password", Name: "password", Value: "acacia", Disabled: true},
		})
	</div>
}
```

### Requirements

The server says which are met, and a tick is drawn for each one.

```elixir
defmodule MyAppWeb.PasswordInputRequirements do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.PasswordInput

  @impl true
  def mount(socket) do
    {:ok, assign(socket, :form, to_form(%{"password" => ""}, as: "join"))}
  end

  @impl true
  def handle_event("check", %{"join" => params}, socket) do
    {:noreply, assign(socket, :form, to_form(params, as: "join"))}
  end

  # A stand-in for the host's own rules.
  defp requirements(form) do
    password = to_string(form[:password].value)

    [
      %{
        text: "At least 8 characters",
        met: String.length(password) >= 8
      },
      %{text: "A small letter", met: password =~ ~r/\p{Ll}/u},
      %{text: "A capital letter", met: password =~ ~r/\p{Lu}/u},
      %{text: "A number", met: password =~ ~r/\d/}
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.form for={@form} id={"#{@id}-form"} phx-change="check" phx-target={@myself}>
        <.field :let={c} field={@form[:password]} label="New password">
          <.password_input
            {c}
            autocomplete="new-password"
            meter="line"
            strength={Enum.count(requirements(@form), & &1.met)}
            requirements={requirements(@form)}
          />
        </.field>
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
	"context"
	"unicode"
	"unicode/utf8"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openPasswordInputRequirements() Example { return &passwordInputRequirements{} }

type passwordInputRequirements struct {
	password string
}

func (p *passwordInputRequirements) handle(e *Event) {
	if e.Name == "check" {
		p.password = e.get("join[password]")
	}
}

templ (p *passwordInputRequirements) view() {
	{{
		field := ui.FieldProps{
			ID:    "join_password",
			Name:  "join[password]",
			Value: p.password,
			Label: "New password",
		}
		reqs, met := passwordInputReqs(ctx, p.password)
	}}
	<div id="example" class="w-full max-w-sm">
		<form id="example-form" { moja.On("change", moja.Post("check"))... }>
			@ui.Field(field) {
				@ui.PasswordInput(ui.PasswordInputProps{
					Control:      field.Control(),
					Meter:        "line",
					Strength:     new(met),
					Requirements: reqs,
					Attrs:        templ.Attributes{"autocomplete": "new-password"},
				})
			}
		</form>
	</div>
}

func passwordInputCheckKinds(s string) (lower, upper, digit, other bool) {
	for _, r := range s {
		switch {
		case unicode.IsLower(r):
			lower = true
		case unicode.IsUpper(r):
			upper = true
		case r >= '0' && r <= '9':
			digit = true
		case !unicode.IsLetter(r):
			other = true
		}
	}
	return
}

func passwordInputReqs(ctx context.Context, password string) ([]ui.PasswordRequirement, int) {
	lower, upper, digit, _ := passwordInputCheckKinds(password)
	reqs := []ui.PasswordRequirement{
		{Text: "At least 8 characters", Met: utf8.RuneCountInString(password) >= 8},
		{Text: "A small letter", Met: lower},
		{Text: "A capital letter", Met: upper},
		{Text: "A number", Met: digit},
	}
	met := 0
	for _, r := range reqs {
		if r.Met {
			met++
		}
	}
	return reqs, met
}
```

## About

Markup plus a colocated hook (`.PasswordInput`), no UI SDK. There is no APG
pattern for it. The box is `input`'s: `h-9`, `rounded-md`, a 1 px border.
`size="sm"` gives `h-8`.

    <.field :let={c} field={@form[:password]} label="Password">
      <.password_input {c} autocomplete="new-password" strength={@strength} />
    </.field>

`variant` is the look of the box: `outline` (a border, the default), `filled` (a
grey ground) or `underline` (one line below). `size` is `sm`, `default` or `lg`.
The names are the same on `input`, `textarea`, `native_select`, `number_input`,
`password_input` and `phone_input`, so the fields of one form can match.

`autocomplete` is `current-password` unless you give another one.

### Showing the password

The button at the end switches the field between hidden and shown. It is a
toggle button named "Show password", pressed while the password shows. The
field is hidden again when its form is submitted, so a password manager sees a
password field.

### Strength

The server judges the password and passes `strength`: `0` (nothing to say),
`1` weak, `2` fair, `3` good or `4` strong. `nil`, the default, draws no line.
The level is written in words beside the line, is read out when it changes and
is part of the input's description. `meter` draws it as four `bars` or as one `line`
that grows from step to step.

### Requirements

`requirements` lists what the password must have, each with whether it is met, as
the server found it. A met one gets a tick, which is drawn as it is met:

    requirements={[
      %{text: gettext("At least 8 characters"), met: String.length(@password) >= 8},
      %{text: gettext("A number"), met: @password =~ ~r/\d/}
    ]}

Each is read as "Met" or "Not met", and how many are met is read out when it changes.

### Caps Lock

A notice shows under the field while it has the focus and Caps Lock is on.

### The server owns the value

`value` (or the form field's value) is written to the input as for `input`.
After a patch the typed password stays; it is replaced only when the server's
value has changed since the last patch.

## API Reference

### `<.password_input>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | The input's id, so a `<label for>` names it. Required unless `field` is given. The hook's element is `"#{id}-root"`. |
| `name` | `string` | `—` | The name the password is sent under. With `field`, it comes from it. |
| `value` | `any` | `—` | The password the server holds. With `field`, from it. |
| `field` | `Phoenix.HTML.FormField` | `—` | A form field, such as `@form[:password]`. Gives id, name, value and `aria-invalid`. |
| `strength` | `nil \| 0 \| 1 \| 2 \| 3 \| 4` | `nil` | The level the server gives, `0` to `4`. `nil` draws no strength line. |
| `variant` | `"outline" \| "filled" \| "underline"` | `"outline"` | The look of the box: `outline` has a border, `filled` a grey ground and `underline` one line below. The same names on every text field. |
| `meter` | `"bars" \| "line"` | `"bars"` | How `strength` is drawn: four bars, or one line that grows. |
| `requirements` | `list` | `[]` | What the password must have: `%{text: "…", met: true}` for each. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | `default` is `h-9` (36 px), `sm` is `h-8` and `lg` is `h-10`. |
| `disabled` | `boolean` | `false` |  |
| `class` | `any` | `nil` | Merged into the classes of the box, so the caller wins. |
| `rest` | `global` | `—` | Spread on the `input`: `placeholder`, `autocomplete`, `aria-*`, `phx-*`. |

## API Reference (Go)

### `ui.PasswordInput`

`PasswordInput(p PasswordInputProps)`

PasswordInput is a password field with a show/hide button, Caps Lock notice, and optional strength meter and requirements list.

| Field | Type | Description |
| --- | --- | --- |
| `Control.ID` | `string` | Control.ID is the id of the input: a Label's For names it. |
| `Control.Name` | `string` | The name of the field in the form. |
| `Control.Value` | `string` | The value it shows. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Whether the value is wrong. |
| `Control.Disabled` | `bool` | Whether it is switched off. |
| `Strength` | `*int` | Strength is the server's judgement, 0 to 4. Nil draws no strength meter. |
| `Variant` | `string` | outline, filled or underline. |
| `Meter` | `string` | bars (four bars, the default) or line (one growing line). |
| `Requirements` | `[]PasswordRequirement` | Requirements lists rules the password must meet. |
| `Size` | `string` | default, sm or lg. |
| `Class` | `string` | Class goes to the box, Attrs to the input. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.PasswordRequirement`

PasswordRequirement is one rule shown under the password field.

| Field | Type | Description |
| --- | --- | --- |
| `Text` | `string` |  |
| `Met` | `bool` |  |

## Keyboard

Pattern: none

| Key | Action |
| --- | --- |
| `Tab` | Moves from the field to the show button |
| `Enter`, `Space` | On the button, shows or hides the password |
