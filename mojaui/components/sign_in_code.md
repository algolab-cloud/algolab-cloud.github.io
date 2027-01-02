# Sign In Code

A page of its own for a one-time code, with where it went and a way to get another.

```elixir
defmodule MyAppWeb.SignInCodeBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInCode
  import MyAppWeb.Components.UI.Icon

  @impl true
  def update(%{wait: seconds}, socket), do: {:ok, wait(socket, seconds)}

  def update(assigns, socket) do
    socket = assign(socket, assigns)

    if socket.assigns[:form],
      do: {:ok, socket},
      else: {:ok, socket |> assign(form: empty(), error: nil, done: false) |> wait(30)}
  end

  @impl true
  def handle_event("change", %{"check" => params}, socket),
    do: {:noreply, assign(socket, form: to_form(params, as: "check"))}

  def handle_event("check", %{"check" => %{"code" => code}}, socket) do
    # An example only: a host checks the code here. This one takes 123456.
    if code == "123456",
      do: {:noreply, assign(socket, error: nil, done: true)},
      else:
        {:noreply,
         assign(socket,
           form: empty(),
           error: "That code is wrong. Try again."
         )}
  end

  def handle_event("send", _params, socket), do: {:noreply, wait(socket, 30)}

  defp empty, do: to_form(%{"code" => ""}, as: "check")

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
      <.sign_in_code
        id={"#{@id}-block"}
        class="min-h-160 rounded-xl"
        form={@form}
        groups={[3, 3]}
        destination="+255 ••• ••• 345"
        error={@error}
        on_change="change"
        on_submit="check"
        on_resend="send"
        resend_in={@seconds}
        target={@myself}
      >
        <:logo>
          <span class="flex size-7 items-center justify-center rounded-md bg-primary text-primary-foreground">
            <.icon name="shopping-cart" />
          </span>
          Your app
        </:logo><:note>
          <span :if={@done} id={"#{@id}-done"} role="status" class="font-medium text-foreground">
            That is where the host signs the person in.
          </span>
          <span :if={!@done}>In this example the code is 123456.</span>
        </:note>
      </.sign_in_code>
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

func openSignInCodeBasic() Example { return &signInCodeBasic{seconds: 30} }

type signInCodeBasic struct {
	code    string
	errMsg  string
	done    bool
	seconds int
}

func (s *signInCodeBasic) tick(int) {
	if s.seconds > 0 {
		s.seconds--
	}
}

func (s *signInCodeBasic) handle(e *Event) {
	switch e.Name {
	case "change":
		if e.has("check[code]") {
			s.code = e.get("check[code]")
		}
	case "check":
		code := e.get("check[code]")
		if code == "123456" {
			s.errMsg = ""
			s.done = true
		} else {
			s.code = ""
			s.errMsg = "That code is wrong. Try again."
		}
	case "send":
		s.seconds = 30
	}
}

templ (s *signInCodeBasic) view() {
	<div id="example" class="w-full">
		@ui.SignInCode(ui.SignInCodeProps{
			ID:          "example-block",
			Class:       "min-h-160 rounded-xl",
			FormName:    "check",
			Code:        ui.SignInSimpleField{Value: s.code},
			Groups:      []int{3, 3},
			Destination: "+255 ••• ••• 345",
			Error:       s.errMsg,
			OnChange:    moja.Post("change"),
			OnSubmit:    moja.Post("check"),
			OnResend:    moja.Post("send"),
			ResendIn:    s.seconds,
			Logo:        signInCodeLogo(),
			Note:        signInCodeBasicNote(s.done),
		})
	</div>
}

templ signInCodeBasicNote(done bool) {
	if done {
		<span id="example-done" role="status" class="font-medium text-foreground">
			That is where the host signs the person in.
		</span>
	} else {
		<span>In this example the code is 123456.</span>
	}
}

templ signInCodeLogo() {
	<span class="flex size-7 items-center justify-center rounded-md bg-primary text-primary-foreground">
		@ui.Icon(ui.IconProps{Name: "shopping-cart"})
	</span>
	Your app
}
```

## Installation

```bash
mix moja_ui.add sign_in_code
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Examples

### A wrong code

```elixir
defmodule MyAppWeb.SignInCodeError do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInCode

  @impl true
  # An example only: a host checks the code, sends another or goes back.
  def handle_event(_event, _params, socket), do: {:noreply, socket}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_code
        id={"#{@id}-block"}
        class="min-h-160 rounded-xl"
        form={to_form(%{"code" => ""}, as: "wrong")}
        length={4}
        destination="a•••@example.com"
        error="That code is wrong. Try again."
        on_submit="check"
        on_resend="send"
        on_back="back"
        target={@myself}
      >
      </.sign_in_code>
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

func openSignInCodeError() Example { return &signInCodeError{} }

type signInCodeError struct{}

func (s *signInCodeError) handle(*Event) {}

templ (s *signInCodeError) view() {
	<div id="example" class="w-full">
		@ui.SignInCode(ui.SignInCodeProps{
			ID:          "example-block",
			Class:       "min-h-160 rounded-xl",
			FormName:    "wrong",
			Length:      4,
			Destination: "a•••@example.com",
			Error:       "That code is wrong. Try again.",
			OnSubmit:    moja.Post("check"),
			OnResend:    moja.Post("send"),
			OnBack:      moja.Post("back"),
		})
	</div>
}
```

## About

A block over `input_otp`. It sends and checks no code: the host takes
`on_submit` with the field `code`, and `on_resend`.

    <.sign_in_code id="code" form={@form} destination="0712 ••• 345" on_change="keep"
      on_submit="check" on_resend="send" resend_in={@seconds} on_back="start_again" />

`destination` says where the code went. Show only a part of it: the person
knows the rest. While `resend_in` is more than 0 the "Send a new code" button
waits and shows the seconds, which the host counts down.

After a wrong code set `error` and empty the form's `code`. The message is
announced, and the field is ready for the next try.

## API Reference

### `<.sign_in_code>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | Part ids are derived from it. |
| `form` (Required) | `Phoenix.HTML.Form` | `—` | Its field is `code`. |
| `length` | `integer` | `6` | The digits of the code. |
| `groups` | `list` | `nil` | How the digits stand together, as on `input_otp`: `[3, 3]`. Defaults to one group. |
| `destination` | `string` | `nil` | Where the code went, partly hidden. |
| `on_submit` (Required) | `any` | `—` | An event name or a `%JS{}` for `phx-submit`. |
| `on_change` | `any` | `nil` | An event name or a `%JS{}` for `phx-change`. |
| `on_resend` | `any` | `nil` | Shows "Send a new code" and sends this event. |
| `resend_in` | `integer` | `0` | The seconds until a new one may be sent. |
| `on_back` | `any` | `nil` | Shows "Back" and sends this event. |
| `target` | `any` | `nil` | `phx-target` for the events. |
| `error` | `string` | `nil` | What went wrong, such as "That code is wrong". |
| `loading` | `boolean` | `false` | The button shows that the host is at work. |
| `disabled` | `boolean` | `false` | Turns the whole form off. |
| `title` | `string` | `nil` | Defaults to "Enter the code". |
| `class` | `any` | `nil` | Merged into the classes of the whole block. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `logo` |  | Your mark and name, over the card. |
| `note` |  | The small print under the card, such as whom to call for help. |

## API Reference (Go)

### `ui.SignInCode`

`SignInCode(p SignInCodeProps)`

SignInCode renders a verification code page over InputOtp inside AuthPage.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | ID is required; part ids derive from it. |
| `FormName` | `string` |  |
| `Code` | `SignInSimpleField` |  |
| `Length` | `int` | Length is the number of digits (default 6). |
| `Groups` | `[]int` | Groups splits the digits into groups, e.g. []int{3, 3}. Defaults to []int{Length}. |
| `Destination` | `string` | Where the code went, partly hidden. |
| `OnSubmit` | `moja.JS` | OnSubmit is required. |
| `OnChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `OnResend` | `moja.JS` | Shows "Send a new code" and sends this event. |
| `ResendIn` | `int` | The seconds until a new one may be sent. |
| `OnBack` | `moja.JS` | Shows "Back" and sends this event. |
| `Error` | `string` | What went wrong, such as "That code is wrong". |
| `Loading` | `bool` | The button shows that the host is at work. |
| `Disabled` | `bool` | Turns the whole form off. |
| `Title` | `string` | Defaults to "Enter the code". |
| `Logo` | `templ.Component` | Your mark and name, over the card. |
| `Note` | `templ.Component` | The small print under the card, such as whom to call for help. |
| `Class` | `string` | Merged into the classes of the whole block. |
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

No keys of its own. `Enter` in the code submits it, and `input_otp` has its
