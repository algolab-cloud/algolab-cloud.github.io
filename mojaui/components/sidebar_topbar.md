# Sidebar Topbar

An app's page with one bar across the top, and the sidebar and the page under it.

```elixir
defmodule MyAppWeb.SidebarTopbarBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarTopbar
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.DataList
  import MyAppWeb.Components.UI.Stat
  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, q: "")}

  @impl true
  def handle_event("search", %{"q" => q}, socket), do: {:noreply, assign(socket, q: q)}

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "overview")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_topbar
        id={"#{@id}-app"}
        brand="Workspace"
        items={found(@q)}
        secondary={secondary()}
        current={@page}
        user={user()}
        search={@q}
        on_search="search"
        target={@myself}
        class="h-full min-h-0 [&>div]:overflow-hidden [&_[data-slot=sidebar-inset]]:overflow-auto"
        sidebar_class="absolute h-[calc(100%-var(--header-height))]!"
      >
        <:account_menu>
          <.dropdown_menu_item patch="?page=settings">
            <.icon name="settings" />Settings
          </.dropdown_menu_item>
          <.dropdown_menu_item>
            <.icon name="log-out" />Sign out
          </.dropdown_menu_item>
        </:account_menu>
        <h1 class="text-xl font-semibold tracking-tight">Overview</h1>
        <.stat_band cols={3}>
          <.stat label="Orders today" value={48} delta="12%" delta_dir="up" />
          <.stat
            label="Waiting"
            value={7}
            delta="3%"
            delta_dir="down"
            delta_good="down"
          />
          <.stat label="Sales" prefix="TZS" value="1,284,000" />
        </.stat_band>
        <section class="space-y-1">
          <div class="flex items-center justify-between gap-4">
            <h2 class="text-sm font-medium">Recent</h2>
            <.button variant="ghost" size="sm" class="max-sm:h-10" patch="?page=orders">See all</.button>
          </div>
          <.data_list id={"#{@id}-recent"} framed={false}>
            <.data_list_item
              class="px-0"
              title="Asha K."
              value="42,000"
              sub="Paid by phone, 10:42"
            />
            <.data_list_item
              class="px-0"
              title="Neema J."
              value="96,000"
              sub="Paid in cash, 10:05"
            />
            <.data_list_item
              class="px-0"
              title="Juma R."
              value="27,000"
              sub="Waiting for payment"
            />
            <.data_list_item
              class="px-0"
              title="Rehema S."
              value="64,500"
              sub="Paid in cash, 09:20"
            />
          </.data_list>
        </section>
      </.sidebar_topbar>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp secondary do
    [
      %{
        id: "support",
        label: "Help",
        icon: "life-buoy",
        patch: "?page=support"
      },
      %{
        id: "feedback",
        label: "Send feedback",
        icon: "send",
        patch: "?page=feedback"
      }
    ]
  end

  # An example only: a host may search everything it has.
  defp found(q) do
    q = String.downcase(q)

    Enum.filter(items(), fn item ->
      Enum.any?([item | item[:children] || []], &String.contains?(String.downcase(&1.label), q))
    end)
  end

  defp items do
    [
      %{
        id: "work",
        label: "Work",
        icon: "layout-dashboard",
        children: [
          %{id: "overview", label: "Overview", patch: "?page=overview"},
          %{id: "orders", label: "Orders", patch: "?page=orders"},
          %{id: "reports", label: "Reports", patch: "?page=reports"}
        ]
      },
      %{
        id: "stock",
        label: "Store room",
        icon: "package",
        children: [
          %{id: "products", label: "Products", patch: "?page=products"},
          %{id: "suppliers", label: "Suppliers", patch: "?page=suppliers"}
        ]
      },
      %{
        id: "messages",
        label: "Messages",
        icon: "mail",
        patch: "?page=messages",
        count: 5
      },
      %{
        id: "setup",
        label: "Settings",
        icon: "settings",
        children: [
          %{id: "general", label: "General", patch: "?page=general"},
          %{id: "members", label: "Members", patch: "?page=members"},
          %{id: "billing", label: "Billing", patch: "?page=billing"}
        ]
      }
    ]
  end
end
```

## Installation

```bash
mix moja_ui.add sidebar_topbar
```

## Examples

### While the menu loads

```elixir
defmodule MyAppWeb.SidebarTopbarLoading do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarTopbar
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Skeleton

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "overview")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_topbar
        id={"#{@id}-app"}
        brand="Workspace"
        items={[]}
        secondary={secondary()}
        current={@page}
        user={user()}
        loading
        breadcrumb={[%{label: "Overview"}]}
        shortcut={false}
        cookie={false}
        class="h-full min-h-0 [&>div]:overflow-hidden [&_[data-slot=sidebar-inset]]:overflow-auto"
        sidebar_class="absolute h-[calc(100%-var(--header-height))]!"
      >
        <:account_menu>
          <.dropdown_menu_item patch="?page=settings">
            <.icon name="settings" />Settings
          </.dropdown_menu_item>
          <.dropdown_menu_item>
            <.icon name="log-out" />Sign out
          </.dropdown_menu_item>
        </:account_menu>
        <div aria-hidden="true" class="grid gap-6">
          <.skeleton class="h-7 w-40" />
          <div class="grid gap-6 md:grid-cols-3">
            <.skeleton :for={_ <- 1..3} class="h-16" />
          </div>
          <.skeleton class="h-64" />
        </div>
      </.sidebar_topbar>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp secondary do
    [
      %{
        id: "support",
        label: "Help",
        icon: "life-buoy",
        patch: "?page=support"
      },
      %{
        id: "feedback",
        label: "Send feedback",
        icon: "send",
        patch: "?page=feedback"
      }
    ]
  end
end
```

## About

A block. The bar stays while the page scrolls and holds the sidebar's button,
the brand, the path, a search and your buttons. The menu is that of
`sidebar_submenus`, with `secondary` links at the bottom.

    <.sidebar_topbar id="app" brand="Workspace" items={@items} current={@page}
      search={@q} on_search="search" user={@user}>
      …the page…
    </.sidebar_topbar>

The bar's height is `--header-height` (3.5rem). To place something of your own
under it, use `top-(--header-height)`.

## API Reference

### `<.sidebar_topbar>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | Part ids are derived from it. The sidebar is `<id>-sidebar`. |
| `items` (Required) | `list` | `—` | As on `sidebar_submenus`. |
| `current` | `any` | `nil` | The `id` of the item of the page being shown. |
| `secondary` | `list` | `[]` | Links at the bottom: `%{id: …, label: …, icon: …}` with `navigate`, `patch` or `href`. |
| `search` | `string` | `nil` | What is typed in the search. `nil` draws no search. |
| `on_search` | `any` | `nil` | The search's `phx-change`. Sends `q`. |
| `search_label` | `string` | `nil` | The search's name. Defaults to "Search". |
| `loading` | `boolean` | `false` | Placeholders in place of the menu. |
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
