# Plan

The steps an assistant means to take, and how far it has come.

```elixir
defmodule MyAppWeb.PlanDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Trace

  @last 5

  @impl true
  def mount(socket), do: {:ok, assign(socket, step: 2, running: false)}

  @impl true
  def update(%{step: step}, socket), do: {:ok, go(socket, step)}
  def update(assigns, socket), do: {:ok, assign(socket, assigns)}

  @impl true
  def handle_event("start", _params, socket), do: {:noreply, go(socket, 1)}

  defp go(socket, step) do
    if step < @last, do: send_update_after(socket.assigns.myself, [step: step + 1], 1100)
    assign(socket, step: step, running: step < @last)
  end

  defp steps do
    [
      "Copy the customer list",
      "Join the customers that are in it twice",
      "Fill in the missing regions",
      "Send the new list to the team"
    ]
  end

  defp status(step, n, _running) when n < step, do: "done"
  defp status(step, step, true), do: "running"
  defp status(_step, _n, _running), do: "pending"

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-4">
      <.trace>
        <.trace_step
          id={"#{@id}-plan"}
          icon="route"
          status={if @step == 5, do: "done", else: "pending"}
          title="Plan: tidy the customer list"
          duration={gettext("%{done} of %{all}", done: @step - 1, all: 4)}
          open
        >
          <p class="mb-3">
            The old list stays as it is until the new one has been checked.
          </p>
          <.trace>
            <.trace_step
              :for={{title, n} <- Enum.with_index(steps(), 1)}
              title={title}
              status={status(@step, n, @running)}
            />
          </.trace>
        </.trace_step>
      </.trace>
      <.button
        variant="outline"
        size="sm"
        class="self-start"
        phx-click={!@running && "start"}
        phx-target={@myself}
        aria-disabled={@running && "true"}
      >
        Carry it out
      </.button>
      <p role="status" class="sr-only">
        {if @step == 5, do: "The plan is done."}
      </p>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add trace
```

## Usage

```heex
<.trace>
  <.trace_step id="plan" icon="route" status="pending" title="Plan" duration="1 of 3" open>
    <.trace>
      <.trace_step title="Copy the customer list" status="done" />
      <.trace_step title="Join the doubles" status="running" />
      <.trace_step title="Send it to the team" status="pending" />
    </.trace>
  </.trace_step>
</.trace>
```

Show the steps before the work begins, with a button to start it. `duration` can hold any short text, here how many steps are done.

## Composition

```text
trace
└── trace_step (the title)
    └── trace
        └── trace_step (one for each step)
```

## Accessibility

Each step says its status in words. Say in a `role="status"` when the whole plan is done, not at every step.
