# Sign In Reset

A forgotten password from start to end: ask for a link, choose a new password, done.

```elixir
defmodule MyAppWeb.SignInResetBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInReset
  import MyAppWeb.Components.UI.Icon

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "reset") end)
     |> assign_new(:step, fn -> "ask" end)}
  end

  @impl true
  def handle_event("change", %{"reset" => params}, socket),
    do: {:noreply, assign(socket, form: form_of(params))}

  # An example only: a host sends the link, and saves the new password.
  def handle_event("next", %{"reset" => params}, %{assigns: %{step: "ask"}} = socket),
    do: {:noreply, assign(socket, form: form_of(params), step: "sent")}

  def handle_event("next", %{"reset" => params}, socket) do
    form = form_of(Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end))
    {:noreply, assign(socket, form: form, step: if(form.errors == [], do: "done", else: "new"))}
  end

  def handle_event("again", _params, socket), do: {:noreply, assign(socket, step: "sent")}
  def handle_event("restart", _params, socket), do: {:noreply, assign(socket, step: "ask")}

  defp form_of(params), do: to_form(params, as: "reset", errors: errors(params))

  defp errors(%{"password" => password} = params) do
    cond do
      String.length(password) < 12 ->
        [password: {"should be at least %{count} character(s)", [count: 12]}]

      password != params["password_confirmation"] ->
        [password_confirmation: {"The two are not the same.", []}]

      true ->
        []
    end
  end

  defp errors(_params), do: []

  # 0 to 4. A host may ask a library that knows the common passwords.
  defp strength(password) do
    Enum.count(
      [
        String.length(password) >= 12,
        String.length(password) >= 16,
        password =~ ~r/[^a-z]/,
        password =~ ~r/[A-Z]/ and password =~ ~r/[0-9]/
      ],
      & &1
    )
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_reset
        id={"#{@id}-block"}
        class="min-h-160 rounded-xl"
        form={@form}
        step={@step}
        strength={strength(@form[:password].value || "")}
        password_hint="At least 12 characters."
        on_change="change"
        on_submit="next"
        on_resend="again"
        on_restart="restart"
        sign_in_href="#sign-in"
        target={@myself}
      >
        <:logo>
          <span class="flex size-7 items-center justify-center rounded-md bg-primary text-primary-foreground">
            <.icon name="shopping-cart" />
          </span>
          Your app
        </:logo>
      </.sign_in_reset>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add sign_in_reset
```

## Examples

### A new password

```elixir
defmodule MyAppWeb.SignInResetNewPassword do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInReset
  import MyAppWeb.Components.UI.Icon

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "chosen") end)
     |> assign_new(:step, fn -> "new" end)}
  end

  @impl true
  def handle_event("change", %{"chosen" => params}, socket),
    do: {:noreply, assign(socket, form: form_of(params))}

  # An example only: a host sends the link, and saves the new password.
  def handle_event("next", %{"chosen" => params}, %{assigns: %{step: "ask"}} = socket),
    do: {:noreply, assign(socket, form: form_of(params), step: "sent")}

  def handle_event("next", %{"chosen" => params}, socket) do
    form = form_of(Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end))
    {:noreply, assign(socket, form: form, step: if(form.errors == [], do: "done", else: "new"))}
  end

  def handle_event("again", _params, socket), do: {:noreply, assign(socket, step: "sent")}
  def handle_event("restart", _params, socket), do: {:noreply, assign(socket, step: "ask")}

  defp form_of(params), do: to_form(params, as: "chosen", errors: errors(params))

  defp errors(%{"password" => password} = params) do
    cond do
      String.length(password) < 12 ->
        [password: {"should be at least %{count} character(s)", [count: 12]}]

      password != params["password_confirmation"] ->
        [password_confirmation: {"The two are not the same.", []}]

      true ->
        []
    end
  end

  defp errors(_params), do: []

  # 0 to 4. A host may ask a library that knows the common passwords.
  defp strength(password) do
    Enum.count(
      [
        String.length(password) >= 12,
        String.length(password) >= 16,
        password =~ ~r/[^a-z]/,
        password =~ ~r/[A-Z]/ and password =~ ~r/[0-9]/
      ],
      & &1
    )
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_reset
        id={"#{@id}-block"}
        class="min-h-160 rounded-xl"
        form={@form}
        step={@step}
        strength={strength(@form[:password].value || "")}
        password_hint="At least 12 characters."
        on_change="change"
        on_submit="next"
        on_resend="again"
        on_restart="restart"
        sign_in_href="#sign-in"
        target={@myself}
      >
        <:logo>
          <span class="flex size-7 items-center justify-center rounded-md bg-primary text-primary-foreground">
            <.icon name="shopping-cart" />
          </span>
          Your app
        </:logo>
      </.sign_in_reset>
    </div>
    """
  end
end
```

### A link that no longer works

```elixir
defmodule MyAppWeb.SignInResetExpired do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInReset
  import MyAppWeb.Components.UI.Icon

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "expired") end)
     |> assign_new(:step, fn -> "expired" end)}
  end

  @impl true
  def handle_event("change", %{"expired" => params}, socket),
    do: {:noreply, assign(socket, form: form_of(params))}

  # An example only: a host sends the link, and saves the new password.
  def handle_event("next", %{"expired" => params}, %{assigns: %{step: "ask"}} = socket),
    do: {:noreply, assign(socket, form: form_of(params), step: "sent")}

  def handle_event("next", %{"expired" => params}, socket) do
    form = form_of(Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end))
    {:noreply, assign(socket, form: form, step: if(form.errors == [], do: "done", else: "new"))}
  end

  def handle_event("again", _params, socket), do: {:noreply, assign(socket, step: "sent")}
  def handle_event("restart", _params, socket), do: {:noreply, assign(socket, step: "ask")}

  defp form_of(params), do: to_form(params, as: "expired", errors: errors(params))

  defp errors(%{"password" => password} = params) do
    cond do
      String.length(password) < 12 ->
        [password: {"should be at least %{count} character(s)", [count: 12]}]

      password != params["password_confirmation"] ->
        [password_confirmation: {"The two are not the same.", []}]

      true ->
        []
    end
  end

  defp errors(_params), do: []

  # 0 to 4. A host may ask a library that knows the common passwords.
  defp strength(password) do
    Enum.count(
      [
        String.length(password) >= 12,
        String.length(password) >= 16,
        password =~ ~r/[^a-z]/,
        password =~ ~r/[A-Z]/ and password =~ ~r/[0-9]/
      ],
      & &1
    )
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_reset
        id={"#{@id}-block"}
        class="min-h-160 rounded-xl"
        form={@form}
        step={@step}
        strength={strength(@form[:password].value || "")}
        password_hint="At least 12 characters."
        on_change="change"
        on_submit="next"
        on_resend="again"
        on_restart="restart"
        sign_in_href="#sign-in"
        target={@myself}
      >
        <:logo>
          <span class="flex size-7 items-center justify-center rounded-md bg-primary text-primary-foreground">
            <.icon name="shopping-cart" />
          </span>
          Your app
        </:logo>
      </.sign_in_reset>
    </div>
    """
  end
end
```

## About

A block. It changes no password: the host sends the link, checks it, and saves.
`step` says which of the five pages shows.

    <.sign_in_reset id="reset" step={@step} form={@form} on_change="keep"
      on_submit="next" on_resend="send" sign_in_href="/sign-in" />

| Step | What it shows |
|---|---|
| `ask` | A form with the field `email` |
| `sent` | Where the link went, and a way to send it again |
| `new` | A form with `password` and `password_confirmation` |
| `done` | That the password is changed, with a link to sign in |
| `expired` | That the link no longer works, with a button for a new one |

The link in the email opens your page with `step="new"`, or `expired`.
`strength`, from 0 to 4, comes from the host as on `password_input`.

Say the same whether the address has an account or not.

## API Reference

### `<.sign_in_reset>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | Part ids are derived from it. |
| `form` (Required) | `Phoenix.HTML.Form` | `—` | Its fields are `email`, `password` and `password_confirmation`. |
| `step` | `"ask" \| "sent" \| "new" \| "done" \| "expired"` | `"ask"` | Which page shows. |
| `on_submit` (Required) | `any` | `—` | An event name or a `%JS{}` for the `phx-submit` of both forms. |
| `on_change` | `any` | `nil` | An event name or a `%JS{}` for `phx-change`. |
| `on_resend` | `any` | `nil` | Shows "Send it again" and sends this event. |
| `resend_in` | `integer` | `0` | The seconds until it may be sent again. |
| `on_restart` | `any` | `nil` | Goes back to `ask`, from `sent` and `expired`. |
| `target` | `any` | `nil` | `phx-target` for the events. |
| `sign_in_href` | `string` | `nil` | Where the person signs in. |
| `strength` | `integer` | `nil` | How strong the new password is, 0 to 4. |
| `password_hint` | `string` | `nil` | The password's rules, under the field. |
| `error` | `string` | `nil` | What went wrong with the whole attempt. |
| `loading` | `boolean` | `false` | The button shows that the host is at work. |
| `class` | `any` | `nil` | Merged into the classes of the whole block. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `logo` |  | Your mark and name, over the card. |
| `note` |  | The small print under the card. |

## Keyboard

Pattern: none

No keys of its own. `Enter` in a field submits the form.
