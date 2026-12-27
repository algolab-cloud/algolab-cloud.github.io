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

## Installation

```bash
mix moja_ui.add command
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
