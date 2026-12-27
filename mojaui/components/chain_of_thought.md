# Chain of Thought

One line that sums up what an assistant did, and opens to the steps behind it.

```elixir
defmodule MyAppWeb.ChainOfThoughtDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Message
  import MyAppWeb.Components.UI.Trace

  @last 4

  @impl true
  def mount(socket), do: {:ok, assign(socket, step: @last)}

  @impl true
  def update(%{step: step}, socket), do: {:ok, go(socket, step)}
  def update(assigns, socket), do: {:ok, assign(socket, assigns)}

  @impl true
  def handle_event("replay", _params, %{assigns: %{step: @last}} = socket),
    do: {:noreply, go(socket, 1)}

  def handle_event("replay", _params, socket), do: {:noreply, socket}

  # Your own assistant sends these; here a timer does.
  defp go(socket, step) do
    if step < @last, do: send_update_after(socket.assigns.myself, [step: step + 1], 1200)
    assign(socket, :step, step)
  end

  defp steps do
    [
      "Read 48 delivery notes",
      "Compared the routes of both vans",
      "Checked when the vans were loaded"
    ]
  end

  defp status(step, n) when n < step, do: "done"
  defp status(step, step), do: "running"
  defp status(_step, _n), do: "pending"

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex min-h-80 w-full max-w-md flex-col gap-4">
      <.message align="end">
        <.message_content>
          <.bubble variant="muted">
            <.bubble_content>
              Why are the Tuesday deliveries late?
            </.bubble_content>
          </.bubble>
        </.message_content>
      </.message>

      <.trace label="What the assistant did">
        <.trace_step
          id={"#{@id}-work"}
          status={if @step == 4, do: "done", else: "running"}
          title={
            if @step == 4,
              do: "Looked into it in 3 steps",
              else: "Looking into it"
          }
        >
          <.trace>
            <.trace_step
              :for={{title, n} <- Enum.with_index(steps(), 1)}
              title={title}
              status={status(@step, n)}
            />
          </.trace>
        </.trace_step>
      </.trace>

      <p :if={@step == 4} class="text-sm leading-relaxed">
        The second van waits an hour to be loaded, because both are packed by the same person. Pack it on Monday evening and the round starts on time.
      </p>
      <.button
        variant="outline"
        size="sm"
        class="mt-auto self-start"
        phx-click="replay"
        phx-target={@myself}
      >
        Play again
      </.button>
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
<.trace label="What the assistant did">
  <.trace_step id="work" title="Looked into it in 2 steps" status="done">
    <.trace>
      <.trace_step title="Read the delivery notes" />
      <.trace_step title="Compared the routes" />
    </.trace>
  </.trace_step>
</.trace>
```

The outer step holds the inner list. Give it an `id`, so that it stays as the person left it while steps are added.

Write the title in the present tense while it runs and in the past tense when it is done.

## Composition

```text
trace
└── trace_step (the summary)
    └── trace
        └── trace_step (one for each step)
```

## Accessibility

The summary is a button that opens and closes. New steps are not spoken: say that the answer is ready in a `role="status"`.

## Examples

### Open while it works

Start it open when people like to follow. A step that holds text opens too.

```elixir
defmodule MyAppWeb.ChainOfThoughtOpen do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Trace

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.trace label="What the assistant is doing">
        <.trace_step
          id={"#{@id}-work"}
          title="Planning the week's menu"
          status="running"
          open
        >
          <.trace>
            <.trace_step
              id={"#{@id}-stock"}
              title="Checked what is in the store room"
              duration="2 s"
            >
              Rice, beans and onions are enough for the week. Oil is not.
            </.trace_step>
            <.trace_step
              title="Looking at last week's sales"
              status="running"
            />
            <.trace_step title="Write the menu" status="pending" />
          </.trace>
        </.trace_step>
      </.trace>
    </div>
    """
  end
end
```
