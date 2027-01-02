# Sign In Split

A sign-in form beside a picture or a message, in one column where the space is narrow.

```elixir
defmodule MyAppWeb.SignInSplitBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInSplit

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "split") end)
     |> assign_new(:error, fn -> nil end)
     |> assign_new(:done, fn -> false end)}
  end

  @impl true
  def handle_event("change", %{"split" => params}, socket) do
    # Keeps what is typed through a patch and a reconnect.
    {:noreply, assign(socket, form: to_form(params, as: "split"))}
  end

  def handle_event("sign_in", %{"split" => params}, socket) do
    # An example only: a host checks the email and the password here.
    form = to_form(params, as: "split")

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
      <.sign_in_split
        id={"#{@id}-block"}
        class="min-h-144"
        form={@form}
        error={@error}
        on_change="change"
        on_submit="sign_in"
        target={@myself}
        forgot_href="#forgot"
      >
        <:aside>
          <p class="text-2xl font-semibold tracking-tight">
            Invoices, quotes and receipts in one place.
          </p>
          <p class="text-sm text-muted-foreground">
            See what is paid and what is still owed.
          </p>
        </:aside>
      </.sign_in_split>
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

func openSignInSplitBasic() Example { return &signInSplitBasic{} }

type signInSplitBasic struct {
	email    string
	password string
	remember bool
	errMsg   string
	done     bool
}

func (s *signInSplitBasic) handle(e *Event) {
	s.email = e.get("split[email]")
	s.password = e.get("split[password]")
	s.remember = e.get("split[remember]") == "true"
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

templ (s *signInSplitBasic) view() {
	<div id="example" class="w-full">
		@ui.SignInSplit(ui.SignInSplitProps{
			ID:         "example-block",
			Class:      "min-h-144",
			FormName:   "split",
			Email:      ui.SignInSimpleField{Value: s.email},
			Password:   ui.SignInSimpleField{Value: s.password},
			Remember:   s.remember,
			Error:      s.errMsg,
			OnChange:   moja.Post("change"),
			OnSubmit:   moja.Post("sign_in"),
			ForgotHref: "#forgot",
			Aside:      signInSplitAsideMessage(),
		})
		if s.done {
			<p id="example-done" role="status" class="mt-4 text-center text-sm font-medium">
				That is where the host signs the person in.
			</p>
		}
	</div>
}

templ signInSplitAsideMessage() {
	<p class="text-2xl font-semibold tracking-tight">
		Invoices, quotes and receipts in one place.
	</p>
	<p class="text-sm text-muted-foreground">
		See what is paid and what is still owed.
	</p>
}
```

## Installation

```bash
mix moja_ui.add sign_in_split
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Examples

### Picture on the first side

```elixir
defmodule MyAppWeb.SignInSplitPicture do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInSplit

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "picture") end)
     |> assign_new(:error, fn -> nil end)
     |> assign_new(:done, fn -> false end)}
  end

  @impl true
  def handle_event("change", %{"picture" => params}, socket) do
    # Keeps what is typed through a patch and a reconnect.
    {:noreply, assign(socket, form: to_form(params, as: "picture"))}
  end

  def handle_event("sign_in", %{"picture" => params}, socket) do
    # An example only: a host checks the email and the password here.
    form = to_form(params, as: "picture")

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
      <.sign_in_split
        id={"#{@id}-block"}
        class="min-h-144"
        aside_side="start"
        form={@form}
        error={@error}
        on_change="change"
        on_submit="sign_in"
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
      </.sign_in_split>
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

func openSignInSplitPicture() Example { return &signInSplitPicture{} }

type signInSplitPicture struct {
	email    string
	password string
	remember bool
	errMsg   string
	done     bool
}

func (s *signInSplitPicture) handle(e *Event) {
	s.email = e.get("picture[email]")
	s.password = e.get("picture[password]")
	s.remember = e.get("picture[remember]") == "true"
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

templ (s *signInSplitPicture) view() {
	<div id="example" class="w-full">
		@ui.SignInSplit(ui.SignInSplitProps{
			ID:        "example-block",
			Class:     "min-h-144",
			AsideSide: "start",
			FormName:  "picture",
			Email:     ui.SignInSimpleField{Value: s.email},
			Password:  ui.SignInSimpleField{Value: s.password},
			Remember:  s.remember,
			Error:     s.errMsg,
			OnChange:  moja.Post("change"),
			OnSubmit:  moja.Post("sign_in"),
			Aside:     signInSplitPictureSVG(),
		})
		if s.done {
			<p id="example-done" role="status" class="mt-4 text-center text-sm font-medium">
				That is where the host signs the person in.
			</p>
		}
	</div>
}

templ signInSplitPictureSVG() {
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

### With a second step

```elixir
defmodule MyAppWeb.SignInSplitSecondStep do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInSplit

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "step") end)
     |> assign_new(:step, fn -> "credentials" end)
     |> assign_new(:done, fn -> false end)}
  end

  @impl true
  def handle_event("change", %{"step" => params}, socket) do
    {:noreply, assign(socket, form: to_form(params, as: "step"))}
  end

  def handle_event("sign_in", %{"step" => %{"code" => _} = params}, socket) do
    {:noreply, assign(socket, form: to_form(params, as: "step"), done: true)}
  end

  def handle_event("sign_in", %{"step" => _params}, socket) do
    # The host would check the password here.
    {:noreply, assign(socket, step: "code", form: to_form(%{}, as: "step"))}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_split
        id={"#{@id}-block"}
        class="min-h-144"
        form={@form}
        step={@step}
        on_change="change"
        on_submit="sign_in"
        target={@myself}
        description={
          @step == "code" && "The code is in your authenticator app."
        }
      >
        <:aside>
          <p class="text-2xl font-semibold tracking-tight">
            Invoices, quotes and receipts in one place.
          </p>
          <p class="text-sm text-muted-foreground">
            See what is paid and what is still owed.
          </p>
        </:aside>
      </.sign_in_split>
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

func openSignInSplitSecondStep() Example { return &signInSplitSecondStep{step: "credentials"} }

type signInSplitSecondStep struct {
	step     string
	email    string
	password string
	remember bool
	code     string
	done     bool
}

func (s *signInSplitSecondStep) handle(e *Event) {
	switch e.Name {
	case "change":
		if e.has("step[email]") {
			s.email = e.get("step[email]")
		}
		if e.has("step[password]") {
			s.password = e.get("step[password]")
		}
		if e.has("step[remember]") {
			s.remember = e.get("step[remember]") == "true"
		}
		if e.has("step[code]") {
			s.code = e.get("step[code]")
		}
	case "sign_in":
		if e.has("step[code]") {
			s.code = e.get("step[code]")
			s.done = true
		} else {
			s.step = "code"
			s.email = ""
			s.password = ""
			s.remember = false
			s.code = ""
		}
	}
}

templ (s *signInSplitSecondStep) view() {
	{{
		desc := ""
		if s.step == "code" {
			desc = "The code is in your authenticator app."
		}
	}}
	<div id="example" class="w-full">
		@ui.SignInSplit(ui.SignInSplitProps{
			ID:          "example-block",
			Class:       "min-h-144",
			FormName:    "step",
			Email:       ui.SignInSimpleField{Value: s.email},
			Password:    ui.SignInSimpleField{Value: s.password},
			Remember:    s.remember,
			Code:        ui.SignInSimpleField{Value: s.code},
			Step:        s.step,
			OnChange:    moja.Post("change"),
			OnSubmit:    moja.Post("sign_in"),
			Description: desc,
			Aside:       signInSplitAsideMessage(),
		})
		if s.done {
			<p id="example-done" role="status" class="mt-4 text-center text-sm font-medium">
				That is where the host signs the person in.
			</p>
		}
	</div>
}

templ signInSplitAsideMessage() {
	<p class="text-2xl font-semibold tracking-tight">
		Invoices, quotes and receipts in one place.
	</p>
	<p class="text-sm text-muted-foreground">
		See what is paid and what is still owed.
	</p>
}
```

## About

A block. The form is `sign_in_simple`, with all its attributes, events and
second step; this block puts it in one half and `:aside` in the other. It
signs nobody in.

    <.sign_in_split id="sign-in" form={@form} on_change="keep" on_submit="sign_in">
      <:aside>
        <img src={@picture} alt="" class="absolute inset-0 size-full object-cover" />
      </:aside>
    </.sign_in_split>

It follows the width of the space it is given, not of the screen: under
48rem there is one column, and `:aside` is hidden. So say nothing there that
the person must read. It fills the screen's height; `class` changes that.

## API Reference

### `<.sign_in_split>`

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
| `aside_side` | `"start" \| "end"` | `"end"` | The side `:aside` is on. `start` is the left in left-to-right text. |
| `class` | `any` | `nil` | Merged into the classes of the whole block. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `aside` |  | A picture or a few words beside the form. Hidden where the block is narrower than 48rem. |
| `logo` |  | A mark above the title. |
| `providers` |  | Other ways to sign in, under the form, after "or". |
| `footer` |  | A last line, such as a link to sign up. |

### `<.split_layout>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `aside_side` | `"start" \| "end"` | `"end"` | The side `:aside` is on. `start` is the left in left-to-right text. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |
| `aside` |  |  |

## API Reference (Go)

### `ui.SignInSplit`

`SignInSplit(p SignInSplitProps)`

SignInSplit renders a sign-in form in one half and an optional aside in the other.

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
| `AsideSide` | `string` | "end" (default) or "start". |
| `Aside` | `templ.Component` | A picture or a few words beside the form. Hidden where the block is narrower than 48rem. |
| `Logo` | `templ.Component` | A mark above the title. |
| `Providers` | `templ.Component` | Other ways to sign in, under the form, after "or". |
| `Footer` | `templ.Component` | A last line, such as a link to sign up. |
| `Class` | `string` | Merged into the classes of the whole block. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SplitLayout`

`SplitLayout(p SplitLayoutProps)`

SplitLayout renders a responsive two-column layout that hides Aside below 48rem.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `AsideSide` | `string` | "end" (default) or "start". |
| `Aside` | `templ.Component` |  |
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
