# Meter

A gauge for a level inside a known range, such as lines in use or storage used, with warning and limit states.

```elixir
defmodule MyAppWeb.MeterWithText do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Meter

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-5 p-6">
      <div class="flex flex-col gap-1.5">
        <span class="text-sm font-medium" aria-hidden="true">
          Channels in use
        </span>
        <.meter
          id={"#{@id}-channels"}
          value={10}
          max={16}
          show_text
          label="Channels in use"
        />
      </div>
      <div class="flex flex-col gap-1.5">
        <span class="text-sm font-medium" aria-hidden="true">
          Storage used
        </span>
        <.meter
          id={"#{@id}-storage"}
          value={12.5}
          max={15}
          show_text
          label="Storage used"
        />
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ meterWithText() {
	<div id="example" class="flex w-full max-w-md flex-col gap-5 p-6">
		<div class="flex flex-col gap-1.5">
			<span class="text-sm font-medium" aria-hidden="true">
				Channels in use
			</span>
			@ui.Meter(ui.MeterProps{
				ID:       "example-channels",
				Value:    10,
				Max:      16,
				ShowText: true,
				Label:    "Channels in use",
			})
		</div>
		<div class="flex flex-col gap-1.5">
			<span class="text-sm font-medium" aria-hidden="true">
				Storage used
			</span>
			@ui.Meter(ui.MeterProps{
				ID:       "example-storage",
				Value:    12.5,
				Max:      15,
				ShowText: true,
				Label:    "Storage used",
			})
		</div>
	</div>
}
```

## Installation

```bash
mix moja_ui.add meter
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

A `meter/1` shows a measured value inside a fixed range: storage used, minutes spent. Give it a `value`, a `max` and a `label`.

```heex
<.meter value={420} max={600} label="Call minutes" />
```

## Meter or progress

A meter is a level that can go up or down. `progress/1` is a task on its way to being finished.

## Examples

### Levels

A meter shows how much of a limit is used, with a tone for how close it is.

```elixir
defmodule MyAppWeb.MeterLevels do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Meter

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-5 p-6">
      <.meter id={"#{@id}-ok"} value={6} max={16} label="Lines in use" />
      <.meter
        id={"#{@id}-primary"}
        value={9}
        max={16}
        tone="primary"
        label="Seats taken"
      />
      <.meter id={"#{@id}-warn"} value={14} max={16} label="Storage used" />
      <.meter id={"#{@id}-bad"} value={16} max={16} label="Call minutes used" />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ meterLevels() {
	<div id="example" class="flex w-full max-w-md flex-col gap-5 p-6">
		@ui.Meter(ui.MeterProps{ID: "example-ok", Value: 6, Max: 16, Label: "Lines in use"})
		@ui.Meter(ui.MeterProps{ID: "example-primary", Value: 9, Max: 16, Tone: "primary", Label: "Seats taken"})
		@ui.Meter(ui.MeterProps{ID: "example-warn", Value: 14, Max: 16, Label: "Storage used"})
		@ui.Meter(ui.MeterProps{ID: "example-bad", Value: 16, Max: 16, Label: "Call minutes used"})
	</div>
}
```

### Usage in a card

Several limits of a plan, each with its own words.

```elixir
defmodule MyAppWeb.MeterUsage do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Meter

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.card>
        <.card_header>
          <.card_title>This month</.card_title>
          <.card_description>
            Your plan resets on the first.
          </.card_description>
        </.card_header>
        <.card_content class="grid gap-5">
          <div
            :for={
              {key, name, value, max, text} <- [
                {"calls", "Call minutes", 420, 600, "420 / 600"},
                {"sms", "SMS", 180, 1000, "180 / 1000"},
                {"seats", "Seats", 5, 5, "5 / 5"}
              ]
            }
            class="grid gap-1.5"
          >
            <div class="flex justify-between text-sm">
              <span>{name}</span><span class="tabular-nums text-muted-foreground">{text}</span>
            </div>
            <.meter
              id={"#{@id}-#{key}"}
              value={value}
              max={max}
              label={name}
              valuetext={text}
              tone={if value >= max, do: "primary", else: "neutral"}
            />
          </div>
        </.card_content>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ meterUsage() {
	{{
		items := []struct {
			key, name, text string
			value, max      float64
		}{
			{"calls", "Call minutes", "420 / 600", 420, 600},
			{"sms", "SMS", "180 / 1000", 180, 1000},
			{"seats", "Seats", "5 / 5", 5, 5},
		}
	}}
	<div id="example" class="w-full max-w-sm">
		@ui.Card(ui.CardProps{}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					This month
				}
				@ui.CardDescription(ui.PartProps{}) {
					Your plan resets on the first.
				}
			}
			@ui.CardContent(ui.PartProps{Class: "grid gap-5"}) {
				for _, item := range items {
					{{
						tone := "neutral"
						if item.value >= item.max {
							tone = "primary"
						}
					}}
					<div class="grid gap-1.5">
						<div class="flex justify-between text-sm">
							<span>{ item.name }</span>
							<span class="tabular-nums text-muted-foreground">{ item.text }</span>
						</div>
						@ui.Meter(ui.MeterProps{
							ID:        "example-" + item.key,
							Value:     item.value,
							Max:       item.max,
							Label:     item.name,
							ValueText: item.text,
							Tone:      tone,
						})
					</div>
				}
			}
		}
	</div>
}
```

### Right to left

The bar fills from the right.

```elixir
defmodule MyAppWeb.MeterRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Meter

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="grid w-full max-w-sm gap-2">
      <p class="text-sm">{"مساحة التخزين"}</p>
      <.meter id={"#{@id}-meter"} value={6} max={10} label="مساحة التخزين" />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ meterRTL() {
	<div id="example" dir="rtl" lang="ar" class="grid w-full max-w-sm gap-2">
		<p class="text-sm">مساحة التخزين</p>
		@ui.Meter(ui.MeterProps{ID: "example-meter", Value: 6, Max: 10, Label: "مساحة التخزين"})
	</div>
}
```

## About

Markup only, no JavaScript. It is `role="meter"` with `aria-valuemin`,
`aria-valuemax` and `aria-valuenow`. Unlike `progress`, a meter shows a level
(lines in use, storage used), not the progress of a task.

    <.meter value={10} max={16} label="Channels in use" show_text />
    <.meter value={3} max={3} tone="primary" label="Seats" />

`label` is required: a meter has no text of its own, so it becomes the
`aria-label`. Rendering without it raises an `ArgumentError`. So does a `value`
that is not a number: show an empty state when the level is unknown.

The fill turns warm from 80% of the limit (`data-state="warn"`) and
`destructive` at 100% (`data-state="bad"`), whatever its resting `tone`.
The state is also on the element, and `show_text` writes the numbers beside
the track, so colour is never the only signal. The track and fill are
`rounded-full`, the numbers are in tabular figures, and the fill starts at the
start edge, so it fills from the right in `dir="rtl"`.

## API Reference

### `<.meter>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `value` (Required) | `any` | `—` | A number, normally from 0 to `max`. |
| `max` (Required) | `any` | `—` | The limit. Above 0. |
| `tone` | `"neutral" \| "primary"` | `"neutral"` | The fill colour while the level is below 80%. |
| `label` | `string` | `nil` | The accessible name (`aria-label`). Required: a meter has no text of its own. |
| `valuetext` | `string` | `nil` | The level in words for a screen reader (`aria-valuetext`), such as "80%". Defaults to `value / max`. |
| `show_text` | `boolean` | `false` | Write `value / max` beside the track. |
| `size` | `"sm" \| "default" \| "lg"` | `"default"` | The height: `sm` is 4 px, `default` 8 px and `lg` 12 px. |
| `animate` | `boolean` | `false` | The bar fills from nothing when it first shows. A later change always moves. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the root element. |

## API Reference (Go)

### `ui.Meter`

`Meter(p MeterProps)`

Meter renders a gauge for a value inside a known range (role="meter").

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Value` | `float64` | Value is the current level, normally from 0 to Max. |
| `Max` | `float64` | Max is the limit. Must be above 0. |
| `Tone` | `string` | neutral (default) or primary while below 80%. |
| `Label` | `string` | Label is the accessible name (aria-label). Required. |
| `ValueText` | `string` | ValueText overrides aria-valuetext; defaults to "value / max". |
| `ShowText` | `bool` | ShowText writes "value / max" beside the track. |
| `Size` | `string` | sm (4px), default (8px) or lg (12px). |
| `Animate` | `bool` | Animate fills the bar from nothing when it first shows. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: Meter

No keys of its own. It is not focusable.
