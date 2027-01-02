# Kbd

A key on the keyboard, alone or in a combination, as written in a hint or a menu.

```elixir
defmodule MyAppWeb.KbdKeys do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Kbd

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-2 p-6">
      <.kbd>{"Esc"}</.kbd>
      <.kbd>{"Tab"}</.kbd>
      <.kbd>{"Enter"}</.kbd>
      <.kbd>{"Space"}</.kbd>
      <.kbd>{"/"}</.kbd>
      <.kbd>{"?"}</.kbd>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ kbdKeys() {
	<div id="example" class="flex flex-wrap items-center gap-2 p-6">
		@ui.Kbd(ui.KbdProps{}) {
			Esc
		}
		@ui.Kbd(ui.KbdProps{}) {
			Tab
		}
		@ui.Kbd(ui.KbdProps{}) {
			Enter
		}
		@ui.Kbd(ui.KbdProps{}) {
			Space
		}
		@ui.Kbd(ui.KbdProps{}) {
			/
		}
		@ui.Kbd(ui.KbdProps{}) {
			?
		}
	</div>
}
```

## Installation

```bash
mix moja_ui.add kbd
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

`kbd/1` draws one key. `kbd_group/1` keeps the keys of a shortcut together.

```heex
<.kbd_group>
  <.kbd>Ctrl</.kbd>
  <.kbd>K</.kbd>
</.kbd_group>
```

## Composition

```text
kbd_group
└── kbd
```

## Accessibility

When a key shows a symbol, give it a `label` with the key's name. A `kbd` only shows a shortcut; your code must still handle it.

## Examples

### Combinations

Keys pressed together.

```elixir
defmodule MyAppWeb.KbdCombination do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Kbd
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-6 p-6">
      <.kbd_group>
        <.kbd label="Command"><.icon name="command" class="size-3" /></.kbd>
        <.kbd>{"K"}</.kbd>
      </.kbd_group>
      <.kbd_group>
        <.kbd>{"Ctrl"}</.kbd>
        <.kbd>{"Shift"}</.kbd>
        <.kbd>{"P"}</.kbd>
      </.kbd_group>
      <.kbd_group>
        <.kbd>{"Alt"}</.kbd>
        <.kbd label="Left arrow">
          <.icon name="arrow-left" class="size-3 rtl:-scale-x-100" />
        </.kbd>
      </.kbd_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ kbdCombination() {
	<div id="example" class="flex flex-wrap items-center gap-6 p-6">
		@ui.KbdGroup(ui.PartProps{}) {
			@ui.Kbd(ui.KbdProps{Label: "Command"}) {
				@ui.Icon(ui.IconProps{Name: "command", Class: "size-3"})
			}
			@ui.Kbd(ui.KbdProps{}) {
				K
			}
		}
		@ui.KbdGroup(ui.PartProps{}) {
			@ui.Kbd(ui.KbdProps{}) {
				Ctrl
			}
			@ui.Kbd(ui.KbdProps{}) {
				Shift
			}
			@ui.Kbd(ui.KbdProps{}) {
				P
			}
		}
		@ui.KbdGroup(ui.PartProps{}) {
			@ui.Kbd(ui.KbdProps{}) {
				Alt
			}
			@ui.Kbd(ui.KbdProps{Label: "Left arrow"}) {
				@ui.Icon(ui.IconProps{Name: "arrow-left", Class: "size-3 rtl:-scale-x-100"})
			}
		}
	</div>
}
```

### Group

Group keys that belong to one shortcut.

```elixir
defmodule MyAppWeb.KbdGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Kbd

  @impl true
  def render(assigns) do
    ~H"""
    <p id={@id} class="text-sm text-muted-foreground">
      Save with
      <.kbd_group>
        <.kbd>{"Ctrl"}</.kbd><.kbd>{"S"}</.kbd>
      </.kbd_group>
      and search with
      <.kbd_group>
        <.kbd>{"Ctrl"}</.kbd><.kbd>{"K"}</.kbd>
      </.kbd_group>
    </p>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ kbdGroup() {
	<p id="example" class="text-sm text-muted-foreground">
		Save with
		@ui.KbdGroup(ui.PartProps{}) {
			@ui.Kbd(ui.KbdProps{}) {
				Ctrl
			}
			@ui.Kbd(ui.KbdProps{}) {
				S
			}
		}
		and search with
		@ui.KbdGroup(ui.PartProps{}) {
			@ui.Kbd(ui.KbdProps{}) {
				Ctrl
			}
			@ui.Kbd(ui.KbdProps{}) {
				K
			}
		}
	</p>
}
```

### In a hint

A shortcut beside the thing it does.

```elixir
defmodule MyAppWeb.KbdHint do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Kbd

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-6 p-6">
      <p class="text-sm text-muted-foreground">
        Press
        <.kbd_group>
          <.kbd>{"Ctrl"}</.kbd><.kbd>{"K"}</.kbd>
        </.kbd_group>
        to open the search.
      </p>
      <%!-- A static copy of a tooltip's surface: a kbd takes the colours of
           `[data-slot=tooltip-content]`. The real tooltip is the tooltip component. --%>
      <div
        data-slot="tooltip-content"
        class="inline-flex items-center gap-2 rounded-md bg-foreground px-3 py-1.5 text-xs text-background"
      >
        Save
        <.kbd_group>
          <.kbd>{"Ctrl"}</.kbd><.kbd>{"S"}</.kbd>
        </.kbd_group>
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ kbdHint() {
	<div id="example" class="flex flex-col items-start gap-6 p-6">
		<p class="text-sm text-muted-foreground">
			Press
			@ui.KbdGroup(ui.PartProps{}) {
				@ui.Kbd(ui.KbdProps{}) {
					Ctrl
				}
				@ui.Kbd(ui.KbdProps{}) {
					K
				}
			}
			to open the search.
		</p>
		<div
			data-slot="tooltip-content"
			class="inline-flex items-center gap-2 rounded-md bg-foreground px-3 py-1.5 text-xs text-background"
		>
			Save
			@ui.KbdGroup(ui.PartProps{}) {
				@ui.Kbd(ui.KbdProps{}) {
					Ctrl
				}
				@ui.Kbd(ui.KbdProps{}) {
					S
				}
			}
		</div>
	</div>
}
```

### Button

A key inside a button shows the shortcut for it.

```elixir
defmodule MyAppWeb.KbdButton do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Kbd

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex gap-2">
      <.button variant="outline">Accept
      <.kbd>{"Enter"}</.kbd></.button>
      <.button variant="outline">Cancel
      <.kbd>{"Esc"}</.kbd></.button>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ kbdButton() {
	<div id="example" class="flex gap-2">
		@ui.Button(ui.ButtonProps{Variant: "outline"}) {
			Accept
			@ui.Kbd(ui.KbdProps{}) {
				Enter
			}
		}
		@ui.Button(ui.ButtonProps{Variant: "outline"}) {
			Cancel
			@ui.Kbd(ui.KbdProps{}) {
				Esc
			}
		}
	</div>
}
```

### Tooltip

A tooltip can name an action and its shortcut.

```elixir
defmodule MyAppWeb.KbdTooltip do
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
          <.button size="icon" variant="outline" label="Copy"><.icon name="copy" /></.button>
        </.tooltip_trigger>
        <.tooltip_content>
          Copy
          <.kbd>{"Ctrl C"}</.kbd>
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

templ kbdTooltip() {
	<div id="example" class="flex justify-center p-12">
		@ui.Tooltip(ui.TooltipProps{ID: "example-tip"}) {
			@ui.TooltipTrigger(ui.PartProps{}) {
				@ui.Button(ui.ButtonProps{Size: "icon", Variant: "outline", Label: "Copy"}) {
					@ui.Icon(ui.IconProps{Name: "copy"})
				}
			}
			@ui.TooltipContent(ui.TooltipContentProps{}) {
				Copy
				@ui.Kbd(ui.KbdProps{}) {
					Ctrl C
				}
			}
		}
	</div>
}
```

### Input group

The shortcut that opens search, inside the search box.

```elixir
defmodule MyAppWeb.KbdInputGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup
  import MyAppWeb.Components.UI.Kbd

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs">
      <.input_group>
        <.input_group_addon><.icon name="search" /></.input_group_addon>
        <.input_group_input
          name="q"
          aria-label="Search"
          placeholder="Search…"
        />
        <.input_group_addon align="inline-end">
          <.kbd_group>
            <.kbd>{"Ctrl"}</.kbd><.kbd>{"K"}</.kbd>
          </.kbd_group>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ kbdInputGroup() {
	<div id="example" class="w-full max-w-xs">
		@ui.InputGroup(ui.InputGroupProps{}) {
			@ui.InputGroupAddon(ui.InputGroupAddonProps{}) {
				@ui.Icon(ui.IconProps{Name: "search"})
			}
			@ui.InputGroupInput(ui.InputGroupInputProps{
				Control: ui.Control{Name: "q"},
				Attrs: templ.Attributes{
					"aria-label":  "Search",
					"placeholder": "Search…",
				},
			})
			@ui.InputGroupAddon(ui.InputGroupAddonProps{Align: "inline-end"}) {
				@ui.KbdGroup(ui.PartProps{}) {
					@ui.Kbd(ui.KbdProps{}) {
						Ctrl
					}
					@ui.Kbd(ui.KbdProps{}) {
						K
					}
				}
			}
		}
	</div>
}
```

### Sizes and surfaces

Three sizes, a line, and a key that stands up. Hold K on your keyboard and the last one sinks.

```elixir
defmodule MyAppWeb.KbdLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Kbd

  @impl true
  def mount(socket), do: {:ok, assign(socket, :held, false)}

  # A key that is held down repeats, so only a change is worth an answer.
  @impl true
  def handle_event("down", %{"key" => key}, socket) when key in ["k", "K"],
    do: {:noreply, assign(socket, :held, true)}

  def handle_event("up", %{"key" => key}, socket) when key in ["k", "K"],
    do: {:noreply, assign(socket, :held, false)}

  def handle_event(_event, _params, socket), do: {:noreply, socket}

  @impl true
  def render(assigns) do
    ~H"""
    <div
      id={@id}
      class="grid justify-items-center gap-5"
      phx-window-keydown="down"
      phx-window-keyup="up"
      phx-target={@myself}
    >
      <div :for={variant <- ["default", "outline", "raised"]} class="flex items-center gap-3">
        <.kbd :for={size <- ["sm", "default", "lg"]} variant={variant} size={size}>{"Esc"}</.kbd>
      </div>
      <p class="flex items-center gap-2 text-sm">
        Hold
        <.kbd id={"#{@id}-key"} variant="raised" size="lg" pressed={@held}>{"K"}</.kbd>
      </p>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

// Example and Event are in the guide "Go and htmx", with what calls them.

func openKbdLooks() Example { return &kbdLooks{} }

type kbdLooks struct {
	held bool
}

func (k *kbdLooks) handle(e *Event) {
	if key := e.get("key"); key == "k" || key == "K" {
		k.held = e.Name == "down"
	}
}

templ (k *kbdLooks) view() {
	<div
		id="example"
		class="grid justify-items-center gap-5"
		phx-window-keydown="down"
		phx-window-keyup="up"
	>
		for _, variant := range []string{"default", "outline", "raised"} {
			<div class="flex items-center gap-3">
				for _, size := range []string{"sm", "default", "lg"} {
					@ui.Kbd(ui.KbdProps{Variant: variant, Size: size}) {
						Esc
					}
				}
			</div>
		}
		<p class="flex items-center gap-2 text-sm">
			Hold
			@ui.Kbd(ui.KbdProps{Variant: "raised", Size: "lg", Pressed: k.held, Attrs: templ.Attributes{"id": "example-key"}}) {
				K
			}
		</p>
	</div>
}
```

### Right to left

Key names stay as printed while the sentence runs right to left.

```elixir
defmodule MyAppWeb.KbdRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Kbd

  @impl true
  def render(assigns) do
    ~H"""
    <p id={@id} dir="rtl" lang="ar" class="text-sm text-muted-foreground">
      {"للحفظ اضغط"}
      <.kbd_group>
        <.kbd>{"Ctrl"}</.kbd><.kbd>{"S"}</.kbd>
      </.kbd_group>
    </p>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ kbdRTL() {
	<p id="example" dir="rtl" lang="ar" class="text-sm text-muted-foreground">
		للحفظ اضغط
		@ui.KbdGroup(ui.PartProps{}) {
			@ui.Kbd(ui.KbdProps{}) {
				Ctrl
			}
			@ui.Kbd(ui.KbdProps{}) {
				S
			}
		}
	</p>
}
```

## About

Markup only, no JavaScript. `kbd/1` is one key, `kbd_group/1` is a combination
of keys. Class strings are shadcn/ui new-york v4's, including the colours it
takes inside a tooltip (`[data-slot=tooltip-content]`).

    Press <.kbd_group><.kbd>Ctrl</.kbd><.kbd>K</.kbd></.kbd_group> to search.

    <.kbd label="Command"><.icon name="command" class="size-3" /></.kbd>

A key whose only content is an icon has no text for a screen reader, so give
it `label`: it is read in place of the icon, and is hidden from sight. `icon/1`
draws `size-4` unless told otherwise, so pass `class="size-3"` for the 12 px
icon that shadcn's keys have.

A `kbd_group` is itself a `<kbd>`, so the combination reads as one input, as
HTML describes it.

`size` is `sm`, `default` or `lg`. `variant` is the surface: `outline` has a line,
and `raised` looks like a key you can press. `pressed` shows the key held
down, for a hint that answers what the person types: the server sets it, and a
`raised` key sinks.

    <.kbd variant="raised" pressed={@key == "k"}>K</.kbd>

`pressed` is only a look. It says nothing to a screen reader, who pressed the key.

## API Reference

### `<.kbd>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `variant` | `"default" \| "outline" \| "raised"` | `"default"` | The surface: a quiet fill, a line, or a key that stands up. |
| `size` | `"sm" \| "default" \| "lg"` | `"default"` | The height: 18, 20 or 28 px. |
| `pressed` | `boolean` | `false` | Shows the key held down. Only a look. |
| `label` | `string` | `nil` | Text for a screen reader, in place of an icon. Hidden from sight. Give it when the key shows only an icon. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The key: its name, a symbol or an icon. |

### `<.kbd_group>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | Two or more `kbd` keys. |

## API Reference (Go)

### `ui.Kbd`

`Kbd(p KbdProps)`

Kbd renders a key on the keyboard, as written in a hint or a menu.

| Field | Type | Description |
| --- | --- | --- |
| `Variant` | `string` | default, outline or raised. |
| `Size` | `string` | sm, default or lg. |
| `Pressed` | `bool` | Pressed shows the key held down. Only a look. |
| `Label` | `string` | Label is hidden text read by a screen reader in place of an icon. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.KbdGroup`

`KbdGroup(p PartProps)`

KbdGroup wraps two or more Kbd keys pressed together.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: none

No keys of its own. It is not focusable.
