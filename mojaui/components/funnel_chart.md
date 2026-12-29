# Funnel Chart

A funnel of stages that taper into each other, drawn on the server, with a hidden table for screen readers.

```elixir
defmodule MyAppWeb.FunnelChartBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FunnelChart

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <.funnel_chart
        id={"#{@id}-chart"}
        label="Bills from issued to paid"
        stages={[
          %{label: "Issued", value: 1200},
          %{label: "Opened", value: 960},
          %{label: "Promised", value: 610},
          %{label: "Paid in full", value: 540}
        ]}
      />
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add funnel_chart
```

## Usage

```heex
<.funnel_chart
  id="signups"
  label="Sign ups"
  stages={[%{label: "Visited", value: 800}, %{label: "Finished", value: 260}]}
/>
```

Stages are drawn in the order given.

A number is never cut: where the stages are too narrow for their values and names, as on a phone, these stand in a list under the drawing. `class` sets the height of the drawing, `h-72` for example.

## Accessibility

Values are written as text, so the figures do not depend on the drawing.

## Examples

### Stage colours and text values

Stage colours and values written as text.

```elixir
defmodule MyAppWeb.FunnelChartColors do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FunnelChart

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <.funnel_chart
        id={"#{@id}-chart"}
        class="h-40"
        label="Calls by outcome"
        stages={[
          %{label: "Calls", value: 800, display_value: "800"},
          %{label: "Answered", value: 720, color: "chart-2"},
          %{label: "Resolved", value: 500, color: "chart-3"}
        ]}
      />
    </div>
    """
  end
end
```

### Large numbers

Where the stages are too narrow for their numbers, the numbers stand in a list under the drawing.

```elixir
defmodule MyAppWeb.FunnelChartLargeNumbers do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FunnelChart

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full items-start gap-8 p-6 md:grid-cols-[2fr_1fr]">
      <.funnel_chart
        :for={part <- ["wide", "narrow"]}
        id={"#{@id}-#{part}"}
        label="Money from billed to received"
        stages={[
          %{label: "Billed", value: 1_248_500_000, color: "chart-1"},
          %{label: "Due by now", value: 934_200_000, color: "chart-2"},
          %{label: "Promised", value: 611_750_000, color: "chart-3"},
          %{label: "Received", value: 548_900_000, color: "chart-4"}
        ]}
      />
    </div>
    """
  end
end
```

### Right to left

The labels start on the right.

```elixir
defmodule MyAppWeb.FunnelChartRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FunnelChart

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-xl p-6">
      <.funnel_chart
        id="funnel-rtl"
        label="Sign ups"
        stages={[
          %{label: "Visited", value: 800},
          %{label: "Started", value: 420},
          %{label: "Finished", value: 260}
        ]}
      />
    </div>
    """
  end
end
```

## About

Markup only, no JavaScript. Each stage is a segment that tapers from its own
share of the first stage to the next stage's, drawn as `layers` nested shapes,
faint and wide outside, solid inside. Segments sit side by side with a thin
divider between them, and every stage shows its value, its share of the first
stage and its name.

    <.funnel_chart
      id="collection-funnel"
      label="From bills issued to paid"
      stages={[
        %{label: "Issued", value: 120},
        %{label: "Opened", value: 96},
        %{label: "Paid", value: 90, color: "chart-3"}
      ]}
    />

A stage is a map with `:label` and `:value`, and optionally `:display_value`
(the value as text) and `:color` (`"chart-1"` to `"chart-5"`). The funnel
is read as a share of its first stage, so a first stage of zero or an empty
list draws nothing: show an empty state instead. A later stage that is `nil`
shows a dash. A stage larger than the first keeps its true share and is drawn
at full height.

### Narrow boxes

A number is never cut. The server works out how wide the stages must be for
their longest value and name, and a container query compares that with the box:
where the stages are too narrow, on a phone for example, the texts leave the
drawing and stand in a list under it. The list adds to the height, so `class`
sets the height of the drawing alone.

### Screen readers

The drawing is a single image to a screen reader (`label`, which falls back
to "Funnel chart"), and a visually hidden table lists each stage with its
value and share, so nothing depends on the shape. The shapes are stretched to
the box with `preserveAspectRatio="none"`; give it a height with `class`.

## API Reference

### `<.funnel_chart>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` |  |
| `stages` (Required) | `list` | `—` | Maps of `:label` and `:value`, and optionally `:display_value` and `:color`. |
| `layers` | `integer` | `3` | How many nested shapes make one stage. |
| `gap` | `integer` | `4` | Pixels between stages. |
| `label` | `string` | `nil` | The chart's name. Defaults to "Funnel chart". |
| `animate` | `boolean` | `false` | The funnel is drawn from its first stage when it first shows. |
| `class` | `any` | `nil` | Classes for the drawing, such as its height. |
| `rest` | `global` | `—` |  |

## Keyboard

Pattern: none

No keys of its own. Nothing here is focusable.
