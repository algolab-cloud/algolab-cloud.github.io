# Sidebar Columns

An app's page with a sidebar of two columns: the sections, and the list of the chosen one.

```elixir
defmodule MyAppWeb.SidebarColumnsBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarColumns
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, section: "inbox", q: "", unread: false)}

  @impl true
  def handle_event("section", %{"id" => id}, socket),
    do: {:noreply, assign(socket, section: id)}

  def handle_event("search", %{"q" => q}, socket), do: {:noreply, assign(socket, q: q)}
  def handle_event("unread", _params, socket), do: {:noreply, update(socket, :unread, &(!&1))}

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "1")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_columns
        id={"#{@id}-app"}
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        sections={sections()}
        section={@section}
        on_section="section"
        entries={entries(@section, @q, @unread == true, @page)}
        target={@myself}
        search={@q}
        on_search="search"
        unread={@unread}
        on_unread="unread"
        class="h-full min-h-0 [&>main]:overflow-auto"
        sidebar_class="absolute h-full"
      >
        <:account_menu>
          <.dropdown_menu_item patch="?page=settings">
            <.icon name="settings" />Settings
          </.dropdown_menu_item>
          <.dropdown_menu_item>
            <.icon name="log-out" />Sign out
          </.dropdown_menu_item>
        </:account_menu>
        <p class="text-sm text-muted-foreground">The page goes here.</p>
        <dl class="max-w-md divide-y text-sm">
          <div class="flex justify-between gap-4 py-2">
            <dt class="text-muted-foreground">Open orders</dt>
            <dd class="font-medium tabular-nums">12</dd>
          </div>
          <div class="flex justify-between gap-4 py-2">
            <dt class="text-muted-foreground">Unread messages</dt>
            <dd class="font-medium tabular-nums">5</dd>
          </div>
        </dl>
        <div aria-hidden="true" class="grid gap-4 md:grid-cols-3">
          <div :for={_ <- 1..3} class="aspect-video rounded-xl bg-muted/60"></div>
        </div>
        <div aria-hidden="true" class="h-80 rounded-xl bg-muted/60"></div>
      </.sidebar_columns>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp sections do
    [
      %{id: "inbox", label: "Inbox", icon: "inbox"},
      %{id: "sent", label: "Sent", icon: "mail"},
      %{id: "team", label: "Team", icon: "users"}
    ]
  end

  defp entries(section, q, unread, current) do
    needle = String.downcase(q)

    for m <- mail(section),
        String.contains?(String.downcase(m.title <> " " <> m.sub), needle),
        !unread or m.unread,
        do: Map.merge(m, %{patch: "?page=#{m.id}", current: m.id == current})
  end

  defp mail("inbox") do
    [
      %{
        id: "1",
        title: "Asha K.",
        sub: "Order A-1041 is ready?",
        value: "10:42",
        unread: true
      },
      %{
        id: "2",
        title: "Neema J.",
        sub: "Receipt for yesterday",
        value: "09:15",
        unread: true
      },
      %{
        id: "3",
        title: "Juma R.",
        sub: "New delivery address",
        value: "Monday",
        unread: false
      }
    ]
  end

  defp mail("sent") do
    [
      %{
        id: "4",
        title: "Baraka M.",
        sub: "Your order has left",
        value: "Monday",
        unread: false
      }
    ]
  end

  defp mail(_section), do: []
end
```

## Installation

```bash
mix moja_ui.add sidebar_columns
```

## Examples

### Unread ones only

```elixir
defmodule MyAppWeb.SidebarColumnsSearch do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarColumns
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, section: "inbox", q: "", unread: true)}

  @impl true
  def handle_event("section", %{"id" => id}, socket),
    do: {:noreply, assign(socket, section: id)}

  def handle_event("search", %{"q" => q}, socket), do: {:noreply, assign(socket, q: q)}
  def handle_event("unread", _params, socket), do: {:noreply, update(socket, :unread, &(!&1))}

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "1")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_columns
        id={"#{@id}-app"}
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        sections={sections()}
        section={@section}
        on_section="section"
        entries={entries(@section, @q, @unread == true, @page)}
        target={@myself}
        search={@q}
        on_search="search"
        unread={@unread}
        on_unread="unread"
        shortcut={false}
        cookie={false}
        class="h-full min-h-0 [&>main]:overflow-auto"
        sidebar_class="absolute h-full"
      >
        <:account_menu>
          <.dropdown_menu_item patch="?page=settings">
            <.icon name="settings" />Settings
          </.dropdown_menu_item>
          <.dropdown_menu_item>
            <.icon name="log-out" />Sign out
          </.dropdown_menu_item>
        </:account_menu>
        <p class="text-sm text-muted-foreground">The page goes here.</p>
        <dl class="max-w-md divide-y text-sm">
          <div class="flex justify-between gap-4 py-2">
            <dt class="text-muted-foreground">Open orders</dt>
            <dd class="font-medium tabular-nums">12</dd>
          </div>
          <div class="flex justify-between gap-4 py-2">
            <dt class="text-muted-foreground">Unread messages</dt>
            <dd class="font-medium tabular-nums">5</dd>
          </div>
        </dl>
      </.sidebar_columns>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp sections do
    [
      %{id: "inbox", label: "Inbox", icon: "inbox"},
      %{id: "sent", label: "Sent", icon: "mail"},
      %{id: "team", label: "Team", icon: "users"}
    ]
  end

  defp entries(section, q, unread, current) do
    needle = String.downcase(q)

    for m <- mail(section),
        String.contains?(String.downcase(m.title <> " " <> m.sub), needle),
        !unread or m.unread,
        do: Map.merge(m, %{patch: "?page=#{m.id}", current: m.id == current})
  end

  defp mail("inbox") do
    [
      %{
        id: "1",
        title: "Asha K.",
        sub: "Order A-1041 is ready?",
        value: "10:42",
        unread: true
      },
      %{
        id: "2",
        title: "Neema J.",
        sub: "Receipt for yesterday",
        value: "09:15",
        unread: true
      },
      %{
        id: "3",
        title: "Juma R.",
        sub: "New delivery address",
        value: "Monday",
        unread: false
      }
    ]
  end

  defp mail("sent") do
    [
      %{
        id: "4",
        title: "Baraka M.",
        sub: "Your order has left",
        value: "Monday",
        unread: false
      }
    ]
  end

  defp mail(_section), do: []
end
```

### Without filters

```elixir
defmodule MyAppWeb.SidebarColumnsRail do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarColumns
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, section: "sent", q: "", unread: nil)}

  @impl true
  def handle_event("section", %{"id" => id}, socket),
    do: {:noreply, assign(socket, section: id)}

  def handle_event("search", %{"q" => q}, socket), do: {:noreply, assign(socket, q: q)}
  def handle_event("unread", _params, socket), do: {:noreply, update(socket, :unread, &(!&1))}

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "1")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_columns
        id={"#{@id}-app"}
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        sections={sections()}
        section={@section}
        on_section="section"
        entries={entries(@section, @q, @unread == true, @page)}
        target={@myself}
        shortcut={false}
        cookie={false}
        class="h-full min-h-0 [&>main]:overflow-auto"
        sidebar_class="absolute h-full"
      >
        <:account_menu>
          <.dropdown_menu_item patch="?page=settings">
            <.icon name="settings" />Settings
          </.dropdown_menu_item>
          <.dropdown_menu_item>
            <.icon name="log-out" />Sign out
          </.dropdown_menu_item>
        </:account_menu>
        <p class="text-sm text-muted-foreground">The page goes here.</p>
        <dl class="max-w-md divide-y text-sm">
          <div class="flex justify-between gap-4 py-2">
            <dt class="text-muted-foreground">Open orders</dt>
            <dd class="font-medium tabular-nums">12</dd>
          </div>
          <div class="flex justify-between gap-4 py-2">
            <dt class="text-muted-foreground">Unread messages</dt>
            <dd class="font-medium tabular-nums">5</dd>
          </div>
        </dl>
      </.sidebar_columns>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp sections do
    [
      %{id: "inbox", label: "Inbox", icon: "inbox"},
      %{id: "sent", label: "Sent", icon: "mail"},
      %{id: "team", label: "Team", icon: "users"}
    ]
  end

  defp entries(section, q, unread, current) do
    needle = String.downcase(q)

    for m <- mail(section),
        String.contains?(String.downcase(m.title <> " " <> m.sub), needle),
        !unread or m.unread,
        do: Map.merge(m, %{patch: "?page=#{m.id}", current: m.id == current})
  end

  defp mail("inbox") do
    [
      %{
        id: "1",
        title: "Asha K.",
        sub: "Order A-1041 is ready?",
        value: "10:42",
        unread: true
      },
      %{
        id: "2",
        title: "Neema J.",
        sub: "Receipt for yesterday",
        value: "09:15",
        unread: true
      },
      %{
        id: "3",
        title: "Juma R.",
        sub: "New delivery address",
        value: "Monday",
        unread: false
      }
    ]
  end

  defp mail("sent") do
    [
      %{
        id: "4",
        title: "Baraka M.",
        sub: "Your order has left",
        value: "Monday",
        unread: false
      }
    ]
  end

  defp mail(_section), do: []
end
```

## About

A block. The frame is `sidebar_simple`'s. A narrow column of icons chooses a
section; beside it is that section's list, with a search field and an "Unread
only" switch where the host gives them. Collapsed, only the icons stay, and
choosing one opens it again. On a phone it is one sheet: the sections first,
then the list. The host holds the section, the list and the filters.

    <.sidebar_columns id="app" sections={@sections} section={@section} on_section="section"
      entries={@entries} search={@q} on_search="search" user={@user}>
      …what is open…
    </.sidebar_columns>

## API Reference

### `<.sidebar_columns>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | Part ids are derived from it. The sidebar is `<id>-sidebar`. |
| `sections` (Required) | `list` | `—` | `%{id: …, label: …, icon: …}` maps: the narrow column. |
| `section` | `any` | `nil` | The `id` of the chosen section. |
| `on_section` (Required) | `any` | `—` | An event name or a `%JS{}`; sends the section's `id`. |
| `entries` | `list` | `[]` | The list of the chosen section: `%{title: …}` maps, with `sub`, `value`, `unread`, `current` and `navigate`, `patch` or `href`. |
| `search` | `string` | `nil` | What is searched for. `nil` leaves the field out. |
| `on_search` | `any` | `nil` | The search form's `phx-change`; sends `q`. |
| `unread` | `boolean` | `nil` | Whether only unread ones show. `nil` leaves the switch out. |
| `on_unread` | `any` | `nil` | An event name or a `%JS{}` for the switch. |
| `brand` | `string` | `nil` | The name at the top of the sidebar. |
| `brand_note` | `string` | `nil` | A small line under `brand`. |
| `brand_icon` | `string` | `"layout-dashboard"` | The icon beside `brand`. |
| `user` | `map` | `nil` | Who is signed in: `%{name: …, email: …}`. Shows the account button. |
| `breadcrumb` | `list` | `nil` | The path in the header: `%{label: …}` maps with `navigate`, `patch` or `href`. The last one is the current page. Defaults to the current item. |
| `open` | `boolean` | `true` | Expanded or collapsed, as on `sidebar`. |
| `on_open_change` | `any` | `nil` | As on `sidebar`. |
| `target` | `any` | `nil` | `phx-target` for the events. |
| `cookie` | `any` | `"sidebar_state"` | As on `sidebar`; `false` keeps none. |
| `shortcut` | `any` | `"b"` | As on `sidebar`; `false` for none. |
| `label` | `string` | `nil` | The navigation's name. Defaults to "Main menu". |
| `sidebar_class` | `any` | `nil` | Merged onto the sidebar's container. |
| `class` | `any` | `nil` | Merged into the classes of the whole block. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `account_menu` |  | `dropdown_menu_item`s of the account button. |
| `actions` |  | Buttons at the end of the header. |
| `inner_block` (Required) |  | The page. |

## Keyboard

Pattern: none

| Key | Action |
| --- | --- |
| `Ctrl + B`, `⌘ + B` | Collapses or expands the sidebar; on a phone, opens or closes the sheet |
| `Tab` | Moves through the trigger, the breadcrumb, the sidebar's links and the account button |
| `Enter`, `Space` | On the account button, opens its menu |
| `Escape` | Closes the account menu, or the sheet on a phone |
