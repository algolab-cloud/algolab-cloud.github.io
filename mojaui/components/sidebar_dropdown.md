# Sidebar Dropdown

An app's page with a short sidebar whose sections open as menus beside it.

```elixir
defmodule MyAppWeb.SidebarDropdownBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarDropdown
  import MyAppWeb.Components.UI.Button

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "first")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_dropdown
        id={"#{@id}-app"}
        brand="Handbook"
        brand_note="For the whole team"
        brand_icon="scroll-text"
        items={items()}
        current={@page}
        class="h-full min-h-0 [&>main]:overflow-auto"
        sidebar_class="absolute h-full"
      >
        <:note>
          <div class="grid gap-2 rounded-lg border bg-background p-3 text-sm">
            <p class="font-medium">What is new</p>
            <p class="text-xs text-muted-foreground">
              Get one short email a month.
            </p>
            <.button size="sm" class="max-md:h-10">Sign me up</.button>
          </div>
        </:note>
        <article class="max-w-prose space-y-4 text-sm leading-relaxed">
          <h1 class="text-xl font-semibold tracking-tight">First steps</h1>
          <p class="text-muted-foreground">
            Three things to do on your first day, in about ten minutes.
          </p>
          <h2 class="pt-2 font-medium">Add what you sell</h2>
          <p>
            Give each product a name and a price. You can add pictures later.
          </p>
          <h2 class="pt-2 font-medium">Invite the people you work with</h2>
          <p>
            Each person gets a sign-in of their own, so you always know who did what.
          </p>
          <h2 class="pt-2 font-medium">Make a first order</h2>
          <p>Try it with a small one. A test order can be deleted.</p>
        </article>
      </.sidebar_dropdown>
    </div>
    """
  end

  defp items do
    [
      %{
        id: "start",
        label: "Getting started",
        icon: "folder",
        children: [
          %{id: "install", label: "Installation", patch: "?page=install"},
          %{id: "first", label: "First steps", patch: "?page=first"},
          %{id: "import", label: "Import data", patch: "?page=import"}
        ]
      },
      %{
        id: "sales",
        label: "Sales",
        icon: "shopping-cart",
        children: [
          %{id: "new_order", label: "New order", patch: "?page=new_order"},
          %{id: "returns", label: "Returns", patch: "?page=returns"},
          %{id: "delivery", label: "Delivery", patch: "?page=delivery"}
        ]
      },
      %{
        id: "money",
        label: "Payments",
        icon: "credit-card",
        children: [
          %{id: "cash", label: "Cash", patch: "?page=cash"},
          %{id: "phone_pay", label: "By phone", patch: "?page=phone_pay"},
          %{id: "refunds", label: "Refunds", patch: "?page=refunds"}
        ]
      },
      %{
        id: "people",
        label: "People",
        icon: "users",
        children: [
          %{id: "roles", label: "Roles", patch: "?page=roles"},
          %{id: "invites", label: "Invitations", patch: "?page=invites"}
        ]
      },
      %{id: "help", label: "Help", icon: "life-buoy", patch: "?page=help"}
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

func openSidebarDropdownBasic() Example { return &sidebarDropdownExample{page: "first"} }

type sidebarDropdownExample struct {
	page    string
	loading bool
}

func (s *sidebarDropdownExample) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "first"
	}
}

templ (s *sidebarDropdownExample) view() {
	{{
		var items []ui.SidebarNavItem
		var note func(ui.SidebarContext) templ.Component
		if !s.loading {
			items = sidebarDropdownItems(ctx)
			note = sidebarDropdownNote
		}
	}}
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarDropdown(ui.SidebarDropdownProps{
			ID:           "example-app",
			Brand:        "Handbook",
			BrandNote:    "For the whole team",
			BrandIcon:    "scroll-text",
			Items:        items,
			Current:      s.page,
			Loading:      s.loading,
			NoShortcut:   s.loading,
			NoCookie:     s.loading,
			Note:         note,
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		}) {
			<article class="max-w-prose space-y-4 text-sm leading-relaxed">
				<h1 class="text-xl font-semibold tracking-tight">First steps</h1>
				<p class="text-muted-foreground">
					Three things to do on your first day, in about ten minutes.
				</p>
				<h2 class="pt-2 font-medium">Add what you sell</h2>
				<p>
					Give each product a name and a price. You can add pictures later.
				</p>
				<h2 class="pt-2 font-medium">Invite the people you work with</h2>
				<p>
					Each person gets a sign-in of their own, so you always know who did what.
				</p>
				<h2 class="pt-2 font-medium">Make a first order</h2>
				<p>Try it with a small one. A test order can be deleted.</p>
			</article>
		}
	</div>
}

func sidebarDropdownItems(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{
			ID:    "start",
			Label: "Getting started",
			Icon:  "folder",
			Children: []ui.SidebarNavItem{
				{ID: "install", Label: "Installation", Patch: "?page=install"},
				{ID: "first", Label: "First steps", Patch: "?page=first"},
				{ID: "import", Label: "Import data", Patch: "?page=import"},
			},
		},
		{
			ID:    "sales",
			Label: "Sales",
			Icon:  "shopping-cart",
			Children: []ui.SidebarNavItem{
				{ID: "new_order", Label: "New order", Patch: "?page=new_order"},
				{ID: "returns", Label: "Returns", Patch: "?page=returns"},
				{ID: "delivery", Label: "Delivery", Patch: "?page=delivery"},
			},
		},
		{
			ID:    "money",
			Label: "Payments",
			Icon:  "credit-card",
			Children: []ui.SidebarNavItem{
				{ID: "cash", Label: "Cash", Patch: "?page=cash"},
				{ID: "phone_pay", Label: "By phone", Patch: "?page=phone_pay"},
				{ID: "refunds", Label: "Refunds", Patch: "?page=refunds"},
			},
		},
		{
			ID:    "people",
			Label: "People",
			Icon:  "users",
			Children: []ui.SidebarNavItem{
				{ID: "roles", Label: "Roles", Patch: "?page=roles"},
				{ID: "invites", Label: "Invitations", Patch: "?page=invites"},
			},
		},
		{ID: "help", Label: "Help", Icon: "life-buoy", Patch: "?page=help"},
	}
}

templ sidebarDropdownNote(_ ui.SidebarContext) {
	<div class="grid gap-2 rounded-lg border bg-background p-3 text-sm">
		<p class="font-medium">What is new</p>
		<p class="text-xs text-muted-foreground">
			Get one short email a month.
		</p>
		@ui.Button(ui.ButtonProps{Size: "sm", Class: "max-md:h-10"}) {
			Sign me up
		}
	</div>
}
```

## Installation

```bash
mix moja_ui.add sidebar_dropdown
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Examples

### While the menu loads

```elixir
defmodule MyAppWeb.SidebarDropdownLoading do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarDropdown

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "first")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_dropdown
        id={"#{@id}-app"}
        brand="Handbook"
        brand_note="For the whole team"
        brand_icon="scroll-text"
        items={[]}
        current={@page}
        loading
        shortcut={false}
        cookie={false}
        class="h-full min-h-0 [&>main]:overflow-auto"
        sidebar_class="absolute h-full"
      >
        <article class="max-w-prose space-y-4 text-sm leading-relaxed">
          <h1 class="text-xl font-semibold tracking-tight">First steps</h1>
          <p class="text-muted-foreground">
            Three things to do on your first day, in about ten minutes.
          </p>
          <h2 class="pt-2 font-medium">Add what you sell</h2>
          <p>
            Give each product a name and a price. You can add pictures later.
          </p>
          <h2 class="pt-2 font-medium">Invite the people you work with</h2>
          <p>
            Each person gets a sign-in of their own, so you always know who did what.
          </p>
          <h2 class="pt-2 font-medium">Make a first order</h2>
          <p>Try it with a small one. A test order can be deleted.</p>
        </article>
      </.sidebar_dropdown>
    </div>
    """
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

func openSidebarDropdownLoading() Example {
	return &sidebarDropdownExample{page: "first", loading: true}
}

type sidebarDropdownExample struct {
	page    string
	loading bool
}

func (s *sidebarDropdownExample) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "first"
	}
}

templ (s *sidebarDropdownExample) view() {
	{{
		var items []ui.SidebarNavItem
		var note func(ui.SidebarContext) templ.Component
		if !s.loading {
			items = sidebarDropdownItems(ctx)
			note = sidebarDropdownNote
		}
	}}
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarDropdown(ui.SidebarDropdownProps{
			ID:           "example-app",
			Brand:        "Handbook",
			BrandNote:    "For the whole team",
			BrandIcon:    "scroll-text",
			Items:        items,
			Current:      s.page,
			Loading:      s.loading,
			NoShortcut:   s.loading,
			NoCookie:     s.loading,
			Note:         note,
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		}) {
			<article class="max-w-prose space-y-4 text-sm leading-relaxed">
				<h1 class="text-xl font-semibold tracking-tight">First steps</h1>
				<p class="text-muted-foreground">
					Three things to do on your first day, in about ten minutes.
				</p>
				<h2 class="pt-2 font-medium">Add what you sell</h2>
				<p>
					Give each product a name and a price. You can add pictures later.
				</p>
				<h2 class="pt-2 font-medium">Invite the people you work with</h2>
				<p>
					Each person gets a sign-in of their own, so you always know who did what.
				</p>
				<h2 class="pt-2 font-medium">Make a first order</h2>
				<p>Try it with a small one. A test order can be deleted.</p>
			</article>
		}
	</div>
}

func sidebarDropdownItems(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{
			ID:    "start",
			Label: "Getting started",
			Icon:  "folder",
			Children: []ui.SidebarNavItem{
				{ID: "install", Label: "Installation", Patch: "?page=install"},
				{ID: "first", Label: "First steps", Patch: "?page=first"},
				{ID: "import", Label: "Import data", Patch: "?page=import"},
			},
		},
		{
			ID:    "sales",
			Label: "Sales",
			Icon:  "shopping-cart",
			Children: []ui.SidebarNavItem{
				{ID: "new_order", Label: "New order", Patch: "?page=new_order"},
				{ID: "returns", Label: "Returns", Patch: "?page=returns"},
				{ID: "delivery", Label: "Delivery", Patch: "?page=delivery"},
			},
		},
		{
			ID:    "money",
			Label: "Payments",
			Icon:  "credit-card",
			Children: []ui.SidebarNavItem{
				{ID: "cash", Label: "Cash", Patch: "?page=cash"},
				{ID: "phone_pay", Label: "By phone", Patch: "?page=phone_pay"},
				{ID: "refunds", Label: "Refunds", Patch: "?page=refunds"},
			},
		},
		{
			ID:    "people",
			Label: "People",
			Icon:  "users",
			Children: []ui.SidebarNavItem{
				{ID: "roles", Label: "Roles", Patch: "?page=roles"},
				{ID: "invites", Label: "Invitations", Patch: "?page=invites"},
			},
		},
		{ID: "help", Label: "Help", Icon: "life-buoy", Patch: "?page=help"},
	}
}

templ sidebarDropdownNote(_ ui.SidebarContext) {
	<div class="grid gap-2 rounded-lg border bg-background p-3 text-sm">
		<p class="font-medium">What is new</p>
		<p class="text-xs text-muted-foreground">
			Get one short email a month.
		</p>
		@ui.Button(ui.ButtonProps{Size: "sm", Class: "max-md:h-10"}) {
			Sign me up
		}
	</div>
}
```

## About

A block. The frame is `sidebar_simple`'s. Each item with `children` is one
row that opens its pages in a `dropdown_menu`: beside the sidebar, or from
below on a phone. The sidebar stays short however many pages there are.

    <.sidebar_dropdown id="app" brand="Handbook" items={@items} current={@page}>
      <:note>…a small card at the bottom…</:note>
      …the page…
    </.sidebar_dropdown>

The items are as on `sidebar_submenus`. The row of the current page is
marked, and in its menu the page has a tick.

## API Reference

### `<.sidebar_dropdown>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | Part ids are derived from it. The sidebar is `<id>-sidebar`. |
| `items` (Required) | `list` | `—` | `%{id: …, label: …, icon: …}` maps with `navigate`, `patch` or `href`, or with `children`: a list of the same. |
| `current` | `any` | `nil` | The `id` of the item of the page being shown. |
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
| `note` |  | A small card at the bottom of the sidebar. `:let` gives the sidebar's `%{mobile, suffix}`. |

## API Reference (Go)

### `ui.SidebarDropdown`

`SidebarDropdown(p SidebarDropdownProps)`

SidebarDropdown renders an app page with a short sidebar whose sections open as dropdown menus.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | Part ids are derived from it. The sidebar is `<id>-sidebar`. |
| `Items` | `[]SidebarNavItem` |  |
| `Current` | `string` | The `id` of the item of the page being shown. |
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
| `Note` | `func(SidebarContext) templ.Component` | Note renders a small card at the bottom of the sidebar. |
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
