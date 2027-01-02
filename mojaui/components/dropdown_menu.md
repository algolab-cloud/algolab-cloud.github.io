# Dropdown Menu

A menu of actions opened from a button, with labels, groups, separators, shortcuts, links and destructive items.

```elixir
defmodule MyAppWeb.DropdownMenuBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Button

  def mount(socket), do: {:ok, assign(socket, tick: 0, chosen: nil, count: 0)}

  def handle_event("choose", %{"value" => value}, socket) do
    {:noreply, assign(socket, chosen: value, count: socket.assigns.count + 1)}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4" data-tick={@tick}>
      <.dropdown_menu id="basic-menu">
        <.dropdown_menu_trigger>
          <.button variant="outline" id="basic-menu-button">
            Open
            <.icon name="chevron-down" class="size-4 opacity-50" />
          </.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content class="w-56">
          <.dropdown_menu_label>My Account</.dropdown_menu_label>
          <.dropdown_menu_separator />
          <.dropdown_menu_item on_select="choose" value="profile" target={@myself}>
            Profile
          </.dropdown_menu_item>
          <.dropdown_menu_item on_select="choose" value="billing" target={@myself}>
            Billing
          </.dropdown_menu_item>
          <.dropdown_menu_item on_select="choose" value="team" target={@myself}>
            Team
          </.dropdown_menu_item>
          <.dropdown_menu_item on_select="choose" value="subscription" target={@myself}>
            Subscription
          </.dropdown_menu_item>
        </.dropdown_menu_content>
      </.dropdown_menu>
      <p id="basic-menu-chosen" class="text-sm text-muted-foreground" data-count={@count}>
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

func openDropdownMenuBasic() Example { return &dropdownMenuBasic{} }

type dropdownMenuBasic struct {
	ticks  int
	chosen string
	count  int
}

func (d *dropdownMenuBasic) tick(n int) { d.ticks = n }

func (d *dropdownMenuBasic) handle(e *Event) {
	if e.Name == "choose" {
		d.chosen = e.get("value")
		d.count++
	}
}

templ (d *dropdownMenuBasic) view() {
	<div id="example" class="flex flex-col items-start gap-4" data-tick={ strconv.Itoa(d.ticks) }>
		@ui.DropdownMenu(ui.DropdownMenuProps{ID: "basic-menu"}) {
			@ui.DropdownMenuTrigger(ui.DropdownMenuTriggerProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline", ID: "basic-menu-button"}) {
					Open
					@ui.Icon(ui.IconProps{Name: "chevron-down", Class: "size-4 opacity-50"})
				}
			}
			@ui.DropdownMenuContent(ui.DropdownMenuContentProps{Class: "w-56"}) {
				@ui.DropdownMenuLabel(ui.DropdownMenuLabelProps{}) {
					My Account
				}
				@ui.DropdownMenuSeparator(ui.PartProps{})
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{OnSelect: moja.Post("choose"), Value: "profile"}) {
					Profile
				}
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{OnSelect: moja.Post("choose"), Value: "billing"}) {
					Billing
				}
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{OnSelect: moja.Post("choose"), Value: "team"}) {
					Team
				}
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{OnSelect: moja.Post("choose"), Value: "subscription"}) {
					Subscription
				}
			}
		}
		<p id="basic-menu-chosen" class="text-sm text-muted-foreground" data-count={ strconv.Itoa(d.count) }>
			if d.chosen != "" {
				{ fmt.Sprintf("Chosen: %v", d.chosen) }
			} else {
				Nothing chosen yet
			}
		</p>
	</div>
}
```

## Installation

```bash
mix moja_ui.add dropdown_menu
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.dropdown_menu id="actions">
  <.dropdown_menu_trigger>
    <.button variant="outline">Actions</.button>
  </.dropdown_menu_trigger>
  <.dropdown_menu_content>
    <.dropdown_menu_item on_select="archive">Archive</.dropdown_menu_item>
  </.dropdown_menu_content>
</.dropdown_menu>
```

Checkbox, radio and submenu parts are in `dropdown_menu_extras`.

## Composition

```text
dropdown_menu
├─ dropdown_menu_trigger
└─ dropdown_menu_content
   ├─ dropdown_menu_group
   │  ├─ dropdown_menu_label
   │  └─ dropdown_menu_item
   │     └─ dropdown_menu_shortcut
   └─ dropdown_menu_separator
```

## Accessibility

`Enter` opens on the first item, the arrows move and `Escape` returns to the button.

## Dropdown menu or select

A menu runs actions. A `select` holds a value for a form.

## Examples

### Icons

An icon at the start of each item.

```elixir
defmodule MyAppWeb.DropdownMenuIcons do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-6">
      <.dropdown_menu id="menu-icons">
        <.dropdown_menu_trigger>
          <.button variant="outline">Account</.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content align="start" class="w-52">
          <.dropdown_menu_item>
            <.icon name="user" />Profile
          </.dropdown_menu_item>
          <.dropdown_menu_item>
            <.icon name="credit-card" />Billing
          </.dropdown_menu_item>
          <.dropdown_menu_item>
            <.icon name="settings" />Settings
          </.dropdown_menu_item>
          <.dropdown_menu_separator />
          <.dropdown_menu_item>
            <.icon name="log-out" />Sign out
          </.dropdown_menu_item>
        </.dropdown_menu_content>
      </.dropdown_menu>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ dropdownMenuIcons() {
	<div id="example" class="flex justify-center p-6">
		@ui.DropdownMenu(ui.DropdownMenuProps{ID: "menu-icons"}) {
			@ui.DropdownMenuTrigger(ui.DropdownMenuTriggerProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline"}) {
					Account
				}
			}
			@ui.DropdownMenuContent(ui.DropdownMenuContentProps{Align: "start", Class: "w-52"}) {
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
					@ui.Icon(ui.IconProps{Name: "user"})
					Profile
				}
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
					@ui.Icon(ui.IconProps{Name: "credit-card"})
					Billing
				}
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
					@ui.Icon(ui.IconProps{Name: "settings"})
					Settings
				}
				@ui.DropdownMenuSeparator(ui.PartProps{})
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
					@ui.Icon(ui.IconProps{Name: "log-out"})
					Sign out
				}
			}
		}
	</div>
}
```

### Submenu

An item that opens a second menu.

```elixir
defmodule MyAppWeb.DropdownMenuSubmenu do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DropdownMenuExtras

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-6">
      <.dropdown_menu id="menu-submenu">
        <.dropdown_menu_trigger>
          <.button variant="outline">Actions</.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content align="start" class="w-52">
          <.dropdown_menu_item>Assign to me</.dropdown_menu_item>
          <.dropdown_menu_sub>
            <.dropdown_menu_sub_trigger>Move to</.dropdown_menu_sub_trigger>
            <.dropdown_menu_sub_content class="w-44">
              <.dropdown_menu_item>Sales</.dropdown_menu_item>
              <.dropdown_menu_item>Support</.dropdown_menu_item>
            </.dropdown_menu_sub_content>
          </.dropdown_menu_sub>
          <.dropdown_menu_separator />
          <.dropdown_menu_item>Archive</.dropdown_menu_item>
        </.dropdown_menu_content>
      </.dropdown_menu>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ dropdownMenuSubmenu() {
	<div id="example" class="flex justify-center p-6">
		@ui.DropdownMenu(ui.DropdownMenuProps{ID: "menu-submenu"}) {
			@ui.DropdownMenuTrigger(ui.DropdownMenuTriggerProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline"}) {
					Actions
				}
			}
			@ui.DropdownMenuContent(ui.DropdownMenuContentProps{Align: "start", Class: "w-52"}) {
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
					Assign to me
				}
				@ui.DropdownMenuSub(ui.PartProps{}) {
					@ui.DropdownMenuSubTrigger(ui.DropdownMenuSubTriggerProps{}) {
						Move to
					}
					@ui.DropdownMenuSubContent(ui.DropdownMenuSubContentProps{Class: "w-44"}) {
						@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
							Sales
						}
						@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
							Support
						}
					}
				}
				@ui.DropdownMenuSeparator(ui.PartProps{})
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
					Archive
				}
			}
		}
	</div>
}
```

### Groups and shortcuts

Each item shows its key combination.

```elixir
defmodule MyAppWeb.DropdownMenuWithShortcuts do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Button

  # Shortcut hints are key symbols, the same in every language, so they are
  # not translated.
  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.dropdown_menu id="shortcuts-menu">
        <.dropdown_menu_trigger>
          <.button variant="outline" id="shortcuts-menu-button">
            Open
            <.icon name="chevron-down" class="size-4 opacity-50" />
          </.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content class="w-56">
          <.dropdown_menu_group>
            <.dropdown_menu_label>My Account</.dropdown_menu_label>
            <.dropdown_menu_item>
              Profile
              <.dropdown_menu_shortcut>{"⇧⌘P"}</.dropdown_menu_shortcut>
            </.dropdown_menu_item>
            <.dropdown_menu_item>
              Billing
              <.dropdown_menu_shortcut>{"⌘B"}</.dropdown_menu_shortcut>
            </.dropdown_menu_item>
            <.dropdown_menu_item>
              Settings
              <.dropdown_menu_shortcut>{"⌘S"}</.dropdown_menu_shortcut>
            </.dropdown_menu_item>
            <.dropdown_menu_item>
              Keyboard shortcuts
              <.dropdown_menu_shortcut>{"⌘K"}</.dropdown_menu_shortcut>
            </.dropdown_menu_item>
          </.dropdown_menu_group>
          <.dropdown_menu_separator />
          <.dropdown_menu_group>
            <.dropdown_menu_item>Team</.dropdown_menu_item>
            <.dropdown_menu_item>
              New Team
              <.dropdown_menu_shortcut>{"⌘T"}</.dropdown_menu_shortcut>
            </.dropdown_menu_item>
          </.dropdown_menu_group>
          <.dropdown_menu_separator />
          <.dropdown_menu_item>Support</.dropdown_menu_item>
          <.dropdown_menu_item disabled>API</.dropdown_menu_item>
          <.dropdown_menu_separator />
          <.dropdown_menu_item>
            Log out
            <.dropdown_menu_shortcut>{"⇧⌘Q"}</.dropdown_menu_shortcut>
          </.dropdown_menu_item>
        </.dropdown_menu_content>
      </.dropdown_menu>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ dropdownMenuWithShortcuts() {
	<div id="example">
		@ui.DropdownMenu(ui.DropdownMenuProps{ID: "shortcuts-menu"}) {
			@ui.DropdownMenuTrigger(ui.DropdownMenuTriggerProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline", ID: "shortcuts-menu-button"}) {
					Open
					@ui.Icon(ui.IconProps{Name: "chevron-down", Class: "size-4 opacity-50"})
				}
			}
			@ui.DropdownMenuContent(ui.DropdownMenuContentProps{Class: "w-56"}) {
				@ui.DropdownMenuGroup(ui.PartProps{}) {
					@ui.DropdownMenuLabel(ui.DropdownMenuLabelProps{}) {
						My Account
					}
					@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
						Profile
						@ui.DropdownMenuShortcut(ui.PartProps{}) {
							⇧⌘P
						}
					}
					@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
						Billing
						@ui.DropdownMenuShortcut(ui.PartProps{}) {
							⌘B
						}
					}
					@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
						Settings
						@ui.DropdownMenuShortcut(ui.PartProps{}) {
							⌘S
						}
					}
					@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
						Keyboard shortcuts
						@ui.DropdownMenuShortcut(ui.PartProps{}) {
							⌘K
						}
					}
				}
				@ui.DropdownMenuSeparator(ui.PartProps{})
				@ui.DropdownMenuGroup(ui.PartProps{}) {
					@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
						Team
					}
					@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
						New Team
						@ui.DropdownMenuShortcut(ui.PartProps{}) {
							⌘T
						}
					}
				}
				@ui.DropdownMenuSeparator(ui.PartProps{})
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
					Support
				}
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Disabled: true}) {
					API
				}
				@ui.DropdownMenuSeparator(ui.PartProps{})
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
					Log out
					@ui.DropdownMenuShortcut(ui.PartProps{}) {
						⇧⌘Q
					}
				}
			}
		}
	</div>
}
```

### Checkboxes

Several things switched on and off, kept on the server.

```elixir
defmodule MyAppWeb.DropdownMenuCheckboxes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DropdownMenuExtras

  def mount(socket), do: {:ok, assign(socket, tick: 0, shown: ["status"])}

  def handle_event("show", %{"value" => value, "checked" => checked}, socket) do
    shown = List.delete(socket.assigns.shown, value)

    {:noreply,
     assign(socket, :shown, if(checked in [true, "true"], do: [value | shown], else: shown))}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-6">
      <.dropdown_menu id="menu-checkboxes">
        <.dropdown_menu_trigger>
          <.button variant="outline">View</.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content align="start" class="w-52">
          <.dropdown_menu_label>Show</.dropdown_menu_label>
          <.dropdown_menu_separator />
          <.dropdown_menu_checkbox_item
            value="status"
            checked={"status" in @shown}
            on_change="show"
            target={@myself}
          >
            Status bar
          </.dropdown_menu_checkbox_item>
          <.dropdown_menu_checkbox_item
            value="activity"
            checked={"activity" in @shown}
            on_change="show"
            target={@myself}
          >
            Activity
          </.dropdown_menu_checkbox_item>
          <.dropdown_menu_checkbox_item
            value="panel"
            checked={"panel" in @shown}
            on_change="show"
            target={@myself}
          >
            Side panel
          </.dropdown_menu_checkbox_item>
        </.dropdown_menu_content>
      </.dropdown_menu>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDropdownMenuCheckboxes() Example {
	return &dropdownMenuCheckboxes{shown: map[string]bool{"status": true}}
}

type dropdownMenuCheckboxes struct {
	icons bool
	shown map[string]bool
}

func (d *dropdownMenuCheckboxes) handle(e *Event) {
	if e.Name == "show" {
		val := e.get("value")
		if e.get("checked") == "true" {
			d.shown[val] = true
		} else {
			delete(d.shown, val)
		}
	}
}

templ (d *dropdownMenuCheckboxes) view() {
	{{
		id := "menu-checkboxes"
		trigger := "View"
		if d.icons {
			id = "menu-checkbox-icons"
			trigger = "Panels"
		}
	}}
	<div id="example" class="flex justify-center p-6">
		@ui.DropdownMenu(ui.DropdownMenuProps{ID: id}) {
			@ui.DropdownMenuTrigger(ui.DropdownMenuTriggerProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline"}) {
					{ trigger }
				}
			}
			@ui.DropdownMenuContent(ui.DropdownMenuContentProps{Align: "start", Class: "w-52"}) {
				@ui.DropdownMenuLabel(ui.DropdownMenuLabelProps{}) {
					Show
				}
				@ui.DropdownMenuSeparator(ui.PartProps{})
				@ui.DropdownMenuCheckboxItem(ui.DropdownMenuCheckboxItemProps{
					Value:    "status",
					Checked:  d.shown["status"],
					OnChange: moja.Post("show"),
				}) {
					if d.icons {
						@ui.Icon(ui.IconProps{Name: "info"})
					}
					Status bar
				}
				@ui.DropdownMenuCheckboxItem(ui.DropdownMenuCheckboxItemProps{
					Value:    "activity",
					Checked:  d.shown["activity"],
					OnChange: moja.Post("show"),
				}) {
					if d.icons {
						@ui.Icon(ui.IconProps{Name: "phone"})
					}
					Activity
				}
				@ui.DropdownMenuCheckboxItem(ui.DropdownMenuCheckboxItemProps{
					Value:    "panel",
					Checked:  d.shown["panel"],
					OnChange: moja.Post("show"),
				}) {
					if d.icons {
						@ui.Icon(ui.IconProps{Name: "panel-left"})
					}
					Side panel
				}
			}
		}
	</div>
}
```

### Checkboxes with icons

The same choices with an icon each.

```elixir
defmodule MyAppWeb.DropdownMenuCheckboxIcons do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DropdownMenuExtras
  import MyAppWeb.Components.UI.Icon

  def mount(socket), do: {:ok, assign(socket, tick: 0, shown: ["status"])}

  def handle_event("show", %{"value" => value, "checked" => checked}, socket) do
    shown = List.delete(socket.assigns.shown, value)

    {:noreply,
     assign(socket, :shown, if(checked in [true, "true"], do: [value | shown], else: shown))}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-6">
      <.dropdown_menu id="menu-checkbox-icons">
        <.dropdown_menu_trigger>
          <.button variant="outline">Panels</.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content align="start" class="w-52">
          <.dropdown_menu_label>Show</.dropdown_menu_label>
          <.dropdown_menu_separator />
          <.dropdown_menu_checkbox_item
            value="status"
            checked={"status" in @shown}
            on_change="show"
            target={@myself}
          >
            <.icon name="info" />Status bar
          </.dropdown_menu_checkbox_item>
          <.dropdown_menu_checkbox_item
            value="activity"
            checked={"activity" in @shown}
            on_change="show"
            target={@myself}
          >
            <.icon name="phone" />Activity
          </.dropdown_menu_checkbox_item>
          <.dropdown_menu_checkbox_item
            value="panel"
            checked={"panel" in @shown}
            on_change="show"
            target={@myself}
          >
            <.icon name="panel-left" />Side panel
          </.dropdown_menu_checkbox_item>
        </.dropdown_menu_content>
      </.dropdown_menu>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDropdownMenuCheckboxIcons() Example {
	return &dropdownMenuCheckboxes{icons: true, shown: map[string]bool{"status": true}}
}

type dropdownMenuCheckboxes struct {
	icons bool
	shown map[string]bool
}

func (d *dropdownMenuCheckboxes) handle(e *Event) {
	if e.Name == "show" {
		val := e.get("value")
		if e.get("checked") == "true" {
			d.shown[val] = true
		} else {
			delete(d.shown, val)
		}
	}
}

templ (d *dropdownMenuCheckboxes) view() {
	{{
		id := "menu-checkboxes"
		trigger := "View"
		if d.icons {
			id = "menu-checkbox-icons"
			trigger = "Panels"
		}
	}}
	<div id="example" class="flex justify-center p-6">
		@ui.DropdownMenu(ui.DropdownMenuProps{ID: id}) {
			@ui.DropdownMenuTrigger(ui.DropdownMenuTriggerProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline"}) {
					{ trigger }
				}
			}
			@ui.DropdownMenuContent(ui.DropdownMenuContentProps{Align: "start", Class: "w-52"}) {
				@ui.DropdownMenuLabel(ui.DropdownMenuLabelProps{}) {
					Show
				}
				@ui.DropdownMenuSeparator(ui.PartProps{})
				@ui.DropdownMenuCheckboxItem(ui.DropdownMenuCheckboxItemProps{
					Value:    "status",
					Checked:  d.shown["status"],
					OnChange: moja.Post("show"),
				}) {
					if d.icons {
						@ui.Icon(ui.IconProps{Name: "info"})
					}
					Status bar
				}
				@ui.DropdownMenuCheckboxItem(ui.DropdownMenuCheckboxItemProps{
					Value:    "activity",
					Checked:  d.shown["activity"],
					OnChange: moja.Post("show"),
				}) {
					if d.icons {
						@ui.Icon(ui.IconProps{Name: "phone"})
					}
					Activity
				}
				@ui.DropdownMenuCheckboxItem(ui.DropdownMenuCheckboxItemProps{
					Value:    "panel",
					Checked:  d.shown["panel"],
					OnChange: moja.Post("show"),
				}) {
					if d.icons {
						@ui.Icon(ui.IconProps{Name: "panel-left"})
					}
					Side panel
				}
			}
		}
	</div>
}
```

### Radio group

One choice from a set.

```elixir
defmodule MyAppWeb.DropdownMenuRadioGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DropdownMenuExtras

  def mount(socket), do: {:ok, assign(socket, tick: 0, sort: "newest")}

  def handle_event("sort", %{"value" => value}, socket),
    do: {:noreply, assign(socket, :sort, value)}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-6">
      <.dropdown_menu id="menu-radio-group">
        <.dropdown_menu_trigger>
          <.button variant="outline">Sort</.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content align="start" class="w-52">
          <.dropdown_menu_label>Sort by</.dropdown_menu_label>
          <.dropdown_menu_separator />
          <.dropdown_menu_radio_group name="sort" value={@sort} on_change="sort" target={@myself}>
            <.dropdown_menu_radio_item value="newest">
              Newest first
            </.dropdown_menu_radio_item>
            <.dropdown_menu_radio_item value="oldest">
              Oldest first
            </.dropdown_menu_radio_item>
            <.dropdown_menu_radio_item value="name">
              Name
            </.dropdown_menu_radio_item>
          </.dropdown_menu_radio_group>
        </.dropdown_menu_content>
      </.dropdown_menu>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDropdownMenuRadioGroup() Example { return &dropdownMenuRadio{sort: "newest"} }

type dropdownMenuRadio struct {
	icons bool
	sort  string
}

func (d *dropdownMenuRadio) handle(e *Event) {
	if e.Name == "sort" {
		d.sort = e.get("value")
	}
}

templ (d *dropdownMenuRadio) view() {
	{{
		id := "menu-radio-group"
		trigger := "Sort"
		if d.icons {
			id = "menu-radio-icons"
			trigger = "Order"
		}
	}}
	<div id="example" class="flex justify-center p-6">
		@ui.DropdownMenu(ui.DropdownMenuProps{ID: id}) {
			@ui.DropdownMenuTrigger(ui.DropdownMenuTriggerProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline"}) {
					{ trigger }
				}
			}
			@ui.DropdownMenuContent(ui.DropdownMenuContentProps{Align: "start", Class: "w-52"}) {
				@ui.DropdownMenuLabel(ui.DropdownMenuLabelProps{}) {
					Sort by
				}
				@ui.DropdownMenuSeparator(ui.PartProps{})
				@ui.DropdownMenuRadioGroup(ui.DropdownMenuRadioGroupProps{
					Name:     "sort",
					Value:    d.sort,
					OnChange: moja.Post("sort"),
				}) {
					@ui.DropdownMenuRadioItem(ui.DropdownMenuRadioItemProps{Value: "newest"}) {
						if d.icons {
							@ui.Icon(ui.IconProps{Name: "arrow-down"})
						}
						Newest first
					}
					@ui.DropdownMenuRadioItem(ui.DropdownMenuRadioItemProps{Value: "oldest"}) {
						if d.icons {
							@ui.Icon(ui.IconProps{Name: "arrow-up"})
						}
						Oldest first
					}
					@ui.DropdownMenuRadioItem(ui.DropdownMenuRadioItemProps{Value: "name"}) {
						if d.icons {
							@ui.Icon(ui.IconProps{Name: "arrow-up-down"})
						}
						Name
					}
				}
			}
		}
	</div>
}
```

### Radio group with icons

The same set with an icon each.

```elixir
defmodule MyAppWeb.DropdownMenuRadioIcons do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DropdownMenuExtras
  import MyAppWeb.Components.UI.Icon

  def mount(socket), do: {:ok, assign(socket, tick: 0, sort: "newest")}

  def handle_event("sort", %{"value" => value}, socket),
    do: {:noreply, assign(socket, :sort, value)}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-6">
      <.dropdown_menu id="menu-radio-icons">
        <.dropdown_menu_trigger>
          <.button variant="outline">Order</.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content align="start" class="w-52">
          <.dropdown_menu_label>Sort by</.dropdown_menu_label>
          <.dropdown_menu_separator />
          <.dropdown_menu_radio_group name="sort" value={@sort} on_change="sort" target={@myself}>
            <.dropdown_menu_radio_item value="newest">
              <.icon name="arrow-down" />Newest first
            </.dropdown_menu_radio_item>
            <.dropdown_menu_radio_item value="oldest">
              <.icon name="arrow-up" />Oldest first
            </.dropdown_menu_radio_item>
            <.dropdown_menu_radio_item value="name">
              <.icon name="arrow-up-down" />Name
            </.dropdown_menu_radio_item>
          </.dropdown_menu_radio_group>
        </.dropdown_menu_content>
      </.dropdown_menu>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDropdownMenuRadioIcons() Example { return &dropdownMenuRadio{icons: true, sort: "newest"} }

type dropdownMenuRadio struct {
	icons bool
	sort  string
}

func (d *dropdownMenuRadio) handle(e *Event) {
	if e.Name == "sort" {
		d.sort = e.get("value")
	}
}

templ (d *dropdownMenuRadio) view() {
	{{
		id := "menu-radio-group"
		trigger := "Sort"
		if d.icons {
			id = "menu-radio-icons"
			trigger = "Order"
		}
	}}
	<div id="example" class="flex justify-center p-6">
		@ui.DropdownMenu(ui.DropdownMenuProps{ID: id}) {
			@ui.DropdownMenuTrigger(ui.DropdownMenuTriggerProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline"}) {
					{ trigger }
				}
			}
			@ui.DropdownMenuContent(ui.DropdownMenuContentProps{Align: "start", Class: "w-52"}) {
				@ui.DropdownMenuLabel(ui.DropdownMenuLabelProps{}) {
					Sort by
				}
				@ui.DropdownMenuSeparator(ui.PartProps{})
				@ui.DropdownMenuRadioGroup(ui.DropdownMenuRadioGroupProps{
					Name:     "sort",
					Value:    d.sort,
					OnChange: moja.Post("sort"),
				}) {
					@ui.DropdownMenuRadioItem(ui.DropdownMenuRadioItemProps{Value: "newest"}) {
						if d.icons {
							@ui.Icon(ui.IconProps{Name: "arrow-down"})
						}
						Newest first
					}
					@ui.DropdownMenuRadioItem(ui.DropdownMenuRadioItemProps{Value: "oldest"}) {
						if d.icons {
							@ui.Icon(ui.IconProps{Name: "arrow-up"})
						}
						Oldest first
					}
					@ui.DropdownMenuRadioItem(ui.DropdownMenuRadioItemProps{Value: "name"}) {
						if d.icons {
							@ui.Icon(ui.IconProps{Name: "arrow-up-down"})
						}
						Name
					}
				}
			}
		}
	</div>
}
```

### Icon trigger and a destructive item

A red item for what cannot be undone.

```elixir
defmodule MyAppWeb.DropdownMenuDestructive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  def mount(socket), do: {:ok, assign(socket, tick: 0, chosen: nil)}

  def handle_event("row_action", %{"value" => value}, socket) do
    {:noreply, assign(socket, :chosen, value)}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-4">
      <span class="text-sm">Invoice 0042</span>
      <.dropdown_menu id="row-menu">
        <.dropdown_menu_trigger label="More actions" />
        <.dropdown_menu_content align="end">
          <.dropdown_menu_item on_select="row_action" value="duplicate" target={@myself}>
            <.icon name="copy" />
            Duplicate
          </.dropdown_menu_item>
          <.dropdown_menu_item on_select="row_action" value="share" target={@myself}>
            <.icon name="external-link" />
            Share
          </.dropdown_menu_item>
          <.dropdown_menu_separator />
          <.dropdown_menu_item
            variant="destructive"
            on_select="row_action"
            value="delete"
            target={@myself}
          >
            <.icon name="x" />
            Delete
          </.dropdown_menu_item>
        </.dropdown_menu_content>
      </.dropdown_menu>
      <span id="row-menu-chosen" class="text-sm text-muted-foreground">
        {@chosen && gettext("Chosen: %{value}", value: @chosen)}
      </span>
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

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDropdownMenuDestructive() Example { return &dropdownMenuDestructive{} }

type dropdownMenuDestructive struct {
	chosen string
}

func (d *dropdownMenuDestructive) handle(e *Event) {
	if e.Name == "row_action" {
		d.chosen = e.get("value")
	}
}

templ (d *dropdownMenuDestructive) view() {
	<div id="example" class="flex items-center gap-4">
		<span class="text-sm">Invoice 0042</span>
		@ui.DropdownMenu(ui.DropdownMenuProps{ID: "row-menu"}) {
			@ui.DropdownMenuTrigger(ui.DropdownMenuTriggerProps{Label: "More actions"})
			@ui.DropdownMenuContent(ui.DropdownMenuContentProps{Align: "end"}) {
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{OnSelect: moja.Post("row_action"), Value: "duplicate"}) {
					@ui.Icon(ui.IconProps{Name: "copy"})
					Duplicate
				}
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{OnSelect: moja.Post("row_action"), Value: "share"}) {
					@ui.Icon(ui.IconProps{Name: "external-link"})
					Share
				}
				@ui.DropdownMenuSeparator(ui.PartProps{})
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Variant: "destructive", OnSelect: moja.Post("row_action"), Value: "delete"}) {
					@ui.Icon(ui.IconProps{Name: "x"})
					Delete
				}
			}
		}
		<span id="row-menu-chosen" class="text-sm text-muted-foreground">
			if d.chosen != "" {
				{ fmt.Sprintf("Chosen: %v", d.chosen) }
			}
		</span>
	</div>
}
```

### Links

Items that navigate are real links.

```elixir
defmodule MyAppWeb.DropdownMenuLinks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.dropdown_menu id="links-menu">
        <.dropdown_menu_trigger>
          <.button variant="outline" id="links-menu-button">
            Go to
            <.icon name="chevron-down" class="size-4 opacity-50" />
          </.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content>
          <.dropdown_menu_item navigate="/">Home</.dropdown_menu_item>
          <.dropdown_menu_item navigate="/components/icon">
            Icon docs
          </.dropdown_menu_item>
          <.dropdown_menu_separator />
          <.dropdown_menu_item href="/r/registry.json">
            Registry file
          </.dropdown_menu_item>
        </.dropdown_menu_content>
      </.dropdown_menu>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ dropdownMenuLinks() {
	<div id="example">
		@ui.DropdownMenu(ui.DropdownMenuProps{ID: "links-menu"}) {
			@ui.DropdownMenuTrigger(ui.DropdownMenuTriggerProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline", ID: "links-menu-button"}) {
					Go to
					@ui.Icon(ui.IconProps{Name: "chevron-down", Class: "size-4 opacity-50"})
				}
			}
			@ui.DropdownMenuContent(ui.DropdownMenuContentProps{}) {
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Href: "/"}) {
					Home
				}
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Href: "/components/icon"}) {
					Icon docs
				}
				@ui.DropdownMenuSeparator(ui.PartProps{})
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Href: "/r/registry.json"}) {
					Registry file
				}
			}
		}
	</div>
}
```

### From an avatar

The account menu behind a person's initials.

```elixir
defmodule MyAppWeb.DropdownMenuAvatar do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Avatar
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-6">
      <.dropdown_menu id="menu-avatar">
        <.dropdown_menu_trigger>
          <.button
            variant="ghost"
            size="icon"
            class="rounded-full"
            label={"AJ · " <> "Open account menu"}
          ><.avatar>
            <.avatar_fallback>{"AJ"}</.avatar_fallback>
          </.avatar></.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content align="start" class="w-52">
          <.dropdown_menu_label>{"Amina Juma"}</.dropdown_menu_label>
          <.dropdown_menu_separator />
          <.dropdown_menu_item>
            <.icon name="user" />Profile
          </.dropdown_menu_item>
          <.dropdown_menu_item>
            <.icon name="bell" />Notifications
          </.dropdown_menu_item>
          <.dropdown_menu_separator />
          <.dropdown_menu_item>
            <.icon name="log-out" />Sign out
          </.dropdown_menu_item>
        </.dropdown_menu_content>
      </.dropdown_menu>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ dropdownMenuAvatar() {
	<div id="example" class="flex justify-center p-6">
		@ui.DropdownMenu(ui.DropdownMenuProps{ID: "menu-avatar"}) {
			@ui.DropdownMenuTrigger(ui.DropdownMenuTriggerProps{}) {
				@ui.Button(ui.ButtonProps{
					Variant: "ghost",
					Size:    "icon",
					Class:   "rounded-full",
					Label:   "AJ · " + "Open account menu",
				}) {
					@ui.Avatar(ui.AvatarProps{}) {
						@ui.AvatarFallback(ui.PartProps{}) {
							AJ
						}
					}
				}
			}
			@ui.DropdownMenuContent(ui.DropdownMenuContentProps{Align: "start", Class: "w-52"}) {
				@ui.DropdownMenuLabel(ui.DropdownMenuLabelProps{}) {
					Amina Juma
				}
				@ui.DropdownMenuSeparator(ui.PartProps{})
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
					@ui.Icon(ui.IconProps{Name: "user"})
					Profile
				}
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
					@ui.Icon(ui.IconProps{Name: "bell"})
					Notifications
				}
				@ui.DropdownMenuSeparator(ui.PartProps{})
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
					@ui.Icon(ui.IconProps{Name: "log-out"})
					Sign out
				}
			}
		}
	</div>
}
```

### Complete menu

Labels, groups, icons, shortcuts, a submenu and a destructive item together.

```elixir
defmodule MyAppWeb.DropdownMenuComplex do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DropdownMenuExtras
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-6">
      <.dropdown_menu id="menu-complex">
        <.dropdown_menu_trigger>
          <.button variant="outline">Conversation</.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content align="start" class="w-56">
          <.dropdown_menu_group>
            <.dropdown_menu_label>This conversation</.dropdown_menu_label>
            <.dropdown_menu_item>
              <.icon name="user" />Assign to me
              <.dropdown_menu_shortcut>{"⌘A"}</.dropdown_menu_shortcut>
            </.dropdown_menu_item>
            <.dropdown_menu_item>
              <.icon name="mail" />Mark as unread
            </.dropdown_menu_item>
            <.dropdown_menu_sub>
              <.dropdown_menu_sub_trigger>
                <.icon name="users" />Hand to a team
              </.dropdown_menu_sub_trigger>
              <.dropdown_menu_sub_content class="w-40">
                <.dropdown_menu_item>Sales</.dropdown_menu_item>
                <.dropdown_menu_item>Support</.dropdown_menu_item>
              </.dropdown_menu_sub_content>
            </.dropdown_menu_sub>
          </.dropdown_menu_group>
          <.dropdown_menu_separator />
          <.dropdown_menu_item disabled>
            <.icon name="download" />Export
          </.dropdown_menu_item>
          <.dropdown_menu_item variant="destructive">
            <.icon name="circle-x" />Delete
          </.dropdown_menu_item>
        </.dropdown_menu_content>
      </.dropdown_menu>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ dropdownMenuComplex() {
	<div id="example" class="flex justify-center p-6">
		@ui.DropdownMenu(ui.DropdownMenuProps{ID: "menu-complex"}) {
			@ui.DropdownMenuTrigger(ui.DropdownMenuTriggerProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline"}) {
					Conversation
				}
			}
			@ui.DropdownMenuContent(ui.DropdownMenuContentProps{Align: "start", Class: "w-56"}) {
				@ui.DropdownMenuGroup(ui.PartProps{}) {
					@ui.DropdownMenuLabel(ui.DropdownMenuLabelProps{}) {
						This conversation
					}
					@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
						@ui.Icon(ui.IconProps{Name: "user"})
						Assign to me
						@ui.DropdownMenuShortcut(ui.PartProps{}) {
							⌘A
						}
					}
					@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
						@ui.Icon(ui.IconProps{Name: "mail"})
						Mark as unread
					}
					@ui.DropdownMenuSub(ui.PartProps{}) {
						@ui.DropdownMenuSubTrigger(ui.DropdownMenuSubTriggerProps{}) {
							@ui.Icon(ui.IconProps{Name: "users"})
							Hand to a team
						}
						@ui.DropdownMenuSubContent(ui.DropdownMenuSubContentProps{Class: "w-40"}) {
							@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
								Sales
							}
							@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
								Support
							}
						}
					}
				}
				@ui.DropdownMenuSeparator(ui.PartProps{})
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Disabled: true}) {
					@ui.Icon(ui.IconProps{Name: "download"})
					Export
				}
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Variant: "destructive"}) {
					@ui.Icon(ui.IconProps{Name: "circle-x"})
					Delete
				}
			}
		}
	</div>
}
```

### Items from the server

The menu mounts again when the server changes its items.

```elixir
defmodule MyAppWeb.DropdownMenuRemount do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Button

  def mount(socket), do: {:ok, assign(socket, tick: 0, projects: [project(1), project(2)])}

  defp project(n), do: gettext("Project %{n}", n: n)

  def handle_event("add", _params, socket) do
    projects = socket.assigns.projects
    {:noreply, assign(socket, :projects, projects ++ [project(length(projects) + 1)])}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-4">
      <.dropdown_menu id="projects-menu" remount_on={@projects}>
        <.dropdown_menu_trigger>
          <.button variant="outline">
            Projects
            <.icon name="chevron-down" class="size-4 opacity-50" />
          </.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content>
          <.dropdown_menu_item :for={project <- @projects} value={project}>
            {project}
          </.dropdown_menu_item>
        </.dropdown_menu_content>
      </.dropdown_menu>
      <.button variant="ghost" id="projects-add" phx-click="add" phx-target={@myself}>
        <.icon name="plus" />
        Add a project
      </.button>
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

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDropdownMenuRemount() Example { return &dropdownMenuRemount{count: 2} }

type dropdownMenuRemount struct {
	count int
}

func (d *dropdownMenuRemount) handle(e *Event) {
	if e.Name == "add" {
		d.count++
	}
}

templ (d *dropdownMenuRemount) view() {
	{{
		projects := make([]string, d.count)
		remount := make([]any, d.count)
		for i := range d.count {
			projects[i] = fmt.Sprintf("Project %v", i+1)
			remount[i] = projects[i]
		}
	}}
	<div id="example" class="flex items-center gap-4">
		@ui.DropdownMenu(ui.DropdownMenuProps{ID: "projects-menu", RemountOn: remount}) {
			@ui.DropdownMenuTrigger(ui.DropdownMenuTriggerProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline"}) {
					Projects
					@ui.Icon(ui.IconProps{Name: "chevron-down", Class: "size-4 opacity-50"})
				}
			}
			@ui.DropdownMenuContent(ui.DropdownMenuContentProps{}) {
				for _, project := range projects {
					@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Value: project}) {
						{ project }
					}
				}
			}
		}
		@ui.Button(ui.ButtonProps{Variant: "ghost", ID: "projects-add", Attrs: moja.OnClick(moja.Post("add"))}) {
			@ui.Icon(ui.IconProps{Name: "plus"})
			Add a project
		}
	</div>
}
```

### Right to left

The menu reads from the right.

```elixir
defmodule MyAppWeb.DropdownMenuRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="flex justify-center p-6">
      <.dropdown_menu id="menu-rtl">
        <.dropdown_menu_trigger>
          <.button variant="outline">Actions</.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content align="start" class="w-52">
          <.dropdown_menu_item>
            <.icon name="user" />Profile
          </.dropdown_menu_item>
          <.dropdown_menu_item>
            <.icon name="settings" />Settings
          </.dropdown_menu_item>
        </.dropdown_menu_content>
      </.dropdown_menu>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ dropdownMenuRTL() {
	<div id="example" dir="rtl" class="flex justify-center p-6">
		@ui.DropdownMenu(ui.DropdownMenuProps{ID: "menu-rtl"}) {
			@ui.DropdownMenuTrigger(ui.DropdownMenuTriggerProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline"}) {
					Actions
				}
			}
			@ui.DropdownMenuContent(ui.DropdownMenuContentProps{Align: "start", Class: "w-52"}) {
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
					@ui.Icon(ui.IconProps{Name: "user"})
					Profile
				}
				@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
					@ui.Icon(ui.IconProps{Name: "settings"})
					Settings
				}
			}
		}
	</div>
}
```

## About

Built on UI SDK's menu (`import "moja_ui/menu"`). The menu's inside is fixed
once it has mounted: to change its items from the server, pass `remount_on`
(see `dropdown_menu/1`).

Put the parts together as in shadcn/ui:

    <.dropdown_menu id="account">
      <.dropdown_menu_trigger>
        <.button variant="outline">
          Open <.icon name="chevron-down" class="size-4 opacity-50" />
        </.button>
      </.dropdown_menu_trigger>
      <.dropdown_menu_content>
        <.dropdown_menu_label>My account</.dropdown_menu_label>
        <.dropdown_menu_item on_select="open" value="profile">Profile</.dropdown_menu_item>
        <.dropdown_menu_separator />
        <.dropdown_menu_item variant="destructive" on_select="sign_out">Log out</.dropdown_menu_item>
      </.dropdown_menu_content>
    </.dropdown_menu>

The trigger wraps the caller's own button, like shadcn's `asChild`. A trigger
that opens a list shows a Lucide `chevron-down` (`size-4 opacity-50`) in its
button. With no inner block, the trigger draws an icon button with
`ellipsis`, and then `label` is required.

An item runs `on_select` (an event name or a `%JS{}`) through `phx-click`,
with `value` sent as `phx-value-value`. An item with `navigate`, `patch` or
`href` is a link. Checkbox items, radio items and sub-menus come later.

## API Reference

### `<.dropdown_menu>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` |  |
| `open` | `boolean` | `false` | Whether the menu is open. The server may open or close it. |
| `on_open_change` | `any` | `nil` | Event name or `%JS{}`; receives `%{"id" => id, "open" => boolean}`. |
| `target` | `any` | `nil` | `phx-target` for `on_open_change`. |
| `remount_on` | `any` | `nil` | Any term that changes when the items change on the server. A new value gives the wrapper a new id (`"#{id}-" <> hash`), so LiveView mounts the menu again with the new items. Leave it `nil` for a menu whose items never change. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.dropdown_menu_trigger>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | The accessible name of the icon button drawn when there is no inner block. |
| `disabled` | `boolean` | `false` | Disables the icon button. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` |  |  |

### `<.dropdown_menu_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `align` | `"start" \| "center" \| "end"` | `"start"` |  |
| `side` | `"top" \| "right" \| "bottom" \| "left"` | `"bottom"` |  |
| `side_offset` | `integer` | `4` | The gap between the trigger and the menu, in px. |
| `align_offset` | `integer` | `0` | Moves it along that edge, in px. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.dropdown_menu_item>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `on_select` | `any` | `nil` | Event name or `%JS{}`, sent through `phx-click`; receives `%{"value" => value}`. |
| `value` | `any` | `nil` | Sent with `on_select` as `phx-value-value`. |
| `target` | `any` | `nil` | `phx-target` for `on_select`. |
| `variant` | `"default" \| "destructive"` | `"default"` |  |
| `disabled` | `boolean` | `false` |  |
| `inset` | `boolean` | `false` | Indents the text, to line up with items that have an icon. |
| `navigate` | `string` | `nil` |  |
| `patch` | `string` | `nil` |  |
| `href` | `any` | `nil` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.dropdown_menu_label>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `inset` | `boolean` | `false` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.dropdown_menu_separator>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.dropdown_menu_shortcut>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.dropdown_menu_group>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## API Reference (Go)

### `ui.DropdownMenu`

`DropdownMenu(p DropdownMenuProps)`

DropdownMenu is a menu of actions opened from a button.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Open` | `bool` | Open is whether the menu starts open. |
| `OnOpenChange` | `moja.JS` | OnOpenChange runs when the menu opens or closes, with id and open. |
| `RemountOn` | `[]any` | RemountOn remounts the menu when any value in the slice changes. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.DropdownMenuTrigger`

`DropdownMenuTrigger(p DropdownMenuTriggerProps)`

DropdownMenuTrigger wraps the caller's button, or draws an icon button when called with no children.

| Field | Type | Description |
| --- | --- | --- |
| `Label` | `string` | Label is the accessible name of the built-in icon button. |
| `Disabled` | `bool` | Disabled disables the built-in icon button. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.DropdownMenuContent`

`DropdownMenuContent(p DropdownMenuContentProps)`

DropdownMenuContent is the floating panel that holds the menu items.

| Field | Type | Description |
| --- | --- | --- |
| `Align` | `string` | start (the default), center or end. |
| `Side` | `string` | bottom (the default), top, right or left. |
| `SideOffset` | `*int` | SideOffset defaults to 4 px when nil. |
| `AlignOffset` | `int` | Moves it along that edge, in px. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.DropdownMenuItem`

`DropdownMenuItem(p DropdownMenuItemProps)`

DropdownMenuItem is one action or link inside DropdownMenuContent.

| Field | Type | Description |
| --- | --- | --- |
| `OnSelect` | `moja.JS` | OnSelect runs on click or Enter/Space, with Value sent as phx-value-value. |
| `Value` | `string` |  |
| `Variant` | `string` | default or destructive. |
| `Disabled` | `bool` | Whether it is switched off. |
| `Inset` | `bool` | Inset indents the text to line up with items that have an icon. |
| `Href` | `string` | Href renders the item as a link. |
| `Patch` | `string` | Patch renders the item as a link that updates the current page with htmx. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.DropdownMenuLabel`

`DropdownMenuLabel(p DropdownMenuLabelProps)`

DropdownMenuLabel is a heading inside the menu.

| Field | Type | Description |
| --- | --- | --- |
| `Inset` | `bool` |  |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.DropdownMenuSeparator`

`DropdownMenuSeparator(p PartProps)`

DropdownMenuSeparator is a line between groups of items.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.DropdownMenuShortcut`

`DropdownMenuShortcut(p PartProps)`

DropdownMenuShortcut is a keyboard hint at the end of an item.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.DropdownMenuGroup`

`DropdownMenuGroup(p PartProps)`

DropdownMenuGroup groups related items under a DropdownMenuLabel.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: Menu Button

| Key | Action |
| --- | --- |
| `Enter`, `Space`, `ArrowDown` | Opens the menu and focuses the first item |
| `ArrowUp` | Opens the menu and focuses the last item |
| `ArrowDown`, `ArrowUp` | Moves between items, wrapping at the ends |
| `Home`, `End` | Moves to the first or the last item |
| `A`–`Z`, `a`–`z` | Typeahead: moves to the next item whose name starts with the typed text |
| `Enter`, `Space` | Runs the focused item and closes the menu |
| `Escape` | Closes the menu and returns focus to the button |
| `Tab` | Closes the menu and moves focus on |
