# Sidebar End

An app's page between the main menu and a second sidebar with the details of what is open.

```elixir
defmodule MyAppWeb.SidebarEndBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarEnd
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "orders")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_end
        id={"#{@id}-app"}
        current={@page}
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        items={items()}
        details_title="Order A-1041"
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
        <:details>
          <dl class="space-y-3">
            <div>
              <dt class="text-xs text-muted-foreground">Customer</dt>
              <dd class="font-medium">{"Asha K."}</dd>
            </div>
            <div>
              <dt class="text-xs text-muted-foreground">Amount</dt>
              <dd class="font-medium tabular-nums">{"TZS 42,000"}</dd>
            </div>
            <div>
              <dt class="text-xs text-muted-foreground">Status</dt>
              <dd class="font-medium">Waiting for payment</dd>
            </div>
          </dl>
        </:details>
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
      </.sidebar_end>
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

func openSidebarEndBasic() Example { return &sidebarEndBasic{page: "orders"} }

type sidebarEndBasic struct{ page string }

func (s *sidebarEndBasic) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "orders"
	}
}

templ (s *sidebarEndBasic) view() {
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarEnd(ui.SidebarEndProps{
			ID:           "example-app",
			Current:      s.page,
			Brand:        "Workspace",
			BrandNote:    "Main branch",
			User:         sidebarEndUser(ctx),
			Items:        sidebarEndItems(ctx),
			DetailsTitle: "Order A-1041",
			AccountMenu:  sidebarEndAccountMenu(),
			Details:      sidebarEndDetailsList,
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		}) {
			@sidebarEndStats()
			<div aria-hidden="true" class="grid gap-4 md:grid-cols-3">
				for range 3 {
					<div class="aspect-video rounded-xl bg-muted/60"></div>
				}
			</div>
			<div aria-hidden="true" class="h-80 rounded-xl bg-muted/60"></div>
		}
	</div>
}

func sidebarEndUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

func sidebarEndItems(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{ID: "orders", Label: "Orders", Icon: "list-checks", Patch: "?page=orders", Count: "3"},
		{ID: "overview", Label: "Overview", Icon: "layout-dashboard", Patch: "?page=overview"},
		{ID: "customers", Label: "Customers", Icon: "users", Patch: "?page=customers"},
		{ID: "reports", Label: "Reports", Icon: "scroll-text", Patch: "?page=reports"},
	}
}

templ sidebarEndAccountMenu() {
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Patch: "?page=settings"}) {
		@ui.Icon(ui.IconProps{Name: "settings"})
		Settings
	}
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
		@ui.Icon(ui.IconProps{Name: "log-out"})
		Sign out
	}
}

templ sidebarEndDetailsList(_ ui.SidebarContext) {
	<dl class="space-y-3">
		<div>
			<dt class="text-xs text-muted-foreground">Customer</dt>
			<dd class="font-medium">Asha K.</dd>
		</div>
		<div>
			<dt class="text-xs text-muted-foreground">Amount</dt>
			<dd class="font-medium tabular-nums">TZS 42,000</dd>
		</div>
		<div>
			<dt class="text-xs text-muted-foreground">Status</dt>
			<dd class="font-medium">Waiting for payment</dd>
		</div>
	</dl>
}

templ sidebarEndStats() {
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
mix moja_ui.add sidebar_end
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Examples

### Details start closed

```elixir
defmodule MyAppWeb.SidebarEndClosed do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarEnd
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "orders")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_end
        id={"#{@id}-app"}
        current={@page}
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        items={items()}
        details_open={false}
        details_cookie={false}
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
        <:details>
          <dl class="space-y-3">
            <div>
              <dt class="text-xs text-muted-foreground">Customer</dt>
              <dd class="font-medium">{"Asha K."}</dd>
            </div>
            <div>
              <dt class="text-xs text-muted-foreground">Amount</dt>
              <dd class="font-medium tabular-nums">{"TZS 42,000"}</dd>
            </div>
            <div>
              <dt class="text-xs text-muted-foreground">Status</dt>
              <dd class="font-medium">Waiting for payment</dd>
            </div>
          </dl>
        </:details>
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
      </.sidebar_end>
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

func openSidebarEndClosed() Example { return &sidebarEndClosed{page: "orders"} }

type sidebarEndClosed struct{ page string }

func (s *sidebarEndClosed) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "orders"
	}
}

templ (s *sidebarEndClosed) view() {
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarEnd(ui.SidebarEndProps{
			ID:               "example-app",
			Current:          s.page,
			Brand:            "Workspace",
			BrandNote:        "Main branch",
			User:             sidebarEndUser(ctx),
			Items:            sidebarEndItems(ctx),
			DetailsCollapsed: true,
			NoDetailsCookie:  true,
			NoShortcut:       true,
			NoCookie:         true,
			AccountMenu:      sidebarEndAccountMenu(),
			Details:          sidebarEndDetailsList,
			Class:            "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass:     "absolute h-full",
		}) {
			@sidebarEndStats()
		}
	</div>
}

func sidebarEndUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

func sidebarEndItems(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{ID: "orders", Label: "Orders", Icon: "list-checks", Patch: "?page=orders", Count: "3"},
		{ID: "overview", Label: "Overview", Icon: "layout-dashboard", Patch: "?page=overview"},
		{ID: "customers", Label: "Customers", Icon: "users", Patch: "?page=customers"},
		{ID: "reports", Label: "Reports", Icon: "scroll-text", Patch: "?page=reports"},
	}
}

templ sidebarEndAccountMenu() {
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Patch: "?page=settings"}) {
		@ui.Icon(ui.IconProps{Name: "settings"})
		Settings
	}
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
		@ui.Icon(ui.IconProps{Name: "log-out"})
		Sign out
	}
}

templ sidebarEndDetailsList(_ ui.SidebarContext) {
	<dl class="space-y-3">
		<div>
			<dt class="text-xs text-muted-foreground">Customer</dt>
			<dd class="font-medium">Asha K.</dd>
		</div>
		<div>
			<dt class="text-xs text-muted-foreground">Amount</dt>
			<dd class="font-medium tabular-nums">TZS 42,000</dd>
		</div>
		<div>
			<dt class="text-xs text-muted-foreground">Status</dt>
			<dd class="font-medium">Waiting for payment</dd>
		</div>
	</dl>
}

templ sidebarEndStats() {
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

### The server opens the details

```elixir
defmodule MyAppWeb.SidebarEndServer do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarEnd
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, open: false)}

  @impl true
  def handle_event("open_change", %{"open" => open}, socket),
    do: {:noreply, assign(socket, open: open)}

  def handle_event("server_toggle", _params, socket),
    do: {:noreply, update(socket, :open, &(!&1))}

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "orders")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_end
        id={"#{@id}-app"}
        current={@page}
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        items={items()}
        details_open={@open}
        on_details_open_change="open_change"
        details_cookie={false}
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
            {if @open,
              do: "Hide details",
              else: "Show details"}
          </.button>
        </:actions>
        <:details>
          <dl class="space-y-3">
            <div>
              <dt class="text-xs text-muted-foreground">Customer</dt>
              <dd class="font-medium">{"Asha K."}</dd>
            </div>
            <div>
              <dt class="text-xs text-muted-foreground">Amount</dt>
              <dd class="font-medium tabular-nums">{"TZS 42,000"}</dd>
            </div>
            <div>
              <dt class="text-xs text-muted-foreground">Status</dt>
              <dd class="font-medium">Waiting for payment</dd>
            </div>
          </dl>
        </:details>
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
      </.sidebar_end>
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

func openSidebarEndServer() Example { return &sidebarEndServer{page: "orders"} }

type sidebarEndServer struct {
	page string
	open bool
}

func (s *sidebarEndServer) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "orders"
	}
}

func (s *sidebarEndServer) handle(e *Event) {
	switch e.Name {
	case "open_change":
		s.open = e.get("open") == "true"
	case "server_toggle":
		s.open = !s.open
	}
}

templ (s *sidebarEndServer) actions() {
	@ui.Button(ui.ButtonProps{
		ID:      "example-server",
		Variant: "outline",
		Size:    "sm",
		Attrs:   moja.OnClick(moja.Post("server_toggle")),
	}) {
		if s.open {
			Hide details
		} else {
			Show details
		}
	}
}

templ (s *sidebarEndServer) view() {
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarEnd(ui.SidebarEndProps{
			ID:                  "example-app",
			Current:             s.page,
			Brand:               "Workspace",
			BrandNote:           "Main branch",
			User:                sidebarEndUser(ctx),
			Items:               sidebarEndItems(ctx),
			DetailsCollapsed:    !s.open,
			OnDetailsOpenChange: moja.Post("open_change"),
			NoDetailsCookie:     true,
			NoShortcut:          true,
			NoCookie:            true,
			AccountMenu:         sidebarEndAccountMenu(),
			Actions:             s.actions(),
			Details:             sidebarEndDetailsList,
			Class:               "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass:        "absolute h-full",
		}) {
			@sidebarEndStats()
		}
	</div>
}

func sidebarEndUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

func sidebarEndItems(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{ID: "orders", Label: "Orders", Icon: "list-checks", Patch: "?page=orders", Count: "3"},
		{ID: "overview", Label: "Overview", Icon: "layout-dashboard", Patch: "?page=overview"},
		{ID: "customers", Label: "Customers", Icon: "users", Patch: "?page=customers"},
		{ID: "reports", Label: "Reports", Icon: "scroll-text", Patch: "?page=reports"},
	}
}

templ sidebarEndAccountMenu() {
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Patch: "?page=settings"}) {
		@ui.Icon(ui.IconProps{Name: "settings"})
		Settings
	}
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
		@ui.Icon(ui.IconProps{Name: "log-out"})
		Sign out
	}
}

templ sidebarEndDetailsList(_ ui.SidebarContext) {
	<dl class="space-y-3">
		<div>
			<dt class="text-xs text-muted-foreground">Customer</dt>
			<dd class="font-medium">Asha K.</dd>
		</div>
		<div>
			<dt class="text-xs text-muted-foreground">Amount</dt>
			<dd class="font-medium tabular-nums">TZS 42,000</dd>
		</div>
		<div>
			<dt class="text-xs text-muted-foreground">Status</dt>
			<dd class="font-medium">Waiting for payment</dd>
		</div>
	</dl>
}

templ sidebarEndStats() {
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

A block. The frame and the menu are `sidebar_simple`'s. A second sidebar at
the end side (the right, or the left in a right-to-left page) holds
`:details`. Each has its own button in the header and its own state;
`Ctrl + B` is the menu's. On a phone each is a sheet of its own.

    <.sidebar_end id="app" items={@items} current={@page} user={@user} details_title="Order">
      <:details>…about what is open…</:details>
      …the page…
    </.sidebar_end>

`:details` is drawn twice, beside the page and in the sheet. Its `:let` gives
`%{mobile, suffix}`: add `suffix` to any `id` in it.

## API Reference

### `<.sidebar_end>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | Part ids are derived from it. The sidebar is `<id>-sidebar`. |
| `items` (Required) | `list` | `—` | `%{id: …, label: …, icon: …}` maps with `navigate`, `patch` or `href`, and an optional `count`. |
| `current` | `any` | `nil` | The `id` of the item of the page being shown. |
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
| `details_title` | `string` | `nil` | The second sidebar's heading. Defaults to "Details". |
| `details_open` | `boolean` | `true` | The second sidebar, expanded or not. |
| `on_details_open_change` | `any` | `nil` | As `on_open_change`, for the second sidebar. |
| `details_cookie` | `any` | `"sidebar_end_state"` | Its cookie; `false` keeps none. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `account_menu` |  | `dropdown_menu_item`s of the account button. |
| `actions` |  | Buttons at the end of the header. |
| `inner_block` (Required) |  | The page. |
| `details` (Required) |  | What the second sidebar holds. |

## API Reference (Go)

### `ui.SidebarEnd`

`SidebarEnd(p SidebarEndProps)`

SidebarEnd renders a page with a start menu sidebar and an end details sidebar.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | Part ids are derived from it. The sidebar is `<id>-sidebar`. |
| `Items` | `[]SidebarNavItem` |  |
| `Current` | `string` | The `id` of the item of the page being shown. |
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
| `DetailsTitle` | `string` | The second sidebar's heading. Defaults to "Details". |
| `DetailsCollapsed` | `bool` |  |
| `OnDetailsOpenChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `DetailsCookie` | `string` | DetailsCookie defaults to "sidebar_end_state". |
| `NoDetailsCookie` | `bool` |  |
| `AccountMenu` | `templ.Component` |  |
| `Actions` | `templ.Component` | Buttons at the end of the header. |
| `Details` | `func(SidebarContext) templ.Component` | Details renders the body of the end sidebar. |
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
