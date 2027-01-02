# Sidebar Dropdown

Ukurasa wa programu wenye menyu fupi ya pembeni ambayo sehemu zake zinafunguka kama menyu kando yake.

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

## Usakinishaji

```bash
mix moja_ui.add sidebar_dropdown
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Mifano

### Wakati menyu inapakia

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

## Kuhusu

Sehemu tayari. Fremu ni ya `sidebar_simple`. Kila kipengele chenye `children` ni mstari mmoja unaofungua kurasa zake katika `dropdown_menu`: kando ya menyu ya pembeni, au chini yake kwenye simu. Menyu ya pembeni inabaki fupi hata kurasa zikiwa nyingi.

Vipengele ni kama kwenye `sidebar_submenus`. Mstari wa ukurasa wa sasa una alama, na ndani ya menyu yake ukurasa una tiki.

## Marejeo ya API

### `<.sidebar_dropdown>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya sehemu zake vinatokana nayo. Menyu ya pembeni ni `<id>-sidebar`. |
| `items` (Inahitajika) | `list` | `—` | ramani `%{id: …, label: …, icon: …}` zenye `navigate`, `patch` au `href`, au zenye `children`: orodha ya namna hiyohiyo. |
| `current` | `any` | `nil` | `id` ya kipengele cha ukurasa unaoonyeshwa. |
| `loading` | `boolean` | `false` | vishika-nafasi mahali pa menyu. |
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
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele cha juu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `account_menu` |  | `dropdown_menu_item` za kitufe cha akaunti. |
| `actions` |  | vitufe mwishoni mwa kichwa. |
| `inner_block` (Inahitajika) |  | ukurasa. |
| `note` |  | kadi ndogo chini ya menyu ya pembeni. `:let` inatoa `%{mobile, suffix}` ya menyu ya pembeni. |

## Marejeo ya API (Go)

### `ui.SidebarDropdown`

`SidebarDropdown(p SidebarDropdownProps)`

SidebarDropdown renders an app page with a short sidebar whose sections open as dropdown menus.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | vitambulisho vya sehemu zake vinatokana nayo. Menyu ya pembeni ni `<id>-sidebar`. |
| `Items` | `[]SidebarNavItem` |  |
| `Current` | `string` | `id` ya kipengele cha ukurasa unaoonyeshwa. |
| `Loading` | `bool` | vishika-nafasi mahali pa menyu. |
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
| `AccountMenu` | `templ.Component` |  |
| `Actions` | `templ.Component` | vitufe mwishoni mwa kichwa. |
| `Note` | `func(SidebarContext) templ.Component` | Note renders a small card at the bottom of the sidebar. |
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
