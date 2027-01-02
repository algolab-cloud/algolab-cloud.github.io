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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"net/url"

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSidebarSimpleBasic() Example { return &sidebarSimpleBasic{page: "overview"} }

type sidebarSimpleBasic struct{ page string }

func (s *sidebarSimpleBasic) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "overview"
	}
}

templ (s *sidebarSimpleBasic) view() {
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarSimple(ui.SidebarSimpleProps{
			ID:           "example-app",
			Current:      s.page,
			Brand:        "Workspace",
			BrandNote:    "Main branch",
			User:         sidebarSimpleUser(ctx),
			Items:        sidebarSimpleItems(ctx),
			AccountMenu:  sidebarSimpleAccountMenu(),
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		}) {
			@sidebarSimpleStats()
			@sidebarSimplePlaceholders()
		}
	</div>
}

func sidebarSimpleUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

func sidebarSimpleItems(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{ID: "overview", Label: "Overview", Icon: "layout-dashboard", Patch: "?page=overview"},
		{ID: "orders", Label: "Orders", Icon: "list-checks", Patch: "?page=orders", Count: "3"},
		{ID: "customers", Label: "Customers", Icon: "users", Patch: "?page=customers"},
		{ID: "messages", Label: "Messages", Icon: "mail", Patch: "?page=messages", Count: "5"},
		{ID: "reports", Label: "Reports", Icon: "scroll-text", Patch: "?page=reports"},
	}
}

templ sidebarSimpleAccountMenu() {
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Patch: "?page=settings"}) {
		@ui.Icon(ui.IconProps{Name: "settings"})
		Settings
	}
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
		@ui.Icon(ui.IconProps{Name: "log-out"})
		Sign out
	}
}

templ sidebarSimpleStats() {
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

templ sidebarSimplePlaceholders() {
	<div aria-hidden="true" class="grid gap-4 md:grid-cols-3">
		for range 3 {
			<div class="aspect-video rounded-xl bg-muted/60"></div>
		}
	</div>
	<div aria-hidden="true" class="h-80 rounded-xl bg-muted/60"></div>
}
```

## Installation

```bash
mix moja_ui.add sidebar_simple
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"net/url"

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSidebarSimpleHeader() Example { return &sidebarSimpleHeader{page: "orders"} }

type sidebarSimpleHeader struct{ page string }

func (s *sidebarSimpleHeader) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "orders"
	}
}

templ (s *sidebarSimpleHeader) view() {
	{{
		items := []ui.SidebarNavItem{
			{ID: "orders", Label: "Orders", Icon: "list-checks", Patch: "?page=orders", Count: "3"},
			{ID: "overview", Label: "Overview", Icon: "layout-dashboard", Patch: "?page=overview"},
			{ID: "customers", Label: "Customers", Icon: "users", Patch: "?page=customers"},
		}
		crumbs := []ui.PagePathItem{
			{Label: "Workspace", Patch: "?page=overview"},
			{Label: "Orders", Patch: "?page=orders"},
			{Label: "Order 1042"},
		}
	}}
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarSimple(ui.SidebarSimpleProps{
			ID:           "example-app",
			Current:      s.page,
			Brand:        "Workspace",
			BrandNote:    "Main branch",
			User:         sidebarSimpleUser(ctx),
			Items:        items,
			Breadcrumb:   crumbs,
			NoShortcut:   true,
			NoCookie:     true,
			AccountMenu:  sidebarSimpleAccountMenu(),
			Actions:      sidebarSimpleHeaderActions(),
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		}) {
			@sidebarSimpleStats()
		}
	</div>
}

func sidebarSimpleUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

templ sidebarSimpleAccountMenu() {
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Patch: "?page=settings"}) {
		@ui.Icon(ui.IconProps{Name: "settings"})
		Settings
	}
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
		@ui.Icon(ui.IconProps{Name: "log-out"})
		Sign out
	}
}

templ sidebarSimpleStats() {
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

templ sidebarSimpleHeaderActions() {
	@ui.Button(ui.ButtonProps{Size: "sm"}) {
		@ui.Icon(ui.IconProps{Name: "plus"})
		New order
	}
}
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"net/url"

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSidebarSimplePlain() Example { return &sidebarSimplePlain{page: "overview"} }

type sidebarSimplePlain struct{ page string }

func (s *sidebarSimplePlain) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "overview"
	}
}

templ (s *sidebarSimplePlain) view() {
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarSimple(ui.SidebarSimpleProps{
			ID:           "example-app",
			Current:      s.page,
			Items:        sidebarSimplePlainItems(ctx),
			NoShortcut:   true,
			NoCookie:     true,
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		}) {
			@sidebarSimpleStats()
		}
	</div>
}

func sidebarSimplePlainItems(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{ID: "overview", Label: "Overview", Icon: "layout-dashboard", Patch: "?page=overview"},
		{ID: "calls", Label: "Calls", Icon: "phone", Patch: "?page=calls"},
		{ID: "team", Label: "Team", Icon: "contact", Patch: "?page=team"},
		{ID: "settings", Label: "Settings", Icon: "settings", Patch: "?page=settings"},
	}
}

templ sidebarSimpleStats() {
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

## API Reference (Go)

### `ui.SidebarSimple`

`SidebarSimple(p SidebarSimpleProps)`

SidebarSimple renders an app page with a sidebar, breadcrumb header, and account menu.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | ID is required; the sidebar is ID+"-sidebar". |
| `Current` | `string` | The `id` of the item of the page being shown. |
| `Items` | `[]SidebarNavItem` |  |
| `Brand` | `string` | The name at the top of the sidebar. |
| `BrandNote` | `string` | A small line under `brand`. |
| `BrandIcon` | `string` | BrandIcon defaults to "layout-dashboard". |
| `User` | `*SidebarUser` |  |
| `Breadcrumb` | `[]PagePathItem` | Breadcrumb overrides the header path; nil defaults to the current item. |
| `Collapsed` | `bool` |  |
| `OnOpenChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Cookie` | `string` |  |
| `NoCookie` | `bool` |  |
| `Shortcut` | `string` |  |
| `NoShortcut` | `bool` |  |
| `Label` | `string` | The navigation's name. Defaults to "Main menu". |
| `SidebarClass` | `string` | Merged onto the sidebar's container. |
| `PageTag` | `string` | "main" (default) or "div". |
| `AccountMenu` | `templ.Component` |  |
| `Actions` | `templ.Component` | Buttons at the end of the header. |
| `Class` | `string` | Merged into the classes of the whole block. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SidebarLayout`

`SidebarLayout(p SidebarLayoutProps)`

SidebarLayout renders the shared frame: sidebar, header with breadcrumb, and page body.

| Field | Type | Description |
| --- | --- | --- |
| `Collapsible` | `string` | "offcanvas" (default) or "icon". |
| `Variant` | `string` | "sidebar" (default), "floating", or "inset". |
| `Rail` | `bool` | Rail adds a thin toggle strip on the sidebar's edge. |
| `NoLandmark` | `bool` | NoLandmark omits the wrapping <nav> when the menu renders its own. |
| `Width` | `string` | Width overrides --sidebar-width when non-empty. |
| `ID` | `string` | Part ids are derived from it. The sidebar is `<id>-sidebar`. |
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
| `PageTag` | `string` | "main" (default) or "div". |
| `AccountMenu` | `templ.Component` |  |
| `Actions` | `templ.Component` | Buttons at the end of the header. |
| `Beside` | `templ.Component` | What stands after the page, such as a second sidebar. |
| `Head` | `func(SidebarContext) templ.Component` |  |
| `Foot` | `func(SidebarContext) templ.Component` |  |
| `Nav` | `func(SidebarContext) templ.Component` |  |
| `Class` | `string` | Merged into the classes of the whole block. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SidebarBrand`

`SidebarBrand(p SidebarBrandProps)`

SidebarBrand renders the app's mark, name, and optional subtitle.

| Field | Type | Description |
| --- | --- | --- |
| `Name` | `string` |  |
| `Note` | `string` |  |
| `Icon` | `string` | Icon defaults to "layout-dashboard". |

### `ui.PagePath`

`PagePath(p PagePathProps)`

PagePath renders the header breadcrumb; on small screens only the current page shows.

| Field | Type | Description |
| --- | --- | --- |
| `Items` | `[]PagePathItem` |  |

### `ui.AccountMenu`

`AccountMenu(p AccountMenuProps)`

AccountMenu renders the signed-in user as a sidebar button that opens their menu.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `User` | `SidebarUser` |  |

### `ui.SidebarNav`

`SidebarNav(p SidebarNavProps)`

SidebarNav renders one list of sidebar navigation items.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Items` | `[]SidebarNavItem` |  |
| `Current` | `string` |  |
| `SB` | `SidebarContext` |  |
| `Tooltips` | `bool` | Each item's name beside it on the icon rail. |
| `Grouped` | `bool` | Inside a group of its own already. |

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
