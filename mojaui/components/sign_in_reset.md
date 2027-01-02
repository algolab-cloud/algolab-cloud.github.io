# Sign In Reset

A forgotten password from start to end: ask for a link, choose a new password, done.

```elixir
defmodule MyAppWeb.SignInResetBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInReset
  import MyAppWeb.Components.UI.Icon

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "reset") end)
     |> assign_new(:step, fn -> "ask" end)}
  end

  @impl true
  def handle_event("change", %{"reset" => params}, socket),
    do: {:noreply, assign(socket, form: form_of(params))}

  # An example only: a host sends the link, and saves the new password.
  def handle_event("next", %{"reset" => params}, %{assigns: %{step: "ask"}} = socket),
    do: {:noreply, assign(socket, form: form_of(params), step: "sent")}

  def handle_event("next", %{"reset" => params}, socket) do
    form = form_of(Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end))
    {:noreply, assign(socket, form: form, step: if(form.errors == [], do: "done", else: "new"))}
  end

  def handle_event("again", _params, socket), do: {:noreply, assign(socket, step: "sent")}
  def handle_event("restart", _params, socket), do: {:noreply, assign(socket, step: "ask")}

  defp form_of(params), do: to_form(params, as: "reset", errors: errors(params))

  defp errors(%{"password" => password} = params) do
    cond do
      String.length(password) < 12 ->
        [password: {"should be at least %{count} character(s)", [count: 12]}]

      password != params["password_confirmation"] ->
        [password_confirmation: {"The two are not the same.", []}]

      true ->
        []
    end
  end

  defp errors(_params), do: []

  # 0 to 4. A host may ask a library that knows the common passwords.
  defp strength(password) do
    Enum.count(
      [
        String.length(password) >= 12,
        String.length(password) >= 16,
        password =~ ~r/[^a-z]/,
        password =~ ~r/[A-Z]/ and password =~ ~r/[0-9]/
      ],
      & &1
    )
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_reset
        id={"#{@id}-block"}
        class="min-h-160 rounded-xl"
        form={@form}
        step={@step}
        strength={strength(@form[:password].value || "")}
        password_hint="At least 12 characters."
        on_change="change"
        on_submit="next"
        on_resend="again"
        on_restart="restart"
        sign_in_href="#sign-in"
        target={@myself}
      >
        <:logo>
          <span class="flex size-7 items-center justify-center rounded-md bg-primary text-primary-foreground">
            <.icon name="shopping-cart" />
          </span>
          Your app
        </:logo>
      </.sign_in_reset>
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
	"unicode"
	"unicode/utf8"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSignInResetBasic() Example { return &signInResetFlow{formName: "reset", step: "ask"} }

type signInResetFlow struct {
	formName             string
	step                 string
	email                string
	password             string
	passwordConfirmation string
	form                 url.Values
	submitted            bool
}

func (s *signInResetFlow) fieldErrors(ctx context.Context) (pwErr, confirmErr []string) {
	if s.step != "new" {
		return nil, nil
	}
	pwKey := s.formName + "[password]"
	confirmKey := s.formName + "[password_confirmation]"
	if !s.submitted && !moja.Used(s.form, pwKey) && !moja.Used(s.form, confirmKey) {
		return nil, nil
	}
	if utf8.RuneCountInString(s.password) < 12 {
		if s.submitted || moja.Used(s.form, pwKey) {
			pwErr = []string{fmt.Sprintf("should be at least %v character(s)", 12)}
		}
	} else if s.password != s.passwordConfirmation {
		if s.submitted || moja.Used(s.form, confirmKey) {
			confirmErr = []string{"The two are not the same."}
		}
	}
	return pwErr, confirmErr
}

func (s *signInResetFlow) handle(e *Event) {
	pwKey := s.formName + "[password]"
	confirmKey := s.formName + "[password_confirmation]"
	emailKey := s.formName + "[email]"

	switch e.Name {
	case "change":
		s.form = e.Form
		if e.has(emailKey) {
			s.email = e.get(emailKey)
		}
		if e.has(pwKey) {
			s.password = e.get(pwKey)
		}
		if e.has(confirmKey) {
			s.passwordConfirmation = e.get(confirmKey)
		}
	case "next":
		s.form = e.Form
		if e.has(emailKey) {
			s.email = e.get(emailKey)
		}
		if e.has(pwKey) {
			s.password = e.get(pwKey)
		}
		if e.has(confirmKey) {
			s.passwordConfirmation = e.get(confirmKey)
		}
		if s.step == "ask" {
			s.step = "sent"
		} else {
			s.submitted = true
			if utf8.RuneCountInString(s.password) >= 12 && s.password == s.passwordConfirmation {
				s.step = "done"
			} else {
				s.step = "new"
			}
		}
	case "again":
		s.step = "sent"
	case "restart":
		s.step = "ask"
	}
}

templ (s *signInResetFlow) view() {
	{{
		pwErr, confirmErr := s.fieldErrors(ctx)
		strength := signInResetStrength(s.password)
	}}
	<div id="example" class="w-full">
		@ui.SignInReset(ui.SignInResetProps{
			ID:                   "example-block",
			Class:                "min-h-160 rounded-xl",
			FormName:             s.formName,
			Email:                ui.SignInSimpleField{Value: s.email},
			Password:             ui.SignInSimpleField{Value: s.password, Errors: pwErr},
			PasswordConfirmation: ui.SignInSimpleField{Value: s.passwordConfirmation, Errors: confirmErr},
			Step:                 s.step,
			Strength:             &strength,
			PasswordHint:         "At least 12 characters.",
			OnChange:             moja.Post("change"),
			OnSubmit:             moja.Post("next"),
			OnResend:             moja.Post("again"),
			OnRestart:            moja.Post("restart"),
			SignInHref:           "#sign-in",
			Logo:                 signInResetLogo(),
		})
	</div>
}

func signInResetStrength(password string) int {
	n := utf8.RuneCountInString(password)
	score := 0
	if n >= 12 {
		score++
	}
	if n >= 16 {
		score++
	}
	hasNonLower, hasUpper, hasDigit := false, false, false
	for _, r := range password {
		if r < 'a' || r > 'z' {
			hasNonLower = true
		}
		if unicode.IsUpper(r) {
			hasUpper = true
		}
		if unicode.IsDigit(r) {
			hasDigit = true
		}
	}
	if hasNonLower {
		score++
	}
	if hasUpper && hasDigit {
		score++
	}
	return score
}

templ signInResetLogo() {
	<span class="flex size-7 items-center justify-center rounded-md bg-primary text-primary-foreground">
		@ui.Icon(ui.IconProps{Name: "shopping-cart"})
	</span>
	Your app
}
```

## Installation

```bash
mix moja_ui.add sign_in_reset
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Examples

### A new password

```elixir
defmodule MyAppWeb.SignInResetNewPassword do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInReset
  import MyAppWeb.Components.UI.Icon

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "chosen") end)
     |> assign_new(:step, fn -> "new" end)}
  end

  @impl true
  def handle_event("change", %{"chosen" => params}, socket),
    do: {:noreply, assign(socket, form: form_of(params))}

  # An example only: a host sends the link, and saves the new password.
  def handle_event("next", %{"chosen" => params}, %{assigns: %{step: "ask"}} = socket),
    do: {:noreply, assign(socket, form: form_of(params), step: "sent")}

  def handle_event("next", %{"chosen" => params}, socket) do
    form = form_of(Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end))
    {:noreply, assign(socket, form: form, step: if(form.errors == [], do: "done", else: "new"))}
  end

  def handle_event("again", _params, socket), do: {:noreply, assign(socket, step: "sent")}
  def handle_event("restart", _params, socket), do: {:noreply, assign(socket, step: "ask")}

  defp form_of(params), do: to_form(params, as: "chosen", errors: errors(params))

  defp errors(%{"password" => password} = params) do
    cond do
      String.length(password) < 12 ->
        [password: {"should be at least %{count} character(s)", [count: 12]}]

      password != params["password_confirmation"] ->
        [password_confirmation: {"The two are not the same.", []}]

      true ->
        []
    end
  end

  defp errors(_params), do: []

  # 0 to 4. A host may ask a library that knows the common passwords.
  defp strength(password) do
    Enum.count(
      [
        String.length(password) >= 12,
        String.length(password) >= 16,
        password =~ ~r/[^a-z]/,
        password =~ ~r/[A-Z]/ and password =~ ~r/[0-9]/
      ],
      & &1
    )
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_reset
        id={"#{@id}-block"}
        class="min-h-160 rounded-xl"
        form={@form}
        step={@step}
        strength={strength(@form[:password].value || "")}
        password_hint="At least 12 characters."
        on_change="change"
        on_submit="next"
        on_resend="again"
        on_restart="restart"
        sign_in_href="#sign-in"
        target={@myself}
      >
        <:logo>
          <span class="flex size-7 items-center justify-center rounded-md bg-primary text-primary-foreground">
            <.icon name="shopping-cart" />
          </span>
          Your app
        </:logo>
      </.sign_in_reset>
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
	"unicode"
	"unicode/utf8"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSignInResetNewPassword() Example { return &signInResetFlow{formName: "chosen", step: "new"} }

type signInResetFlow struct {
	formName             string
	step                 string
	email                string
	password             string
	passwordConfirmation string
	form                 url.Values
	submitted            bool
}

func (s *signInResetFlow) fieldErrors(ctx context.Context) (pwErr, confirmErr []string) {
	if s.step != "new" {
		return nil, nil
	}
	pwKey := s.formName + "[password]"
	confirmKey := s.formName + "[password_confirmation]"
	if !s.submitted && !moja.Used(s.form, pwKey) && !moja.Used(s.form, confirmKey) {
		return nil, nil
	}
	if utf8.RuneCountInString(s.password) < 12 {
		if s.submitted || moja.Used(s.form, pwKey) {
			pwErr = []string{fmt.Sprintf("should be at least %v character(s)", 12)}
		}
	} else if s.password != s.passwordConfirmation {
		if s.submitted || moja.Used(s.form, confirmKey) {
			confirmErr = []string{"The two are not the same."}
		}
	}
	return pwErr, confirmErr
}

func (s *signInResetFlow) handle(e *Event) {
	pwKey := s.formName + "[password]"
	confirmKey := s.formName + "[password_confirmation]"
	emailKey := s.formName + "[email]"

	switch e.Name {
	case "change":
		s.form = e.Form
		if e.has(emailKey) {
			s.email = e.get(emailKey)
		}
		if e.has(pwKey) {
			s.password = e.get(pwKey)
		}
		if e.has(confirmKey) {
			s.passwordConfirmation = e.get(confirmKey)
		}
	case "next":
		s.form = e.Form
		if e.has(emailKey) {
			s.email = e.get(emailKey)
		}
		if e.has(pwKey) {
			s.password = e.get(pwKey)
		}
		if e.has(confirmKey) {
			s.passwordConfirmation = e.get(confirmKey)
		}
		if s.step == "ask" {
			s.step = "sent"
		} else {
			s.submitted = true
			if utf8.RuneCountInString(s.password) >= 12 && s.password == s.passwordConfirmation {
				s.step = "done"
			} else {
				s.step = "new"
			}
		}
	case "again":
		s.step = "sent"
	case "restart":
		s.step = "ask"
	}
}

templ (s *signInResetFlow) view() {
	{{
		pwErr, confirmErr := s.fieldErrors(ctx)
		strength := signInResetStrength(s.password)
	}}
	<div id="example" class="w-full">
		@ui.SignInReset(ui.SignInResetProps{
			ID:                   "example-block",
			Class:                "min-h-160 rounded-xl",
			FormName:             s.formName,
			Email:                ui.SignInSimpleField{Value: s.email},
			Password:             ui.SignInSimpleField{Value: s.password, Errors: pwErr},
			PasswordConfirmation: ui.SignInSimpleField{Value: s.passwordConfirmation, Errors: confirmErr},
			Step:                 s.step,
			Strength:             &strength,
			PasswordHint:         "At least 12 characters.",
			OnChange:             moja.Post("change"),
			OnSubmit:             moja.Post("next"),
			OnResend:             moja.Post("again"),
			OnRestart:            moja.Post("restart"),
			SignInHref:           "#sign-in",
			Logo:                 signInResetLogo(),
		})
	</div>
}

func signInResetStrength(password string) int {
	n := utf8.RuneCountInString(password)
	score := 0
	if n >= 12 {
		score++
	}
	if n >= 16 {
		score++
	}
	hasNonLower, hasUpper, hasDigit := false, false, false
	for _, r := range password {
		if r < 'a' || r > 'z' {
			hasNonLower = true
		}
		if unicode.IsUpper(r) {
			hasUpper = true
		}
		if unicode.IsDigit(r) {
			hasDigit = true
		}
	}
	if hasNonLower {
		score++
	}
	if hasUpper && hasDigit {
		score++
	}
	return score
}

templ signInResetLogo() {
	<span class="flex size-7 items-center justify-center rounded-md bg-primary text-primary-foreground">
		@ui.Icon(ui.IconProps{Name: "shopping-cart"})
	</span>
	Your app
}
```

### A link that no longer works

```elixir
defmodule MyAppWeb.SignInResetExpired do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInReset
  import MyAppWeb.Components.UI.Icon

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "expired") end)
     |> assign_new(:step, fn -> "expired" end)}
  end

  @impl true
  def handle_event("change", %{"expired" => params}, socket),
    do: {:noreply, assign(socket, form: form_of(params))}

  # An example only: a host sends the link, and saves the new password.
  def handle_event("next", %{"expired" => params}, %{assigns: %{step: "ask"}} = socket),
    do: {:noreply, assign(socket, form: form_of(params), step: "sent")}

  def handle_event("next", %{"expired" => params}, socket) do
    form = form_of(Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end))
    {:noreply, assign(socket, form: form, step: if(form.errors == [], do: "done", else: "new"))}
  end

  def handle_event("again", _params, socket), do: {:noreply, assign(socket, step: "sent")}
  def handle_event("restart", _params, socket), do: {:noreply, assign(socket, step: "ask")}

  defp form_of(params), do: to_form(params, as: "expired", errors: errors(params))

  defp errors(%{"password" => password} = params) do
    cond do
      String.length(password) < 12 ->
        [password: {"should be at least %{count} character(s)", [count: 12]}]

      password != params["password_confirmation"] ->
        [password_confirmation: {"The two are not the same.", []}]

      true ->
        []
    end
  end

  defp errors(_params), do: []

  # 0 to 4. A host may ask a library that knows the common passwords.
  defp strength(password) do
    Enum.count(
      [
        String.length(password) >= 12,
        String.length(password) >= 16,
        password =~ ~r/[^a-z]/,
        password =~ ~r/[A-Z]/ and password =~ ~r/[0-9]/
      ],
      & &1
    )
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_reset
        id={"#{@id}-block"}
        class="min-h-160 rounded-xl"
        form={@form}
        step={@step}
        strength={strength(@form[:password].value || "")}
        password_hint="At least 12 characters."
        on_change="change"
        on_submit="next"
        on_resend="again"
        on_restart="restart"
        sign_in_href="#sign-in"
        target={@myself}
      >
        <:logo>
          <span class="flex size-7 items-center justify-center rounded-md bg-primary text-primary-foreground">
            <.icon name="shopping-cart" />
          </span>
          Your app
        </:logo>
      </.sign_in_reset>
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
	"unicode"
	"unicode/utf8"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSignInResetExpired() Example { return &signInResetFlow{formName: "expired", step: "expired"} }

type signInResetFlow struct {
	formName             string
	step                 string
	email                string
	password             string
	passwordConfirmation string
	form                 url.Values
	submitted            bool
}

func (s *signInResetFlow) fieldErrors(ctx context.Context) (pwErr, confirmErr []string) {
	if s.step != "new" {
		return nil, nil
	}
	pwKey := s.formName + "[password]"
	confirmKey := s.formName + "[password_confirmation]"
	if !s.submitted && !moja.Used(s.form, pwKey) && !moja.Used(s.form, confirmKey) {
		return nil, nil
	}
	if utf8.RuneCountInString(s.password) < 12 {
		if s.submitted || moja.Used(s.form, pwKey) {
			pwErr = []string{fmt.Sprintf("should be at least %v character(s)", 12)}
		}
	} else if s.password != s.passwordConfirmation {
		if s.submitted || moja.Used(s.form, confirmKey) {
			confirmErr = []string{"The two are not the same."}
		}
	}
	return pwErr, confirmErr
}

func (s *signInResetFlow) handle(e *Event) {
	pwKey := s.formName + "[password]"
	confirmKey := s.formName + "[password_confirmation]"
	emailKey := s.formName + "[email]"

	switch e.Name {
	case "change":
		s.form = e.Form
		if e.has(emailKey) {
			s.email = e.get(emailKey)
		}
		if e.has(pwKey) {
			s.password = e.get(pwKey)
		}
		if e.has(confirmKey) {
			s.passwordConfirmation = e.get(confirmKey)
		}
	case "next":
		s.form = e.Form
		if e.has(emailKey) {
			s.email = e.get(emailKey)
		}
		if e.has(pwKey) {
			s.password = e.get(pwKey)
		}
		if e.has(confirmKey) {
			s.passwordConfirmation = e.get(confirmKey)
		}
		if s.step == "ask" {
			s.step = "sent"
		} else {
			s.submitted = true
			if utf8.RuneCountInString(s.password) >= 12 && s.password == s.passwordConfirmation {
				s.step = "done"
			} else {
				s.step = "new"
			}
		}
	case "again":
		s.step = "sent"
	case "restart":
		s.step = "ask"
	}
}

templ (s *signInResetFlow) view() {
	{{
		pwErr, confirmErr := s.fieldErrors(ctx)
		strength := signInResetStrength(s.password)
	}}
	<div id="example" class="w-full">
		@ui.SignInReset(ui.SignInResetProps{
			ID:                   "example-block",
			Class:                "min-h-160 rounded-xl",
			FormName:             s.formName,
			Email:                ui.SignInSimpleField{Value: s.email},
			Password:             ui.SignInSimpleField{Value: s.password, Errors: pwErr},
			PasswordConfirmation: ui.SignInSimpleField{Value: s.passwordConfirmation, Errors: confirmErr},
			Step:                 s.step,
			Strength:             &strength,
			PasswordHint:         "At least 12 characters.",
			OnChange:             moja.Post("change"),
			OnSubmit:             moja.Post("next"),
			OnResend:             moja.Post("again"),
			OnRestart:            moja.Post("restart"),
			SignInHref:           "#sign-in",
			Logo:                 signInResetLogo(),
		})
	</div>
}

func signInResetStrength(password string) int {
	n := utf8.RuneCountInString(password)
	score := 0
	if n >= 12 {
		score++
	}
	if n >= 16 {
		score++
	}
	hasNonLower, hasUpper, hasDigit := false, false, false
	for _, r := range password {
		if r < 'a' || r > 'z' {
			hasNonLower = true
		}
		if unicode.IsUpper(r) {
			hasUpper = true
		}
		if unicode.IsDigit(r) {
			hasDigit = true
		}
	}
	if hasNonLower {
		score++
	}
	if hasUpper && hasDigit {
		score++
	}
	return score
}

templ signInResetLogo() {
	<span class="flex size-7 items-center justify-center rounded-md bg-primary text-primary-foreground">
		@ui.Icon(ui.IconProps{Name: "shopping-cart"})
	</span>
	Your app
}
```

## About

A block. It changes no password: the host sends the link, checks it, and saves.
`step` says which of the five pages shows.

    <.sign_in_reset id="reset" step={@step} form={@form} on_change="keep"
      on_submit="next" on_resend="send" sign_in_href="/sign-in" />

| Step | What it shows |
|---|---|
| `ask` | A form with the field `email` |
| `sent` | Where the link went, and a way to send it again |
| `new` | A form with `password` and `password_confirmation` |
| `done` | That the password is changed, with a link to sign in |
| `expired` | That the link no longer works, with a button for a new one |

The link in the email opens your page with `step="new"`, or `expired`.
`strength`, from 0 to 4, comes from the host as on `password_input`.

Say the same whether the address has an account or not.

## API Reference

### `<.sign_in_reset>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | Part ids are derived from it. |
| `form` (Required) | `Phoenix.HTML.Form` | `—` | Its fields are `email`, `password` and `password_confirmation`. |
| `step` | `"ask" \| "sent" \| "new" \| "done" \| "expired"` | `"ask"` | Which page shows. |
| `on_submit` (Required) | `any` | `—` | An event name or a `%JS{}` for the `phx-submit` of both forms. |
| `on_change` | `any` | `nil` | An event name or a `%JS{}` for `phx-change`. |
| `on_resend` | `any` | `nil` | Shows "Send it again" and sends this event. |
| `resend_in` | `integer` | `0` | The seconds until it may be sent again. |
| `on_restart` | `any` | `nil` | Goes back to `ask`, from `sent` and `expired`. |
| `target` | `any` | `nil` | `phx-target` for the events. |
| `sign_in_href` | `string` | `nil` | Where the person signs in. |
| `strength` | `integer` | `nil` | How strong the new password is, 0 to 4. |
| `password_hint` | `string` | `nil` | The password's rules, under the field. |
| `error` | `string` | `nil` | What went wrong with the whole attempt. |
| `loading` | `boolean` | `false` | The button shows that the host is at work. |
| `class` | `any` | `nil` | Merged into the classes of the whole block. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `logo` |  | Your mark and name, over the card. |
| `note` |  | The small print under the card. |

## API Reference (Go)

### `ui.SignInReset`

`SignInReset(p SignInResetProps)`

SignInReset renders a password reset page inside AuthPage.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | ID is required; part ids derive from it. |
| `FormName` | `string` |  |
| `Email` | `SignInSimpleField` |  |
| `Password` | `SignInSimpleField` |  |
| `PasswordConfirmation` | `SignInSimpleField` |  |
| `Step` | `string` | "ask" (default), "sent", "new", "done", or "expired". |
| `OnSubmit` | `moja.JS` | OnSubmit is required. |
| `OnChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `OnResend` | `moja.JS` | Shows "Send it again" and sends this event. |
| `ResendIn` | `int` | The seconds until it may be sent again. |
| `OnRestart` | `moja.JS` | Goes back to `ask`, from `sent` and `expired`. |
| `SignInHref` | `string` | Where the person signs in. |
| `Strength` | `*int` | How strong the new password is, 0 to 4. |
| `PasswordHint` | `string` | The password's rules, under the field. |
| `Error` | `string` | What went wrong with the whole attempt. |
| `Loading` | `bool` | The button shows that the host is at work. |
| `Logo` | `templ.Component` | Your mark and name, over the card. |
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
