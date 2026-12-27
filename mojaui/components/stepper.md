# Stepper

The numbered steps of a longer task, across or down, showing what is done, where the person is and what needs attention.

```elixir
defmodule MyAppWeb.StepperBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Stepper

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, step: 2)}

  @impl true
  def handle_event("move", %{"by" => by}, socket) do
    {:noreply,
     assign(socket, step: (socket.assigns.step + String.to_integer(by)) |> max(1) |> min(6))}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-3xl gap-6">
      <.stepper id="stepper-basic" value={@step} label="New clinic visit">
        <:step label="Patient" />
        <:step label="Symptoms" />
        <:step label="Tests" />
        <:step label="Medicine" />
        <:step label="Payment" />
      </.stepper>
      <div class="flex gap-2">
        <.button variant="outline" phx-click="move" phx-value-by="-1" phx-target={@myself}>
          Back
        </.button>
        <.button phx-click="move" phx-value-by="1" phx-target={@myself}>
          Continue
        </.button>
      </div>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add stepper
```

## Usage

`value` says which step the person is on. The server owns it.

```heex
<.stepper label="New order" value="address">
  <:step value="items" label="Items" />
  <:step value="address" label="Address" />
  <:step value="pay" label="Payment" />
</.stepper>
```

## Composition

```text
stepper
└── step (value, label, description, optional, error, done, navigate, patch, href)
```

## Stepper, progress or tabs

A stepper shows the order of a task. `progress/1` shows an amount. `tabs/1` has no order.

## Examples

### Down the page

Steps down the page with a line of help each.

```elixir
defmodule MyAppWeb.StepperVertical do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Stepper

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.stepper
        id="stepper-vertical"
        orientation="vertical"
        value={3}
        label="Delivery"
      >
        <:step
          label="Order received"
          description="Monday, 09:12"
        />
        <:step
          label="Packed"
          description="Monday, 11:40"
        />
        <:step
          label="On the way"
          description="The rider has left the shop."
        />
        <:step label="Delivered" />
      </.stepper>
    </div>
    """
  end
end
```

### Steps that are links

Finished steps can be opened again.

```elixir
defmodule MyAppWeb.StepperLinks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Stepper

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns) |> assign_new(:step, fn -> "details" end)

    case assigns do
      %{params: %{"step" => step}} -> {:ok, assign(socket, :step, step)}
      _ -> {:ok, socket}
    end
  end

  defp step_name("time"), do: "Time"
  defp step_name("confirm"), do: "Confirm"
  defp step_name(_), do: "Details"

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-2xl gap-4">
      <.stepper id="stepper-links" value={@step} label="Booking">
        <:step value="details" label="Details" patch="?step=details" />
        <:step value="time" label="Time" patch="?step=time" />
        <:step value="confirm" label="Confirm" patch="?step=confirm" />
      </.stepper>
      <p id="stepper-links-step" class="text-sm text-muted-foreground">
        {gettext("Open step: %{step}", step: step_name(@step))}
      </p>
    </div>
    """
  end
end
```

### Errors and optional steps

A step that needs attention, and one that may be skipped.

```elixir
defmodule MyAppWeb.StepperStates do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Stepper

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-3xl">
      <.stepper id="stepper-states" value={3} label="Loan request">
        <:step label="Applicant" href="#applicant" />
        <:step
          label="Documents"
          description="A file is missing"
          error
          href="#documents"
        />
        <:step label="Guarantor" optional />
        <:step label="Review" />
      </.stepper>
    </div>
    """
  end
end
```

## About

Markup only, no JavaScript. One `:step` per step, in order:

    <.stepper value={@step} label="Set-up">
      <:step label="Account" patch="?step=1" />
      <:step label="Address" patch="?step=2" />
      <:step label="Notes" optional patch="?step=3" />
    </.stepper>

`value` is the current step: its number, counted from 1, or its `value`.
The steps before it are done and the steps after it are still to do. A
`value` past the last step means all of them are done. A step can also say
`done` itself, when the order is free, and `error`, when it needs attention.

A step with `navigate`, `patch` or `href` is a link; without one it is plain
text. A horizontal stepper on a narrow screen (below 640 px) becomes
"2 of 5" with the current step's name and a thin track; a vertical one stays
as it is.

## API Reference

### `<.stepper>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `label` | `string` | `nil` | The name of the list of steps. Defaults to the translated word for "Steps". |
| `value` | `any` | `1` | The current step: its number from 1, or the `value` of its `:step`. |
| `orientation` | `"horizontal" \| "vertical"` | `"horizontal"` | `horizontal` puts the steps across, `vertical` down. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `step` (Required) | `label`, `value`, `description`, `optional`, `error`, `done`, `navigate`, `patch`, `href` | One step. |

## Keyboard

Pattern: none

No keys of its own. `Tab` moves between the steps that are links and `Enter`
