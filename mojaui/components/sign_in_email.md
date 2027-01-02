# Sign In Email

A sign-in form that asks for an email only, then says where to look for the link.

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

## Installation

```bash
mix moja_ui.add sign_in_email
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Examples

### After the link is sent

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

## About

A block, for signing in without a password. It sends no email and signs nobody
in: the host takes `on_submit`, sends the link and sets `step="sent"`.

    <.sign_in_email id="sign-in" form={@form} step={@step} on_change="keep"
      on_submit="send" on_resend="send" on_back="start_again" />

The form's one field is `email`.

### Steps

`step="email"` asks for the email. `step="sent"` names the address the link
went to. There `on_resend` shows "Send it again"; while `resend_in` is more
than 0 the button waits and shows the seconds, which the host counts down.
`on_back` lets the person give another email.

Say the same whether the address has an account or not. A page that answers
"no such account" tells anybody who has one.

## API Reference

### `<.sign_in_email>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | Part ids are derived from it. |
| `form` (Required) | `Phoenix.HTML.Form` | `—` | Its field is `email`. |
| `step` | `"email" \| "sent"` | `"email"` | `sent` says where the link went. |
| `on_submit` (Required) | `any` | `—` | An event name or a `%JS{}` for `phx-submit`. |
| `on_change` | `any` | `nil` | An event name or a `%JS{}` for `phx-change`. |
| `on_resend` | `any` | `nil` | Shows "Send it again" and sends this event. |
| `resend_in` | `integer` | `0` | The seconds until it may be sent again. |
| `on_back` | `any` | `nil` | Shows "Use another email" and sends this event. |
| `target` | `any` | `nil` | `phx-target` for the events. |
| `error` | `string` | `nil` | What went wrong with the whole attempt. |
| `loading` | `boolean` | `false` | The button shows that the host is at work. |
| `disabled` | `boolean` | `false` | Turns the whole form off. |
| `description` | `string` | `nil` | A line under the title. |
| `title` | `string` | `nil` | Defaults to "Sign in". |
| `submit_label` | `string` | `nil` | Defaults to "Continue with email". |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `logo` |  | A mark above the title. |
| `providers` |  | Other ways in, under the form, after "or". |
| `note` |  | The small print at the end. |

### `<.link_sent>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` |  |
| `email` | `string` | `nil` | Where the link went. |
| `title` | `string` | `nil` | Defaults to "Look in your email". |
| `on_resend` | `any` | `nil` | Shows "Send it again" and sends this event. |
| `resend_in` | `integer` | `0` | The seconds until it may be sent again. |
| `on_back` | `any` | `nil` | Shows "Use another email" and sends this event. |
| `target` | `any` | `nil` | `phx-target` for the events. |
| `loading` | `boolean` | `false` |  |

## API Reference (Go)

### `ui.SignInEmail`

`SignInEmail(p SignInEmailProps)`

SignInEmail renders a passwordless sign-in form that asks for an email or confirms a link was sent.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | ID is required; part ids derive from it. |
| `FormName` | `string` |  |
| `Email` | `SignInSimpleField` |  |
| `Step` | `string` | "email" (default) or "sent". |
| `OnSubmit` | `moja.JS` | OnSubmit is required. |
| `OnChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `OnResend` | `moja.JS` | Shows "Send it again" and sends this event. |
| `ResendIn` | `int` | The seconds until it may be sent again. |
| `OnBack` | `moja.JS` | Shows "Use another email" and sends this event. |
| `Error` | `string` | What went wrong with the whole attempt. |
| `Loading` | `bool` | The button shows that the host is at work. |
| `Disabled` | `bool` | Turns the whole form off. |
| `Description` | `string` | A line under the title. |
| `Title` | `string` | Defaults to "Sign in". |
| `SubmitLabel` | `string` | Defaults to "Continue with email". |
| `Logo` | `templ.Component` | A mark above the title. |
| `Providers` | `templ.Component` | Other ways in, under the form, after "or". |
| `Note` | `templ.Component` | The small print at the end. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.LinkSent`

`LinkSent(p LinkSentProps)`

LinkSent renders the "Look in your email" confirmation with optional resend and back buttons.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | ID is required; part ids derive from it. |
| `Email` | `string` | Where the link went. |
| `Title` | `string` | Defaults to "Look in your email". |
| `OnResend` | `moja.JS` | Shows "Send it again" and sends this event. |
| `ResendIn` | `int` | The seconds until it may be sent again. |
| `OnBack` | `moja.JS` | Shows "Use another email" and sends this event. |
| `Loading` | `bool` |  |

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

No keys of its own. `Enter` in the field submits the form.
