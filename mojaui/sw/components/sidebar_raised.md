# Sidebar Raised

Ukurasa wa programu ulioinuliwa kama karatasi juu ya eneo la menyu ya pembeni, na msaada chini.

```elixir
defmodule MyAppWeb.SidebarRaisedBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarRaised
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.DataList
  import MyAppWeb.Components.UI.Stat
  import MyAppWeb.Components.UI.Button

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "overview")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_raised
        id={"#{@id}-app"}
        brand="Workspace"
        brand_note="Main branch"
        groups={groups()}
        secondary={secondary()}
        current={@page}
        user={user()}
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
        <h1 class="text-xl font-semibold tracking-tight">Overview</h1>
        <.stat_band cols={3}>
          <.stat label="Orders today" value={48} delta="12%" delta_dir="up" />
          <.stat
            label="Waiting"
            value={7}
            delta="3%"
            delta_dir="down"
            delta_good="down"
          />
          <.stat label="Sales" prefix="TZS" value="1,284,000" />
        </.stat_band>
        <section class="space-y-1">
          <div class="flex items-center justify-between gap-4">
            <h2 class="text-sm font-medium">Recent</h2>
            <.button variant="ghost" size="sm" class="max-sm:h-10" patch="?page=orders">See all</.button>
          </div>
          <.data_list id={"#{@id}-recent"} framed={false}>
            <.data_list_item
              class="px-0"
              title="Asha K."
              value="42,000"
              sub="Paid by phone, 10:42"
            />
            <.data_list_item
              class="px-0"
              title="Neema J."
              value="96,000"
              sub="Paid in cash, 10:05"
            />
            <.data_list_item
              class="px-0"
              title="Juma R."
              value="27,000"
              sub="Waiting for payment"
            />
            <.data_list_item
              class="px-0"
              title="Rehema S."
              value="64,500"
              sub="Paid in cash, 09:20"
            />
          </.data_list>
        </section>
      </.sidebar_raised>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp secondary do
    [
      %{
        id: "support",
        label: "Help",
        icon: "life-buoy",
        patch: "?page=support"
      },
      %{
        id: "feedback",
        label: "Send feedback",
        icon: "send",
        patch: "?page=feedback"
      }
    ]
  end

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
            id: "stock",
            label: "Store room",
            icon: "package",
            children: [
              %{id: "products", label: "Products", patch: "?page=products"},
              %{
                id: "suppliers",
                label: "Suppliers",
                patch: "?page=suppliers"
              }
            ]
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

func openSidebarRaisedBasic() Example { return &sidebarRaisedBasic{page: "overview"} }

type sidebarRaisedBasic struct{ page string }

func (s *sidebarRaisedBasic) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "overview"
	}
}

templ (s *sidebarRaisedBasic) view() {
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarRaised(ui.SidebarRaisedProps{
			ID:           "example-app",
			Brand:        "Workspace",
			BrandNote:    "Main branch",
			Groups:       sidebarRaisedGroups(ctx),
			Secondary:    sidebarRaisedSecondary(ctx),
			Current:      s.page,
			User:         sidebarRaisedUser(ctx),
			AccountMenu:  sidebarRaisedAccountMenu(),
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		}) {
			<h1 class="text-xl font-semibold tracking-tight">Overview</h1>
			@ui.StatBand(ui.StatBandProps{Cols: 3}) {
				@ui.Stat(ui.StatProps{Label: "Orders today", Value: 48, Delta: "12%", DeltaDir: "up"})
				@ui.Stat(ui.StatProps{Label: "Waiting", Value: 7, Delta: "3%", DeltaDir: "down", DeltaGood: "down"})
				@ui.Stat(ui.StatProps{Label: "Sales", Prefix: "TZS", Value: "1,284,000"})
			}
			<section class="space-y-1">
				<div class="flex items-center justify-between gap-4">
					<h2 class="text-sm font-medium">Recent</h2>
					@ui.Button(ui.ButtonProps{Variant: "ghost", Size: "sm", Class: "max-sm:h-10", Patch: "?page=orders"}) {
						See all
					}
				</div>
				@ui.DataList(ui.DataListProps{ID: "example-recent", Unframed: true}) {
					@ui.DataListItem(ui.DataListItemProps{Class: "px-0", Title: "Asha K.", Value: "42,000", Sub: "Paid by phone, 10:42"})
					@ui.DataListItem(ui.DataListItemProps{Class: "px-0", Title: "Neema J.", Value: "96,000", Sub: "Paid in cash, 10:05"})
					@ui.DataListItem(ui.DataListItemProps{Class: "px-0", Title: "Juma R.", Value: "27,000", Sub: "Waiting for payment"})
					@ui.DataListItem(ui.DataListItemProps{Class: "px-0", Title: "Rehema S.", Value: "64,500", Sub: "Paid in cash, 09:20"})
				}
			</section>
		}
	</div>
}

func sidebarRaisedUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

func sidebarRaisedSecondary(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{ID: "support", Label: "Help", Icon: "life-buoy", Patch: "?page=support"},
		{ID: "feedback", Label: "Send feedback", Icon: "send", Patch: "?page=feedback"},
	}
}

func sidebarRaisedGroups(ctx context.Context) []ui.SidebarNavGroup {
	return []ui.SidebarNavGroup{
		{
			ID:    "work",
			Label: "Work",
			Items: []ui.SidebarNavItem{
				{ID: "overview", Label: "Overview", Icon: "layout-dashboard", Patch: "?page=overview"},
				{ID: "orders", Label: "Orders", Icon: "list-checks", Patch: "?page=orders", Count: "3"},
				{
					ID:    "stock",
					Label: "Store room",
					Icon:  "package",
					Children: []ui.SidebarNavItem{
						{ID: "products", Label: "Products", Patch: "?page=products"},
						{ID: "suppliers", Label: "Suppliers", Patch: "?page=suppliers"},
					},
				},
				{ID: "customers", Label: "Customers", Icon: "users", Patch: "?page=customers"},
			},
		},
		{
			ID:    "talk",
			Label: "Talk",
			Items: []ui.SidebarNavItem{
				{ID: "calls", Label: "Calls", Icon: "phone", Patch: "?page=calls"},
				{ID: "messages", Label: "Messages", Icon: "mail", Patch: "?page=messages", Count: "5"},
			},
		},
	}
}

templ sidebarRaisedAccountMenu() {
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

## Usakinishaji

```bash
mix moja_ui.add sidebar_raised
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Mifano

### Wakati menyu inapakia

```elixir
defmodule MyAppWeb.SidebarRaisedLoading do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarRaised
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Skeleton

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "overview")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_raised
        id={"#{@id}-app"}
        brand="Workspace"
        brand_note="Main branch"
        groups={[]}
        secondary={secondary()}
        current={@page}
        user={user()}
        loading
        breadcrumb={[%{label: "Overview"}]}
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
        <div aria-hidden="true" class="grid gap-6">
          <.skeleton class="h-7 w-40" />
          <div class="grid gap-6 md:grid-cols-3">
            <.skeleton :for={_ <- 1..3} class="h-16" />
          </div>
          <.skeleton class="h-64" />
        </div>
      </.sidebar_raised>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp secondary do
    [
      %{
        id: "support",
        label: "Help",
        icon: "life-buoy",
        patch: "?page=support"
      },
      %{
        id: "feedback",
        label: "Send feedback",
        icon: "send",
        patch: "?page=feedback"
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

func openSidebarRaisedLoading() Example { return &sidebarRaisedLoading{page: "overview"} }

type sidebarRaisedLoading struct{ page string }

func (s *sidebarRaisedLoading) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "overview"
	}
}

templ (s *sidebarRaisedLoading) view() {
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarRaised(ui.SidebarRaisedProps{
			ID:           "example-app",
			Brand:        "Workspace",
			BrandNote:    "Main branch",
			Secondary:    sidebarRaisedSecondary(ctx),
			Current:      s.page,
			User:         sidebarRaisedUser(ctx),
			Loading:      true,
			Breadcrumb:   []ui.PagePathItem{{Label: "Overview"}},
			NoShortcut:   true,
			NoCookie:     true,
			AccountMenu:  sidebarRaisedAccountMenu(),
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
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

func sidebarRaisedUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

func sidebarRaisedSecondary(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{ID: "support", Label: "Help", Icon: "life-buoy", Patch: "?page=support"},
		{ID: "feedback", Label: "Send feedback", Icon: "send", Patch: "?page=feedback"},
	}
}

templ sidebarRaisedAccountMenu() {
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

## Kuhusu

Sehemu tayari. Fremu ni ya `sidebar_simple` kwa mwonekano wa `inset` wa menyu ya pembeni: menyu na eneo linalozunguka ukurasa ni rangi moja, na ukurasa umelala juu yake wenye pembe za mviringo. Vipengele viko katika makundi yenye kichwa, vinaweza kuwa na ngazi ya pili, na `secondary` ina viungo vidogo vya chini.

Kundi ni `%{id: "work", label: "Kazi", items: [...]}`, na vipengele ni kama kwenye `sidebar_submenus`; `label` si lazima.

## Marejeo ya API

### `<.sidebar_raised>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya sehemu zake vinatokana nayo. Menyu ya pembeni ni `<id>-sidebar`. |
| `groups` (Inahitajika) | `list` | `—` | ramani `%{id: …, label: …, items: […]}`. Vipengele ni kama kwenye `sidebar_submenus`. |
| `current` | `any` | `nil` | `id` ya kipengele cha ukurasa unaoonyeshwa. |
| `secondary` | `list` | `[]` | viungo vidogo vya chini: `%{id: …, label: …, icon: …}` zenye `navigate`, `patch` au `href`. |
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

## Marejeo ya API (Go)

### `ui.SidebarRaised`

`SidebarRaised(p SidebarRaisedProps)`

SidebarRaised renders a page raised as an inset card beside a grouped sidebar.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | vitambulisho vya sehemu zake vinatokana nayo. Menyu ya pembeni ni `<id>-sidebar`. |
| `Groups` | `[]SidebarNavGroup` |  |
| `Current` | `string` | `id` ya kipengele cha ukurasa unaoonyeshwa. |
| `Secondary` | `[]SidebarNavItem` |  |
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
| `Class` | `string` | madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SidebarNavGroup`

SidebarNavGroup is a labelled group of navigation items.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Label` | `string` |  |
| `Items` | `[]SidebarNavItem` |  |
| `Closed` | `bool` | Closed starts a collapsible group collapsed (false = expanded, the default). |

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

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Ctrl + B`, `⌘ + B` | Inakunja au kufungua menyu ya pembeni; kwenye simu, inafungua au kufunga paneli |
| `Tab` | Inapita kitufe cha menyu, njia ya ukurasa, viungo vya menyu na kitufe cha akaunti |
| `Enter`, `Space` | Kwenye kitufe cha akaunti, inafungua menyu yake |
| `Escape` | Inafunga menyu ya akaunti, au paneli kwenye simu |
