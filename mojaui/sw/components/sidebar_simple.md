# Sidebar Simple

Ukurasa wa programu wenye menyu ya pembeni, kichwa chenye njia ya ukurasa na menyu ya akaunti.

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

## Usakinishaji

```bash
mix moja_ui.add sidebar_simple
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Mifano

### Njia na vitufe kwenye kichwa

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

### Viungo tu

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

## Kuhusu

Sehemu tayari. Imeundwa na `sidebar`, `breadcrumb`, `dropdown_menu` na `avatar`. Kuanzia 768 px menyu inakaa kando ya ukurasa; chini ya hapo ni paneli. Mfumo wako unatoa vipengele, cha sasa na aliyeingia, na unajibu viungo.

## Marejeo ya API

### `<.sidebar_simple>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya sehemu zake vinatokana nayo. Menyu ya pembeni ni `<id>-sidebar`. |
| `current` | `any` | `nil` | `id` ya kipengele cha ukurasa unaoonyeshwa. |
| `items` (Inahitajika) | `list` | `—` | ramani `%{id: …, label: …, icon: …}` zenye `navigate`, `patch` au `href`, na `count` ya hiari. |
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
| `page_tag` | `"main" \| "div"` | `"main"` | `div` inside a layout that has a `<main>` already: a page may hold only one. |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele cha juu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `account_menu` |  | `dropdown_menu_item` za kitufe cha akaunti. |
| `actions` |  | vitufe mwishoni mwa kichwa. |
| `inner_block` (Inahitajika) |  | ukurasa. |

### `<.sidebar_layout>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `collapsible` | `"offcanvas" \| "icon"` | `"offcanvas"` | jinsi inavyojikunja: nje ya ukurasa, au kuwa safu ya aikoni. |
| `variant` | `"sidebar" \| "floating" \| "inset"` | `"sidebar"` | umbo la menyu ya pembeni. |
| `rail` | `boolean` | `false` | ukanda kwenye ukingo wa menyu unaoifungua na kuifunga. |
| `landmark` | `boolean` | `true` | `false` pale menyu inataja `<nav>` yake. |
| `width` | `string` | `nil` | upana wa menyu ya pembeni, kama si 16rem. |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya sehemu zake vinatokana nayo. Menyu ya pembeni ni `<id>-sidebar`. |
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
| `page_tag` | `"main" \| "div"` | `"main"` | `div` inside a layout that has a `<main>` already: a page may hold only one. |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele cha juu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `account_menu` |  | `dropdown_menu_item` za kitufe cha akaunti. |
| `actions` |  | vitufe mwishoni mwa kichwa. |
| `inner_block` (Inahitajika) |  | ukurasa. |
| `beside` |  | kinachokaa baada ya ukurasa, kama menyu ya pili. |
| `head` |  | juu ya menyu ya pembeni, badala ya `brand`. `:let` inatoa `%{mobile, suffix}` ya `sidebar`. |
| `foot` |  | juu ya kitufe cha akaunti, chini. `:let` inatoa `%{mobile, suffix}` ya `sidebar`. |
| `nav` (Inahitajika) |  | menyu. `:let` inatoa `%{mobile, suffix}` ya `sidebar`. |

### `<.sidebar_brand>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `name` (Inahitajika) | `string` | `—` | jina la programu. |
| `note` | `string` | `nil` | mstari mdogo chini ya jina. |
| `icon` | `string` | `"layout-dashboard"` | aikoni kando ya jina. |

### `<.page_path>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `items` (Inahitajika) | `list` | `—` | kama `breadcrumb` ya sehemu. |

### `<.account_menu>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | id ya menyu. |
| `user` (Inahitajika) | `map` | `—` | aliyeingia: `%{name: …, email: …}`. Inaonyesha kitufe cha akaunti. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` |  | `dropdown_menu_item` za menyu. |

### `<.sidebar_nav>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | id ya menyu. |
| `items` (Inahitajika) | `list` | `—` | ramani `%{id: …, label: …, icon: …}` zenye `navigate`, `patch` au `href`, na `count` ya hiari. |
| `current` | `any` | `nil` | `id` ya kipengele cha ukurasa unaoonyeshwa. |
| `sb` (Inahitajika) | `map` | `—` | kile `:let` ya `sidebar` inachotoa. |
| `tooltips` | `boolean` | `false` | jina la kila kipengele kando yake kwenye safu ya aikoni. |
| `grouped` | `boolean` | `false` | iko tayari ndani ya kundi lake. |

## Marejeo ya API (Go)

### `ui.SidebarSimple`

`SidebarSimple(p SidebarSimpleProps)`

SidebarSimple renders an app page with a sidebar, breadcrumb header, and account menu.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | vitambulisho vya sehemu zake vinatokana nayo. Menyu ya pembeni ni `<id>-sidebar`. |
| `Current` | `string` | `id` ya kipengele cha ukurasa unaoonyeshwa. |
| `Items` | `[]SidebarNavItem` |  |
| `Brand` | `string` | jina juu ya menyu ya pembeni. |
| `BrandNote` | `string` | mstari mdogo chini ya `brand`. |
| `BrandIcon` | `string` | aikoni kando ya `brand`. |
| `User` | `*SidebarUser` |  |
| `Breadcrumb` | `[]PagePathItem` | Breadcrumb overrides the header path; nil defaults to the current item. |
| `Collapsed` | `bool` |  |
| `OnOpenChange` | `moja.JS` | kama kwenye `sidebar`. |
| `Cookie` | `string` |  |
| `NoCookie` | `bool` |  |
| `Shortcut` | `string` |  |
| `NoShortcut` | `bool` |  |
| `Label` | `string` | jina la urambazaji. Chaguo-msingi ni "Menyu kuu". |
| `SidebarClass` | `string` | madarasa ya ziada ya chombo cha menyu ya pembeni. |
| `PageTag` | `string` | `div` inside a layout that has a `<main>` already: a page may hold only one. |
| `AccountMenu` | `templ.Component` |  |
| `Actions` | `templ.Component` | vitufe mwishoni mwa kichwa. |
| `Class` | `string` | madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SidebarLayout`

`SidebarLayout(p SidebarLayoutProps)`

SidebarLayout renders the shared frame: sidebar, header with breadcrumb, and page body.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Collapsible` | `string` | jinsi inavyojikunja: nje ya ukurasa, au kuwa safu ya aikoni. |
| `Variant` | `string` | umbo la menyu ya pembeni. |
| `Rail` | `bool` | ukanda kwenye ukingo wa menyu unaoifungua na kuifunga. |
| `NoLandmark` | `bool` | NoLandmark omits the wrapping <nav> when the menu renders its own. |
| `Width` | `string` | upana wa menyu ya pembeni, kama si 16rem. |
| `ID` | `string` | vitambulisho vya sehemu zake vinatokana nayo. Menyu ya pembeni ni `<id>-sidebar`. |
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
| `PageTag` | `string` | `div` inside a layout that has a `<main>` already: a page may hold only one. |
| `AccountMenu` | `templ.Component` |  |
| `Actions` | `templ.Component` | vitufe mwishoni mwa kichwa. |
| `Beside` | `templ.Component` | kinachokaa baada ya ukurasa, kama menyu ya pili. |
| `Head` | `func(SidebarContext) templ.Component` |  |
| `Foot` | `func(SidebarContext) templ.Component` |  |
| `Nav` | `func(SidebarContext) templ.Component` |  |
| `Class` | `string` | madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SidebarBrand`

`SidebarBrand(p SidebarBrandProps)`

SidebarBrand renders the app's mark, name, and optional subtitle.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Name` | `string` | jina la programu. |
| `Note` | `string` | mstari mdogo chini ya jina. |
| `Icon` | `string` | aikoni kando ya jina. |

### `ui.PagePath`

`PagePath(p PagePathProps)`

PagePath renders the header breadcrumb; on small screens only the current page shows.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Items` | `[]PagePathItem` | kama `breadcrumb` ya sehemu. |

### `ui.AccountMenu`

`AccountMenu(p AccountMenuProps)`

AccountMenu renders the signed-in user as a sidebar button that opens their menu.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | id ya menyu. |
| `User` | `SidebarUser` |  |

### `ui.SidebarNav`

`SidebarNav(p SidebarNavProps)`

SidebarNav renders one list of sidebar navigation items.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | id ya menyu. |
| `Items` | `[]SidebarNavItem` |  |
| `Current` | `string` | `id` ya kipengele cha ukurasa unaoonyeshwa. |
| `SB` | `SidebarContext` |  |
| `Tooltips` | `bool` | jina la kila kipengele kando yake kwenye safu ya aikoni. |
| `Grouped` | `bool` | iko tayari ndani ya kundi lake. |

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
