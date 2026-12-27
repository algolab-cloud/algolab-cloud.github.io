# Sidebar Teams

An app's page with a sidebar for several teams: a team switcher, two levels, projects and an account menu.

```elixir
defmodule MyAppWeb.SidebarTeamsBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarTeams
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.DataList
  import MyAppWeb.Components.UI.Stat
  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, team: "north")}

  @impl true
  def handle_event("team", %{"value" => team}, socket), do: {:noreply, assign(socket, team: team)}

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "overview")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_teams
        id={"#{@id}-app"}
        items={items()}
        items_title="Workspace"
        current={@page}
        user={user()}
        teams={teams()}
        team={@team}
        on_team="team"
        target={@myself}
        projects={projects()}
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
        <:team_actions>
          <.dropdown_menu_item>
            <.icon name="plus" />Add a team
          </.dropdown_menu_item>
        </:team_actions>
        <:project_menu>
          <.dropdown_menu_item>
            <.icon name="folder" />Open
          </.dropdown_menu_item>
          <.dropdown_menu_item>
            <.icon name="archive" />Archive
          </.dropdown_menu_item>
        </:project_menu>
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
      </.sidebar_teams>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp teams do
    [
      %{
        id: "north",
        name: "North shop",
        note: "8 people",
        icon: "building-2"
      },
      %{
        id: "south",
        name: "South shop",
        note: "3 people",
        icon: "shopping-cart"
      },
      %{
        id: "home",
        name: "Personal",
        note: "Only you",
        icon: "user"
      }
    ]
  end

  defp projects do
    [
      %{
        id: "shop",
        label: "Main shop",
        icon: "shopping-cart",
        patch: "?page=shop"
      },
      %{id: "site", label: "Website", icon: "globe", patch: "?page=site"},
      %{
        id: "office",
        label: "Office move",
        icon: "building-2",
        patch: "?page=office"
      }
    ]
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
mix moja_ui.add sidebar_teams
```

## Examples

### Folded to icons

```elixir
defmodule MyAppWeb.SidebarTeamsRail do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarTeams
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.DataList
  import MyAppWeb.Components.UI.Stat
  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, team: "north")}

  @impl true
  def handle_event("team", %{"value" => team}, socket), do: {:noreply, assign(socket, team: team)}

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "overview")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_teams
        id={"#{@id}-app"}
        items={items()}
        items_title="Workspace"
        current={@page}
        user={user()}
        teams={teams()}
        team={@team}
        on_team="team"
        target={@myself}
        projects={projects()}
        open={false}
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
        <:team_actions>
          <.dropdown_menu_item>
            <.icon name="plus" />Add a team
          </.dropdown_menu_item>
        </:team_actions>
        <:project_menu>
          <.dropdown_menu_item>
            <.icon name="folder" />Open
          </.dropdown_menu_item>
          <.dropdown_menu_item>
            <.icon name="archive" />Archive
          </.dropdown_menu_item>
        </:project_menu>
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
      </.sidebar_teams>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp teams do
    [
      %{
        id: "north",
        name: "North shop",
        note: "8 people",
        icon: "building-2"
      },
      %{
        id: "south",
        name: "South shop",
        note: "3 people",
        icon: "shopping-cart"
      },
      %{
        id: "home",
        name: "Personal",
        note: "Only you",
        icon: "user"
      }
    ]
  end

  defp projects do
    [
      %{
        id: "shop",
        label: "Main shop",
        icon: "shopping-cart",
        patch: "?page=shop"
      },
      %{id: "site", label: "Website", icon: "globe", patch: "?page=site"},
      %{
        id: "office",
        label: "Office move",
        icon: "building-2",
        patch: "?page=office"
      }
    ]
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

### One team, no projects

```elixir
defmodule MyAppWeb.SidebarTeamsEmpty do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarTeams
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Empty

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "overview")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_teams
        id={"#{@id}-app"}
        items={items()}
        items_title="Workspace"
        current={@page}
        user={user()}
        teams={[
          %{
            id: "north",
            name: "North shop",
            note: "8 people"
          }
        ]}
        projects={[]}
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

        <.empty class="m-auto">
          <.empty_header>
            <.empty_media variant="icon"><.icon name="folder" /></.empty_media>
            <.empty_title>No projects yet</.empty_title>
            <.empty_description>
              A project keeps orders, notes and people together.
            </.empty_description>
          </.empty_header>
          <.empty_content>
            <.button size="sm">Add a project</.button>
          </.empty_content>
        </.empty>
      </.sidebar_teams>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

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

## About

A block. The frame is `sidebar_simple`'s and the menu `sidebar_submenus`'s. It
folds to a rail of icons, where the switcher shows the team's mark and a
submenu opens beside its icon.

    <.sidebar_teams id="app" teams={@teams} team={@team} on_team="team"
      items={@items} current={@page} projects={@projects} user={@user}>
      <:project_menu :let={project}>
        <.dropdown_menu_item on_select="archive" value={project.id}>Archive</.dropdown_menu_item>
      </:project_menu>
      …the page…
    </.sidebar_teams>

A team is `%{id: …, name: …, note: …, icon: …}`. `on_team` sends the
chosen one's id as `value`; the host changes `team` and what it shows. With
one team there is nothing to switch, and its name stands there alone.

## API Reference

### `<.sidebar_teams>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | Part ids are derived from it. The sidebar is `<id>-sidebar`. |
| `teams` (Required) | `list` | `—` | `%{id: …, name: …}` maps, with an optional `note` and `icon`. |
| `team` | `any` | `nil` | The `id` of the team being shown. Defaults to the first. |
| `on_team` | `any` | `nil` | Sends the chosen team's id as `value`. |
| `items` (Required) | `list` | `—` | As on `sidebar_submenus`. Give each an `icon`: on the rail it is all there is. |
| `current` | `any` | `nil` | The `id` of the item or project being shown. |
| `items_title` | `string` | `nil` | A small heading over the items. |
| `projects` | `list` | `nil` | `%{id: …, label: …, icon: …}` maps with `navigate`, `patch` or `href`. `[]` says there are none. |
| `projects_title` | `string` | `nil` | Defaults to "Projects". |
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
| `team_actions` |  | `dropdown_menu_item`s under the teams, such as "Add a team". |
| `project_menu` |  | `dropdown_menu_item`s of a project's menu. `:let` gives the project. |

## Keyboard

Pattern: none

| Key | Action |
| --- | --- |
| `Ctrl + B`, `⌘ + B` | Collapses or expands the sidebar; on a phone, opens or closes the sheet |
| `Tab` | Moves through the trigger, the breadcrumb, the sidebar's links and the account button |
| `Enter`, `Space` | On the account button, opens its menu |
| `Escape` | Closes the account menu, or the sheet on a phone |
