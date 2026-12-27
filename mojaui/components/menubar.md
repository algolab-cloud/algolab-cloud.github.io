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

## Installation

```bash
mix moja_ui.add menubar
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

The triggers keep the focus outline of every MojaUI control; an open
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
