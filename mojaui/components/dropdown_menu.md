# Dropdown Menu

A menu of actions opened from a button, with labels, groups, separators, shortcuts, links and destructive items.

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

## Installation

```bash
mix moja_ui.add dropdown_menu
```

## Usage

```heex
<.dropdown_menu id="actions">
  <.dropdown_menu_trigger>
    <.button variant="outline">Actions</.button>
  </.dropdown_menu_trigger>
  <.dropdown_menu_content>
    <.dropdown_menu_item on_select="archive">Archive</.dropdown_menu_item>
  </.dropdown_menu_content>
</.dropdown_menu>
```

Checkbox, radio and submenu parts are in `dropdown_menu_extras`.

## Composition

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

## Accessibility

`Enter` opens on the first item, the arrows move and `Escape` returns to the button.

## Dropdown menu or select

A menu runs actions. A `select` holds a value for a form.

## Examples

### Icons

An icon at the start of each item.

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

### Submenu

An item that opens a second menu.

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

### Groups and shortcuts

Each item shows its key combination.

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

### Checkboxes

Several things switched on and off, kept on the server.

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

### Checkboxes with icons

The same choices with an icon each.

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

### Radio group

One choice from a set.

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

### Radio group with icons

The same set with an icon each.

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

### Icon trigger and a destructive item

A red item for what cannot be undone.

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

### Links

Items that navigate are real links.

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

### From an avatar

The account menu behind a person's initials.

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

### Complete menu

Labels, groups, icons, shortcuts, a submenu and a destructive item together.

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

### Items from the server

The menu mounts again when the server changes its items.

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

### Right to left

The menu reads from the right.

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

## About

Built on UI SDK's menu (`import "moja_ui/menu"`). The menu's inside is fixed
once it has mounted: to change its items from the server, pass `remount_on`
(see `dropdown_menu/1`).

Put the parts together as in shadcn/ui:

    <.dropdown_menu id="account">
      <.dropdown_menu_trigger>
        <.button variant="outline">
          Open <.icon name="chevron-down" class="size-4 opacity-50" />
        </.button>
      </.dropdown_menu_trigger>
      <.dropdown_menu_content>
        <.dropdown_menu_label>My account</.dropdown_menu_label>
        <.dropdown_menu_item on_select="open" value="profile">Profile</.dropdown_menu_item>
        <.dropdown_menu_separator />
        <.dropdown_menu_item variant="destructive" on_select="sign_out">Log out</.dropdown_menu_item>
      </.dropdown_menu_content>
    </.dropdown_menu>

The trigger wraps the caller's own button, like shadcn's `asChild`. A trigger
that opens a list shows a Lucide `chevron-down` (`size-4 opacity-50`) in its
button. With no inner block, the trigger draws an icon button with
`ellipsis`, and then `label` is required.

An item runs `on_select` (an event name or a `%JS{}`) through `phx-click`,
with `value` sent as `phx-value-value`. An item with `navigate`, `patch` or
`href` is a link. Checkbox items, radio items and sub-menus come later.

## API Reference

### `<.dropdown_menu>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` |  |
| `open` | `boolean` | `false` | Whether the menu is open. The server may open or close it. |
| `on_open_change` | `any` | `nil` | Event name or `%JS{}`; receives `%{"id" => id, "open" => boolean}`. |
| `target` | `any` | `nil` | `phx-target` for `on_open_change`. |
| `remount_on` | `any` | `nil` | Any term that changes when the items change on the server. A new value gives the wrapper a new id (`"#{id}-" <> hash`), so LiveView mounts the menu again with the new items. Leave it `nil` for a menu whose items never change. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.dropdown_menu_trigger>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | The accessible name of the icon button drawn when there is no inner block. |
| `disabled` | `boolean` | `false` | Disables the icon button. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` |  |  |

### `<.dropdown_menu_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `align` | `"start" \| "center" \| "end"` | `"start"` |  |
| `side` | `"top" \| "right" \| "bottom" \| "left"` | `"bottom"` |  |
| `side_offset` | `integer` | `4` | The gap between the trigger and the menu, in px. |
| `align_offset` | `integer` | `0` | Moves it along that edge, in px. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.dropdown_menu_item>`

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

### `<.dropdown_menu_label>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `inset` | `boolean` | `false` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.dropdown_menu_separator>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.dropdown_menu_shortcut>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.dropdown_menu_group>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## Keyboard

Pattern: Menu Button

| Key | Action |
| --- | --- |
| `Enter`, `Space`, `ArrowDown` | Opens the menu and focuses the first item |
| `ArrowUp` | Opens the menu and focuses the last item |
| `ArrowDown`, `ArrowUp` | Moves between items, wrapping at the ends |
| `Home`, `End` | Moves to the first or the last item |
| `A`–`Z`, `a`–`z` | Typeahead: moves to the next item whose name starts with the typed text |
| `Enter`, `Space` | Runs the focused item and closes the menu |
| `Escape` | Closes the menu and returns focus to the button |
| `Tab` | Closes the menu and moves focus on |
