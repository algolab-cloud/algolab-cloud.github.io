# Sign Up Simple

Fomu ya kufungua akaunti: jina, barua pepe, nenosiri na masharti, yenye makosa na njia nyingine.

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

## Usakinishaji

```bash
mix moja_ui.add sign_up_simple
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Mifano

### Na masharti na njia nyingine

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

### Barua pepe tu, na hitilafu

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

## Kuhusu

Sehemu tayari: ni HTML tu juu ya `field`, `input`, `checkbox`, `button` na `alert`, pamoja na kichwa na mstari wa "au" wa `sign_in_simple`. Haiundi chochote. Mfumo wako unapokea matukio ya fomu (au POST yake) na kuyakagua.

```heex
<.sign_up_simple
  id="sign-up"
  form={@form}
  on_change="check"
  on_submit="create"
  password_hint="Angalau herufi 12."
  terms="Nakubali masharti ya matumizi"
  terms_href="/terms"
/>
```

### Makosa

`error` ni mstari mmoja kuhusu jaribio zima. Makosa ya sehemu moja yanatoka kwenye `form`. Mfumo wako unaweka sheria za nenosiri na kuzisema katika `password_hint`.

## Marejeo ya API

### `<.sign_up_simple>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya sehemu zake vinatokana nayo. |
| `form` (Inahitajika) | `Phoenix.HTML.Form` | `—` | sehemu zake ni `name`, `email`, `password` na `terms`. |
| `on_submit` | `any` | `nil` | jina la tukio au `%JS{}` la `phx-submit`. Lazima, isipokuwa umetoa `action`. |
| `on_change` | `any` | `nil` | jina la tukio au `%JS{}` la `phx-change`. |
| `target` | `any` | `nil` | `phx-target` ya matukio. |
| `action` | `string` | `nil` | ambako kivinjari kinatuma fomu. |
| `trigger_action` | `boolean` | `false` | inatuma fomu kwa `action` sasa (`phx-trigger-action`). |
| `error` | `string` | `nil` | kilichoharibika kwa jaribio zima. |
| `loading` | `boolean` | `false` | kitufe kinaonyesha kwamba mfumo unafanya kazi. |
| `disabled` | `boolean` | `false` | inazima fomu nzima. |
| `title` | `string` | `nil` | chaguo-msingi ni "Fungua akaunti". |
| `description` | `string` | `nil` | mstari chini ya kichwa. |
| `submit_label` | `string` | `nil` | chaguo-msingi ni "Fungua akaunti". |
| `show_name` | `boolean` | `true` | inauliza jina la mtu. |
| `password_hint` | `string` | `nil` | sheria za nenosiri, chini ya sehemu yake. |
| `confirm` | `boolean` | `false` | inauliza nenosiri mara mbili: sehemu `password_confirmation`. |
| `providers_first` | `boolean` | `false` | inaweka `:providers` juu ya fomu, na "au" kati yao. |
| `terms` | `string` | `nil` | maneno kando ya kisanduku ambacho mtu lazima akiweke alama. Bila yake hakuna kisanduku. |
| `terms_href` | `string` | `nil` | mahali masharti yanaposomwa. |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele cha juu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `logo` |  | alama juu ya kichwa. |
| `providers` |  | njia nyingine za kujisajili, chini ya fomu, baada ya "au". |
| `footer` |  | mstari wa mwisho, kama kiungo cha kuingia. |

## Marejeo ya API (Go)

### `ui.SignUpSimple`

`SignUpSimple(p SignUpSimpleProps)`

SignUpSimple renders an account creation form in one narrow column.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | vitambulisho vya sehemu zake vinatokana nayo. |
| `FormName` | `string` |  |
| `Name` | `SignInSimpleField` |  |
| `Email` | `SignInSimpleField` |  |
| `Password` | `SignInSimpleField` |  |
| `PasswordConfirmation` | `SignInSimpleField` |  |
| `TermsField` | `SignInSimpleField` |  |
| `TermsChecked` | `bool` |  |
| `OnSubmit` | `moja.JS` | OnSubmit or Action is required. |
| `OnChange` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
| `Action` | `string` | ambako kivinjari kinatuma fomu. |
| `TriggerAction` | `bool` |  |
| `Error` | `string` | kilichoharibika kwa jaribio zima. |
| `Loading` | `bool` | kitufe kinaonyesha kwamba mfumo unafanya kazi. |
| `Disabled` | `bool` | inazima fomu nzima. |
| `Title` | `string` | chaguo-msingi ni "Fungua akaunti". |
| `Description` | `string` | mstari chini ya kichwa. |
| `SubmitLabel` | `string` | chaguo-msingi ni "Fungua akaunti". |
| `HideName` | `bool` | HideName omits the name field (shown by default). |
| `PasswordHint` | `string` | sheria za nenosiri, chini ya sehemu yake. |
| `Confirm` | `bool` |  |
| `ProvidersFirst` | `bool` |  |
| `Terms` | `string` | maneno kando ya kisanduku ambacho mtu lazima akiweke alama. Bila yake hakuna kisanduku. |
| `TermsHref` | `string` | mahali masharti yanaposomwa. |
| `Logo` | `templ.Component` | alama juu ya kichwa. |
| `Providers` | `templ.Component` | njia nyingine za kujisajili, chini ya fomu, baada ya "au". |
| `Footer` | `templ.Component` | mstari wa mwisho, kama kiungo cha kuingia. |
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
