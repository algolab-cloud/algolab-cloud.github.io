# Button Group

Vitufe, sehemu za kuandika na maandishi vilivyounganishwa kuwa kidhibiti kimoja, vya mlalo au wima, vyenye mipaka na pembe zilizounganishwa.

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

## Usakinishaji

```bash
mix moja_ui.add button_group
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.button_group label="Vitendo vya ujumbe">
  <.button variant="outline">Jibu</.button>
  <.button variant="outline">Sambaza</.button>
</.button_group>
```

## Muundo

```text
button_group
├─ button | input | select
├─ button_group_separator
└─ button_group_text
```

## Ufikikaji

Lipe kundi `label`; lina `role="group"`. Kila kitufe ni kituo chake cha tab.

## Button group au toggle group

`button_group` ina vitendo. `toggle_group` ina chaguo linalobaki limechaguliwa.

## Mifano

### Wima

orientation="vertical" hupanga vitufe wima.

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

### Ukubwa

Vitufe vinaamua ukubwa wa kundi.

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

### Ndani ya nyingine

Makundi ndani ya kundi, yenye nafasi kati yao.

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

### Kitenganishi

button_group_separator hugawanya vitufe visivyo na mpaka wao.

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

### Kitufe kilichogawanyika

Kitendo na cha pili chembamba kando yake.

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

### Na sehemu ya kuandika na maandishi

Sehemu ya kuandika iliyounganishwa na kitufe chake.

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

### Na kikundi cha sehemu

Sehemu yenye ikoni ndani, iliyounganishwa na vitufe.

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

### Na menyu ya kushuka

Kitendo kikuu chenye vingine kwenye menyu.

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

### Na orodha

Kichagua sarafu kilichounganishwa na kiasi.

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

### Na dirisha dogo

Kitufe cha pili hufungua mipangilio zaidi kando yake.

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

### Kulia kwenda kushoto

Ncha za mviringo zinafuata mwelekeo.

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

## Kuhusu

Maandishi ya HTML tu, hakuna JavaScript. Kikundi ni `role="group"` kinachounganisha mipaka na pembe za watoto wake: kila mtoto isipokuwa wa kwanza hupoteza pembe na mpaka wa ukingo wake wa mwanzo, kila mtoto isipokuwa wa mwisho hupoteza pembe ya ukingo wake wa mwisho, kwa hiyo ni pembe za nje tu zinazobaki mviringo.

```heex
<.button_group label="Vitendo vya ukurasa">
  <.button variant="outline">Hifadhi kumbukumbu</.button>
  <.button variant="outline">Ripoti</.button>
  <.button_group_separator />
  <.button variant="outline">Ahirisha</.button>
</.button_group>
```

`orientation="vertical"` huvipanga juu ya kingine. Kikundi ndani ya kikundi hutenganishwa kwa pengo. `<input>` miongoni mwa watoto huchukua upana uliobaki. `dropdown_menu` miongoni mwa watoto nayo huunganishwa: kitufe chake hupoteza pembe na mpaka sawa na cha mtoto wa moja kwa moja.

`label` ni jina la kikundi kwa teknolojia saidizi (`aria-label`); weka moja kila vitufe vinapohitaji muktadha wa pamoja ("Mpangilio wa maandishi").

`button_group_text/1` ni lebo yenye mpaka (kipimo, itifaki) na `button_group_separator/1` ni mstari wa kugawa unaoonekana kati ya vitufe viwili visivyo na mpaka wao wenyewe.

## Marejeo ya API

### `<.button_group>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `orientation` | `"horizontal" \| "vertical"` | `"horizontal"` | `horizontal` (kawaida) au `vertical`. |
| `label` | `string` | `nil` | jina la kikundi kwa teknolojia saidizi (`aria-label`). Inapendekezwa. |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kikundi. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | vitufe, sehemu za kuandika na maandishi. |

### `<.button_group_text>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maandishi. |

### `<.button_group_separator>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `orientation` | `"horizontal" \| "vertical"` | `"vertical"` | mwelekeo wa mstari. Mstari wima uko kati ya vitufe vya kikundi cha mlalo. |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine. |

## Marejeo ya API (Go)

### `ui.ButtonGroup`

`ButtonGroup(p ButtonGroupProps)`

ButtonGroup renders a role="group" that merges borders and corners of its children.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Orientation` | `string` | `horizontal` (kawaida) au `vertical`. |
| `Label` | `string` | jina la kikundi kwa teknolojia saidizi (`aria-label`). Inapendekezwa. |
| `Class` | `string` | madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ButtonGroupText`

`ButtonGroupText(p PartProps)`

ButtonGroupText is a bordered label inside a ButtonGroup.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ButtonGroupSeparator`

`ButtonGroupSeparator(p ButtonGroupSeparatorProps)`

ButtonGroupSeparator draws a visible divider between borderless buttons.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Orientation` | `string` | mwelekeo wa mstari. Mstari wima uko kati ya vitufe vya kikundi cha mlalo. |
| `Class` | `string` | madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ButtonGroupClasses`

`ButtonGroupClasses(orientation string) (string, error)`

ButtonGroupClasses returns the classes of a ButtonGroup for the given orientation.

## Kibodi

Mtindo: hakuna

Hakuna vitufe vyake. Kila kitufe, sehemu ya kuandika na menyu kwenye kikundi huhifadhi vitufe vyake; `Tab` huvipitia kwa mpangilio.
