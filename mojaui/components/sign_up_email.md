# Sign Up Email

A form that starts an account with an email only, then says where to look for the link.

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

## Installation

```bash
mix moja_ui.add sign_up_email
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Examples

### Something went wrong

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

## About

A block: `sign_in_email` with the words of a new account.
It makes nothing: the host sends the link and sets `step="sent"`.

    <.sign_up_email id="sign-up" form={@form} step={@step} on_change="keep"
      on_submit="send" on_resend="send" on_back="start_again" />

The form's field is `email`. The name and the rest are asked once the link
is opened, when the email is known to be right.

## API Reference

### `<.sign_up_email>`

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
| `title` | `string` | `nil` | Defaults to "Create an account". |
| `submit_label` | `string` | `nil` | Defaults to "Continue with email". |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `logo` |  | A mark above the title. |
| `providers` |  | Other ways in, under the form, after "or". |
| `note` |  | The small print at the end. |

## API Reference (Go)

### `ui.SignUpEmail`

`SignUpEmail(p SignUpEmailProps)`

SignUpEmail renders a passwordless sign-up form over SignInEmail with sign-up wording.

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
| `Title` | `string` | Defaults to "Create an account". |
| `SubmitLabel` | `string` | Defaults to "Continue with email". |
| `Logo` | `templ.Component` | A mark above the title. |
| `Providers` | `templ.Component` | Other ways in, under the form, after "or". |
| `Note` | `templ.Component` | The small print at the end. |
| `Class` | `string` | More classes. They win over its own. |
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

No keys of its own. `Enter` in the field submits the form.
