# Sidebar Simple

An app's page with a sidebar, a header with a breadcrumb and an account menu.

```elixir
defmodule MyAppWeb.SidebarSimpleBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarSimple
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "overview")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_simple
        id={"#{@id}-app"}
        current={@page}
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        items={items()}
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
      </.sidebar_simple>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp items do
    [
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
        id: "customers",
        label: "Customers",
        icon: "users",
        patch: "?page=customers"
      },
      %{
        id: "messages",
        label: "Messages",
        icon: "mail",
        patch: "?page=messages",
        count: 5
      },
      %{
        id: "reports",
        label: "Reports",
        icon: "scroll-text",
        patch: "?page=reports"
      }
    ]
  end
end
```

## Installation

```bash
mix moja_ui.add sidebar_simple
```

## Examples

### A path and buttons in the header

```elixir
defmodule MyAppWeb.SidebarSimpleHeader do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarSimple
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Button

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "orders")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_simple
        id={"#{@id}-app"}
        current={@page}
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        items={items()}
        breadcrumb={[
          %{label: "Workspace", patch: "?page=overview"},
          %{label: "Orders", patch: "?page=orders"},
          %{label: "Order 1042"}
        ]}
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
        <:actions>
          <.button size="sm"><.icon name="plus" />New order</.button>
        </:actions>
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
      </.sidebar_simple>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp items do
    [
      %{
        id: "orders",
        label: "Orders",
        icon: "list-checks",
        patch: "?page=orders",
        count: 3
      },
      %{
        id: "overview",
        label: "Overview",
        icon: "layout-dashboard",
        patch: "?page=overview"
      },
      %{
        id: "customers",
        label: "Customers",
        icon: "users",
        patch: "?page=customers"
      }
    ]
  end
end
```

### Only the links

```elixir
defmodule MyAppWeb.SidebarSimplePlain do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarSimple

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "overview")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_simple
        id={"#{@id}-app"}
        current={@page}
        items={items()}
        shortcut={false}
        cookie={false}
        class="h-full min-h-0 [&>main]:overflow-auto"
        sidebar_class="absolute h-full"
      >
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
      </.sidebar_simple>
    </div>
    """
  end

  defp items do
    [
      %{
        id: "overview",
        label: "Overview",
        icon: "layout-dashboard",
        patch: "?page=overview"
      },
      %{id: "calls", label: "Calls", icon: "phone", patch: "?page=calls"},
      %{id: "team", label: "Team", icon: "contact", patch: "?page=team"},
      %{
        id: "settings",
        label: "Settings",
        icon: "settings",
        patch: "?page=settings"
      }
    ]
  end
end
```

## About

A block. It is made of `sidebar`, `breadcrumb`, `dropdown_menu` and `avatar`.
From 768 px the sidebar sits beside the page and `sidebar_trigger` moves it
off; below that it is a sheet. The host gives the items, the current one and
the person signed in, and answers the links.

    <.sidebar_simple id="app" brand="Workspace" items={@items} current={@page} user={@user}>
      <:account_menu>
        <.dropdown_menu_item href="/sign-out">Sign out</.dropdown_menu_item>
      </:account_menu>
      …the page…
    </.sidebar_simple>

`sidebar_grouped`, `sidebar_icons` and `sidebar_floating` use the same frame,
`sidebar_layout`, and the same menu, `sidebar_nav`.

## API Reference

### `<.sidebar_simple>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | Part ids are derived from it. The sidebar is `<id>-sidebar`. |
| `current` | `any` | `nil` | The `id` of the item of the page being shown. |
| `items` (Required) | `list` | `—` | `%{id: …, label: …, icon: …}` maps with `navigate`, `patch` or `href`, and an optional `count`. |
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
| `page_tag` | `"main" \| "div"` | `"main"` | `div` inside a layout that has a `<main>` already: a page may hold only one. |
| `class` | `any` | `nil` | Merged into the classes of the whole block. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `account_menu` |  | `dropdown_menu_item`s of the account button. |
| `actions` |  | Buttons at the end of the header. |
| `inner_block` (Required) |  | The page. |

### `<.sidebar_layout>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `collapsible` | `"offcanvas" \| "icon"` | `"offcanvas"` |  |
| `variant` | `"sidebar" \| "floating" \| "inset"` | `"sidebar"` |  |
| `rail` | `boolean` | `false` | A strip on the sidebar's edge that toggles it. |
| `landmark` | `boolean` | `true` | `false` when the menu names its own `<nav>`. |
| `width` | `string` | `nil` | The sidebar's width, if not 16rem. |
| `id` (Required) | `string` | `—` | Part ids are derived from it. The sidebar is `<id>-sidebar`. |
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
| `page_tag` | `"main" \| "div"` | `"main"` | `div` inside a layout that has a `<main>` already: a page may hold only one. |
| `class` | `any` | `nil` | Merged into the classes of the whole block. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `account_menu` |  | `dropdown_menu_item`s of the account button. |
| `actions` |  | Buttons at the end of the header. |
| `inner_block` (Required) |  | The page. |
| `beside` |  | What stands after the page, such as a second sidebar. |
| `head` |  | The top of the sidebar, in place of `brand`. `:let` gives the sidebar's `%{mobile, suffix}`. |
| `foot` |  | Above the account button, at the bottom. `:let` gives the sidebar's `%{mobile, suffix}`. |
| `nav` (Required) |  | The menu. `:let` gives the sidebar's `%{mobile, suffix}`. |

### `<.sidebar_brand>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `name` (Required) | `string` | `—` |  |
| `note` | `string` | `nil` |  |
| `icon` | `string` | `"layout-dashboard"` |  |

### `<.page_path>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `items` (Required) | `list` | `—` | As `breadcrumb` of the block. |

### `<.account_menu>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` |  |
| `user` (Required) | `map` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` |  |  |

### `<.sidebar_nav>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` |  |
| `items` (Required) | `list` | `—` |  |
| `current` | `any` | `nil` |  |
| `sb` (Required) | `map` | `—` | What the `sidebar`'s `:let` gives. |
| `tooltips` | `boolean` | `false` | Each item's name beside it on the icon rail. |
| `grouped` | `boolean` | `false` | Inside a group of its own already. |

## Keyboard

Pattern: none

| Key | Action |
| --- | --- |
| `Ctrl + B`, `⌘ + B` | Collapses or expands the sidebar; on a phone, opens or closes the sheet |
| `Tab` | Moves through the trigger, the breadcrumb, the sidebar's links and the account button |
| `Enter`, `Space` | On the account button, opens its menu |
| `Escape` | Closes the account menu, or the sheet on a phone |
