# Sign In Email

Fomu ya kuingia inayouliza barua pepe tu, kisha inasema kiungo kiko wapi.

```elixir
defmodule MyAppWeb.SignInEmailBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInEmail
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  @impl true
  def update(%{wait: seconds}, socket), do: {:ok, wait(socket, seconds)}

  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "signin") end)
     |> assign_new(:step, fn -> "email" end)
     |> assign_new(:seconds, fn -> 0 end)}
  end

  @impl true
  def handle_event("change", %{"signin" => params}, socket),
    do: {:noreply, assign(socket, form: to_form(params, as: "signin"))}

  def handle_event("send", %{"signin" => params}, socket) do
    # An example only: a host sends the link here.
    {:noreply, socket |> assign(form: to_form(params, as: "signin"), step: "sent") |> wait(30)}
  end

  def handle_event("send_again", _params, socket), do: {:noreply, wait(socket, 30)}
  def handle_event("back", _params, socket), do: {:noreply, assign(socket, step: "email")}

  # Counts down until another one may be sent.
  defp wait(socket, seconds) do
    if seconds > 0 and seconds != socket.assigns[:seconds] do
      send_update_after(__MODULE__, [id: socket.assigns.id, wait: seconds - 1], 1000)
    end

    assign(socket, seconds: seconds)
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_email
        id={"#{@id}-block"}
        form={@form}
        step={@step}
        on_change="change"
        on_submit="send"
        on_resend="send_again"
        resend_in={@seconds}
        on_back="back"
        target={@myself}
        description="We send you a link. There is no password to remember."
      >
        <:logo>
          <span class="flex size-9 items-center justify-center rounded-md bg-primary text-primary-foreground">
            <.icon name="shopping-cart" />
          </span>
        </:logo><:providers>
          <.button variant="outline" class="max-sm:h-10">
            <.icon name="phone" />Continue with your phone
          </.button>
        </:providers><:note>
          By going on you accept the
          <.link href="#terms">terms of use</.link>.
        </:note>
      </.sign_in_email>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"time"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSignInEmailBasic() Example { return &signInEmailBasic{step: "email"} }

type signInEmailBasic struct {
	email   string
	step    string
	seconds int
}

func (s *signInEmailBasic) startWait(e *Event, seconds int) {
	if seconds > 0 && seconds != s.seconds {
		e.after(time.Second, "wait", map[string]any{"seconds": seconds - 1})
	}
	s.seconds = seconds
}

func (s *signInEmailBasic) handle(e *Event) {
	switch e.Name {
	case "change":
		if e.has("signin[email]") {
			s.email = e.get("signin[email]")
		}
	case "send":
		if e.has("signin[email]") {
			s.email = e.get("signin[email]")
		}
		s.step = "sent"
		s.startWait(e, 30)
	case "send_again":
		s.startWait(e, 30)
	case "wait":
		s.startWait(e, e.int("seconds"))
	case "back":
		s.step = "email"
	}
}

templ (s *signInEmailBasic) view() {
	<div id="example" class="w-full">
		@ui.SignInEmail(ui.SignInEmailProps{
			ID:          "example-block",
			FormName:    "signin",
			Email:       ui.SignInSimpleField{Value: s.email},
			Step:        s.step,
			OnChange:    moja.Post("change"),
			OnSubmit:    moja.Post("send"),
			OnResend:    moja.Post("send_again"),
			ResendIn:    s.seconds,
			OnBack:      moja.Post("back"),
			Description: "We send you a link. There is no password to remember.",
			Logo:        signInEmailLogo(),
			Providers:   signInEmailProviders(),
			Note:        signInEmailNote(),
		})
	</div>
}

templ signInEmailLogo() {
	<span class="flex size-9 items-center justify-center rounded-md bg-primary text-primary-foreground">
		@ui.Icon(ui.IconProps{Name: "shopping-cart"})
	</span>
}

templ signInEmailProviders() {
	@ui.Button(ui.ButtonProps{Variant: "outline", Class: "max-sm:h-10"}) {
		@ui.Icon(ui.IconProps{Name: "phone"})
		Continue with your phone
	}
}

templ signInEmailNote() {
	By going on you accept the
	<a href="#terms">terms of use</a>.
}
```

## Usakinishaji

```bash
mix moja_ui.add sign_in_email
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Mifano

### Baada ya kiungo kutumwa

```elixir
defmodule MyAppWeb.SignInEmailSent do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInEmail

  @impl true
  # An example only: a host sends the link again, or shows the form.
  def handle_event(_event, _params, socket), do: {:noreply, socket}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_email
        id={"#{@id}-block"}
        form={to_form(%{"email" => "asha@example.com"}, as: "sent")}
        step="sent"
        on_submit="send"
        on_resend="send_again"
        on_back="back"
        target={@myself}
      >
      </.sign_in_email>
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

func openSignInEmailSent() Example { return &signInEmailSent{} }

type signInEmailSent struct{}

func (s *signInEmailSent) handle(*Event) {}

templ (s *signInEmailSent) view() {
	<div id="example" class="w-full">
		@ui.SignInEmail(ui.SignInEmailProps{
			ID:       "example-block",
			FormName: "sent",
			Email:    ui.SignInSimpleField{Value: "asha@example.com"},
			Step:     "sent",
			OnSubmit: moja.Post("send"),
			OnResend: moja.Post("send_again"),
			OnBack:   moja.Post("back"),
		})
	</div>
}
```

## Kuhusu

Sehemu tayari ya kuingia bila nenosiri. Haitumi barua pepe wala haimwingizi mtu yeyote: mfumo wako unapokea `on_submit`, unatuma kiungo na kuweka `step="sent"`. Fomu ina sehemu moja, `email`.

### Hatua

`step="email"` inauliza barua pepe. `step="sent"` inataja anwani ambayo kiungo kimetumwa. Hapo `on_resend` inaonyesha "Tuma tena"; wakati `resend_in` ni zaidi ya 0 kitufe kinasubiri na kuonyesha sekunde, ambazo mfumo wako unazihesabu. `on_back` inamruhusu mtu kutoa barua pepe nyingine.

Sema vilevile iwe anwani ina akaunti au haina. Ukurasa unaojibu "hakuna akaunti hiyo" unamwambia yeyote nani anayo.

## Marejeo ya API

### `<.sign_in_email>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya sehemu zake vinatokana nayo. |
| `form` (Inahitajika) | `Phoenix.HTML.Form` | `—` | sehemu yake ni `email`. |
| `step` | `"email" \| "sent"` | `"email"` | `sent` inasema kiungo kimetumwa wapi. |
| `on_submit` (Inahitajika) | `any` | `—` | jina la tukio au `%JS{}` la `phx-submit`. |
| `on_change` | `any` | `nil` | jina la tukio au `%JS{}` la `phx-change`. |
| `on_resend` | `any` | `nil` | inaonyesha "Tuma tena" na kutuma tukio hili. |
| `resend_in` | `integer` | `0` | sekunde zilizobaki kabla ya kutuma tena. |
| `on_back` | `any` | `nil` | inaonyesha "Tumia barua pepe nyingine" na kutuma tukio hili. |
| `target` | `any` | `nil` | `phx-target` ya matukio. |
| `error` | `string` | `nil` | kilichoharibika kwa jaribio zima. |
| `loading` | `boolean` | `false` | kitufe kinaonyesha kwamba mfumo unafanya kazi. |
| `disabled` | `boolean` | `false` | inazima fomu nzima. |
| `description` | `string` | `nil` | mstari chini ya kichwa. |
| `title` | `string` | `nil` | chaguo-msingi ni "Ingia". |
| `submit_label` | `string` | `nil` | chaguo-msingi ni "Endelea kwa barua pepe". |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele cha juu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `logo` |  | alama juu ya kichwa. |
| `providers` |  | njia nyingine za kuingia, chini ya fomu, baada ya "au". |
| `note` |  | maandishi madogo mwishoni. |

### `<.link_sent>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | id ya sehemu. |
| `email` | `string` | `nil` | kiungo kimetumwa wapi. |
| `title` | `string` | `nil` | chaguo-msingi ni "Angalia barua pepe yako". |
| `on_resend` | `any` | `nil` | inaonyesha "Tuma tena" na kutuma tukio hili. |
| `resend_in` | `integer` | `0` | sekunde zilizobaki kabla ya kutuma tena. |
| `on_back` | `any` | `nil` | inaonyesha "Tumia barua pepe nyingine" na kutuma tukio hili. |
| `target` | `any` | `nil` | `phx-target` ya matukio. |
| `loading` | `boolean` | `false` | kitufe kinaonyesha kwamba mfumo unafanya kazi. |

## Marejeo ya API (Go)

### `ui.SignInEmail`

`SignInEmail(p SignInEmailProps)`

SignInEmail renders a passwordless sign-in form that asks for an email or confirms a link was sent.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | vitambulisho vya sehemu zake vinatokana nayo. |
| `FormName` | `string` |  |
| `Email` | `SignInSimpleField` |  |
| `Step` | `string` | `sent` inasema kiungo kimetumwa wapi. |
| `OnSubmit` | `moja.JS` | OnSubmit is required. |
| `OnChange` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
| `OnResend` | `moja.JS` | inaonyesha "Tuma tena" na kutuma tukio hili. |
| `ResendIn` | `int` | sekunde zilizobaki kabla ya kutuma tena. |
| `OnBack` | `moja.JS` | inaonyesha "Tumia barua pepe nyingine" na kutuma tukio hili. |
| `Error` | `string` | kilichoharibika kwa jaribio zima. |
| `Loading` | `bool` | kitufe kinaonyesha kwamba mfumo unafanya kazi. |
| `Disabled` | `bool` | inazima fomu nzima. |
| `Description` | `string` | mstari chini ya kichwa. |
| `Title` | `string` | chaguo-msingi ni "Ingia". |
| `SubmitLabel` | `string` | chaguo-msingi ni "Endelea kwa barua pepe". |
| `Logo` | `templ.Component` | alama juu ya kichwa. |
| `Providers` | `templ.Component` | njia nyingine za kuingia, chini ya fomu, baada ya "au". |
| `Note` | `templ.Component` | maandishi madogo mwishoni. |
| `Class` | `string` | madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.LinkSent`

`LinkSent(p LinkSentProps)`

LinkSent renders the "Look in your email" confirmation with optional resend and back buttons.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | id ya sehemu. |
| `Email` | `string` | kiungo kimetumwa wapi. |
| `Title` | `string` | chaguo-msingi ni "Angalia barua pepe yako". |
| `OnResend` | `moja.JS` | inaonyesha "Tuma tena" na kutuma tukio hili. |
| `ResendIn` | `int` | sekunde zilizobaki kabla ya kutuma tena. |
| `OnBack` | `moja.JS` | inaonyesha "Tumia barua pepe nyingine" na kutuma tukio hili. |
| `Loading` | `bool` | kitufe kinaonyesha kwamba mfumo unafanya kazi. |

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
