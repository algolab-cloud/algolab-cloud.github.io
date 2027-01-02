# Dropdown Menu Extras

Checkbox items, radio items and sub-menus for the dropdown menu, with the server able to set what is checked.

```elixir
defmodule MyAppWeb.DropdownMenuExtrasCheckboxItems do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.DropdownMenuExtras
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Button

  def mount(socket), do: {:ok, assign(socket, tick: 0, last: nil, changes: 0)}

  def handle_event("toggle", %{"item" => item, "checked" => checked}, socket) do
    {:noreply, assign(socket, last: {item, checked}, changes: socket.assigns.changes + 1)}
  end

  defp state_text(true), do: "on"
  defp state_text(false), do: "off"

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4" data-tick={@tick}>
      <.dropdown_menu id="view-menu">
        <.dropdown_menu_trigger>
          <.button variant="outline" id="view-menu-button">
            Open
            <.icon name="chevron-down" class="size-4 opacity-50" />
          </.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content class="w-56">
          <.dropdown_menu_label>Appearance</.dropdown_menu_label>
          <.dropdown_menu_separator />
          <.dropdown_menu_checkbox_item
            value="status_bar"
            checked
            on_change="toggle"
            target={@myself}
          >
            Status Bar
          </.dropdown_menu_checkbox_item>
          <.dropdown_menu_checkbox_item value="activity_bar" disabled>
            Activity Bar
          </.dropdown_menu_checkbox_item>
          <.dropdown_menu_checkbox_item value="panel" on_change="toggle" target={@myself}>
            Panel
          </.dropdown_menu_checkbox_item>
        </.dropdown_menu_content>
      </.dropdown_menu>
      <p id="view-menu-last" class="text-sm text-muted-foreground" data-count={@changes}>
        {if @last,
          do:
            gettext("%{item} is %{state}",
              item: elem(@last, 0),
              state: state_text(elem(@last, 1))
            ),
          else: "Nothing changed yet"}
      </p>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDropdownMenuExtrasCheckboxItems() Example { return &dropdownExtrasCheckbox{} }

type dropdownExtrasCheckbox struct {
	count   int
	last    string
	checked bool
	changes int
}

func (d *dropdownExtrasCheckbox) tick(n int) { d.count = n }

func (d *dropdownExtrasCheckbox) handle(e *Event) {
	if e.Name == "toggle" {
		d.last = e.get("item")
		d.checked = e.get("checked") == "true"
		d.changes++
	}
}

templ (d *dropdownExtrasCheckbox) view() {
	<div id="example" class="flex flex-col items-start gap-4" data-tick={ strconv.Itoa(d.count) }>
		@ui.DropdownMenu(ui.DropdownMenuProps{ID: "view-menu"}) {
			@ui.DropdownMenuTrigger(ui.DropdownMenuTriggerProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline", ID: "view-menu-button"}) {
					Open
					@ui.Icon(ui.IconProps{Name: "chevron-down", Class: "size-4 opacity-50"})
				}
			}
			@ui.DropdownMenuContent(ui.DropdownMenuContentProps{Class: "w-56"}) {
				@ui.DropdownMenuLabel(ui.DropdownMenuLabelProps{}) {
					Appearance
				}
				@ui.DropdownMenuSeparator(ui.PartProps{})
				@ui.DropdownMenuCheckboxItem(ui.DropdownMenuCheckboxItemProps{
					Value:    "status_bar",
					Checked:  true,
					OnChange: moja.Post("toggle"),
				}) {
					Status Bar
				}
				@ui.DropdownMenuCheckboxItem(ui.DropdownMenuCheckboxItemProps{
					Value:    "activity_bar",
					Disabled: true,
				}) {
					Activity Bar
				}
				@ui.DropdownMenuCheckboxItem(ui.DropdownMenuCheckboxItemProps{
					Value:    "panel",
					OnChange: moja.Post("toggle"),
				}) {
					Panel
				}
			}
		}
		<p id="view-menu-last" class="text-sm text-muted-foreground" data-count={ strconv.Itoa(d.changes) }>
			if d.last != "" {
				if d.checked {
					{ fmt.Sprintf("%v is %v", d.last, "on") }
				} else {
					{ fmt.Sprintf("%v is %v", d.last, "off") }
				}
			} else {
				Nothing changed yet
			}
		</p>
	</div>
}
```

## Installation

```bash
mix moja_ui.add dropdown_menu_extras
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.dropdown_menu id="view">
  <.dropdown_menu_trigger><.button>View</.button></.dropdown_menu_trigger>
  <.dropdown_menu_content>
    <.dropdown_menu_checkbox_item value="status" checked={@status} on_change="toggle">Status bar</.dropdown_menu_checkbox_item>
  </.dropdown_menu_content>
</.dropdown_menu>
```

These parts go inside `dropdown_menu_content`.

## Composition

```text
dropdown_menu_content
├─ dropdown_menu_checkbox_item
├─ dropdown_menu_radio_group
│  └─ dropdown_menu_radio_item
└─ dropdown_menu_sub
   ├─ dropdown_menu_sub_trigger
   └─ dropdown_menu_sub_content
```

## Accessibility

The items announce whether they are checked.

## Examples

### Radio items

One choice from a set, kept on the server.

```elixir
defmodule MyAppWeb.DropdownMenuExtrasRadioGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.DropdownMenuExtras
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Button

  def mount(socket), do: {:ok, assign(socket, tick: 0, position: "bottom", changes: 0)}

  def handle_event("position", %{"group" => "position", "value" => value}, socket) do
    {:noreply, assign(socket, position: value, changes: socket.assigns.changes + 1)}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4">
      <.dropdown_menu id="position-menu">
        <.dropdown_menu_trigger>
          <.button variant="outline" id="position-menu-button">
            Open
            <.icon name="chevron-down" class="size-4 opacity-50" />
          </.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content class="w-56">
          <.dropdown_menu_label>Panel Position</.dropdown_menu_label>
          <.dropdown_menu_separator />
          <.dropdown_menu_radio_group
            name="position"
            value="bottom"
            on_change="position"
            target={@myself}
          >
            <.dropdown_menu_radio_item value="top">
              Top
            </.dropdown_menu_radio_item>
            <.dropdown_menu_radio_item value="bottom">
              Bottom
            </.dropdown_menu_radio_item>
            <.dropdown_menu_radio_item value="right">
              Right
            </.dropdown_menu_radio_item>
          </.dropdown_menu_radio_group>
        </.dropdown_menu_content>
      </.dropdown_menu>
      <p id="position-menu-chosen" class="text-sm text-muted-foreground" data-count={@changes}>
        {gettext("Position: %{value}", value: @position)}
      </p>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDropdownMenuExtrasRadioGroup() Example { return &dropdownExtrasRadio{position: "bottom"} }

type dropdownExtrasRadio struct {
	position string
	changes  int
}

func (d *dropdownExtrasRadio) handle(e *Event) {
	if e.Name == "position" && e.get("group") == "position" {
		d.position = e.get("value")
		d.changes++
	}
}

templ (d *dropdownExtrasRadio) view() {
	<div id="example" class="flex flex-col items-start gap-4">
		@ui.DropdownMenu(ui.DropdownMenuProps{ID: "position-menu"}) {
			@ui.DropdownMenuTrigger(ui.DropdownMenuTriggerProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline", ID: "position-menu-button"}) {
					Open
					@ui.Icon(ui.IconProps{Name: "chevron-down", Class: "size-4 opacity-50"})
				}
			}
			@ui.DropdownMenuContent(ui.DropdownMenuContentProps{Class: "w-56"}) {
				@ui.DropdownMenuLabel(ui.DropdownMenuLabelProps{}) {
					Panel Position
				}
				@ui.DropdownMenuSeparator(ui.PartProps{})
				@ui.DropdownMenuRadioGroup(ui.DropdownMenuRadioGroupProps{
					Name:     "position",
					Value:    "bottom",
					OnChange: moja.Post("position"),
				}) {
					@ui.DropdownMenuRadioItem(ui.DropdownMenuRadioItemProps{Value: "top"}) {
						Top
					}
					@ui.DropdownMenuRadioItem(ui.DropdownMenuRadioItemProps{Value: "bottom"}) {
						Bottom
					}
					@ui.DropdownMenuRadioItem(ui.DropdownMenuRadioItemProps{Value: "right"}) {
						Right
					}
				}
			}
		}
		<p id="position-menu-chosen" class="text-sm text-muted-foreground" data-count={ strconv.Itoa(d.changes) }>
			{ fmt.Sprintf("Position: %v", d.position) }
		</p>
	</div>
}
```

### Sub-menus

Menus inside a menu.

```elixir
defmodule MyAppWeb.DropdownMenuExtrasSubMenu do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.DropdownMenuExtras
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Button

  def mount(socket), do: {:ok, assign(socket, tick: 0, chosen: nil, count: 0)}

  def handle_event("choose", %{"value" => value}, socket) do
    {:noreply, assign(socket, chosen: value, count: socket.assigns.count + 1)}
  end

  # Shortcut hints are key symbols, the same in every language, so they are
  # not translated.
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4" data-tick={@tick}>
      <.dropdown_menu id="tools-menu">
        <.dropdown_menu_trigger>
          <.button variant="outline" id="tools-menu-button">
            Open
            <.icon name="chevron-down" class="size-4 opacity-50" />
          </.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content class="w-56">
          <.dropdown_menu_item on_select="choose" value="new_tab" target={@myself}>
            New Tab
            <.dropdown_menu_shortcut>{"⌘T"}</.dropdown_menu_shortcut>
          </.dropdown_menu_item>
          <.dropdown_menu_item on_select="choose" value="new_window" target={@myself}>
            New Window
            <.dropdown_menu_shortcut>{"⌘N"}</.dropdown_menu_shortcut>
          </.dropdown_menu_item>
          <.dropdown_menu_separator />
          <.dropdown_menu_sub>
            <.dropdown_menu_sub_trigger>
              More Tools
            </.dropdown_menu_sub_trigger>
            <.dropdown_menu_sub_content class="w-52">
              <.dropdown_menu_item on_select="choose" value="save_page" target={@myself}>
                Save Page...
                <.dropdown_menu_shortcut>{"⌘S"}</.dropdown_menu_shortcut>
              </.dropdown_menu_item>
              <.dropdown_menu_item on_select="choose" value="shortcut" target={@myself}>
                Create Shortcut...
              </.dropdown_menu_item>
              <.dropdown_menu_separator />
              <.dropdown_menu_sub>
                <.dropdown_menu_sub_trigger>
                  Developer
                </.dropdown_menu_sub_trigger>
                <.dropdown_menu_sub_content>
                  <.dropdown_menu_item on_select="choose" value="inspect" target={@myself}>
                    Inspect
                  </.dropdown_menu_item>
                  <.dropdown_menu_item on_select="choose" value="console" target={@myself}>
                    Console
                  </.dropdown_menu_item>
                </.dropdown_menu_sub_content>
              </.dropdown_menu_sub>
            </.dropdown_menu_sub_content>
          </.dropdown_menu_sub>
          <.dropdown_menu_separator />
          <.dropdown_menu_item on_select="choose" value="settings" target={@myself}>
            Settings
          </.dropdown_menu_item>
        </.dropdown_menu_content>
      </.dropdown_menu>
      <p id="tools-menu-chosen" class="text-sm text-muted-foreground" data-count={@count}>
        {if @chosen,
          do: gettext("Chosen: %{value}", value: @chosen),
          else: "Nothing chosen yet"}
      </p>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDropdownMenuExtrasSubMenu() Example { return &dropdownExtrasSubMenu{} }

type dropdownExtrasSubMenu struct {
	ticks  int
	chosen string
	count  int
}

func (d *dropdownExtrasSubMenu) tick(n int) { d.ticks = n }

func (d *dropdownExtrasSubMenu) handle(e *Event) {
	if e.Name == "choose" {
		d.chosen = e.get("value")
		d.count++
	}
}

templ (d *dropdownExtrasSubMenu) view() {
	<div id="example" class="flex flex-col items-start gap-4" data-tick={ strconv.Itoa(d.ticks) }>
		@ui.DropdownMenu(ui.DropdownMenuProps{ID: "tools-menu"}) {
			@ui.DropdownMenuTrigger(ui.DropdownMenuTriggerProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline", ID: "tools-menu-button"}) {
					Open
					@ui.Icon(ui.IconProps{Name: "chevron-down", Class: "size-4 opacity-50"})
				}
			}
			@ui.DropdownMenuContent(ui.DropdownMenuContentProps{Class: "w-56"}) {
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{OnSelect: moja.Post("choose"), Value: "new_tab"}) {
					New Tab
					@ui.DropdownMenuShortcut(ui.PartProps{}) {
						⌘T
					}
				}
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{OnSelect: moja.Post("choose"), Value: "new_window"}) {
					New Window
					@ui.DropdownMenuShortcut(ui.PartProps{}) {
						⌘N
					}
				}
				@ui.DropdownMenuSeparator(ui.PartProps{})
				@ui.DropdownMenuSub(ui.PartProps{}) {
					@ui.DropdownMenuSubTrigger(ui.DropdownMenuSubTriggerProps{}) {
						More Tools
					}
					@ui.DropdownMenuSubContent(ui.DropdownMenuSubContentProps{Class: "w-52"}) {
						@ui.DropdownMenuItem(ui.DropdownMenuItemProps{OnSelect: moja.Post("choose"), Value: "save_page"}) {
							Save Page...
							@ui.DropdownMenuShortcut(ui.PartProps{}) {
								⌘S
							}
						}
						@ui.DropdownMenuItem(ui.DropdownMenuItemProps{OnSelect: moja.Post("choose"), Value: "shortcut"}) {
							Create Shortcut...
						}
						@ui.DropdownMenuSeparator(ui.PartProps{})
						@ui.DropdownMenuSub(ui.PartProps{}) {
							@ui.DropdownMenuSubTrigger(ui.DropdownMenuSubTriggerProps{}) {
								Developer
							}
							@ui.DropdownMenuSubContent(ui.DropdownMenuSubContentProps{}) {
								@ui.DropdownMenuItem(ui.DropdownMenuItemProps{OnSelect: moja.Post("choose"), Value: "inspect"}) {
									Inspect
								}
								@ui.DropdownMenuItem(ui.DropdownMenuItemProps{OnSelect: moja.Post("choose"), Value: "console"}) {
									Console
								}
							}
						}
					}
				}
				@ui.DropdownMenuSeparator(ui.PartProps{})
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{OnSelect: moja.Post("choose"), Value: "settings"}) {
					Settings
				}
			}
		}
		<p id="tools-menu-chosen" class="text-sm text-muted-foreground" data-count={ strconv.Itoa(d.count) }>
			if d.chosen != "" {
				{ fmt.Sprintf("Chosen: %v", d.chosen) }
			} else {
				Nothing chosen yet
			}
		</p>
	</div>
}
```

### State set by the server

The server changes what is ticked while the menu is in use.

```elixir
defmodule MyAppWeb.DropdownMenuExtrasServerState do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.DropdownMenuExtras
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Button

  def mount(socket),
    do: {:ok, assign(socket, tick: 0, ruler: false, theme: "system", changes: 0)}

  def handle_event("ruler", %{"checked" => checked}, socket) do
    {:noreply, assign(socket, ruler: checked, changes: socket.assigns.changes + 1)}
  end

  def handle_event("theme", %{"value" => value}, socket) do
    {:noreply, assign(socket, theme: value, changes: socket.assigns.changes + 1)}
  end

  # The server changes the state itself: no change event comes back.
  def handle_event("set", %{"ruler" => ruler, "theme" => theme}, socket) do
    {:noreply, assign(socket, ruler: ruler == "true", theme: theme)}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4" data-tick={@tick}>
      <.dropdown_menu
        id="server-menu"
        {dropdown_menu_state(checked: %{"ruler" => @ruler}, values: %{"theme" => @theme})}
      >
        <.dropdown_menu_trigger>
          <.button variant="outline" id="server-menu-button">
            View
            <.icon name="chevron-down" class="size-4 opacity-50" />
          </.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content class="w-56">
          <.dropdown_menu_checkbox_item
            value="ruler"
            checked={@ruler}
            on_change="ruler"
            target={@myself}
          >
            Show Ruler
          </.dropdown_menu_checkbox_item>
          <.dropdown_menu_separator />
          <.dropdown_menu_label>Theme</.dropdown_menu_label>
          <.dropdown_menu_radio_group
            name="theme"
            value={@theme}
            on_change="theme"
            target={@myself}
          >
            <.dropdown_menu_radio_item value="light">
              Light
            </.dropdown_menu_radio_item>
            <.dropdown_menu_radio_item value="dark">
              Dark
            </.dropdown_menu_radio_item>
            <.dropdown_menu_radio_item value="system">
              System
            </.dropdown_menu_radio_item>
          </.dropdown_menu_radio_group>
        </.dropdown_menu_content>
      </.dropdown_menu>
      <div class="flex flex-wrap gap-2">
        <.button
          id="server-set-on"
          variant="outline"
          size="sm"
          phx-click="set"
          phx-value-ruler="true"
          phx-value-theme="dark"
          phx-target={@myself}
        >
          Ruler on, theme dark
        </.button>
        <.button
          id="server-set-off"
          variant="outline"
          size="sm"
          phx-click="set"
          phx-value-ruler="false"
          phx-value-theme="light"
          phx-target={@myself}
        >
          Ruler off, theme light
        </.button>
      </div>
      <p id="server-state" class="text-sm text-muted-foreground">
        {gettext("Ruler: %{ruler}, theme: %{theme}",
          ruler: to_string(@ruler),
          theme: @theme
        )}
      </p>
      <p id="server-changes" class="text-sm text-muted-foreground" data-count={@changes}>
        {gettext("Changes made in the menu: %{count}", count: @changes)}
      </p>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDropdownMenuExtrasServerState() Example { return &dropdownExtrasServerState{theme: "system"} }

type dropdownExtrasServerState struct {
	ticks   int
	ruler   bool
	theme   string
	changes int
}

func (d *dropdownExtrasServerState) tick(n int) { d.ticks = n }

func (d *dropdownExtrasServerState) handle(e *Event) {
	switch e.Name {
	case "ruler":
		d.ruler = e.get("checked") == "true"
		d.changes++
	case "theme":
		d.theme = e.get("value")
		d.changes++
	case "set":
		d.ruler = e.get("ruler") == "true"
		d.theme = e.get("theme")
	}
}

templ (d *dropdownExtrasServerState) view() {
	<div id="example" class="flex flex-col items-start gap-4" data-tick={ strconv.Itoa(d.ticks) }>
		@ui.DropdownMenu(ui.DropdownMenuProps{
			ID: "server-menu",
			Attrs: ui.DropdownMenuState(ui.DropdownMenuStateProps{
				Checked: map[string]bool{"ruler": d.ruler},
				Values:  map[string]string{"theme": d.theme},
			}),
		}) {
			@ui.DropdownMenuTrigger(ui.DropdownMenuTriggerProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline", ID: "server-menu-button"}) {
					View
					@ui.Icon(ui.IconProps{Name: "chevron-down", Class: "size-4 opacity-50"})
				}
			}
			@ui.DropdownMenuContent(ui.DropdownMenuContentProps{Class: "w-56"}) {
				@ui.DropdownMenuCheckboxItem(ui.DropdownMenuCheckboxItemProps{
					Value:    "ruler",
					Checked:  d.ruler,
					OnChange: moja.Post("ruler"),
				}) {
					Show Ruler
				}
				@ui.DropdownMenuSeparator(ui.PartProps{})
				@ui.DropdownMenuLabel(ui.DropdownMenuLabelProps{}) {
					Theme
				}
				@ui.DropdownMenuRadioGroup(ui.DropdownMenuRadioGroupProps{
					Name:     "theme",
					Value:    d.theme,
					OnChange: moja.Post("theme"),
				}) {
					@ui.DropdownMenuRadioItem(ui.DropdownMenuRadioItemProps{Value: "light"}) {
						Light
					}
					@ui.DropdownMenuRadioItem(ui.DropdownMenuRadioItemProps{Value: "dark"}) {
						Dark
					}
					@ui.DropdownMenuRadioItem(ui.DropdownMenuRadioItemProps{Value: "system"}) {
						System
					}
				}
			}
		}
		<div class="flex flex-wrap gap-2">
			@ui.Button(ui.ButtonProps{
				ID: "server-set-on", Variant: "outline", Size: "sm",
				Attrs: moja.Attrs(moja.OnClick(moja.Post("set")), templ.Attributes{
					"phx-value-ruler": "true",
					"phx-value-theme": "dark",
				}),
			}) {
				Ruler on, theme dark
			}
			@ui.Button(ui.ButtonProps{
				ID: "server-set-off", Variant: "outline", Size: "sm",
				Attrs: moja.Attrs(moja.OnClick(moja.Post("set")), templ.Attributes{
					"phx-value-ruler": "false",
					"phx-value-theme": "light",
				}),
			}) {
				Ruler off, theme light
			}
		</div>
		<p id="server-state" class="text-sm text-muted-foreground">
			{ fmt.Sprintf("Ruler: %v, theme: %v", strconv.FormatBool(d.ruler), d.theme) }
		</p>
		<p id="server-changes" class="text-sm text-muted-foreground" data-count={ strconv.Itoa(d.changes) }>
			{ fmt.Sprintf("Changes made in the menu: %v", d.changes) }
		</p>
	</div>
}
```

## About

Built on UI SDK's menu (`import "moja_ui/menu_extras"`, which loads the same
`menu` module as the dropdown menu and adds the two small pieces below). These
parts live inside `dropdown_menu/1`'s wrapper. They are separate function
components so `dropdown_menu.ex` stays as it is. `dropdown_menu_shortcut/1` is
not repeated here: it already is in `MojaUI.Components.DropdownMenu`.

    <.dropdown_menu id="view" {dropdown_menu_state(checked: %{"ruler" => @ruler})}>
      <.dropdown_menu_trigger>
        <.button variant="outline">View</.button>
      </.dropdown_menu_trigger>
      <.dropdown_menu_content class="w-56">
        <.dropdown_menu_checkbox_item value="ruler" checked={@ruler} on_change="toggle">
          Show ruler
        </.dropdown_menu_checkbox_item>
        <.dropdown_menu_separator />
        <.dropdown_menu_radio_group name="theme" value="system" on_change="theme">
          <.dropdown_menu_radio_item value="light">Light</.dropdown_menu_radio_item>
          <.dropdown_menu_radio_item value="dark">Dark</.dropdown_menu_radio_item>
          <.dropdown_menu_radio_item value="system">System</.dropdown_menu_radio_item>
        </.dropdown_menu_radio_group>
        <.dropdown_menu_sub>
          <.dropdown_menu_sub_trigger>More</.dropdown_menu_sub_trigger>
          <.dropdown_menu_sub_content>
            <.dropdown_menu_item>Item</.dropdown_menu_item>
          </.dropdown_menu_sub_content>
        </.dropdown_menu_sub>
      </.dropdown_menu_content>
    </.dropdown_menu>

### What the server sees

`on_change` takes an event name or a `%JS{}`, as everywhere in mojaui, and
`target` is its `phx-target`.

  * A checkbox item sends `%{"id" => menu_id, "item" => value, "checked" => boolean}`.
  * A radio group sends `%{"id" => menu_id, "group" => name, "value" => value}`.

`id` is the logical id of the surrounding `dropdown_menu/1` (or of a
context menu or a menubar). The menu stays open after either choice, as in
shadcn/ui.

### Setting the state from the server

A menu's inside is fixed once it has mounted, so a checked state the server
changes later travels on the wrapper: spread `dropdown_menu_state/1` on
`dropdown_menu/1`. The browser writes it to the items as attributes, which fire
no event, so the server never gets its own change back. Without it, an item
keeps whatever the user last chose (`checked` and `value` are then only the
starting state).

## API Reference

### `<.dropdown_menu_checkbox_item>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `value` (Required) | `string` | `—` | Names the item: the `"item"` of `on_change` and the key in `dropdown_menu_state/1`. |
| `checked` | `boolean` | `false` | Whether the item starts checked. Later changes from the server: `dropdown_menu_state/1`. |
| `on_change` | `any` | `nil` | Event name or `%JS{}`; receives `%{"id" => menu_id, "item" => value, "checked" => boolean}`. |
| `target` | `any` | `nil` | `phx-target` for `on_change`. |
| `disabled` | `boolean` | `false` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.dropdown_menu_radio_group>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `name` (Required) | `string` | `—` | Names the group: the `"group"` of `on_change` and the key in `dropdown_menu_state/1`. |
| `value` | `string` | `nil` | The value chosen at first. Later changes from the server: `dropdown_menu_state/1`. |
| `on_change` | `any` | `nil` | Event name or `%JS{}`; receives `%{"id" => menu_id, "group" => name, "value" => value}`. |
| `target` | `any` | `nil` | `phx-target` for `on_change`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.dropdown_menu_radio_item>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `value` (Required) | `string` | `—` |  |
| `disabled` | `boolean` | `false` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.dropdown_menu_sub>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.dropdown_menu_sub_trigger>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `inset` | `boolean` | `false` | Indents the text, to line up with items that have an icon. |
| `disabled` | `boolean` | `false` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.dropdown_menu_sub_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `side_offset` | `integer` | `0` | The gap between the trigger and the sub-menu, in px. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## API Reference (Go)

### `ui.DropdownMenuCheckboxItem`

`DropdownMenuCheckboxItem(p DropdownMenuCheckboxItemProps)`

DropdownMenuCheckboxItem is a toggleable menu item that keeps the menu open.

| Field | Type | Description |
| --- | --- | --- |
| `Value` | `string` |  |
| `Checked` | `bool` |  |
| `OnChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Disabled` | `bool` | Whether it is switched off. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.DropdownMenuRadioGroup`

`DropdownMenuRadioGroup(p DropdownMenuRadioGroupProps)`

DropdownMenuRadioGroup groups DropdownMenuRadioItem choices so one is chosen.

| Field | Type | Description |
| --- | --- | --- |
| `Name` | `string` |  |
| `Value` | `string` |  |
| `OnChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.DropdownMenuRadioItem`

`DropdownMenuRadioItem(p DropdownMenuRadioItemProps)`

DropdownMenuRadioItem is one choice inside a DropdownMenuRadioGroup.

| Field | Type | Description |
| --- | --- | --- |
| `Value` | `string` |  |
| `Disabled` | `bool` | Whether it is switched off. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.DropdownMenuSub`

`DropdownMenuSub(p PartProps)`

DropdownMenuSub wraps a DropdownMenuSubTrigger and DropdownMenuSubContent.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.DropdownMenuSubTrigger`

`DropdownMenuSubTrigger(p DropdownMenuSubTriggerProps)`

DropdownMenuSubTrigger opens its sibling DropdownMenuSubContent.

| Field | Type | Description |
| --- | --- | --- |
| `Inset` | `bool` | Indents the text, to line up with items that have an icon. |
| `Disabled` | `bool` | Whether it is switched off. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.DropdownMenuSubContent`

`DropdownMenuSubContent(p DropdownMenuSubContentProps)`

DropdownMenuSubContent is the floating panel of a sub-menu.

| Field | Type | Description |
| --- | --- | --- |
| `SideOffset` | `int` | The gap between the trigger and the sub-menu, in px. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.DropdownMenuStateProps`

DropdownMenuStateProps carries server-controlled checkbox and radio states to a DropdownMenu wrapper.

| Field | Type | Description |
| --- | --- | --- |
| `Checked` | `map[string]bool` | Checked maps checkbox item values to their checked state. |
| `Values` | `map[string]string` | Values maps radio group names to their chosen value. |

### `ui.DropdownMenuState`

`DropdownMenuState(p DropdownMenuStateProps) templ.Attributes`

DropdownMenuState returns data attributes for DropdownMenuProps.Attrs so server-side state changes reach checkbox and radio items without echo.

## Keyboard

Pattern: Menu Button

| Key | Action |
| --- | --- |
| `ArrowDown`, `ArrowUp` | Moves between items, wrapping at the ends |
| `Home`, `End` | Moves to the first or the last item |
| `Enter`, `Space` | On a checkbox or radio item: toggles or chooses it and keeps the menu open |
| `ArrowRight` | On a sub-menu item: opens the sub-menu and focuses its first item (`ArrowLeft` in right-to-left text) |
| `ArrowLeft` | In a sub-menu: closes it and returns to its item (`ArrowRight` in right-to-left text) |
| `Escape` | Closes the sub-menu, or the menu from the top level, and returns focus |
| `A`–`Z`, `a`–`z` | Typeahead: moves to the next item whose name starts with the typed text |
