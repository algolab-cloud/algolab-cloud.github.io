# Sidebar Teams

Ukurasa wa programu wenye menyu ya pembeni ya timu kadhaa: kibadilishi cha timu, ngazi mbili, miradi na menyu ya akaunti.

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

## Usakinishaji

```bash
mix moja_ui.add sidebar_teams
```

## Mifano

### Imekunjwa kuwa aikoni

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

### Timu moja, bila miradi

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

## Kuhusu

Sehemu tayari. Fremu ni ya `sidebar_simple` na menyu ni ya `sidebar_submenus`. Inakunjwa kuwa safu ya aikoni, ambako kibadilishi kinaonyesha alama ya timu na menyu ndogo inafunguka kando ya aikoni yake.

Timu ni `%{id: …, name: …, note: …, icon: …}`. `on_team` hutuma id ya iliyochaguliwa kama `value`; mfumo wako unabadilisha `team` na unachoonyesha. Kwa timu moja hakuna cha kubadilisha, na jina lake linakaa peke yake.

## Marejeo ya API

### `<.sidebar_teams>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya sehemu zake vinatokana nayo. Menyu ya pembeni ni `<id>-sidebar`. |
| `teams` (Inahitajika) | `list` | `—` | ramani `%{id: …, name: …}`, na `note` na `icon` za hiari. |
| `team` | `any` | `nil` | `id` ya timu inayoonyeshwa. Chaguo-msingi ni ya kwanza. |
| `on_team` | `any` | `nil` | hutuma id ya timu iliyochaguliwa kama `value`. |
| `items` (Inahitajika) | `list` | `—` | kama kwenye `sidebar_submenus`. Kipe kila kimoja `icon`: kwenye safu ya aikoni ndiyo pekee inayoonekana. |
| `current` | `any` | `nil` | `id` ya kipengele au mradi unaoonyeshwa. |
| `items_title` | `string` | `nil` | kichwa kidogo juu ya vipengele. |
| `projects` | `list` | `nil` | ramani `%{id: …, label: …, icon: …}` zenye `navigate`, `patch` au `href`. `[]` inasema hakuna. |
| `projects_title` | `string` | `nil` | chaguo-msingi ni "Miradi". |
| `loading` | `boolean` | `false` | vishika-nafasi mahali pa menyu. |
| `brand` | `string` | `nil` | jina juu ya menyu ya pembeni. |
| `brand_note` | `string` | `nil` | mstari mdogo chini ya `brand`. |
| `brand_icon` | `string` | `"layout-dashboard"` | aikoni kando ya `brand`. |
| `user` | `map` | `nil` | aliyeingia: `%{name: …, email: …}`. Inaonyesha kitufe cha akaunti. |
| `breadcrumb` | `list` | `nil` | njia kwenye kichwa: ramani `%{label: …}`; ya mwisho ni ukurasa wa sasa. Chaguo-msingi ni kipengele cha sasa. |
| `open` | `boolean` | `true` | imefunguliwa au imekunjwa, kama kwenye `sidebar`. |
| `on_open_change` | `any` | `nil` | kama kwenye `sidebar`. |
| `target` | `any` | `nil` | `phx-target` ya matukio. |
| `cookie` | `any` | `"sidebar_state"` | kama kwenye `sidebar`; `false` haihifadhi. |
| `shortcut` | `any` | `"b"` | kama kwenye `sidebar`; `false` kwa kutokuwa nayo. |
| `label` | `string` | `nil` | jina la urambazaji. Chaguo-msingi ni "Menyu kuu". |
| `sidebar_class` | `any` | `nil` | madarasa ya ziada ya chombo cha menyu ya pembeni. |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele cha juu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `account_menu` |  | `dropdown_menu_item` za kitufe cha akaunti. |
| `actions` |  | vitufe mwishoni mwa kichwa. |
| `inner_block` (Inahitajika) |  | ukurasa. |
| `team_actions` |  | `dropdown_menu_item` chini ya timu, kama "Ongeza timu". |
| `project_menu` |  | `dropdown_menu_item` za menyu ya mradi. `:let` inatoa mradi. |

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Ctrl + B`, `⌘ + B` | Inakunja au kufungua menyu ya pembeni; kwenye simu, inafungua au kufunga paneli |
| `Tab` | Inapita kitufe cha menyu, njia ya ukurasa, viungo vya menyu na kitufe cha akaunti |
| `Enter`, `Space` | Kwenye kitufe cha akaunti, inafungua menyu yake |
| `Escape` | Inafunga menyu ya akaunti, au paneli kwenye simu |
