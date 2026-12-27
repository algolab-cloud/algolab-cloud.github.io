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

## Installation

```bash
mix moja_ui.add sign_in_email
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

## Keyboard

Pattern: none

No keys of its own. `Enter` in the field submits the form.
