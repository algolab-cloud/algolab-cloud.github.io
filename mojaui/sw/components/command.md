# Command

Sehemu ya kutafuta juu ya orodha ya amri, inayochujwa unapoandika; moja kwa moja au ndani ya dirisha kama palet ya amri.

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

## Usakinishaji

```bash
mix moja_ui.add command
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.command id="palette">
  <.command_input for="palette" />
  <.command_empty for="palette" />
  <.command_list for="palette">
    <.command_group for="palette" key="pages" heading="Kurasa">
      <.command_item for="palette" value="home">Mwanzo</.command_item>
    </.command_group>
  </.command_list>
</.command>
```

`on_select` inapokea thamani ya kipengee kilichochaguliwa.

## Muundo

```text
command | command_dialog
├─ command_input
├─ command_empty
└─ command_list
   ├─ command_group
   │  └─ command_item
   └─ command_separator
```

Kila sehemu inachukua `for`, kitambulisho cha `command`.

## Ufikikaji

Kitovu kinabaki kwenye sehemu ya kutafuta huku mishale ikisogeza mwangaza.

## Mifano

### Dirisha linalofunguliwa na njia ya mkato

Dirisha la amri linalofunguliwa na kitufe au njia ya mkato.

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

### Makundi

Vichwa vinapanga amri na mstari unatenganisha makundi.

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

### Njia za mkato

Njia ya mkato mwishoni mwa kipengee huiendesha kutoka kibodi.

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

### Inayosogea

Orodha ndefu inasogea ndani ya kisanduku.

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

### Kulia kwenda kushoto

Ikoni zinaanzia kulia.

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

## Kuhusu

Tabia yake (uchujaji, kibodi, unagazaji wa orodha, mkato wa kufungua) inatoka kwa `ui-command` ya UI SDK; umbo ni la command ya shadcn/ui. Command haina `value` wala `open` ya seva — unagazaji na maandishi ya kutafuta ni ya mtumiaji — kwa hiyo kifuniko chake hubeba `on_select` pekee, na vipengee vilivyo ndani hubaki havijasasishwa: seva inaweza kubadilisha vipengee, vichwa na maandishi orodha ikitumika.

```heex
<.command id="palette" on_select="run">
  <.command_input for="palette" />
  <.command_list for="palette">
    <.command_empty for="palette" />
    <.command_group for="palette" key="suggestions" heading="Mapendekezo">
      <.command_item for="palette" value="calendar" icon="calendar">Kalenda</.command_item>
    </.command_group>
  </.command_list>
</.command>
```

Kuandika huchuja orodha kwa mechi changarawe isiyojali herufi kikuu wala matone. `on_select` (jina la tukio au `%JS{}`) hupokea `%{"id" => id, "value" => value}` kwa kila njia ya kuendesha amri: kubofya, `Enter` kwenye kilichoangazwa, au `shortcut` ya kipengee chenyewe (kubonyezwa popote orodha iko kwenye ukurasa). Amri ni kitendo, si sehemu ya fomu: hakuna kinachotumwa wala hakirudishwi. Kipengee chenye `navigate`, `patch` au `href` ni kiungo.

`command_dialog` huweka orodha ileile kwenye `dialog` ya modal, ikifunguliwa na kitufe chake au `shortcut` — `"mod+k"` ni Command-K kwenye Apple na Control-K mahali pengine. Mkato hupiga hata ukiwa unaandika kwenye sehemu nyingine, lakini kwa kishikizo chake tu, kwa hiyo kuandika kawaida hakufungui. Kitovu hurudi kwenye kilichokuwa nacho kabla dirisha halijafunguka:

```heex
<.command_dialog id="palette" shortcut="mod+k" open={@palette}
  on_open_change="palette" on_select="run">
  <:trigger>Tafuta amri…</:trigger>
  <.command_input for="palette" autofocus />
  <.command_list for="palette">…</.command_list>
</.command_dialog>
```

Kila sehemu huchukua `for`, `id` ya `command` au `command_dialog` yake, na hutengeneza kitambulisho chake kutoka nacho, kama sehemu za `dialog`.

## Marejeo ya API

### `<.command>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | Kitambulisho cha command. `<ui-command>` ni `"<id>-command"`; vipengee hupata vitambulisho kutoka nacho. |
| `on_select` | `any` | `nil` | Jina la tukio au `%JS{}`; hupokea `%{"id" => id, "value" => value}`. |
| `target` | `any` | `nil` | `phx-target` kwa `on_select`. |
| `class` | `any` | `nil` | Huunganishwa na `<ui-command>`. |
| `rest` | `global` | `—` | Sifa nyingine, huwekwa kwenye kifuniko. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | The parts: `command_input`, `command_list`… |

### `<.command_dialog>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | Kitambulisho cha dirisha; kila sehemu huchukua kama `for`. |
| `open` | `boolean` | `false` | Dirisha liko wazi. Seva ndiyo inayolimiliki; kubadilisha hakutumi tukio. |
| `on_open_change` | `any` | `nil` | Jina la tukio au `%JS{}`; hupokea `%{"id" => id, "open" => boolean}`. |
| `on_select` | `any` | `nil` | Kama kwenye `command`. |
| `target` | `any` | `nil` | `phx-target` kwa matukio yote. |
| `shortcut` | `string` | `nil` | Muunganiko wa vitufe unaufungua dirisha, kama `"mod+k"`. |
| `label` | `string` | `nil` | Jina la dirisha kwa visoma skrini; chaguo-msingi "Palet ya amri". |
| `description` | `string` | `nil` | Maelezo ya dirisha; chaguo-msingi "Tafuta amri ya kuendesha". |
| `trigger_class` | `any` | `nil` | Huunganishwa na kitufe cha kufungua. |
| `content_class` | `any` | `nil` | Huunganishwa na dirisha. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the wrapper. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `trigger` |  | The trigger button's content. Defaults to a search icon and "Search…". |
| `inner_block` (Inahitajika) |  | The command's parts (`for` is the dialog's `id`). |

### `<.command_input>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya command. |
| `placeholder` | `string` | `nil` | Huonyeshwa kwenye sehemu tupu; chaguo-msingi "Andika amri au tafuta…". |
| `label` | `string` | `nil` | Jina la sehemu kwa visoma skrini; chaguo-msingi `placeholder`. |
| `autofocus` | `boolean` | `false` | Kitovu cha kwanza cha dirisha kinaangukia hapa. |
| `disabled` | `boolean` | `false` | Huzima sehemu. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the `<input>`. |

### `<.command_list>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | The `id` of the `command` or `command_dialog`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

### `<.command_empty>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | The `id` of the `command` or `command_dialog`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` |  | The message; defaults to the translated "No results". |

### `<.command_group>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | The `id` of the `command` or `command_dialog`. |
| `key` (Inahitajika) | `string` | `—` | Kitambulisho cha kundi; cha kipekee ndani ya command. |
| `heading` | `string` | `nil` | Kichwa cha kundi na jina lake kwa visoma skrini; acha kwa kundi lisilo na jina. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | The group's `command_item`s. |

### `<.command_item>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | The `id` of the `command` or `command_dialog`. |
| `value` (Inahitajika) | `string` | `—` | Thamani ya amri; ndiyo inatumwa na `on_select` na kutengeneza kitambulisho. |
| `label` | `string` | `nil` | Maandishi yanayochujwa; chaguo-msingi ni maandishi ya kipengee. |
| `icon` | `string` | `nil` | Aikoni ya ndani, hutolewa kabla ya maandishi. |
| `keywords` | `string` | `nil` | Maneno ya ziada yanayochujwa, kutenganishwa na nafasi au mkato. |
| `shortcut` | `string` | `nil` | Muunganiko wa vitufe unaouendesha; huonyeshwa mwishoni na kusomwa kama `aria-keyshortcuts`. |
| `hint` | `string` | `nil` | Muunganiko unaonyeshwa tu — hauhudumii kitufe chochote. |
| `disabled` | `boolean` | `false` | Huzima kipengee. |
| `navigate` | `string` | `nil` | Makes the item a `navigate` link. |
| `patch` | `string` | `nil` | Makes the item a `patch` link. |
| `href` | `any` | `nil` | Makes the item an `href` link. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | The item's text. |

### `<.command_separator>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | The `id` of the `command` or `command_dialog`. |
| `id` | `string` | `nil` | Defaults to `"<for>-command-separator"`. Give each further separator in one command its own. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## Marejeo ya API (Go)

### `ui.Command`

`Command(p CommandProps)`

Command is a search field over a filterable list of commands.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Kitambulisho cha command. `<ui-command>` ni `"<id>-command"`; vipengee hupata vitambulisho kutoka nacho. |
| `OnSelect` | `moja.JS` | OnSelect runs when a command is chosen by click, Enter or shortcut. |
| `Class` | `string` | Huunganishwa na `<ui-command>`. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.CommandDialog`

`CommandDialog(p CommandDialogProps)`

CommandDialog puts a Command list inside a modal dialog opened by a button or shortcut.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Open` | `bool` | Dirisha liko wazi. Seva ndiyo inayolimiliki; kubadilisha hakutumi tukio. |
| `OnOpenChange` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
| `OnSelect` | `moja.JS` | Kama kwenye `command`. |
| `Shortcut` | `string` | Muunganiko wa vitufe unaufungua dirisha, kama `"mod+k"`. |
| `Label` | `string` | Jina la dirisha kwa visoma skrini; chaguo-msingi "Palet ya amri". |
| `Description` | `string` | Maelezo ya dirisha; chaguo-msingi "Tafuta amri ya kuendesha". |
| `TriggerClass` | `string` | Huunganishwa na kitufe cha kufungua. |
| `ContentClass` | `string` | Huunganishwa na dirisha. |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Trigger` | `templ.Component` | The trigger button's content. Defaults to a search icon and "Search…". |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.CommandInput`

`CommandInput(p CommandInputProps)`

CommandInput is the search field with its search icon.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `For` | `string` | `id` ya command. |
| `Placeholder` | `string` | Huonyeshwa kwenye sehemu tupu; chaguo-msingi "Andika amri au tafuta…". |
| `Label` | `string` | Jina la sehemu kwa visoma skrini; chaguo-msingi `placeholder`. |
| `Autofocus` | `bool` | Kitovu cha kwanza cha dirisha kinaangukia hapa. |
| `Disabled` | `bool` | Huzima sehemu. |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.CommandList`

`CommandList(p CommandPartProps)`

CommandList is the scrollable container for command groups and items.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `For` | `string` | `ID` ya kijenzi ambacho hiki ni sehemu yake. |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.CommandEmpty`

`CommandEmpty(p CommandPartProps)`

CommandEmpty shows when no command matches; defaults to "No results".

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `For` | `string` | `ID` ya kijenzi ambacho hiki ni sehemu yake. |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.CommandGroup`

`CommandGroup(p CommandGroupProps)`

CommandGroup groups related commands with an optional heading.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `For` | `string` | `ID` ya kijenzi ambacho hiki ni sehemu yake. |
| `Key` | `string` | Kitambulisho cha kundi; cha kipekee ndani ya command. |
| `Heading` | `string` | Kichwa cha kundi na jina lake kwa visoma skrini; acha kwa kundi lisilo na jina. |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.CommandItem`

`CommandItem(p CommandItemProps)`

CommandItem is one runnable command or navigation link inside CommandList.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `For` | `string` | `ID` ya kijenzi ambacho hiki ni sehemu yake. |
| `Value` | `string` |  |
| `Label` | `string` | Maandishi yanayochujwa; chaguo-msingi ni maandishi ya kipengee. |
| `Icon` | `string` | Aikoni ya ndani, hutolewa kabla ya maandishi. |
| `Keywords` | `string` | Maneno ya ziada yanayochujwa, kutenganishwa na nafasi au mkato. |
| `Shortcut` | `string` | Muunganiko wa vitufe unaouendesha; huonyeshwa mwishoni na kusomwa kama `aria-keyshortcuts`. |
| `Hint` | `string` | Muunganiko unaonyeshwa tu — hauhudumii kitufe chochote. |
| `Disabled` | `bool` | Huzima kipengee. |
| `Href` | `string` | Makes the item an `href` link. |
| `Patch` | `string` |  |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.CommandSeparator`

`CommandSeparator(p CommandSeparatorProps)`

CommandSeparator is a line between items or groups, hidden while filtered.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `For` | `string` | `ID` ya kijenzi ambacho hiki ni sehemu yake. |
| `ID` | `string` | Defaults to `"<for>-command-separator"`. Give each further separator in one command its own. |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: Combobox

| Kitufe | Kitendo |
| --- | --- |
| Herufi | Huchuja orodha |
| `ArrowDown`, `ArrowUp` | Huangaza amri inayofuata au iliyotangulia, ukiruka mwishoni; kitovu hubaki kwenye sehemu |
| `Enter` | Huendesha amri iliyoangazwa |
| `Escape` | Hufuta maandishi ya kutafuta, kisha hurudi ukurasa mmoja; bila hayo, dirisha linafungwa |
| `Backspace` sehemu ikiwa tupu | Hurudi ukurasa mmoja |
| `shortcut` ya amri | Huendesha orodha iko kwenye ukurasa |
| `shortcut` ya `command_dialog` | Hufungua dirisha, kutoka popote kwenye ukurasa |
