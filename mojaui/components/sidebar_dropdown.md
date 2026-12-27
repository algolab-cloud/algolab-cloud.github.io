# Sidebar Dropdown

An app's page with a short sidebar whose sections open as menus beside it.

```elixir
defmodule MyAppWeb.SidebarDropdownBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarDropdown
  import MyAppWeb.Components.UI.Button

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "first")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_dropdown
        id={"#{@id}-app"}
        brand="Handbook"
        brand_note="For the whole team"
        brand_icon="scroll-text"
        items={items()}
        current={@page}
        class="h-full min-h-0 [&>main]:overflow-auto"
        sidebar_class="absolute h-full"
      >
        <:note>
          <div class="grid gap-2 rounded-lg border bg-background p-3 text-sm">
            <p class="font-medium">What is new</p>
            <p class="text-xs text-muted-foreground">
              Get one short email a month.
            </p>
            <.button size="sm" class="max-md:h-10">Sign me up</.button>
          </div>
        </:note>
        <article class="max-w-prose space-y-4 text-sm leading-relaxed">
          <h1 class="text-xl font-semibold tracking-tight">First steps</h1>
          <p class="text-muted-foreground">
            Three things to do on your first day, in about ten minutes.
          </p>
          <h2 class="pt-2 font-medium">Add what you sell</h2>
          <p>
            Give each product a name and a price. You can add pictures later.
          </p>
          <h2 class="pt-2 font-medium">Invite the people you work with</h2>
          <p>
            Each person gets a sign-in of their own, so you always know who did what.
          </p>
          <h2 class="pt-2 font-medium">Make a first order</h2>
          <p>Try it with a small one. A test order can be deleted.</p>
        </article>
      </.sidebar_dropdown>
    </div>
    """
  end

  defp items do
    [
      %{
        id: "start",
        label: "Getting started",
        icon: "folder",
        children: [
          %{id: "install", label: "Installation", patch: "?page=install"},
          %{id: "first", label: "First steps", patch: "?page=first"},
          %{id: "import", label: "Import data", patch: "?page=import"}
        ]
      },
      %{
        id: "sales",
        label: "Sales",
        icon: "shopping-cart",
        children: [
          %{id: "new_order", label: "New order", patch: "?page=new_order"},
          %{id: "returns", label: "Returns", patch: "?page=returns"},
          %{id: "delivery", label: "Delivery", patch: "?page=delivery"}
        ]
      },
      %{
        id: "money",
        label: "Payments",
        icon: "credit-card",
        children: [
          %{id: "cash", label: "Cash", patch: "?page=cash"},
          %{id: "phone_pay", label: "By phone", patch: "?page=phone_pay"},
          %{id: "refunds", label: "Refunds", patch: "?page=refunds"}
        ]
      },
      %{
        id: "people",
        label: "People",
        icon: "users",
        children: [
          %{id: "roles", label: "Roles", patch: "?page=roles"},
          %{id: "invites", label: "Invitations", patch: "?page=invites"}
        ]
      },
      %{id: "help", label: "Help", icon: "life-buoy", patch: "?page=help"}
    ]
  end
end
```

## Installation

```bash
mix moja_ui.add sidebar_dropdown
```

## Examples

### While the menu loads

```elixir
defmodule MyAppWeb.SidebarDropdownLoading do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarDropdown

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "first")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_dropdown
        id={"#{@id}-app"}
        brand="Handbook"
        brand_note="For the whole team"
        brand_icon="scroll-text"
        items={[]}
        current={@page}
        loading
        shortcut={false}
        cookie={false}
        class="h-full min-h-0 [&>main]:overflow-auto"
        sidebar_class="absolute h-full"
      >
        <article class="max-w-prose space-y-4 text-sm leading-relaxed">
          <h1 class="text-xl font-semibold tracking-tight">First steps</h1>
          <p class="text-muted-foreground">
            Three things to do on your first day, in about ten minutes.
          </p>
          <h2 class="pt-2 font-medium">Add what you sell</h2>
          <p>
            Give each product a name and a price. You can add pictures later.
          </p>
          <h2 class="pt-2 font-medium">Invite the people you work with</h2>
          <p>
            Each person gets a sign-in of their own, so you always know who did what.
          </p>
          <h2 class="pt-2 font-medium">Make a first order</h2>
          <p>Try it with a small one. A test order can be deleted.</p>
        </article>
      </.sidebar_dropdown>
    </div>
    """
  end
end
```

## About

A block. The frame is `sidebar_simple`'s. Each item with `children` is one
row that opens its pages in a `dropdown_menu`: beside the sidebar, or from
below on a phone. The sidebar stays short however many pages there are.

    <.sidebar_dropdown id="app" brand="Handbook" items={@items} current={@page}>
      <:note>…a small card at the bottom…</:note>
      …the page…
    </.sidebar_dropdown>

The items are as on `sidebar_submenus`. The row of the current page is
marked, and in its menu the page has a tick.

## API Reference

### `<.sidebar_dropdown>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | Part ids are derived from it. The sidebar is `<id>-sidebar`. |
| `items` (Required) | `list` | `—` | `%{id: …, label: …, icon: …}` maps with `navigate`, `patch` or `href`, or with `children`: a list of the same. |
| `current` | `any` | `nil` | The `id` of the item of the page being shown. |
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
| `note` |  | A small card at the bottom of the sidebar. `:let` gives the sidebar's `%{mobile, suffix}`. |

## Keyboard

Pattern: none

| Key | Action |
| --- | --- |
| `Ctrl + B`, `⌘ + B` | Collapses or expands the sidebar; on a phone, opens or closes the sheet |
| `Tab` | Moves through the trigger, the breadcrumb, the sidebar's links and the account button |
| `Enter`, `Space` | On the account button, opens its menu |
| `Escape` | Closes the account menu, or the sheet on a phone |
