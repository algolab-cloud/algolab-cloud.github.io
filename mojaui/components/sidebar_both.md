# Sidebar Both

An app's page between a menu of pages and a day planner: a calendar and what is on that day.

```elixir
defmodule MyAppWeb.SidebarBothBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarBoth
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, day: "2026-10-16")}

  @impl true
  def handle_event("day", %{"value" => day}, socket), do: {:noreply, assign(socket, day: day)}

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "plan")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_both
        id={"#{@id}-app"}
        brand="Notes"
        brand_icon="file"
        items={items()}
        favourites={favourites()}
        folders={folders()}
        current={@page}
        day={@day}
        events={events(@day)}
        user={user()}
        on_day="day"
        target={@myself}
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
        <article class="max-w-prose space-y-4 text-sm leading-relaxed">
          <h1 class="text-xl font-semibold tracking-tight">
            Plan for October
          </h1>
          <p class="text-muted-foreground">
            Written with the whole team on Monday.
          </p>
          <p>
            The rains are near, so we order umbrellas and boots early this year.
          </p>
          <ul class="list-disc space-y-1 ps-5">
            <li>Count the stock before the 10th.</li>
            <li>Ask three suppliers for a price.</li>
            <li>Paint the front of the shop.</li>
          </ul>
        </article>
      </.sidebar_both>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  # An example only: a host reads the day's events here.
  defp events("2026-10-16") do
    [
      %{
        time: "09:30",
        title: "Stock count",
        note: "Main store"
      },
      %{time: "12:00", title: "Lunch with a supplier"},
      %{
        time: "15:15",
        title: "Delivery",
        note: "Two boxes of boots"
      }
    ]
  end

  defp events(_day), do: []

  defp items do
    [
      %{id: "today", label: "Today", icon: "house", patch: "?page=today"},
      %{
        id: "inbox",
        label: "Inbox",
        icon: "inbox",
        patch: "?page=inbox",
        count: 4
      },
      %{
        id: "assistant",
        label: "Assistant",
        icon: "sparkles",
        patch: "?page=assistant"
      }
    ]
  end

  defp favourites do
    [
      %{
        id: "plan",
        label: "Plan for October",
        icon: "file",
        patch: "?page=plan"
      },
      %{
        id: "prices",
        label: "Price list",
        icon: "file",
        patch: "?page=prices"
      },
      %{
        id: "contacts",
        label: "Suppliers",
        icon: "contact",
        patch: "?page=contacts"
      }
    ]
  end

  defp folders do
    [
      %{
        id: "team",
        label: "Team",
        icon: "folder",
        children: [
          %{id: "rota", label: "Rota", patch: "?page=rota"},
          %{id: "meetings", label: "Meetings", patch: "?page=meetings"}
        ]
      },
      %{
        id: "shop",
        label: "Main shop",
        icon: "folder",
        children: [
          %{id: "repairs", label: "Repairs", patch: "?page=repairs"},
          %{id: "window", label: "The window", patch: "?page=window"}
        ]
      }
    ]
  end
end
```

## Installation

```bash
mix moja_ui.add sidebar_both
```

## Examples

### A day with nothing on it

```elixir
defmodule MyAppWeb.SidebarBothEmpty do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarBoth
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, day: "2026-10-16")}

  @impl true
  def handle_event("day", %{"value" => day}, socket), do: {:noreply, assign(socket, day: day)}

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "plan")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_both
        id={"#{@id}-app"}
        brand="Notes"
        brand_icon="file"
        items={items()}
        favourites={favourites()}
        folders={folders()}
        current={@page}
        day={@day}
        events={[]}
        user={user()}
        on_day="day"
        target={@myself}
        shortcut={false}
        cookie={false}
        planner_cookie={false}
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
        <article class="max-w-prose space-y-4 text-sm leading-relaxed">
          <h1 class="text-xl font-semibold tracking-tight">
            Plan for October
          </h1>
          <p class="text-muted-foreground">
            Written with the whole team on Monday.
          </p>
          <p>
            The rains are near, so we order umbrellas and boots early this year.
          </p>
          <ul class="list-disc space-y-1 ps-5">
            <li>Count the stock before the 10th.</li>
            <li>Ask three suppliers for a price.</li>
            <li>Paint the front of the shop.</li>
          </ul>
        </article>
      </.sidebar_both>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp items do
    [
      %{id: "today", label: "Today", icon: "house", patch: "?page=today"},
      %{
        id: "inbox",
        label: "Inbox",
        icon: "inbox",
        patch: "?page=inbox",
        count: 4
      },
      %{
        id: "assistant",
        label: "Assistant",
        icon: "sparkles",
        patch: "?page=assistant"
      }
    ]
  end

  defp favourites do
    [
      %{
        id: "plan",
        label: "Plan for October",
        icon: "file",
        patch: "?page=plan"
      },
      %{
        id: "prices",
        label: "Price list",
        icon: "file",
        patch: "?page=prices"
      },
      %{
        id: "contacts",
        label: "Suppliers",
        icon: "contact",
        patch: "?page=contacts"
      }
    ]
  end

  defp folders do
    [
      %{
        id: "team",
        label: "Team",
        icon: "folder",
        children: [
          %{id: "rota", label: "Rota", patch: "?page=rota"},
          %{id: "meetings", label: "Meetings", patch: "?page=meetings"}
        ]
      },
      %{
        id: "shop",
        label: "Main shop",
        icon: "folder",
        children: [
          %{id: "repairs", label: "Repairs", patch: "?page=repairs"},
          %{id: "window", label: "The window", patch: "?page=window"}
        ]
      }
    ]
  end
end
```

### While both sides load

```elixir
defmodule MyAppWeb.SidebarBothLoading do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarBoth
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Skeleton

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, day: "2026-10-16")}

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "plan")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_both
        id={"#{@id}-app"}
        brand="Notes"
        brand_icon="file"
        items={[]}
        current={@page}
        day={@day}
        events={[]}
        user={user()}
        loading
        breadcrumb={[%{label: "Notes"}]}
        shortcut={false}
        cookie={false}
        planner_cookie={false}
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
      </.sidebar_both>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}
end
```

## About

A block. The frame is `sidebar_simple`'s. At the start side stand the main
links, the favourites and the folders of pages; at the end side a second
sidebar holds a small `calendar` and the chosen day's events. Each has its own
button and state, and on a phone each is a sheet of its own.

    <.sidebar_both id="app" brand="Notes" items={@items} favourites={@favourites}
      folders={@folders} current={@page} day={@day} on_day="day" events={@events}>
      …the page…
    </.sidebar_both>

An event is `%{time: "09:30", title: "Stock count", note: "Main store"}`. `on_day` sends
the day as `value`; the host changes `day` and `events`.

## API Reference

### `<.sidebar_both>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | Part ids are derived from it. The sidebar is `<id>-sidebar`. |
| `items` (Required) | `list` | `—` | `%{id: …, label: …, icon: …}` maps with `navigate`, `patch` or `href`, and an optional `count`. |
| `current` | `any` | `nil` | The `id` of the item of the page being shown. |
| `favourites` | `list` | `[]` | Items under a heading of their own. |
| `favourites_title` | `string` | `nil` | Defaults to "Favourites". |
| `folders` | `list` | `[]` | Items with `children`, as on `sidebar_submenus`. |
| `folders_title` | `string` | `nil` | Defaults to "Folders". |
| `day` (Required) | `any` | `—` | The chosen day: a `Date` or `"2026-10-16"`. |
| `on_day` | `any` | `nil` | As `on_change` of `calendar`; sends `value`. |
| `events` | `list` | `[]` | `%{time: …, title: …}` maps, with an optional `note`. |
| `planner_title` | `string` | `nil` | The second sidebar's name. Defaults to "Planner". |
| `planner_open` | `boolean` | `true` | The second sidebar, expanded or not. |
| `on_planner_open_change` | `any` | `nil` | As `on_open_change`, for the second sidebar. |
| `planner_cookie` | `any` | `"sidebar_planner_state"` | Its cookie; `false` keeps none. |
| `loading` | `boolean` | `false` | Placeholders in both sidebars. |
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
| `planner_foot` |  | Under the day's events, such as a button to add one. `:let` gives `%{mobile, suffix}`. |

## Keyboard

Pattern: none

| Key | Action |
| --- | --- |
| `Ctrl + B`, `⌘ + B` | Collapses or expands the sidebar; on a phone, opens or closes the sheet |
| `Tab` | Moves through the trigger, the breadcrumb, the sidebar's links and the account button |
| `Enter`, `Space` | On the account button, opens its menu |
| `Escape` | Closes the account menu, or the sheet on a phone |
