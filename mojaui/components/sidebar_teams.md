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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"net/url"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSidebarTeamsBasic() Example { return &sidebarTeamsMain{team: "north", page: "overview"} }

type sidebarTeamsMain struct {
	team      string
	page      string
	collapsed bool
}

func (s *sidebarTeamsMain) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "overview"
	}
}

func (s *sidebarTeamsMain) handle(e *Event) {
	if e.Name == "team" {
		s.team = e.get("value")
	}
}

templ (s *sidebarTeamsMain) view() {
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarTeams(ui.SidebarTeamsProps{
			ID:           "example-app",
			Items:        sidebarTeamsItems(ctx),
			ItemsTitle:   "Workspace",
			Current:      s.page,
			User:         sidebarTeamsUser(ctx),
			Teams:        sidebarTeamsList(ctx),
			Team:         s.team,
			OnTeam:       moja.Post("team"),
			Projects:     sidebarTeamsProjects(ctx),
			Collapsed:    s.collapsed,
			NoShortcut:   s.collapsed,
			NoCookie:     s.collapsed,
			AccountMenu:  sidebarTeamsAccountMenu(),
			TeamActions:  sidebarTeamsTeamActions(),
			ProjectMenu:  sidebarTeamsProjectMenu,
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		}) {
			<h1 class="text-xl font-semibold tracking-tight">Overview</h1>
			@ui.StatBand(ui.StatBandProps{Cols: 3}) {
				@ui.Stat(ui.StatProps{Label: "Orders today", Value: 48, Delta: "12%", DeltaDir: "up"})
				@ui.Stat(ui.StatProps{Label: "Waiting", Value: 7, Delta: "3%", DeltaDir: "down", DeltaGood: "down"})
				@ui.Stat(ui.StatProps{Label: "Sales", Prefix: "TZS", Value: "1,284,000"})
			}
			<section class="space-y-1">
				<div class="flex items-center justify-between gap-4">
					<h2 class="text-sm font-medium">Recent</h2>
					@ui.Button(ui.ButtonProps{Variant: "ghost", Size: "sm", Class: "max-sm:h-10", Patch: "?page=orders"}) {
						See all
					}
				</div>
				@ui.DataList(ui.DataListProps{ID: "example-recent", Unframed: true}) {
					@ui.DataListItem(ui.DataListItemProps{Class: "px-0", Title: "Asha K.", Value: "42,000", Sub: "Paid by phone, 10:42"})
					@ui.DataListItem(ui.DataListItemProps{Class: "px-0", Title: "Neema J.", Value: "96,000", Sub: "Paid in cash, 10:05"})
					@ui.DataListItem(ui.DataListItemProps{Class: "px-0", Title: "Juma R.", Value: "27,000", Sub: "Waiting for payment"})
					@ui.DataListItem(ui.DataListItemProps{Class: "px-0", Title: "Rehema S.", Value: "64,500", Sub: "Paid in cash, 09:20"})
				}
			</section>
		}
	</div>
}

func sidebarTeamsUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

func sidebarTeamsList(ctx context.Context) []ui.SidebarTeam {
	return []ui.SidebarTeam{
		{ID: "north", Name: "North shop", Note: "8 people", Icon: "building-2"},
		{ID: "south", Name: "South shop", Note: "3 people", Icon: "shopping-cart"},
		{ID: "home", Name: "Personal", Note: "Only you", Icon: "user"},
	}
}

func sidebarTeamsProjects(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{ID: "shop", Label: "Main shop", Icon: "shopping-cart", Patch: "?page=shop"},
		{ID: "site", Label: "Website", Icon: "globe", Patch: "?page=site"},
		{ID: "office", Label: "Office move", Icon: "building-2", Patch: "?page=office"},
	}
}

func sidebarTeamsItems(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{
			ID:    "work",
			Label: "Work",
			Icon:  "layout-dashboard",
			Children: []ui.SidebarNavItem{
				{ID: "overview", Label: "Overview", Patch: "?page=overview"},
				{ID: "orders", Label: "Orders", Patch: "?page=orders"},
				{ID: "reports", Label: "Reports", Patch: "?page=reports"},
			},
		},
		{
			ID:    "stock",
			Label: "Store room",
			Icon:  "package",
			Children: []ui.SidebarNavItem{
				{ID: "products", Label: "Products", Patch: "?page=products"},
				{ID: "suppliers", Label: "Suppliers", Patch: "?page=suppliers"},
			},
		},
		{ID: "messages", Label: "Messages", Icon: "mail", Patch: "?page=messages", Count: "5"},
		{
			ID:    "setup",
			Label: "Settings",
			Icon:  "settings",
			Children: []ui.SidebarNavItem{
				{ID: "general", Label: "General", Patch: "?page=general"},
				{ID: "members", Label: "Members", Patch: "?page=members"},
				{ID: "billing", Label: "Billing", Patch: "?page=billing"},
			},
		},
	}
}

templ sidebarTeamsAccountMenu() {
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Patch: "?page=settings"}) {
		@ui.Icon(ui.IconProps{Name: "settings"})
		Settings
	}
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
		@ui.Icon(ui.IconProps{Name: "log-out"})
		Sign out
	}
}

templ sidebarTeamsTeamActions() {
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
		@ui.Icon(ui.IconProps{Name: "plus"})
		Add a team
	}
}

templ sidebarTeamsProjectMenu(_ ui.SidebarNavItem) {
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
		@ui.Icon(ui.IconProps{Name: "folder"})
		Open
	}
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
		@ui.Icon(ui.IconProps{Name: "archive"})
		Archive
	}
}
```

## Installation

```bash
mix moja_ui.add sidebar_teams
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"net/url"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSidebarTeamsRail() Example {
	return &sidebarTeamsMain{team: "north", page: "overview", collapsed: true}
}

type sidebarTeamsMain struct {
	team      string
	page      string
	collapsed bool
}

func (s *sidebarTeamsMain) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "overview"
	}
}

func (s *sidebarTeamsMain) handle(e *Event) {
	if e.Name == "team" {
		s.team = e.get("value")
	}
}

templ (s *sidebarTeamsMain) view() {
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarTeams(ui.SidebarTeamsProps{
			ID:           "example-app",
			Items:        sidebarTeamsItems(ctx),
			ItemsTitle:   "Workspace",
			Current:      s.page,
			User:         sidebarTeamsUser(ctx),
			Teams:        sidebarTeamsList(ctx),
			Team:         s.team,
			OnTeam:       moja.Post("team"),
			Projects:     sidebarTeamsProjects(ctx),
			Collapsed:    s.collapsed,
			NoShortcut:   s.collapsed,
			NoCookie:     s.collapsed,
			AccountMenu:  sidebarTeamsAccountMenu(),
			TeamActions:  sidebarTeamsTeamActions(),
			ProjectMenu:  sidebarTeamsProjectMenu,
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		}) {
			<h1 class="text-xl font-semibold tracking-tight">Overview</h1>
			@ui.StatBand(ui.StatBandProps{Cols: 3}) {
				@ui.Stat(ui.StatProps{Label: "Orders today", Value: 48, Delta: "12%", DeltaDir: "up"})
				@ui.Stat(ui.StatProps{Label: "Waiting", Value: 7, Delta: "3%", DeltaDir: "down", DeltaGood: "down"})
				@ui.Stat(ui.StatProps{Label: "Sales", Prefix: "TZS", Value: "1,284,000"})
			}
			<section class="space-y-1">
				<div class="flex items-center justify-between gap-4">
					<h2 class="text-sm font-medium">Recent</h2>
					@ui.Button(ui.ButtonProps{Variant: "ghost", Size: "sm", Class: "max-sm:h-10", Patch: "?page=orders"}) {
						See all
					}
				</div>
				@ui.DataList(ui.DataListProps{ID: "example-recent", Unframed: true}) {
					@ui.DataListItem(ui.DataListItemProps{Class: "px-0", Title: "Asha K.", Value: "42,000", Sub: "Paid by phone, 10:42"})
					@ui.DataListItem(ui.DataListItemProps{Class: "px-0", Title: "Neema J.", Value: "96,000", Sub: "Paid in cash, 10:05"})
					@ui.DataListItem(ui.DataListItemProps{Class: "px-0", Title: "Juma R.", Value: "27,000", Sub: "Waiting for payment"})
					@ui.DataListItem(ui.DataListItemProps{Class: "px-0", Title: "Rehema S.", Value: "64,500", Sub: "Paid in cash, 09:20"})
				}
			</section>
		}
	</div>
}

func sidebarTeamsUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

func sidebarTeamsList(ctx context.Context) []ui.SidebarTeam {
	return []ui.SidebarTeam{
		{ID: "north", Name: "North shop", Note: "8 people", Icon: "building-2"},
		{ID: "south", Name: "South shop", Note: "3 people", Icon: "shopping-cart"},
		{ID: "home", Name: "Personal", Note: "Only you", Icon: "user"},
	}
}

func sidebarTeamsProjects(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{ID: "shop", Label: "Main shop", Icon: "shopping-cart", Patch: "?page=shop"},
		{ID: "site", Label: "Website", Icon: "globe", Patch: "?page=site"},
		{ID: "office", Label: "Office move", Icon: "building-2", Patch: "?page=office"},
	}
}

func sidebarTeamsItems(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{
			ID:    "work",
			Label: "Work",
			Icon:  "layout-dashboard",
			Children: []ui.SidebarNavItem{
				{ID: "overview", Label: "Overview", Patch: "?page=overview"},
				{ID: "orders", Label: "Orders", Patch: "?page=orders"},
				{ID: "reports", Label: "Reports", Patch: "?page=reports"},
			},
		},
		{
			ID:    "stock",
			Label: "Store room",
			Icon:  "package",
			Children: []ui.SidebarNavItem{
				{ID: "products", Label: "Products", Patch: "?page=products"},
				{ID: "suppliers", Label: "Suppliers", Patch: "?page=suppliers"},
			},
		},
		{ID: "messages", Label: "Messages", Icon: "mail", Patch: "?page=messages", Count: "5"},
		{
			ID:    "setup",
			Label: "Settings",
			Icon:  "settings",
			Children: []ui.SidebarNavItem{
				{ID: "general", Label: "General", Patch: "?page=general"},
				{ID: "members", Label: "Members", Patch: "?page=members"},
				{ID: "billing", Label: "Billing", Patch: "?page=billing"},
			},
		},
	}
}

templ sidebarTeamsAccountMenu() {
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Patch: "?page=settings"}) {
		@ui.Icon(ui.IconProps{Name: "settings"})
		Settings
	}
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
		@ui.Icon(ui.IconProps{Name: "log-out"})
		Sign out
	}
}

templ sidebarTeamsTeamActions() {
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
		@ui.Icon(ui.IconProps{Name: "plus"})
		Add a team
	}
}

templ sidebarTeamsProjectMenu(_ ui.SidebarNavItem) {
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
		@ui.Icon(ui.IconProps{Name: "folder"})
		Open
	}
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
		@ui.Icon(ui.IconProps{Name: "archive"})
		Archive
	}
}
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"net/url"

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSidebarTeamsEmpty() Example { return &sidebarTeamsEmpty{page: "overview"} }

type sidebarTeamsEmpty struct{ page string }

func (s *sidebarTeamsEmpty) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "overview"
	}
}

templ (s *sidebarTeamsEmpty) view() {
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarTeams(ui.SidebarTeamsProps{
			ID:         "example-app",
			Items:      sidebarTeamsItems(ctx),
			ItemsTitle: "Workspace",
			Current:    s.page,
			User:       sidebarTeamsUser(ctx),
			Teams: []ui.SidebarTeam{
				{ID: "north", Name: "North shop", Note: "8 people"},
			},
			Projects:     []ui.SidebarNavItem{},
			NoShortcut:   true,
			NoCookie:     true,
			AccountMenu:  sidebarTeamsAccountMenu(),
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		}) {
			@ui.Empty(ui.EmptyProps{Class: "m-auto"}) {
				@ui.EmptyHeader(ui.PartProps{}) {
					@ui.EmptyMedia(ui.EmptyMediaProps{Variant: "icon"}) {
						@ui.Icon(ui.IconProps{Name: "folder"})
					}
					@ui.EmptyTitle(ui.PartProps{}) {
						No projects yet
					}
					@ui.EmptyDescription(ui.PartProps{}) {
						A project keeps orders, notes and people together.
					}
				}
				@ui.EmptyContent(ui.PartProps{}) {
					@ui.Button(ui.ButtonProps{Size: "sm"}) {
						Add a project
					}
				}
			}
		}
	</div>
}

func sidebarTeamsUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

func sidebarTeamsItems(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{
			ID:    "work",
			Label: "Work",
			Icon:  "layout-dashboard",
			Children: []ui.SidebarNavItem{
				{ID: "overview", Label: "Overview", Patch: "?page=overview"},
				{ID: "orders", Label: "Orders", Patch: "?page=orders"},
				{ID: "reports", Label: "Reports", Patch: "?page=reports"},
			},
		},
		{
			ID:    "stock",
			Label: "Store room",
			Icon:  "package",
			Children: []ui.SidebarNavItem{
				{ID: "products", Label: "Products", Patch: "?page=products"},
				{ID: "suppliers", Label: "Suppliers", Patch: "?page=suppliers"},
			},
		},
		{ID: "messages", Label: "Messages", Icon: "mail", Patch: "?page=messages", Count: "5"},
		{
			ID:    "setup",
			Label: "Settings",
			Icon:  "settings",
			Children: []ui.SidebarNavItem{
				{ID: "general", Label: "General", Patch: "?page=general"},
				{ID: "members", Label: "Members", Patch: "?page=members"},
				{ID: "billing", Label: "Billing", Patch: "?page=billing"},
			},
		},
	}
}

templ sidebarTeamsAccountMenu() {
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Patch: "?page=settings"}) {
		@ui.Icon(ui.IconProps{Name: "settings"})
		Settings
	}
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
		@ui.Icon(ui.IconProps{Name: "log-out"})
		Sign out
	}
}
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

## API Reference (Go)

### `ui.SidebarTeams`

`SidebarTeams(p SidebarTeamsProps)`

SidebarTeams renders a page with a team switcher, collapsible icon rail, submenus, and projects.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | Part ids are derived from it. The sidebar is `<id>-sidebar`. |
| `Teams` | `[]SidebarTeam` | Teams must contain at least one team. |
| `Team` | `string` | The `id` of the team being shown. Defaults to the first. |
| `OnTeam` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Items` | `[]SidebarNavItem` |  |
| `Current` | `string` | The `id` of the item or project being shown. |
| `ItemsTitle` | `string` | ItemsTitle is an optional heading above Items. |
| `Projects` | `[]SidebarNavItem` | Projects shows the projects section when non-nil (an empty non-nil slice shows "Nothing yet"). |
| `ProjectsTitle` | `string` | Defaults to "Projects". |
| `Loading` | `bool` | Placeholders in place of the menu. |
| `Brand` | `string` | The name at the top of the sidebar. |
| `BrandNote` | `string` | A small line under `brand`. |
| `BrandIcon` | `string` | The icon beside `brand`. |
| `User` | `*SidebarUser` |  |
| `Breadcrumb` | `[]PagePathItem` |  |
| `Collapsed` | `bool` |  |
| `OnOpenChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Cookie` | `string` |  |
| `NoCookie` | `bool` |  |
| `Shortcut` | `string` |  |
| `NoShortcut` | `bool` |  |
| `Label` | `string` | The navigation's name. Defaults to "Main menu". |
| `SidebarClass` | `string` | Merged onto the sidebar's container. |
| `AccountMenu` | `templ.Component` |  |
| `Actions` | `templ.Component` | Buttons at the end of the header. |
| `TeamActions` | `templ.Component` |  |
| `ProjectMenu` | `func(SidebarNavItem) templ.Component` |  |
| `Class` | `string` | Merged into the classes of the whole block. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SidebarTeam`

SidebarTeam is one team entry in the SidebarTeams switcher.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Name` | `string` |  |
| `Note` | `string` |  |
| `Icon` | `string` |  |

### `ui.SidebarNavItem`

SidebarNavItem is one item in a sidebar navigation menu.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Label` | `string` |  |
| `Icon` | `string` |  |
| `Href` | `string` | Where it leads. |
| `Patch` | `string` |  |
| `Count` | `string` |  |
| `Open` | `bool` |  |
| `Children` | `[]SidebarNavItem` |  |

### `ui.SidebarUser`

SidebarUser is the signed-in person shown in the account menu.

| Field | Type | Description |
| --- | --- | --- |
| `Name` | `string` |  |
| `Email` | `string` |  |

### `ui.PagePathItem`

PagePathItem is one level in the header breadcrumb path.

| Field | Type | Description |
| --- | --- | --- |
| `Label` | `string` |  |
| `Href` | `string` | Where it leads. |
| `Patch` | `string` |  |

## Keyboard

Pattern: none

| Key | Action |
| --- | --- |
| `Ctrl + B`, `⌘ + B` | Collapses or expands the sidebar; on a phone, opens or closes the sheet |
| `Tab` | Moves through the trigger, the breadcrumb, the sidebar's links and the account button |
| `Enter`, `Space` | On the account button, opens its menu |
| `Escape` | Closes the account menu, or the sheet on a phone |
