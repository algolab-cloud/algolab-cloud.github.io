# Sign Up Split

A form that makes an account beside a picture or a message.

```elixir
defmodule MyAppWeb.SignUpSplitBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignUpSplit

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "joined") end)
     |> assign_new(:done, fn -> false end)}
  end

  @impl true
  def handle_event("check", %{"joined" => params}, socket) do
    {:noreply, assign(socket, form: form_of(params), done: false)}
  end

  def handle_event("create", %{"joined" => params}, socket) do
    # An example only: a host makes the account here.
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)
    form = form_of(params)
    {:noreply, assign(socket, form: form, done: form.errors == [])}
  end

  defp form_of(params), do: to_form(params, as: "joined", errors: errors(params))

  defp errors(params) do
    errors =
      if String.length(params["password"] || "") < 8,
        do: [password: {"should be at least %{count} character(s)", [count: 8]}],
        else: []

    errors
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_up_split
        id={"#{@id}-block"}
        class="min-h-144"
        form={@form}
        on_change="check"
        on_submit="create"
        target={@myself}
        password_hint="At least 8 characters."
      >
        <:aside>
          <p class="text-2xl font-semibold tracking-tight">
            Invoices, quotes and receipts in one place.
          </p>
          <p class="text-sm text-muted-foreground">
            See what is paid and what is still owed.
          </p>
        </:aside>
      </.sign_up_split>
      <p :if={@done} id={"#{@id}-done"} role="status" class="mt-4 text-center text-sm font-medium">
        That is where the host makes the account.
      </p>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add sign_up_split
```

## Examples

### A list beside the form

```elixir
defmodule MyAppWeb.SignUpSplitPoints do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.SignUpSplit

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "points") end)
     |> assign_new(:done, fn -> false end)}
  end

  @impl true
  def handle_event("check", %{"points" => params}, socket) do
    {:noreply, assign(socket, form: form_of(params), done: false)}
  end

  def handle_event("create", %{"points" => params}, socket) do
    # An example only: a host makes the account here.
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)
    form = form_of(params)
    {:noreply, assign(socket, form: form, done: form.errors == [])}
  end

  defp form_of(params), do: to_form(params, as: "points", errors: errors(params))

  defp errors(params) do
    errors =
      if String.length(params["password"] || "") < 8,
        do: [password: {"should be at least %{count} character(s)", [count: 8]}],
        else: []

    if params["terms"] != "true",
      do: errors ++ [terms: {"Tick this box to go on.", []}],
      else: errors
  end

  defp points do
    [
      "Send an invoice in a minute",
      "Remind late payers",
      "Works on a phone"
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_up_split
        id={"#{@id}-block"}
        class="min-h-144"
        aside_side="end"
        form={@form}
        on_change="check"
        on_submit="create"
        target={@myself}
        password_hint="At least 8 characters."
        terms="I accept the terms of use"
      >
        <:aside>
          <ul class="space-y-3 text-sm">
            <li :for={point <- points()} class="flex items-center gap-3">
              <.icon name="check" />{point}
            </li>
          </ul>
        </:aside>
      </.sign_up_split>
      <p :if={@done} id={"#{@id}-done"} role="status" class="mt-4 text-center text-sm font-medium">
        That is where the host makes the account.
      </p>
    </div>
    """
  end
end
```

### Picture and form

```elixir
defmodule MyAppWeb.SignUpSplitPicture do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignUpSplit

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{}, as: "pictured") end)
     |> assign_new(:done, fn -> false end)}
  end

  @impl true
  def handle_event("check", %{"pictured" => params}, socket) do
    {:noreply, assign(socket, form: form_of(params), done: false)}
  end

  def handle_event("create", %{"pictured" => params}, socket) do
    # An example only: a host makes the account here.
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)
    form = form_of(params)
    {:noreply, assign(socket, form: form, done: form.errors == [])}
  end

  defp form_of(params), do: to_form(params, as: "pictured", errors: errors(params))

  defp errors(params) do
    errors =
      if String.length(params["password"] || "") < 8,
        do: [password: {"should be at least %{count} character(s)", [count: 8]}],
        else: []

    errors
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_up_split
        id={"#{@id}-block"}
        class="min-h-144"
        form={@form}
        on_change="check"
        on_submit="create"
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
      </.sign_up_split>
      <p :if={@done} id={"#{@id}-done"} role="status" class="mt-4 text-center text-sm font-medium">
        That is where the host makes the account.
      </p>
    </div>
    """
  end
end
```

## About

A block. The form is `sign_up_simple`, with all its attributes and events; the
two halves are those of `sign_in_split`, with `:aside` first. It creates
nothing.

    <.sign_up_split id="sign-up" form={@form} on_change="check" on_submit="create">
      <:aside>
        <p class="text-lg font-medium">Invoices, quotes and receipts in one place.</p>
      </:aside>
    </.sign_up_split>

Under 48rem there is one column, and `:aside` is hidden. It fills the
screen's height; `class` changes that.

## API Reference

### `<.sign_up_split>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | Part ids are derived from it. |
| `form` (Required) | `Phoenix.HTML.Form` | `—` | Its fields are `name`, `email`, `password` and `terms`. |
| `on_submit` | `any` | `nil` | An event name or a `%JS{}` for `phx-submit`. Required unless `action` is given. |
| `on_change` | `any` | `nil` | An event name or a `%JS{}` for `phx-change`. |
| `target` | `any` | `nil` | `phx-target` for the events. |
| `action` | `string` | `nil` | Where the browser posts the form. |
| `trigger_action` | `boolean` | `false` | Posts the form to `action` now (`phx-trigger-action`). |
| `error` | `string` | `nil` | What went wrong with the whole attempt. |
| `loading` | `boolean` | `false` | The button shows that the host is at work. |
| `disabled` | `boolean` | `false` | Turns the whole form off. |
| `title` | `string` | `nil` | Defaults to "Create an account". |
| `description` | `string` | `nil` | A line under the title. |
| `submit_label` | `string` | `nil` | Defaults to "Create account". |
| `show_name` | `boolean` | `true` | Asks for the person's name. |
| `password_hint` | `string` | `nil` | The password's rules, under the field. |
| `terms` | `string` | `nil` | The words beside a checkbox the person must tick. No checkbox without them. |
| `terms_href` | `string` | `nil` | Where the terms are read. |
| `aside_side` | `"start" \| "end"` | `"start"` | The side `:aside` is on. `start` is the left in left-to-right text. |
| `class` | `any` | `nil` | Merged into the classes of the whole block. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `aside` |  | A picture or a few words beside the form. Hidden where the block is narrower than 48rem. |
| `logo` |  | A mark above the title. |
| `providers` |  | Other ways to sign up, under the form, after "or". |
| `footer` |  | A last line, such as a link to sign in. |

## Keyboard

Pattern: none

No keys of its own. `Enter` in a field submits the form.
