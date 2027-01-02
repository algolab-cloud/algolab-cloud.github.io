# Sign Up Muted

A form that makes an account, in a card on a quiet page.

```elixir
defmodule MyAppWeb.SignUpMutedBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignUpMuted
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket),
    do: {:ok, assign(socket, tick: 0, form: to_form(%{}, as: "account"), done: false)}

  @impl true
  def handle_event("check", %{"account" => params}, socket),
    do: {:noreply, assign(socket, form: form_of(params), done: false)}

  def handle_event("create", %{"account" => params}, socket) do
    # An example only: a host makes the account here.
    form = form_of(Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end))
    {:noreply, assign(socket, form: form, done: form.errors == [])}
  end

  defp form_of(params), do: to_form(params, as: "account", errors: errors(params))

  defp errors(params) do
    cond do
      String.length(params["password"] || "") < 12 ->
        [password: {"should be at least %{count} character(s)", [count: 12]}]

      params["password_confirmation"] != params["password"] ->
        [password_confirmation: {"The two are not the same.", []}]

      true ->
        []
    end
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_up_muted
        id={"#{@id}-block"}
        class="min-h-160 rounded-xl"
        form={@form}
        on_change="check"
        on_submit="create"
        confirm
        password_hint="At least 12 characters."
        target={@myself}
      >
        <:logo>
          <span class="flex size-7 items-center justify-center rounded-md bg-primary text-primary-foreground">
            <.icon name="shopping-cart" />
          </span>
          Your app
        </:logo><:footer>
          <span :if={@done} id={"#{@id}-done"} role="status" class="font-medium text-foreground">
            That is where the host makes the account.
          </span>
          <span :if={!@done}>
            Already have an account?
            <.link
              href="#sign-in"
              class="rounded-md font-medium text-link underline-offset-4 hover:underline"
            >
              Sign in
            </.link>
          </span>
        </:footer><:note>
          By going on you accept the
          <.link href="#terms">terms of use</.link>.
        </:note>
      </.sign_up_muted>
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

func openSignUpMutedBasic() Example { return &signUpMutedBasic{} }

type signUpMutedBasic struct {
	name                 string
	email                string
	password             string
	passwordConfirmation string
	form                 url.Values
	submitted            bool
	done                 bool
}

func (s *signUpMutedBasic) fieldErrors(ctx context.Context) (pwErr, confirmErr []string) {
	if !s.submitted && !moja.Used(s.form, "account[password]") && !moja.Used(s.form, "account[password_confirmation]") {
		return nil, nil
	}
	if utf8.RuneCountInString(s.password) < 12 {
		if s.submitted || moja.Used(s.form, "account[password]") {
			pwErr = []string{fmt.Sprintf("should be at least %v character(s)", 12)}
		}
	} else if s.passwordConfirmation != s.password {
		if s.submitted || moja.Used(s.form, "account[password_confirmation]") {
			confirmErr = []string{"The two are not the same."}
		}
	}
	return pwErr, confirmErr
}

func (s *signUpMutedBasic) handle(e *Event) {
	s.form = e.Form
	s.name = e.get("account[name]")
	s.email = e.get("account[email]")
	s.password = e.get("account[password]")
	s.passwordConfirmation = e.get("account[password_confirmation]")
	if e.Name == "create" {
		s.submitted = true
		s.done = utf8.RuneCountInString(s.password) >= 12 && s.passwordConfirmation == s.password
	} else {
		s.done = false
	}
}

templ (s *signUpMutedBasic) view() {
	{{ pwErr, confirmErr := s.fieldErrors(ctx) }}
	<div id="example" class="w-full">
		@ui.SignUpMuted(ui.SignUpMutedProps{
			ID:                   "example-block",
			Class:                "min-h-160 rounded-xl",
			FormName:             "account",
			Name:                 ui.SignInSimpleField{Value: s.name},
			Email:                ui.SignInSimpleField{Value: s.email},
			Password:             ui.SignInSimpleField{Value: s.password, Errors: pwErr},
			PasswordConfirmation: ui.SignInSimpleField{Value: s.passwordConfirmation, Errors: confirmErr},
			OnChange:             moja.Post("check"),
			OnSubmit:             moja.Post("create"),
			Confirm:              true,
			PasswordHint:         "At least 12 characters.",
			Logo:                 signUpMutedLogo(),
			Footer:               signUpMutedFooter(s.done),
			Note:                 signUpMutedNote(),
		})
	</div>
}

templ signUpMutedLogo() {
	<span class="flex size-7 items-center justify-center rounded-md bg-primary text-primary-foreground">
		@ui.Icon(ui.IconProps{Name: "shopping-cart"})
	</span>
	Your app
}

templ signUpMutedNote() {
	By going on you accept the
	<a href="#terms">terms of use</a>.
}

templ signUpMutedFooter(done bool) {
	if done {
		<span id="example-done" role="status" class="font-medium text-foreground">
			That is where the host makes the account.
		</span>
	} else {
		<span>
			Already have an account?
			<a href="#sign-in" class="rounded-md font-medium text-link underline-offset-4 hover:underline">
				Sign in
			</a>
		</span>
	}
}
```

## Installation

```bash
mix moja_ui.add sign_up_muted
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Examples

### Other ways in first

```elixir
defmodule MyAppWeb.SignUpMutedProviders do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignUpMuted
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket),
    do: {:ok, assign(socket, tick: 0, form: to_form(%{}, as: "joining"), done: false)}

  @impl true
  def handle_event("check", %{"joining" => params}, socket),
    do: {:noreply, assign(socket, form: form_of(params), done: false)}

  def handle_event("create", %{"joining" => params}, socket) do
    # An example only: a host makes the account here.
    form = form_of(Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end))
    {:noreply, assign(socket, form: form, done: form.errors == [])}
  end

  defp form_of(params), do: to_form(params, as: "joining", errors: errors(params))

  defp errors(params) do
    if String.length(params["password"] || "") < 12,
      do: [password: {"should be at least %{count} character(s)", [count: 12]}],
      else: []
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_up_muted
        id={"#{@id}-block"}
        class="min-h-160 rounded-xl"
        form={@form}
        on_change="check"
        on_submit="create"
        password_hint="At least 12 characters."
        target={@myself}
        show_name={false}
        providers_first
      >
        <:logo>
          <span class="flex size-7 items-center justify-center rounded-md bg-primary text-primary-foreground">
            <.icon name="shopping-cart" />
          </span>
          Your app
        </:logo><:providers>
          <.button variant="outline" class="max-sm:h-10">
            <.icon name="phone" />Continue with your phone
          </.button>
          <.button variant="outline" class="max-sm:h-10">
            <.icon name="mail" />Continue with your email
          </.button>
        </:providers><:footer>
          <span :if={@done} id={"#{@id}-done"} role="status" class="font-medium text-foreground">
            That is where the host makes the account.
          </span>
          <span :if={!@done}>
            Already have an account?
            <.link
              href="#sign-in"
              class="rounded-md font-medium text-link underline-offset-4 hover:underline"
            >
              Sign in
            </.link>
          </span>
        </:footer>
      </.sign_up_muted>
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

func openSignUpMutedProviders() Example { return &signUpMutedProviders{} }

type signUpMutedProviders struct {
	email     string
	password  string
	form      url.Values
	submitted bool
	done      bool
}

func (s *signUpMutedProviders) passwordErrors(ctx context.Context) []string {
	if !s.submitted && !moja.Used(s.form, "joining[password]") {
		return nil
	}
	if utf8.RuneCountInString(s.password) < 12 {
		return []string{fmt.Sprintf("should be at least %v character(s)", 12)}
	}
	return nil
}

func (s *signUpMutedProviders) handle(e *Event) {
	s.form = e.Form
	s.email = e.get("joining[email]")
	s.password = e.get("joining[password]")
	if e.Name == "create" {
		s.submitted = true
		s.done = utf8.RuneCountInString(s.password) >= 12
	} else {
		s.done = false
	}
}

templ (s *signUpMutedProviders) view() {
	<div id="example" class="w-full">
		@ui.SignUpMuted(ui.SignUpMutedProps{
			ID:             "example-block",
			Class:          "min-h-160 rounded-xl",
			FormName:       "joining",
			Email:          ui.SignInSimpleField{Value: s.email},
			Password:       ui.SignInSimpleField{Value: s.password, Errors: s.passwordErrors(ctx)},
			OnChange:       moja.Post("check"),
			OnSubmit:       moja.Post("create"),
			PasswordHint:   "At least 12 characters.",
			HideName:       true,
			ProvidersFirst: true,
			Logo:           signUpMutedLogo(),
			Providers:      signUpMutedProviderButtons(),
			Footer:         signUpMutedFooter(s.done),
		})
	</div>
}

templ signUpMutedLogo() {
	<span class="flex size-7 items-center justify-center rounded-md bg-primary text-primary-foreground">
		@ui.Icon(ui.IconProps{Name: "shopping-cart"})
	</span>
	Your app
}

templ signUpMutedProviderButtons() {
	@ui.Button(ui.ButtonProps{Variant: "outline", Class: "max-sm:h-10"}) {
		@ui.Icon(ui.IconProps{Name: "phone"})
		Continue with your phone
	}
	@ui.Button(ui.ButtonProps{Variant: "outline", Class: "max-sm:h-10"}) {
		@ui.Icon(ui.IconProps{Name: "mail"})
		Continue with your email
	}
}

templ signUpMutedFooter(done bool) {
	if done {
		<span id="example-done" role="status" class="font-medium text-foreground">
			That is where the host makes the account.
		</span>
	} else {
		<span>
			Already have an account?
			<a href="#sign-in" class="rounded-md font-medium text-link underline-offset-4 hover:underline">
				Sign in
			</a>
		</span>
	}
}
```

## About

A block. The form is `sign_up_simple`, with its attributes and events, and the
page `auth_page` of `sign_in_muted`: your logo over the card and the small
print under it. It makes nothing.

    <.sign_up_muted id="sign-up" form={@form} on_change="check" on_submit="create" confirm>
      <:logo>Workspace</:logo>
      <:note>By going on you accept our terms.</:note>
    </.sign_up_muted>

## API Reference

### `<.sign_up_muted>`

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
| `class` | `any` | `nil` | Merged into the classes of the whole block. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `logo` |  | Your mark and name, over the card. |
| `providers` |  | Other ways to sign up, after "or". |
| `footer` |  | A last line in the card, such as a link to sign in. |
| `note` |  | The small print under the card. |

## API Reference (Go)

### `ui.SignUpMuted`

`SignUpMuted(p SignUpMutedProps)`

SignUpMuted renders a sign-up form inside a centered card on AuthPage.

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
| `HideName` | `bool` |  |
| `PasswordHint` | `string` | The password's rules, under the field. |
| `Confirm` | `bool` |  |
| `ProvidersFirst` | `bool` |  |
| `Terms` | `string` | The words beside a checkbox the person must tick. No checkbox without them. |
| `TermsHref` | `string` | Where the terms are read. |
| `Logo` | `templ.Component` | Your mark and name, over the card. |
| `Providers` | `templ.Component` | Other ways to sign up, after "or". |
| `Footer` | `templ.Component` | A last line in the card, such as a link to sign in. |
| `Note` | `templ.Component` | The small print under the card. |
| `Class` | `string` | Merged into the classes of the whole block. |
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
