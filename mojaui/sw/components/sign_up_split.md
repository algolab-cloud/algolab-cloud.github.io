# Sign Up Split

Fomu ya kufungua akaunti kando ya picha au ujumbe.

```elixir
defmodule MyAppWeb.SignUpSplitBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignUpSplit

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "joined") end)
     |> assign_new(:done, fn -> false end)}
  end

  @impl true
  def handle_event("check", %{"joined" => params}, socket) do
    {:noreply, assign(socket, form: form_of(params), done: false)}
  end

  def handle_event("create", %{"joined" => params}, socket) do
    # An example only: a host makes the account here.
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)
    form = form_of(params)
    {:noreply, assign(socket, form: form, done: form.errors == [])}
  end

  defp form_of(params), do: to_form(params, as: "joined", errors: errors(params))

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
      <.sign_up_split
        id={"#{@id}-block"}
        class="min-h-144"
        form={@form}
        on_change="check"
        on_submit="create"
        target={@myself}
        password_hint="At least 8 characters."
      >
        <:aside>
          <p class="text-2xl font-semibold tracking-tight">
            Invoices, quotes and receipts in one place.
          </p>
          <p class="text-sm text-muted-foreground">
            See what is paid and what is still owed.
          </p>
        </:aside>
      </.sign_up_split>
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

func openSignUpSplitBasic() Example { return &signUpSplitBasic{} }

type signUpSplitBasic struct {
	name      string
	email     string
	password  string
	form      url.Values
	submitted bool
	done      bool
}

func (s *signUpSplitBasic) passwordErrors(ctx context.Context) []string {
	if !s.submitted && !moja.Used(s.form, "joined[password]") {
		return nil
	}
	if utf8.RuneCountInString(s.password) < 8 {
		return []string{fmt.Sprintf("should be at least %v character(s)", 8)}
	}
	return nil
}

func (s *signUpSplitBasic) handle(e *Event) {
	s.form = e.Form
	s.name = e.get("joined[name]")
	s.email = e.get("joined[email]")
	s.password = e.get("joined[password]")
	if e.Name == "create" {
		s.submitted = true
		s.done = utf8.RuneCountInString(s.password) >= 8
	} else {
		s.done = false
	}
}

templ (s *signUpSplitBasic) view() {
	<div id="example" class="w-full">
		@ui.SignUpSplit(ui.SignUpSplitProps{
			ID:           "example-block",
			Class:        "min-h-144",
			FormName:     "joined",
			Name:         ui.SignInSimpleField{Value: s.name},
			Email:        ui.SignInSimpleField{Value: s.email},
			Password:     ui.SignInSimpleField{Value: s.password, Errors: s.passwordErrors(ctx)},
			OnChange:     moja.Post("check"),
			OnSubmit:     moja.Post("create"),
			PasswordHint: "At least 8 characters.",
			Aside:        signUpSplitAsideMessage(),
		})
		if s.done {
			<p id="example-done" role="status" class="mt-4 text-center text-sm font-medium">
				That is where the host makes the account.
			</p>
		}
	</div>
}

templ signUpSplitAsideMessage() {
	<p class="text-2xl font-semibold tracking-tight">
		Invoices, quotes and receipts in one place.
	</p>
	<p class="text-sm text-muted-foreground">
		See what is paid and what is still owed.
	</p>
}
```

## Usakinishaji

```bash
mix moja_ui.add sign_up_split
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Mifano

### Orodha kando ya fomu

```elixir
defmodule MyAppWeb.SignUpSplitPoints do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.SignUpSplit

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "points") end)
     |> assign_new(:done, fn -> false end)}
  end

  @impl true
  def handle_event("check", %{"points" => params}, socket) do
    {:noreply, assign(socket, form: form_of(params), done: false)}
  end

  def handle_event("create", %{"points" => params}, socket) do
    # An example only: a host makes the account here.
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)
    form = form_of(params)
    {:noreply, assign(socket, form: form, done: form.errors == [])}
  end

  defp form_of(params), do: to_form(params, as: "points", errors: errors(params))

  defp errors(params) do
    errors =
      if String.length(params["password"] || "") < 8,
        do: [password: {"should be at least %{count} character(s)", [count: 8]}],
        else: []

    if params["terms"] != "true",
      do: errors ++ [terms: {"Tick this box to go on.", []}],
      else: errors
  end

  defp points do
    [
      "Send an invoice in a minute",
      "Remind late payers",
      "Works on a phone"
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_up_split
        id={"#{@id}-block"}
        class="min-h-144"
        aside_side="end"
        form={@form}
        on_change="check"
        on_submit="create"
        target={@myself}
        password_hint="At least 8 characters."
        terms="I accept the terms of use"
      >
        <:aside>
          <ul class="space-y-3 text-sm">
            <li :for={point <- points()} class="flex items-center gap-3">
              <.icon name="check" />{point}
            </li>
          </ul>
        </:aside>
      </.sign_up_split>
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

func openSignUpSplitPoints() Example { return &signUpSplitPoints{} }

type signUpSplitPoints struct {
	name      string
	email     string
	password  string
	terms     bool
	form      url.Values
	submitted bool
	done      bool
}

func (s *signUpSplitPoints) fieldErrors(ctx context.Context) (pwErr, termsErr []string) {
	if (s.submitted || moja.Used(s.form, "points[password]")) && utf8.RuneCountInString(s.password) < 8 {
		pwErr = []string{fmt.Sprintf("should be at least %v character(s)", 8)}
	}
	if (s.submitted || moja.Used(s.form, "points[terms]")) && !s.terms {
		termsErr = []string{"Tick this box to go on."}
	}
	return pwErr, termsErr
}

func (s *signUpSplitPoints) handle(e *Event) {
	s.form = e.Form
	s.name = e.get("points[name]")
	s.email = e.get("points[email]")
	s.password = e.get("points[password]")
	s.terms = e.get("points[terms]") == "true"
	if e.Name == "create" {
		s.submitted = true
		s.done = utf8.RuneCountInString(s.password) >= 8 && s.terms
	} else {
		s.done = false
	}
}

templ (s *signUpSplitPoints) view() {
	{{ pwErr, termsErr := s.fieldErrors(ctx) }}
	<div id="example" class="w-full">
		@ui.SignUpSplit(ui.SignUpSplitProps{
			ID:           "example-block",
			Class:        "min-h-144",
			AsideSide:    "end",
			FormName:     "points",
			Name:         ui.SignInSimpleField{Value: s.name},
			Email:        ui.SignInSimpleField{Value: s.email},
			Password:     ui.SignInSimpleField{Value: s.password, Errors: pwErr},
			TermsField:   ui.SignInSimpleField{Errors: termsErr},
			TermsChecked: s.terms,
			OnChange:     moja.Post("check"),
			OnSubmit:     moja.Post("create"),
			PasswordHint: "At least 8 characters.",
			Terms:        "I accept the terms of use",
			Aside:        signUpSplitPointsAside(),
		})
		if s.done {
			<p id="example-done" role="status" class="mt-4 text-center text-sm font-medium">
				That is where the host makes the account.
			</p>
		}
	</div>
}

templ signUpSplitPointsAside() {
	{{
		points := []string{
			"Send an invoice in a minute",
			"Remind late payers",
			"Works on a phone",
		}
	}}
	<ul class="space-y-3 text-sm">
		for _, point := range points {
			<li class="flex items-center gap-3">
				@ui.Icon(ui.IconProps{Name: "check"})
				{ point }
			</li>
		}
	</ul>
}
```

### Picha na fomu

```elixir
defmodule MyAppWeb.SignUpSplitPicture do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignUpSplit

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "pictured") end)
     |> assign_new(:done, fn -> false end)}
  end

  @impl true
  def handle_event("check", %{"pictured" => params}, socket) do
    {:noreply, assign(socket, form: form_of(params), done: false)}
  end

  def handle_event("create", %{"pictured" => params}, socket) do
    # An example only: a host makes the account here.
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)
    form = form_of(params)
    {:noreply, assign(socket, form: form, done: form.errors == [])}
  end

  defp form_of(params), do: to_form(params, as: "pictured", errors: errors(params))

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
      <.sign_up_split
        id={"#{@id}-block"}
        class="min-h-144"
        form={@form}
        on_change="check"
        on_submit="create"
        target={@myself}
      >
        <:aside>
          <svg
            viewBox="0 0 400 600"
            preserveAspectRatio="xMidYMid slice"
            aria-hidden="true"
            class="absolute inset-0 size-full"
          >
            <circle cx="290" cy="150" r="60" class="fill-chart-4" />
            <path d="M0 420 L120 260 L230 420 Z" class="fill-chart-2" />
            <path d="M80 440 L250 230 L420 440 Z" class="fill-chart-3" />
            <path d="M0 400 Q100 370 200 410 T400 390 V600 H0 Z" class="fill-chart-1" />
          </svg>
        </:aside>
      </.sign_up_split>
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

func openSignUpSplitPicture() Example { return &signUpSplitPicture{} }

type signUpSplitPicture struct {
	name      string
	email     string
	password  string
	form      url.Values
	submitted bool
	done      bool
}

func (s *signUpSplitPicture) passwordErrors(ctx context.Context) []string {
	if !s.submitted && !moja.Used(s.form, "pictured[password]") {
		return nil
	}
	if utf8.RuneCountInString(s.password) < 8 {
		return []string{fmt.Sprintf("should be at least %v character(s)", 8)}
	}
	return nil
}

func (s *signUpSplitPicture) handle(e *Event) {
	s.form = e.Form
	s.name = e.get("pictured[name]")
	s.email = e.get("pictured[email]")
	s.password = e.get("pictured[password]")
	if e.Name == "create" {
		s.submitted = true
		s.done = utf8.RuneCountInString(s.password) >= 8
	} else {
		s.done = false
	}
}

templ (s *signUpSplitPicture) view() {
	<div id="example" class="w-full">
		@ui.SignUpSplit(ui.SignUpSplitProps{
			ID:       "example-block",
			Class:    "min-h-144",
			FormName: "pictured",
			Name:     ui.SignInSimpleField{Value: s.name},
			Email:    ui.SignInSimpleField{Value: s.email},
			Password: ui.SignInSimpleField{Value: s.password, Errors: s.passwordErrors(ctx)},
			OnChange: moja.Post("check"),
			OnSubmit: moja.Post("create"),
			Aside:    signUpSplitPictureSVG(),
		})
		if s.done {
			<p id="example-done" role="status" class="mt-4 text-center text-sm font-medium">
				That is where the host makes the account.
			</p>
		}
	</div>
}

templ signUpSplitPictureSVG() {
	<svg
		viewBox="0 0 400 600"
		preserveAspectRatio="xMidYMid slice"
		aria-hidden="true"
		class="absolute inset-0 size-full"
	>
		<circle cx="290" cy="150" r="60" class="fill-chart-4"></circle>
		<path d="M0 420 L120 260 L230 420 Z" class="fill-chart-2"></path>
		<path d="M80 440 L250 230 L420 440 Z" class="fill-chart-3"></path>
		<path d="M0 400 Q100 370 200 410 T400 390 V600 H0 Z" class="fill-chart-1"></path>
	</svg>
}
```

## Kuhusu

Sehemu tayari. Fomu ni `sign_up_simple`, na sifa zake zote na matukio; nusu mbili ni zile za `sign_in_split`, `:aside` ikiwa ya kwanza. Haiundi chochote.

```heex
<.sign_up_split id="sign-up" form={@form} on_change="check" on_submit="create">
  <:aside>
    <p class="text-lg font-medium">Ankara, makadirio na risiti mahali pamoja.</p>
  </:aside>
</.sign_up_split>
```

Chini ya 48rem kuna safu moja, na `:aside` inafichwa. Inajaza urefu wa skrini; `class` inabadilisha hilo.

## Marejeo ya API

### `<.sign_up_split>`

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
| `terms` | `string` | `nil` | maneno kando ya kisanduku ambacho mtu lazima akiweke alama. Bila yake hakuna kisanduku. |
| `terms_href` | `string` | `nil` | mahali masharti yanaposomwa. |
| `aside_side` | `"start" \| "end"` | `"start"` | upande wa `:aside`. `start` ni kushoto kwa maandishi ya kushoto-kwenda-kulia. |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele cha juu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `aside` |  | picha au maneno machache kando ya fomu. Hufichwa pale sehemu ni nyembamba kuliko 48rem. |
| `logo` |  | alama juu ya kichwa. |
| `providers` |  | njia nyingine za kujisajili, chini ya fomu, baada ya "au". |
| `footer` |  | mstari wa mwisho, kama kiungo cha kuingia. |

## Marejeo ya API (Go)

### `ui.SignUpSplit`

`SignUpSplit(p SignUpSplitProps)`

SignUpSplit renders a sign-up form in one half and an optional aside in the other.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | vitambulisho vya sehemu zake vinatokana nayo. |
| `FormName` | `string` |  |
| `Name` | `SignInSimpleField` |  |
| `Email` | `SignInSimpleField` |  |
| `Password` | `SignInSimpleField` |  |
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
| `Terms` | `string` | maneno kando ya kisanduku ambacho mtu lazima akiweke alama. Bila yake hakuna kisanduku. |
| `TermsHref` | `string` | mahali masharti yanaposomwa. |
| `AsideSide` | `string` | "start" (default) or "end". |
| `Aside` | `templ.Component` | picha au maneno machache kando ya fomu. Hufichwa pale sehemu ni nyembamba kuliko 48rem. |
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
