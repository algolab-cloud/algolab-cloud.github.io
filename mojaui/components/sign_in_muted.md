# Sign In Muted

A sign-in form in a card on a quiet page, with the other ways in first.

```elixir
defmodule MyAppWeb.SignInMutedBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInMuted
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket),
    do: {:ok, assign(socket, tick: 0, form: to_form(%{}, as: "muted"), error: nil, done: false)}

  @impl true
  # Keeps what is typed through a patch and a reconnect.
  def handle_event("change", %{"muted" => params}, socket),
    do: {:noreply, assign(socket, form: to_form(params, as: "muted"))}

  def handle_event("sign_in", %{"muted" => params}, socket) do
    # An example only: a host checks the email and the password here.
    wrong? = String.length(params["password"] || "") < 8

    {:noreply,
     assign(socket,
       form: to_form(params, as: "muted"),
       error: if(wrong?, do: "Wrong email or password."),
       done: !wrong?
     )}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_muted
        id={"#{@id}-block"}
        class="min-h-160 rounded-xl"
        form={@form}
        error={@error}
        on_change="change"
        on_submit="sign_in"
        target={@myself}
        forgot_href="#forgot"
        remember={false}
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
      </.sign_in_muted>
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

func openSignInMutedBasic() Example { return &signInMutedBasic{} }

type signInMutedBasic struct {
	email    string
	password string
	errMsg   string
	done     bool
}

func (s *signInMutedBasic) handle(e *Event) {
	s.email = e.get("muted[email]")
	s.password = e.get("muted[password]")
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

templ (s *signInMutedBasic) view() {
	<div id="example" class="w-full">
		@ui.SignInMuted(ui.SignInMutedProps{
			ID:           "example-block",
			Class:        "min-h-160 rounded-xl",
			FormName:     "muted",
			Email:        ui.SignInSimpleField{Value: s.email},
			Password:     ui.SignInSimpleField{Value: s.password},
			Error:        s.errMsg,
			OnChange:     moja.Post("change"),
			OnSubmit:     moja.Post("sign_in"),
			ForgotHref:   "#forgot",
			HideRemember: true,
			Logo:         signInMutedLogo(),
			Providers:    signInMutedBasicProviders(),
			Footer:       signInMutedBasicFooter(s.done),
			Note:         signInMutedNote(),
		})
	</div>
}

templ signInMutedLogo() {
	<span class="flex size-7 items-center justify-center rounded-md bg-primary text-primary-foreground">
		@ui.Icon(ui.IconProps{Name: "shopping-cart"})
	</span>
	Your app
}

templ signInMutedNote() {
	By going on you accept the
	<a href="#terms">terms of use</a>.
}

templ signInMutedBasicProviders() {
	@ui.Button(ui.ButtonProps{Variant: "outline", Class: "max-sm:h-10"}) {
		@ui.Icon(ui.IconProps{Name: "phone"})
		Continue with your phone
	}
	@ui.Button(ui.ButtonProps{Variant: "outline", Class: "max-sm:h-10"}) {
		@ui.Icon(ui.IconProps{Name: "mail"})
		Continue with your email
	}
}

templ signInMutedBasicFooter(done bool) {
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
```

## Installation

```bash
mix moja_ui.add sign_in_muted
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Examples

### A wrong password

```elixir
defmodule MyAppWeb.SignInMutedError do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInMuted
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket), do: {:ok, assign(socket, :email, "asha@example.com")}

  @impl true
  # An example only: every password is wrong here.
  def handle_event("sign_in", %{"wrong" => %{"email" => email}}, socket),
    do: {:noreply, assign(socket, :email, email)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_muted
        id={"#{@id}-block"}
        class="min-h-160 rounded-xl"
        form={to_form(%{"email" => @email}, as: "wrong")}
        on_submit="sign_in"
        target={@myself}
        error="Wrong email or password."
        forgot_href="#forgot"
      >
        <:logo>
          <span class="flex size-7 items-center justify-center rounded-md bg-primary text-primary-foreground">
            <.icon name="shopping-cart" />
          </span>
          Your app
        </:logo>
      </.sign_in_muted>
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

func openSignInMutedError() Example { return &signInMutedError{email: "asha@example.com"} }

type signInMutedError struct {
	email string
}

func (s *signInMutedError) handle(e *Event) {
	if e.Name == "sign_in" && e.has("wrong[email]") {
		s.email = e.get("wrong[email]")
	}
}

templ (s *signInMutedError) view() {
	<div id="example" class="w-full">
		@ui.SignInMuted(ui.SignInMutedProps{
			ID:         "example-block",
			Class:      "min-h-160 rounded-xl",
			FormName:   "wrong",
			Email:      ui.SignInSimpleField{Value: s.email},
			OnSubmit:   moja.Post("sign_in"),
			Error:      "Wrong email or password.",
			ForgotHref: "#forgot",
			Logo:       signInMutedLogo(),
		})
	</div>
}

templ signInMutedLogo() {
	<span class="flex size-7 items-center justify-center rounded-md bg-primary text-primary-foreground">
		@ui.Icon(ui.IconProps{Name: "shopping-cart"})
	</span>
	Your app
}
```

## About

A block. The form is `sign_in_simple`, with its attributes, events and second
step; this block puts it in a card in the middle of a muted page, your logo
over it and the small print under it. It signs nobody in.

    <.sign_in_muted id="sign-in" form={@form} on_change="keep" on_submit="sign_in">
      <:logo>Workspace</:logo>
      <:providers><.button variant="outline" href="/auth/one">Continue with …</.button></:providers>
      <:note>By signing in you accept our terms.</:note>
    </.sign_in_muted>

`auth_page`, the page with the logo, the card and the small print, is for a
form of your own too.

## API Reference

### `<.sign_in_muted>`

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
| `providers_first` | `boolean` | `true` | Puts `:providers` over the form, with "or" between them. |
| `class` | `any` | `nil` | Merged into the classes of the whole block. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `logo` |  | Your mark and name, over the card. |
| `providers` |  | Other ways to sign in. |
| `footer` |  | A last line in the card, such as a link to sign up. |
| `note` |  | The small print under the card. |

### `<.auth_page>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `logo` | `list` | `[]` | The block's `:logo` slot. |
| `note` | `list` | `[]` | The block's `:note` slot. |
| `size` | `"sm" \| "lg"` | `"sm"` | `lg` leaves room for a picture. |
| `card_class` | `any` | `nil` | Merged onto the card. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## API Reference (Go)

### `ui.SignInMuted`

`SignInMuted(p SignInMutedProps)`

SignInMuted renders a sign-in form in a centered card on a muted page.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | ID is required; part ids derive from it. |
| `FormName` | `string` |  |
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
| `HideRemember` | `bool` |  |
| `ForgotHref` | `string` | Shows "Forgot password?", linking there. |
| `CodeLength` | `int` | The digits of the second step's code. |
| `OnBack` | `moja.JS` | Shows "Back" on the second step and sends this event. |
| `ProvidersAfter` | `bool` | ProvidersAfter puts Providers under the form instead of above it. |
| `Logo` | `templ.Component` | Your mark and name, over the card. |
| `Providers` | `templ.Component` | Other ways to sign in. |
| `Footer` | `templ.Component` | A last line in the card, such as a link to sign up. |
| `Note` | `templ.Component` | The small print under the card. |
| `Class` | `string` | Merged into the classes of the whole block. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.AuthPage`

`AuthPage(p AuthPageProps)`

AuthPage renders a quiet full-height page with one centered card.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Logo` | `templ.Component` |  |
| `Note` | `templ.Component` |  |
| `Size` | `string` | "sm" (default) or "lg" (wide card for an aside picture). |
| `CardClass` | `string` | Merged onto the card. |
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

No keys of its own. `Enter` in a field submits the form, and `input_otp` has
