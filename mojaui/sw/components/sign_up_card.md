# Sign Up Card

Fomu ya kufungua akaunti na picha pamoja katika kadi moja pana.

```elixir
defmodule MyAppWeb.SignUpCardBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignUpCard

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
      <.sign_up_card
        id={"#{@id}-block"}
        class="min-h-160 rounded-xl"
        form={@form}
        on_change="check"
        on_submit="create"
        confirm
        password_hint="At least 12 characters."
        target={@myself}
      >
        <:aside><.picture /></:aside><:footer>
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
      </.sign_up_card>
    </div>
    """
  end

  # Your own picture goes here. This one is drawn, so it follows the theme.
  defp picture(assigns) do
    ~H"""
    <svg
      viewBox="0 0 400 560"
      preserveAspectRatio="xMidYMax slice"
      aria-hidden="true"
      class="absolute inset-0 size-full"
    >
      <circle cx="285" cy="170" r="58" class="fill-primary/25" />
      <path d="M0 330 Q90 250 190 310 T400 270 V560 H0Z" class="fill-primary/15" />
      <path d="M0 400 Q120 320 230 390 T400 350 V560 H0Z" class="fill-primary/30" />
      <path d="M0 480 Q140 410 260 465 T400 440 V560 H0Z" class="fill-primary/60" />
      <path
        d="M92 452 V398 M92 398 q-26 -16 -44 2 M92 398 q26 -16 44 2 M92 398 q-14 -30 -34 -28 M92 398 q14 -30 34 -28"
        class="fill-none stroke-primary/70"
        stroke-width="5"
        stroke-linecap="round"
      />
    </svg>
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

func openSignUpCardBasic() Example { return &signUpCardBasic{} }

type signUpCardBasic struct {
	name                 string
	email                string
	password             string
	passwordConfirmation string
	form                 url.Values
	submitted            bool
	done                 bool
}

func (s *signUpCardBasic) fieldErrors(ctx context.Context) (pwErr, confirmErr []string) {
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

func (s *signUpCardBasic) handle(e *Event) {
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

templ (s *signUpCardBasic) view() {
	{{ pwErr, confirmErr := s.fieldErrors(ctx) }}
	<div id="example" class="w-full">
		@ui.SignUpCard(ui.SignUpCardProps{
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
			Aside:                signUpCardPicture(),
			Footer:               signUpCardFooter(s.done),
			Note:                 signUpCardNote(),
		})
	</div>
}

templ signUpCardPicture() {
	<svg
		viewBox="0 0 400 560"
		preserveAspectRatio="xMidYMax slice"
		aria-hidden="true"
		class="absolute inset-0 size-full"
	>
		<circle cx="285" cy="170" r="58" class="fill-primary/25"></circle>
		<path d="M0 330 Q90 250 190 310 T400 270 V560 H0Z" class="fill-primary/15"></path>
		<path d="M0 400 Q120 320 230 390 T400 350 V560 H0Z" class="fill-primary/30"></path>
		<path d="M0 480 Q140 410 260 465 T400 440 V560 H0Z" class="fill-primary/60"></path>
		<path
			d="M92 452 V398 M92 398 q-26 -16 -44 2 M92 398 q26 -16 44 2 M92 398 q-14 -30 -34 -28 M92 398 q14 -30 34 -28"
			class="fill-none stroke-primary/70"
			stroke-width="5"
			stroke-linecap="round"
		></path>
	</svg>
}

templ signUpCardFooter(done bool) {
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

templ signUpCardNote() {
	By going on you accept the
	<a href="#terms">terms of use</a>.
}
```

## Usakinishaji

```bash
mix moja_ui.add sign_up_card
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Mifano

### Wakati akaunti inafunguliwa

```elixir
defmodule MyAppWeb.SignUpCardLoading do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignUpCard

  @impl true
  # It is on its way already.
  def handle_event("create", _params, socket), do: {:noreply, socket}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_up_card
        id={"#{@id}-block"}
        class="min-h-160 rounded-xl"
        form={to_form(%{"name" => "Asha K.", "email" => "asha@example.com"}, as: "making")}
        on_submit="create"
        target={@myself}
        loading
        disabled
      >
        <:aside><.picture /></:aside>
      </.sign_up_card>
    </div>
    """
  end

  # Your own picture goes here. This one is drawn, so it follows the theme.
  defp picture(assigns) do
    ~H"""
    <svg
      viewBox="0 0 400 560"
      preserveAspectRatio="xMidYMax slice"
      aria-hidden="true"
      class="absolute inset-0 size-full"
    >
      <circle cx="285" cy="170" r="58" class="fill-primary/25" />
      <path d="M0 330 Q90 250 190 310 T400 270 V560 H0Z" class="fill-primary/15" />
      <path d="M0 400 Q120 320 230 390 T400 350 V560 H0Z" class="fill-primary/30" />
      <path d="M0 480 Q140 410 260 465 T400 440 V560 H0Z" class="fill-primary/60" />
      <path
        d="M92 452 V398 M92 398 q-26 -16 -44 2 M92 398 q26 -16 44 2 M92 398 q-14 -30 -34 -28 M92 398 q14 -30 34 -28"
        class="fill-none stroke-primary/70"
        stroke-width="5"
        stroke-linecap="round"
      />
    </svg>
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

func openSignUpCardLoading() Example { return &signUpCardLoading{} }

type signUpCardLoading struct{}

func (s *signUpCardLoading) handle(*Event) {}

templ (s *signUpCardLoading) view() {
	<div id="example" class="w-full">
		@ui.SignUpCard(ui.SignUpCardProps{
			ID:       "example-block",
			Class:    "min-h-160 rounded-xl",
			FormName: "making",
			Name:     ui.SignInSimpleField{Value: "Asha K."},
			Email:    ui.SignInSimpleField{Value: "asha@example.com"},
			OnSubmit: moja.Post("create"),
			Loading:  true,
			Disabled: true,
			Aside:    signUpCardPicture(),
		})
	</div>
}

templ signUpCardPicture() {
	<svg
		viewBox="0 0 400 560"
		preserveAspectRatio="xMidYMax slice"
		aria-hidden="true"
		class="absolute inset-0 size-full"
	>
		<circle cx="285" cy="170" r="58" class="fill-primary/25"></circle>
		<path d="M0 330 Q90 250 190 310 T400 270 V560 H0Z" class="fill-primary/15"></path>
		<path d="M0 400 Q120 320 230 390 T400 350 V560 H0Z" class="fill-primary/30"></path>
		<path d="M0 480 Q140 410 260 465 T400 440 V560 H0Z" class="fill-primary/60"></path>
		<path
			d="M92 452 V398 M92 398 q-26 -16 -44 2 M92 398 q26 -16 44 2 M92 398 q-14 -30 -34 -28 M92 398 q14 -30 34 -28"
			class="fill-none stroke-primary/70"
			stroke-width="5"
			stroke-linecap="round"
		></path>
	</svg>
}
```

## Kuhusu

Sehemu tayari. Fomu ni `sign_up_simple`, ukurasa ni `auth_page` ya `sign_in_muted`, na nusu mbili ni za `sign_in_card`. Haiundi chochote.

Chini ya 48rem kadi ina fomu peke yake na `:aside` inafichwa, kwa hiyo usiseme huko jambo ambalo mtu lazima alisome.

## Marejeo ya API

### `<.sign_up_card>`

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
| `aside_side` | `"start" \| "end"` | `"start"` | upande wa `:aside`. `start` ni kushoto kwa maandishi ya kushoto-kwenda-kulia. |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele cha juu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `aside` |  | picha au maneno machache. Hufichwa pale sehemu ni nyembamba kuliko 48rem. |
| `logo` |  | alama juu ya kichwa. |
| `providers` |  | njia nyingine za kujisajili, chini ya fomu, baada ya "au". |
| `footer` |  | mstari wa mwisho, kama kiungo cha kuingia. |
| `note` |  | maandishi madogo chini ya kadi. |

## Marejeo ya API (Go)

### `ui.SignUpCard`

`SignUpCard(p SignUpCardProps)`

SignUpCard renders a sign-up form and an optional aside together inside a wide card on AuthPage.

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
| `AsideSide` | `string` | "start" (default) or "end". |
| `Aside` | `templ.Component` | picha au maneno machache. Hufichwa pale sehemu ni nyembamba kuliko 48rem. |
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
