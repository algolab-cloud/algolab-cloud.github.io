# Progress

A bar that shows how far a task has got, or that it is working when its length is not known.

```elixir
defmodule MyAppWeb.ProgressWithLabel do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Progress

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-2 p-6">
      <div class="flex items-center justify-between text-sm">
        <span class="font-medium" aria-hidden="true">Uploading photos</span>
        <span class="text-muted-foreground" aria-hidden="true">64%</span>
      </div>
      <.progress id={"#{@id}-bar"} value={64} label="Uploading photos" />
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add progress
```

## Usage

```heex
<.progress value={60} label="Uploading photos" />
```

Leave `value` out when you do not know how far the work is.

## Accessibility

The `label` names the bar. A percentage written beside it is for the eyes; hide it from screen readers so it is not read twice.

## Examples

### Values

Bars at several stages.

```elixir
defmodule MyAppWeb.ProgressValues do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Progress

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-6 p-6">
      <.progress id={"#{@id}-empty"} value={0} label="Not started" />
      <.progress id={"#{@id}-third"} value={33} label="A third done" />
      <.progress id={"#{@id}-most"} value={72} label="Nearly there" />
      <.progress id={"#{@id}-full"} value={100} label="Finished" />
      <.progress
        id={"#{@id}-max"}
        value={3}
        max={12}
        label="Three of twelve steps"
      />
    </div>
    """
  end
end
```

### Controlled by the server

Buttons change the value on the server and the bar follows.

```elixir
defmodule MyAppWeb.ProgressControlled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Progress

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:value, fn -> 40 end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-4">
      <.progress id={"#{@id}-bar"} value={@value} label="Packing the order" />
      <div class="flex items-center justify-between gap-2">
        <.button variant="outline" size="sm" phx-click="step" phx-value-by="-20" phx-target={@myself}>Back</.button>
        <span class="text-sm tabular-nums text-muted-foreground" role="status">{@value}%</span>
        <.button size="sm" phx-click="step" phx-value-by="20" phx-target={@myself}>Next</.button>
      </div>
    </div>
    """
  end

  @impl true
  def handle_event("step", %{"by" => by}, socket) do
    value = (socket.assigns.value + String.to_integer(by)) |> max(0) |> min(100)
    {:noreply, assign(socket, :value, value)}
  end
end
```

### Indeterminate

With no value the bar moves to show that work goes on.

```elixir
defmodule MyAppWeb.ProgressIndeterminate do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Progress

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md p-6">
      <.progress id={"#{@id}-bar"} value={nil} label="Preparing your report" />
    </div>
    """
  end
end
```

### Sizes and tones

Three heights, four colours, and bars that fill when they first show.

```elixir
defmodule MyAppWeb.ProgressTones do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Progress

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-sm gap-5">
      <.progress
        value={82}
        size="sm"
        animate
        label="Storage used"
        tone="neutral"
      />
      <.progress value={64} animate label="Uploading photos" />
      <.progress value={100} animate tone="success" label="Finished" />
      <.progress
        value={38}
        size="lg"
        animate
        tone="destructive"
        label="Upload stopped"
      />
    </div>
    """
  end
end
```

### Right to left

The bar fills from the right.

```elixir
defmodule MyAppWeb.ProgressRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Progress

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="grid w-full max-w-sm gap-2">
      <p class="text-sm">{"جارٍ الرفع"}</p>
      <.progress id={"#{@id}-bar"} value={66} label="جارٍ الرفع" />
    </div>
    """
  end
end
```

## About

Markup only, no JavaScript. It is a `role="progressbar"` with `aria-valuemin`,
`aria-valuemax` and `aria-valuenow`, on shadcn/ui new-york v4's track
(`h-2 rounded-full bg-primary/20`) and indicator (`bg-primary`).

    <.progress value={@percent} label="Uploading photos" />
    <.progress value={30} max={50} label="Steps done" />
    <.progress value={nil} label="Preparing the report" />

`label` is required, because a bar has no text of its own: it becomes the
`aria-label`. Rendering without it raises an `ArgumentError`. When the same
words are visible near the bar, repeat them in `label`.

`value` is a number from `0` to `max` (a larger value shows a full bar, a
smaller one an empty bar, and `aria-valuenow` is clamped the same way). With
`value={nil}` the task has started but its length is not known: the bar is
*indeterminate*, `aria-valuenow` is left out, as ARIA asks, and the indicator
travels. It stops under `prefers-reduced-motion`, and the indicator stays
as a static segment.

The indicator is as wide as the value, from the start edge, so it fills from
the right in `dir="rtl"`. shadcn moves a full-width indicator with
`translateX`; a width keeps the same look and needs no `rtl:` rule.

## API Reference

### `<.progress>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `value` | `any` | `0` | A number from 0 to `max`, or `nil` for an indeterminate bar. |
| `max` | `any` | `100` | The value at which the bar is full. Above 0. |
| `label` | `string` | `nil` | The accessible name (`aria-label`). Required: a bar has no text of its own. |
| `size` | `"sm" \| "default" \| "lg"` | `"default"` | The height: `sm` is 4 px, `default` 8 px and `lg` 12 px. |
| `tone` | `"primary" \| "neutral" \| "success" \| "destructive"` | `"primary"` | The colour of the bar and its track. |
| `animate` | `boolean` | `false` | The bar fills from nothing when it first shows. A later change always moves. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the track: `id`, `aria-describedby`, `aria-valuetext`. |

## Keyboard

Pattern: none

No keys of its own. It is not focusable. A screen reader reads the label and
