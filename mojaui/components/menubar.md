# Menubar

A bar of menus, as in a desktop application, with one tab stop, arrow keys between menus, shortcuts, checkbox and radio items and sub-menus.

```elixir
defmodule MyAppWeb.MenubarBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Menubar

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, chosen: nil, count: 0)}

  @impl true
  def handle_event("choose", %{"value" => value}, socket) do
    {:noreply, assign(socket, chosen: value, count: socket.assigns.count + 1)}
  end

  # Shortcut hints are key symbols, the same in every language, so they are
  # not translated.
  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4" data-tick={@tick}>
      <.menubar id="app-bar" label="Application" class="w-fit">
        <.menubar_menu>
          <.menubar_trigger id="app-bar-file">File</.menubar_trigger>
          <.menubar_content>
            <.menubar_item on_select="choose" value="new_tab" target={@myself}>
              New Tab
              <.menubar_shortcut>{"⌘T"}</.menubar_shortcut>
            </.menubar_item>
            <.menubar_item on_select="choose" value="new_window" target={@myself}>
              New Window
              <.menubar_shortcut>{"⌘N"}</.menubar_shortcut>
            </.menubar_item>
            <.menubar_item disabled>New Incognito Window</.menubar_item>
            <.menubar_separator />
            <.menubar_sub>
              <.menubar_sub_trigger>Share</.menubar_sub_trigger>
              <.menubar_sub_content>
                <.menubar_item on_select="choose" value="email" target={@myself}>
                  Email link
                </.menubar_item>
                <.menubar_item on_select="choose" value="messages" target={@myself}>
                  Messages
                </.menubar_item>
                <.menubar_item on_select="choose" value="notes" target={@myself}>
                  Notes
                </.menubar_item>
              </.menubar_sub_content>
            </.menubar_sub>
            <.menubar_separator />
            <.menubar_item on_select="choose" value="print" target={@myself}>
              Print...
              <.menubar_shortcut>{"⌘P"}</.menubar_shortcut>
            </.menubar_item>
          </.menubar_content>
        </.menubar_menu>
        <.menubar_menu>
          <.menubar_trigger id="app-bar-edit">Edit</.menubar_trigger>
          <.menubar_content>
            <.menubar_item on_select="choose" value="undo" target={@myself}>
              Undo
              <.menubar_shortcut>{"⌘Z"}</.menubar_shortcut>
            </.menubar_item>
            <.menubar_item on_select="choose" value="redo" target={@myself}>
              Redo
              <.menubar_shortcut>{"⇧⌘Z"}</.menubar_shortcut>
            </.menubar_item>
            <.menubar_separator />
            <.menubar_sub>
              <.menubar_sub_trigger>Find</.menubar_sub_trigger>
              <.menubar_sub_content>
                <.menubar_item on_select="choose" value="search_web" target={@myself}>
                  Search the web
                </.menubar_item>
                <.menubar_separator />
                <.menubar_item on_select="choose" value="find" target={@myself}>
                  Find...
                </.menubar_item>
                <.menubar_item on_select="choose" value="find_next" target={@myself}>
                  Find Next
                </.menubar_item>
              </.menubar_sub_content>
            </.menubar_sub>
            <.menubar_separator />
            <.menubar_item on_select="choose" value="cut" target={@myself}>
              Cut
            </.menubar_item>
            <.menubar_item on_select="choose" value="copy" target={@myself}>
              Copy
            </.menubar_item>
            <.menubar_item on_select="choose" value="paste" target={@myself}>
              Paste
            </.menubar_item>
          </.menubar_content>
        </.menubar_menu>
        <.menubar_menu>
          <.menubar_trigger id="app-bar-help" disabled>
            Help
          </.menubar_trigger>
          <.menubar_content>
            <.menubar_item>Documentation</.menubar_item>
          </.menubar_content>
        </.menubar_menu>
      </.menubar>
      <p id="app-bar-chosen" class="text-sm text-muted-foreground" data-count={@count}>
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

func openMenubarBasic() Example { return &menubarBasic{} }

type menubarBasic struct {
	ticks  int
	chosen string
	count  int
}

func (m *menubarBasic) tick(n int) { m.ticks = n }

func (m *menubarBasic) handle(e *Event) {
	if e.Name == "choose" {
		m.chosen = e.get("value")
		m.count++
	}
}

templ (m *menubarBasic) view() {
	<div id="example" class="flex flex-col items-start gap-4" data-tick={ strconv.Itoa(m.ticks) }>
		@ui.Menubar(ui.MenubarProps{ID: "app-bar", Label: "Application", Class: "w-fit"}) {
			@ui.MenubarMenu(ui.PartProps{}) {
				@ui.MenubarTrigger(ui.MenubarTriggerProps{Attrs: templ.Attributes{"id": "app-bar-file"}}) {
					File
				}
				@ui.MenubarContent(ui.MenubarContentProps{}) {
					@ui.MenubarItem(ui.MenubarItemProps{OnSelect: moja.Post("choose"), Value: "new_tab"}) {
						New Tab
						@ui.MenubarShortcut(ui.PartProps{}) {
							⌘T
						}
					}
					@ui.MenubarItem(ui.MenubarItemProps{OnSelect: moja.Post("choose"), Value: "new_window"}) {
						New Window
						@ui.MenubarShortcut(ui.PartProps{}) {
							⌘N
						}
					}
					@ui.MenubarItem(ui.MenubarItemProps{Disabled: true}) {
						New Incognito Window
					}
					@ui.MenubarSeparator(ui.PartProps{})
					@ui.MenubarSub(ui.PartProps{}) {
						@ui.MenubarSubTrigger(ui.MenubarSubTriggerProps{}) {
							Share
						}
						@ui.MenubarSubContent(ui.MenubarSubContentProps{}) {
							@ui.MenubarItem(ui.MenubarItemProps{OnSelect: moja.Post("choose"), Value: "email"}) {
								Email link
							}
							@ui.MenubarItem(ui.MenubarItemProps{OnSelect: moja.Post("choose"), Value: "messages"}) {
								Messages
							}
							@ui.MenubarItem(ui.MenubarItemProps{OnSelect: moja.Post("choose"), Value: "notes"}) {
								Notes
							}
						}
					}
					@ui.MenubarSeparator(ui.PartProps{})
					@ui.MenubarItem(ui.MenubarItemProps{OnSelect: moja.Post("choose"), Value: "print"}) {
						Print...
						@ui.MenubarShortcut(ui.PartProps{}) {
							⌘P
						}
					}
				}
			}
			@ui.MenubarMenu(ui.PartProps{}) {
				@ui.MenubarTrigger(ui.MenubarTriggerProps{Attrs: templ.Attributes{"id": "app-bar-edit"}}) {
					Edit
				}
				@ui.MenubarContent(ui.MenubarContentProps{}) {
					@ui.MenubarItem(ui.MenubarItemProps{OnSelect: moja.Post("choose"), Value: "undo"}) {
						Undo
						@ui.MenubarShortcut(ui.PartProps{}) {
							⌘Z
						}
					}
					@ui.MenubarItem(ui.MenubarItemProps{OnSelect: moja.Post("choose"), Value: "redo"}) {
						Redo
						@ui.MenubarShortcut(ui.PartProps{}) {
							⇧⌘Z
						}
					}
					@ui.MenubarSeparator(ui.PartProps{})
					@ui.MenubarSub(ui.PartProps{}) {
						@ui.MenubarSubTrigger(ui.MenubarSubTriggerProps{}) {
							Find
						}
						@ui.MenubarSubContent(ui.MenubarSubContentProps{}) {
							@ui.MenubarItem(ui.MenubarItemProps{OnSelect: moja.Post("choose"), Value: "search_web"}) {
								Search the web
							}
							@ui.MenubarSeparator(ui.PartProps{})
							@ui.MenubarItem(ui.MenubarItemProps{OnSelect: moja.Post("choose"), Value: "find"}) {
								Find...
							}
							@ui.MenubarItem(ui.MenubarItemProps{OnSelect: moja.Post("choose"), Value: "find_next"}) {
								Find Next
							}
						}
					}
					@ui.MenubarSeparator(ui.PartProps{})
					@ui.MenubarItem(ui.MenubarItemProps{OnSelect: moja.Post("choose"), Value: "cut"}) {
						Cut
					}
					@ui.MenubarItem(ui.MenubarItemProps{OnSelect: moja.Post("choose"), Value: "copy"}) {
						Copy
					}
					@ui.MenubarItem(ui.MenubarItemProps{OnSelect: moja.Post("choose"), Value: "paste"}) {
						Paste
					}
				}
			}
			@ui.MenubarMenu(ui.PartProps{}) {
				@ui.MenubarTrigger(ui.MenubarTriggerProps{Disabled: true, Attrs: templ.Attributes{"id": "app-bar-help"}}) {
					Help
				}
				@ui.MenubarContent(ui.MenubarContentProps{}) {
					@ui.MenubarItem(ui.MenubarItemProps{}) {
						Documentation
					}
				}
			}
		}
		<p id="app-bar-chosen" class="text-sm text-muted-foreground" data-count={ strconv.Itoa(m.count) }>
			if m.chosen != "" {
				{ fmt.Sprintf("Chosen: %v", m.chosen) }
			} else {
				Nothing chosen yet
			}
		</p>
	</div>
}
```

## Installation

```bash
mix moja_ui.add menubar
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.menubar id="app-bar" label="Application">
  <.menubar_menu>
    <.menubar_trigger id="app-bar-file">File</.menubar_trigger>
    <.menubar_content>
      <.menubar_item on_select="save">Save</.menubar_item>
    </.menubar_content>
  </.menubar_menu>
</.menubar>
```

## Composition

```text
menubar
└── menubar_menu
    ├── menubar_trigger
    └── menubar_content
        ├── menubar_label / menubar_separator
        ├── menubar_item (menubar_shortcut)
        ├── menubar_checkbox_item
        ├── menubar_radio_group
        │   └── menubar_radio_item
        └── menubar_sub
            ├── menubar_sub_trigger
            └── menubar_sub_content
```

## Menubar or dropdown menu

A menubar is for an app with several menus always in view. For one button with one menu use `dropdown_menu/1`.

## Examples

### Checkbox items

Items that stay ticked until pressed again.

```elixir
defmodule MyAppWeb.MenubarCheckbox do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Menubar

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:columns, fn -> %{"total" => true, "paid" => false} end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center">
      <.menubar id={"#{@id}-bar"} label="Table options" class="w-fit">
        <.menubar_menu>
          <.menubar_trigger id={"#{@id}-view"}>View</.menubar_trigger>
          <.menubar_content>
            <.menubar_checkbox_item
              :for={
                {key, label} <- [
                  {"total", "Show total"},
                  {"paid", "Show paid"}
                ]
              }
              value={key}
              checked={@columns[key]}
              on_change="column"
              target={@myself}
            >
              {label}
            </.menubar_checkbox_item>
          </.menubar_content>
        </.menubar_menu>
      </.menubar>
    </div>
    """
  end

  @impl true
  def handle_event("column", %{"value" => key}, socket),
    do: {:noreply, update(socket, :columns, fn c -> Map.update(c, key, true, &(!&1)) end)}
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openMenubarCheckbox() Example {
	return &menubarCheckbox{columns: map[string]bool{"total": true, "paid": false}}
}

type menubarCheckbox struct {
	columns map[string]bool
}

func (m *menubarCheckbox) handle(e *Event) {
	if e.Name == "column" {
		key := e.get("value")
		if checked := e.get("checked"); checked != "" {
			m.columns[key] = checked == "true"
		} else {
			m.columns[key] = !m.columns[key]
		}
	}
}

templ (m *menubarCheckbox) view() {
	{{
		items := []struct{ key, label string }{
			{"total", "Show total"},
			{"paid", "Show paid"},
		}
	}}
	<div id="example" class="flex justify-center">
		@ui.Menubar(ui.MenubarProps{ID: "example-bar", Label: "Table options", Class: "w-fit"}) {
			@ui.MenubarMenu(ui.PartProps{}) {
				@ui.MenubarTrigger(ui.MenubarTriggerProps{Attrs: templ.Attributes{"id": "example-view"}}) {
					View
				}
				@ui.MenubarContent(ui.MenubarContentProps{}) {
					for _, item := range items {
						@ui.MenubarCheckboxItem(ui.MenubarCheckboxItemProps{
							Value:    item.key,
							Checked:  m.columns[item.key],
							OnChange: moja.Post("column"),
						}) {
							{ item.label }
						}
					}
				}
			}
		}
	</div>
}
```

### Radio items

One choice out of several.

```elixir
defmodule MyAppWeb.MenubarRadio do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Menubar

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:sort, fn -> "new" end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center">
      <.menubar id={"#{@id}-bar"} label="List options" class="w-fit">
        <.menubar_menu>
          <.menubar_trigger id={"#{@id}-sort"}>Sort</.menubar_trigger>
          <.menubar_content>
            <.menubar_radio_group name="sort" value={@sort} on_change="sort" target={@myself}>
              <.menubar_radio_item value="new">
                Newest first
              </.menubar_radio_item>
              <.menubar_radio_item value="old">
                Oldest first
              </.menubar_radio_item>
              <.menubar_radio_item value="amount">
                Largest amount
              </.menubar_radio_item>
            </.menubar_radio_group>
          </.menubar_content>
        </.menubar_menu>
      </.menubar>
    </div>
    """
  end

  @impl true
  def handle_event("sort", %{"value" => value}, socket),
    do: {:noreply, assign(socket, :sort, value)}
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openMenubarRadio() Example { return &menubarRadio{sort: "new"} }

type menubarRadio struct {
	sort string
}

func (m *menubarRadio) handle(e *Event) {
	if e.Name == "sort" {
		m.sort = e.get("value")
	}
}

templ (m *menubarRadio) view() {
	<div id="example" class="flex justify-center">
		@ui.Menubar(ui.MenubarProps{ID: "example-bar", Label: "List options", Class: "w-fit"}) {
			@ui.MenubarMenu(ui.PartProps{}) {
				@ui.MenubarTrigger(ui.MenubarTriggerProps{Attrs: templ.Attributes{"id": "example-sort"}}) {
					Sort
				}
				@ui.MenubarContent(ui.MenubarContentProps{}) {
					@ui.MenubarRadioGroup(ui.MenubarRadioGroupProps{Name: "sort", Value: m.sort, OnChange: moja.Post("sort")}) {
						@ui.MenubarRadioItem(ui.MenubarRadioItemProps{Value: "new"}) {
							Newest first
						}
						@ui.MenubarRadioItem(ui.MenubarRadioItemProps{Value: "old"}) {
							Oldest first
						}
						@ui.MenubarRadioItem(ui.MenubarRadioItemProps{Value: "amount"}) {
							Largest amount
						}
					}
				}
			}
		}
	</div>
}
```

### Submenu

Related actions fold into a second level.

```elixir
defmodule MyAppWeb.MenubarSubmenu do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Menubar

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center">
      <.menubar id={"#{@id}-bar"} label="Document" class="w-fit">
        <.menubar_menu>
          <.menubar_trigger id={"#{@id}-file"}>File</.menubar_trigger>
          <.menubar_content>
            <.menubar_item>Save</.menubar_item>
            <.menubar_sub>
              <.menubar_sub_trigger>Export as</.menubar_sub_trigger>
              <.menubar_sub_content>
                <.menubar_item>{"PDF"}</.menubar_item>
                <.menubar_item>{"CSV"}</.menubar_item>
              </.menubar_sub_content>
            </.menubar_sub>
          </.menubar_content>
        </.menubar_menu>
      </.menubar>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ menubarSubmenu() {
	<div id="example" class="flex justify-center">
		@ui.Menubar(ui.MenubarProps{ID: "example-bar", Label: "Document", Class: "w-fit"}) {
			@ui.MenubarMenu(ui.PartProps{}) {
				@ui.MenubarTrigger(ui.MenubarTriggerProps{Attrs: templ.Attributes{"id": "example-file"}}) {
					File
				}
				@ui.MenubarContent(ui.MenubarContentProps{}) {
					@ui.MenubarItem(ui.MenubarItemProps{}) {
						Save
					}
					@ui.MenubarSub(ui.PartProps{}) {
						@ui.MenubarSubTrigger(ui.MenubarSubTriggerProps{}) {
							Export as
						}
						@ui.MenubarSubContent(ui.MenubarSubContentProps{}) {
							@ui.MenubarItem(ui.MenubarItemProps{}) {
								PDF
							}
							@ui.MenubarItem(ui.MenubarItemProps{}) {
								CSV
							}
						}
					}
				}
			}
		}
	</div>
}
```

### With icons

An icon before each item, and a destructive one last.

```elixir
defmodule MyAppWeb.MenubarIcons do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Menubar

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center">
      <.menubar id={"#{@id}-bar"} label="Order actions" class="w-fit">
        <.menubar_menu>
          <.menubar_trigger id={"#{@id}-order"}>Order</.menubar_trigger>
          <.menubar_content>
            <.menubar_item><.icon name="copy" />Duplicate</.menubar_item>
            <.menubar_item><.icon name="download" />Download</.menubar_item>
            <.menubar_separator />
            <.menubar_item variant="destructive">
              <.icon name="circle-x" />Cancel order
            </.menubar_item>
          </.menubar_content>
        </.menubar_menu>
      </.menubar>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ menubarIcons() {
	<div id="example" class="flex justify-center">
		@ui.Menubar(ui.MenubarProps{ID: "example-bar", Label: "Order actions", Class: "w-fit"}) {
			@ui.MenubarMenu(ui.PartProps{}) {
				@ui.MenubarTrigger(ui.MenubarTriggerProps{Attrs: templ.Attributes{"id": "example-order"}}) {
					Order
				}
				@ui.MenubarContent(ui.MenubarContentProps{}) {
					@ui.MenubarItem(ui.MenubarItemProps{}) {
						@ui.Icon(ui.IconProps{Name: "copy"})
						Duplicate
					}
					@ui.MenubarItem(ui.MenubarItemProps{}) {
						@ui.Icon(ui.IconProps{Name: "download"})
						Download
					}
					@ui.MenubarSeparator(ui.PartProps{})
					@ui.MenubarItem(ui.MenubarItemProps{Variant: "destructive"}) {
						@ui.Icon(ui.IconProps{Name: "circle-x"})
						Cancel order
					}
				}
			}
		}
	</div>
}
```

### Checkbox items and radio items

Checkbox and radio items that the server keeps.

```elixir
defmodule MyAppWeb.MenubarWithOptions do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Menubar
  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket),
    do:
      {:ok, assign(socket, tick: 0, bookmarks: false, urls: true, profile: "benoit", changes: 0)}

  @impl true
  def handle_event("toggle", %{"item" => "bookmarks", "checked" => checked}, socket),
    do: {:noreply, assign(socket, bookmarks: checked, changes: socket.assigns.changes + 1)}

  def handle_event("toggle", %{"item" => "urls", "checked" => checked}, socket),
    do: {:noreply, assign(socket, urls: checked, changes: socket.assigns.changes + 1)}

  def handle_event("profile", %{"value" => value}, socket),
    do: {:noreply, assign(socket, profile: value, changes: socket.assigns.changes + 1)}

  # The server changes the state itself: no change event comes back.
  def handle_event("set", %{"bookmarks" => bookmarks, "profile" => profile}, socket),
    do: {:noreply, assign(socket, bookmarks: bookmarks == "true", profile: profile)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4" data-tick={@tick}>
      <.menubar
        id="options-bar"
        label="Browser"
        class="w-fit"
        {menubar_state(checked: %{"bookmarks" => @bookmarks, "urls" => @urls}, values: %{"profile" => @profile})}
      >
        <.menubar_menu>
          <.menubar_trigger id="options-bar-view">View</.menubar_trigger>
          <.menubar_content>
            <.menubar_checkbox_item
              value="bookmarks"
              checked={@bookmarks}
              on_change="toggle"
              target={@myself}
            >
              Always Show Bookmarks Bar
            </.menubar_checkbox_item>
            <.menubar_checkbox_item
              value="urls"
              checked={@urls}
              on_change="toggle"
              target={@myself}
            >
              Always Show Full URLs
            </.menubar_checkbox_item>
            <.menubar_separator />
            <.menubar_item inset>
              Reload
              <.menubar_shortcut>{"⌘R"}</.menubar_shortcut>
            </.menubar_item>
            <.menubar_item inset disabled>
              Force Reload
              <.menubar_shortcut>{"⇧⌘R"}</.menubar_shortcut>
            </.menubar_item>
          </.menubar_content>
        </.menubar_menu>
        <.menubar_menu>
          <.menubar_trigger id="options-bar-profiles">
            Profiles
          </.menubar_trigger>
          <.menubar_content>
            <.menubar_radio_group
              name="profile"
              value={@profile}
              on_change="profile"
              target={@myself}
            >
              <.menubar_radio_item value="andy">{"Andy"}</.menubar_radio_item>
              <.menubar_radio_item value="benoit">{"Benoit"}</.menubar_radio_item>
              <.menubar_radio_item value="luis">{"Luis"}</.menubar_radio_item>
            </.menubar_radio_group>
            <.menubar_separator />
            <.menubar_item inset>Edit...</.menubar_item>
            <.menubar_separator />
            <.menubar_item inset>Add Profile...</.menubar_item>
          </.menubar_content>
        </.menubar_menu>
      </.menubar>
      <div class="flex flex-wrap gap-2">
        <.button
          id="options-set-on"
          variant="outline"
          size="sm"
          phx-click="set"
          phx-value-bookmarks="true"
          phx-value-profile="luis"
          phx-target={@myself}
        >
          Bookmarks on, profile Luis
        </.button>
      </div>
      <p id="options-bar-state" class="text-sm text-muted-foreground">
        {gettext("Bookmarks: %{bookmarks}, full URLs: %{urls}, profile: %{profile}",
          bookmarks: to_string(@bookmarks),
          urls: to_string(@urls),
          profile: @profile
        )}
      </p>
      <p id="options-bar-changes" class="text-sm text-muted-foreground" data-count={@changes}>
        {gettext("Changes made in the menus: %{count}", count: @changes)}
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

func openMenubarWithOptions() Example { return &menubarWithOptions{urls: true, profile: "benoit"} }

type menubarWithOptions struct {
	ticks     int
	bookmarks bool
	urls      bool
	profile   string
	changes   int
}

func (m *menubarWithOptions) tick(n int) { m.ticks = n }

func (m *menubarWithOptions) handle(e *Event) {
	switch e.Name {
	case "toggle":
		checked := e.get("checked") == "true"
		switch e.get("item") {
		case "bookmarks":
			m.bookmarks = checked
			m.changes++
		case "urls":
			m.urls = checked
			m.changes++
		}
	case "profile":
		m.profile = e.get("value")
		m.changes++
	case "set":
		m.bookmarks = e.get("bookmarks") == "true"
		m.profile = e.get("profile")
	}
}

templ (m *menubarWithOptions) view() {
	<div id="example" class="flex flex-col items-start gap-4" data-tick={ strconv.Itoa(m.ticks) }>
		@ui.Menubar(ui.MenubarProps{
			ID:    "options-bar",
			Label: "Browser",
			Class: "w-fit",
			Attrs: ui.MenubarState(
				map[string]bool{"bookmarks": m.bookmarks, "urls": m.urls},
				map[string]string{"profile": m.profile},
			),
		}) {
			@ui.MenubarMenu(ui.PartProps{}) {
				@ui.MenubarTrigger(ui.MenubarTriggerProps{Attrs: templ.Attributes{"id": "options-bar-view"}}) {
					View
				}
				@ui.MenubarContent(ui.MenubarContentProps{}) {
					@ui.MenubarCheckboxItem(ui.MenubarCheckboxItemProps{Value: "bookmarks", Checked: m.bookmarks, OnChange: moja.Post("toggle")}) {
						Always Show Bookmarks Bar
					}
					@ui.MenubarCheckboxItem(ui.MenubarCheckboxItemProps{Value: "urls", Checked: m.urls, OnChange: moja.Post("toggle")}) {
						Always Show Full URLs
					}
					@ui.MenubarSeparator(ui.PartProps{})
					@ui.MenubarItem(ui.MenubarItemProps{Inset: true}) {
						Reload
						@ui.MenubarShortcut(ui.PartProps{}) {
							⌘R
						}
					}
					@ui.MenubarItem(ui.MenubarItemProps{Inset: true, Disabled: true}) {
						Force Reload
						@ui.MenubarShortcut(ui.PartProps{}) {
							⇧⌘R
						}
					}
				}
			}
			@ui.MenubarMenu(ui.PartProps{}) {
				@ui.MenubarTrigger(ui.MenubarTriggerProps{Attrs: templ.Attributes{"id": "options-bar-profiles"}}) {
					Profiles
				}
				@ui.MenubarContent(ui.MenubarContentProps{}) {
					@ui.MenubarRadioGroup(ui.MenubarRadioGroupProps{Name: "profile", Value: m.profile, OnChange: moja.Post("profile")}) {
						@ui.MenubarRadioItem(ui.MenubarRadioItemProps{Value: "andy"}) {
							Andy
						}
						@ui.MenubarRadioItem(ui.MenubarRadioItemProps{Value: "benoit"}) {
							Benoit
						}
						@ui.MenubarRadioItem(ui.MenubarRadioItemProps{Value: "luis"}) {
							Luis
						}
					}
					@ui.MenubarSeparator(ui.PartProps{})
					@ui.MenubarItem(ui.MenubarItemProps{Inset: true}) {
						Edit...
					}
					@ui.MenubarSeparator(ui.PartProps{})
					@ui.MenubarItem(ui.MenubarItemProps{Inset: true}) {
						Add Profile...
					}
				}
			}
		}
		<div class="flex flex-wrap gap-2">
			@ui.Button(ui.ButtonProps{
				ID:      "options-set-on",
				Variant: "outline",
				Size:    "sm",
				Attrs: moja.Attrs(
					moja.OnClick(moja.Post("set")),
					templ.Attributes{"phx-value-bookmarks": "true", "phx-value-profile": "luis"},
				),
			}) {
				Bookmarks on, profile Luis
			}
		</div>
		<p id="options-bar-state" class="text-sm text-muted-foreground">
			{ fmt.Sprintf("Bookmarks: %v, full URLs: %v, profile: %v", strconv.FormatBool(m.bookmarks), strconv.FormatBool(m.urls), m.profile) }
		</p>
		<p id="options-bar-changes" class="text-sm text-muted-foreground" data-count={ strconv.Itoa(m.changes) }>
			{ fmt.Sprintf("Changes made in the menus: %v", m.changes) }
		</p>
	</div>
}
```

### Right to left

Menus open from the right and arrow keys follow the direction.

```elixir
defmodule MyAppWeb.MenubarRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Menubar

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="flex justify-center">
      <.menubar id={"#{@id}-bar"} label="المستند" class="w-fit">
        <.menubar_menu>
          <.menubar_trigger id={"#{@id}-file"}>{"ملف"}</.menubar_trigger>
          <.menubar_content>
            <.menubar_item>{"حفظ"}</.menubar_item>
            <.menubar_item>{"طباعة"}</.menubar_item>
          </.menubar_content>
        </.menubar_menu>
        <.menubar_menu>
          <.menubar_trigger id={"#{@id}-edit"}>{"تحرير"}</.menubar_trigger>
          <.menubar_content>
            <.menubar_item>{"نسخ"}</.menubar_item>
          </.menubar_content>
        </.menubar_menu>
      </.menubar>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ menubarRTL() {
	<div id="example" dir="rtl" lang="ar" class="flex justify-center">
		@ui.Menubar(ui.MenubarProps{ID: "example-bar", Label: "المستند", Class: "w-fit"}) {
			@ui.MenubarMenu(ui.PartProps{}) {
				@ui.MenubarTrigger(ui.MenubarTriggerProps{Attrs: templ.Attributes{"id": "example-file"}}) {
					ملف
				}
				@ui.MenubarContent(ui.MenubarContentProps{}) {
					@ui.MenubarItem(ui.MenubarItemProps{}) {
						حفظ
					}
					@ui.MenubarItem(ui.MenubarItemProps{}) {
						طباعة
					}
				}
			}
			@ui.MenubarMenu(ui.PartProps{}) {
				@ui.MenubarTrigger(ui.MenubarTriggerProps{Attrs: templ.Attributes{"id": "example-edit"}}) {
					تحرير
				}
				@ui.MenubarContent(ui.MenubarContentProps{}) {
					@ui.MenubarItem(ui.MenubarItemProps{}) {
						نسخ
					}
				}
			}
		}
	</div>
}
```

## About

Built on UI SDK's menubar and menu (`import "moja_ui/menubar"`, which also
loads the `menu` module). The bar's inside is fixed once it has mounted: to
change its menus from the server, pass `remount_on` (see `menubar/1`).

    <.menubar id="app" label="Application">
      <.menubar_menu>
        <.menubar_trigger>File</.menubar_trigger>
        <.menubar_content>
          <.menubar_item on_select="new">New <.menubar_shortcut>⌘N</.menubar_shortcut></.menubar_item>
          <.menubar_separator />
          <.menubar_sub>
            <.menubar_sub_trigger>Share</.menubar_sub_trigger>
            <.menubar_sub_content>
              <.menubar_item>Email link</.menubar_item>
            </.menubar_sub_content>
          </.menubar_sub>
        </.menubar_content>
      </.menubar_menu>
      <.menubar_menu>
        <.menubar_trigger>Edit</.menubar_trigger>
        <.menubar_content>…</.menubar_content>
      </.menubar_menu>
    </.menubar>

The bar is one tab stop. `menubar_menu/1` is a `<ui-menu>` inside the bar's
`<ui-menubar>`, so UI SDK joins them: the arrow keys move between the
triggers and, with a menu open, between the menus. Pointing at another
trigger while a menu is open opens that one instead.

An item runs `on_select` (an event name or a `%JS{}`) through `phx-click`,
with `value` sent as `phx-value-value`. Checkbox items, radio groups and
sub-menus send what `MojaUI.Components.DropdownMenuExtras` describes, with
the menubar's `id`. A checked state the server changes later travels on the
wrapper: spread `menubar_state/1` on `menubar/1`.

The triggers keep the focus outline of every mojaui control; an open
menu's trigger shows shadcn's accent background.

## API Reference

### `<.menubar>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` |  |
| `label` | `string` | `nil` | The bar's accessible name (`aria-label`), from `dgettext`. Name it when a page has more than one. |
| `on_open_change` | `any` | `nil` | Event name or `%JS{}`; receives `%{"id" => id, "open" => boolean}` each time a menu of the bar opens or closes. |
| `target` | `any` | `nil` | `phx-target` for `on_open_change`. |
| `remount_on` | `any` | `nil` | Any term that changes when the menus change on the server. A new value gives the wrapper a new id (`"#{id}-" <> hash`), so LiveView mounts the bar again with the new menus. Leave it `nil` for a bar whose menus never change. |
| `class` | `any` | `nil` | Classes of the bar itself, merged last. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.menubar_menu>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.menubar_trigger>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `disabled` | `boolean` | `false` | Stops the menu from opening. The button stays focusable, with `aria-disabled`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.menubar_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `align` | `"start" \| "center" \| "end"` | `"start"` |  |
| `side` | `"top" \| "right" \| "bottom" \| "left"` | `"bottom"` |  |
| `side_offset` | `integer` | `8` | The gap between the trigger and the menu, in px. |
| `align_offset` | `integer` | `-4` | The shift along the trigger, in px. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.menubar_item>`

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

### `<.menubar_checkbox_item>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `value` (Required) | `string` | `—` | Names the item: the `"item"` of `on_change` and the key in `menubar_state/1`. |
| `checked` | `boolean` | `false` | Whether the item starts checked. Later changes from the server: `menubar_state/1`. |
| `on_change` | `any` | `nil` | Event name or `%JS{}`. |
| `target` | `any` | `nil` | `phx-target` for `on_change`. |
| `disabled` | `boolean` | `false` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.menubar_radio_group>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `name` (Required) | `string` | `—` | Names the group: the `"group"` of `on_change` and the key in `menubar_state/1`. |
| `value` | `string` | `nil` | The value chosen at first. Later changes from the server: `menubar_state/1`. |
| `on_change` | `any` | `nil` | Event name or `%JS{}`. |
| `target` | `any` | `nil` | `phx-target` for `on_change`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.menubar_radio_item>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `value` (Required) | `string` | `—` |  |
| `disabled` | `boolean` | `false` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.menubar_label>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `inset` | `boolean` | `false` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.menubar_separator>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.menubar_shortcut>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.menubar_group>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.menubar_sub>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.menubar_sub_trigger>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `inset` | `boolean` | `false` |  |
| `disabled` | `boolean` | `false` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.menubar_sub_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `side_offset` | `integer` | `0` | The gap between the trigger and the sub-menu, in px. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## API Reference (Go)

### `ui.Menubar`

`Menubar(p MenubarProps)`

Menubar is a horizontal bar of menus with one tab stop and arrow navigation.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Label` | `string` | Label is the accessible name of the bar. |
| `OnOpenChange` | `moja.JS` | OnOpenChange runs when a menu of the bar opens or closes. |
| `RemountOn` | `[]any` | RemountOn remounts the bar when any value in the slice changes. |
| `Class` | `string` | Class is applied to the bar itself, Attrs to the wrapper. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.MenubarMenu`

`MenubarMenu(p PartProps)`

MenubarMenu is one menu inside a Menubar, holding a trigger and content.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.MenubarTrigger`

`MenubarTrigger(p MenubarTriggerProps)`

MenubarTrigger is the button in the bar that opens its menu.

| Field | Type | Description |
| --- | --- | --- |
| `Disabled` | `bool` | Stops the menu from opening. The button stays focusable, with `aria-disabled`. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.MenubarContent`

`MenubarContent(p MenubarContentProps)`

MenubarContent is the floating panel of a MenubarMenu.

| Field | Type | Description |
| --- | --- | --- |
| `Align` | `string` | start (the default), center or end. |
| `Side` | `string` | bottom (the default), top, right or left. |
| `SideOffset` | `*int` | SideOffset defaults to 8 px when nil. |
| `AlignOffset` | `*int` | AlignOffset defaults to -4 px when nil. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.MenubarItem`

`MenubarItem(p MenubarItemProps)`

MenubarItem is one action or link inside MenubarContent.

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

### `ui.MenubarCheckboxItem`

`MenubarCheckboxItem(p MenubarCheckboxItemProps)`

MenubarCheckboxItem toggles on click or Enter/Space and keeps the menu open.

| Field | Type | Description |
| --- | --- | --- |
| `Value` | `string` |  |
| `Checked` | `bool` |  |
| `OnChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Disabled` | `bool` | Whether it is switched off. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.MenubarRadioGroup`

`MenubarRadioGroup(p MenubarRadioGroupProps)`

MenubarRadioGroup holds radio items where one is chosen at a time.

| Field | Type | Description |
| --- | --- | --- |
| `Name` | `string` |  |
| `Value` | `string` |  |
| `OnChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.MenubarRadioItem`

`MenubarRadioItem(p MenubarRadioItemProps)`

MenubarRadioItem is one choice in a MenubarRadioGroup.

| Field | Type | Description |
| --- | --- | --- |
| `Value` | `string` |  |
| `Disabled` | `bool` | Whether it is switched off. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.MenubarLabel`

`MenubarLabel(p MenubarLabelProps)`

MenubarLabel is a heading inside a menu of the Menubar.

| Field | Type | Description |
| --- | --- | --- |
| `Inset` | `bool` |  |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.MenubarSeparator`

`MenubarSeparator(p PartProps)`

MenubarSeparator is a line between groups of items.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.MenubarShortcut`

`MenubarShortcut(p PartProps)`

MenubarShortcut is a keyboard hint at the end of an item.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.MenubarGroup`

`MenubarGroup(p PartProps)`

MenubarGroup groups related items under a MenubarLabel.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.MenubarSub`

`MenubarSub(p PartProps)`

MenubarSub wraps a MenubarSubTrigger and MenubarSubContent.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.MenubarSubTrigger`

`MenubarSubTrigger(p MenubarSubTriggerProps)`

MenubarSubTrigger is the item that opens a MenubarSubContent.

| Field | Type | Description |
| --- | --- | --- |
| `Inset` | `bool` |  |
| `Disabled` | `bool` | Whether it is switched off. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.MenubarSubContent`

`MenubarSubContent(p MenubarSubContentProps)`

MenubarSubContent is the floating panel of a sub-menu.

| Field | Type | Description |
| --- | --- | --- |
| `SideOffset` | `int` | The gap between the trigger and the sub-menu, in px. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.MenubarState`

`MenubarState(checked map[string]bool, values map[string]string) templ.Attributes`

MenubarState returns wrapper attributes that push server-owned checkbox and radio states into the bar's menus without echoing change events back.

## Keyboard

Pattern: Menubar

| Key | Action |
| --- | --- |
| `Tab` | Moves focus into the bar (one tab stop, on the trigger used last) and out of it |
| `ArrowRight`, `ArrowLeft` | On a trigger: moves to the next or previous trigger (reversed in right-to-left text) |
| `ArrowRight`, `ArrowLeft` | In an open menu: moves to the next or previous menu, or enters or leaves a sub-menu |
| `Home`, `End` | On a trigger: the first or the last trigger. In a menu: the first or the last item |
| `Enter`, `Space`, `ArrowDown` | On a trigger: opens its menu and focuses the first item |
| `ArrowUp` | On a trigger: opens its menu and focuses the last item |
| `ArrowDown`, `ArrowUp` | In a menu: moves between items, wrapping at the ends |
| `A`–`Z`, `a`–`z` | Typeahead: finds a trigger, or an item in an open menu, by its name |
| `Enter`, `Space` | In a menu: runs the focused item (a checkbox or radio item keeps the menu open) |
| `Escape` | Closes the sub-menu, or the menu, and returns focus to its trigger |
