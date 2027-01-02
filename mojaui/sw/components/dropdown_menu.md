# Dropdown Menu

Menyu ya vitendo inayofunguliwa kwa kitufe, yenye vichwa, makundi, mistari ya kutenganisha, njia za mkato, viungo na vipengee vya kufuta.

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

## Usakinishaji

```bash
mix moja_ui.add dropdown_menu
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.dropdown_menu id="actions">
  <.dropdown_menu_trigger>
    <.button variant="outline">Vitendo</.button>
  </.dropdown_menu_trigger>
  <.dropdown_menu_content>
    <.dropdown_menu_item on_select="archive">Hifadhi</.dropdown_menu_item>
  </.dropdown_menu_content>
</.dropdown_menu>
```

Sehemu za visanduku, chaguo moja na menyu ndogo ziko kwenye `dropdown_menu_extras`.

## Muundo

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

## Ufikikaji

`Enter` inafungua kwenye kipengee cha kwanza, mishale inasogea na `Escape` inarudi kwenye kitufe.

## Dropdown menu au select

Menyu inaendesha vitendo. `select` inashikilia thamani ya fomu.

## Mifano

### Aikoni

Ikoni mwanzoni mwa kila kipengee.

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

### Menyu ndogo

Kipengee kinachofungua menyu ya pili.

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

### Makundi na njia za mkato

Kila kipengee kinaonyesha njia yake ya mkato.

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

### Visanduku

Mambo kadhaa yanayowashwa na kuzimwa, yanayohifadhiwa kwenye seva.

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

### Visanduku vyenye ikoni

Chaguo zilezile kila moja na ikoni.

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

### Kundi la chaguo

Chaguo moja kati ya kadhaa.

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

### Chaguo moja lenye ikoni

Seti ileile kila moja na ikoni.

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

### Kitufe cha aikoni na kipengee cha kufuta

Kipengee chekundu kwa kisichoweza kutenduliwa.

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

### Viungo

Vipengee vinavyohama ni viungo halisi.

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

### Kutoka avatar

Menyu ya akaunti nyuma ya herufi za mwanzo za mtu.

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

### Menyu kamili

Lebo, makundi, ikoni, njia za mkato, menyu ndogo na kipengee cha hatari pamoja.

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

### Vipengee kutoka kwa seva

Menyu inapachikwa upya seva ikibadilisha vipengee vyake.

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

### Kulia kwenda kushoto

Menyu inasomwa kutoka kulia.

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

## Kuhusu

Kimejengwa juu ya menyu ya UI SDK (`import "moja_ui/menu"`). Ndani ya menyu hakubadiliki baada ya kupachikwa: ili kubadilisha vipengee vyake kutoka kwa seva, tumia `remount_on` (tazama `dropdown_menu/1`).

Unganisha sehemu kama katika shadcn/ui:

```heex
<.dropdown_menu id="account">
  <.dropdown_menu_trigger>
    <.button variant="outline">
      Fungua <.icon name="chevron-down" class="size-4 opacity-50" />
    </.button>
  </.dropdown_menu_trigger>
  <.dropdown_menu_content>
    <.dropdown_menu_label>Akaunti yangu</.dropdown_menu_label>
    <.dropdown_menu_item on_select="open" value="profile">Wasifu</.dropdown_menu_item>
    <.dropdown_menu_separator />
    <.dropdown_menu_item variant="destructive" on_select="sign_out">Ondoka</.dropdown_menu_item>
  </.dropdown_menu_content>
</.dropdown_menu>
```

Kifyatuo kinazunguka kitufe chako mwenyewe, kama `asChild` ya shadcn. Kifyatuo kinachofungua orodha huonyesha `chevron-down` ya Lucide (`size-4 opacity-50`) ndani ya kitufe chake. Kisipokuwa na maudhui ndani, kifyatuo huchora kitufe cha aikoni chenye `ellipsis`, na hapo `label` inahitajika.

Kipengee huendesha `on_select` (jina la tukio au `%JS{}`) kupitia `phx-click`, na `value` hutumwa kama `phx-value-value`. Kipengee chenye `navigate`, `patch` au `href` ni kiungo. Vipengee vya kisanduku cha kuteua, vipengee vya redio na menyu ndogo vitakuja baadaye.

## Marejeo ya API

### `<.dropdown_menu>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | Kitambulisho cha kifuniko. Kipengele cha UI SDK ni `"#{id}-menu"`. |
| `open` | `boolean` | `false` | Kama menyu iko wazi. Seva inaweza kuifungua au kuifunga. |
| `on_open_change` | `any` | `nil` | Jina la tukio au `%JS{}`; hupokea `%{"id" => id, "open" => boolean}`. |
| `target` | `any` | `nil` | `phx-target` kwa `on_open_change`. |
| `remount_on` | `any` | `nil` | Thamani yoyote inayobadilika vipengee vinapobadilika kwenye seva. Thamani mpya hupa kifuniko kitambulisho kipya (`"#{id}-" <> hash`), kwa hiyo LiveView huipachika menyu upya ikiwa na vipengee vipya. Iache `nil` kwa menyu ambayo vipengee vyake havibadiliki. |
| `class` | `any` | `nil` | Madarasa ya ziada ya kifuniko, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye kifuniko. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.dropdown_menu_trigger>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | Jina linalosomwa na visoma skrini kwa kitufe cha aikoni kinachochorwa pale ambapo hakuna maudhui ndani. |
| `disabled` | `boolean` | `false` | Huzima kitufe cha aikoni. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye `ui-menu-trigger`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` |  |  |

### `<.dropdown_menu_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `align` | `"start" \| "center" \| "end"` | `"start"` | Jinsi menyu inavyojipanga na kifyatuo: `start` (ukingo wa mwanzo, chaguo-msingi), `center` au `end`. |
| `side` | `"top" \| "right" \| "bottom" \| "left"` | `"bottom"` | Upande wa kifyatuo ambapo menyu hufunguka: `bottom` (chaguo-msingi), `top`, `right` au `left`. |
| `side_offset` | `integer` | `4` | Nafasi kati ya kifyatuo na menyu, kwa px. Chaguo-msingi ni 4. |
| `align_offset` | `integer` | `0` | huisogeza kando ya ukingo huo, kwa px. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye `ui-menu-content`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.dropdown_menu_item>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `on_select` | `any` | `nil` | Jina la tukio au `%JS{}`, hutumwa kupitia `phx-click`; hupokea `%{"value" => value}`. |
| `value` | `any` | `nil` | Hutumwa pamoja na `on_select` kama `phx-value-value`. |
| `target` | `any` | `nil` | `phx-target` kwa `on_select`. |
| `variant` | `"default" \| "destructive"` | `"default"` | `default`, au `destructive` kwa kitendo cha kufuta. |
| `disabled` | `boolean` | `false` | Kipengee hakiwezi kuchaguliwa, lakini bado kinapatikana kwa kibodi. |
| `inset` | `boolean` | `false` | Husogeza maandishi ndani, ili yajipange na vipengee vyenye aikoni. |
| `navigate` | `string` | `nil` | Kiungo cha LiveView, kama kwenye `Phoenix.Component.link/1`. |
| `patch` | `string` | `nil` | Kiungo cha LiveView kinachobaki kwenye LiveView ileile. |
| `href` | `any` | `nil` | Kiungo cha kawaida. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye kipengee au kiungo. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.dropdown_menu_label>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `inset` | `boolean` | `false` | Husogeza maandishi ndani, ili yajipange na vipengee vyenye aikoni. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.dropdown_menu_separator>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

### `<.dropdown_menu_shortcut>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.dropdown_menu_group>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

## Marejeo ya API (Go)

### `ui.DropdownMenu`

`DropdownMenu(p DropdownMenuProps)`

DropdownMenu is a menu of actions opened from a button.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Open` | `bool` | Kama menyu iko wazi. Seva inaweza kuifungua au kuifunga. |
| `OnOpenChange` | `moja.JS` | OnOpenChange runs when the menu opens or closes, with id and open. |
| `RemountOn` | `[]any` | RemountOn remounts the menu when any value in the slice changes. |
| `Class` | `string` | Madarasa ya ziada ya kifuniko, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.DropdownMenuTrigger`

`DropdownMenuTrigger(p DropdownMenuTriggerProps)`

DropdownMenuTrigger wraps the caller's button, or draws an icon button when called with no children.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Label` | `string` | Jina linalosomwa na visoma skrini kwa kitufe cha aikoni kinachochorwa pale ambapo hakuna maudhui ndani. |
| `Disabled` | `bool` | Huzima kitufe cha aikoni. |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.DropdownMenuContent`

`DropdownMenuContent(p DropdownMenuContentProps)`

DropdownMenuContent is the floating panel that holds the menu items.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Align` | `string` | Jinsi menyu inavyojipanga na kifyatuo: `start` (ukingo wa mwanzo, chaguo-msingi), `center` au `end`. |
| `Side` | `string` | Upande wa kifyatuo ambapo menyu hufunguka: `bottom` (chaguo-msingi), `top`, `right` au `left`. |
| `SideOffset` | `*int` | Nafasi kati ya kifyatuo na menyu, kwa px. Chaguo-msingi ni 4. |
| `AlignOffset` | `int` | huisogeza kando ya ukingo huo, kwa px. |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.DropdownMenuItem`

`DropdownMenuItem(p DropdownMenuItemProps)`

DropdownMenuItem is one action or link inside DropdownMenuContent.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `OnSelect` | `moja.JS` | OnSelect runs on click or Enter/Space, with Value sent as phx-value-value. |
| `Value` | `string` |  |
| `Variant` | `string` | `default`, au `destructive` kwa kitendo cha kufuta. |
| `Disabled` | `bool` | Kipengee hakiwezi kuchaguliwa, lakini bado kinapatikana kwa kibodi. |
| `Inset` | `bool` | Husogeza maandishi ndani, ili yajipange na vipengee vyenye aikoni. |
| `Href` | `string` | Kiungo cha kawaida. |
| `Patch` | `string` | Patch renders the item as a link that updates the current page with htmx. |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.DropdownMenuLabel`

`DropdownMenuLabel(p DropdownMenuLabelProps)`

DropdownMenuLabel is a heading inside the menu.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Inset` | `bool` | Husogeza maandishi ndani, ili yajipange na vipengee vyenye aikoni. |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.DropdownMenuSeparator`

`DropdownMenuSeparator(p PartProps)`

DropdownMenuSeparator is a line between groups of items.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.DropdownMenuShortcut`

`DropdownMenuShortcut(p PartProps)`

DropdownMenuShortcut is a keyboard hint at the end of an item.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.DropdownMenuGroup`

`DropdownMenuGroup(p PartProps)`

DropdownMenuGroup groups related items under a DropdownMenuLabel.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: Menu Button

| Kitufe | Kitendo |
| --- | --- |
| `Enter`, `Space`, `ArrowDown` | Hufungua menyu na kuweka kitovu kwenye kipengee cha kwanza |
| `ArrowUp` | Hufungua menyu na kuweka kitovu kwenye kipengee cha mwisho |
| `ArrowDown`, `ArrowUp` | Huhama kati ya vipengee, na kurudi mwanzo ukifika mwisho |
| `Home`, `End` | Huenda kwenye kipengee cha kwanza au cha mwisho |
| `A`–`Z`, `a`–`z` | Utafutaji kwa kuandika: huenda kwenye kipengee kinachofuata ambacho jina lake linaanza na herufi ulizoandika |
| `Enter`, `Space` | Huendesha kipengee chenye kitovu na kufunga menyu |
| `Escape` | Hufunga menyu na kurudisha kitovu kwenye kitufe |
| `Tab` | Hufunga menyu na kupeleka kitovu mbele |
