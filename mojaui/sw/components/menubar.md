# Menubar

Upau wa menyu, kama kwenye programu ya kompyuta: kituo kimoja cha Tab, vitufe vya mishale kati ya menyu, mikato ya kibodi, vipengee vya tiki na vya chaguo moja, na menyu ndogo.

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

## Usakinishaji

```bash
mix moja_ui.add menubar
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.menubar id="app-bar" label="Programu">
  <.menubar_menu>
    <.menubar_trigger id="app-bar-file">Faili</.menubar_trigger>
    <.menubar_content>
      <.menubar_item on_select="save">Hifadhi</.menubar_item>
    </.menubar_content>
  </.menubar_menu>
</.menubar>
```

## Muundo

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

## Menubar au dropdown menu

Menubar ni kwa programu yenye menyu kadhaa zinazoonekana kila wakati. Kwa kitufe kimoja chenye menyu moja tumia `dropdown_menu/1`.

## Mifano

### Vipengee vya kisanduku cha kuteua

Vipengee vinavyobaki vimeteuliwa hadi vibonyezwe tena.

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

### Vipengee vya redio

Chaguo moja kati ya kadhaa.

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

### Menyu ndogo

Vitendo vinavyohusiana vinakunjwa katika ngazi ya pili.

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

### Pamoja na aikoni

Aikoni kabla ya kila kipengee, na cha hatari mwisho.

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

### Vipengee vya kisanduku cha kuteua na vya redio

Vipengee vya kuchagua ambavyo seva inavihifadhi.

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

### Kulia kwenda kushoto

Menyu zinafunguka kutoka kulia na vitufe vya mishale vinafuata mwelekeo.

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

## Kuhusu

Kimejengwa juu ya upau wa menyu na menyu za UI SDK (`import "moja_ui/menubar"`, unaopakia pia moduli ya `menu`). Ndani ya upau hakubadiliki baada ya kupachikwa: ili kubadilisha menyu zake kutoka kwa seva, tumia `remount_on` (tazama `menubar/1`).

```heex
<.menubar id="app" label="Programu">
  <.menubar_menu>
    <.menubar_trigger>Faili</.menubar_trigger>
    <.menubar_content>
      <.menubar_item on_select="new">Mpya <.menubar_shortcut>⌘N</.menubar_shortcut></.menubar_item>
      <.menubar_separator />
      <.menubar_sub>
        <.menubar_sub_trigger>Shiriki</.menubar_sub_trigger>
        <.menubar_sub_content>
          <.menubar_item>Tuma kiungo kwa barua pepe</.menubar_item>
        </.menubar_sub_content>
      </.menubar_sub>
    </.menubar_content>
  </.menubar_menu>
  <.menubar_menu>
    <.menubar_trigger>Hariri</.menubar_trigger>
    <.menubar_content>…</.menubar_content>
  </.menubar_menu>
</.menubar>
```

Upau ni kituo kimoja cha Tab. `menubar_menu/1` ni `<ui-menu>` ndani ya `<ui-menubar>` ya upau, kwa hiyo UI SDK huziunganisha: vitufe vya mshale huhama kati ya vifyatuo na, menyu ikiwa wazi, kati ya menyu. Kuelekeza kwenye kifyatuo kingine wakati menyu iko wazi hufungua hicho badala yake.

Kipengee huendesha `on_select` (jina la tukio au `%JS{}`) kupitia `phx-click`, na `value` hutumwa kama `phx-value-value`. Vipengee vya kisanduku cha kuteua, vikundi vya redio na menyu ndogo hutuma kile `MojaUI.Components.DropdownMenuExtras` inachoeleza, pamoja na `id` ya upau. Hali ya kuteuliwa ambayo seva inabadilisha baadaye husafiri kwenye kifuniko: weka `menubar_state/1` kwenye `menubar/1`.

Vifyatuo vina mstari wa kitovu wa kila kidhibiti cha mojaui; kifyatuo cha menyu iliyo wazi huonyesha rangi ya usuli ya accent ya shadcn.

## Marejeo ya API

### `<.menubar>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | Kitambulisho cha kifuniko. Kipengele cha UI SDK ni `"#{id}-bar"`. |
| `label` | `string` | `nil` | Jina la upau linalosomwa na visoma skrini (`aria-label`). |
| `on_open_change` | `any` | `nil` | Jina la tukio au `%JS{}`; hupokea `%{"id" => id, "open" => boolean}`. |
| `target` | `any` | `nil` | `phx-target` kwa `on_open_change`. |
| `remount_on` | `any` | `nil` | Thamani yoyote inayobadilika menyu zinapobadilika kwenye seva. Thamani mpya hupa kifuniko kitambulisho kipya (`"#{id}-" <> hash`), kwa hiyo LiveView huipachika upau upya ukiwa na menyu mpya. Iache `nil` kwa upau ambao menyu zake hazibadiliki. |
| `class` | `any` | `nil` | Madarasa ya upau wenyewe, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye kifuniko. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.menubar_menu>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.menubar_trigger>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `disabled` | `boolean` | `false` | Menyu haifunguki, lakini kitufe bado kinapatikana kwa kibodi. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye kitufe. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.menubar_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `align` | `"start" \| "center" \| "end"` | `"start"` | Jinsi menyu inavyojipanga na kifyatuo: `start` (ukingo wa mwanzo, chaguo-msingi), `center` au `end`. |
| `side` | `"top" \| "right" \| "bottom" \| "left"` | `"bottom"` | Upande wa kifyatuo ambapo menyu hufunguka: `bottom` (chaguo-msingi), `top`, `right` au `left`. |
| `side_offset` | `integer` | `8` | Nafasi kati ya kifyatuo na menyu, kwa px. Chaguo-msingi ni 8. |
| `align_offset` | `integer` | `-4` | Mhamo kando ya kifyatuo, kwa px. Chaguo-msingi ni -4. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye `ui-menu-content`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.menubar_item>`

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

### `<.menubar_checkbox_item>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `value` (Inahitajika) | `string` | `—` | Jina la kipengee; hutumwa kama `"item"` na ndilo ufunguo katika `menubar_state/1`. |
| `checked` | `boolean` | `false` | Hali ya kuanzia: kama kipengee kimeteuliwa. |
| `on_change` | `any` | `nil` | Jina la tukio au `%JS{}`; hupokea `%{"id" => id, "item" => value, "checked" => boolean}`. |
| `target` | `any` | `nil` | `phx-target` kwa `on_change`. |
| `disabled` | `boolean` | `false` | Kipengee hakiwezi kuchaguliwa, lakini bado kinapatikana kwa kibodi. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye kipengee. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.menubar_radio_group>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `name` (Inahitajika) | `string` | `—` | Jina la kikundi; hutumwa kama `"group"` na ndilo ufunguo katika `menubar_state/1`. |
| `value` | `string` | `nil` | Hali ya kuanzia: thamani ya kipengee kilichochaguliwa. |
| `on_change` | `any` | `nil` | Jina la tukio au `%JS{}`; hupokea `%{"id" => id, "group" => name, "value" => value}`. |
| `target` | `any` | `nil` | `phx-target` kwa `on_change`. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye kikundi. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.menubar_radio_item>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `value` (Inahitajika) | `string` | `—` | Thamani ya kipengee; huhitajika. |
| `disabled` | `boolean` | `false` | Kipengee hakiwezi kuchaguliwa, lakini bado kinapatikana kwa kibodi. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye kipengee. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.menubar_label>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `inset` | `boolean` | `false` | Husogeza maandishi ndani, ili yajipange na vipengee vyenye aikoni. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.menubar_separator>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

### `<.menubar_shortcut>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.menubar_group>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.menubar_sub>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.menubar_sub_trigger>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `inset` | `boolean` | `false` | Husogeza maandishi ndani, ili yajipange na vipengee vyenye aikoni. |
| `disabled` | `boolean` | `false` | Menyu ndogo haifunguki, lakini kipengee bado kinapatikana kwa kibodi. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.menubar_sub_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `side_offset` | `integer` | `0` | Nafasi kati ya kipengee na menyu ndogo, kwa px. Chaguo-msingi ni 0. |
| `class` | `any` | `nil` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | Sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

## Marejeo ya API (Go)

### `ui.Menubar`

`Menubar(p MenubarProps)`

Menubar is a horizontal bar of menus with one tab stop and arrow navigation.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Label` | `string` | Jina la upau linalosomwa na visoma skrini (`aria-label`). |
| `OnOpenChange` | `moja.JS` | OnOpenChange runs when a menu of the bar opens or closes. |
| `RemountOn` | `[]any` | RemountOn remounts the bar when any value in the slice changes. |
| `Class` | `string` | Madarasa ya upau wenyewe, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.MenubarMenu`

`MenubarMenu(p PartProps)`

MenubarMenu is one menu inside a Menubar, holding a trigger and content.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.MenubarTrigger`

`MenubarTrigger(p MenubarTriggerProps)`

MenubarTrigger is the button in the bar that opens its menu.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Disabled` | `bool` | Menyu haifunguki, lakini kitufe bado kinapatikana kwa kibodi. |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.MenubarContent`

`MenubarContent(p MenubarContentProps)`

MenubarContent is the floating panel of a MenubarMenu.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Align` | `string` | Jinsi menyu inavyojipanga na kifyatuo: `start` (ukingo wa mwanzo, chaguo-msingi), `center` au `end`. |
| `Side` | `string` | Upande wa kifyatuo ambapo menyu hufunguka: `bottom` (chaguo-msingi), `top`, `right` au `left`. |
| `SideOffset` | `*int` | Nafasi kati ya kifyatuo na menyu, kwa px. Chaguo-msingi ni 8. |
| `AlignOffset` | `*int` | Mhamo kando ya kifyatuo, kwa px. Chaguo-msingi ni -4. |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.MenubarItem`

`MenubarItem(p MenubarItemProps)`

MenubarItem is one action or link inside MenubarContent.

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

### `ui.MenubarCheckboxItem`

`MenubarCheckboxItem(p MenubarCheckboxItemProps)`

MenubarCheckboxItem toggles on click or Enter/Space and keeps the menu open.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Value` | `string` |  |
| `Checked` | `bool` | Hali ya kuanzia: kama kipengee kimeteuliwa. |
| `OnChange` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
| `Disabled` | `bool` | Kipengee hakiwezi kuchaguliwa, lakini bado kinapatikana kwa kibodi. |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.MenubarRadioGroup`

`MenubarRadioGroup(p MenubarRadioGroupProps)`

MenubarRadioGroup holds radio items where one is chosen at a time.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Name` | `string` |  |
| `Value` | `string` | Hali ya kuanzia: thamani ya kipengee kilichochaguliwa. |
| `OnChange` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.MenubarRadioItem`

`MenubarRadioItem(p MenubarRadioItemProps)`

MenubarRadioItem is one choice in a MenubarRadioGroup.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Value` | `string` | Thamani ya kipengee; huhitajika. |
| `Disabled` | `bool` | Kipengee hakiwezi kuchaguliwa, lakini bado kinapatikana kwa kibodi. |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.MenubarLabel`

`MenubarLabel(p MenubarLabelProps)`

MenubarLabel is a heading inside a menu of the Menubar.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Inset` | `bool` | Husogeza maandishi ndani, ili yajipange na vipengee vyenye aikoni. |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.MenubarSeparator`

`MenubarSeparator(p PartProps)`

MenubarSeparator is a line between groups of items.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.MenubarShortcut`

`MenubarShortcut(p PartProps)`

MenubarShortcut is a keyboard hint at the end of an item.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.MenubarGroup`

`MenubarGroup(p PartProps)`

MenubarGroup groups related items under a MenubarLabel.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.MenubarSub`

`MenubarSub(p PartProps)`

MenubarSub wraps a MenubarSubTrigger and MenubarSubContent.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.MenubarSubTrigger`

`MenubarSubTrigger(p MenubarSubTriggerProps)`

MenubarSubTrigger is the item that opens a MenubarSubContent.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Inset` | `bool` | Husogeza maandishi ndani, ili yajipange na vipengee vyenye aikoni. |
| `Disabled` | `bool` | Menyu ndogo haifunguki, lakini kipengee bado kinapatikana kwa kibodi. |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.MenubarSubContent`

`MenubarSubContent(p MenubarSubContentProps)`

MenubarSubContent is the floating panel of a sub-menu.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `SideOffset` | `int` | Nafasi kati ya kipengee na menyu ndogo, kwa px. Chaguo-msingi ni 0. |
| `Class` | `string` | Madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.MenubarState`

`MenubarState(checked map[string]bool, values map[string]string) templ.Attributes`

MenubarState returns wrapper attributes that push server-owned checkbox and radio states into the bar's menus without echoing change events back.

## Kibodi

Mtindo: Menubar

| Kitufe | Kitendo |
| --- | --- |
| `Tab` | Huweka kitovu ndani ya upau (kituo kimoja cha Tab, kwenye kifyatuo kilichotumika mwisho) na kukitoa nje |
| `ArrowRight`, `ArrowLeft` | Kwenye kifyatuo: huhamia kifyatuo kinachofuata au kilichotangulia (hubadilika kwenye maandishi ya kulia-kwenda-kushoto) |
| `ArrowRight`, `ArrowLeft` | Ndani ya menyu iliyo wazi: huhamia menyu inayofuata au iliyotangulia, au kuingia na kutoka kwenye menyu ndogo |
| `Home`, `End` | Kwenye kifyatuo: cha kwanza au cha mwisho. Ndani ya menyu: kipengee cha kwanza au cha mwisho |
| `Enter`, `Space`, `ArrowDown` | Kwenye kifyatuo: hufungua menyu yake na kuweka kitovu kwenye kipengee cha kwanza |
| `ArrowUp` | Kwenye kifyatuo: hufungua menyu yake na kuweka kitovu kwenye kipengee cha mwisho |
| `ArrowDown`, `ArrowUp` | Ndani ya menyu: huhama kati ya vipengee, na kurudi mwanzo ukifika mwisho |
| `A`–`Z`, `a`–`z` | Utafutaji kwa kuandika: hupata kifyatuo, au kipengee ndani ya menyu iliyo wazi, kwa jina lake |
| `Enter`, `Space` | Ndani ya menyu: huendesha kipengee chenye kitovu (kipengee cha kisanduku cha kuteua au cha redio huiacha menyu wazi) |
| `Escape` | Hufunga menyu ndogo, au menyu, na kurudisha kitovu kwenye kifyatuo chake |
