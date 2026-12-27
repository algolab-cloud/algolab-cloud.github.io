# Sidebar Raised

An app's page raised as a sheet of paper on the sidebar's ground, with help at the bottom.

```elixir
defmodule MyAppWeb.SidebarRaisedBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarRaised
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.DataList
  import MyAppWeb.Components.UI.Stat
  import MyAppWeb.Components.UI.Button

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "overview")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_raised
        id={"#{@id}-app"}
        brand="Workspace"
        brand_note="Main branch"
        groups={groups()}
        secondary={secondary()}
        current={@page}
        user={user()}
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
      </.sidebar_raised>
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

  defp groups do
    [
      %{
        id: "work",
        label: "Work",
        items: [
          %{
            id: "overview",
            label: "Overview",
            icon: "layout-dashboard",
            patch: "?page=overview"
          },
          %{
            id: "orders",
            label: "Orders",
            icon: "list-checks",
            patch: "?page=orders",
            count: 3
          },
          %{
            id: "stock",
            label: "Store room",
            icon: "package",
            children: [
              %{id: "products", label: "Products", patch: "?page=products"},
              %{
                id: "suppliers",
                label: "Suppliers",
                patch: "?page=suppliers"
              }
            ]
          },
          %{
            id: "customers",
            label: "Customers",
            icon: "users",
            patch: "?page=customers"
          }
        ]
      },
      %{
        id: "talk",
        label: "Talk",
        items: [
          %{
            id: "calls",
            label: "Calls",
            icon: "phone",
            patch: "?page=calls"
          },
          %{
            id: "messages",
            label: "Messages",
            icon: "mail",
            patch: "?page=messages",
            count: 5
          }
        ]
      }
    ]
  end
end
```

## Installation

```bash
mix moja_ui.add sidebar_raised
```

## Examples

### While the menu loads

```elixir
defmodule MyAppWeb.SidebarRaisedLoading do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarRaised
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Skeleton

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "overview")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_raised
        id={"#{@id}-app"}
        brand="Workspace"
        brand_note="Main branch"
        groups={[]}
        secondary={secondary()}
        current={@page}
        user={user()}
        loading
        breadcrumb={[%{label: "Overview"}]}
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
        <div aria-hidden="true" class="grid gap-6">
          <.skeleton class="h-7 w-40" />
          <div class="grid gap-6 md:grid-cols-3">
            <.skeleton :for={_ <- 1..3} class="h-16" />
          </div>
          <.skeleton class="h-64" />
        </div>
      </.sidebar_raised>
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

A block. The frame is `sidebar_simple`'s with the sidebar's `inset` look: the
sidebar and the ground round the page are one colour, and the page lies on
it with round corners. Items stand in groups with a heading, may have a
second level, and `secondary` holds the small links at the bottom.

    <.sidebar_raised id="app" brand="Workspace" groups={@groups} secondary={@help}
      current={@page} user={@user}>
      …the page…
    </.sidebar_raised>

A group is `%{id: "work", label: "Work", items: [...]}`, with items as on
`sidebar_submenus`; `label` may be left out.

## API Reference

### `<.sidebar_raised>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | Part ids are derived from it. The sidebar is `<id>-sidebar`. |
| `groups` (Required) | `list` | `—` | `%{id: …, label: …, items: […]}` maps. The items are as on `sidebar_submenus`. |
| `current` | `any` | `nil` | The `id` of the item of the page being shown. |
| `secondary` | `list` | `[]` | Small links at the bottom: `%{id: …, label: …, icon: …}` with `navigate`, `patch` or `href`. |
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
