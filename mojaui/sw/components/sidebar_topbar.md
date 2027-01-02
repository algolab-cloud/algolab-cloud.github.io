# Sidebar Topbar

Ukurasa wa programu wenye upau mmoja juu, na menyu ya pembeni na ukurasa chini yake.

```elixir
defmodule MyAppWeb.SidebarTopbarBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarTopbar
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.DataList
  import MyAppWeb.Components.UI.Stat
  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, q: "")}

  @impl true
  def handle_event("search", %{"q" => q}, socket), do: {:noreply, assign(socket, q: q)}

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "overview")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_topbar
        id={"#{@id}-app"}
        brand="Workspace"
        items={found(@q)}
        secondary={secondary()}
        current={@page}
        user={user()}
        search={@q}
        on_search="search"
        target={@myself}
        class="h-full min-h-0 [&>div]:overflow-hidden [&_[data-slot=sidebar-inset]]:overflow-auto"
        sidebar_class="absolute h-[calc(100%-var(--header-height))]!"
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
      </.sidebar_topbar>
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

  # An example only: a host may search everything it has.
  defp found(q) do
    q = String.downcase(q)

    Enum.filter(items(), fn item ->
      Enum.any?([item | item[:children] || []], &String.contains?(String.downcase(&1.label), q))
    end)
  end

  defp items do
    [
      %{
        id: "work",
        label: "Work",
        icon: "layout-dashboard",
        children: [
          %{id: "overview", label: "Overview", patch: "?page=overview"},
          %{id: "orders", label: "Orders", patch: "?page=orders"},
          %{id: "reports", label: "Reports", patch: "?page=reports"}
        ]
      },
      %{
        id: "stock",
        label: "Store room",
        icon: "package",
        children: [
          %{id: "products", label: "Products", patch: "?page=products"},
          %{id: "suppliers", label: "Suppliers", patch: "?page=suppliers"}
        ]
      },
      %{
        id: "messages",
        label: "Messages",
        icon: "mail",
        patch: "?page=messages",
        count: 5
      },
      %{
        id: "setup",
        label: "Settings",
        icon: "settings",
        children: [
          %{id: "general", label: "General", patch: "?page=general"},
          %{id: "members", label: "Members", patch: "?page=members"},
          %{id: "billing", label: "Billing", patch: "?page=billing"}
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
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSidebarTopbarBasic() Example { return &sidebarTopbarBasic{page: "overview"} }

type sidebarTopbarBasic struct {
	page string
	q    string
}

func (s *sidebarTopbarBasic) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "overview"
	}
}

func (s *sidebarTopbarBasic) handle(e *Event) {
	if e.Name == "search" {
		s.q = e.get("q")
	}
}

templ (s *sidebarTopbarBasic) view() {
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarTopbar(ui.SidebarTopbarProps{
			ID:           "example-app",
			Brand:        "Workspace",
			Items:        sidebarTopbarFound(sidebarTopbarItems(ctx), s.q),
			Secondary:    sidebarTopbarSecondary(ctx),
			Current:      s.page,
			User:         sidebarTopbarUser(ctx),
			Search:       &s.q,
			OnSearch:     moja.Post("search"),
			AccountMenu:  sidebarTopbarAccountMenu(),
			Class:        "h-full min-h-0 [&>div]:overflow-hidden [&_[data-slot=sidebar-inset]]:overflow-auto",
			SidebarClass: "absolute h-[calc(100%-var(--header-height))]!",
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

func sidebarTopbarUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

func sidebarTopbarSecondary(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{ID: "support", Label: "Help", Icon: "life-buoy", Patch: "?page=support"},
		{ID: "feedback", Label: "Send feedback", Icon: "send", Patch: "?page=feedback"},
	}
}

func sidebarTopbarItems(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{
			ID:    "work",
			Label: "Work",
			Icon:  "layout-dashboard",
			Children: []ui.SidebarNavItem{
				{ID: "overview", Label: "Overview", Patch: "?page=overview"},
				{ID: "orders", Label: "Orders", Patch: "?page=orders"},
				{ID: "reports", Label: "Reports", Patch: "?page=reports"},
			},
		},
		{
			ID:    "stock",
			Label: "Store room",
			Icon:  "package",
			Children: []ui.SidebarNavItem{
				{ID: "products", Label: "Products", Patch: "?page=products"},
				{ID: "suppliers", Label: "Suppliers", Patch: "?page=suppliers"},
			},
		},
		{ID: "messages", Label: "Messages", Icon: "mail", Patch: "?page=messages", Count: "5"},
		{
			ID:    "setup",
			Label: "Settings",
			Icon:  "settings",
			Children: []ui.SidebarNavItem{
				{ID: "general", Label: "General", Patch: "?page=general"},
				{ID: "members", Label: "Members", Patch: "?page=members"},
				{ID: "billing", Label: "Billing", Patch: "?page=billing"},
			},
		},
	}
}

func sidebarTopbarFound(items []ui.SidebarNavItem, q string) []ui.SidebarNavItem {
	q = strings.ToLower(q)
	var out []ui.SidebarNavItem
	for _, item := range items {
		matched := strings.Contains(strings.ToLower(item.Label), q)
		for _, child := range item.Children {
			if strings.Contains(strings.ToLower(child.Label), q) {
				matched = true
				break
			}
		}
		if matched {
			out = append(out, item)
		}
	}
	return out
}

templ sidebarTopbarAccountMenu() {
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
mix moja_ui.add sidebar_topbar
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Mifano

### Wakati menyu inapakia

```elixir
defmodule MyAppWeb.SidebarTopbarLoading do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarTopbar
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Skeleton

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "overview")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_topbar
        id={"#{@id}-app"}
        brand="Workspace"
        items={[]}
        secondary={secondary()}
        current={@page}
        user={user()}
        loading
        breadcrumb={[%{label: "Overview"}]}
        shortcut={false}
        cookie={false}
        class="h-full min-h-0 [&>div]:overflow-hidden [&_[data-slot=sidebar-inset]]:overflow-auto"
        sidebar_class="absolute h-[calc(100%-var(--header-height))]!"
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
      </.sidebar_topbar>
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

func openSidebarTopbarLoading() Example { return &sidebarTopbarLoading{page: "overview"} }

type sidebarTopbarLoading struct{ page string }

func (s *sidebarTopbarLoading) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "overview"
	}
}

templ (s *sidebarTopbarLoading) view() {
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarTopbar(ui.SidebarTopbarProps{
			ID:           "example-app",
			Brand:        "Workspace",
			Secondary:    sidebarTopbarSecondary(ctx),
			Current:      s.page,
			User:         sidebarTopbarUser(ctx),
			Loading:      true,
			Breadcrumb:   []ui.PagePathItem{{Label: "Overview"}},
			NoShortcut:   true,
			NoCookie:     true,
			AccountMenu:  sidebarTopbarAccountMenu(),
			Class:        "h-full min-h-0 [&>div]:overflow-hidden [&_[data-slot=sidebar-inset]]:overflow-auto",
			SidebarClass: "absolute h-[calc(100%-var(--header-height))]!",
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

func sidebarTopbarUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

func sidebarTopbarSecondary(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{ID: "support", Label: "Help", Icon: "life-buoy", Patch: "?page=support"},
		{ID: "feedback", Label: "Send feedback", Icon: "send", Patch: "?page=feedback"},
	}
}

templ sidebarTopbarAccountMenu() {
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

Sehemu tayari. Upau unabaki wakati ukurasa unasogea na una kitufe cha menyu ya pembeni, jina la programu, njia, utafutaji na vitufe vyako. Menyu ni ile ya `sidebar_submenus`, na viungo vya `secondary` chini.

Urefu wa upau ni `--header-height` (3.5rem). Kuweka kitu chako chini yake, tumia `top-(--header-height)`.

## Marejeo ya API

### `<.sidebar_topbar>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya sehemu zake vinatokana nayo. Menyu ya pembeni ni `<id>-sidebar`. |
| `items` (Inahitajika) | `list` | `—` | kama kwenye `sidebar_submenus`. |
| `current` | `any` | `nil` | `id` ya kipengele cha ukurasa unaoonyeshwa. |
| `secondary` | `list` | `[]` | viungo vidogo vya chini: `%{id: …, label: …, icon: …}` zenye `navigate`, `patch` au `href`. |
| `search` | `string` | `nil` | kinachoandikwa kwenye utafutaji. `nil` inaacha utafutaji. |
| `on_search` | `any` | `nil` | `phx-change` ya utafutaji. Hutuma `q`. |
| `search_label` | `string` | `nil` | jina la utafutaji. Chaguo-msingi ni "Tafuta". |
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

### `ui.SidebarTopbar`

`SidebarTopbar(p SidebarTopbarProps)`

SidebarTopbar renders a page with one sticky bar across the top and a sidebar beneath it.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | vitambulisho vya sehemu zake vinatokana nayo. Menyu ya pembeni ni `<id>-sidebar`. |
| `Items` | `[]SidebarNavItem` |  |
| `Current` | `string` | `id` ya kipengele cha ukurasa unaoonyeshwa. |
| `Secondary` | `[]SidebarNavItem` |  |
| `Search` | `*string` | Search is the current query; nil omits the search box. |
| `OnSearch` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
| `SearchLabel` | `string` | jina la utafutaji. Chaguo-msingi ni "Tafuta". |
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
