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

## Installation

```bash
mix moja_ui.add sign_up_email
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

## Keyboard

Pattern: none

No keys of its own. `Enter` in the field submits the form.
