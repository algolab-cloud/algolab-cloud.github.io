# Terminal

A command an assistant runs, with its output as it comes.

```elixir
defmodule MyAppWeb.TerminalDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.CodeBlock
  import MyAppWeb.Components.UI.Trace

  @lines [
    "==> shop",
    "Compiling 24 files (.ex)",
    "Generated shop app",
    "Running ExUnit with seed: 5120, max_cases: 8",
    "",
    "......................",
    "Finished in 0.3 seconds (0.2s async, 0.1s sync)",
    "22 tests, 0 failures"
  ]
  @last length(@lines)

  @impl true
  def mount(socket), do: {:ok, assign(socket, shown: @last)}

  @impl true
  def update(%{shown: shown}, socket), do: {:ok, go(socket, shown)}
  def update(assigns, socket), do: {:ok, assign(socket, assigns)}

  @impl true
  def handle_event("run", _params, %{assigns: %{shown: @last}} = socket),
    do: {:noreply, go(socket, 0)}

  def handle_event("run", _params, socket), do: {:noreply, socket}

  defp go(socket, shown) do
    if shown < @last, do: send_update_after(socket.assigns.myself, [shown: shown + 1], 450)
    assign(socket, :shown, shown)
  end

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns,
        done: assigns.shown == @last,
        output: @lines |> Enum.take(assigns.shown) |> Enum.join("\n")
      )

    ~H"""
    <div id={@id} class="flex min-h-88 w-full max-w-lg flex-col gap-4">
      <.trace>
        <.trace_step
          id={"#{@id}-run"}
          icon="terminal"
          status={if @done, do: "done", else: "running"}
          title={
            if @done,
              do: gettext("Ran %{command}", command: "mix test"),
              else: gettext("Running %{command}", command: "mix test")
          }
          duration={@done && "4 s"}
          open
        >
          <.code_block
            id={"#{@id}-output"}
            title="mix test"
            icon="terminal"
            code={@output}
            streaming={!@done}
            max_lines={8}
          />
        </.trace_step>
      </.trace>
      <.button
        variant="outline"
        size="sm"
        class="mt-auto self-start"
        phx-click="run"
        phx-target={@myself}
      >
        Run it again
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
<.trace>
  <.trace_step id="run" icon="terminal" status="running" title="Running mix test" open>
    <.code_block
      id="run-output"
      title="mix test"
      icon="terminal"
      code={@output}
      streaming={@running}
      max_lines={12}
    />
  </.trace_step>
</.trace>
```

Send the output in pieces, about ten times a second at most, and not at every line. Keep the last few hundred lines on the page.

Colours that a command writes come as codes. Remove them, or the codes are shown as text.

## Composition

```text
trace
└── trace_step
    └── code_block
```

## Accessibility

The output is not spoken as it comes. The title says whether the command runs, is done or failed.

## Examples

### A command that failed

Open from the start, because this is what people need to read.

```elixir
defmodule MyAppWeb.TerminalFailed do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.CodeBlock
  import MyAppWeb.Components.UI.Trace

  @output "** (Mix) The database for Shop.Repo couldn't be created: connection refused"

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :output, @output)

    ~H"""
    <div id={@id} class="w-full max-w-lg">
      <.trace>
        <.trace_step
          icon="terminal"
          title={gettext("Ran %{command}", command: "mix deps.get")}
        />
        <.trace_step
          id={"#{@id}-run"}
          icon="terminal"
          status="error"
          title={gettext("%{command} stopped with an error", command: "mix ecto.create")}
          open
        >
          <.code_block
            id={"#{@id}-output"}
            title="mix ecto.create"
            icon="terminal"
            code={@output}
            variant="destructive"
            wrap
          />
        </.trace_step>
      </.trace>
    </div>
    """
  end
end
```
