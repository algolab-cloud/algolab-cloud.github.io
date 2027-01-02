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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"net/url"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSidebarBothBasic() Example { return &sidebarBothBasic{day: "2026-10-16", page: "plan"} }

type sidebarBothBasic struct {
	day   string
	page  string
	empty bool
}

func (s *sidebarBothBasic) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "plan"
	}
}

func (s *sidebarBothBasic) handle(e *Event) {
	if e.Name == "day" {
		if v := e.get("value"); v != "" {
			s.day = v
		}
	}
}

templ (s *sidebarBothBasic) view() {
	{{
		var events []ui.SidebarBothEvent
		if !s.empty {
			events = sidebarBothEvents(ctx, s.day)
		}
	}}
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarBoth(ui.SidebarBothProps{
			ID:              "example-app",
			Brand:           "Notes",
			BrandIcon:       "file",
			Items:           sidebarBothItems(ctx),
			Favourites:      sidebarBothFavourites(ctx),
			Folders:         sidebarBothFolders(ctx),
			Current:         s.page,
			Day:             s.day,
			Events:          events,
			User:            sidebarBothUser(ctx),
			OnDay:           moja.Post("day"),
			NoShortcut:      s.empty,
			NoCookie:        s.empty,
			NoPlannerCookie: s.empty,
			AccountMenu:     sidebarBothAccountMenu(),
			Class:           "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass:    "absolute h-full",
		}) {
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
		}
	</div>
}

func sidebarBothUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

func sidebarBothEvents(ctx context.Context, day string) []ui.SidebarBothEvent {
	if day != "2026-10-16" {
		return nil
	}
	return []ui.SidebarBothEvent{
		{Time: "09:30", Title: "Stock count", Note: "Main store"},
		{Time: "12:00", Title: "Lunch with a supplier"},
		{Time: "15:15", Title: "Delivery", Note: "Two boxes of boots"},
	}
}

func sidebarBothItems(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{ID: "today", Label: "Today", Icon: "house", Patch: "?page=today"},
		{ID: "inbox", Label: "Inbox", Icon: "inbox", Patch: "?page=inbox", Count: "4"},
		{ID: "assistant", Label: "Assistant", Icon: "sparkles", Patch: "?page=assistant"},
	}
}

func sidebarBothFavourites(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{ID: "plan", Label: "Plan for October", Icon: "file", Patch: "?page=plan"},
		{ID: "prices", Label: "Price list", Icon: "file", Patch: "?page=prices"},
		{ID: "contacts", Label: "Suppliers", Icon: "contact", Patch: "?page=contacts"},
	}
}

func sidebarBothFolders(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{
			ID:    "team",
			Label: "Team",
			Icon:  "folder",
			Children: []ui.SidebarNavItem{
				{ID: "rota", Label: "Rota", Patch: "?page=rota"},
				{ID: "meetings", Label: "Meetings", Patch: "?page=meetings"},
			},
		},
		{
			ID:    "shop",
			Label: "Main shop",
			Icon:  "folder",
			Children: []ui.SidebarNavItem{
				{ID: "repairs", Label: "Repairs", Patch: "?page=repairs"},
				{ID: "window", Label: "The window", Patch: "?page=window"},
			},
		},
	}
}

templ sidebarBothAccountMenu() {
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

## Installation

```bash
mix moja_ui.add sidebar_both
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"net/url"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSidebarBothEmpty() Example {
	return &sidebarBothBasic{day: "2026-10-16", page: "plan", empty: true}
}

type sidebarBothBasic struct {
	day   string
	page  string
	empty bool
}

func (s *sidebarBothBasic) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "plan"
	}
}

func (s *sidebarBothBasic) handle(e *Event) {
	if e.Name == "day" {
		if v := e.get("value"); v != "" {
			s.day = v
		}
	}
}

templ (s *sidebarBothBasic) view() {
	{{
		var events []ui.SidebarBothEvent
		if !s.empty {
			events = sidebarBothEvents(ctx, s.day)
		}
	}}
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarBoth(ui.SidebarBothProps{
			ID:              "example-app",
			Brand:           "Notes",
			BrandIcon:       "file",
			Items:           sidebarBothItems(ctx),
			Favourites:      sidebarBothFavourites(ctx),
			Folders:         sidebarBothFolders(ctx),
			Current:         s.page,
			Day:             s.day,
			Events:          events,
			User:            sidebarBothUser(ctx),
			OnDay:           moja.Post("day"),
			NoShortcut:      s.empty,
			NoCookie:        s.empty,
			NoPlannerCookie: s.empty,
			AccountMenu:     sidebarBothAccountMenu(),
			Class:           "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass:    "absolute h-full",
		}) {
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
		}
	</div>
}

func sidebarBothUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

func sidebarBothEvents(ctx context.Context, day string) []ui.SidebarBothEvent {
	if day != "2026-10-16" {
		return nil
	}
	return []ui.SidebarBothEvent{
		{Time: "09:30", Title: "Stock count", Note: "Main store"},
		{Time: "12:00", Title: "Lunch with a supplier"},
		{Time: "15:15", Title: "Delivery", Note: "Two boxes of boots"},
	}
}

func sidebarBothItems(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{ID: "today", Label: "Today", Icon: "house", Patch: "?page=today"},
		{ID: "inbox", Label: "Inbox", Icon: "inbox", Patch: "?page=inbox", Count: "4"},
		{ID: "assistant", Label: "Assistant", Icon: "sparkles", Patch: "?page=assistant"},
	}
}

func sidebarBothFavourites(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{ID: "plan", Label: "Plan for October", Icon: "file", Patch: "?page=plan"},
		{ID: "prices", Label: "Price list", Icon: "file", Patch: "?page=prices"},
		{ID: "contacts", Label: "Suppliers", Icon: "contact", Patch: "?page=contacts"},
	}
}

func sidebarBothFolders(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{
			ID:    "team",
			Label: "Team",
			Icon:  "folder",
			Children: []ui.SidebarNavItem{
				{ID: "rota", Label: "Rota", Patch: "?page=rota"},
				{ID: "meetings", Label: "Meetings", Patch: "?page=meetings"},
			},
		},
		{
			ID:    "shop",
			Label: "Main shop",
			Icon:  "folder",
			Children: []ui.SidebarNavItem{
				{ID: "repairs", Label: "Repairs", Patch: "?page=repairs"},
				{ID: "window", Label: "The window", Patch: "?page=window"},
			},
		},
	}
}

templ sidebarBothAccountMenu() {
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"net/url"

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSidebarBothLoading() Example { return &sidebarBothLoading{day: "2026-10-16", page: "plan"} }

type sidebarBothLoading struct {
	day  string
	page string
}

func (s *sidebarBothLoading) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "plan"
	}
}

templ (s *sidebarBothLoading) view() {
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarBoth(ui.SidebarBothProps{
			ID:              "example-app",
			Brand:           "Notes",
			BrandIcon:       "file",
			Current:         s.page,
			Day:             s.day,
			User:            sidebarBothUser(ctx),
			Loading:         true,
			Breadcrumb:      []ui.PagePathItem{{Label: "Notes"}},
			NoShortcut:      true,
			NoCookie:        true,
			NoPlannerCookie: true,
			AccountMenu:     sidebarBothAccountMenu(),
			Class:           "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass:    "absolute h-full",
		}) {
			<div aria-hidden="true" class="grid gap-6">
				@ui.Skeleton(ui.SkeletonProps{Class: "h-7 w-40"})
				<div class="grid gap-6 md:grid-cols-3">
					for range 3 {
						@ui.Skeleton(ui.SkeletonProps{Class: "h-16"})
					}
				</div>
				@ui.Skeleton(ui.SkeletonProps{Class: "h-64"})
			</div>
		}
	</div>
}

func sidebarBothUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

templ sidebarBothAccountMenu() {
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

## API Reference (Go)

### `ui.SidebarBoth`

`SidebarBoth(p SidebarBothProps)`

SidebarBoth renders a page with a start menu sidebar and an end day-planner sidebar.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | Part ids are derived from it. The sidebar is `<id>-sidebar`. |
| `Items` | `[]SidebarNavItem` |  |
| `Current` | `string` | The `id` of the item of the page being shown. |
| `Favourites` | `[]SidebarNavItem` | Items under a heading of their own. |
| `FavouritesTitle` | `string` | Defaults to "Favourites". |
| `Folders` | `[]SidebarNavItem` |  |
| `FoldersTitle` | `string` | Defaults to "Folders". |
| `Day` | `string` | Day is required, as an ISO date ("2026-10-16"). |
| `OnDay` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Events` | `[]SidebarBothEvent` |  |
| `PlannerTitle` | `string` | The second sidebar's name. Defaults to "Planner". |
| `PlannerCollapsed` | `bool` |  |
| `OnPlannerOpenChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `PlannerCookie` | `string` | PlannerCookie defaults to "sidebar_planner_state". |
| `NoPlannerCookie` | `bool` |  |
| `Loading` | `bool` | Placeholders in both sidebars. |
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
| `PlannerFoot` | `func(SidebarContext) templ.Component` |  |
| `Class` | `string` | Merged into the classes of the whole block. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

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

### `ui.SidebarBothEvent`

SidebarBothEvent is one scheduled item shown in the planner sidebar.

| Field | Type | Description |
| --- | --- | --- |
| `Time` | `string` |  |
| `Title` | `string` |  |
| `Note` | `string` |  |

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

### `ui.SidebarContext`

SidebarContext is passed to SidebarProps.Content so desktop and mobile copies can build distinct element ids with Suffix ("" on desktop, "-mobile" in the sheet).

| Field | Type | Description |
| --- | --- | --- |
| `Mobile` | `bool` |  |
| `Suffix` | `string` |  |

## Keyboard

Pattern: none

| Key | Action |
| --- | --- |
| `Ctrl + B`, `⌘ + B` | Collapses or expands the sidebar; on a phone, opens or closes the sheet |
| `Tab` | Moves through the trigger, the breadcrumb, the sidebar's links and the account button |
| `Enter`, `Space` | On the account button, opens its menu |
| `Escape` | Closes the account menu, or the sheet on a phone |
