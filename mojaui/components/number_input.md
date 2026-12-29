# Number Input

A number field with a button to step down and one to step up, bounded by min and max, with the arrow and page keys.

```elixir
defmodule MyAppWeb.NumberInputBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.NumberInput

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-quantity"}>Quantity</.label>
        <.number_input id={"#{@id}-quantity"} name="quantity" value={1} />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-name"}>Name</.label>
        <.input id={"#{@id}-name"} name="name" placeholder="Your name" />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-small"}>Small</.label>
        <.number_input id={"#{@id}-small"} name="small" size="sm" value={3} />
      </div>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add number_input
```

## Usage

```heex
<.label for="quantity">Quantity</.label>
<.number_input id="quantity" name="quantity" value={1} min={1} max={10} />
```

## Accessibility

The step buttons have their own names, which you can change with `decrease_label` and `increase_label`. Use a plain `input/1` for codes and phone numbers: they are not quantities.

## Examples

### Minimum and maximum

The buttons stop at the lowest and highest value.

```elixir
defmodule MyAppWeb.NumberInputMinMax do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.NumberInput

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-guests"}>Guests</.label>
        <.number_input id={"#{@id}-guests"} name="guests" value={5} min={0} max={10} step={1} />
        <p class="text-sm text-muted-foreground">From 0 to 10.</p>
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-rooms"}>Rooms</.label>
        <.number_input id={"#{@id}-rooms"} name="rooms" value={1} min={1} max={3} />
        <p class="text-sm text-muted-foreground">From 1 to 3.</p>
      </div>
    </div>
    """
  end
end
```

### Decimal step

A step smaller than one for weights and prices.

```elixir
defmodule MyAppWeb.NumberInputDecimal do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.NumberInput

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-2">
      <.label for={"#{@id}-rating"}>Rating</.label>
      <.number_input id={"#{@id}-rating"} name="rating" value={2.5} min={0} max={5} step={0.5} />
      <p class="text-sm text-muted-foreground">
        Steps of 0.5, from 0 to 5.
      </p>
    </div>
    """
  end
end
```

### In a form

The server validates the number on submit.

```elixir
defmodule MyAppWeb.NumberInputForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.NumberInput

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{"quantity" => "2"}, as: "order") end)
     |> assign_new(:ordered, fn -> nil end)}
  end

  @impl true
  def handle_event("validate", %{"order" => params}, socket) do
    {:noreply, assign(socket, form: to_form(params, as: "order", errors: errors(params)))}
  end

  def handle_event("save", %{"order" => params}, socket) do
    # A submit counts the field as used, so its error shows.
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)

    case errors(params) do
      [] ->
        {:noreply,
         assign(socket, ordered: params["quantity"], form: to_form(params, as: "order"))}

      errors ->
        {:noreply,
         assign(socket, ordered: nil, form: to_form(params, as: "order", errors: errors))}
    end
  end

  defp errors(%{"quantity" => ""}), do: [quantity: {"can't be blank", []}]
  defp errors(_params), do: []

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
        class="grid gap-6"
      >
        <.field
          :let={c}
          field={@form[:quantity]}
          label="Quantity"
          description="How many to order, 1 to 10."
        >
          <.number_input {c} min={1} max={10} />
        </.field>
        <.button type="submit" class="w-fit">Order</.button>
        <p :if={@ordered} id={"#{@id}-ordered"} role="status" class="text-sm font-medium">
          Ordered: {@ordered}
        </p>
      </.form>
    </div>
    """
  end
end
```

### Value set by the server

The server can set the value and the input follows.

```elixir
defmodule MyAppWeb.NumberInputServerValue do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.NumberInput

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, value: nil, changes: 0)}

  @impl true
  def handle_event("set", %{"number" => number}, socket) do
    {:noreply, assign(socket, :value, if(number == "", do: nil, else: number))}
  end

  # phx-change on the form: the person's typing and stepping.
  def handle_event("changed", %{"quantity" => value}, socket) do
    {:noreply, assign(socket, value: value, changes: socket.assigns.changes + 1)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col gap-4">
      <form id={"#{@id}-form"} phx-change="changed" phx-target={@myself} class="grid gap-2">
        <.label for={"#{@id}-quantity"}>Quantity</.label>
        <.number_input
          id={"#{@id}-quantity"}
          name="quantity"
          value={@value}
          min={0}
          max={10}
          class="max-w-xs"
        />
      </form>
      <div class="flex flex-wrap gap-2">
        <.button
          variant="outline"
          size="sm"
          id={"#{@id}-set"}
          phx-click="set"
          phx-value-number="7"
          phx-target={@myself}
        >
          Set to 7
        </.button>
        <.button
          variant="outline"
          size="sm"
          id={"#{@id}-clear"}
          phx-click="set"
          phx-value-number=""
          phx-target={@myself}
        >
          Clear
        </.button>
      </div>
      <p class="text-sm text-muted-foreground">
        Value on the server:
        <span id={"#{@id}-value"} class="font-medium text-foreground">{@value}</span>
        <span id={"#{@id}-changes"} class="sr-only">{@changes}</span>
        <span id={"#{@id}-tick"} class="sr-only">{@tick}</span>
      </p>
    </div>
    """
  end
end
```

### Buttons and movement

Both buttons at the end, or none, and a number that moves as it is stepped.

```elixir
defmodule MyAppWeb.NumberInputControls do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.NumberInput

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-6">
      <div class="grid gap-2">
        <.label for={"#{@id}-split"}>One at each end</.label>
        <.number_input id={"#{@id}-split"} name="split" value={2} animate />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-end"}>Both at the end</.label>
        <.number_input
          id={"#{@id}-end"}
          name="end"
          value={12}
          min={0}
          controls="end"
          variant="filled"
          animate
        />
      </div>
      <div class="grid gap-2">
        <.label for={"#{@id}-none"}>No buttons</.label>
        <.number_input
          id={"#{@id}-none"}
          name="none"
          value={5}
          controls="none"
          variant="underline"
        />
      </div>
    </div>
    """
  end
end
```

## About

Markup plus a colocated hook (`.NumberInput`), no UI SDK. It follows the APG
Spin Button pattern. The whole control is the box of `input`: `h-9`,
`rounded-md`, a 1 px border, so it lines up with an input and a select trigger
in one column. `size="sm"` gives `h-8`.

    <.field :let={c} field={@form[:quantity]} label="Quantity">
      <.number_input {c} min={1} max={10} />
    </.field>

`variant` is the look of the box: `outline` (a border, the default), `filled` (a
grey ground) or `underline` (one line below). `size` is `sm`, `default` or `lg`.
The names are the same on `input`, `textarea`, `native_select`, `number_input`,
`password_input` and `phone_input`, so the fields of one form can match.

### Why a text field

The field is `type="text"` with `inputmode="decimal"` and `role="spinbutton"`,
not `type="number"`. A number field draws its own spinner and changes its value
on a mouse wheel, takes letters in Firefox, shows the value in the browser's
locale, and returns an empty value while a person is part way through typing
`1.`. This one keeps the typed text as typed, lets only the characters of a
number in, sends the value with a `.` as the decimal mark, and does its own
stepping, so a step of `0.1` never shows `0.30000000000000004`. A phone still
shows a decimal keypad. The `min`, `max` and `step` are exposed to assistive
technology as `aria-valuemin`, `aria-valuemax` and `aria-valuenow`.

### Stepping

`min` and `max` bound the value; a step that would pass one stops at it, and
the button that cannot go further is disabled. `step` (default `1`) is the
size of one step; `PageUp` and `PageDown` take ten. A value typed by hand is
kept while the person types, and on leaving the field it is held to `min`
and `max`. An empty field steps from `0`.

Holding a button repeats the step after a short pause.

The value reaches the server as any text field's does: a `phx-change` on the
form receives it after every step. The buttons are not in the tab order (the
keys do the same), and are named by `decrease_label` and `increase_label`.

`controls` is where the buttons are: `split` puts one at each end, `end` puts both at
the end and the number at the start, and `none` leaves them out, for a narrow column
where the keys are enough. `animate` lets the number move up or down a little when
it is stepped, so the direction shows.

### The server owns the value

`value` (or the form field's value) reaches the page through
`data-moja-value` and is written to the input without an event, so there is
no echo. After a patch the text the person has typed stays; it is replaced
only when the server's value has changed since the last patch.

The input has no visible text of its own. Name it with a `<.label for={id}>`
or `<.field>`. Errors from `field` show only once the input has been used.

## API Reference

### `<.number_input>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | The input's id, so a `<label for>` names it. Required unless `field` is given. The hook's element is `"#{id}-root"`. |
| `name` | `string` | `—` | The name the number is sent under. With `field`, it comes from it. |
| `value` | `any` | `—` | The number the server holds: a number, a `Decimal` or text. With `field`, from it. |
| `field` | `Phoenix.HTML.FormField` | `—` | A form field, such as `@form[:quantity]`. Gives id, name, value and `aria-invalid`. |
| `min` | `any` | `nil` | The lowest value. A number, or `nil` for none. |
| `max` | `any` | `nil` | The highest value. A number, or `nil` for none. |
| `step` | `any` | `1` | The size of one step. `PageUp` and `PageDown` take ten. |
| `variant` | `"outline" \| "filled" \| "underline"` | `"outline"` | The look of the box: `outline` has a border, `filled` a grey ground and `underline` one line below. The same names on every text field. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | `default` is `h-9` (36 px), `sm` is `h-8` and `lg` is `h-10`. |
| `controls` | `"split" \| "end" \| "none"` | `"split"` | The buttons: one at each end, both at the end, or none. |
| `animate` | `boolean` | `false` | The number moves a little up or down when it is stepped. |
| `disabled` | `boolean` | `false` |  |
| `decrease_label` | `string` | `nil` | The name of the lower button. Defaults to the translated "Decrease". |
| `increase_label` | `string` | `nil` | The name of the raise button. Defaults to the translated "Increase". |
| `class` | `any` | `nil` | Merged into the classes of the box, so the caller wins. |
| `rest` | `global` | `—` | Spread on the `input`: `placeholder`, `aria-*` (such as `aria-describedby`), `phx-*`. |

## Keyboard

Pattern: Spin Button

| Key | Action |
| --- | --- |
| `ArrowUp` | Raises the value by one step |
| `ArrowDown` | Lowers the value by one step |
| `PageUp` | Raises the value by ten steps |
| `PageDown` | Lowers the value by ten steps |
| `Home` | Sets the value to `min`, when there is one |
| `End` | Sets the value to `max`, when there is one |
