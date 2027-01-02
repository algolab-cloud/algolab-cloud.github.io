# Sign Up Email

Fomu inayoanza akaunti kwa barua pepe tu, kisha inasema kiungo kiko wapi.

```elixir
defmodule MyAppWeb.SignUpEmailBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignUpEmail
  import MyAppWeb.Components.UI.Icon

  @impl true
  def update(%{wait: seconds}, socket), do: {:ok, wait(socket, seconds)}

  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "signup") end)
     |> assign_new(:step, fn -> "email" end)
     |> assign_new(:seconds, fn -> 0 end)}
  end

  @impl true
  def handle_event("change", %{"signup" => params}, socket),
    do: {:noreply, assign(socket, form: to_form(params, as: "signup"))}

  def handle_event("send", %{"signup" => params}, socket) do
    # An example only: a host sends the link here.
    {:noreply, socket |> assign(form: to_form(params, as: "signup"), step: "sent") |> wait(30)}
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
      <.sign_up_email
        id={"#{@id}-block"}
        form={@form}
        step={@step}
        on_change="change"
        on_submit="send"
        on_resend="send_again"
        resend_in={@seconds}
        on_back="back"
        target={@myself}
        description="Start with your email. The rest comes later."
      >
        <:logo>
          <span class="flex size-9 items-center justify-center rounded-md bg-primary text-primary-foreground">
            <.icon name="shopping-cart" />
          </span>
        </:logo><:note>
          By going on you accept the
          <.link href="#terms">terms of use</.link>.
        </:note>
      </.sign_up_email>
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

func openSignUpEmailBasic() Example { return &signUpEmailBasic{step: "email"} }

type signUpEmailBasic struct {
	email   string
	step    string
	seconds int
}

func (s *signUpEmailBasic) startWait(e *Event, seconds int) {
	if seconds > 0 && seconds != s.seconds {
		e.after(time.Second, "wait", map[string]any{"seconds": seconds - 1})
	}
	s.seconds = seconds
}

func (s *signUpEmailBasic) handle(e *Event) {
	switch e.Name {
	case "change":
		if e.has("signup[email]") {
			s.email = e.get("signup[email]")
		}
	case "send":
		if e.has("signup[email]") {
			s.email = e.get("signup[email]")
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

templ (s *signUpEmailBasic) view() {
	<div id="example" class="w-full">
		@ui.SignUpEmail(ui.SignUpEmailProps{
			ID:          "example-block",
			FormName:    "signup",
			Email:       ui.SignInSimpleField{Value: s.email},
			Step:        s.step,
			OnChange:    moja.Post("change"),
			OnSubmit:    moja.Post("send"),
			OnResend:    moja.Post("send_again"),
			ResendIn:    s.seconds,
			OnBack:      moja.Post("back"),
			Description: "Start with your email. The rest comes later.",
			Logo:        signUpEmailLogo(),
			Note:        signUpEmailNote(),
		})
	</div>
}

templ signUpEmailLogo() {
	<span class="flex size-9 items-center justify-center rounded-md bg-primary text-primary-foreground">
		@ui.Icon(ui.IconProps{Name: "shopping-cart"})
	</span>
}

templ signUpEmailNote() {
	By going on you accept the
	<a href="#terms">terms of use</a>.
}
```

## Usakinishaji

```bash
mix moja_ui.add sign_up_email
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Mifano

### Kuna kitu kimeharibika

```elixir
defmodule MyAppWeb.SignUpEmailTaken do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignUpEmail
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket), do: {:ok, assign(socket, email: "asha@", error: true)}

  @impl true
  def handle_event("send", %{"wrong" => %{"email" => email}}, socket),
    do: {:noreply, assign(socket, email: email, error: not (email =~ ~r/^[^@\s]+@[^@\s]+\.\S+$/))}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_up_email
        id={"#{@id}-block"}
        form={to_form(%{"email" => @email}, as: "wrong")}
        on_submit="send"
        target={@myself}
        error={if(@error, do: "That is not a whole email address.")}
      >
        <:logo>
          <span class="flex size-9 items-center justify-center rounded-md bg-primary text-primary-foreground">
            <.icon name="shopping-cart" />
          </span>
        </:logo>
      </.sign_up_email>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"regexp"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSignUpEmailTaken() Example { return &signUpEmailTaken{email: "asha@", hasErr: true} }

type signUpEmailTaken struct {
	email  string
	hasErr bool
}

func (s *signUpEmailTaken) handle(e *Event) {
	if e.Name == "send" && e.has("wrong[email]") {
		s.email = e.get("wrong[email]")
		s.hasErr = !signUpEmailRE.MatchString(s.email)
	}
}

templ (s *signUpEmailTaken) view() {
	{{
		errMsg := ""
		if s.hasErr {
			errMsg = "That is not a whole email address."
		}
	}}
	<div id="example" class="w-full">
		@ui.SignUpEmail(ui.SignUpEmailProps{
			ID:       "example-block",
			FormName: "wrong",
			Email:    ui.SignInSimpleField{Value: s.email},
			OnSubmit: moja.Post("send"),
			Error:    errMsg,
			Logo:     signUpEmailLogo(),
		})
	</div>
}

var signUpEmailRE = regexp.MustCompile(`^[^@\s]+@[^@\s]+\.\S+$`)

templ signUpEmailLogo() {
	<span class="flex size-9 items-center justify-center rounded-md bg-primary text-primary-foreground">
		@ui.Icon(ui.IconProps{Name: "shopping-cart"})
	</span>
}
```

## Kuhusu

Sehemu tayari: ni `sign_in_email` yenye maneno ya akaunti mpya. Haiundi chochote: mfumo wako unatuma kiungo na kuweka `step="sent"`.

Sehemu ya fomu ni `email`. Jina na mengine yanaulizwa baada ya kiungo kufunguliwa, barua pepe inapojulikana kuwa sahihi.

## Marejeo ya API

### `<.sign_up_email>`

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
| `title` | `string` | `nil` | chaguo-msingi ni "Fungua akaunti". |
| `submit_label` | `string` | `nil` | chaguo-msingi ni "Endelea kwa barua pepe". |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele cha juu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `logo` |  | alama juu ya kichwa. |
| `providers` |  | njia nyingine, chini ya fomu, baada ya "au". |
| `note` |  | maandishi madogo mwishoni. |

## Marejeo ya API (Go)

### `ui.SignUpEmail`

`SignUpEmail(p SignUpEmailProps)`

SignUpEmail renders a passwordless sign-up form over SignInEmail with sign-up wording.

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
| `Title` | `string` | chaguo-msingi ni "Fungua akaunti". |
| `SubmitLabel` | `string` | chaguo-msingi ni "Endelea kwa barua pepe". |
| `Logo` | `templ.Component` | alama juu ya kichwa. |
| `Providers` | `templ.Component` | njia nyingine, chini ya fomu, baada ya "au". |
| `Note` | `templ.Component` | maandishi madogo mwishoni. |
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
