# Context Menu

A menu that opens at the pointer on a right-click or a long press, or from the keyboard, with checkbox items, radio items, sub-menus and shortcuts.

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

## Installation

```bash
mix moja_ui.add context_menu
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.context_menu id="file-menu">
  <.context_menu_trigger>Right click here</.context_menu_trigger>
  <.context_menu_content>
    <.context_menu_item>Open</.context_menu_item>
  </.context_menu_content>
</.context_menu>
```

## Composition

```text
context_menu
├─ context_menu_trigger
└─ context_menu_content
   ├─ context_menu_item | _checkbox_item | _radio_group
   ├─ context_menu_sub
   ├─ context_menu_label
   └─ context_menu_separator
```

## Accessibility

A context menu is hidden until asked for, so offer the same actions elsewhere too.

## Context menu or dropdown menu

A `dropdown_menu` has a visible button. A `context_menu` is a shortcut on a thing.

## Examples

### Submenu

An item that opens a second menu.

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

### Shortcuts and a destructive item

Shortcuts shown at the end of the items.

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

### Groups

Labels and lines split a long menu.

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

### Icons

An icon at the start of each item.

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

### Checkbox items, radio items and a sub-menu

Checkbox and radio items that the server keeps.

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

### Destructive

variant="destructive" marks what cannot be undone.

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

### Right to left

The menu reads from the right.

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

## About

Built on UI SDK's menu with its context trigger
(`import "moja_ui/context_menu"`, which loads the same `menu` module as the
dropdown menu). The menu's inside is fixed once it has mounted: to change its
items from the server, pass `remount_on` (see `context_menu/1`).

    <.context_menu id="page">
      <.context_menu_trigger class="flex h-36 w-72 items-center justify-center rounded-md border border-dashed text-sm">
        Right-click here
      </.context_menu_trigger>
      <.context_menu_content class="w-52">
        <.context_menu_item on_select="back">Back</.context_menu_item>
        <.context_menu_item disabled>Forward</.context_menu_item>
        <.context_menu_separator />
        <.context_menu_checkbox_item value="bookmarks" checked on_change="toggle">
          Show bookmarks
        </.context_menu_checkbox_item>
      </.context_menu_content>
    </.context_menu>

The trigger is an area with a tab stop (`tabindex="0"`), so a keyboard user
can reach it and open the menu without a mouse. The menu opens where the
pointer is, or at the area when it is opened from the keyboard. Set
`disabled` on the trigger to leave the browser's own menu in place.

An item runs `on_select` (an event name or a `%JS{}`) through `phx-click`,
with `value` sent as `phx-value-value`. Checkbox items, radio groups and
sub-menus send what `MojaUI.Components.DropdownMenuExtras` describes, with
the context menu's `id`. A checked state the server changes later travels
on the wrapper: spread `context_menu_state/1` on `context_menu/1`.

## API Reference

### `<.context_menu>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` |  |
| `on_open_change` | `any` | `nil` | Event name or `%JS{}`; receives `%{"id" => id, "open" => boolean}`. |
| `target` | `any` | `nil` | `phx-target` for `on_open_change`. |
| `remount_on` | `any` | `nil` | Any term that changes when the items change on the server. A new value gives the wrapper a new id (`"#{id}-" <> hash`), so LiveView mounts the menu again with the new items. Leave it `nil` for a menu whose items never change. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.context_menu_trigger>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `disabled` | `boolean` | `false` | Leaves the browser's own menu in place for this area. |
| `tabindex` | `any` | `"0"` | The area's tab stop, which lets the keyboard open the menu. `"0"` by default. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.context_menu_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `side_offset` | `integer` | `0` | The gap between the pointer and the menu, in px. |
| `side` | `"top" \| "right" \| "bottom" \| "left"` | `"bottom"` | The side of the pointer it opens on. It flips to the other side when there is no room. |
| `align` | `"start" \| "center" \| "end"` | `"start"` | How it lines up with the pointer. `start` and `end` follow the page's direction. |
| `align_offset` | `integer` | `0` | Moves it past the pointer, in px. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.context_menu_item>`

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

### `<.context_menu_checkbox_item>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `value` (Required) | `string` | `—` | Names the item: the `"item"` of `on_change` and the key in `context_menu_state/1`. |
| `checked` | `boolean` | `false` | Whether the item starts checked. Later changes from the server: `context_menu_state/1`. |
| `on_change` | `any` | `nil` | Event name or `%JS{}`. |
| `target` | `any` | `nil` | `phx-target` for `on_change`. |
| `disabled` | `boolean` | `false` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.context_menu_radio_group>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `name` (Required) | `string` | `—` | Names the group: the `"group"` of `on_change` and the key in `context_menu_state/1`. |
| `value` | `string` | `nil` | The value chosen at first. Later changes from the server: `context_menu_state/1`. |
| `on_change` | `any` | `nil` | Event name or `%JS{}`. |
| `target` | `any` | `nil` | `phx-target` for `on_change`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.context_menu_radio_item>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `value` (Required) | `string` | `—` |  |
| `disabled` | `boolean` | `false` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.context_menu_label>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `inset` | `boolean` | `false` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.context_menu_separator>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.context_menu_shortcut>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.context_menu_group>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.context_menu_sub>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.context_menu_sub_trigger>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `inset` | `boolean` | `false` |  |
| `disabled` | `boolean` | `false` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.context_menu_sub_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `side_offset` | `integer` | `0` | The gap between the trigger and the sub-menu, in px. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## API Reference (Go)

### `ui.ContextMenu`

`ContextMenu(p ContextMenuProps)`

ContextMenu is a menu opened at the pointer on a right-click or long press.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `OnOpenChange` | `moja.JS` | OnOpenChange runs when the menu opens or closes, with id and open. |
| `RemountOn` | `[]any` | RemountOn remounts the menu when any value in the slice changes. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ContextMenuTrigger`

`ContextMenuTrigger(p ContextMenuTriggerProps)`

ContextMenuTrigger is the area that opens the menu on right-click, long press, or keyboard context-menu request.

| Field | Type | Description |
| --- | --- | --- |
| `Disabled` | `bool` | Disabled leaves the browser's own context menu in place. |
| `TabIndex` | `string` | TabIndex defaults to "0" so keyboard users can reach the area. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ContextMenuContent`

`ContextMenuContent(p ContextMenuContentProps)`

ContextMenuContent is the floating panel that holds the menu items.

| Field | Type | Description |
| --- | --- | --- |
| `Side` | `string` | bottom (the default), top, right or left. |
| `Align` | `string` | start (the default), center or end. |
| `SideOffset` | `int` | The gap between the pointer and the menu, in px. |
| `AlignOffset` | `int` | Moves it past the pointer, in px. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ContextMenuItem`

`ContextMenuItem(p ContextMenuItemProps)`

ContextMenuItem is one action or link inside ContextMenuContent.

| Field | Type | Description |
| --- | --- | --- |
| `OnSelect` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Value` | `string` |  |
| `Variant` | `string` | default or destructive. |
| `Disabled` | `bool` | Whether it is switched off. |
| `Inset` | `bool` | Indents the text, to line up with items that have an icon. |
| `Href` | `string` | Where it leads. |
| `Patch` | `string` |  |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ContextMenuCheckboxItem`

`ContextMenuCheckboxItem(p ContextMenuCheckboxItemProps)`

ContextMenuCheckboxItem toggles on click or Enter/Space and keeps the menu open.

| Field | Type | Description |
| --- | --- | --- |
| `Value` | `string` |  |
| `Checked` | `bool` |  |
| `OnChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Disabled` | `bool` | Whether it is switched off. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ContextMenuRadioGroup`

`ContextMenuRadioGroup(p ContextMenuRadioGroupProps)`

ContextMenuRadioGroup holds radio items where one is chosen at a time.

| Field | Type | Description |
| --- | --- | --- |
| `Name` | `string` |  |
| `Value` | `string` |  |
| `OnChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ContextMenuRadioItem`

`ContextMenuRadioItem(p ContextMenuRadioItemProps)`

ContextMenuRadioItem is one choice in a ContextMenuRadioGroup.

| Field | Type | Description |
| --- | --- | --- |
| `Value` | `string` |  |
| `Disabled` | `bool` | Whether it is switched off. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ContextMenuLabel`

`ContextMenuLabel(p ContextMenuLabelProps)`

ContextMenuLabel is a heading inside the menu.

| Field | Type | Description |
| --- | --- | --- |
| `Inset` | `bool` |  |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ContextMenuSeparator`

`ContextMenuSeparator(p PartProps)`

ContextMenuSeparator is a line between groups of items.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ContextMenuShortcut`

`ContextMenuShortcut(p PartProps)`

ContextMenuShortcut is a keyboard hint at the end of an item.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ContextMenuGroup`

`ContextMenuGroup(p PartProps)`

ContextMenuGroup groups related items under a ContextMenuLabel.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ContextMenuSub`

`ContextMenuSub(p PartProps)`

ContextMenuSub wraps a ContextMenuSubTrigger and ContextMenuSubContent.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ContextMenuSubTrigger`

`ContextMenuSubTrigger(p ContextMenuSubTriggerProps)`

ContextMenuSubTrigger is the item that opens a ContextMenuSubContent.

| Field | Type | Description |
| --- | --- | --- |
| `Inset` | `bool` |  |
| `Disabled` | `bool` | Whether it is switched off. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ContextMenuSubContent`

`ContextMenuSubContent(p ContextMenuSubContentProps)`

ContextMenuSubContent is the floating panel of a sub-menu.

| Field | Type | Description |
| --- | --- | --- |
| `SideOffset` | `int` | The gap between the trigger and the sub-menu, in px. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ContextMenuState`

`ContextMenuState(checked map[string]bool, values map[string]string) templ.Attributes`

ContextMenuState returns wrapper attributes that push server-owned checkbox and radio states into the menu without echoing change events back.

## Keyboard

Pattern: Menu Button

| Key | Action |
| --- | --- |
| `Shift`+`F10`, `ContextMenu` | On the focused trigger area: opens the menu and focuses the first item |
| `ArrowDown`, `ArrowUp` | Moves between items, wrapping at the ends |
| `Home`, `End` | Moves to the first or the last item |
| `A`–`Z`, `a`–`z` | Typeahead: moves to the next item whose name starts with the typed text |
| `Enter`, `Space` | Runs the focused item (a checkbox or radio item keeps the menu open) |
| `ArrowRight` | On a sub-menu item: opens the sub-menu (`ArrowLeft` in right-to-left text) |
| `ArrowLeft` | In a sub-menu: closes it and returns to its item (`ArrowRight` in right-to-left text) |
| `Escape` | Closes the sub-menu, or the menu, and returns focus to the trigger area |
| `Tab` | Closes the menu and moves focus on |
