# Sources

The pages an assistant used for an answer.

```elixir
defmodule MyAppWeb.SourcesDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Trace

  defp sources do
    [
      {"Planting calendar for the highlands", "planting"},
      {"Rain in March, ten years", "rain"},
      {"Maize seed and how deep to sow it", "seeds"}
    ]
  end

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :sources, sources())

    ~H"""
    <div id={@id} class="grid w-full max-w-md gap-4">
      <p class="text-sm leading-relaxed">
        Sow in the second week of March, when the rain has come for three days in a row. Put the seed 5 cm deep.
      </p>
      <.trace>
        <.trace_step
          id={"#{@id}-sources"}
          icon="globe"
          title="Used 3 sources"
          open
        >
          <ul class="grid gap-2">
            <li :for={{title, page} <- @sources}>
              <a
                href={"https://example.com/?page=" <> page}
                target="_blank"
                rel="noreferrer"
                class="inline-flex max-w-full items-center gap-1.5 rounded-sm hover:text-foreground hover:underline hover:underline-offset-4"
              >
                <span class="truncate">{title}</span>
                <span class="shrink-0 max-sm:sr-only">{"example.com"}</span>
                <.icon name="external-link" class="size-3.5" />
              </a>
            </li>
          </ul>
        </.trace_step>
      </.trace>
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
  <.trace_step id="sources" icon="globe" title="Used 2 sources">
    <ul class="grid gap-2">
      <li :for={source <- @sources}>
        <a href={source.url} class="hover:underline">{source.title}</a>
      </li>
    </ul>
  </.trace_step>
</.trace>
```

An address that comes from a model can be anything. Let through only those that begin with `https://`.

## Composition

```text
trace
└── trace_step
    └── links
```

## Accessibility

Use the title of the page as the text of the link, and say it when the link opens a new window.
