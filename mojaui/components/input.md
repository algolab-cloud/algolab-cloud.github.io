# Input

A single-line text field in shadcn's box, with the form field's id, name, value and error state.

```elixir
defmodule MyAppWeb.InputField do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.field
        :let={c}
        id={"#{@id}-shop"}
        label="Shop name"
        description="Customers see this on every receipt."
      >
        <.input {c} name="shop" placeholder="For example, Corner Supplies" />
      </.field>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add input
```

## Usage

Import `input/1`, then give it a form field, or a `name` of its own. Every input needs a name a screen reader can say: a label, a `field/1` around it, or `aria-label`.

```heex
<.label for="email">Email</.label>
<.input id="email" name="email" type="email" autocomplete="email" />
```

## Input or textarea

Use `input/1` for one line. For several lines use `textarea/1`, and for a list of fixed answers use `select/1` or `native_select/1`.

## Examples

### Field group

Several fields stacked with even spacing make a small form.

```elixir
defmodule MyAppWeb.InputFieldGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <.field :let={c} id={"#{@id}-name"} label="Name">
        <.input {c} name="name" autocomplete="name" />
      </.field>
      <.field
        :let={c}
        id={"#{@id}-email"}
        label="Email"
        description="We send the receipt here."
      >
        <.input {c} name="email" type="email" autocomplete="email" />
      </.field>
      <div class="flex gap-2">
        <.button type="button">Save</.button>
        <.button type="button" variant="outline">Cancel</.button>
      </div>
    </div>
    """
  end
end
```

### Input

The default and small heights.

```elixir
defmodule MyAppWeb.InputBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-email"}>Email</.label>
        <.input
          id={"#{@id}-email"}
          type="email"
          autocomplete="email"
          placeholder="name@example.com"
        />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-small"}>Small</.label>
        <.input
          id={"#{@id}-small"}
          size="sm"
          placeholder="A shorter input, h-8"
        />
      </div>
    </div>
    """
  end
end
```

### Input types

One component covers the text-like input types of the browser.

```elixir
defmodule MyAppWeb.InputTypes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns, :types, [
        {"text", "Text", "Your name"},
        {"email", "Email", "name@example.com"},
        {"password", "Password",
         "At least 8 characters"},
        {"number", "Number", "0"},
        {"search", "Search", "Search…"},
        {"tel", "Telephone", "+255 700 000 000"},
        {"url", "Website", "https://"},
        {"date", "Date", nil},
        {"time", "Time", nil},
        {"file", "File", nil}
      ])

    ~H"""
    <div id={@id} class="grid w-full max-w-2xl gap-6 sm:grid-cols-2">
      <div :for={{type, label, placeholder} <- @types} class="grid gap-2">
        <.label for={"#{@id}-#{type}"}>{label}</.label>
        <.input id={"#{@id}-#{type}"} type={type} placeholder={placeholder} />
      </div>
    </div>
    """
  end
end
```

### Disabled

A disabled input cannot be focused or changed.

```elixir
defmodule MyAppWeb.InputDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <.input
        id={"#{@id}-bare"}
        disabled
        aria-label="Email"
        placeholder="Email"
      />
      <div class="group grid gap-2" data-disabled="true">
        <.label for={"#{@id}-labelled"}>
          Email, dimmed with its input
        </.label>
        <.input
          id={"#{@id}-labelled"}
          disabled
          value="name@example.com"
        />
      </div>
    </div>
    """
  end
end
```

### Invalid

An error turns the border to the danger colour and is read out with the input.

```elixir
defmodule MyAppWeb.InputInvalid do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:errors, fn ->
       ["Enter an address like name@example.com."]
     end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.field :let={c} id={"#{@id}-email"} label="Email" errors={@errors}>
        <.input {c} name="email" type="email" value="name@" />
      </.field>
    </div>
    """
  end
end
```

### File

A file input keeps the browser's own picker inside the same box.

```elixir
defmodule MyAppWeb.InputFile do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.field
        :let={c}
        id={"#{@id}-logo"}
        label="Logo"
        description="PNG or SVG, up to 1 MB."
      >
        <.input {c} name="logo" type="file" accept="image/png,image/svg+xml" />
      </.field>
    </div>
    """
  end
end
```

### Inline with a button

An input and a button on one line, for a search or a sign-up.

```elixir
defmodule MyAppWeb.InputInline do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Input

  @impl true
  def render(assigns) do
    ~H"""
    <form id={@id} class="flex w-full max-w-sm items-center gap-2" onsubmit="return false">
      <.input
        name="email"
        type="email"
        aria-label="Email"
        placeholder="name@example.com"
      />
      <.button type="submit">Subscribe</.button>
    </form>
    """
  end
end
```

### Grid

Short fields sit side by side and stack on a phone.

```elixir
defmodule MyAppWeb.InputGrid do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-md gap-4 sm:grid-cols-2">
      <.field :let={c} id={"#{@id}-first"} label="First name">
        <.input {c} name="first" autocomplete="given-name" />
      </.field>
      <.field :let={c} id={"#{@id}-last"} label="Last name">
        <.input {c} name="last" autocomplete="family-name" />
      </.field>
    </div>
    """
  end
end
```

### Required

The required attribute is passed to the input. Say it in words too, not with a mark alone.

```elixir
defmodule MyAppWeb.InputRequired do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.field :let={c} id={"#{@id}-phone"} label="Phone number (required)">
        <.input {c} name="phone" type="tel" autocomplete="tel" required />
      </.field>
    </div>
    """
  end
end
```

### With a badge

A badge beside the label marks a field as new or optional.

```elixir
defmodule MyAppWeb.InputBadge do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-2">
      <div class="flex items-center gap-2">
        <.label for={"#{@id}-code"}>Discount code</.label>
        <.badge variant="secondary" class="ms-auto">Optional</.badge>
      </div>
      <.input id={"#{@id}-code"} name="code" />
    </div>
    """
  end
end
```

### Input group

Put an icon, a unit or a button inside the box.

```elixir
defmodule MyAppWeb.InputInputGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.input_group>
        <.input_group_input
          name="q"
          aria-label="Search orders"
          placeholder="Search orders"
        />
        <.input_group_addon><.icon name="search" /></.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

### Button group

Join the input and its button into one control.

```elixir
defmodule MyAppWeb.InputButtonGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.ButtonGroup
  import MyAppWeb.Components.UI.Input

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.button_group label="Track a parcel" class="w-full">
        <.input
          name="parcel"
          aria-label="Parcel number"
          placeholder="Parcel number"
        />
        <.button variant="outline">Track</.button>
      </.button_group>
    </div>
    """
  end
end
```

### In a form

The server checks as you type and on submit, and shows errors under the field.

```elixir
defmodule MyAppWeb.InputForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:form, fn -> to_form(%{}, as: "contact") end)
     |> assign_new(:saved, fn -> false end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.form
        for={@form}
        id={"#{@id}-form"}
        phx-change="validate"
        phx-submit="save"
        phx-target={@myself}
        class="grid gap-4"
      >
        <.field :let={c} field={@form[:email]} label="Email">
          <.input {c} type="email" />
        </.field>
        <.button type="submit" class="w-fit">Send link</.button>
        <p :if={@saved} role="status" class="text-sm font-medium">
          Check your inbox.
        </p>
      </.form>
    </div>
    """
  end

  @impl true
  def handle_event("validate", %{"contact" => params}, socket),
    do: {:noreply, assign(socket, saved: false, form: check(params))}

  def handle_event("save", %{"contact" => params}, socket) do
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)
    form = check(params)
    {:noreply, assign(socket, form: form, saved: form.errors == [])}
  end

  defp check(params) do
    errors =
      if String.contains?(params["email"] || "", "@"),
        do: [],
        else: [email: {"has invalid format", [validation: :format]}]

    to_form(params, as: "contact", errors: errors)
  end
end
```

### Looks

A border, a grey ground or one line below, and two other heights.

```elixir
defmodule MyAppWeb.InputLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-outline"}>Outline</.label>
        <.input
          id={"#{@id}-outline"}
          variant="outline"
          placeholder="Your name"
        />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-filled"}>Filled</.label>
        <.input
          id={"#{@id}-filled"}
          variant="filled"
          placeholder="Your name"
        />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-underline"}>Underline</.label>
        <.input
          id={"#{@id}-underline"}
          variant="underline"
          placeholder="Your name"
        />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-small"}>Small</.label>
        <.input id={"#{@id}-small"} size="sm" placeholder="Your name" />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-large"}>Large</.label>
        <.input id={"#{@id}-large"} size="lg" placeholder="Your name" />
      </div>
    </div>
    """
  end
end
```

### Right to left

Text starts at the right and the label follows it.

```elixir
defmodule MyAppWeb.InputRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="w-full max-w-sm">
      <.field
        :let={c}
        id={"#{@id}-name"}
        label="اسم المتجر"
        description="يظهر على كل إيصال."
      >
        <.input {c} name="shop_ar" placeholder="متجر الزاوية" />
      </.field>
    </div>
    """
  end
end
```

## About

Markup only, no JavaScript. It renders a native `<input>`, so the browser's
own editing, autofill, validation and keyboard behaviour all work. It names no
APG pattern.

`type` is one of the text-like types (`text`, `email`, `password`, `number`,
`search`, `tel`, `url`, `date`, `time`, `datetime-local`, `file`). A select, a
checkbox or a multi-line field is its own component.

The box is shadcn's: `h-9 w-full rounded-md border border-input bg-transparent
px-3 py-1 shadow-xs`, the same box as a select trigger, so the two line up in
one column. `size="sm"` gives `h-8`.

`variant` is the look of the box: `outline` (a border, the default), `filled` (a
grey ground) or `underline` (one line below). `size` is `sm`, `default` or `lg`.
The names are the same on `input`, `textarea`, `native_select`, `number_input`,
`password_input` and `phone_input`, so the fields of one form can match.

Pass `field={@form[:email]}` and the id, name and value come from the form
field. When the field has been used and has errors, the input gets
`aria-invalid="true"` and the destructive border. Inside `<.field>` the label,
the description and the error text are wired for you:

    <.field :let={c} field={@form[:email]} label="Email">
      <.input {c} type="email" autocomplete="email" />
    </.field>

A bare input needs a name for assistive technology: a `<.label for={id}>`, or
`aria-label` in the attributes.

Focus: a text field keeps `outline-none` and draws an inset 1.5 px ring in the
full-strength `--ring` colour, instead of shadcn's half-opacity 3 px ring,
which fails the 3:1 contrast WCAG asks of a focus indicator.

## API Reference

### `<.input>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `name` | `string` | `—` | The name the browser sends. With `field`, it comes from the field. |
| `value` | `any` | `—` | The current value. With `field`, it comes from the field. Ignored for `type="file"`. |
| `field` | `Phoenix.HTML.FormField` | `—` | A form field, such as `@form[:email]`. Gives id, name, value and `aria-invalid`. |
| `type` | `"text" \| "email" \| "password" \| "number" \| "search" \| "tel" \| "url" \| "date" \| "time" \| "datetime-local" \| "file"` | `"text"` |  |
| `variant` | `"outline" \| "filled" \| "underline"` | `"outline"` | The look of the box: `outline` has a border, `filled` a grey ground and `underline` one line below. The same names on every text field. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | `default` is `h-9` (36 px), `sm` is `h-8` and `lg` is `h-10`. |
| `disabled` | `boolean` | `false` |  |
| `class` | `any` | `nil` | Merged after the base classes, so the caller wins. |
| `rest` | `global` | `—` | Spread on the `input`: `placeholder`, `autocomplete`, `aria-*` (such as `aria-describedby`), `phx-*`. |

## Keyboard

Pattern: none

No keys of its own. The browser's text editing keys apply.
