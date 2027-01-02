# Sidebar End

Ukurasa wa programu kati ya menyu kuu na menyu ya pili ya pembeni yenye maelezo ya kilichofunguliwa.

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

## Usakinishaji

```bash
mix moja_ui.add sidebar_end
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Mifano

### Maelezo yanaanza yakiwa yamefungwa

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

### Seva inafungua maelezo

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

## Kuhusu

Sehemu tayari. Menyu ya pili upande wa mwisho ina `:details`. Kila moja ina kitufe chake na hali yake; `Ctrl + B` ni ya menyu kuu. Kwenye simu kila moja ni paneli yake. `:details` inachorwa mara mbili: ongeza `suffix` ya `:let` kwenye kila `id` ndani yake.

## Marejeo ya API

### `<.sidebar_end>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya sehemu zake vinatokana nayo. Menyu ya pembeni ni `<id>-sidebar`. |
| `items` (Inahitajika) | `list` | `—` | ramani `%{id: …, label: …, icon: …}` zenye `navigate`, `patch` au `href`, na `count` ya hiari. |
| `current` | `any` | `nil` | `id` ya kipengele cha ukurasa unaoonyeshwa. |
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
| `details_title` | `string` | `nil` | kichwa cha menyu ya pili. Chaguo-msingi ni "Maelezo". |
| `details_open` | `boolean` | `true` | menyu ya pili, imefunguliwa au la. |
| `on_details_open_change` | `any` | `nil` | kama `on_open_change`, kwa menyu ya pili. |
| `details_cookie` | `any` | `"sidebar_end_state"` | cookie yake; `false` haihifadhi. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele cha juu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `account_menu` |  | `dropdown_menu_item` za kitufe cha akaunti. |
| `actions` |  | vitufe mwishoni mwa kichwa. |
| `inner_block` (Inahitajika) |  | ukurasa. |
| `details` (Inahitajika) |  | kilicho ndani ya menyu ya pili. |

## Marejeo ya API (Go)

### `ui.SidebarEnd`

`SidebarEnd(p SidebarEndProps)`

SidebarEnd renders a page with a start menu sidebar and an end details sidebar.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | vitambulisho vya sehemu zake vinatokana nayo. Menyu ya pembeni ni `<id>-sidebar`. |
| `Items` | `[]SidebarNavItem` |  |
| `Current` | `string` | `id` ya kipengele cha ukurasa unaoonyeshwa. |
| `Brand` | `string` | jina juu ya menyu ya pembeni. |
| `BrandNote` | `string` | mstari mdogo chini ya `brand`. |
| `BrandIcon` | `string` | aikoni kando ya `brand`. |
| `User` | `*SidebarUser` |  |
| `Breadcrumb` | `[]PagePathItem` |  |
| `Collapsed` | `bool` |  |
| `OnOpenChange` | `moja.JS` | kama kwenye `sidebar`. |
| `Cookie` | `string` |  |
| `NoCookie` | `bool` |  |
| `Shortcut` | `string` |  |
| `NoShortcut` | `bool` |  |
| `Label` | `string` | jina la urambazaji. Chaguo-msingi ni "Menyu kuu". |
| `SidebarClass` | `string` | madarasa ya ziada ya chombo cha menyu ya pembeni. |
| `DetailsTitle` | `string` | kichwa cha menyu ya pili. Chaguo-msingi ni "Maelezo". |
| `DetailsCollapsed` | `bool` |  |
| `OnDetailsOpenChange` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
| `DetailsCookie` | `string` | DetailsCookie defaults to "sidebar_end_state". |
| `NoDetailsCookie` | `bool` |  |
| `AccountMenu` | `templ.Component` |  |
| `Actions` | `templ.Component` | vitufe mwishoni mwa kichwa. |
| `Details` | `func(SidebarContext) templ.Component` | kilicho ndani ya menyu ya pili. |
| `Class` | `string` | madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SidebarNavItem`

SidebarNavItem is one item in a sidebar navigation menu.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Label` | `string` |  |
| `Icon` | `string` |  |
| `Href` | `string` | Kinakoelekeza. |
| `Patch` | `string` |  |
| `Count` | `string` |  |
| `Open` | `bool` |  |
| `Children` | `[]SidebarNavItem` |  |

### `ui.SidebarUser`

SidebarUser is the signed-in person shown in the account menu.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Name` | `string` |  |
| `Email` | `string` |  |

### `ui.PagePathItem`

PagePathItem is one level in the header breadcrumb path.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Label` | `string` |  |
| `Href` | `string` | Kinakoelekeza. |
| `Patch` | `string` |  |

### `ui.SidebarContext`

SidebarContext is passed to SidebarProps.Content so desktop and mobile copies can build distinct element ids with Suffix ("" on desktop, "-mobile" in the sheet).

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Mobile` | `bool` |  |
| `Suffix` | `string` |  |

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Ctrl + B`, `⌘ + B` | Inakunja au kufungua menyu ya pembeni; kwenye simu, inafungua au kufunga paneli |
| `Tab` | Inapita kitufe cha menyu, njia ya ukurasa, viungo vya menyu na kitufe cha akaunti |
| `Enter`, `Space` | Kwenye kitufe cha akaunti, inafungua menyu yake |
| `Escape` | Inafunga menyu ya akaunti, au paneli kwenye simu |
