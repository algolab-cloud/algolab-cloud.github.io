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

## Installation

```bash
mix moja_ui.add sign_in_muted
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

## Keyboard

Pattern: none

No keys of its own. `Enter` in a field submits the form, and `input_otp` has
