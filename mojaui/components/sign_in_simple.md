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

## Installation

```bash
mix moja_ui.add sign_in_simple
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

## Keyboard

Pattern: none

No keys of its own. `Enter` in a field submits the form, and `input_otp` has
