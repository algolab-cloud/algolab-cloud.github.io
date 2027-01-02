# Sidebar Icons

An app's page with a sidebar that collapses to a rail of icons with tooltips.

```elixir
defmodule MyAppWeb.SidebarIconsBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarIcons
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "overview")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_icons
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
      </.sidebar_icons>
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

func openSidebarIconsBasic() Example { return &sidebarIconsBasic{page: "overview"} }

type sidebarIconsBasic struct{ page string }

func (s *sidebarIconsBasic) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "overview"
	}
}

templ (s *sidebarIconsBasic) view() {
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarIcons(ui.SidebarIconsProps{
			ID:           "example-app",
			Current:      s.page,
			Brand:        "Workspace",
			BrandNote:    "Main branch",
			User:         sidebarIconsUser(ctx),
			Items:        sidebarIconsItems(ctx),
			AccountMenu:  sidebarIconsAccountMenu(),
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		}) {
			@sidebarIconsStats()
			<div aria-hidden="true" class="grid gap-4 md:grid-cols-3">
				for range 3 {
					<div class="aspect-video rounded-xl bg-muted/60"></div>
				}
			</div>
			<div aria-hidden="true" class="h-80 rounded-xl bg-muted/60"></div>
		}
	</div>
}

func sidebarIconsUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

func sidebarIconsItems(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{ID: "overview", Label: "Overview", Icon: "layout-dashboard", Patch: "?page=overview"},
		{ID: "orders", Label: "Orders", Icon: "list-checks", Patch: "?page=orders", Count: "3"},
		{ID: "customers", Label: "Customers", Icon: "users", Patch: "?page=customers"},
		{ID: "messages", Label: "Messages", Icon: "mail", Patch: "?page=messages", Count: "5"},
		{ID: "reports", Label: "Reports", Icon: "scroll-text", Patch: "?page=reports"},
	}
}

templ sidebarIconsAccountMenu() {
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Patch: "?page=settings"}) {
		@ui.Icon(ui.IconProps{Name: "settings"})
		Settings
	}
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
		@ui.Icon(ui.IconProps{Name: "log-out"})
		Sign out
	}
}

templ sidebarIconsStats() {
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
mix moja_ui.add sidebar_icons
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Examples

### Starts as icons

```elixir
defmodule MyAppWeb.SidebarIconsRail do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarIcons
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "overview")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_icons
        id={"#{@id}-app"}
        current={@page}
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        items={items()}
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
      </.sidebar_icons>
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

func openSidebarIconsRail() Example { return &sidebarIconsRail{page: "overview"} }

type sidebarIconsRail struct{ page string }

func (s *sidebarIconsRail) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "overview"
	}
}

templ (s *sidebarIconsRail) view() {
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarIcons(ui.SidebarIconsProps{
			ID:           "example-app",
			Current:      s.page,
			Brand:        "Workspace",
			BrandNote:    "Main branch",
			User:         sidebarIconsUser(ctx),
			Items:        sidebarIconsItems(ctx),
			Collapsed:    true,
			NoShortcut:   true,
			NoCookie:     true,
			AccountMenu:  sidebarIconsAccountMenu(),
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		}) {
			@sidebarIconsStats()
		}
	</div>
}

func sidebarIconsUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

func sidebarIconsItems(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{ID: "overview", Label: "Overview", Icon: "layout-dashboard", Patch: "?page=overview"},
		{ID: "orders", Label: "Orders", Icon: "list-checks", Patch: "?page=orders", Count: "3"},
		{ID: "customers", Label: "Customers", Icon: "users", Patch: "?page=customers"},
		{ID: "messages", Label: "Messages", Icon: "mail", Patch: "?page=messages", Count: "5"},
		{ID: "reports", Label: "Reports", Icon: "scroll-text", Patch: "?page=reports"},
	}
}

templ sidebarIconsAccountMenu() {
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Patch: "?page=settings"}) {
		@ui.Icon(ui.IconProps{Name: "settings"})
		Settings
	}
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
		@ui.Icon(ui.IconProps{Name: "log-out"})
		Sign out
	}
}

templ sidebarIconsStats() {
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

### The server collapses it

```elixir
defmodule MyAppWeb.SidebarIconsServer do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarIcons
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, open: true)}

  @impl true
  def handle_event("open_change", %{"open" => open}, socket),
    do: {:noreply, assign(socket, open: open)}

  def handle_event("server_toggle", _params, socket),
    do: {:noreply, update(socket, :open, &(!&1))}

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "overview")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_icons
        id={"#{@id}-app"}
        current={@page}
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        items={items()}
        open={@open}
        on_open_change="open_change"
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
        <:actions>
          <.button
            id={"#{@id}-server"}
            variant="outline"
            size="sm"
            phx-click="server_toggle"
            phx-target={@myself}
          >
            {if @open, do: "Collapse", else: "Expand"}
          </.button>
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
      </.sidebar_icons>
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

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSidebarIconsServer() Example { return &sidebarIconsServer{page: "overview", open: true} }

type sidebarIconsServer struct {
	page string
	open bool
}

func (s *sidebarIconsServer) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "overview"
	}
}

func (s *sidebarIconsServer) handle(e *Event) {
	switch e.Name {
	case "open_change":
		s.open = e.get("open") == "true"
	case "server_toggle":
		s.open = !s.open
	}
}

templ (s *sidebarIconsServer) actions() {
	@ui.Button(ui.ButtonProps{
		ID:      "example-server",
		Variant: "outline",
		Size:    "sm",
		Attrs:   moja.OnClick(moja.Post("server_toggle")),
	}) {
		if s.open {
			Collapse
		} else {
			Expand
		}
	}
}

templ (s *sidebarIconsServer) view() {
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarIcons(ui.SidebarIconsProps{
			ID:           "example-app",
			Current:      s.page,
			Brand:        "Workspace",
			BrandNote:    "Main branch",
			User:         sidebarIconsUser(ctx),
			Items:        sidebarIconsItems(ctx),
			Collapsed:    !s.open,
			OnOpenChange: moja.Post("open_change"),
			NoShortcut:   true,
			NoCookie:     true,
			AccountMenu:  sidebarIconsAccountMenu(),
			Actions:      s.actions(),
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		}) {
			@sidebarIconsStats()
		}
	</div>
}

func sidebarIconsUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

func sidebarIconsItems(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{ID: "overview", Label: "Overview", Icon: "layout-dashboard", Patch: "?page=overview"},
		{ID: "orders", Label: "Orders", Icon: "list-checks", Patch: "?page=orders", Count: "3"},
		{ID: "customers", Label: "Customers", Icon: "users", Patch: "?page=customers"},
		{ID: "messages", Label: "Messages", Icon: "mail", Patch: "?page=messages", Count: "5"},
		{ID: "reports", Label: "Reports", Icon: "scroll-text", Patch: "?page=reports"},
	}
}

templ sidebarIconsAccountMenu() {
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Patch: "?page=settings"}) {
		@ui.Icon(ui.IconProps{Name: "settings"})
		Settings
	}
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
		@ui.Icon(ui.IconProps{Name: "log-out"})
		Sign out
	}
}

templ sidebarIconsStats() {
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

A block. It is `sidebar_simple` with a sidebar that keeps its icons when
collapsed: by the trigger, the strip on its edge or `Ctrl + B`. On the rail
each icon's name shows beside it on hover and on focus. On a phone it is the
same sheet.

    <.sidebar_icons id="app" brand="Workspace" items={@items} current={@page} user={@user}>
      …the page…
    </.sidebar_icons>

Give every item an `icon`: on the rail it is all there is.

## API Reference

### `<.sidebar_icons>`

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
| `class` | `any` | `nil` | Merged into the classes of the whole block. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `account_menu` |  | `dropdown_menu_item`s of the account button. |
| `actions` |  | Buttons at the end of the header. |
| `inner_block` (Required) |  | The page. |

## API Reference (Go)

### `ui.SidebarIcons`

`SidebarIcons(p SidebarIconsProps)`

SidebarIcons renders an app page whose sidebar collapses to a rail of icons with tooltips.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | Part ids are derived from it. The sidebar is `<id>-sidebar`. |
| `Current` | `string` | The `id` of the item of the page being shown. |
| `Items` | `[]SidebarNavItem` |  |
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
