# Sign In Simple

A sign-in form in one narrow column, with a second step for a one-time code, errors and other ways in.

```elixir
defmodule MyAppWeb.SignInSimpleBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInSimple

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "basic") end)
     |> assign_new(:error, fn -> nil end)
     |> assign_new(:done, fn -> false end)}
  end

  @impl true
  def handle_event("change", %{"basic" => params}, socket) do
    # Keeps what is typed through a patch and a reconnect.
    {:noreply, assign(socket, form: to_form(params, as: "basic"))}
  end

  def handle_event("sign_in", %{"basic" => params}, socket) do
    # An example only: a host checks the email and the password here.
    form = to_form(params, as: "basic")

    if String.length(params["password"] || "") < 8 do
      {:noreply,
       assign(socket,
         form: form,
         done: false,
         error: "Wrong email or password."
       )}
    else
      {:noreply, assign(socket, form: form, done: true, error: nil)}
    end
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_simple
        id={"#{@id}-block"}
        form={@form}
        error={@error}
        on_change="change"
        on_submit="sign_in"
        target={@myself}
        forgot_href="#forgot"
        description="A password shorter than 8 characters is refused."
      />
      <p :if={@done} id={"#{@id}-done"} role="status" class="mt-4 text-center text-sm font-medium">
        That is where the host signs the person in.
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
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSignInSimpleBasic() Example { return &signInSimpleBasic{} }

type signInSimpleBasic struct {
	email    string
	password string
	remember bool
	errMsg   string
	done     bool
}

func (s *signInSimpleBasic) handle(e *Event) {
	s.email = e.get("basic[email]")
	s.password = e.get("basic[password]")
	s.remember = e.get("basic[remember]") == "true"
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

templ (s *signInSimpleBasic) view() {
	<div id="example" class="w-full">
		@ui.SignInSimple(ui.SignInSimpleProps{
			ID:          "example-block",
			FormName:    "basic",
			Email:       ui.SignInSimpleField{Value: s.email},
			Password:    ui.SignInSimpleField{Value: s.password},
			Remember:    s.remember,
			Error:       s.errMsg,
			OnChange:    moja.Post("change"),
			OnSubmit:    moja.Post("sign_in"),
			ForgotHref:  "#forgot",
			Description: "A password shorter than 8 characters is refused.",
		})
		if s.done {
			<p id="example-done" role="status" class="mt-4 text-center text-sm font-medium">
				That is where the host signs the person in.
			</p>
		}
	</div>
}
```

## Installation

```bash
mix moja_ui.add sign_in_simple
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Examples

### A second step

```elixir
defmodule MyAppWeb.SignInSimpleCodeStep do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInSimple

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "two") end)
     |> assign_new(:step, fn -> "credentials" end)
     |> assign_new(:error, fn -> nil end)
     |> assign_new(:done, fn -> false end)}
  end

  @impl true
  def handle_event("change", %{"two" => params}, socket) do
    {:noreply, assign(socket, form: to_form(params, as: "two"))}
  end

  def handle_event("sign_in", %{"two" => %{"code" => code} = params}, socket) do
    if code == "123456" do
      {:noreply, assign(socket, form: to_form(params, as: "two"), done: true, error: nil)}
    else
      error = "That code is not right."
      {:noreply, assign(socket, form: to_form(params, as: "two"), done: false, error: error)}
    end
  end

  def handle_event("sign_in", %{"two" => _params}, socket) do
    # The host would check the password here, and send the code.
    {:noreply, assign(socket, step: "code", form: to_form(%{}, as: "two"), error: nil)}
  end

  def handle_event("back", _params, socket) do
    {:noreply,
     assign(socket, step: "credentials", form: to_form(%{}, as: "two"), error: nil, done: false)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_simple
        id={"#{@id}-block"}
        form={@form}
        step={@step}
        error={@error}
        on_change="change"
        on_submit="sign_in"
        on_back="back"
        target={@myself}
        description={
          @step == "credentials" && "The code of this example is 123456."
        }
      />
      <p :if={@done} id={"#{@id}-done"} role="status" class="mt-4 text-center text-sm font-medium">
        That is where the host signs the person in.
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
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSignInSimpleCodeStep() Example { return &signInSimpleCodeStep{step: "credentials"} }

type signInSimpleCodeStep struct {
	step     string
	email    string
	password string
	remember bool
	code     string
	errMsg   string
	done     bool
}

func (s *signInSimpleCodeStep) handle(e *Event) {
	switch e.Name {
	case "change":
		if e.has("two[email]") {
			s.email = e.get("two[email]")
		}
		if e.has("two[password]") {
			s.password = e.get("two[password]")
		}
		if e.has("two[remember]") {
			s.remember = e.get("two[remember]") == "true"
		}
		if e.has("two[code]") {
			s.code = e.get("two[code]")
		}
	case "sign_in":
		if e.has("two[code]") {
			s.code = e.get("two[code]")
			if s.code == "123456" {
				s.done = true
				s.errMsg = ""
			} else {
				s.done = false
				s.errMsg = "That code is not right."
			}
		} else {
			s.step = "code"
			s.email = ""
			s.password = ""
			s.remember = false
			s.code = ""
			s.errMsg = ""
		}
	case "back":
		s.step = "credentials"
		s.email = ""
		s.password = ""
		s.remember = false
		s.code = ""
		s.errMsg = ""
		s.done = false
	}
}

templ (s *signInSimpleCodeStep) view() {
	{{
		desc := ""
		if s.step == "credentials" {
			desc = "The code of this example is 123456."
		}
	}}
	<div id="example" class="w-full">
		@ui.SignInSimple(ui.SignInSimpleProps{
			ID:          "example-block",
			FormName:    "two",
			Email:       ui.SignInSimpleField{Value: s.email},
			Password:    ui.SignInSimpleField{Value: s.password},
			Remember:    s.remember,
			Code:        ui.SignInSimpleField{Value: s.code},
			Step:        s.step,
			Error:       s.errMsg,
			OnChange:    moja.Post("change"),
			OnSubmit:    moja.Post("sign_in"),
			OnBack:      moja.Post("back"),
			Description: desc,
		})
		if s.done {
			<p id="example-done" role="status" class="mt-4 text-center text-sm font-medium">
				That is where the host signs the person in.
			</p>
		}
	</div>
}
```

### Other ways to sign in

```elixir
defmodule MyAppWeb.SignInSimpleProviders do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.SignInSimple

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "other") end)
     |> assign_new(:error, fn -> nil end)
     |> assign_new(:done, fn -> false end)}
  end

  @impl true
  def handle_event("change", %{"other" => params}, socket) do
    # Keeps what is typed through a patch and a reconnect.
    {:noreply, assign(socket, form: to_form(params, as: "other"))}
  end

  def handle_event("sign_in", %{"other" => params}, socket) do
    # An example only: a host checks the email and the password here.
    form = to_form(params, as: "other")

    if String.length(params["password"] || "") < 8 do
      {:noreply,
       assign(socket,
         form: form,
         done: false,
         error: "Wrong email or password."
       )}
    else
      {:noreply, assign(socket, form: form, done: true, error: nil)}
    end
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_simple
        id={"#{@id}-block"}
        form={@form}
        on_change="change"
        on_submit="sign_in"
        target={@myself}
        remember={false}
        forgot_href="#forgot"
      >
        <:logo>
          <span class="flex size-9 items-center justify-center rounded-md bg-primary text-primary-foreground">
            <.icon name="check" />
          </span>
        </:logo>
        <:providers>
          <.button variant="outline" class="max-sm:h-10">
            <.icon name="mail" />Email me a sign-in link
          </.button>
        </:providers>
        <:footer>
          No account yet?
          <.link
            href="#sign-up"
            class="rounded-md font-medium text-link underline-offset-4 hover:underline"
          >
            Create one
          </.link>
        </:footer>
      </.sign_in_simple>
      <p :if={@done} id={"#{@id}-done"} role="status" class="mt-4 text-center text-sm font-medium">
        That is where the host signs the person in.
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
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSignInSimpleProviders() Example { return &signInSimpleProviders{} }

type signInSimpleProviders struct {
	email    string
	password string
	errMsg   string
	done     bool
}

func (s *signInSimpleProviders) handle(e *Event) {
	s.email = e.get("other[email]")
	s.password = e.get("other[password]")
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

templ (s *signInSimpleProviders) view() {
	<div id="example" class="w-full">
		@ui.SignInSimple(ui.SignInSimpleProps{
			ID:           "example-block",
			FormName:     "other",
			Email:        ui.SignInSimpleField{Value: s.email},
			Password:     ui.SignInSimpleField{Value: s.password},
			OnChange:     moja.Post("change"),
			OnSubmit:     moja.Post("sign_in"),
			HideRemember: true,
			ForgotHref:   "#forgot",
			Logo:         signInSimpleLogo(),
			Providers:    signInSimpleProviderButtons(),
			Footer:       signInSimpleFooter(),
		})
		if s.done {
			<p id="example-done" role="status" class="mt-4 text-center text-sm font-medium">
				That is where the host signs the person in.
			</p>
		}
	</div>
}

templ signInSimpleLogo() {
	<span class="flex size-9 items-center justify-center rounded-md bg-primary text-primary-foreground">
		@ui.Icon(ui.IconProps{Name: "check"})
	</span>
}

templ signInSimpleProviderButtons() {
	@ui.Button(ui.ButtonProps{Variant: "outline", Class: "max-sm:h-10"}) {
		@ui.Icon(ui.IconProps{Name: "mail"})
		Email me a sign-in link
	}
}

templ signInSimpleFooter() {
	No account yet?
	<a
		href="#sign-up"
		class="rounded-md font-medium text-link underline-offset-4 hover:underline"
	>
		Create one
	</a>
}
```

## About

A block: markup over `field`, `input`, `checkbox`, `button`, `alert` and
`input_otp`. It signs nobody in. The host takes the form's events (or its
POST), checks them and says what comes next.

    <.sign_in_simple
      id="sign-in"
      form={@form}
      step={@step}
      error={@error}
      on_change="keep"
      on_submit="sign_in"
      on_back="start_again"
      forgot_href="/password/forgot"
    />

The form's fields are `email`, `password`, `remember` and, on the second
step, `code`.

Give `on_change` too, and keep what it sends in the `form`: without it, a
patch or a reconnect may empty what the person has typed.

### Steps

`step="credentials"` asks for the email and the password. `step="code"` asks
for a one-time code in an `input_otp`, in a form of its own, which sends the
same `on_submit`. The host keeps what the first step gave; the code step sends
`code` alone. `on_back` shows a "Back" button there.

### Errors

`error` is one line about the whole attempt, announced when it appears. Say
no more than you must: "Wrong email or password". Errors of one field come
from the `form`, as with `<.field>`, once the field has been used.

### A controller that signs in

A LiveView cannot set a session cookie. Give `action` the path that does, and
set `trigger_action` once the values are good: the browser then posts the
form there, with its CSRF token.

## API Reference

### `<.sign_in_simple>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | Part ids are derived from it. |
| `form` (Required) | `Phoenix.HTML.Form` | `—` | Its fields are `email`, `password`, `remember` and `code`. |
| `step` | `"credentials" \| "code"` | `"credentials"` | `code` is the second step. |
| `on_submit` | `any` | `nil` | An event name or a `%JS{}` for `phx-submit`. Required unless `action` is given. |
| `on_change` | `any` | `nil` | An event name or a `%JS{}` for `phx-change`. Keeps what is typed. |
| `target` | `any` | `nil` | `phx-target` for the events. |
| `action` | `string` | `nil` | Where the browser posts the form, for a controller that sets the session. |
| `trigger_action` | `boolean` | `false` | Posts the form to `action` now (`phx-trigger-action`). |
| `error` | `string` | `nil` | What went wrong with the whole attempt. |
| `loading` | `boolean` | `false` | The button shows that the host is at work. |
| `disabled` | `boolean` | `false` | Turns the whole form off. |
| `title` | `string` | `nil` | Defaults to "Sign in". |
| `description` | `string` | `nil` | A line under the title. |
| `submit_label` | `string` | `nil` | Defaults to "Sign in". |
| `remember` | `boolean` | `true` | Shows "Keep me signed in". |
| `forgot_href` | `string` | `nil` | Shows "Forgot password?", linking there. |
| `code_length` | `integer` | `6` | The digits of the second step's code. |
| `on_back` | `any` | `nil` | Shows "Back" on the second step and sends this event. |
| `providers_first` | `boolean` | `false` | Puts `:providers` over the form, with "or" between them. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `logo` |  | A mark above the title. |
| `providers` |  | Other ways to sign in, under the form, after "or". |
| `footer` |  | A last line, such as a link to sign up. |

### `<.auth_header>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `title` (Required) | `string` | `—` |  |
| `description` | `string` | `nil` |  |
| `logo` | `list` | `[]` | The block's `:logo` slot. |

### `<.auth_providers>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `first` | `boolean` | `false` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## API Reference (Go)

### `ui.SignInSimple`

`SignInSimple(p SignInSimpleProps)`

SignInSimple renders a sign-in form in one narrow column, with an optional second step.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | ID is required; part ids derive from it. |
| `FormName` | `string` | FormName prefixes default field ids ("<FormName>_email") and names ("<FormName>[email]"). |
| `Email` | `SignInSimpleField` |  |
| `Password` | `SignInSimpleField` |  |
| `Remember` | `bool` | Shows "Keep me signed in". |
| `RememberField` | `SignInSimpleField` |  |
| `Code` | `SignInSimpleField` |  |
| `Step` | `string` | "credentials" (default) or "code". |
| `OnSubmit` | `moja.JS` | OnSubmit or Action is required. |
| `OnChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Action` | `string` | Where the browser posts the form, for a controller that sets the session. |
| `TriggerAction` | `bool` |  |
| `Error` | `string` | What went wrong with the whole attempt. |
| `Loading` | `bool` | The button shows that the host is at work. |
| `Disabled` | `bool` | Turns the whole form off. |
| `Title` | `string` | Defaults to "Sign in". |
| `Description` | `string` | A line under the title. |
| `SubmitLabel` | `string` | Defaults to "Sign in". |
| `HideRemember` | `bool` | HideRemember hides the "Keep me signed in" checkbox. |
| `ForgotHref` | `string` | Shows "Forgot password?", linking there. |
| `CodeLength` | `int` | CodeLength is the number of digits on the code step (default 6). |
| `OnBack` | `moja.JS` | Shows "Back" on the second step and sends this event. |
| `ProvidersFirst` | `bool` |  |
| `Logo` | `templ.Component` | A mark above the title. |
| `Providers` | `templ.Component` | Other ways to sign in, under the form, after "or". |
| `Footer` | `templ.Component` | A last line, such as a link to sign up. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.AuthHeader`

`AuthHeader(p AuthHeaderProps)`

AuthHeader renders the mark, heading, and optional description for an auth form.

| Field | Type | Description |
| --- | --- | --- |
| `Title` | `string` |  |
| `Description` | `string` |  |
| `Logo` | `templ.Component` |  |

### `ui.AuthProviders`

`AuthProviders(p AuthProvidersProps)`

AuthProviders renders alternative sign-in options separated by an "or" line.

| Field | Type | Description |
| --- | --- | --- |
| `First` | `bool` | First places the buttons above the "or" divider instead of below it. |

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

No keys of its own. `Enter` in a field submits the form, and `input_otp` has
