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

## Installation

```bash
mix moja_ui.add context_menu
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
