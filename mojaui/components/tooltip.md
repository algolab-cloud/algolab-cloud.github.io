# Tooltip

A short hint on hover and keyboard focus that names or describes a control, with an arrow.

```elixir
defmodule MyAppWeb.TooltipIconButton do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Tooltip
  import MyAppWeb.Components.UI.Button

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center justify-center gap-2 p-16">
      <%!-- The button's label and the tooltip say the same thing, so the
            tooltip is the name (type="label"): a screen reader hears it once. --%>
      <.tooltip :for={{name, label} <- buttons()} id={"icon-button-#{name}"} type="label">
        <.tooltip_trigger>
          <.button variant="outline" size="icon" label={label}>
            <.icon name={name} />
          </.button>
        </.tooltip_trigger>
        <.tooltip_content>{label}</.tooltip_content>
      </.tooltip>
    </div>
    """
  end

  defp buttons do
    [
      {"plus", "Add item"},
      {"copy", "Copy link"},
      {"search", "Search the library"}
    ]
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ tooltipIconButton() {
	{{
		buttons := []struct{ name, label string }{
			{"plus", "Add item"},
			{"copy", "Copy link"},
			{"search", "Search the library"},
		}
	}}
	<div id="example" class="flex items-center justify-center gap-2 p-16">
		for _, b := range buttons {
			@ui.Tooltip(ui.TooltipProps{ID: "icon-button-" + b.name, Type: "label"}) {
				@ui.TooltipTrigger(ui.PartProps{}) {
					@ui.Button(ui.ButtonProps{Variant: "outline", Size: "icon", Label: b.label}) {
						@ui.Icon(ui.IconProps{Name: b.name})
					}
				}
				@ui.TooltipContent(ui.TooltipContentProps{}) {
					{ b.label }
				}
			}
		}
	</div>
}
```

## Installation

```bash
mix moja_ui.add tooltip
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.tooltip id="save-tip">
  <.tooltip_trigger><button type="button" aria-label="Save">S</button></.tooltip_trigger>
  <.tooltip_content>Save</.tooltip_content>
</.tooltip>
```

## Composition

```text
tooltip
├── tooltip_trigger
└── tooltip_content
```

## Accessibility

A tooltip is an addition, not the name of the control: an icon button still needs its own `label`. Touch screens may never show it.

## Examples

### Basic tooltip

A few words that appear over a button.

```elixir
defmodule MyAppWeb.TooltipBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Tooltip
  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket), do: {:ok, assign(socket, :tick, 0)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} data-tick={@tick} class="flex items-center justify-center p-16">
      <.tooltip id="basic-tooltip">
        <.tooltip_trigger>
          <.button variant="outline">
            Hover here
          </.button>
        </.tooltip_trigger>
        <.tooltip_content>
          <p>Add to library</p>
        </.tooltip_content>
      </.tooltip>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openTooltipBasic() Example { return &tooltipBasic{} }

type tooltipBasic struct{ count int }

func (t *tooltipBasic) tick(n int) { t.count = n }

templ (t *tooltipBasic) view() {
	<div id="example" data-tick={ strconv.Itoa(t.count) } class="flex items-center justify-center p-16">
		@ui.Tooltip(ui.TooltipProps{ID: "basic-tooltip"}) {
			@ui.TooltipTrigger(ui.PartProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline"}) {
					Hover here
				}
			}
			@ui.TooltipContent(ui.TooltipContentProps{}) {
				<p>Add to library</p>
			}
		}
	</div>
}
```

### Sides

On any of the four sides.

```elixir
defmodule MyAppWeb.TooltipSides do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Tooltip
  import MyAppWeb.Components.UI.Button

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-4 p-20">
      <.tooltip :for={{side, label} <- sides()} id={"sides-#{side}"}>
        <.tooltip_trigger>
          <.button variant="outline">
            {label}
          </.button>
        </.tooltip_trigger>
        <.tooltip_content side={side}>
          <p>Add to library</p>
        </.tooltip_content>
      </.tooltip>
    </div>
    """
  end

  defp sides do
    [
      {"left", "Left"},
      {"top", "Top"},
      {"bottom", "Bottom"},
      {"right", "Right"}
    ]
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ tooltipSides() {
	{{
		sides := []struct{ side, label string }{
			{"left", "Left"},
			{"top", "Top"},
			{"bottom", "Bottom"},
			{"right", "Right"},
		}
	}}
	<div id="example" class="flex flex-wrap items-center justify-center gap-4 p-20">
		for _, s := range sides {
			@ui.Tooltip(ui.TooltipProps{ID: "sides-" + s.side}) {
				@ui.TooltipTrigger(ui.PartProps{}) {
					@ui.Button(ui.ButtonProps{Variant: "outline"}) {
						{ s.label }
					}
				}
				@ui.TooltipContent(ui.TooltipContentProps{Side: s.side}) {
					<p>Add to library</p>
				}
			}
		}
	</div>
}
```

### With a keyboard shortcut

Name the action and show its keys.

```elixir
defmodule MyAppWeb.TooltipShortcut do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Kbd
  import MyAppWeb.Components.UI.Tooltip

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-12">
      <.tooltip id={"#{@id}-tip"}>
        <.tooltip_trigger>
          <.button variant="outline" size="icon" label="Save"><.icon name="download" /></.button>
        </.tooltip_trigger>
        <.tooltip_content>
          Save
          <.kbd>{"Ctrl S"}</.kbd>
        </.tooltip_content>
      </.tooltip>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ tooltipShortcut() {
	<div id="example" class="flex justify-center p-12">
		@ui.Tooltip(ui.TooltipProps{ID: "example-tip"}) {
			@ui.TooltipTrigger(ui.PartProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline", Size: "icon", Label: "Save"}) {
					@ui.Icon(ui.IconProps{Name: "download"})
				}
			}
			@ui.TooltipContent(ui.TooltipContentProps{}) {
				Save
				@ui.Kbd(ui.KbdProps{}) {
					Ctrl S
				}
			}
		}
	</div>
}
```

### Disabled button

A disabled button gets no events, so wrap it in an element that can be focused.

```elixir
defmodule MyAppWeb.TooltipDisabledButton do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Tooltip

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-12">
      <.tooltip id={"#{@id}-tip"}>
        <.tooltip_trigger>
          <span tabindex="0" class="inline-block rounded-md">
            <.button disabled>Send</.button>
          </span>
        </.tooltip_trigger>
        <.tooltip_content>Add a phone number first.</.tooltip_content>
      </.tooltip>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ tooltipDisabledButton() {
	<div id="example" class="flex justify-center p-12">
		@ui.Tooltip(ui.TooltipProps{ID: "example-tip"}) {
			@ui.TooltipTrigger(ui.PartProps{}) {
				<span tabindex="0" class="inline-block rounded-md">
					@ui.Button(ui.ButtonProps{Disabled: true}) {
						Send
					}
				</span>
			}
			@ui.TooltipContent(ui.TooltipContentProps{}) {
				Add a phone number first.
			}
		}
	</div>
}
```

### Sizes and colours

A small one, one in the colours of a menu, and a longer hint with no arrow.

```elixir
defmodule MyAppWeb.TooltipLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Tooltip
  import MyAppWeb.Components.UI.Button

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-4 p-16">
      <.tooltip id="tooltip-looks-small">
        <.tooltip_trigger>
          <.button variant="outline">Small</.button>
        </.tooltip_trigger>
        <.tooltip_content size="sm">Add to library</.tooltip_content>
      </.tooltip>
      <.tooltip id="tooltip-looks-popover">
        <.tooltip_trigger>
          <.button variant="outline">Quiet</.button>
        </.tooltip_trigger>
        <.tooltip_content variant="popover">
          Add to library
        </.tooltip_content>
      </.tooltip>
      <.tooltip id="tooltip-looks-large">
        <.tooltip_trigger>
          <.button variant="outline">Long</.button>
        </.tooltip_trigger>
        <.tooltip_content variant="popover" size="lg" arrow={false}>
          Orders you place today keep the old price.
        </.tooltip_content>
      </.tooltip>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ tooltipLooks() {
	<div id="example" class="flex flex-wrap items-center justify-center gap-4 p-16">
		@ui.Tooltip(ui.TooltipProps{ID: "tooltip-looks-small"}) {
			@ui.TooltipTrigger(ui.PartProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline"}) {
					Small
				}
			}
			@ui.TooltipContent(ui.TooltipContentProps{Size: "sm"}) {
				Add to library
			}
		}
		@ui.Tooltip(ui.TooltipProps{ID: "tooltip-looks-popover"}) {
			@ui.TooltipTrigger(ui.PartProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline"}) {
					Quiet
				}
			}
			@ui.TooltipContent(ui.TooltipContentProps{Variant: "popover"}) {
				Add to library
			}
		}
		@ui.Tooltip(ui.TooltipProps{ID: "tooltip-looks-large"}) {
			@ui.TooltipTrigger(ui.PartProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline"}) {
					Long
				}
			}
			@ui.TooltipContent(ui.TooltipContentProps{Variant: "popover", Size: "lg", HideArrow: true}) {
				Orders you place today keep the old price.
			}
		}
	</div>
}
```

### Right to left

The words are read from the right.

```elixir
defmodule MyAppWeb.TooltipRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Tooltip

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="flex justify-center p-12">
      <.tooltip id={"#{@id}-tip"}>
        <.tooltip_trigger><.button variant="outline">{"مرر هنا"}</.button></.tooltip_trigger>
        <.tooltip_content>{"إضافة إلى القائمة"}</.tooltip_content>
      </.tooltip>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ tooltipRTL() {
	<div id="example" dir="rtl" lang="ar" class="flex justify-center p-12">
		@ui.Tooltip(ui.TooltipProps{ID: "example-tip"}) {
			@ui.TooltipTrigger(ui.PartProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline"}) {
					مرر هنا
				}
			}
			@ui.TooltipContent(ui.TooltipContentProps{}) {
				إضافة إلى القائمة
			}
		}
	</div>
}
```

## About

Built on UI SDK's `ui-tooltip`. Shapes and classes are shadcn/ui new-york
v4's: a `bg-foreground` bubble with a small arrow.

    <.tooltip id="save-tip">
      <.tooltip_trigger>
        <button type="button">Save</button>
      </.tooltip_trigger>
      <.tooltip_content>Save your changes</.tooltip_content>
    </.tooltip>

`tooltip_trigger` wraps the caller's own button or link, which stays what it
is. The content is in the page from the start, hidden, and the trigger's
`aria-describedby` points at it, so a screen reader hears the hint with the
control. A trigger with no name of its own (an icon-only button) is named by
the tooltip instead (`aria-labelledby`); pass `type="label"` to name a
trigger that has an `aria-label` too, so the same words are not read twice.

It shows on hover (after `delay`, 0 ms as shadcn's provider), and at once on
keyboard focus. It stays while the pointer moves from the trigger onto the
bubble, and `Escape` hides it without moving focus (WCAG 1.4.13: dismissible,
hoverable, persistent).

The wrapper is `phx-update="ignore"`, so a patch never strips what UI SDK
wrote. When the server changes the text inside, the wrapper's id carries a
short hash of the content, so LiveView mounts the widget again with the new
text. The element itself keeps `id={@id}`, so `MojaUI.JS.open("#save-tip")`
and tests use the id you wrote.

`variant="popover"` is a quiet bubble in the colours of a menu, with a line around it,
for a longer hint. `size` is `sm`, `default` or `lg`, which wraps at 20rem. With
`arrow={false}` the bubble has no arrow and sits closer:

    <.tooltip_content variant="popover" size="lg" arrow={false}>…</.tooltip_content>

A tooltip cannot be focused and shows nothing on a touch screen (a tap only
presses the trigger). Never put the only copy of information a touch user
needs in a tooltip: it takes plain text, no links or buttons. Use a popover
for anything interactive.

## API Reference

### `<.tooltip>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | The tooltip's id. The element keeps it; the wrapper adds a hash. |
| `delay` | `integer` | `0` | Milliseconds the pointer rests on the trigger before the tooltip shows (shadcn's provider default is 0). Keyboard focus shows it at once. |
| `type` | `nil \| "label" \| "description"` | `nil` | `"label"` makes the content the trigger's name (`aria-labelledby`), `"description"` its description (`aria-describedby`). Leave it `nil` and UI SDK decides: a trigger with no name of its own is named, any other is described. |
| `class` | `any` | `nil` | Merged after `inline-flex` on the wrapper. |
| `rest` | `global` | `—` | Spread on the wrapper. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | `tooltip_trigger` and `tooltip_content`. |

### `<.tooltip_trigger>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The caller's own button or link, which stays that element. |

### `<.tooltip_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `side` | `"top" \| "right" \| "bottom" \| "left"` | `"top"` | Where the bubble opens. It flips to the other side when there is no room, and the arrow follows. |
| `align` | `"start" \| "center" \| "end"` | `"center"` | How it lines up along that edge. `start` and `end` follow the page's direction. |
| `align_offset` | `integer` | `0` | Moves it along that edge, in px. |
| `variant` | `"default" \| "popover"` | `"default"` | `popover`: the colours of a menu, with a line around it. |
| `size` | `"sm" \| "default" \| "lg"` | `"default"` | The space and the type. `lg` is for a sentence, and wraps at 20rem. |
| `arrow` | `boolean` | `true` | The arrow that points at the trigger. |
| `side_offset` | `integer` | `0` | Pixels between the arrow's tip and the trigger, as shadcn's `sideOffset`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | Plain text. |

## API Reference (Go)

### `ui.Tooltip`

`Tooltip(p TooltipProps)`

Tooltip wraps a trigger and its hint bubble.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The tooltip's id. The element keeps it; the wrapper adds a hash. |
| `Delay` | `int` | Delay is milliseconds before showing on hover (0 by default). |
| `Type` | `string` | "", "label" (aria-labelledby) or "description" (aria-describedby). |
| `Class` | `string` | Merged after `inline-flex` on the wrapper. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.TooltipTrigger`

`TooltipTrigger(p PartProps)`

TooltipTrigger wraps the caller's button or link.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.TooltipContent`

`TooltipContent(p TooltipContentProps)`

TooltipContent is the bubble shown on hover or focus.

| Field | Type | Description |
| --- | --- | --- |
| `Side` | `string` | top (the default), right, bottom or left. |
| `Align` | `string` | center (the default), start or end. |
| `AlignOffset` | `int` | Moves it along that edge, in px. |
| `Variant` | `string` | default or popover. |
| `Size` | `string` | default, sm or lg. |
| `HideArrow` | `bool` | HideArrow omits the arrow pointing at the trigger. |
| `SideOffset` | `int` | Pixels between the arrow's tip and the trigger, as shadcn's `sideOffset`. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: Tooltip

| Key | Action |
| --- | --- |
| `Escape` | Hides the tooltip. Focus stays on the trigger |
