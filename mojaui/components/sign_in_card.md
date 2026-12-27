# Sign In Card

A sign-in form and a picture together in one wide card, on a quiet page.

```elixir
defmodule MyAppWeb.SignInCardBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInCard

  @impl true
  def mount(socket),
    do: {:ok, assign(socket, tick: 0, form: to_form(%{}, as: "card"), error: nil, done: false)}

  @impl true
  # Keeps what is typed through a patch and a reconnect.
  def handle_event("change", %{"card" => params}, socket),
    do: {:noreply, assign(socket, form: to_form(params, as: "card"))}

  def handle_event("sign_in", %{"card" => params}, socket) do
    # An example only: a host checks the email and the password here.
    wrong? = String.length(params["password"] || "") < 8

    {:noreply,
     assign(socket,
       form: to_form(params, as: "card"),
       error: if(wrong?, do: "Wrong email or password."),
       done: !wrong?
     )}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_card
        id={"#{@id}-block"}
        class="min-h-160 rounded-xl"
        form={@form}
        error={@error}
        on_change="change"
        on_submit="sign_in"
        target={@myself}
        forgot_href="#forgot"
        description="Good to see you again."
      >
        <:aside><.picture /></:aside><:footer>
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
      </.sign_in_card>
    </div>
    """
  end

  # Your own picture goes here. This one is drawn, so it follows the theme.
  defp picture(assigns) do
    ~H"""
    <svg
      viewBox="0 0 400 560"
      preserveAspectRatio="xMidYMax slice"
      aria-hidden="true"
      class="absolute inset-0 size-full"
    >
      <circle cx="285" cy="170" r="58" class="fill-primary/25" />
      <path d="M0 330 Q90 250 190 310 T400 270 V560 H0Z" class="fill-primary/15" />
      <path d="M0 400 Q120 320 230 390 T400 350 V560 H0Z" class="fill-primary/30" />
      <path d="M0 480 Q140 410 260 465 T400 440 V560 H0Z" class="fill-primary/60" />
      <path
        d="M92 452 V398 M92 398 q-26 -16 -44 2 M92 398 q26 -16 44 2 M92 398 q-14 -30 -34 -28 M92 398 q14 -30 34 -28"
        class="fill-none stroke-primary/70"
        stroke-width="5"
        stroke-linecap="round"
      />
    </svg>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add sign_in_card
```

## Examples

### Words in place of the picture

```elixir
defmodule MyAppWeb.SignInCardWords do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInCard

  @impl true
  def mount(socket),
    do: {:ok, assign(socket, tick: 0, form: to_form(%{}, as: "words"), error: nil, done: false)}

  @impl true
  # Keeps what is typed through a patch and a reconnect.
  def handle_event("change", %{"words" => params}, socket),
    do: {:noreply, assign(socket, form: to_form(params, as: "words"))}

  def handle_event("sign_in", %{"words" => params}, socket) do
    # An example only: a host checks the email and the password here.
    wrong? = String.length(params["password"] || "") < 8

    {:noreply,
     assign(socket,
       form: to_form(params, as: "words"),
       error: if(wrong?, do: "Wrong email or password."),
       done: !wrong?
     )}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_card
        id={"#{@id}-block"}
        class="min-h-160 rounded-xl"
        form={@form}
        error={@error}
        on_change="change"
        on_submit="sign_in"
        target={@myself}
        forgot_href="#forgot"
        aside_side="start"
        remember={false}
      >
        <:aside>
          <p class="text-xl font-semibold tracking-tight text-balance">
            Invoices, quotes and receipts in one place.
          </p>
          <p class="text-sm text-muted-foreground">
            See what is paid and what is still owed.
          </p>
        </:aside><:footer>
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
        </:footer>
      </.sign_in_card>
    </div>
    """
  end
end
```

### While the host checks

```elixir
defmodule MyAppWeb.SignInCardLoading do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SignInCard

  @impl true
  # It is on its way already.
  def handle_event("sign_in", _params, socket), do: {:noreply, socket}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.sign_in_card
        id={"#{@id}-block"}
        class="min-h-160 rounded-xl"
        form={to_form(%{"email" => "asha@example.com"}, as: "checking")}
        on_submit="sign_in"
        target={@myself}
        loading
        disabled
      >
        <:aside><.picture /></:aside>
      </.sign_in_card>
    </div>
    """
  end

  # Your own picture goes here. This one is drawn, so it follows the theme.
  defp picture(assigns) do
    ~H"""
    <svg
      viewBox="0 0 400 560"
      preserveAspectRatio="xMidYMax slice"
      aria-hidden="true"
      class="absolute inset-0 size-full"
    >
      <circle cx="285" cy="170" r="58" class="fill-primary/25" />
      <path d="M0 330 Q90 250 190 310 T400 270 V560 H0Z" class="fill-primary/15" />
      <path d="M0 400 Q120 320 230 390 T400 350 V560 H0Z" class="fill-primary/30" />
      <path d="M0 480 Q140 410 260 465 T400 440 V560 H0Z" class="fill-primary/60" />
      <path
        d="M92 452 V398 M92 398 q-26 -16 -44 2 M92 398 q26 -16 44 2 M92 398 q-14 -30 -34 -28 M92 398 q14 -30 34 -28"
        class="fill-none stroke-primary/70"
        stroke-width="5"
        stroke-linecap="round"
      />
    </svg>
    """
  end
end
```

## About

A block. The form is `sign_in_simple` and the page `auth_page` of
`sign_in_muted`; this block shares the card between the form and `:aside`. It
signs nobody in.

    <.sign_in_card id="sign-in" form={@form} on_change="keep" on_submit="sign_in">
      <:aside>
        <img src={@picture} alt="" class="absolute inset-0 size-full object-cover" />
      </:aside>
    </.sign_in_card>

It follows the width it is given: under 48rem the card holds the form alone
and `:aside` is hidden, so say nothing there that the person must read.

## API Reference

### `<.sign_in_card>`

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
| `aside` |  | A picture or a few words. Hidden where the block is narrower than 48rem. |
| `logo` |  | A mark above the title. |
| `providers` |  | Other ways to sign in, under the form, after "or". |
| `footer` |  | A last line in the card, such as a link to sign up. |
| `note` |  | The small print under the card. |

### `<.card_halves>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `aside` | `list` | `[]` | The block's `:aside` slot. |
| `aside_side` | `"start" \| "end"` | `"end"` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## Keyboard

Pattern: none

No keys of its own. `Enter` in a field submits the form, and `input_otp` has
