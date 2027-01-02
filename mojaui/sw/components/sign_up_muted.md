# Sign Up Muted

Fomu ya kufungua akaunti, katika kadi kwenye ukurasa mtulivu.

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

## Usakinishaji

```bash
mix moja_ui.add sign_up_muted
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Mifano

### Njia nyingine za kuingia kwanza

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

## Kuhusu

Sehemu tayari. Fomu ni `sign_up_simple`, na sifa zake na matukio, na ukurasa ni `auth_page` ya `sign_in_muted`: alama yako juu ya kadi na maandishi madogo chini yake. Haiundi chochote.

## Marejeo ya API

### `<.sign_up_muted>`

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
| `note` |  | maandishi madogo chini ya kadi. |

## Marejeo ya API (Go)

### `ui.SignUpMuted`

`SignUpMuted(p SignUpMutedProps)`

SignUpMuted renders a sign-up form inside a centered card on AuthPage.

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
| `HideName` | `bool` |  |
| `PasswordHint` | `string` | sheria za nenosiri, chini ya sehemu yake. |
| `Confirm` | `bool` |  |
| `ProvidersFirst` | `bool` |  |
| `Terms` | `string` | maneno kando ya kisanduku ambacho mtu lazima akiweke alama. Bila yake hakuna kisanduku. |
| `TermsHref` | `string` | mahali masharti yanaposomwa. |
| `Logo` | `templ.Component` | alama juu ya kichwa. |
| `Providers` | `templ.Component` | njia nyingine za kujisajili, chini ya fomu, baada ya "au". |
| `Footer` | `templ.Component` | mstari wa mwisho, kama kiungo cha kuingia. |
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
