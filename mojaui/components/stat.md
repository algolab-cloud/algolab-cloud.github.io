# Stat

A figure with a label, a change, a note and a small inline graph, open by default and framed on request.

```elixir
defmodule MyAppWeb.StatOpen do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Stat

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <.stat_band id={"#{@id}-band"} cols={4}>
        <.stat
          id={"#{@id}-calls"}
          label="Calls today"
          value="128"
          delta="12%"
          delta_dir="up"
          spark={[12, 18, 15, 22, 30, 28, 34]}
          spark_label="Calls, last seven days"
          note="Answered by the line"
        />
        <.stat
          id={"#{@id}-missed"}
          label="Missed"
          value="9"
          delta="3%"
          delta_dir="down"
          delta_good="down"
          spark={[14, 12, 13, 10, 11, 9, 9]}
          spark_label="Missed calls, last seven days"
        />
        <.stat
          id={"#{@id}-answer"}
          label="Answer rate"
          value="94.2"
          unit="%"
          tone="accent"
          spark={[88, 90, 91, 90, 93, 94, 94]}
        />
        <.stat
          id={"#{@id}-busy"}
          label="Lines busy"
          value="12"
          of="16"
          delta="1"
          delta_dir="flat"
        />
      </.stat_band>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add stat
```

## Usage

```heex
<.stat_band>
  <.stat label="Calls today" value="214" delta="+12" delta_dir="up" note="since yesterday" />
</.stat_band>
```

## Composition

```text
stat_band
└── stat (:action)
sparkline
```

## Honest figures

Set `delta_good` so that a falling number can still be good news. Give every `sparkline/1` a `label` that says what it shows.

## Examples

### Framed band

The same figures inside one frame.

```elixir
defmodule MyAppWeb.StatFramed do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Stat

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <.stat_band id={"#{@id}-band"} cols={3} framed>
        <.stat
          label="Revenue"
          prefix="TZS"
          value="4,210,000"
          delta="8%"
          delta_dir="up"
        />
        <.stat
          label="Refunds"
          prefix="TZS"
          value="120,000"
          delta="2%"
          delta_dir="up"
          delta_good="down"
          tone="alert"
        />
        <.stat
          label="Average call"
          value="3.4"
          unit="min"
        />
      </.stat_band>
    </div>
    """
  end
end
```

### Sparkline on its own

A small line chart without axes.

```elixir
defmodule MyAppWeb.StatSparkline do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Stat

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full flex-col gap-4 p-6">
      <div class="flex items-center gap-4 text-sm">
        <span class="w-32 text-muted-foreground">With area</span>
        <.sparkline
          id={"#{@id}-area"}
          points={[3, 5, 4, 8, 6, 9, 12]}
          width={160}
          label="Rising, from 3 to 12"
          class="text-chart-1"
        />
      </div>
      <div class="flex items-center gap-4 text-sm">
        <span class="w-32 text-muted-foreground">Line only</span>
        <.sparkline
          id={"#{@id}-line"}
          points={[9, 7, 8, 4, 5, 2]}
          width={160}
          area={false}
          label="Falling, from 9 to 2"
          class="text-destructive"
        />
      </div>
    </div>
    """
  end
end
```

## About

Markup only, no JavaScript. A stat is open by default: no frame, no card, just
the label, the number and, if you pass `spark`, a thin graph beside it.
`stat_band` lays several stats in a row; `framed` draws a border and thin
dividers around them when a screen wants the boxed look.

    <.stat_band id="overview" cols={4}>
      <.stat label="Calls today" value="128" delta="12%" delta_dir="up"
        spark={[12, 18, 15, 22, 30, 28]} spark_label="Calls, last six days" />
      <.stat label="Missed" value="9" delta="3%" delta_dir="down" delta_good="down" />
      <.stat label="Lines busy" value="12" of="16" />
    </.stat_band>

The figure is set in tabular numbers. `prefix` and `unit` are set small
before and after the number (`TZS` and `%`); `of` is a limit ("12 of 16").

The change is coloured by whether it is good news: `delta_dir` says where the
number went and `delta_good` which way is good (a falling missed-call count is
good). Colour is never the only signal: an arrow icon is drawn, and screen
readers hear "Up 12%" or `delta_label`.

`sparkline` is also public. It is a thin line (optionally with a faint area)
over the numbers, scaled to its own range, ending in a dot. It takes its
colour from `currentColor`. It is decorative unless you give it a `label`,
which makes it an image with that name. A `nil` point is missing: the line
breaks there, it does not fall to zero.

A stat is a `dt` and `dd` pair, so always put it in a `stat_band`, which is
the `dl`.

## API Reference

### `<.stat_band>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `cols` | `2 \| 3 \| 4 \| 5 \| 6` | `4` | Columns from the md width up. |
| `framed` | `boolean` | `false` | Draw a border and thin dividers around the stats. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.stat>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `label` (Required) | `string` | `—` |  |
| `value` (Required) | `any` | `—` | A display string or a number (thousands are grouped). `nil` shows a dash. |
| `prefix` | `string` | `nil` | Set small before the number, such as a currency. |
| `unit` | `string` | `nil` | Set small after the number, such as `%` or `ms`. |
| `of` | `string` | `nil` | A limit, set small after the number ("of 16"). |
| `of_label` | `string` | `nil` | The word before the limit. Defaults to "of". |
| `note` | `string` | `nil` | One quiet line that puts the number in context. |
| `delta` | `string` | `nil` | A change such as `12%`. The arrow is drawn for you. |
| `delta_dir` | `"up" \| "down" \| "flat"` | `"flat"` |  |
| `delta_good` | `"up" \| "down"` | `"up"` | Which direction is good news, so the change gets the right colour. |
| `delta_label` | `string` | `nil` | The change in words for screen readers. Defaults to "Up 12%" or "Down 12%". |
| `spark` | `list` | `nil` | Numbers for a small graph beside the figure. |
| `spark_label` | `string` | `nil` | Names the graph for screen readers. |
| `tone` | `"default" \| "accent" \| "alert" \| "muted"` | `"default"` | `accent` colours the one figure that matters, `alert` marks a problem. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `action` |  | A small link under the figure. |

### `<.sparkline>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `points` (Required) | `list` | `—` | Numbers, with `nil` for a missing one. |
| `width` | `integer` | `120` |  |
| `height` | `integer` | `32` |  |
| `area` | `boolean` | `true` | Fill faintly under the line. |
| `label` | `string` | `nil` | Gives the graph a name. Without it the graph is decorative. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## Keyboard

Pattern: none

No keys of its own. Nothing here is focusable.
