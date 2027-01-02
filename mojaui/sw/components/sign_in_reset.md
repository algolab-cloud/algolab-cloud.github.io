# Sign In Reset

Nenosiri lililosahaulika mwanzo hadi mwisho: omba kiungo, chagua nenosiri jipya, tayari.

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

## Usakinishaji

```bash
mix moja_ui.add sign_in_reset
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Mifano

### Nenosiri jipya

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

### Kiungo kisichofanya kazi tena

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

## Kuhusu

Sehemu tayari. Haibadilishi nenosiri lolote: mfumo wako unatuma kiungo, unakikagua na kuhifadhi. `step` inasema ni ukurasa upi kati ya mitano unaoonekana.

| Hatua | Inachoonyesha |
|---|---|
| `ask` | Fomu yenye sehemu `email` |
| `sent` | Kiungo kimetumwa wapi, na njia ya kukituma tena |
| `new` | Fomu yenye `password` na `password_confirmation` |
| `done` | Kwamba nenosiri limebadilishwa, na kiungo cha kuingia |
| `expired` | Kwamba kiungo hakifanyi kazi tena, na kitufe cha kuomba kipya |

Kiungo cha kwenye barua pepe kinafungua ukurasa wako na `step="new"`, au `expired`. `strength`, kutoka 0 hadi 4, inatoka kwenye mfumo wako kama kwenye `password_input`.

Sema vilevile iwe anwani ina akaunti au haina.

## Marejeo ya API

### `<.sign_in_reset>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya sehemu zake vinatokana nayo. |
| `form` (Inahitajika) | `Phoenix.HTML.Form` | `—` | sehemu zake ni `email`, `password` na `password_confirmation`. |
| `step` | `"ask" \| "sent" \| "new" \| "done" \| "expired"` | `"ask"` | ni ukurasa upi unaoonekana. |
| `on_submit` (Inahitajika) | `any` | `—` | jina la tukio au `%JS{}` la `phx-submit` ya fomu zote mbili. |
| `on_change` | `any` | `nil` | jina la tukio au `%JS{}` la `phx-change`. |
| `on_resend` | `any` | `nil` | inaonyesha "Tuma tena" na kutuma tukio hili. |
| `resend_in` | `integer` | `0` | sekunde zilizobaki kabla ya kutuma tena. |
| `on_restart` | `any` | `nil` | inarudi `ask`, kutoka `sent` na `expired`. |
| `target` | `any` | `nil` | `phx-target` ya matukio. |
| `sign_in_href` | `string` | `nil` | mahali mtu anapoingia. |
| `strength` | `integer` | `nil` | nguvu ya nenosiri jipya, 0 hadi 4. |
| `password_hint` | `string` | `nil` | sheria za nenosiri, chini ya sehemu yake. |
| `error` | `string` | `nil` | kilichoharibika kwa jaribio zima. |
| `loading` | `boolean` | `false` | kitufe kinaonyesha kwamba mfumo unafanya kazi. |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele cha juu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `logo` |  | alama yako na jina, juu ya kadi. |
| `note` |  | maandishi madogo chini ya kadi. |

## Marejeo ya API (Go)

### `ui.SignInReset`

`SignInReset(p SignInResetProps)`

SignInReset renders a password reset page inside AuthPage.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | vitambulisho vya sehemu zake vinatokana nayo. |
| `FormName` | `string` |  |
| `Email` | `SignInSimpleField` |  |
| `Password` | `SignInSimpleField` |  |
| `PasswordConfirmation` | `SignInSimpleField` |  |
| `Step` | `string` | ni ukurasa upi unaoonekana. |
| `OnSubmit` | `moja.JS` | OnSubmit is required. |
| `OnChange` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
| `OnResend` | `moja.JS` | inaonyesha "Tuma tena" na kutuma tukio hili. |
| `ResendIn` | `int` | sekunde zilizobaki kabla ya kutuma tena. |
| `OnRestart` | `moja.JS` | inarudi `ask`, kutoka `sent` na `expired`. |
| `SignInHref` | `string` | mahali mtu anapoingia. |
| `Strength` | `*int` | nguvu ya nenosiri jipya, 0 hadi 4. |
| `PasswordHint` | `string` | sheria za nenosiri, chini ya sehemu yake. |
| `Error` | `string` | kilichoharibika kwa jaribio zima. |
| `Loading` | `bool` | kitufe kinaonyesha kwamba mfumo unafanya kazi. |
| `Logo` | `templ.Component` | alama yako na jina, juu ya kadi. |
| `Note` | `templ.Component` | maandishi madogo chini ya kadi. |
| `Class` | `string` | madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SignInSimpleField`

SignInSimpleField holds one field's value, validation errors, and optional id/name overrides.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Name` | `string` |  |
| `Value` | `string` |  |
| `Errors` | `[]string` |  |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake. `Enter` ndani ya sehemu hutuma fomu.
