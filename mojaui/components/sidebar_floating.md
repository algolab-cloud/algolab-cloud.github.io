# Sidebar Floating

An app's page with a sidebar that floats beside it in a bordered panel.

```elixir
defmodule MyAppWeb.SidebarFloatingBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarFloating
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "overview")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_floating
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
      </.sidebar_floating>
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"net/url"

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSidebarFloatingBasic() Example { return &sidebarFloatingBasic{page: "overview"} }

type sidebarFloatingBasic struct{ page string }

func (s *sidebarFloatingBasic) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "overview"
	}
}

templ (s *sidebarFloatingBasic) view() {
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarFloating(ui.SidebarFloatingProps{
			ID:           "example-app",
			Current:      s.page,
			Brand:        "Workspace",
			BrandNote:    "Main branch",
			User:         sidebarFloatingUser(ctx),
			Items:        sidebarFloatingItems(ctx),
			AccountMenu:  sidebarFloatingAccountMenu(),
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		}) {
			@sidebarFloatingStats()
			<div aria-hidden="true" class="grid gap-4 md:grid-cols-3">
				for range 3 {
					<div class="aspect-video rounded-xl bg-muted/60"></div>
				}
			</div>
			<div aria-hidden="true" class="h-80 rounded-xl bg-muted/60"></div>
		}
	</div>
}

func sidebarFloatingUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

func sidebarFloatingItems(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{ID: "overview", Label: "Overview", Icon: "layout-dashboard", Patch: "?page=overview"},
		{ID: "orders", Label: "Orders", Icon: "list-checks", Patch: "?page=orders", Count: "3"},
		{ID: "customers", Label: "Customers", Icon: "users", Patch: "?page=customers"},
		{ID: "messages", Label: "Messages", Icon: "mail", Patch: "?page=messages", Count: "5"},
		{ID: "reports", Label: "Reports", Icon: "scroll-text", Patch: "?page=reports"},
	}
}

templ sidebarFloatingAccountMenu() {
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Patch: "?page=settings"}) {
		@ui.Icon(ui.IconProps{Name: "settings"})
		Settings
	}
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
		@ui.Icon(ui.IconProps{Name: "log-out"})
		Sign out
	}
}

templ sidebarFloatingStats() {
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
mix moja_ui.add sidebar_floating
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Examples

### Floating, collapsing to icons

```elixir
defmodule MyAppWeb.SidebarFloatingRail do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarFloating
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "overview")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_floating
        id={"#{@id}-app"}
        current={@page}
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        items={items()}
        collapsible="icon"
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
      </.sidebar_floating>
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"net/url"

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSidebarFloatingRail() Example { return &sidebarFloatingRail{page: "overview"} }

type sidebarFloatingRail struct{ page string }

func (s *sidebarFloatingRail) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "overview"
	}
}

templ (s *sidebarFloatingRail) view() {
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarFloating(ui.SidebarFloatingProps{
			ID:           "example-app",
			Current:      s.page,
			Brand:        "Workspace",
			BrandNote:    "Main branch",
			User:         sidebarFloatingUser(ctx),
			Items:        sidebarFloatingItems(ctx),
			Collapsible:  "icon",
			NoShortcut:   true,
			NoCookie:     true,
			AccountMenu:  sidebarFloatingAccountMenu(),
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		}) {
			@sidebarFloatingStats()
		}
	</div>
}

func sidebarFloatingUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

func sidebarFloatingItems(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{ID: "overview", Label: "Overview", Icon: "layout-dashboard", Patch: "?page=overview"},
		{ID: "orders", Label: "Orders", Icon: "list-checks", Patch: "?page=orders", Count: "3"},
		{ID: "customers", Label: "Customers", Icon: "users", Patch: "?page=customers"},
		{ID: "messages", Label: "Messages", Icon: "mail", Patch: "?page=messages", Count: "5"},
		{ID: "reports", Label: "Reports", Icon: "scroll-text", Patch: "?page=reports"},
	}
}

templ sidebarFloatingAccountMenu() {
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Patch: "?page=settings"}) {
		@ui.Icon(ui.IconProps{Name: "settings"})
		Settings
	}
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
		@ui.Icon(ui.IconProps{Name: "log-out"})
		Sign out
	}
}

templ sidebarFloatingStats() {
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

### Without a name or an account

```elixir
defmodule MyAppWeb.SidebarFloatingPlain do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarFloating

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "overview")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_floating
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
      </.sidebar_floating>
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"net/url"

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSidebarFloatingPlain() Example { return &sidebarFloatingPlain{page: "overview"} }

type sidebarFloatingPlain struct{ page string }

func (s *sidebarFloatingPlain) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "overview"
	}
}

templ (s *sidebarFloatingPlain) view() {
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarFloating(ui.SidebarFloatingProps{
			ID:           "example-app",
			Current:      s.page,
			Items:        sidebarFloatingPlainItems(ctx),
			NoShortcut:   true,
			NoCookie:     true,
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		}) {
			@sidebarFloatingStats()
		}
	</div>
}

func sidebarFloatingPlainItems(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{ID: "overview", Label: "Overview", Icon: "layout-dashboard", Patch: "?page=overview"},
		{ID: "calls", Label: "Calls", Icon: "phone", Patch: "?page=calls"},
		{ID: "team", Label: "Team", Icon: "contact", Patch: "?page=team"},
		{ID: "settings", Label: "Settings", Icon: "settings", Patch: "?page=settings"},
	}
}

templ sidebarFloatingStats() {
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

A block. It is `sidebar_simple` with shadcn's floating sidebar. The trigger
moves it off the page; `collapsible="icon"` keeps a rail of icons with
tooltips instead. On a phone it is a sheet.

    <.sidebar_floating id="app" brand="Workspace" items={@items} current={@page} user={@user}>
      …the page…
    </.sidebar_floating>

## API Reference

### `<.sidebar_floating>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | Part ids are derived from it. The sidebar is `<id>-sidebar`. |
| `current` | `any` | `nil` | The `id` of the item of the page being shown. |
| `items` (Required) | `list` | `—` | `%{id: …, label: …, icon: …}` maps with `navigate`, `patch` or `href`, and an optional `count`. |
| `collapsible` | `"offcanvas" \| "icon"` | `"offcanvas"` |  |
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

### `ui.SidebarFloating`

`SidebarFloating(p SidebarFloatingProps)`

SidebarFloating renders an app page with a floating sidebar panel.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | Part ids are derived from it. The sidebar is `<id>-sidebar`. |
| `Current` | `string` | The `id` of the item of the page being shown. |
| `Items` | `[]SidebarNavItem` |  |
| `Collapsible` | `string` | "offcanvas" (default) or "icon". |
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
