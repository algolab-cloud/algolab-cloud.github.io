# Sign Up Simple

A form that makes an account: name, email, password and terms, with errors and other ways in.

```elixir
defmodule MyAppWeb.SignUpSimpleBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignUpSimple

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "account") end)
     |> assign_new(:done, fn -> false end)}
  end

  @impl true
  def handle_event("check", %{"account" => params}, socket) do
    {:noreply, assign(socket, form: form_of(params), done: false)}
  end

  def handle_event("create", %{"account" => params}, socket) do
    # An example only: a host makes the account here.
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)
    form = form_of(params)
    {:noreply, assign(socket, form: form, done: form.errors == [])}
  end

  defp form_of(params), do: to_form(params, as: "account", errors: errors(params))

  defp errors(params) do
    errors =
      if String.length(params["password"] || "") < 8,
        do: [password: {"should be at least %{count} character(s)", [count: 8]}],
        else: []

    errors
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_up_simple
        id={"#{@id}-block"}
        form={@form}
        on_change="check"
        on_submit="create"
        target={@myself}
        password_hint="At least 8 characters."
      />
      <p :if={@done} id={"#{@id}-done"} role="status" class="mt-4 text-center text-sm font-medium">
        That is where the host makes the account.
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
	"unicode/utf8"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSignUpSimpleBasic() Example { return &signUpSimpleBasic{} }

type signUpSimpleBasic struct {
	name      string
	email     string
	password  string
	form      url.Values
	submitted bool
	done      bool
}

func (s *signUpSimpleBasic) passwordErrors(ctx context.Context) []string {
	if !s.submitted && !moja.Used(s.form, "account[password]") {
		return nil
	}
	if utf8.RuneCountInString(s.password) < 8 {
		return []string{fmt.Sprintf("should be at least %v character(s)", 8)}
	}
	return nil
}

func (s *signUpSimpleBasic) handle(e *Event) {
	s.form = e.Form
	s.name = e.get("account[name]")
	s.email = e.get("account[email]")
	s.password = e.get("account[password]")
	if e.Name == "create" {
		s.submitted = true
		s.done = utf8.RuneCountInString(s.password) >= 8
	} else {
		s.done = false
	}
}

templ (s *signUpSimpleBasic) view() {
	<div id="example" class="w-full">
		@ui.SignUpSimple(ui.SignUpSimpleProps{
			ID:           "example-block",
			FormName:     "account",
			Name:         ui.SignInSimpleField{Value: s.name},
			Email:        ui.SignInSimpleField{Value: s.email},
			Password:     ui.SignInSimpleField{Value: s.password, Errors: s.passwordErrors(ctx)},
			OnChange:     moja.Post("check"),
			OnSubmit:     moja.Post("create"),
			PasswordHint: "At least 8 characters.",
		})
		if s.done {
			<p id="example-done" role="status" class="mt-4 text-center text-sm font-medium">
				That is where the host makes the account.
			</p>
		}
	</div>
}
```

## Installation

```bash
mix moja_ui.add sign_up_simple
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Examples

### With terms and another way in

```elixir
defmodule MyAppWeb.SignUpSimpleTerms do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.SignUpSimple

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "terms_account") end)
     |> assign_new(:done, fn -> false end)}
  end

  @impl true
  def handle_event("check", %{"terms_account" => params}, socket) do
    {:noreply, assign(socket, form: form_of(params), done: false)}
  end

  def handle_event("create", %{"terms_account" => params}, socket) do
    # An example only: a host makes the account here.
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)
    form = form_of(params)
    {:noreply, assign(socket, form: form, done: form.errors == [])}
  end

  defp form_of(params), do: to_form(params, as: "terms_account", errors: errors(params))

  defp errors(params) do
    errors =
      if String.length(params["password"] || "") < 8,
        do: [password: {"should be at least %{count} character(s)", [count: 8]}],
        else: []

    if params["terms"] != "true",
      do: errors ++ [terms: {"Tick this box to go on.", []}],
      else: errors
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_up_simple
        id={"#{@id}-block"}
        form={@form}
        on_change="check"
        on_submit="create"
        target={@myself}
        password_hint="At least 8 characters."
        terms="I accept the terms of use"
        terms_href="#terms"
      >
        <:logo>
          <span class="flex size-9 items-center justify-center rounded-md bg-primary text-primary-foreground">
            <.icon name="check" />
          </span>
        </:logo>
        <:providers>
          <.button variant="outline" class="max-sm:h-10">
            <.icon name="mail" />Email me a sign-up link
          </.button>
        </:providers>
        <:footer>
          Already have an account?
          <.link
            href="#sign-in"
            class="rounded-md font-medium text-link underline-offset-4 hover:underline"
          >
            Sign in
          </.link>
        </:footer>
      </.sign_up_simple>
      <p :if={@done} id={"#{@id}-done"} role="status" class="mt-4 text-center text-sm font-medium">
        That is where the host makes the account.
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
	"unicode/utf8"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSignUpSimpleTerms() Example { return &signUpSimpleTerms{} }

type signUpSimpleTerms struct {
	name      string
	email     string
	password  string
	terms     bool
	form      url.Values
	submitted bool
	done      bool
}

func (s *signUpSimpleTerms) fieldErrors(ctx context.Context) (pwErr, termsErr []string) {
	if (s.submitted || moja.Used(s.form, "terms_account[password]")) && utf8.RuneCountInString(s.password) < 8 {
		pwErr = []string{fmt.Sprintf("should be at least %v character(s)", 8)}
	}
	if (s.submitted || moja.Used(s.form, "terms_account[terms]")) && !s.terms {
		termsErr = []string{"Tick this box to go on."}
	}
	return pwErr, termsErr
}

func (s *signUpSimpleTerms) handle(e *Event) {
	s.form = e.Form
	s.name = e.get("terms_account[name]")
	s.email = e.get("terms_account[email]")
	s.password = e.get("terms_account[password]")
	s.terms = e.get("terms_account[terms]") == "true"
	if e.Name == "create" {
		s.submitted = true
		s.done = utf8.RuneCountInString(s.password) >= 8 && s.terms
	} else {
		s.done = false
	}
}

templ (s *signUpSimpleTerms) view() {
	{{ pwErr, termsErr := s.fieldErrors(ctx) }}
	<div id="example" class="w-full">
		@ui.SignUpSimple(ui.SignUpSimpleProps{
			ID:           "example-block",
			FormName:     "terms_account",
			Name:         ui.SignInSimpleField{Value: s.name},
			Email:        ui.SignInSimpleField{Value: s.email},
			Password:     ui.SignInSimpleField{Value: s.password, Errors: pwErr},
			TermsField:   ui.SignInSimpleField{Errors: termsErr},
			TermsChecked: s.terms,
			OnChange:     moja.Post("check"),
			OnSubmit:     moja.Post("create"),
			PasswordHint: "At least 8 characters.",
			Terms:        "I accept the terms of use",
			TermsHref:    "#terms",
			Logo:         signUpSimpleLogo(),
			Providers:    signUpSimpleTermsProviders(),
			Footer:       signUpSimpleTermsFooter(),
		})
		if s.done {
			<p id="example-done" role="status" class="mt-4 text-center text-sm font-medium">
				That is where the host makes the account.
			</p>
		}
	</div>
}

templ signUpSimpleTermsProviders() {
	@ui.Button(ui.ButtonProps{Variant: "outline", Class: "max-sm:h-10"}) {
		@ui.Icon(ui.IconProps{Name: "mail"})
		Email me a sign-up link
	}
}

templ signUpSimpleTermsFooter() {
	Already have an account?
	<a
		href="#sign-in"
		class="rounded-md font-medium text-link underline-offset-4 hover:underline"
	>
		Sign in
	</a>
}

templ signUpSimpleLogo() {
	<span class="flex size-9 items-center justify-center rounded-md bg-primary text-primary-foreground">
		@ui.Icon(ui.IconProps{Name: "check"})
	</span>
}
```

### Email only, with an error

```elixir
defmodule MyAppWeb.SignUpSimpleMinimal do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignUpSimple

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "short") end)
     |> assign_new(:error, fn -> nil end)}
  end

  @impl true
  def handle_event("check", %{"short" => params}, socket) do
    {:noreply, assign(socket, form: to_form(params, as: "short"))}
  end

  def handle_event("create", %{"short" => params}, socket) do
    error = "An account with this email already exists."
    {:noreply, assign(socket, form: to_form(params, as: "short"), error: error)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_up_simple
        id={"#{@id}-block"}
        form={@form}
        on_change="check"
        on_submit="create"
        target={@myself}
        show_name={false}
        error={@error}
        description="An account needs only an email and a password."
      />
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

func openSignUpSimpleMinimal() Example { return &signUpSimpleMinimal{} }

type signUpSimpleMinimal struct {
	email    string
	password string
	errMsg   string
}

func (s *signUpSimpleMinimal) handle(e *Event) {
	s.email = e.get("short[email]")
	s.password = e.get("short[password]")
	if e.Name == "create" {
		s.errMsg = "An account with this email already exists."
	}
}

templ (s *signUpSimpleMinimal) view() {
	<div id="example" class="w-full">
		@ui.SignUpSimple(ui.SignUpSimpleProps{
			ID:          "example-block",
			FormName:    "short",
			Email:       ui.SignInSimpleField{Value: s.email},
			Password:    ui.SignInSimpleField{Value: s.password},
			OnChange:    moja.Post("check"),
			OnSubmit:    moja.Post("create"),
			HideName:    true,
			Error:       s.errMsg,
			Description: "An account needs only an email and a password.",
		})
	</div>
}
```

## About

A block: markup over `field`, `input`, `checkbox`, `button` and `alert`, with
the header and the "or" line of `sign_in_simple`. It creates nothing. The host
takes the form's events (or its POST) and checks them.

    <.sign_up_simple
      id="sign-up"
      form={@form}
      on_change="check"
      on_submit="create"
      password_hint="At least 12 characters."
      terms="I accept the terms of use"
      terms_href="/terms"
    />

The form's fields are `name`, `email`, `password` and `terms`.

### Errors

`error` is one line about the whole attempt, announced when it appears.
Errors of one field come from the `form`, as with `<.field>`, once the field
has been used. The host sets the password's rules and says them in
`password_hint`.

## API Reference

### `<.sign_up_simple>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | Part ids are derived from it. |
| `form` (Required) | `Phoenix.HTML.Form` | `—` | Its fields are `name`, `email`, `password` and `terms`. |
| `on_submit` | `any` | `nil` | An event name or a `%JS{}` for `phx-submit`. Required unless `action` is given. |
| `on_change` | `any` | `nil` | An event name or a `%JS{}` for `phx-change`. |
| `target` | `any` | `nil` | `phx-target` for the events. |
| `action` | `string` | `nil` | Where the browser posts the form. |
| `trigger_action` | `boolean` | `false` | Posts the form to `action` now (`phx-trigger-action`). |
| `error` | `string` | `nil` | What went wrong with the whole attempt. |
| `loading` | `boolean` | `false` | The button shows that the host is at work. |
| `disabled` | `boolean` | `false` | Turns the whole form off. |
| `title` | `string` | `nil` | Defaults to "Create an account". |
| `description` | `string` | `nil` | A line under the title. |
| `submit_label` | `string` | `nil` | Defaults to "Create account". |
| `show_name` | `boolean` | `true` | Asks for the person's name. |
| `password_hint` | `string` | `nil` | The password's rules, under the field. |
| `confirm` | `boolean` | `false` | Asks for the password twice: the field `password_confirmation`. |
| `providers_first` | `boolean` | `false` | Puts `:providers` over the form, with "or" between them. |
| `terms` | `string` | `nil` | The words beside a checkbox the person must tick. No checkbox without them. |
| `terms_href` | `string` | `nil` | Where the terms are read. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `logo` |  | A mark above the title. |
| `providers` |  | Other ways to sign up, under the form, after "or". |
| `footer` |  | A last line, such as a link to sign in. |

## API Reference (Go)

### `ui.SignUpSimple`

`SignUpSimple(p SignUpSimpleProps)`

SignUpSimple renders an account creation form in one narrow column.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | ID is required; part ids derive from it. |
| `FormName` | `string` |  |
| `Name` | `SignInSimpleField` |  |
| `Email` | `SignInSimpleField` |  |
| `Password` | `SignInSimpleField` |  |
| `PasswordConfirmation` | `SignInSimpleField` |  |
| `TermsField` | `SignInSimpleField` |  |
| `TermsChecked` | `bool` |  |
| `OnSubmit` | `moja.JS` | OnSubmit or Action is required. |
| `OnChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Action` | `string` | Where the browser posts the form. |
| `TriggerAction` | `bool` |  |
| `Error` | `string` | What went wrong with the whole attempt. |
| `Loading` | `bool` | The button shows that the host is at work. |
| `Disabled` | `bool` | Turns the whole form off. |
| `Title` | `string` | Defaults to "Create an account". |
| `Description` | `string` | A line under the title. |
| `SubmitLabel` | `string` | Defaults to "Create account". |
| `HideName` | `bool` | HideName omits the name field (shown by default). |
| `PasswordHint` | `string` | The password's rules, under the field. |
| `Confirm` | `bool` |  |
| `ProvidersFirst` | `bool` |  |
| `Terms` | `string` | Terms is the label for the required terms checkbox; empty omits the checkbox. |
| `TermsHref` | `string` | Where the terms are read. |
| `Logo` | `templ.Component` | A mark above the title. |
| `Providers` | `templ.Component` | Other ways to sign up, under the form, after "or". |
| `Footer` | `templ.Component` | A last line, such as a link to sign in. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SignInSimpleField`

SignInSimpleField holds one field's value, validation errors, and optional id/name overrides.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Name` | `string` |  |
| `Value` | `string` |  |
| `Errors` | `[]string` |  |

## Keyboard

Pattern: none

No keys of its own. `Enter` in a field submits the form.
