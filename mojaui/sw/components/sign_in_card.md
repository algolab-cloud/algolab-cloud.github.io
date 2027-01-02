# Sign In Card

Fomu ya kuingia na picha pamoja katika kadi moja pana, kwenye ukurasa mtulivu.

```elixir
defmodule MyAppWeb.SignInCardBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInCard

  @impl true
  def mount(socket),
    do: {:ok, assign(socket, tick: 0, form: to_form(%{}, as: "card"), error: nil, done: false)}

  @impl true
  # Keeps what is typed through a patch and a reconnect.
  def handle_event("change", %{"card" => params}, socket),
    do: {:noreply, assign(socket, form: to_form(params, as: "card"))}

  def handle_event("sign_in", %{"card" => params}, socket) do
    # An example only: a host checks the email and the password here.
    wrong? = String.length(params["password"] || "") < 8

    {:noreply,
     assign(socket,
       form: to_form(params, as: "card"),
       error: if(wrong?, do: "Wrong email or password."),
       done: !wrong?
     )}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_card
        id={"#{@id}-block"}
        class="min-h-160 rounded-xl"
        form={@form}
        error={@error}
        on_change="change"
        on_submit="sign_in"
        target={@myself}
        forgot_href="#forgot"
        description="Good to see you again."
      >
        <:aside><.picture /></:aside><:footer>
          <span :if={@done} id={"#{@id}-done"} role="status" class="font-medium text-foreground">
            That is where the host signs the person in.
          </span>
          <span :if={!@done}>
            No account yet?
            <.link
              href="#sign-up"
              class="rounded-md font-medium text-link underline-offset-4 hover:underline"
            >
              Create one
            </.link>
          </span>
        </:footer><:note>
          By going on you accept the
          <.link href="#terms">terms of use</.link>.
        </:note>
      </.sign_in_card>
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

func openSignInCardBasic() Example { return &signInCardBasic{} }

type signInCardBasic struct {
	email    string
	password string
	remember bool
	errMsg   string
	done     bool
}

func (s *signInCardBasic) handle(e *Event) {
	s.email = e.get("card[email]")
	s.password = e.get("card[password]")
	s.remember = e.get("card[remember]") == "true"
	if e.Name == "sign_in" {
		if len([]rune(s.password)) < 8 {
			s.done = false
			s.errMsg = "Wrong email or password."
		} else {
			s.done = true
			s.errMsg = ""
		}
	}
}

templ (s *signInCardBasic) view() {
	<div id="example" class="w-full">
		@ui.SignInCard(ui.SignInCardProps{
			ID:          "example-block",
			Class:       "min-h-160 rounded-xl",
			FormName:    "card",
			Email:       ui.SignInSimpleField{Value: s.email},
			Password:    ui.SignInSimpleField{Value: s.password},
			Remember:    s.remember,
			Error:       s.errMsg,
			OnChange:    moja.Post("change"),
			OnSubmit:    moja.Post("sign_in"),
			ForgotHref:  "#forgot",
			Description: "Good to see you again.",
			Aside:       signInCardPicture(),
			Footer:      signInCardFooter(s.done),
			Note:        signInCardNote(),
		})
	</div>
}

templ signInCardPicture() {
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

templ signInCardFooter(done bool) {
	if done {
		<span id="example-done" role="status" class="font-medium text-foreground">
			That is where the host signs the person in.
		</span>
	} else {
		<span>
			No account yet?
			<a href="#sign-up" class="rounded-md font-medium text-link underline-offset-4 hover:underline">
				Create one
			</a>
		</span>
	}
}

templ signInCardNote() {
	By going on you accept the
	<a href="#terms">terms of use</a>.
}
```

## Usakinishaji

```bash
mix moja_ui.add sign_in_card
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Mifano

### Maneno badala ya picha

```elixir
defmodule MyAppWeb.SignInCardWords do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInCard

  @impl true
  def mount(socket),
    do: {:ok, assign(socket, tick: 0, form: to_form(%{}, as: "words"), error: nil, done: false)}

  @impl true
  # Keeps what is typed through a patch and a reconnect.
  def handle_event("change", %{"words" => params}, socket),
    do: {:noreply, assign(socket, form: to_form(params, as: "words"))}

  def handle_event("sign_in", %{"words" => params}, socket) do
    # An example only: a host checks the email and the password here.
    wrong? = String.length(params["password"] || "") < 8

    {:noreply,
     assign(socket,
       form: to_form(params, as: "words"),
       error: if(wrong?, do: "Wrong email or password."),
       done: !wrong?
     )}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_card
        id={"#{@id}-block"}
        class="min-h-160 rounded-xl"
        form={@form}
        error={@error}
        on_change="change"
        on_submit="sign_in"
        target={@myself}
        forgot_href="#forgot"
        aside_side="start"
        remember={false}
      >
        <:aside>
          <p class="text-xl font-semibold tracking-tight text-balance">
            Invoices, quotes and receipts in one place.
          </p>
          <p class="text-sm text-muted-foreground">
            See what is paid and what is still owed.
          </p>
        </:aside><:footer>
          <span :if={@done} id={"#{@id}-done"} role="status" class="font-medium text-foreground">
            That is where the host signs the person in.
          </span>
          <span :if={!@done}>
            No account yet?
            <.link
              href="#sign-up"
              class="rounded-md font-medium text-link underline-offset-4 hover:underline"
            >
              Create one
            </.link>
          </span>
        </:footer>
      </.sign_in_card>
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

func openSignInCardWords() Example { return &signInCardWords{} }

type signInCardWords struct {
	email    string
	password string
	errMsg   string
	done     bool
}

func (s *signInCardWords) handle(e *Event) {
	s.email = e.get("words[email]")
	s.password = e.get("words[password]")
	if e.Name == "sign_in" {
		if len([]rune(s.password)) < 8 {
			s.done = false
			s.errMsg = "Wrong email or password."
		} else {
			s.done = true
			s.errMsg = ""
		}
	}
}

templ (s *signInCardWords) view() {
	<div id="example" class="w-full">
		@ui.SignInCard(ui.SignInCardProps{
			ID:           "example-block",
			Class:        "min-h-160 rounded-xl",
			FormName:     "words",
			Email:        ui.SignInSimpleField{Value: s.email},
			Password:     ui.SignInSimpleField{Value: s.password},
			Error:        s.errMsg,
			OnChange:     moja.Post("change"),
			OnSubmit:     moja.Post("sign_in"),
			ForgotHref:   "#forgot",
			AsideSide:    "start",
			HideRemember: true,
			Aside:        signInCardWordsAside(),
			Footer:       signInCardFooter(s.done),
		})
	</div>
}

templ signInCardFooter(done bool) {
	if done {
		<span id="example-done" role="status" class="font-medium text-foreground">
			That is where the host signs the person in.
		</span>
	} else {
		<span>
			No account yet?
			<a href="#sign-up" class="rounded-md font-medium text-link underline-offset-4 hover:underline">
				Create one
			</a>
		</span>
	}
}

templ signInCardWordsAside() {
	<p class="text-xl font-semibold tracking-tight text-balance">
		Invoices, quotes and receipts in one place.
	</p>
	<p class="text-sm text-muted-foreground">
		See what is paid and what is still owed.
	</p>
}
```

### Wakati mfumo unakagua

```elixir
defmodule MyAppWeb.SignInCardLoading do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInCard

  @impl true
  # It is on its way already.
  def handle_event("sign_in", _params, socket), do: {:noreply, socket}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_card
        id={"#{@id}-block"}
        class="min-h-160 rounded-xl"
        form={to_form(%{"email" => "asha@example.com"}, as: "checking")}
        on_submit="sign_in"
        target={@myself}
        loading
        disabled
      >
        <:aside><.picture /></:aside>
      </.sign_in_card>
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

func openSignInCardLoading() Example { return &signInCardLoading{} }

type signInCardLoading struct{}

func (s *signInCardLoading) handle(*Event) {}

templ (s *signInCardLoading) view() {
	<div id="example" class="w-full">
		@ui.SignInCard(ui.SignInCardProps{
			ID:       "example-block",
			Class:    "min-h-160 rounded-xl",
			FormName: "checking",
			Email:    ui.SignInSimpleField{Value: "asha@example.com"},
			OnSubmit: moja.Post("sign_in"),
			Loading:  true,
			Disabled: true,
			Aside:    signInCardPicture(),
		})
	</div>
}

templ signInCardPicture() {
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

Sehemu tayari. Fomu ni `sign_in_simple` na ukurasa ni `auth_page` ya `sign_in_muted`; sehemu hii inagawa kadi kati ya fomu na `:aside`. Haimwingizi mtu yeyote.

Inafuata upana iliyopewa: chini ya 48rem kadi ina fomu peke yake na `:aside` inafichwa, kwa hiyo usiseme huko jambo ambalo mtu lazima alisome.

## Marejeo ya API

### `<.sign_in_card>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya sehemu zake vinatokana nayo. |
| `form` (Inahitajika) | `Phoenix.HTML.Form` | `—` | sehemu zake ni `email`, `password`, `remember` na `code`. |
| `step` | `"credentials" \| "code"` | `"credentials"` | `code` ni hatua ya pili. |
| `on_submit` | `any` | `nil` | jina la tukio au `%JS{}` la `phx-submit`. Lazima, isipokuwa umetoa `action`. |
| `on_change` | `any` | `nil` | jina la tukio au `%JS{}` la `phx-change`. |
| `target` | `any` | `nil` | `phx-target` ya matukio. |
| `action` | `string` | `nil` | ambako kivinjari kinatuma fomu, kwa controller inayoweka kikao. |
| `trigger_action` | `boolean` | `false` | inatuma fomu kwa `action` sasa (`phx-trigger-action`). |
| `error` | `string` | `nil` | kilichoharibika kwa jaribio zima. |
| `loading` | `boolean` | `false` | kitufe kinaonyesha kwamba mfumo unafanya kazi. |
| `disabled` | `boolean` | `false` | inazima fomu nzima. |
| `title` | `string` | `nil` | chaguo-msingi ni "Ingia". |
| `description` | `string` | `nil` | mstari chini ya kichwa. |
| `submit_label` | `string` | `nil` | chaguo-msingi ni "Ingia". |
| `remember` | `boolean` | `true` | inaonyesha "Nikumbuke". |
| `forgot_href` | `string` | `nil` | inaonyesha "Umesahau nenosiri?", ikiunganisha huko. |
| `code_length` | `integer` | `6` | tarakimu za msimbo wa hatua ya pili. |
| `on_back` | `any` | `nil` | inaonyesha "Rudi nyuma" kwenye hatua ya pili na kutuma tukio hili. |
| `aside_side` | `"start" \| "end"` | `"end"` | upande wa `:aside`. `start` ni kushoto kwa maandishi ya kushoto-kwenda-kulia. |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele cha juu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `aside` |  | picha au maneno machache kando ya fomu. Hufichwa pale sehemu ni nyembamba kuliko 48rem. |
| `logo` |  | alama juu ya kichwa. |
| `providers` |  | njia nyingine za kuingia, chini ya fomu, baada ya "au". |
| `footer` |  | mstari wa mwisho, kama kiungo cha kujisajili. |
| `note` |  | maandishi madogo chini ya kadi. |

### `<.card_halves>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `aside` | `list` | `[]` | `:aside` ya sehemu. |
| `aside_side` | `"start" \| "end"` | `"end"` | upande wa `:aside`. `start` ni kushoto kwa maandishi ya kushoto-kwenda-kulia. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | fomu. |

## Marejeo ya API (Go)

### `ui.SignInCard`

`SignInCard(p SignInCardProps)`

SignInCard renders a sign-in form and an optional aside together inside a wide card on AuthPage.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | vitambulisho vya sehemu zake vinatokana nayo. |
| `FormName` | `string` |  |
| `Email` | `SignInSimpleField` |  |
| `Password` | `SignInSimpleField` |  |
| `Remember` | `bool` | inaonyesha "Nikumbuke". |
| `RememberField` | `SignInSimpleField` |  |
| `Code` | `SignInSimpleField` |  |
| `Step` | `string` | `code` ni hatua ya pili. |
| `OnSubmit` | `moja.JS` | OnSubmit or Action is required. |
| `OnChange` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
| `Action` | `string` | ambako kivinjari kinatuma fomu, kwa controller inayoweka kikao. |
| `TriggerAction` | `bool` |  |
| `Error` | `string` | kilichoharibika kwa jaribio zima. |
| `Loading` | `bool` | kitufe kinaonyesha kwamba mfumo unafanya kazi. |
| `Disabled` | `bool` | inazima fomu nzima. |
| `Title` | `string` | chaguo-msingi ni "Ingia". |
| `Description` | `string` | mstari chini ya kichwa. |
| `SubmitLabel` | `string` | chaguo-msingi ni "Ingia". |
| `HideRemember` | `bool` |  |
| `ForgotHref` | `string` | inaonyesha "Umesahau nenosiri?", ikiunganisha huko. |
| `CodeLength` | `int` | tarakimu za msimbo wa hatua ya pili. |
| `OnBack` | `moja.JS` | inaonyesha "Rudi nyuma" kwenye hatua ya pili na kutuma tukio hili. |
| `AsideSide` | `string` | "end" (default) or "start". |
| `Aside` | `templ.Component` | picha au maneno machache kando ya fomu. Hufichwa pale sehemu ni nyembamba kuliko 48rem. |
| `Logo` | `templ.Component` | alama juu ya kichwa. |
| `Providers` | `templ.Component` | njia nyingine za kuingia, chini ya fomu, baada ya "au". |
| `Footer` | `templ.Component` | mstari wa mwisho, kama kiungo cha kujisajili. |
| `Note` | `templ.Component` | maandishi madogo chini ya kadi. |
| `Class` | `string` | madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.CardHalves`

`CardHalves(p CardHalvesProps)`

CardHalves renders a form half and an optional aside half inside a rounded card.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Aside` | `templ.Component` |  |
| `AsideSide` | `string` | "end" (default) or "start". |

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

Haina vitufe vyake. `Enter` ndani ya sehemu hutuma fomu, na `input_otp` ina vitufe vyake.
