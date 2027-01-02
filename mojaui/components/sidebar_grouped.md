# Sidebar Grouped

An app's page with a sidebar whose groups open and close, with counts.

```elixir
defmodule MyAppWeb.SidebarGroupedBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarGrouped
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "overview")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_grouped
        id={"#{@id}-app"}
        current={@page}
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        groups={groups()}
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
      </.sidebar_grouped>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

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
      },
      %{
        id: "account",
        label: "Account",
        open: false,
        items: [
          %{
            id: "team",
            label: "Team",
            icon: "contact",
            patch: "?page=team"
          },
          %{
            id: "billing",
            label: "Billing",
            icon: "credit-card",
            patch: "?page=billing"
          },
          %{
            id: "settings",
            label: "Settings",
            icon: "settings",
            patch: "?page=settings"
          }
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
	"slices"

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSidebarGroupedBasic() Example { return &sidebarGroupedBasic{page: "overview"} }

type sidebarGroupedBasic struct{ page string }

func (s *sidebarGroupedBasic) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "overview"
	}
}

templ (s *sidebarGroupedBasic) view() {
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarGrouped(ui.SidebarGroupedProps{
			ID:           "example-app",
			Current:      s.page,
			Brand:        "Workspace",
			BrandNote:    "Main branch",
			User:         sidebarGroupedUser(ctx),
			Groups:       sidebarGroupedGroups(ctx, []string{"account"}),
			AccountMenu:  sidebarGroupedAccountMenu(),
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		}) {
			@sidebarGroupedStats()
			<div aria-hidden="true" class="grid gap-4 md:grid-cols-3">
				for range 3 {
					<div class="aspect-video rounded-xl bg-muted/60"></div>
				}
			</div>
			<div aria-hidden="true" class="h-80 rounded-xl bg-muted/60"></div>
		}
	</div>
}

func sidebarGroupedUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

func sidebarGroupedGroups(ctx context.Context, shut []string) []ui.SidebarNavGroup {
	return []ui.SidebarNavGroup{
		{
			ID:     "work",
			Label:  "Work",
			Closed: slices.Contains(shut, "work"),
			Items: []ui.SidebarNavItem{
				{ID: "overview", Label: "Overview", Icon: "layout-dashboard", Patch: "?page=overview"},
				{ID: "orders", Label: "Orders", Icon: "list-checks", Patch: "?page=orders", Count: "3"},
				{ID: "customers", Label: "Customers", Icon: "users", Patch: "?page=customers"},
			},
		},
		{
			ID:     "talk",
			Label:  "Talk",
			Closed: slices.Contains(shut, "talk"),
			Items: []ui.SidebarNavItem{
				{ID: "calls", Label: "Calls", Icon: "phone", Patch: "?page=calls"},
				{ID: "messages", Label: "Messages", Icon: "mail", Patch: "?page=messages", Count: "5"},
			},
		},
		{
			ID:     "account",
			Label:  "Account",
			Closed: slices.Contains(shut, "account"),
			Items: []ui.SidebarNavItem{
				{ID: "team", Label: "Team", Icon: "contact", Patch: "?page=team"},
				{ID: "billing", Label: "Billing", Icon: "credit-card", Patch: "?page=billing"},
				{ID: "settings", Label: "Settings", Icon: "settings", Patch: "?page=settings"},
			},
		},
	}
}

templ sidebarGroupedAccountMenu() {
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Patch: "?page=settings"}) {
		@ui.Icon(ui.IconProps{Name: "settings"})
		Settings
	}
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
		@ui.Icon(ui.IconProps{Name: "log-out"})
		Sign out
	}
}

templ sidebarGroupedStats() {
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
}
```

## Installation

```bash
mix moja_ui.add sidebar_grouped
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Examples

### Counts on closed groups

```elixir
defmodule MyAppWeb.SidebarGroupedCounts do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarGrouped
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "overview")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_grouped
        id={"#{@id}-app"}
        current={@page}
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        groups={groups()}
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
      </.sidebar_grouped>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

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
        open: false,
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
      },
      %{
        id: "account",
        label: "Account",
        open: false,
        items: [
          %{
            id: "team",
            label: "Team",
            icon: "contact",
            patch: "?page=team"
          },
          %{
            id: "billing",
            label: "Billing",
            icon: "credit-card",
            patch: "?page=billing"
          },
          %{
            id: "settings",
            label: "Settings",
            icon: "settings",
            patch: "?page=settings"
          }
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
	"slices"

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSidebarGroupedCounts() Example { return &sidebarGroupedCounts{page: "overview"} }

type sidebarGroupedCounts struct{ page string }

func (s *sidebarGroupedCounts) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "overview"
	}
}

templ (s *sidebarGroupedCounts) view() {
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarGrouped(ui.SidebarGroupedProps{
			ID:           "example-app",
			Current:      s.page,
			Brand:        "Workspace",
			BrandNote:    "Main branch",
			User:         sidebarGroupedUser(ctx),
			Groups:       sidebarGroupedGroups(ctx, []string{"talk", "account"}),
			NoShortcut:   true,
			NoCookie:     true,
			AccountMenu:  sidebarGroupedAccountMenu(),
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		}) {
			@sidebarGroupedStats()
		}
	</div>
}

func sidebarGroupedUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

func sidebarGroupedGroups(ctx context.Context, shut []string) []ui.SidebarNavGroup {
	return []ui.SidebarNavGroup{
		{
			ID:     "work",
			Label:  "Work",
			Closed: slices.Contains(shut, "work"),
			Items: []ui.SidebarNavItem{
				{ID: "overview", Label: "Overview", Icon: "layout-dashboard", Patch: "?page=overview"},
				{ID: "orders", Label: "Orders", Icon: "list-checks", Patch: "?page=orders", Count: "3"},
				{ID: "customers", Label: "Customers", Icon: "users", Patch: "?page=customers"},
			},
		},
		{
			ID:     "talk",
			Label:  "Talk",
			Closed: slices.Contains(shut, "talk"),
			Items: []ui.SidebarNavItem{
				{ID: "calls", Label: "Calls", Icon: "phone", Patch: "?page=calls"},
				{ID: "messages", Label: "Messages", Icon: "mail", Patch: "?page=messages", Count: "5"},
			},
		},
		{
			ID:     "account",
			Label:  "Account",
			Closed: slices.Contains(shut, "account"),
			Items: []ui.SidebarNavItem{
				{ID: "team", Label: "Team", Icon: "contact", Patch: "?page=team"},
				{ID: "billing", Label: "Billing", Icon: "credit-card", Patch: "?page=billing"},
				{ID: "settings", Label: "Settings", Icon: "settings", Patch: "?page=settings"},
			},
		},
	}
}

templ sidebarGroupedAccountMenu() {
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Patch: "?page=settings"}) {
		@ui.Icon(ui.IconProps{Name: "settings"})
		Settings
	}
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
		@ui.Icon(ui.IconProps{Name: "log-out"})
		Sign out
	}
}

templ sidebarGroupedStats() {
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
}
```

### The server keeps what is open

```elixir
defmodule MyAppWeb.SidebarGroupedServer do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarGrouped
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, shut: ["account"])}

  # The id ends in `-group-<group>`, with `-mobile` from the sheet.
  @impl true
  def handle_event("group", %{"id" => id, "open" => open}, socket) do
    [_, group] = String.split(String.replace_suffix(id, "-mobile", ""), "-group-")
    shut = List.delete(socket.assigns.shut, group)
    {:noreply, assign(socket, shut: if(open in [true, "true"], do: shut, else: [group | shut]))}
  end

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "overview")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_grouped
        id={"#{@id}-app"}
        current={@page}
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        groups={groups(@shut)}
        on_group_open_change="group"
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
        <p class="text-sm">
          Closed groups:
          <span id={"#{@id}-shut"} class="font-medium tabular-nums">{length(@shut)}</span>
        </p>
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
      </.sidebar_grouped>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp groups(shut) do
    [
      %{
        id: "work",
        open: "work" not in shut,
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
            id: "customers",
            label: "Customers",
            icon: "users",
            patch: "?page=customers"
          }
        ]
      },
      %{
        id: "talk",
        open: "talk" not in shut,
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
      },
      %{
        id: "account",
        open: "account" not in shut,
        label: "Account",
        items: [
          %{
            id: "team",
            label: "Team",
            icon: "contact",
            patch: "?page=team"
          },
          %{
            id: "billing",
            label: "Billing",
            icon: "credit-card",
            patch: "?page=billing"
          },
          %{
            id: "settings",
            label: "Settings",
            icon: "settings",
            patch: "?page=settings"
          }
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
	"slices"
	"strconv"
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSidebarGroupedServer() Example {
	return &sidebarGroupedServer{page: "overview", shut: []string{"account"}}
}

type sidebarGroupedServer struct {
	page string
	shut []string
}

func (s *sidebarGroupedServer) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "overview"
	}
}

func (s *sidebarGroupedServer) handle(e *Event) {
	if e.Name != "group" {
		return
	}
	id := strings.TrimSuffix(e.get("id"), "-mobile")
	_, group, ok := strings.Cut(id, "-group-")
	if !ok {
		return
	}
	s.shut = slices.DeleteFunc(s.shut, func(g string) bool { return g == group })
	if e.get("open") != "true" {
		s.shut = append(s.shut, group)
	}
}

templ (s *sidebarGroupedServer) view() {
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarGrouped(ui.SidebarGroupedProps{
			ID:                "example-app",
			Current:           s.page,
			Brand:             "Workspace",
			BrandNote:         "Main branch",
			User:              sidebarGroupedUser(ctx),
			Groups:            sidebarGroupedGroups(ctx, s.shut),
			OnGroupOpenChange: moja.Post("group"),
			NoShortcut:        true,
			NoCookie:          true,
			AccountMenu:       sidebarGroupedAccountMenu(),
			Class:             "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass:      "absolute h-full",
		}) {
			<p class="text-sm">
				Closed groups:
				<span id="example-shut" class="font-medium tabular-nums">{ strconv.Itoa(len(s.shut)) }</span>
			</p>
			@sidebarGroupedStats()
		}
	</div>
}

func sidebarGroupedUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

func sidebarGroupedGroups(ctx context.Context, shut []string) []ui.SidebarNavGroup {
	return []ui.SidebarNavGroup{
		{
			ID:     "work",
			Label:  "Work",
			Closed: slices.Contains(shut, "work"),
			Items: []ui.SidebarNavItem{
				{ID: "overview", Label: "Overview", Icon: "layout-dashboard", Patch: "?page=overview"},
				{ID: "orders", Label: "Orders", Icon: "list-checks", Patch: "?page=orders", Count: "3"},
				{ID: "customers", Label: "Customers", Icon: "users", Patch: "?page=customers"},
			},
		},
		{
			ID:     "talk",
			Label:  "Talk",
			Closed: slices.Contains(shut, "talk"),
			Items: []ui.SidebarNavItem{
				{ID: "calls", Label: "Calls", Icon: "phone", Patch: "?page=calls"},
				{ID: "messages", Label: "Messages", Icon: "mail", Patch: "?page=messages", Count: "5"},
			},
		},
		{
			ID:     "account",
			Label:  "Account",
			Closed: slices.Contains(shut, "account"),
			Items: []ui.SidebarNavItem{
				{ID: "team", Label: "Team", Icon: "contact", Patch: "?page=team"},
				{ID: "billing", Label: "Billing", Icon: "credit-card", Patch: "?page=billing"},
				{ID: "settings", Label: "Settings", Icon: "settings", Patch: "?page=settings"},
			},
		},
	}
}

templ sidebarGroupedAccountMenu() {
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Patch: "?page=settings"}) {
		@ui.Icon(ui.IconProps{Name: "settings"})
		Settings
	}
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
		@ui.Icon(ui.IconProps{Name: "log-out"})
		Sign out
	}
}

templ sidebarGroupedStats() {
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
}
```

## About

A block. It is `sidebar_simple` with its items in groups. A group's heading
opens and closes it; closed, it shows the sum of its items' counts. A group
with the current page in it starts open.

    <.sidebar_grouped id="app" groups={@groups} current={@page} user={@user}>
      …the page…
    </.sidebar_grouped>

A group is `%{id: "work", label: "Work", items: [...]}`, with `open: false`
to start closed. The browser keeps what is open. With `on_group_open_change`
the host keeps it: the event sends `id` and `open`, and `open` of each group
is followed. The `id` it sends is `<id>-group-<group>`, with `-mobile` from
the sheet.

## API Reference

### `<.sidebar_grouped>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | Part ids are derived from it. The sidebar is `<id>-sidebar`. |
| `current` | `any` | `nil` | The `id` of the item of the page being shown. |
| `groups` (Required) | `list` | `—` | `%{id: …, label: …, items: […]}` maps, with an optional `open`. |
| `on_group_open_change` | `any` | `nil` | Sends `id` and `open` when a group is pressed. |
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

## API Reference (Go)

### `ui.SidebarGrouped`

`SidebarGrouped(p SidebarGroupedProps)`

SidebarGrouped renders an app page whose sidebar groups open and close with item count totals.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | Part ids are derived from it. The sidebar is `<id>-sidebar`. |
| `Current` | `string` | The `id` of the item of the page being shown. |
| `Groups` | `[]SidebarNavGroup` |  |
| `OnGroupOpenChange` | `moja.JS` | Sends `id` and `open` when a group is pressed. |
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
| `Class` | `string` | Merged into the classes of the whole block. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SidebarNavGroup`

SidebarNavGroup is a labelled group of navigation items.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Label` | `string` |  |
| `Items` | `[]SidebarNavItem` |  |
| `Closed` | `bool` | Closed starts a collapsible group collapsed (false = expanded, the default). |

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
