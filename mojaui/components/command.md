# Command

A search field over a list of commands, filtered while typing; inline or in a dialog as a command palette.

```elixir
defmodule MyAppWeb.CommandInline do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Command

  def mount(socket), do: {:ok, assign(socket, tick: 0, last: nil, runs: 0)}

  def handle_event("run", %{"value" => value}, socket) do
    {:noreply, assign(socket, last: value, runs: socket.assigns.runs + 1)}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4 p-6">
      <.command
        id="inline"
        on_select="run"
        target={@myself}
        class="max-w-[450px] rounded-lg border shadow-md"
      >
        <.command_input for="inline" />
        <.command_empty for="inline" />
        <.command_list for="inline">
          <.command_group
            for="inline"
            key="suggestions"
            heading="Suggestions"
          >
            <.command_item for="inline" value="calendar" icon="calendar">
              Calendar
            </.command_item>
            <.command_item for="inline" value="search-emoji" icon="smile">
              Search Emoji
            </.command_item>
            <.command_item for="inline" value="calculator" icon="calculator">
              Calculator
            </.command_item>
          </.command_group>
          <.command_separator for="inline" />
          <.command_group for="inline" key="settings" heading="Settings">
            <.command_item for="inline" value="profile" icon="user" shortcut="mod+p">
              Profile
            </.command_item>
            <.command_item for="inline" value="billing" icon="credit-card" hint="mod+b">
              Billing
            </.command_item>
            <.command_item for="inline" value="settings" icon="settings" hint="mod+s">
              Settings
            </.command_item>
          </.command_group>
        </.command_list>
      </.command>
      <p class="text-sm text-muted-foreground">
        Last command:
        <span id="inline-last" class="font-medium text-foreground">{@last}</span>
        <span id="inline-runs" class="sr-only">{@runs}</span>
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
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openCommandInline() Example { return &commandInline{} }

type commandInline struct {
	last string
	runs int
}

func (c *commandInline) handle(e *Event) {
	if e.Name == "run" {
		c.last = e.get("value")
		c.runs++
	}
}

templ (c *commandInline) view() {
	<div id="example" class="flex flex-col items-start gap-4 p-6">
		@ui.Command(ui.CommandProps{
			ID:       "inline",
			OnSelect: moja.Post("run"),
			Class:    "max-w-[450px] rounded-lg border shadow-md",
		}) {
			@ui.CommandInput(ui.CommandInputProps{For: "inline"})
			@ui.CommandEmpty(ui.CommandPartProps{For: "inline"})
			@ui.CommandList(ui.CommandPartProps{For: "inline"}) {
				@ui.CommandGroup(ui.CommandGroupProps{For: "inline", Key: "suggestions", Heading: "Suggestions"}) {
					@ui.CommandItem(ui.CommandItemProps{For: "inline", Value: "calendar", Icon: "calendar"}) {
						Calendar
					}
					@ui.CommandItem(ui.CommandItemProps{For: "inline", Value: "search-emoji", Icon: "smile"}) {
						Search Emoji
					}
					@ui.CommandItem(ui.CommandItemProps{For: "inline", Value: "calculator", Icon: "calculator"}) {
						Calculator
					}
				}
				@ui.CommandSeparator(ui.CommandSeparatorProps{For: "inline"})
				@ui.CommandGroup(ui.CommandGroupProps{For: "inline", Key: "settings", Heading: "Settings"}) {
					@ui.CommandItem(ui.CommandItemProps{For: "inline", Value: "profile", Icon: "user", Shortcut: "mod+p"}) {
						Profile
					}
					@ui.CommandItem(ui.CommandItemProps{For: "inline", Value: "billing", Icon: "credit-card", Hint: "mod+b"}) {
						Billing
					}
					@ui.CommandItem(ui.CommandItemProps{For: "inline", Value: "settings", Icon: "settings", Hint: "mod+s"}) {
						Settings
					}
				}
			}
		}
		<p class="text-sm text-muted-foreground">
			Last command:
			<span id="inline-last" class="font-medium text-foreground">{ c.last }</span>
			<span id="inline-runs" class="sr-only">{ strconv.Itoa(c.runs) }</span>
		</p>
	</div>
}
```

## Installation

```bash
mix moja_ui.add command
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.command id="palette">
  <.command_input for="palette" />
  <.command_empty for="palette" />
  <.command_list for="palette">
    <.command_group for="palette" key="pages" heading="Pages">
      <.command_item for="palette" value="home">Home</.command_item>
    </.command_group>
  </.command_list>
</.command>
```

`on_select` receives the value of the item chosen.

## Composition

```text
command | command_dialog
├─ command_input
├─ command_empty
└─ command_list
   ├─ command_group
   │  └─ command_item
   └─ command_separator
```

Every part takes `for`, the id of its `command`.

## Accessibility

Focus stays in the search field while the arrows move the highlight.

## Examples

### A dialog, opened by a shortcut

A command palette opened by a button or a shortcut.

```elixir
defmodule MyAppWeb.CommandDialog do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Command
  import MyAppWeb.Components.UI.Input

  def mount(socket) do
    {:ok, assign(socket, tick: 0, open: false, last: nil, runs: 0, open_events: 0)}
  end

  def handle_event("palette-open", %{"open" => open}, socket) do
    {:noreply, assign(socket, open: open, open_events: socket.assigns.open_events + 1)}
  end

  def handle_event("run", %{"value" => value}, socket) do
    {:noreply,
     assign(socket,
       last: value,
       runs: socket.assigns.runs + 1,
       open: false
     )}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4 p-6">
      <.input
        id="palette-other-field"
        type="text"
        class="w-full max-w-80"
        placeholder="Focus me, then press the shortcut"
      />
      <.command_dialog
        id="palette"
        shortcut="mod+k"
        open={@open}
        on_open_change="palette-open"
        on_select="run"
        target={@myself}
        content_class="sm:max-w-[425px]"
      >
        <:trigger>Search commands…</:trigger>
        <.command_input for="palette" autofocus />
        <.command_empty for="palette" />
        <.command_list for="palette">
          <.command_group
            for="palette"
            key="suggestions"
            heading="Suggestions"
          >
            <.command_item for="palette" value="calendar" icon="calendar">
              Calendar
            </.command_item>
            <.command_item for="palette" value="search-emoji" icon="smile">
              Search Emoji
            </.command_item>
            <.command_item for="palette" value="calculator" icon="calculator">
              Calculator
            </.command_item>
          </.command_group>
          <.command_separator for="palette" />
          <.command_group for="palette" key="settings" heading="Settings">
            <.command_item for="palette" value="profile" icon="user" hint="mod+p">
              Profile
            </.command_item>
            <.command_item for="palette" value="billing" icon="credit-card" hint="mod+b">
              Billing
            </.command_item>
            <.command_item for="palette" value="settings" icon="settings" hint="mod+s">
              Settings
            </.command_item>
            <.command_item for="palette" value="tick" icon="bell">
              {gettext("Server updates: %{count}", count: @tick)}
            </.command_item>
          </.command_group>
        </.command_list>
      </.command_dialog>
      <p class="text-sm text-muted-foreground">
        Last command:
        <span id="palette-last" class="font-medium text-foreground">{@last}</span>
        <span id="palette-runs" class="sr-only">{@runs}</span>
      </p>
      <p id="palette-state" class="text-sm text-muted-foreground">
        {if @open,
          do: "The server sees the dialog open.",
          else: "The server sees the dialog closed."}
      </p>
      <span id="palette-open-events" class="sr-only">{@open_events}</span>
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

func openCommandDialog() Example { return &commandDialog{} }

type commandDialog struct {
	ticks      int
	open       bool
	last       string
	runs       int
	openEvents int
}

func (c *commandDialog) tick(n int) { c.ticks = n }

func (c *commandDialog) handle(e *Event) {
	switch e.Name {
	case "palette-open":
		c.open = e.get("open") == "true"
		c.openEvents++
	case "run":
		c.last = e.get("value")
		c.runs++
		c.open = false
	}
}

templ (c *commandDialog) view() {
	<div id="example" class="flex flex-col items-start gap-4 p-6">
		@ui.Input(ui.InputProps{
			Control: ui.Control{ID: "palette-other-field"},
			Type:    "text",
			Class:   "w-full max-w-80",
			Attrs:   templ.Attributes{"placeholder": "Focus me, then press the shortcut"},
		})
		@ui.CommandDialog(ui.CommandDialogProps{
			ID:           "palette",
			Shortcut:     "mod+k",
			Open:         c.open,
			OnOpenChange: moja.Post("palette-open"),
			OnSelect:     moja.Post("run"),
			ContentClass: "sm:max-w-[425px]",
			Trigger:      commandDialogTriggerLabel(),
		}) {
			@ui.CommandInput(ui.CommandInputProps{For: "palette", Autofocus: true})
			@ui.CommandEmpty(ui.CommandPartProps{For: "palette"})
			@ui.CommandList(ui.CommandPartProps{For: "palette"}) {
				@ui.CommandGroup(ui.CommandGroupProps{For: "palette", Key: "suggestions", Heading: "Suggestions"}) {
					@ui.CommandItem(ui.CommandItemProps{For: "palette", Value: "calendar", Icon: "calendar"}) {
						Calendar
					}
					@ui.CommandItem(ui.CommandItemProps{For: "palette", Value: "search-emoji", Icon: "smile"}) {
						Search Emoji
					}
					@ui.CommandItem(ui.CommandItemProps{For: "palette", Value: "calculator", Icon: "calculator"}) {
						Calculator
					}
				}
				@ui.CommandSeparator(ui.CommandSeparatorProps{For: "palette"})
				@ui.CommandGroup(ui.CommandGroupProps{For: "palette", Key: "settings", Heading: "Settings"}) {
					@ui.CommandItem(ui.CommandItemProps{For: "palette", Value: "profile", Icon: "user", Hint: "mod+p"}) {
						Profile
					}
					@ui.CommandItem(ui.CommandItemProps{For: "palette", Value: "billing", Icon: "credit-card", Hint: "mod+b"}) {
						Billing
					}
					@ui.CommandItem(ui.CommandItemProps{For: "palette", Value: "settings", Icon: "settings", Hint: "mod+s"}) {
						Settings
					}
					@ui.CommandItem(ui.CommandItemProps{For: "palette", Value: "tick", Icon: "bell"}) {
						{ fmt.Sprintf("Server updates: %v", c.ticks) }
					}
				}
			}
		}
		<p class="text-sm text-muted-foreground">
			Last command:
			<span id="palette-last" class="font-medium text-foreground">{ c.last }</span>
			<span id="palette-runs" class="sr-only">{ strconv.Itoa(c.runs) }</span>
		</p>
		<p id="palette-state" class="text-sm text-muted-foreground">
			if c.open {
				The server sees the dialog open.
			} else {
				The server sees the dialog closed.
			}
		</p>
		<span id="palette-open-events" class="sr-only">{ strconv.Itoa(c.openEvents) }</span>
	</div>
}

templ commandDialogTriggerLabel() {
	Search commands…
}
```

### Groups

Headings group the commands and a line separates the groups.

```elixir
defmodule MyAppWeb.CommandGroups do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Command

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md p-6">
      <.command id="command-groups" class="rounded-lg border shadow-md">
        <.command_input for="command-groups" />
        <.command_empty for="command-groups" />
        <.command_list for="command-groups">
          <.command_group for="command-groups" key="pages" heading="Pages">
            <.command_item for="command-groups" value="home" icon="layout-dashboard">
              Home
            </.command_item>
            <.command_item for="command-groups" value="calls" icon="phone">
              Calls
            </.command_item>
          </.command_group>
          <.command_separator for="command-groups" />
          <.command_group for="command-groups" key="people" heading="People">
            <.command_item for="command-groups" value="contacts" icon="contact">
              Contacts
            </.command_item>
            <.command_item for="command-groups" value="team" icon="users">
              Team
            </.command_item>
          </.command_group>
        </.command_list>
      </.command>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ commandGroups() {
	<div id="example" class="w-full max-w-md p-6">
		@ui.Command(ui.CommandProps{ID: "command-groups", Class: "rounded-lg border shadow-md"}) {
			@ui.CommandInput(ui.CommandInputProps{For: "command-groups"})
			@ui.CommandEmpty(ui.CommandPartProps{For: "command-groups"})
			@ui.CommandList(ui.CommandPartProps{For: "command-groups"}) {
				@ui.CommandGroup(ui.CommandGroupProps{For: "command-groups", Key: "pages", Heading: "Pages"}) {
					@ui.CommandItem(ui.CommandItemProps{For: "command-groups", Value: "home", Icon: "layout-dashboard"}) {
						Home
					}
					@ui.CommandItem(ui.CommandItemProps{For: "command-groups", Value: "calls", Icon: "phone"}) {
						Calls
					}
				}
				@ui.CommandSeparator(ui.CommandSeparatorProps{For: "command-groups"})
				@ui.CommandGroup(ui.CommandGroupProps{For: "command-groups", Key: "people", Heading: "People"}) {
					@ui.CommandItem(ui.CommandItemProps{For: "command-groups", Value: "contacts", Icon: "contact"}) {
						Contacts
					}
					@ui.CommandItem(ui.CommandItemProps{For: "command-groups", Value: "team", Icon: "users"}) {
						Team
					}
				}
			}
		}
	</div>
}
```

### Shortcuts

A shortcut at the end of an item runs it from the keyboard.

```elixir
defmodule MyAppWeb.CommandShortcuts do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Command

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md p-6">
      <.command id="command-shortcuts" class="rounded-lg border shadow-md">
        <.command_input for="command-shortcuts" />
        <.command_empty for="command-shortcuts" />
        <.command_list for="command-shortcuts">
          <.command_group
            for="command-shortcuts"
            key="actions"
            heading="Actions"
          >
            <.command_item for="command-shortcuts" value="new" icon="plus" hint="mod+n">
              New contact
            </.command_item>
            <.command_item for="command-shortcuts" value="search" icon="search" hint="mod+f">
              Search calls
            </.command_item>
            <.command_item for="command-shortcuts" value="settings" icon="settings" hint="mod+s">
              Open settings
            </.command_item>
          </.command_group>
        </.command_list>
      </.command>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ commandShortcuts() {
	<div id="example" class="w-full max-w-md p-6">
		@ui.Command(ui.CommandProps{ID: "command-shortcuts", Class: "rounded-lg border shadow-md"}) {
			@ui.CommandInput(ui.CommandInputProps{For: "command-shortcuts"})
			@ui.CommandEmpty(ui.CommandPartProps{For: "command-shortcuts"})
			@ui.CommandList(ui.CommandPartProps{For: "command-shortcuts"}) {
				@ui.CommandGroup(ui.CommandGroupProps{For: "command-shortcuts", Key: "actions", Heading: "Actions"}) {
					@ui.CommandItem(ui.CommandItemProps{For: "command-shortcuts", Value: "new", Icon: "plus", Hint: "mod+n"}) {
						New contact
					}
					@ui.CommandItem(ui.CommandItemProps{For: "command-shortcuts", Value: "search", Icon: "search", Hint: "mod+f"}) {
						Search calls
					}
					@ui.CommandItem(ui.CommandItemProps{For: "command-shortcuts", Value: "settings", Icon: "settings", Hint: "mod+s"}) {
						Open settings
					}
				}
			}
		}
	</div>
}
```

### Scrollable

A long list scrolls inside the box.

```elixir
defmodule MyAppWeb.CommandScrollable do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Command

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md p-6">
      <.command id="command-scrollable" class="rounded-lg border shadow-md">
        <.command_input for="command-scrollable" />
        <.command_empty for="command-scrollable" />
        <.command_list for="command-scrollable">
          <.command_group
            for="command-scrollable"
            key="branches"
            heading="Branches"
          >
            <.command_item :for={n <- 1..20} for="command-scrollable" value={"branch-#{n}"}>
              {gettext("Branch %{n}", n: n)}
            </.command_item>
          </.command_group>
        </.command_list>
      </.command>
    </div>
    """
  end
end
```

```templ
package main

import (
	"fmt"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ commandScrollable() {
	<div id="example" class="w-full max-w-md p-6">
		@ui.Command(ui.CommandProps{ID: "command-scrollable", Class: "rounded-lg border shadow-md"}) {
			@ui.CommandInput(ui.CommandInputProps{For: "command-scrollable"})
			@ui.CommandEmpty(ui.CommandPartProps{For: "command-scrollable"})
			@ui.CommandList(ui.CommandPartProps{For: "command-scrollable"}) {
				@ui.CommandGroup(ui.CommandGroupProps{For: "command-scrollable", Key: "branches", Heading: "Branches"}) {
					for n := 1; n <= 20; n++ {
						@ui.CommandItem(ui.CommandItemProps{For: "command-scrollable", Value: "branch-" + strconv.Itoa(n)}) {
							{ fmt.Sprintf("Branch %v", n) }
						}
					}
				}
			}
		}
	</div>
}
```

### Right to left

Icons lead from the right.

```elixir
defmodule MyAppWeb.CommandRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Command

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-md p-6">
      <.command id="command-rtl" class="rounded-lg border shadow-md">
        <.command_input for="command-rtl" />
        <.command_empty for="command-rtl" />
        <.command_list for="command-rtl">
          <.command_group
            for="command-rtl"
            key="suggestions"
            heading="Suggestions"
          >
            <.command_item for="command-rtl" value="calendar" icon="calendar">
              Calendar
            </.command_item>
            <.command_item for="command-rtl" value="billing" icon="credit-card">
              Billing
            </.command_item>
          </.command_group>
        </.command_list>
      </.command>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ commandRTL() {
	<div id="example" dir="rtl" class="w-full max-w-md p-6">
		@ui.Command(ui.CommandProps{ID: "command-rtl", Class: "rounded-lg border shadow-md"}) {
			@ui.CommandInput(ui.CommandInputProps{For: "command-rtl"})
			@ui.CommandEmpty(ui.CommandPartProps{For: "command-rtl"})
			@ui.CommandList(ui.CommandPartProps{For: "command-rtl"}) {
				@ui.CommandGroup(ui.CommandGroupProps{For: "command-rtl", Key: "suggestions", Heading: "Suggestions"}) {
					@ui.CommandItem(ui.CommandItemProps{For: "command-rtl", Value: "calendar", Icon: "calendar"}) {
						Calendar
					}
					@ui.CommandItem(ui.CommandItemProps{For: "command-rtl", Value: "billing", Icon: "credit-card"}) {
						Billing
					}
				}
			}
		}
	</div>
}
```

## About

Built on UI SDK's command (`import "moja_ui/command"`). A command has no
server-owned `value` or `open` — the highlight and the search text belong to
the person — so its root is a plain `data-moja-root` wrapper that carries only
`on_select`. Everything inside stays patchable: the server can change items,
headings and texts while the list is in use.

    <.command id="palette" on_select="run">
      <.command_input for="palette" />
      <.command_empty for="palette" />
      <.command_list for="palette">
        <.command_group for="palette" key="suggestions" heading="Suggestions">
          <.command_item for="palette" value="calendar" icon="calendar">
            Calendar
          </.command_item>
        </.command_group>
      </.command_list>
    </.command>

Typing filters the list with a fuzzy, accent-insensitive match.
`on_select` (an event name or a `%JS{}`) receives
`%{"id" => id, "value" => value}` for every way a command runs: a click,
`Enter` on the highlighted item, or the item's own `shortcut` (pressed
anywhere while the list is in the page). A command is an action, not a form
field: nothing submits and nothing is sent back. An item with `navigate`,
`patch` or `href` is a link instead.

`command_dialog` puts the same list in a modal `dialog`, opened by its
button or by `shortcut` — `"mod+k"` is Command-K on Apple platforms and
Control-K elsewhere. The shortcut fires even while another field has focus,
but only with its modifier held, so plain typing never opens it. Focus
returns to whatever had it before the dialog opened:

    <.command_dialog id="palette" shortcut="mod+k" open={@palette}
      on_open_change="palette" on_select="run">
      <:trigger>Search commands…</:trigger>
      <.command_input for="palette" autofocus />
      <.command_list for="palette">…</.command_list>
    </.command_dialog>

Every part takes `for`, the `id` of its `command` or `command_dialog`, and
derives its own id from it, like `dialog`'s parts do.

## API Reference

### `<.command>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` |  |
| `on_select` | `any` | `nil` | Event name or `%JS{}`; receives `%{"id" => id, "value" => value}`. |
| `target` | `any` | `nil` | `phx-target` for `on_select`. |
| `class` | `any` | `nil` | Merged onto `<ui-command>`. |
| `rest` | `global` | `—` | Spread on the wrapper. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The parts: `command_input`, `command_list`… |

### `<.command_dialog>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` |  |
| `open` | `boolean` | `false` | Whether the dialog is open. The server owns it; changing it sends no event back. |
| `on_open_change` | `any` | `nil` | Event name or `%JS{}`, sent when the person opens or closes it: `%{"id" => id, "open" => boolean}`. |
| `on_select` | `any` | `nil` | Event name or `%JS{}`; receives `%{"id" => id, "value" => value}`. |
| `target` | `any` | `nil` | `phx-target` for `on_open_change` and `on_select`. |
| `shortcut` | `string` | `nil` | The key combination that opens the dialog, such as `"mod+k"`. Put it on the trigger too. |
| `label` | `string` | `nil` | The dialog's accessible name, shown only to assistive technology. Defaults to the translated "Command palette". |
| `description` | `string` | `nil` | Describes the dialog to assistive technology. Defaults to the translated "Search for a command to run". |
| `trigger_class` | `any` | `nil` | Merged onto the trigger button. |
| `content_class` | `any` | `nil` | Merged onto the dialog's content. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the wrapper. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `trigger` |  | The trigger button's content. Defaults to a search icon and "Search…". |
| `inner_block` (Required) |  | The command's parts (`for` is the dialog's `id`). |

### `<.command_input>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `command` or `command_dialog`. |
| `placeholder` | `string` | `nil` |  |
| `label` | `string` | `nil` | The field's accessible name. Defaults to `placeholder`. |
| `autofocus` | `boolean` | `false` |  |
| `disabled` | `boolean` | `false` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the `<input>`. |

### `<.command_list>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `command` or `command_dialog`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.command_empty>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `command` or `command_dialog`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` |  | The message; defaults to the translated "No results". |

### `<.command_group>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `command` or `command_dialog`. |
| `key` (Required) | `string` | `—` | The group's key; unique inside the command. |
| `heading` | `string` | `nil` | The group's heading. Leave it out for an unnamed group. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The group's `command_item`s. |

### `<.command_item>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `command` or `command_dialog`. |
| `value` (Required) | `string` | `—` | The command's value; sent with `on_select`. |
| `label` | `string` | `nil` | The text the filter matches. Defaults to the item's text. |
| `icon` | `string` | `nil` | A built-in `icon` name, drawn before the text. |
| `keywords` | `string` | `nil` | Extra words the filter matches, separated by spaces or commas. |
| `shortcut` | `string` | `nil` | A key combination that runs the command, such as `"mod+p"`. |
| `hint` | `string` | `nil` | A key combination only shown at the end of the item, for a key the host owns — it binds nothing. |
| `disabled` | `boolean` | `false` |  |
| `navigate` | `string` | `nil` | Makes the item a `navigate` link. |
| `patch` | `string` | `nil` | Makes the item a `patch` link. |
| `href` | `any` | `nil` | Makes the item an `href` link. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The item's text. |

### `<.command_separator>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `command` or `command_dialog`. |
| `id` | `string` | `nil` | Defaults to `"<for>-command-separator"`. Give each further separator in one command its own. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## API Reference (Go)

### `ui.Command`

`Command(p CommandProps)`

Command is a search field over a filterable list of commands.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `OnSelect` | `moja.JS` | OnSelect runs when a command is chosen by click, Enter or shortcut. |
| `Class` | `string` | Class is merged onto <ui-command>, Attrs onto the wrapper. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.CommandDialog`

`CommandDialog(p CommandDialogProps)`

CommandDialog puts a Command list inside a modal dialog opened by a button or shortcut.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Open` | `bool` | Whether the dialog is open. The server owns it; changing it sends no event back. |
| `OnOpenChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `OnSelect` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Shortcut` | `string` | Shortcut is a key combination such as "mod+k" that opens the dialog. |
| `Label` | `string` | Label is the dialog's sr-only title; defaults to "Command palette". |
| `Description` | `string` | Description is the dialog's sr-only description. |
| `TriggerClass` | `string` | Merged onto the trigger button. |
| `ContentClass` | `string` | Merged onto the dialog's content. |
| `Class` | `string` | More classes. They win over its own. |
| `Trigger` | `templ.Component` | Trigger replaces the default "Search…" label on the trigger button. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.CommandInput`

`CommandInput(p CommandInputProps)`

CommandInput is the search field with its search icon.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `ID` of the component that this is a part of. |
| `Placeholder` | `string` |  |
| `Label` | `string` | The field's accessible name. Defaults to `placeholder`. |
| `Autofocus` | `bool` |  |
| `Disabled` | `bool` | Whether it is switched off. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.CommandList`

`CommandList(p CommandPartProps)`

CommandList is the scrollable container for command groups and items.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `ID` of the component that this is a part of. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.CommandEmpty`

`CommandEmpty(p CommandPartProps)`

CommandEmpty shows when no command matches; defaults to "No results".

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `ID` of the component that this is a part of. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.CommandGroup`

`CommandGroup(p CommandGroupProps)`

CommandGroup groups related commands with an optional heading.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `ID` of the component that this is a part of. |
| `Key` | `string` | The group's key; unique inside the command. |
| `Heading` | `string` | The group's heading. Leave it out for an unnamed group. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.CommandItem`

`CommandItem(p CommandItemProps)`

CommandItem is one runnable command or navigation link inside CommandList.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `ID` of the component that this is a part of. |
| `Value` | `string` |  |
| `Label` | `string` | Label overrides the text matched by the filter. |
| `Icon` | `string` | Icon is a built-in icon name drawn before the text. |
| `Keywords` | `string` | Keywords are extra words matched by the filter. |
| `Shortcut` | `string` | Shortcut binds a key combination that runs the command. |
| `Hint` | `string` | Hint displays a key combination without binding it. |
| `Disabled` | `bool` | Whether it is switched off. |
| `Href` | `string` | Makes the item an `href` link. |
| `Patch` | `string` |  |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.CommandSeparator`

`CommandSeparator(p CommandSeparatorProps)`

CommandSeparator is a line between items or groups, hidden while filtered.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `ID` of the component that this is a part of. |
| `ID` | `string` | Defaults to `"<for>-command-separator"`. Give each further separator in one command its own. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: Combobox

| Key | Action |
| --- | --- |
| Printable characters | Filters the list |
| `ArrowDown`, `ArrowUp` | Moves the highlight to the next or the previous command, wrapping at the ends; focus stays in the field |
| `Home`, `End` | In the field: keeps the caret (UI SDK steps to the ends with `Control`/`Command`+`ArrowUp`/`ArrowDown`) |
| `Enter` | Runs the highlighted command |
| `Escape` | Clears the search text, then goes back a page; with neither, an enclosing dialog closes |
| `Backspace` on an empty field | Goes back a page |
| A command's `shortcut` | Runs it while the list is in the page |
| `command_dialog`'s `shortcut` | Opens the dialog, from anywhere on the page |
