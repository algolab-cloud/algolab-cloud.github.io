# Button Group

Buttons, inputs and text joined into one control, horizontal or vertical, with merged borders and corners.

```elixir
defmodule MyAppWeb.ButtonGroupBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ButtonGroup
  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-6 p-6">
      <.button_group id="group-basic" label="Message actions">
        <.button variant="outline">Archive</.button>
        <.button variant="outline">Report</.button>
        <.button variant="outline">Snooze</.button>
      </.button_group>
      <.button_group id="group-separator" label="Message actions">
        <.button variant="secondary">Copy</.button>
        <.button_group_separator />
        <.button variant="secondary">Paste</.button>
      </.button_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ buttonGroupBasic() {
	<div id="example" class="flex flex-col items-start gap-6 p-6">
		@ui.ButtonGroup(ui.ButtonGroupProps{Label: "Message actions", Attrs: templ.Attributes{"id": "group-basic"}}) {
			@ui.Button(ui.ButtonProps{Variant: "outline"}) {
				Archive
			}
			@ui.Button(ui.ButtonProps{Variant: "outline"}) {
				Report
			}
			@ui.Button(ui.ButtonProps{Variant: "outline"}) {
				Snooze
			}
		}
		@ui.ButtonGroup(ui.ButtonGroupProps{Label: "Message actions", Attrs: templ.Attributes{"id": "group-separator"}}) {
			@ui.Button(ui.ButtonProps{Variant: "secondary"}) {
				Copy
			}
			@ui.ButtonGroupSeparator(ui.ButtonGroupSeparatorProps{})
			@ui.Button(ui.ButtonProps{Variant: "secondary"}) {
				Paste
			}
		}
	</div>
}
```

## Installation

```bash
mix moja_ui.add button_group
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.button_group label="Message actions">
  <.button variant="outline">Reply</.button>
  <.button variant="outline">Forward</.button>
</.button_group>
```

## Composition

```text
button_group
├─ button | input | select
├─ button_group_separator
└─ button_group_text
```

## Accessibility

Give the group a `label`; it has `role="group"`. Each button is its own tab stop.

## Button group or toggle group

A `button_group` holds actions. A `toggle_group` holds a choice that stays selected.

## Examples

### Vertical

orientation="vertical" stacks the buttons.

```elixir
defmodule MyAppWeb.ButtonGroupVertical do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ButtonGroup
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.button_group
        id="group-vertical"
        orientation="vertical"
        label="Zoom"
        class="h-fit"
      >
        <.button variant="outline" size="icon" label="Zoom in">
          <.icon name="plus" />
        </.button>
        <.button variant="outline" size="icon" label="Zoom out">
          <.icon name="minus" />
        </.button>
      </.button_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ buttonGroupVertical() {
	<div id="example" class="p-6">
		@ui.ButtonGroup(ui.ButtonGroupProps{
			Orientation: "vertical",
			Label:       "Zoom",
			Class:       "h-fit",
			Attrs:       templ.Attributes{"id": "group-vertical"},
		}) {
			@ui.Button(ui.ButtonProps{Variant: "outline", Size: "icon", Label: "Zoom in"}) {
				@ui.Icon(ui.IconProps{Name: "plus"})
			}
			@ui.Button(ui.ButtonProps{Variant: "outline", Size: "icon", Label: "Zoom out"}) {
				@ui.Icon(ui.IconProps{Name: "minus"})
			}
		}
	</div>
}
```

### Sizes

The buttons set the size of the group.

```elixir
defmodule MyAppWeb.ButtonGroupSize do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.ButtonGroup
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-center gap-4 p-6">
      <.button_group
        :for={size <- ~w(sm default lg)}
        label={gettext("Zoom, %{size}", size: size)}
      >
        <.button variant="outline" size={size}><.icon name="minus" /><span class="sr-only">Zoom out</span></.button>
        <.button variant="outline" size={size}>100%</.button>
        <.button variant="outline" size={size}><.icon name="plus" /><span class="sr-only">Zoom in</span></.button>
      </.button_group>
    </div>
    """
  end
end
```

```templ
package main

import (
	"fmt"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ buttonGroupSize() {
	<div id="example" class="flex flex-col items-center gap-4 p-6">
		for _, size := range []string{"sm", "default", "lg"} {
			@ui.ButtonGroup(ui.ButtonGroupProps{Label: fmt.Sprintf("Zoom, %v", size)}) {
				@ui.Button(ui.ButtonProps{Variant: "outline", Size: size}) {
					@ui.Icon(ui.IconProps{Name: "minus"})
					<span class="sr-only">Zoom out</span>
				}
				@ui.Button(ui.ButtonProps{Variant: "outline", Size: size}) {
					100%
				}
				@ui.Button(ui.ButtonProps{Variant: "outline", Size: size}) {
					@ui.Icon(ui.IconProps{Name: "plus"})
					<span class="sr-only">Zoom in</span>
				}
			}
		}
	</div>
}
```

### Nested

Groups inside a group, with a gap between them.

```elixir
defmodule MyAppWeb.ButtonGroupNested do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ButtonGroup
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Input

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.button_group id="group-nested" label="Toolbar">
        <.button_group>
          <.button variant="outline" size="icon" label="Add">
            <.icon name="plus" />
          </.button>
        </.button_group>
        <.button_group>
          <.input
            placeholder="Search…"
            aria-label="Search"
          />
          <.button variant="outline" size="icon" label="Search">
            <.icon name="search" />
          </.button>
        </.button_group>
        <.button_group>
          <.button variant="outline" size="icon" label="Previous">
            <.icon name="arrow-left" />
          </.button>
          <.button variant="outline" size="icon" label="Next">
            <.icon name="arrow-right" />
          </.button>
        </.button_group>
      </.button_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ buttonGroupNested() {
	<div id="example" class="p-6">
		@ui.ButtonGroup(ui.ButtonGroupProps{Label: "Toolbar", Attrs: templ.Attributes{"id": "group-nested"}}) {
			@ui.ButtonGroup(ui.ButtonGroupProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline", Size: "icon", Label: "Add"}) {
					@ui.Icon(ui.IconProps{Name: "plus"})
				}
			}
			@ui.ButtonGroup(ui.ButtonGroupProps{}) {
				@ui.Input(ui.InputProps{
					Attrs: templ.Attributes{
						"placeholder": "Search…",
						"aria-label":  "Search",
					},
				})
				@ui.Button(ui.ButtonProps{Variant: "outline", Size: "icon", Label: "Search"}) {
					@ui.Icon(ui.IconProps{Name: "search"})
				}
			}
			@ui.ButtonGroup(ui.ButtonGroupProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline", Size: "icon", Label: "Previous"}) {
					@ui.Icon(ui.IconProps{Name: "arrow-left"})
				}
				@ui.Button(ui.ButtonProps{Variant: "outline", Size: "icon", Label: "Next"}) {
					@ui.Icon(ui.IconProps{Name: "arrow-right"})
				}
			}
		}
	</div>
}
```

### Separator

button_group_separator divides buttons that have no border of their own.

```elixir
defmodule MyAppWeb.ButtonGroupSeparator do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.ButtonGroup

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-6">
      <.button_group label="Clipboard">
        <.button variant="secondary" size="sm">Copy</.button>
        <.button_group_separator />
        <.button variant="secondary" size="sm">Paste</.button>
      </.button_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ buttonGroupSeparator() {
	<div id="example" class="flex justify-center p-6">
		@ui.ButtonGroup(ui.ButtonGroupProps{Label: "Clipboard"}) {
			@ui.Button(ui.ButtonProps{Variant: "secondary", Size: "sm"}) {
				Copy
			}
			@ui.ButtonGroupSeparator(ui.ButtonGroupSeparatorProps{})
			@ui.Button(ui.ButtonProps{Variant: "secondary", Size: "sm"}) {
				Paste
			}
		}
	</div>
}
```

### Split button

An action and a second, narrow one beside it.

```elixir
defmodule MyAppWeb.ButtonGroupSplit do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.ButtonGroup
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-6">
      <.button_group label="Save">
        <.button variant="secondary">Save</.button>
        <.button_group_separator />
        <.button variant="secondary" size="icon" label="More ways to save"><.icon name="plus" /></.button>
      </.button_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ buttonGroupSplit() {
	<div id="example" class="flex justify-center p-6">
		@ui.ButtonGroup(ui.ButtonGroupProps{Label: "Save"}) {
			@ui.Button(ui.ButtonProps{Variant: "secondary"}) {
				Save
			}
			@ui.ButtonGroupSeparator(ui.ButtonGroupSeparatorProps{})
			@ui.Button(ui.ButtonProps{Variant: "secondary", Size: "icon", Label: "More ways to save"}) {
				@ui.Icon(ui.IconProps{Name: "plus"})
			}
		}
	</div>
}
```

### With an input and text

An input joined to its button.

```elixir
defmodule MyAppWeb.ButtonGroupWithInput do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ButtonGroup
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Input

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-6 p-6">
      <.button_group id="group-search" label="Search" class="w-full max-w-sm">
        <.input
          placeholder="Search…"
          aria-label="Search"
        />
        <.button variant="outline" size="icon" label="Search">
          <.icon name="search" />
        </.button>
      </.button_group>
      <.button_group
        id="group-address"
        label="Web address"
        class="w-full max-w-sm"
      >
        <.button_group_text>{"https://"}</.button_group_text>
        <.input placeholder="mysite" aria-label="Site name" />
        <.button_group_text>{".com"}</.button_group_text>
      </.button_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ buttonGroupWithInput() {
	<div id="example" class="flex flex-col items-start gap-6 p-6">
		@ui.ButtonGroup(ui.ButtonGroupProps{
			Label: "Search",
			Class: "w-full max-w-sm",
			Attrs: templ.Attributes{"id": "group-search"},
		}) {
			@ui.Input(ui.InputProps{
				Attrs: templ.Attributes{
					"placeholder": "Search…",
					"aria-label":  "Search",
				},
			})
			@ui.Button(ui.ButtonProps{Variant: "outline", Size: "icon", Label: "Search"}) {
				@ui.Icon(ui.IconProps{Name: "search"})
			}
		}
		@ui.ButtonGroup(ui.ButtonGroupProps{
			Label: "Web address",
			Class: "w-full max-w-sm",
			Attrs: templ.Attributes{"id": "group-address"},
		}) {
			@ui.ButtonGroupText(ui.PartProps{}) {
				https://
			}
			@ui.Input(ui.InputProps{
				Attrs: templ.Attributes{
					"placeholder": "mysite",
					"aria-label":  "Site name",
				},
			})
			@ui.ButtonGroupText(ui.PartProps{}) {
				.com
			}
		}
	</div>
}
```

### With an input group

A field with an icon inside, joined to buttons.

```elixir
defmodule MyAppWeb.ButtonGroupInputGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.ButtonGroup
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm p-6">
      <.button_group class="w-full" label="Search contacts">
        <.input_group>
          <.input_group_addon><.icon name="search" /></.input_group_addon>
          <.input_group_input
            aria-label="Search contacts"
            placeholder="Name or number"
          />
        </.input_group>
        <.button variant="outline">Search</.button>
      </.button_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ buttonGroupInputGroup() {
	<div id="example" class="w-full max-w-sm p-6">
		@ui.ButtonGroup(ui.ButtonGroupProps{Class: "w-full", Label: "Search contacts"}) {
			@ui.InputGroup(ui.InputGroupProps{}) {
				@ui.InputGroupAddon(ui.InputGroupAddonProps{}) {
					@ui.Icon(ui.IconProps{Name: "search"})
				}
				@ui.InputGroupInput(ui.InputGroupInputProps{
					Attrs: templ.Attributes{
						"aria-label":  "Search contacts",
						"placeholder": "Name or number",
					},
				})
			}
			@ui.Button(ui.ButtonProps{Variant: "outline"}) {
				Search
			}
		}
	</div>
}
```

### With a dropdown menu

A main action with more in a menu.

```elixir
defmodule MyAppWeb.ButtonGroupWithDropdown do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ButtonGroup
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.button_group id="group-dropdown" label="Follow">
        <.button variant="outline">Follow</.button>
        <.dropdown_menu id="group-dropdown-menu">
          <.dropdown_menu_trigger>
            <.button variant="outline" size="icon" label="More options">
              <.icon name="chevron-down" />
            </.button>
          </.dropdown_menu_trigger>
          <.dropdown_menu_content class="w-52">
            <.dropdown_menu_item>Mute conversation</.dropdown_menu_item>
            <.dropdown_menu_item>Mark as read</.dropdown_menu_item>
            <.dropdown_menu_separator />
            <.dropdown_menu_item variant="destructive">
              Block user
            </.dropdown_menu_item>
          </.dropdown_menu_content>
        </.dropdown_menu>
      </.button_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ buttonGroupWithDropdown() {
	<div id="example" class="p-6">
		@ui.ButtonGroup(ui.ButtonGroupProps{Label: "Follow", Attrs: templ.Attributes{"id": "group-dropdown"}}) {
			@ui.Button(ui.ButtonProps{Variant: "outline"}) {
				Follow
			}
			@ui.DropdownMenu(ui.DropdownMenuProps{ID: "group-dropdown-menu"}) {
				@ui.DropdownMenuTrigger(ui.DropdownMenuTriggerProps{}) {
					@ui.Button(ui.ButtonProps{Variant: "outline", Size: "icon", Label: "More options"}) {
						@ui.Icon(ui.IconProps{Name: "chevron-down"})
					}
				}
				@ui.DropdownMenuContent(ui.DropdownMenuContentProps{Class: "w-52"}) {
					@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
						Mute conversation
					}
					@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
						Mark as read
					}
					@ui.DropdownMenuSeparator(ui.PartProps{})
					@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Variant: "destructive"}) {
						Block user
					}
				}
			}
		}
	</div>
}
```

### With a select

A currency picker joined to an amount.

```elixir
defmodule MyAppWeb.ButtonGroupSelect do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ButtonGroup
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Select

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm p-6">
      <.button_group class="w-full" label="Amount to send">
        <.button_group_text>
          <label for="group-amount">Amount</label>
        </.button_group_text>
        <.input id="group-amount" name="amount" inputmode="numeric" placeholder="45,000" />
        <.select
          id="group-currency"
          name="currency"
          label="Currency"
          value="TZS"
          options={[{"TZS", "TZS"}, {"KES", "KES"}, {"UGX", "UGX"}, {"USD", "USD"}]}
        />
      </.button_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ buttonGroupSelect() {
	<div id="example" class="w-full max-w-sm p-6">
		@ui.ButtonGroup(ui.ButtonGroupProps{Class: "w-full", Label: "Amount to send"}) {
			@ui.ButtonGroupText(ui.PartProps{}) {
				<label for="group-amount">Amount</label>
			}
			@ui.Input(ui.InputProps{
				Control: ui.Control{ID: "group-amount", Name: "amount"},
				Attrs: templ.Attributes{
					"inputmode":   "numeric",
					"placeholder": "45,000",
				},
			})
			@ui.Select(ui.SelectProps{
				Control: ui.Control{ID: "group-currency", Name: "currency", Value: "TZS"},
				Label:   "Currency",
				Options: []ui.SelectOption{
					{Label: "TZS", Value: "TZS"},
					{Label: "KES", Value: "KES"},
					{Label: "UGX", Value: "UGX"},
					{Label: "USD", Value: "USD"},
				},
			})
		}
	</div>
}
```

### With a popover

The second button opens more settings beside it.

```elixir
defmodule MyAppWeb.ButtonGroupPopover do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.ButtonGroup
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Popover

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-6">
      <.button_group label="Call actions">
        <.button variant="outline"><.icon name="phone" />Call</.button>
        <.popover id="group-popover">
          <.popover_trigger
            for="group-popover"
            variant="outline"
            size="icon"
            label="Call options"
          >
            <.icon name="chevron-down" />
          </.popover_trigger>
          <.popover_content for="group-popover" align="end" class="w-64 text-sm">
            Calls go out from your company number.
          </.popover_content>
        </.popover>
      </.button_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ buttonGroupPopover() {
	<div id="example" class="flex justify-center p-6">
		@ui.ButtonGroup(ui.ButtonGroupProps{Label: "Call actions"}) {
			@ui.Button(ui.ButtonProps{Variant: "outline"}) {
				@ui.Icon(ui.IconProps{Name: "phone"})
				Call
			}
			@ui.Popover(ui.PopoverProps{ID: "group-popover"}) {
				@ui.PopoverTrigger(ui.PopoverTriggerProps{
					For:     "group-popover",
					Variant: "outline",
					Size:    "icon",
					Label:   "Call options",
				}) {
					@ui.Icon(ui.IconProps{Name: "chevron-down"})
				}
				@ui.PopoverContent(ui.PopoverContentProps{For: "group-popover", Align: "end", Class: "w-64 text-sm"}) {
					Calls go out from your company number.
				}
			}
		}
	</div>
}
```

### Right to left

The rounded ends follow the direction.

```elixir
defmodule MyAppWeb.ButtonGroupRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.ButtonGroup

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="flex justify-center p-6">
      <.button_group label="Message actions">
        <.button variant="outline">Reply</.button>
        <.button variant="outline">Forward</.button>
        <.button variant="outline">Delete</.button>
      </.button_group>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ buttonGroupRTL() {
	<div id="example" dir="rtl" class="flex justify-center p-6">
		@ui.ButtonGroup(ui.ButtonGroupProps{Label: "Message actions"}) {
			@ui.Button(ui.ButtonProps{Variant: "outline"}) {
				Reply
			}
			@ui.Button(ui.ButtonProps{Variant: "outline"}) {
				Forward
			}
			@ui.Button(ui.ButtonProps{Variant: "outline"}) {
				Delete
			}
		}
	</div>
}
```

## About

Markup only, no JavaScript. The group is a `role="group"` that merges the
borders and the radii of its children: every child but the first loses its
start edge's radius and border, every child but the last loses its end edge's
radius, so only the outer corners stay round.

    <.button_group label="Page actions">
      <.button variant="outline">Archive</.button>
      <.button variant="outline">Report</.button>
      <.button_group_separator />
      <.button variant="outline">Snooze</.button>
    </.button_group>

`orientation="vertical"` stacks them. A group inside a group is spaced by a
gap (a split button beside another). An `<input>` among the children takes the
free width. A `dropdown_menu` among the children is merged too: its button
loses the same radius and border as a direct child's would.

`label` is the group's accessible name (`aria-label`); give one whenever the
buttons need a shared context ("Text formatting").

`button_group_text/1` is a bordered label (a unit, a protocol) and
`button_group_separator/1` a divider that is visible between two buttons
without a border of their own.

## API Reference

### `<.button_group>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `orientation` | `"horizontal" \| "vertical"` | `"horizontal"` |  |
| `label` | `string` | `nil` | The group's accessible name (`aria-label`). Recommended. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.button_group_text>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.button_group_separator>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `orientation` | `"horizontal" \| "vertical"` | `"vertical"` | The line's direction. A vertical line sits between buttons of a horizontal group. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## API Reference (Go)

### `ui.ButtonGroup`

`ButtonGroup(p ButtonGroupProps)`

ButtonGroup renders a role="group" that merges borders and corners of its children.

| Field | Type | Description |
| --- | --- | --- |
| `Orientation` | `string` | horizontal (the default) or vertical. |
| `Label` | `string` | Label is the group's accessible name (aria-label). |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ButtonGroupText`

`ButtonGroupText(p PartProps)`

ButtonGroupText is a bordered label inside a ButtonGroup.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ButtonGroupSeparator`

`ButtonGroupSeparator(p ButtonGroupSeparatorProps)`

ButtonGroupSeparator draws a visible divider between borderless buttons.

| Field | Type | Description |
| --- | --- | --- |
| `Orientation` | `string` | vertical (the default) or horizontal. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ButtonGroupClasses`

`ButtonGroupClasses(orientation string) (string, error)`

ButtonGroupClasses returns the classes of a ButtonGroup for the given orientation.

## Keyboard

Pattern: none

No keys of its own. Each button, input and menu in the group keeps its own;
