# Context Menu

Menyu inayofunguka mahali pa kishale kwa kubofya kulia au kubonyeza kwa muda, au kwa kibodi, yenye vipengee vya tiki, vya chaguo moja, menyu ndogo na mikato ya kibodi.

```elixir
defmodule MyAppWeb.ContextMenuBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ContextMenu

  def mount(socket), do: {:ok, assign(socket, tick: 0, chosen: nil, count: 0)}

  def handle_event("choose", %{"value" => value}, socket) do
    {:noreply, assign(socket, chosen: value, count: socket.assigns.count + 1)}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4" data-tick={@tick}>
      <.context_menu id="page-menu">
        <.context_menu_trigger
          id="page-menu-area"
          class="flex h-[150px] w-[300px] items-center justify-center rounded-md border border-dashed text-sm"
        >
          Right click here
        </.context_menu_trigger>
        <.context_menu_content class="w-52">
          <.context_menu_item on_select="choose" value="back" inset target={@myself}>
            Back
          </.context_menu_item>
          <.context_menu_item disabled inset>
            Forward
          </.context_menu_item>
          <.context_menu_item on_select="choose" value="reload" inset target={@myself}>
            Reload
          </.context_menu_item>
          <.context_menu_separator />
          <.context_menu_item on_select="choose" value="print" target={@myself}>
            Print
          </.context_menu_item>
        </.context_menu_content>
      </.context_menu>
      <p id="page-menu-chosen" class="text-sm text-muted-foreground" data-count={@count}>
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

func openContextMenuBasic() Example { return &contextMenuBasic{} }

type contextMenuBasic struct {
	ticks  int
	chosen string
	count  int
}

func (c *contextMenuBasic) tick(n int) { c.ticks = n }

func (c *contextMenuBasic) handle(e *Event) {
	if e.Name == "choose" {
		c.chosen = e.get("value")
		c.count++
	}
}

templ (c *contextMenuBasic) view() {
	<div id="example" class="flex flex-col items-start gap-4" data-tick={ strconv.Itoa(c.ticks) }>
		@ui.ContextMenu(ui.ContextMenuProps{ID: "page-menu"}) {
			@ui.ContextMenuTrigger(ui.ContextMenuTriggerProps{
				Class: "flex h-[150px] w-[300px] items-center justify-center rounded-md border border-dashed text-sm",
				Attrs: templ.Attributes{"id": "page-menu-area"},
			}) {
				Right click here
			}
			@ui.ContextMenuContent(ui.ContextMenuContentProps{Class: "w-52"}) {
				@ui.ContextMenuItem(ui.ContextMenuItemProps{OnSelect: moja.Post("choose"), Value: "back", Inset: true}) {
					Back
				}
				@ui.ContextMenuItem(ui.ContextMenuItemProps{Disabled: true, Inset: true}) {
					Forward
				}
				@ui.ContextMenuItem(ui.ContextMenuItemProps{OnSelect: moja.Post("choose"), Value: "reload", Inset: true}) {
					Reload
				}
				@ui.ContextMenuSeparator(ui.PartProps{})
				@ui.ContextMenuItem(ui.ContextMenuItemProps{OnSelect: moja.Post("choose"), Value: "print"}) {
					Print
				}
			}
		}
		<p id="page-menu-chosen" class="text-sm text-muted-foreground" data-count={ strconv.Itoa(c.count) }>
			if c.chosen != "" {
				{ fmt.Sprintf("Chosen: %v", c.chosen) }
			} else {
				Nothing chosen yet
			}
		</p>
	</div>
}
```

## Usakinishaji

```bash
mix moja_ui.add context_menu
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.context_menu id="file-menu">
  <.context_menu_trigger>Bofya kulia hapa</.context_menu_trigger>
  <.context_menu_content>
    <.context_menu_item>Fungua</.context_menu_item>
  </.context_menu_content>
</.context_menu>
```

## Muundo

```text
context_menu
├─ context_menu_trigger
└─ context_menu_content
   ├─ context_menu_item | _checkbox_item | _radio_group
   ├─ context_menu_sub
   ├─ context_menu_label
   └─ context_menu_separator
```

## Ufikikaji

Menyu hii imefichwa hadi iitwe, kwa hiyo toa vitendo hivyo mahali pengine pia.

## Context menu au dropdown menu

`dropdown_menu` ina kitufe kinachoonekana. `context_menu` ni njia ya mkato kwenye kitu.

## Mifano

### Menyu ndogo

Kipengee kinachofungua menyu ya pili.

```elixir
defmodule MyAppWeb.ContextMenuSubmenu do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ContextMenu

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs p-6">
      <.context_menu id="context-submenu">
        <.context_menu_trigger
          id="context-submenu-area"
          class="flex h-36 w-full items-center justify-center rounded-md border border-dashed text-sm"
        >
          Right click here
        </.context_menu_trigger>
        <.context_menu_content class="w-52">
          <.context_menu_item>Open</.context_menu_item>
          <.context_menu_sub>
            <.context_menu_sub_trigger>Move to</.context_menu_sub_trigger>
            <.context_menu_sub_content class="w-44">
              <.context_menu_item>Inbox</.context_menu_item>
              <.context_menu_item>Archive</.context_menu_item>
            </.context_menu_sub_content>
          </.context_menu_sub>
          <.context_menu_item>Rename</.context_menu_item>
        </.context_menu_content>
      </.context_menu>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ contextMenuSubmenu() {
	<div id="example" class="w-full max-w-xs p-6">
		@ui.ContextMenu(ui.ContextMenuProps{ID: "context-submenu"}) {
			@ui.ContextMenuTrigger(ui.ContextMenuTriggerProps{
				Class: "flex h-36 w-full items-center justify-center rounded-md border border-dashed text-sm",
				Attrs: templ.Attributes{"id": "context-submenu-area"},
			}) {
				Right click here
			}
			@ui.ContextMenuContent(ui.ContextMenuContentProps{Class: "w-52"}) {
				@ui.ContextMenuItem(ui.ContextMenuItemProps{}) {
					Open
				}
				@ui.ContextMenuSub(ui.PartProps{}) {
					@ui.ContextMenuSubTrigger(ui.ContextMenuSubTriggerProps{}) {
						Move to
					}
					@ui.ContextMenuSubContent(ui.ContextMenuSubContentProps{Class: "w-44"}) {
						@ui.ContextMenuItem(ui.ContextMenuItemProps{}) {
							Inbox
						}
						@ui.ContextMenuItem(ui.ContextMenuItemProps{}) {
							Archive
						}
					}
				}
				@ui.ContextMenuItem(ui.ContextMenuItemProps{}) {
					Rename
				}
			}
		}
	</div>
}
```

### Njia za mkato na kipengee cha kufuta

Njia za mkato zinazoonyeshwa mwishoni mwa vipengee.

```elixir
defmodule MyAppWeb.ContextMenuWithShortcuts do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ContextMenu

  # Shortcut hints are key symbols, the same in every language, so they are
  # not translated.
  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.context_menu id="shortcuts-menu">
        <.context_menu_trigger
          id="shortcuts-menu-area"
          class="flex h-[150px] w-[300px] items-center justify-center rounded-md border border-dashed text-sm"
        >
          Right click here
        </.context_menu_trigger>
        <.context_menu_content class="w-56">
          <.context_menu_group>
            <.context_menu_label>Edit</.context_menu_label>
            <.context_menu_item>
              Cut
              <.context_menu_shortcut>{"⌘X"}</.context_menu_shortcut>
            </.context_menu_item>
            <.context_menu_item>
              Copy
              <.context_menu_shortcut>{"⌘C"}</.context_menu_shortcut>
            </.context_menu_item>
            <.context_menu_item>
              Paste
              <.context_menu_shortcut>{"⌘V"}</.context_menu_shortcut>
            </.context_menu_item>
          </.context_menu_group>
          <.context_menu_separator />
          <.context_menu_item variant="destructive">
            Delete
            <.context_menu_shortcut>{"⌫"}</.context_menu_shortcut>
          </.context_menu_item>
        </.context_menu_content>
      </.context_menu>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ contextMenuWithShortcuts() {
	<div id="example">
		@ui.ContextMenu(ui.ContextMenuProps{ID: "shortcuts-menu"}) {
			@ui.ContextMenuTrigger(ui.ContextMenuTriggerProps{
				Class: "flex h-[150px] w-[300px] items-center justify-center rounded-md border border-dashed text-sm",
				Attrs: templ.Attributes{"id": "shortcuts-menu-area"},
			}) {
				Right click here
			}
			@ui.ContextMenuContent(ui.ContextMenuContentProps{Class: "w-56"}) {
				@ui.ContextMenuGroup(ui.PartProps{}) {
					@ui.ContextMenuLabel(ui.ContextMenuLabelProps{}) {
						Edit
					}
					@ui.ContextMenuItem(ui.ContextMenuItemProps{}) {
						Cut
						@ui.ContextMenuShortcut(ui.PartProps{}) {
							⌘X
						}
					}
					@ui.ContextMenuItem(ui.ContextMenuItemProps{}) {
						Copy
						@ui.ContextMenuShortcut(ui.PartProps{}) {
							⌘C
						}
					}
					@ui.ContextMenuItem(ui.ContextMenuItemProps{}) {
						Paste
						@ui.ContextMenuShortcut(ui.PartProps{}) {
							⌘V
						}
					}
				}
				@ui.ContextMenuSeparator(ui.PartProps{})
				@ui.ContextMenuItem(ui.ContextMenuItemProps{Variant: "destructive"}) {
					Delete
					@ui.ContextMenuShortcut(ui.PartProps{}) {
						⌫
					}
				}
			}
		}
	</div>
}
```

### Makundi

Lebo na mistari hugawanya menyu ndefu.

```elixir
defmodule MyAppWeb.ContextMenuGroups do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ContextMenu

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs p-6">
      <.context_menu id="context-groups">
        <.context_menu_trigger
          id="context-groups-area"
          class="flex h-36 w-full items-center justify-center rounded-md border border-dashed text-sm"
        >
          Right click here
        </.context_menu_trigger>
        <.context_menu_content class="w-52">
          <.context_menu_group>
            <.context_menu_label>File</.context_menu_label>
            <.context_menu_item>New</.context_menu_item>
            <.context_menu_item>Open</.context_menu_item>
          </.context_menu_group>
          <.context_menu_separator />
          <.context_menu_group>
            <.context_menu_label>Edit</.context_menu_label>
            <.context_menu_item>Copy</.context_menu_item>
            <.context_menu_item>Paste</.context_menu_item>
          </.context_menu_group>
        </.context_menu_content>
      </.context_menu>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ contextMenuGroups() {
	<div id="example" class="w-full max-w-xs p-6">
		@ui.ContextMenu(ui.ContextMenuProps{ID: "context-groups"}) {
			@ui.ContextMenuTrigger(ui.ContextMenuTriggerProps{
				Class: "flex h-36 w-full items-center justify-center rounded-md border border-dashed text-sm",
				Attrs: templ.Attributes{"id": "context-groups-area"},
			}) {
				Right click here
			}
			@ui.ContextMenuContent(ui.ContextMenuContentProps{Class: "w-52"}) {
				@ui.ContextMenuGroup(ui.PartProps{}) {
					@ui.ContextMenuLabel(ui.ContextMenuLabelProps{}) {
						File
					}
					@ui.ContextMenuItem(ui.ContextMenuItemProps{}) {
						New
					}
					@ui.ContextMenuItem(ui.ContextMenuItemProps{}) {
						Open
					}
				}
				@ui.ContextMenuSeparator(ui.PartProps{})
				@ui.ContextMenuGroup(ui.PartProps{}) {
					@ui.ContextMenuLabel(ui.ContextMenuLabelProps{}) {
						Edit
					}
					@ui.ContextMenuItem(ui.ContextMenuItemProps{}) {
						Copy
					}
					@ui.ContextMenuItem(ui.ContextMenuItemProps{}) {
						Paste
					}
				}
			}
		}
	</div>
}
```

### Aikoni

Ikoni mwanzoni mwa kila kipengee.

```elixir
defmodule MyAppWeb.ContextMenuIcons do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ContextMenu
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs p-6">
      <.context_menu id="context-icons">
        <.context_menu_trigger
          id="context-icons-area"
          class="flex h-36 w-full items-center justify-center rounded-md border border-dashed text-sm"
        >
          Right click here
        </.context_menu_trigger>
        <.context_menu_content class="w-52">
          <.context_menu_item><.icon name="copy" />Copy</.context_menu_item>
          <.context_menu_item>
            <.icon name="download" />Download
          </.context_menu_item>
          <.context_menu_item>
            <.icon name="upload" />Upload
          </.context_menu_item>
          <.context_menu_item>
            <.icon name="external-link" />Open in a new tab
          </.context_menu_item>
        </.context_menu_content>
      </.context_menu>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ contextMenuIcons() {
	<div id="example" class="w-full max-w-xs p-6">
		@ui.ContextMenu(ui.ContextMenuProps{ID: "context-icons"}) {
			@ui.ContextMenuTrigger(ui.ContextMenuTriggerProps{
				Class: "flex h-36 w-full items-center justify-center rounded-md border border-dashed text-sm",
				Attrs: templ.Attributes{"id": "context-icons-area"},
			}) {
				Right click here
			}
			@ui.ContextMenuContent(ui.ContextMenuContentProps{Class: "w-52"}) {
				@ui.ContextMenuItem(ui.ContextMenuItemProps{}) {
					@ui.Icon(ui.IconProps{Name: "copy"})
					Copy
				}
				@ui.ContextMenuItem(ui.ContextMenuItemProps{}) {
					@ui.Icon(ui.IconProps{Name: "download"})
					Download
				}
				@ui.ContextMenuItem(ui.ContextMenuItemProps{}) {
					@ui.Icon(ui.IconProps{Name: "upload"})
					Upload
				}
				@ui.ContextMenuItem(ui.ContextMenuItemProps{}) {
					@ui.Icon(ui.IconProps{Name: "external-link"})
					Open in a new tab
				}
			}
		}
	</div>
}
```

### Vipengee vya kisanduku cha kuteua, vya redio na menyu ndogo

Vipengee vya kuchagua ambavyo seva inavihifadhi.

```elixir
defmodule MyAppWeb.ContextMenuWithOptions do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ContextMenu
  import MyAppWeb.Components.UI.Button

  def mount(socket),
    do: {:ok, assign(socket, tick: 0, bookmarks: true, urls: false, person: "amina", chosen: nil)}

  def handle_event("toggle", %{"item" => "bookmarks", "checked" => checked}, socket),
    do: {:noreply, assign(socket, :bookmarks, checked)}

  def handle_event("toggle", %{"item" => "urls", "checked" => checked}, socket),
    do: {:noreply, assign(socket, :urls, checked)}

  def handle_event("person", %{"value" => value}, socket),
    do: {:noreply, assign(socket, :person, value)}

  def handle_event("choose", %{"value" => value}, socket),
    do: {:noreply, assign(socket, :chosen, value)}

  # The server changes the state itself: no change event comes back.
  def handle_event("reset", _params, socket),
    do: {:noreply, assign(socket, bookmarks: false, urls: true, person: "juma")}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4">
      <.context_menu
        id="options-menu"
        {context_menu_state(checked: %{"bookmarks" => @bookmarks, "urls" => @urls}, values: %{"person" => @person})}
      >
        <.context_menu_trigger
          id="options-menu-area"
          class="flex h-[150px] w-[300px] items-center justify-center rounded-md border border-dashed text-sm"
        >
          Right click here
        </.context_menu_trigger>
        <.context_menu_content class="w-64">
          <.context_menu_sub>
            <.context_menu_sub_trigger inset>
              More Tools
            </.context_menu_sub_trigger>
            <.context_menu_sub_content class="w-48">
              <.context_menu_item on_select="choose" value="save_page" target={@myself}>
                Save Page...
              </.context_menu_item>
              <.context_menu_item on_select="choose" value="shortcut" target={@myself}>
                Create Shortcut...
              </.context_menu_item>
              <.context_menu_separator />
              <.context_menu_item
                variant="destructive"
                on_select="choose"
                value="delete"
                target={@myself}
              >
                Delete
              </.context_menu_item>
            </.context_menu_sub_content>
          </.context_menu_sub>
          <.context_menu_separator />
          <.context_menu_checkbox_item
            value="bookmarks"
            checked={@bookmarks}
            on_change="toggle"
            target={@myself}
          >
            Show Bookmarks
          </.context_menu_checkbox_item>
          <.context_menu_checkbox_item
            value="urls"
            checked={@urls}
            on_change="toggle"
            target={@myself}
          >
            Show Full URLs
          </.context_menu_checkbox_item>
          <.context_menu_separator />
          <.context_menu_label inset>People</.context_menu_label>
          <.context_menu_radio_group
            name="person"
            value={@person}
            on_change="person"
            target={@myself}
          >
            <.context_menu_radio_item value="amina">{"Amina Hassan"}</.context_menu_radio_item>
            <.context_menu_radio_item value="juma">{"Juma Mwita"}</.context_menu_radio_item>
          </.context_menu_radio_group>
        </.context_menu_content>
      </.context_menu>
      <.button
        id="options-reset"
        variant="outline"
        size="sm"
        phx-click="reset"
        phx-target={@myself}
      >
        Reset the options
      </.button>
      <p id="options-menu-state" class="text-sm text-muted-foreground">
        {gettext("Bookmarks: %{bookmarks}, full URLs: %{urls}, person: %{person}",
          bookmarks: to_string(@bookmarks),
          urls: to_string(@urls),
          person: @person
        )}
      </p>
      <p id="options-menu-chosen" class="text-sm text-muted-foreground">
        {if @chosen, do: gettext("Chosen: %{value}", value: @chosen)}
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

func openContextMenuWithOptions() Example {
	return &contextMenuWithOptions{bookmarks: true, person: "amina"}
}

type contextMenuWithOptions struct {
	bookmarks bool
	urls      bool
	person    string
	chosen    string
}

func (c *contextMenuWithOptions) handle(e *Event) {
	switch e.Name {
	case "toggle":
		checked := e.get("checked") == "true"
		switch e.get("item") {
		case "bookmarks":
			c.bookmarks = checked
		case "urls":
			c.urls = checked
		}
	case "person":
		c.person = e.get("value")
	case "choose":
		c.chosen = e.get("value")
	case "reset":
		c.bookmarks, c.urls, c.person = false, true, "juma"
	}
}

templ (c *contextMenuWithOptions) view() {
	<div id="example" class="flex flex-col items-start gap-4">
		@ui.ContextMenu(ui.ContextMenuProps{
			ID: "options-menu",
			Attrs: ui.ContextMenuState(
				map[string]bool{"bookmarks": c.bookmarks, "urls": c.urls},
				map[string]string{"person": c.person},
			),
		}) {
			@ui.ContextMenuTrigger(ui.ContextMenuTriggerProps{
				Class: "flex h-[150px] w-[300px] items-center justify-center rounded-md border border-dashed text-sm",
				Attrs: templ.Attributes{"id": "options-menu-area"},
			}) {
				Right click here
			}
			@ui.ContextMenuContent(ui.ContextMenuContentProps{Class: "w-64"}) {
				@ui.ContextMenuSub(ui.PartProps{}) {
					@ui.ContextMenuSubTrigger(ui.ContextMenuSubTriggerProps{Inset: true}) {
						More Tools
					}
					@ui.ContextMenuSubContent(ui.ContextMenuSubContentProps{Class: "w-48"}) {
						@ui.ContextMenuItem(ui.ContextMenuItemProps{OnSelect: moja.Post("choose"), Value: "save_page"}) {
							Save Page...
						}
						@ui.ContextMenuItem(ui.ContextMenuItemProps{OnSelect: moja.Post("choose"), Value: "shortcut"}) {
							Create Shortcut...
						}
						@ui.ContextMenuSeparator(ui.PartProps{})
						@ui.ContextMenuItem(ui.ContextMenuItemProps{Variant: "destructive", OnSelect: moja.Post("choose"), Value: "delete"}) {
							Delete
						}
					}
				}
				@ui.ContextMenuSeparator(ui.PartProps{})
				@ui.ContextMenuCheckboxItem(ui.ContextMenuCheckboxItemProps{Value: "bookmarks", Checked: c.bookmarks, OnChange: moja.Post("toggle")}) {
					Show Bookmarks
				}
				@ui.ContextMenuCheckboxItem(ui.ContextMenuCheckboxItemProps{Value: "urls", Checked: c.urls, OnChange: moja.Post("toggle")}) {
					Show Full URLs
				}
				@ui.ContextMenuSeparator(ui.PartProps{})
				@ui.ContextMenuLabel(ui.ContextMenuLabelProps{Inset: true}) {
					People
				}
				@ui.ContextMenuRadioGroup(ui.ContextMenuRadioGroupProps{Name: "person", Value: c.person, OnChange: moja.Post("person")}) {
					@ui.ContextMenuRadioItem(ui.ContextMenuRadioItemProps{Value: "amina"}) {
						Amina Hassan
					}
					@ui.ContextMenuRadioItem(ui.ContextMenuRadioItemProps{Value: "juma"}) {
						Juma Mwita
					}
				}
			}
		}
		@ui.Button(ui.ButtonProps{
			ID:      "options-reset",
			Variant: "outline",
			Size:    "sm",
			Attrs:   moja.OnClick(moja.Post("reset")),
		}) {
			Reset the options
		}
		<p id="options-menu-state" class="text-sm text-muted-foreground">
			{ fmt.Sprintf("Bookmarks: %v, full URLs: %v, person: %v", strconv.FormatBool(c.bookmarks), strconv.FormatBool(c.urls), c.person) }
		</p>
		<p id="options-menu-chosen" class="text-sm text-muted-foreground">
			if c.chosen != "" {
				{ fmt.Sprintf("Chosen: %v", c.chosen) }
			}
		</p>
	</div>
}
```

### Ya hatari

variant="destructive" inaweka alama kwa kisichoweza kutenduliwa.

```elixir
defmodule MyAppWeb.ContextMenuDestructive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ContextMenu
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs p-6">
      <.context_menu id="context-destructive">
        <.context_menu_trigger
          id="context-destructive-area"
          class="flex h-36 w-full items-center justify-center rounded-md border border-dashed text-sm"
        >
          Right click here
        </.context_menu_trigger>
        <.context_menu_content class="w-52">
          <.context_menu_item>Archive</.context_menu_item>
          <.context_menu_separator />
          <.context_menu_item variant="destructive">
            <.icon name="circle-x" />Delete
          </.context_menu_item>
        </.context_menu_content>
      </.context_menu>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ contextMenuDestructive() {
	<div id="example" class="w-full max-w-xs p-6">
		@ui.ContextMenu(ui.ContextMenuProps{ID: "context-destructive"}) {
			@ui.ContextMenuTrigger(ui.ContextMenuTriggerProps{
				Class: "flex h-36 w-full items-center justify-center rounded-md border border-dashed text-sm",
				Attrs: templ.Attributes{"id": "context-destructive-area"},
			}) {
				Right click here
			}
			@ui.ContextMenuContent(ui.ContextMenuContentProps{Class: "w-52"}) {
				@ui.ContextMenuItem(ui.ContextMenuItemProps{}) {
					Archive
				}
				@ui.ContextMenuSeparator(ui.PartProps{})
				@ui.ContextMenuItem(ui.ContextMenuItemProps{Variant: "destructive"}) {
					@ui.Icon(ui.IconProps{Name: "circle-x"})
					Delete
				}
			}
		}
	</div>
}
```

### Kulia kwenda kushoto

Menyu inasomwa kutoka kulia.

```elixir
defmodule MyAppWeb.ContextMenuRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ContextMenu

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-xs p-6">
      <.context_menu id="context-rtl">
        <.context_menu_trigger
          id="context-rtl-area"
          class="flex h-36 w-full items-center justify-center rounded-md border border-dashed text-sm"
        >
          Right click here
        </.context_menu_trigger>
        <.context_menu_content class="w-52">
          <.context_menu_item>Back</.context_menu_item>
          <.context_menu_item>Reload</.context_menu_item>
          <.context_menu_item>Print</.context_menu_item>
        </.context_menu_content>
      </.context_menu>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ contextMenuRTL() {
	<div id="example" dir="rtl" class="w-full max-w-xs p-6">
		@ui.ContextMenu(ui.ContextMenuProps{ID: "context-rtl"}) {
			@ui.ContextMenuTrigger(ui.ContextMenuTriggerProps{
				Class: "flex h-36 w-full items-center justify-center rounded-md border border-dashed text-sm",
				Attrs: templ.Attributes{"id": "context-rtl-area"},
			}) {
				Right click here
			}
			@ui.ContextMenuContent(ui.ContextMenuContentProps{Class: "w-52"}) {
				@ui.ContextMenuItem(ui.ContextMenuItemProps{}) {
					Back
				}
				@ui.ContextMenuItem(ui.ContextMenuItemProps{}) {
					Reload
				}
				@ui.ContextMenuItem(ui.ContextMenuItemProps{}) {
					Print
				}
			}
		}
	</div>
}
```

## Kuhusu

Kimejengwa juu ya menyu ya UI SDK pamoja na kifyatuo chake cha muktadha (`import "moja_ui/context_menu"`, inayopakia moduli ileile ya `menu` kama menyu ya vitendo). Ndani ya menyu hakubadiliki baada ya kupachikwa: ili kubadilisha vipengee vyake kutoka kwa seva, tumia `remount_on` (tazama `context_menu/1`).

```heex
<.context_menu id="page">
  <.context_menu_trigger class="flex h-36 w-72 items-center justify-center rounded-md border border-dashed text-sm">
    Bofya kulia hapa
  </.context_menu_trigger>
  <.context_menu_content class="w-52">
    <.context_menu_item on_select="back">Rudi nyuma</.context_menu_item>
    <.context_menu_item disabled>Songa mbele</.context_menu_item>
    <.context_menu_separator />
    <.context_menu_checkbox_item value="bookmarks" checked on_change="toggle">
      Onyesha alamisho
    </.context_menu_checkbox_item>
  </.context_menu_content>
</.context_menu>
```

Kifyatuo ni eneo lenye kituo cha Tab (`tabindex="0"`), kwa hiyo mtumiaji wa kibodi anaweza kulifikia na kufungua menyu bila kipanya. Menyu hufunguka mahali kilipo kielekezi, au kwenye eneo lenyewe ikifunguliwa kwa kibodi. Weka `disabled` kwenye kifyatuo ili menyu ya kivinjari ibaki.

Kipengee huendesha `on_select` (jina la tukio au `%JS{}`) kupitia `phx-click`, na `value` hutumwa kama `phx-value-value`. Vipengee vya kisanduku cha kuteua, vikundi vya redio na menyu ndogo hutuma kile `MojaUI.Components.DropdownMenuExtras` inachoeleza, pamoja na `id` ya menyu ya muktadha. Hali ya kuteuliwa ambayo seva inabadilisha baadaye husafiri kwenye kifuniko: weka `context_menu_state/1` kwenye `context_menu/1`.

## Marejeo ya API

### `<.context_menu>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | Kitambulisho cha kifuniko. Kipengele cha UI SDK ni `"#{id}-menu"`. |
| `on_open_change` | `any` | `nil` | Jina la tukio au `%JS{}`; hupokea `%{"id" => id, "open" => boolean}`. |
| `target` | `any` | `nil` | `phx-target` kwa `on_open_change`. |
| `remount_on` | `any` | `nil` | Thamani yoyote inayobadilika vipengee vinapobadilika kwenye seva. Thamani mpya hupa kifuniko kitambulisho kipya (`"#{id}-" <> hash`), kwa hiyo LiveView huipachika menyu upya ikiwa na vipengee vipya. Iache `nil` kwa menyu ambayo vipengee vyake havibadiliki. |
| `class` | `any` | `nil` | Madarasa ya ziada ya kifuniko, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye kifuniko. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.context_menu_trigger>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `disabled` | `boolean` | `false` | Huacha menyu ya kivinjari mahali pake kwa eneo hili. |
| `tabindex` | `any` | `"0"` | Kituo cha Tab cha eneo, kinachomwezesha mtumiaji wa kibodi kufungua menyu. Chaguo-msingi ni `"0"`. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye `ui-menu-context-trigger`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.context_menu_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `side_offset` | `integer` | `0` | Nafasi kati ya kielekezi na menyu, kwa px. Chaguo-msingi ni 0. |
| `side` | `"top" \| "right" \| "bottom" \| "left"` | `"bottom"` | upande wa kielekezi ambapo menyu hufunguka: `top`, `right`, `bottom` (kawaida) au `left`. |
| `align` | `"start" \| "center" \| "end"` | `"start"` | jinsi inavyojipanga na kielekezi: `start` (kawaida), `center` au `end`. |
| `align_offset` | `integer` | `0` | huisogeza kando ya ukingo huo, kwa px. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye `ui-menu-content`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.context_menu_item>`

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

### `<.context_menu_checkbox_item>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `value` (Inahitajika) | `string` | `—` | Jina la kipengee; hutumwa kama `"item"` na ndilo ufunguo katika `context_menu_state/1`. |
| `checked` | `boolean` | `false` | Hali ya kuanzia: kama kipengee kimeteuliwa. |
| `on_change` | `any` | `nil` | Jina la tukio au `%JS{}`; hupokea `%{"id" => id, "item" => value, "checked" => boolean}`. |
| `target` | `any` | `nil` | `phx-target` kwa `on_change`. |
| `disabled` | `boolean` | `false` | Kipengee hakiwezi kuchaguliwa, lakini bado kinapatikana kwa kibodi. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye kipengee. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.context_menu_radio_group>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `name` (Inahitajika) | `string` | `—` | Jina la kikundi; hutumwa kama `"group"` na ndilo ufunguo katika `context_menu_state/1`. |
| `value` | `string` | `nil` | Hali ya kuanzia: thamani ya kipengee kilichochaguliwa. |
| `on_change` | `any` | `nil` | Jina la tukio au `%JS{}`; hupokea `%{"id" => id, "group" => name, "value" => value}`. |
| `target` | `any` | `nil` | `phx-target` kwa `on_change`. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye kikundi. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.context_menu_radio_item>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `value` (Inahitajika) | `string` | `—` | Thamani ya kipengee; huhitajika. |
| `disabled` | `boolean` | `false` | Kipengee hakiwezi kuchaguliwa, lakini bado kinapatikana kwa kibodi. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye kipengee. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.context_menu_label>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `inset` | `boolean` | `false` | Husogeza maandishi ndani, ili yajipange na vipengee vyenye aikoni. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.context_menu_separator>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

### `<.context_menu_shortcut>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.context_menu_group>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.context_menu_sub>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.context_menu_sub_trigger>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `inset` | `boolean` | `false` | Husogeza maandishi ndani, ili yajipange na vipengee vyenye aikoni. |
| `disabled` | `boolean` | `false` | Menyu ndogo haifunguki, lakini kipengee bado kinapatikana kwa kibodi. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.context_menu_sub_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `side_offset` | `integer` | `0` | Nafasi kati ya kipengee na menyu ndogo, kwa px. Chaguo-msingi ni 0. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

## Marejeo ya API (Go)

### `ui.ContextMenu`

`ContextMenu(p ContextMenuProps)`

ContextMenu is a menu opened at the pointer on a right-click or long press.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `OnOpenChange` | `moja.JS` | OnOpenChange runs when the menu opens or closes, with id and open. |
| `RemountOn` | `[]any` | RemountOn remounts the menu when any value in the slice changes. |
| `Class` | `string` | Madarasa ya ziada ya kifuniko, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ContextMenuTrigger`

`ContextMenuTrigger(p ContextMenuTriggerProps)`

ContextMenuTrigger is the area that opens the menu on right-click, long press, or keyboard context-menu request.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Disabled` | `bool` | Huacha menyu ya kivinjari mahali pake kwa eneo hili. |
| `TabIndex` | `string` | Kituo cha Tab cha eneo, kinachomwezesha mtumiaji wa kibodi kufungua menyu. Chaguo-msingi ni `"0"`. |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ContextMenuContent`

`ContextMenuContent(p ContextMenuContentProps)`

ContextMenuContent is the floating panel that holds the menu items.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Side` | `string` | upande wa kielekezi ambapo menyu hufunguka: `top`, `right`, `bottom` (kawaida) au `left`. |
| `Align` | `string` | jinsi inavyojipanga na kielekezi: `start` (kawaida), `center` au `end`. |
| `SideOffset` | `int` | Nafasi kati ya kielekezi na menyu, kwa px. Chaguo-msingi ni 0. |
| `AlignOffset` | `int` | huisogeza kando ya ukingo huo, kwa px. |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ContextMenuItem`

`ContextMenuItem(p ContextMenuItemProps)`

ContextMenuItem is one action or link inside ContextMenuContent.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `OnSelect` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
| `Value` | `string` |  |
| `Variant` | `string` | `default`, au `destructive` kwa kitendo cha kufuta. |
| `Disabled` | `bool` | Kipengee hakiwezi kuchaguliwa, lakini bado kinapatikana kwa kibodi. |
| `Inset` | `bool` | Husogeza maandishi ndani, ili yajipange na vipengee vyenye aikoni. |
| `Href` | `string` | Kiungo cha kawaida. |
| `Patch` | `string` |  |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ContextMenuCheckboxItem`

`ContextMenuCheckboxItem(p ContextMenuCheckboxItemProps)`

ContextMenuCheckboxItem toggles on click or Enter/Space and keeps the menu open.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Value` | `string` |  |
| `Checked` | `bool` | Hali ya kuanzia: kama kipengee kimeteuliwa. |
| `OnChange` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
| `Disabled` | `bool` | Kipengee hakiwezi kuchaguliwa, lakini bado kinapatikana kwa kibodi. |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ContextMenuRadioGroup`

`ContextMenuRadioGroup(p ContextMenuRadioGroupProps)`

ContextMenuRadioGroup holds radio items where one is chosen at a time.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Name` | `string` |  |
| `Value` | `string` | Hali ya kuanzia: thamani ya kipengee kilichochaguliwa. |
| `OnChange` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ContextMenuRadioItem`

`ContextMenuRadioItem(p ContextMenuRadioItemProps)`

ContextMenuRadioItem is one choice in a ContextMenuRadioGroup.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Value` | `string` | Thamani ya kipengee; huhitajika. |
| `Disabled` | `bool` | Kipengee hakiwezi kuchaguliwa, lakini bado kinapatikana kwa kibodi. |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ContextMenuLabel`

`ContextMenuLabel(p ContextMenuLabelProps)`

ContextMenuLabel is a heading inside the menu.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Inset` | `bool` | Husogeza maandishi ndani, ili yajipange na vipengee vyenye aikoni. |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ContextMenuSeparator`

`ContextMenuSeparator(p PartProps)`

ContextMenuSeparator is a line between groups of items.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ContextMenuShortcut`

`ContextMenuShortcut(p PartProps)`

ContextMenuShortcut is a keyboard hint at the end of an item.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ContextMenuGroup`

`ContextMenuGroup(p PartProps)`

ContextMenuGroup groups related items under a ContextMenuLabel.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ContextMenuSub`

`ContextMenuSub(p PartProps)`

ContextMenuSub wraps a ContextMenuSubTrigger and ContextMenuSubContent.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ContextMenuSubTrigger`

`ContextMenuSubTrigger(p ContextMenuSubTriggerProps)`

ContextMenuSubTrigger is the item that opens a ContextMenuSubContent.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Inset` | `bool` | Husogeza maandishi ndani, ili yajipange na vipengee vyenye aikoni. |
| `Disabled` | `bool` | Menyu ndogo haifunguki, lakini kipengee bado kinapatikana kwa kibodi. |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ContextMenuSubContent`

`ContextMenuSubContent(p ContextMenuSubContentProps)`

ContextMenuSubContent is the floating panel of a sub-menu.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `SideOffset` | `int` | Nafasi kati ya kipengee na menyu ndogo, kwa px. Chaguo-msingi ni 0. |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.ContextMenuState`

`ContextMenuState(checked map[string]bool, values map[string]string) templ.Attributes`

ContextMenuState returns wrapper attributes that push server-owned checkbox and radio states into the menu without echoing change events back.

## Kibodi

Mtindo: Menu Button

| Kitufe | Kitendo |
| --- | --- |
| `Shift`+`F10`, `ContextMenu` | Kwenye eneo la kifyatuo lenye kitovu: hufungua menyu na kuweka kitovu kwenye kipengee cha kwanza |
| `ArrowDown`, `ArrowUp` | Huhama kati ya vipengee, na kurudi mwanzo ukifika mwisho |
| `Home`, `End` | Huenda kwenye kipengee cha kwanza au cha mwisho |
| `A`–`Z`, `a`–`z` | Utafutaji kwa kuandika: huenda kwenye kipengee kinachofuata ambacho jina lake linaanza na herufi ulizoandika |
| `Enter`, `Space` | Huendesha kipengee chenye kitovu (kipengee cha kisanduku cha kuteua au cha redio huiacha menyu wazi) |
| `ArrowRight` | Kwenye kipengee cha menyu ndogo: huifungua (`ArrowLeft` kwenye maandishi ya kulia-kwenda-kushoto) |
| `ArrowLeft` | Ndani ya menyu ndogo: huifunga na kurudi kwenye kipengee chake (`ArrowRight` kwenye maandishi ya kulia-kwenda-kushoto) |
| `Escape` | Hufunga menyu ndogo, au menyu, na kurudisha kitovu kwenye eneo la kifyatuo |
| `Tab` | Hufunga menyu na kupeleka kitovu mbele |

Kwa kipanya, kubofya kulia hufungua menyu (kubofya kulia mara ya pili huihamisha). Kwenye skrini ya kugusa, kubonyeza kwa muda mrefu hufanya vivyo hivyo.
