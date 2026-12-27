# Confirmation

Asks a person to allow or refuse something before an assistant does it.

```elixir
defmodule MyAppWeb.ConfirmationDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Item
  import MyAppWeb.Components.UI.Trace

  @impl true
  def mount(socket), do: {:ok, assign(socket, answer: nil)}

  @impl true
  def handle_event("answer", %{"answer" => answer}, socket) when answer in ~w(yes no),
    do: {:noreply, assign(socket, answer: answer)}

  def handle_event("again", _params, socket), do: {:noreply, assign(socket, answer: nil)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex min-h-44 w-full max-w-lg flex-col justify-center gap-4">
      <.item :if={!@answer} variant="outline" size="sm" role="group" aria-labelledby={"#{@id}-what"}>
        <.item_media variant="icon"><.icon name="mail" /></.item_media>
        <.item_content class="basis-52">
          <.item_title id={"#{@id}-what"}>
            Send 14 reminders by e-mail?
          </.item_title>
          <.item_description>
            To customers with an invoice older than 30 days.
          </.item_description>
        </.item_content>
        <.item_actions class="ms-auto">
          <.button
            variant="outline"
            size="sm"
            phx-click="answer"
            phx-value-answer="no"
            phx-target={@myself}
          >
            Refuse
          </.button>
          <.button size="sm" phx-click="answer" phx-value-answer="yes" phx-target={@myself}>
            Allow
          </.button>
        </.item_actions>
      </.item>

      <div
        :if={@answer}
        id={"#{@id}-answer"}
        tabindex="-1"
        phx-mounted={JS.focus()}
        class="w-fit rounded-md"
      >
        <.trace>
          <.trace_step
            icon="mail"
            status={if @answer == "yes", do: "done", else: "skipped"}
            title={
              if @answer == "yes",
                do: "Sent 14 reminders",
                else: "Refused: nothing was sent"
            }
          />
        </.trace>
      </div>
      <.button
        :if={@answer}
        variant="ghost"
        size="sm"
        class="self-start"
        phx-click="again"
        phx-target={@myself}
      >
        Ask again
      </.button>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add item button trace
```

## Usage

```heex
<.item variant="outline" size="sm" role="group" aria-labelledby="ask-title">
  <.item_content>
    <.item_title id="ask-title">Send 14 reminders by e-mail?</.item_title>
    <.item_description>To customers with an old invoice.</.item_description>
  </.item_content>
  <.item_actions>
    <.button variant="outline" size="sm" phx-click="answer" phx-value-answer="no">Refuse</.button>
    <.button size="sm" phx-click="answer" phx-value-answer="yes">Allow</.button>
  </.item_actions>
</.item>
```

Ask on the server and wait there: the assistant must not go on until the answer has arrived. Check who answers, as with any other event.

After the answer, show a `trace_step` in the same place. Use the status `skipped` for what was refused.

## Composition

```text
item
├── item_media
├── item_content
│   ├── item_title
│   └── item_description
└── item_actions
    └── button
trace_step (after the answer)
```

## Accessibility

The question names the group, so the buttons are read with it. When the buttons disappear, move the focus to the result, as the example does.

## Examples

### With what will run

Show the exact command, not a summary of it. The choice to stop asking is for this conversation only.

```elixir
defmodule MyAppWeb.ConfirmationDetails do
  use MyAppWeb, :live_component

  # The colours in the preview come from this site's own highlighter. For
  # colours in your app, give code_block a `highlight` function.

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.CodeBlock
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Item
  import MyAppWeb.Components.UI.Label

  @impl true
  def mount(socket), do: {:ok, assign(socket, said: nil)}

  @impl true
  def handle_event("answer", %{"answer" => "yes"} = params, socket) do
    said =
      if params["always"] == "true",
        do: "Allowed, and it will not ask again here.",
        else: "Allowed this once."

    {:noreply, assign(socket, said: said)}
  end

  def handle_event("answer", _params, socket),
    do: {:noreply, assign(socket, said: "Refused. Nothing ran.")}

  @impl true
  def render(assigns) do
    ~H"""
    <form id={@id} phx-submit="answer" phx-target={@myself} class="w-full max-w-lg space-y-3">
      <.item variant="outline" size="sm" role="group" aria-labelledby={"#{@id}-what"}>
        <.item_media variant="icon"><.icon name="terminal" /></.item_media>
        <.item_content>
          <.item_title id={"#{@id}-what"}>
            Run this command?
          </.item_title>
          <.item_description>
            It removes the old exports, 214 files.
          </.item_description>
        </.item_content>
        <.item_footer class="flex-col items-stretch gap-3">
          <.code_block
            id={"#{@id}-command"}
            code="rm -r exports/2024"
            language="bash"
            copy={false}
          />
          <div class="flex flex-wrap items-center gap-2">
            <.checkbox id={"#{@id}-always"} name="always" />
            <.label for={"#{@id}-always"} class="me-auto font-normal">
              Do not ask again for this command
            </.label>
            <div class="ms-auto flex gap-2">
              <.button type="submit" name="answer" value="no" variant="outline" size="sm">
                Refuse
              </.button>
              <.button type="submit" name="answer" value="yes" variant="destructive" size="sm">
                Run it
              </.button>
            </div>
          </div>
        </.item_footer>
      </.item>
      <p role="status" class="min-h-5 text-sm text-muted-foreground">{@said}</p>
    </form>
    """
  end
end
```
