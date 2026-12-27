# Tool

A call to a tool, from the moment it starts to its result or its failure.

```elixir
defmodule MyAppWeb.ToolDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.CodeBlock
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

  defp go(socket, step) do
    if step < @last, do: send_update_after(socket.assigns.myself, [step: step + 1], 1200)
    assign(socket, :step, step)
  end

  defp calls(step) do
    [
      %{
        command: "elixir --version",
        output: "Elixir 1.19.5 (compiled with Erlang/OTP 28)",
        end: "done"
      },
      %{command: "psql --version", output: "psql (PostgreSQL) 18.1", end: "done"},
      %{command: "node --version", output: "command not found: node", end: "error"}
    ]
    |> Enum.with_index(1)
    |> Enum.take(step)
    |> Enum.map(fn {call, n} ->
      Map.merge(call, %{n: n, status: if(n < step, do: call.end, else: "running")})
    end)
  end

  defp title("running", command), do: gettext("Running %{command}", command: command)
  defp title("done", command), do: gettext("Ran %{command}", command: command)

  defp title("error", command),
    do: gettext("%{command} stopped with an error", command: command)

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :calls, calls(assigns.step))

    ~H"""
    <div id={@id} class="flex min-h-88 w-full max-w-md flex-col gap-4">
      <.message align="end">
        <.message_content>
          <.bubble variant="muted">
            <.bubble_content>
              Is everything here that the project needs?
            </.bubble_content>
          </.bubble>
        </.message_content>
      </.message>
      <.trace label="What the assistant did">
        <%= for call <- @calls do %>
          <.trace_step
            :if={call.status == "running"}
            icon="terminal"
            title={title(call.status, call.command)}
            status="running"
          />
          <.trace_step
            :if={call.status != "running"}
            id={"#{@id}-call-#{call.n}"}
            icon="terminal"
            title={title(call.status, call.command)}
            status={call.status}
            open={call.status == "error"}
          >
            <.code_block id={"#{@id}-output-#{call.n}"} code={call.output} copy={false} />
          </.trace_step>
        <% end %>
      </.trace>
      <p :if={@step == 4} class="text-sm leading-relaxed">
        Elixir and the database are here. Node is missing, and only the pictures need it.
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
mix moja_ui.add trace code_block
```

## Usage

```heex
<.trace label="What the assistant did">
  <.trace_step id="call-1" icon="search" title="Searched the orders" duration="0.4 s">
    <.code_block id="call-1-result" code={@result} />
  </.trace_step>
  <.trace_step icon="globe" title="Reading the page" status="running" />
</.trace>
```

`icon` says what kind of tool it is. While the call runs, the turning circle takes its place.

Say in the title what was done, in words people use, and not the name of the function. Ask first with a [confirmation](/mojaui/components/confirmation/) when the call changes something.

## Composition

```text
trace
└── trace_step (one for each call)
    └── code_block
```

## Accessibility

With an `icon` the status is drawn no more, but still read. When a call fails, let the title say so.

## Examples

### Every state

The icon says what kind of call it is. How it stands is in the words, so say it in the title.

```elixir
defmodule MyAppWeb.ToolStates do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Trace

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.trace label="Tool calls">
        <.trace_step
          icon="search"
          title="Searched the orders"
          duration="0.8 s"
        />
        <.trace_step
          icon="globe"
          title="Could not open the page"
          status="error"
        />
        <.trace_step
          icon="mail"
          title="Refused: send an e-mail"
          status="skipped"
        />
        <.trace_step
          icon="file-text"
          title="Reading the contract"
          status="running"
        />
        <.trace_step title="Waits for your answer" status="pending" />
      </.trace>
    </div>
    """
  end
end
```

### What went in and what came out

For people who build with it: the call as it was sent, and its answer.

```elixir
defmodule MyAppWeb.ToolInputOutput do
  use MyAppWeb, :live_component

  # The colours in the preview come from this site's own highlighter. For
  # colours in your app, give code_block a `highlight` function.

  import MyAppWeb.Components.UI.CodeBlock
  import MyAppWeb.Components.UI.Trace

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.trace>
        <.trace_step
          id={"#{@id}-call"}
          icon="search"
          title="Looked up the weather"
          duration="0.4 s"
          open
        >
          <div class="grid gap-3">
            <.code_block
              id={"#{@id}-input"}
              title="What it was given"
              language="json"
              code={~s({"place": "Mbeya", "days": 1})}
            />
            <.code_block
              id={"#{@id}-output"}
              title="What it gave back"
              language="json"
              code={~s({\n  "rain_mm": 14,\n  "high": 21,\n  "low": 12\n})}
            />
          </div>
        </.trace_step>
      </.trace>
    </div>
    """
  end
end
```
