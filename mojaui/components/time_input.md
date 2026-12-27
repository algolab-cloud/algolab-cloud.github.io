# Time Input

A time typed by its parts, on a 24 or 12 hour clock, with a minute step, a lowest and a highest time.

```elixir
defmodule MyAppWeb.TimeInputBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.TimeInput

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xs gap-6">
      <div class="grid gap-2">
        <.label id={"#{@id}-start-label"} for={"#{@id}-start"}>
          Start time
        </.label>
        <.time_input id={"#{@id}-start"} name="start" value="09:30" />
      </div>
      <div class="grid gap-2">
        <.label id={"#{@id}-end-label"} for={"#{@id}-end"}>
          End time
        </.label>
        <.time_input id={"#{@id}-end"} name="end" />
      </div>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add time_input
```

## Usage

```heex
<.time_input id="opens" name="opens" value="08:00" label="Opening time" />
```

The form receives the time as `HH:MM` on a 24-hour clock, also when `hour_cycle="12"` shows AM and PM.

## Examples

### 12 hour clock

With AM and PM.

```elixir
defmodule MyAppWeb.TimeInputTwelveHour do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.TimeInput

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xs gap-2">
      <.label id={"#{@id}-call-label"} for={"#{@id}-call"}>
        Call me at
      </.label>
      <.time_input id={"#{@id}-call"} name="call_at" value="16:45" hour_cycle="12" />
      <p class="text-sm text-muted-foreground">
        Type the digits, then A or P.
      </p>
    </div>
    """
  end
end
```

### Opening hours and steps

Only times inside the opening hours are accepted.

```elixir
defmodule MyAppWeb.TimeInputBounds do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.TimeInput

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-xs gap-2">
      <.label id={"#{@id}-visit-label"} for={"#{@id}-visit"}>
        Visit time
      </.label>
      <.time_input id={"#{@id}-visit"} name="visit" min="08:00" max="17:00" minute_step={15} />
      <p class="text-sm text-muted-foreground">
        From 08:00 to 17:00, every 15 minutes.
      </p>
    </div>
    """
  end
end
```

### In a form

In a form checked by the server.

```elixir
defmodule MyAppWeb.TimeInputForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.TimeInput

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:form, fn -> to_form(%{"at" => ""}, as: "booking") end)
     |> assign_new(:saved, fn -> nil end)}
  end

  @impl true
  def handle_event("validate", %{"booking" => params}, socket) do
    {:noreply, assign(socket, form: to_form(params, as: "booking", errors: errors(params)))}
  end

  def handle_event("save", %{"booking" => params}, socket) do
    # A submit counts the field as used, so its error shows.
    params = Map.reject(params, fn {key, _} -> String.starts_with?(key, "_unused_") end)

    case errors(params) do
      [] ->
        {:noreply, assign(socket, saved: params["at"], form: to_form(params, as: "booking"))}

      errors ->
        {:noreply,
         assign(socket, saved: nil, form: to_form(params, as: "booking", errors: errors))}
    end
  end

  defp errors(%{"at" => ""}), do: [at: {"can't be blank", []}]
  defp errors(_params), do: []

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs">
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
          field={@form[:at]}
          label="Pick-up time"
          description="When we should collect the parcel."
        >
          <.time_input {c} />
        </.field>
        <.button type="submit" class="w-fit">Save</.button>
        <p :if={@saved} id={"#{@id}-saved"} role="status" class="text-sm font-medium">
          Saved: <span dir="ltr">{@saved}</span>
        </p>
      </.form>
    </div>
    """
  end
end
```

### Value set by the server

The server sets the time.

```elixir
defmodule MyAppWeb.TimeInputServerValue do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.TimeInput

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, value: nil, changes: 0)}

  @impl true
  def handle_event("set", %{"to" => value}, socket) do
    {:noreply, assign(socket, :value, if(value == "", do: nil, else: value))}
  end

  # phx-change on the form: the person's typing.
  def handle_event("changed", %{"time" => value}, socket) do
    {:noreply, assign(socket, value: value, changes: socket.assigns.changes + 1)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-xs flex-col gap-4">
      <form id={"#{@id}-form"} phx-change="changed" phx-target={@myself} class="grid gap-2">
        <.label id={"#{@id}-time-label"} for={"#{@id}-time"}>
          Meeting time
        </.label>
        <.time_input id={"#{@id}-time"} name="time" value={@value} />
      </form>
      <div class="flex flex-wrap gap-2">
        <.button
          variant="outline"
          size="sm"
          id={"#{@id}-set"}
          phx-click="set"
          phx-value-to="14:30"
          phx-target={@myself}
        >
          Set to 14:30
        </.button>
        <.button
          variant="outline"
          size="sm"
          id={"#{@id}-clear"}
          phx-click="set"
          phx-value-to=""
          phx-target={@myself}
        >
          Clear
        </.button>
      </div>
      <p class="text-sm text-muted-foreground">
        Value on the server:
        <span id={"#{@id}-value"} dir="ltr" class="font-medium text-foreground">{@value}</span>
        <span id={"#{@id}-changes"} class="sr-only">{@changes}</span>
        <span id={"#{@id}-tick"} class="sr-only">{@tick}</span>
      </p>
    </div>
    """
  end
end
```

## About

Markup plus a colocated hook (`.Segments`), no UI SDK. Each part is a small
text field that reads as an APG spin button, and the parts sit in one box like
`input`'s: `h-9`, `rounded-md`, a 1 px border.

    <.field :let={c} field={@form[:opens_at]} label="Opens at">
      <.time_input {c} min="08:00" max="18:00" minute_step={15} />
    </.field>

`hour_cycle="24"` (the default) or `"12"` chooses the clock. The value is
always the 24 hour `"HH:MM"`, whatever the clock. `value`, `min` and `max`
take that text or a `Time`.

### What the server receives

The value is carried by an `<input hidden>` with the field's name, so
`phx-change` and submit receive it, and `Phoenix.LiveViewTest`'s `form/3` can
set it. A time that is unfinished, or earlier than `min` or later than `max`,
is sent as `""`. The control then says what is wrong under the box and marks
itself invalid for the browser, so the form is not submitted with it.

`minute_step` is the step of the minute's arrow keys; a typed minute that is
not on a step moves to the nearest one when the minute is left.

### Names

The box is a group named by `"<id>-label"` (the label `<.field>` renders, or
the `label` attribute, which is rendered visually hidden). The first part has
the `id` you give, so a `<label for>` focuses it. Each part is named "Hour",
"Minute" or "AM or PM".

### The server owns the value

`value` reaches the page through `data-moja-value` and is written into the
parts without an event, so there is no echo. The parts are otherwise left
alone by patches, so what a person typed stays.

## API Reference

### `<.time_input>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | The id of the first part, so a `<label for>` focuses it. Required unless `field` is given. |
| `field` | `Phoenix.HTML.FormField` | `nil` | A form field (`@form[:opens_at]`): gives the id, name, value and errors. |
| `name` | `string` | `nil` | The name the value is sent under. |
| `value` | `any` | `nil` | The time: `"14:30"` or a `Time`; `nil` for none. |
| `hour_cycle` | `"24" \| "12"` | `"24"` | The clock the parts show. |
| `minute_step` | `integer` | `1` | Minutes one arrow press moves, from 1 to 30. A typed minute rounds to it. |
| `min` | `any` | `nil` | The earliest time, `"HH:MM"` or a `Time`. |
| `max` | `any` | `nil` | The latest time, `"HH:MM"` or a `Time`. |
| `size` | `"default" \| "sm"` | `"default"` |  |
| `disabled` | `boolean` | `false` |  |
| `required` | `boolean` | `false` |  |
| `label` | `string` | `nil` | The group's name when no `<.field>` or visible label names it. Not shown. |
| `class` | `any` | `nil` | Merged into the classes of the box. |
| `rest` | `global` | `—` | Spread on the wrapper, except `aria-describedby` and `aria-invalid`. |

### `<.segments>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` |  |
| `kind` (Required) | `string` | `—` |  |
| `name` | `string` | `nil` |  |
| `value` | `string` | `nil` |  |
| `parts` (Required) | `list` | `—` |  |
| `min` | `string` | `nil` |  |
| `max` | `string` | `nil` |  |
| `step` | `integer` | `1` |  |
| `cycle` | `string` | `nil` |  |
| `periods` | `list` | `[]` |  |
| `messages` (Required) | `map` | `—` |  |
| `size` | `string` | `"default"` |  |
| `disabled` | `boolean` | `false` |  |
| `required` | `boolean` | `false` |  |
| `label` | `string` | `nil` |  |
| `class` | `any` | `nil` |  |
| `rest` | `map` | `%{}` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `addon` |  |  |

## Keyboard

Pattern: Spin Button

| Key | Action |
| --- | --- |
| `ArrowUp`, `ArrowDown` | Raises or lowers the part by one step, going round at the end |
| `ArrowLeft`, `ArrowRight` | Moves to the previous or the next part |
| `Home`, `End` | Sets the part to its lowest or highest value |
| `0` to `9` | Types the part, and moves on when it is complete |
| `A`, `P` | On a 12 hour clock: AM or PM |
| `:` | Moves to the next part |
| `Backspace` | Removes the last digit; in an empty part, moves to the previous one |
| `Delete` | Empties the part |
| `Tab` | Moves to the next part, then on |
