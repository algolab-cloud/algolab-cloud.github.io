# Context

Shows how much of what an assistant can keep in mind is used.

```elixir
defmodule MyAppWeb.ContextDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Popover
  import MyAppWeb.Components.UI.Progress

  @limit 200_000

  @impl true
  def render(assigns) do
    parts = [
      {"Messages", 31_400},
      {"Files", 12_250},
      {"Instructions", 4_350}
    ]

    used = parts |> Enum.map(&elem(&1, 1)) |> Enum.sum()

    assigns =
      assign(assigns,
        parts: parts,
        used: used,
        limit: @limit,
        percent: round(used * 100 / @limit)
      )

    ~H"""
    <div id={@id}>
      <.popover id={"#{@id}-context"}>
        <.popover_trigger for={"#{@id}-context"} size="sm">
          {gettext("%{percent}% of the context", percent: @percent)}
        </.popover_trigger>
        <.popover_content for={"#{@id}-context"} class="grid w-64 gap-3">
          <.popover_header>
            <.popover_title for={"#{@id}-context"}>Context</.popover_title>
            <.popover_description for={"#{@id}-context"}>
              {gettext("%{used} of %{limit} tokens",
                used: number(@used),
                limit: number(@limit)
              )}
            </.popover_description>
          </.popover_header>
          <.progress value={@percent} label="Context used" />
          <dl class="grid gap-1.5 text-sm">
            <div :for={{name, tokens} <- @parts} class="flex justify-between gap-4">
              <dt class="text-muted-foreground">{name}</dt>
              <dd class="tabular-nums">{number(tokens)}</dd>
            </div>
          </dl>
        </.popover_content>
      </.popover>
    </div>
    """
  end

  defp number(n), do: n |> to_string() |> String.replace(~r/(?<=\d)(?=(\d{3})+$)/, ",")
end
```

## Installation

```bash
mix moja_ui.add popover progress
```

## Usage

```heex
<.popover id="context">
  <.popover_trigger for="context" size="sm">24% of the context</.popover_trigger>
  <.popover_content for="context" class="grid w-64 gap-3">
    <.popover_title for="context">Context</.popover_title>
    <.progress value={24} label="Context used" />
  </.popover_content>
</.popover>
```

Take the numbers from the answer of your model, not from a guess of your own. Show the price only when you know it.

## Composition

```text
popover
├── popover_trigger
└── popover_content
    ├── popover_header
    └── progress
```

## Accessibility

It opens by a press, so it works with a finger and with a keyboard. The percentage is in words on the button and not only in a drawing.

## Examples

### Nearly full

Near the limit, say so on the page and offer what helps, before an answer is cut off.

```elixir
defmodule MyAppWeb.ContextNearlyFull do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Progress

  @impl true
  def mount(socket), do: {:ok, assign(socket, percent: 94)}

  @impl true
  def handle_event("shorten", _params, socket), do: {:noreply, assign(socket, percent: 21)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-md gap-3 text-sm">
      <div class="flex items-center justify-between gap-4">
        <p role="status">
          {if @percent > 90,
            do:
              gettext("The conversation is nearly full: %{percent}%", percent: @percent),
            else: gettext("There is room again: %{percent}% is used", percent: @percent)}
        </p>
        <.button
          variant="outline"
          size="sm"
          disabled={@percent <= 90}
          phx-click="shorten"
          phx-target={@myself}
        >
          Shorten it
        </.button>
      </div>
      <.progress value={@percent} label="Context used" />
      <p class="text-muted-foreground">
        The assistant sums up the older messages. You can still read them all.
      </p>
    </div>
    """
  end
end
```
