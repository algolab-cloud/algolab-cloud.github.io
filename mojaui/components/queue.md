# Queue

What an assistant still has to do and what is done, as two lists that fold.

```elixir
defmodule MyAppWeb.QueueDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Trace

  @impl true
  def mount(socket), do: {:ok, assign(socket, done: 2)}

  @impl true
  def handle_event("finish", _params, socket),
    do: {:noreply, update(socket, :done, &min(&1 + 1, length(items())))}

  def handle_event("reset", _params, socket), do: {:noreply, assign(socket, done: 2)}

  defp items do
    [
      {"Read the new price list", nil},
      {"Find the prices that changed", nil},
      {"Correct the shelf labels",
       "19 labels, all in the first two rows."},
      {"Tell the shop floor", nil},
      {"Check the tills",
       "Sell one item of each new price as a test."}
    ]
  end

  attr :id, :string, required: true
  attr :items, :list, required: true
  attr :status, :string, required: true

  defp entries(assigns) do
    ~H"""
    <.trace>
      <%= for {{title, note}, i} <- @items do %>
        <.trace_step :if={note} id={"#{@id}-#{i}"} title={title} status={@status}>{note}</.trace_step>
        <.trace_step :if={!note} title={title} status={@status} />
      <% end %>
    </.trace>
    """
  end

  @impl true
  def render(assigns) do
    {done, todo} = items() |> Enum.with_index() |> Enum.split(assigns.done)
    assigns = assign(assigns, finished: done, todo: todo)

    ~H"""
    <div id={@id} class="flex min-h-64 w-full max-w-md flex-col gap-4">
      <.trace label="The assistant's list">
        <.trace_step
          :if={@todo != []}
          id={"#{@id}-todo"}
          icon="scroll-text"
          status="pending"
          title="To do"
          duration={to_string(length(@todo))}
          open
        >
          <.entries id={"#{@id}-item"} items={@todo} status="pending" />
        </.trace_step>
        <.trace_step
          id={"#{@id}-done"}
          icon="list-checks"
          title="Done"
          duration={to_string(length(@finished))}
        >
          <.entries id={"#{@id}-item"} items={@finished} status="done" />
        </.trace_step>
      </.trace>
      <.button
        variant="outline"
        size="sm"
        class="mt-auto self-start"
        phx-click={if @todo == [], do: "reset", else: "finish"}
        phx-target={@myself}
      >
        {if @todo == [],
          do: "Start over",
          else: "Finish the next one"}
      </.button>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add trace button
```

## Usage

```heex
<.trace label="The assistant's list">
  <.trace_step id="todo" status="pending" title="To do" duration="2" open>
    <.trace>
      <.trace_step :for={item <- @todo} title={item} status="pending" />
    </.trace>
  </.trace_step>
  <.trace_step id="done" title="Done" duration="1">
    <.trace>
      <.trace_step :for={item <- @done} title={item} />
    </.trace>
  </.trace_step>
</.trace>
```

Give the lists an `id`. They then stay open or closed when an item moves from one to the other.

## Composition

```text
trace
└── trace_step (one for each list)
    └── trace
        └── trace_step (one for each item)
```

## Accessibility

The number of items is text beside the title, so it is read with it.
