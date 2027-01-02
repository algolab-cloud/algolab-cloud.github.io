# Sidebar

Menyu ya pembeni ya programu, yenye makundi, idadi na ukurasa wa sasa, inayojikunja kuwa safu ya aikoni au kutoka nje ya ukurasa, inayohifadhi hali yake kwenye kuki, na inayokuwa paneli kwenye simu.

```elixir
defmodule MyAppWeb.SidebarApp do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Sidebar
  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Separator

  # An admin app's sidebar: a brand row and an organisation card at the top,
  # grouped links with counts, the current page, an icon rail, and the
  # signed-in person's menu at the bottom. On a phone it is a sheet.
  #
  # The frame stands in for the browser window: `transform-gpu` makes it the
  # box the fixed sidebar is placed in, and the sidebar takes `absolute
  # h-full` in place of `fixed h-svh`. A real app drops the frame and those
  # two classes.
  @impl true
  def mount(socket), do: {:ok, assign(socket, open: true, changes: 0, page: "overview")}

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, Map.drop(assigns, [:params]))

    socket =
      case assigns do
        %{params: params} -> assign(socket, :page, page(params))
        _ -> socket
      end

    {:ok, socket}
  end

  @impl true
  def handle_event("open_change", %{"open" => open}, socket) do
    {:noreply, assign(socket, open: open, changes: socket.assigns.changes + 1)}
  end

  def handle_event("server_toggle", _params, socket) do
    {:noreply, update(socket, :open, &(!&1))}
  end

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns,
        groups: groups(),
        org_initials: "AC",
        user_initials: "AM",
        user_email: "alex@example.com"
      )

    ~H"""
    <div
      id={@id}
      class="relative h-[max(40rem,calc(100svh-3rem))] w-full transform-gpu overflow-hidden rounded-xl border"
    >
      <.sidebar_provider
        class="h-full min-h-0"
        style="--sidebar-width: 16.25rem; --sidebar: var(--background); --sidebar-accent: var(--accent);"
      >
        <.sidebar
          :let={sb}
          id="app-sidebar"
          collapsible="icon"
          open={@open}
          on_open_change="open_change"
          target={@myself}
          label="Main menu"
          class="absolute h-full"
        >
          <.sidebar_header class="gap-1 p-3 pb-1 group-data-[collapsible=icon]:p-2">
            <div class="flex items-center gap-2.5 px-2.5 pt-1.5 pb-2 group-data-[collapsible=icon]:hidden">
              <span class="text-lg font-semibold tracking-tight">Acme</span>
              <.badge variant="secondary" class="text-[10px] tracking-wider uppercase">
                Admin
              </.badge>
            </div>
            <div class="flex items-center gap-2.5 rounded-md border px-2.5 py-2 group-data-[collapsible=icon]:border-transparent group-data-[collapsible=icon]:p-0">
              <span class="grid size-7 shrink-0 place-items-center rounded-md bg-muted text-[11px] font-bold">
                {@org_initials}
              </span>
              <div class="min-w-0 group-data-[collapsible=icon]:hidden">
                <p class="truncate text-[13px] leading-tight font-semibold">
                  Acme Inc
                </p>
                <p class="truncate text-xs text-muted-foreground">
                  Business · 0700 000 100
                </p>
              </div>
            </div>
          </.sidebar_header>

          <.sidebar_content class="gap-0 px-1 group-data-[collapsible=icon]:px-0">
            <nav aria-label="Main menu" class="contents">
              <%= for {group, i} <- Enum.with_index(@groups) do %>
                <.sidebar_separator :if={i > 0} class="mx-3 my-2" />
                <.sidebar_group class="py-1">
                  <.sidebar_group_label class="text-[13px]">{group.label}</.sidebar_group_label>
                  <.sidebar_menu>
                    <.sidebar_menu_item :for={item <- group.items}>
                      <.sidebar_menu_button
                        id={"nav-#{item.id}" <> sb.suffix}
                        patch={"?page=#{item.id}"}
                        current={@page == item.id}
                        tooltip={item.label}
                        class="h-9 gap-2.5 px-2.5 text-muted-foreground hover:bg-transparent hover:text-foreground data-[active=true]:text-foreground data-[active=true]:hover:bg-sidebar-accent"
                      >
                        <.icon name={item.icon} />
                        <span>{item.label}</span>
                      </.sidebar_menu_button>
                      <.sidebar_menu_badge
                        :if={item[:count]}
                        class="top-2 end-2 font-mono text-[11px] font-normal text-muted-foreground"
                      >
                        {item.count}
                      </.sidebar_menu_badge>
                    </.sidebar_menu_item>
                  </.sidebar_menu>
                </.sidebar_group>
              <% end %>
            </nav>
          </.sidebar_content>

          <.sidebar_footer class="mx-3 border-t border-sidebar-border px-0 pt-2 group-data-[collapsible=icon]:mx-2">
            <.sidebar_menu>
              <.sidebar_menu_item>
                <.dropdown_menu id={"user-menu" <> sb.suffix} class="block w-full">
                  <.dropdown_menu_trigger class="flex w-full">
                    <.sidebar_menu_button
                      id={"user-button" <> sb.suffix}
                      size="lg"
                      class="gap-2.5 px-2"
                    >
                      <span class="grid size-7 shrink-0 place-items-center rounded-full bg-muted text-[11px] font-semibold">
                        {@user_initials}
                      </span>
                      <span class="grid min-w-0 flex-1 text-start leading-tight">
                        <span class="truncate text-[13px] font-medium">
                          Alex Morgan
                        </span>
                        <span class="truncate text-xs text-muted-foreground">{@user_email}</span>
                      </span>
                      <.icon name="chevrons-up-down" class="ms-auto size-3.5" />
                    </.sidebar_menu_button>
                  </.dropdown_menu_trigger>
                  <.dropdown_menu_content side="top" class="w-56">
                    <.dropdown_menu_label class="text-xs font-normal text-muted-foreground">
                      {@user_email}
                    </.dropdown_menu_label>
                    <.dropdown_menu_item patch="?page=settings">
                      <.icon name="settings" />Settings
                    </.dropdown_menu_item>
                    <.dropdown_menu_item>
                      <.icon name="log-out" />Log out
                    </.dropdown_menu_item>
                  </.dropdown_menu_content>
                </.dropdown_menu>
              </.sidebar_menu_item>
            </.sidebar_menu>
          </.sidebar_footer>
          <.sidebar_rail />
        </.sidebar>

        <.sidebar_inset tag="div" class="min-w-0">
          <header class="flex h-14 shrink-0 items-center gap-2 border-b px-4">
            <.sidebar_trigger for="app-sidebar" class="-ms-1" />
            <.separator orientation="vertical" class="me-2 max-h-4" />
            <h2 id="app-page-title" class="text-sm font-medium">{page_label(@page)}</h2>
            <.button
              id="app-server-toggle"
              variant="outline"
              size="sm"
              class="ms-auto"
              phx-click="server_toggle"
              phx-target={@myself}
            >
              {if @open,
                do: "Collapse from the server",
                else: "Expand from the server"}
            </.button>
          </header>
          <div class="flex flex-1 flex-col gap-4 p-4">
            <p id="app-state" class="text-sm text-muted-foreground" data-changes={@changes}>
              {if @open,
                do: "The server has it expanded.",
                else: "The server has it collapsed."}
            </p>
            <div class="grid gap-4 sm:grid-cols-3">
              <div class="aspect-video rounded-xl bg-muted/50"></div>
              <div class="aspect-video rounded-xl bg-muted/50"></div>
              <div class="aspect-video rounded-xl bg-muted/50"></div>
            </div>
            <div class="min-h-40 flex-1 rounded-xl bg-muted/50"></div>
          </div>
        </.sidebar_inset>
      </.sidebar_provider>
    </div>
    """
  end

  defp groups do
    [
      %{
        label: "Operations",
        items: [
          %{id: "overview", icon: "layout-dashboard", label: "Overview"},
          %{id: "calls", icon: "phone", label: "Calls"},
          %{id: "tasks", icon: "list-checks", label: "Tasks", count: 3},
          %{id: "contacts", icon: "contact", label: "Contacts"}
        ]
      },
      %{
        label: "Setup",
        items: [
          %{id: "routes", icon: "route", label: "Numbers and routes"},
          %{id: "team", icon: "users", label: "Team"},
          %{id: "assistant", icon: "bot", label: "AI assistant"}
        ]
      },
      %{
        label: "Account",
        items: [
          %{id: "billing", icon: "credit-card", label: "Usage and billing"},
          %{id: "audit", icon: "scroll-text", label: "Audit log"},
          %{id: "settings", icon: "settings", label: "Settings"}
        ]
      }
    ]
  end

  @pages ~w(overview calls tasks contacts routes team assistant billing audit settings)

  defp page(%{"page" => p}) when p in @pages, do: p
  defp page(_params), do: "overview"

  defp page_label(page) do
    groups()
    |> Enum.flat_map(& &1.items)
    |> Enum.find_value(&(&1.id == page && &1.label))
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"net/url"
	"slices"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSidebarApp() Example { return &sidebarApp{open: true, page: "overview"} }

type sidebarApp struct {
	open    bool
	changes int
	page    string
}

func (s *sidebarApp) params(query url.Values) {
	if p := query.Get("page"); slices.Contains(sidebarAppPages, p) {
		s.page = p
	} else {
		s.page = "overview"
	}
}

func (s *sidebarApp) handle(e *Event) {
	switch e.Name {
	case "open_change":
		s.open = e.get("open") == "true"
		s.changes++
	case "server_toggle":
		s.open = !s.open
	}
}

templ (s *sidebarApp) body(sb ui.SidebarContext) {
	{{
		groups := sidebarAppGroups(ctx)
		userEmail := "alex@example.com"
	}}
	@ui.SidebarHeader(ui.PartProps{Class: "gap-1 p-3 pb-1 group-data-[collapsible=icon]:p-2"}) {
		<div class="flex items-center gap-2.5 px-2.5 pt-1.5 pb-2 group-data-[collapsible=icon]:hidden">
			<span class="text-lg font-semibold tracking-tight">Acme</span>
			@ui.Badge(ui.BadgeProps{Variant: "secondary", Class: "text-[10px] tracking-wider uppercase"}) {
				Admin
			}
		</div>
		<div class="flex items-center gap-2.5 rounded-md border px-2.5 py-2 group-data-[collapsible=icon]:border-transparent group-data-[collapsible=icon]:p-0">
			<span class="grid size-7 shrink-0 place-items-center rounded-md bg-muted text-[11px] font-bold">
				AC
			</span>
			<div class="min-w-0 group-data-[collapsible=icon]:hidden">
				<p class="truncate text-[13px] leading-tight font-semibold">
					Acme Inc
				</p>
				<p class="truncate text-xs text-muted-foreground">
					Business · 0700 000 100
				</p>
			</div>
		</div>
	}
	@ui.SidebarContent(ui.PartProps{Class: "gap-0 px-1 group-data-[collapsible=icon]:px-0"}) {
		<nav aria-label="Main menu" class="contents">
			for i, group := range groups {
				if i > 0 {
					@ui.SidebarSeparator(ui.PartProps{Class: "mx-3 my-2"})
				}
				@ui.SidebarGroup(ui.PartProps{Class: "py-1"}) {
					@ui.SidebarGroupLabel(ui.PartProps{Class: "text-[13px]"}) {
						{ group.label }
					}
					@ui.SidebarMenu(ui.PartProps{}) {
						for _, item := range group.items {
							@ui.SidebarMenuItem(ui.PartProps{}) {
								@ui.SidebarMenuButton(ui.SidebarMenuButtonProps{
									ID:      "nav-" + item.id + sb.Suffix,
									Patch:   "?page=" + item.id,
									Current: s.page == item.id,
									Tooltip: item.label,
									Class:   "h-9 gap-2.5 px-2.5 text-muted-foreground hover:bg-transparent hover:text-foreground data-[active=true]:text-foreground data-[active=true]:hover:bg-sidebar-accent",
								}) {
									@ui.Icon(ui.IconProps{Name: item.icon})
									<span>{ item.label }</span>
								}
								if item.count > 0 {
									@ui.SidebarMenuBadge(ui.PartProps{Class: "top-2 end-2 font-mono text-[11px] font-normal text-muted-foreground"}) {
										{ strconv.Itoa(item.count) }
									}
								}
							}
						}
					}
				}
			}
		</nav>
	}
	@ui.SidebarFooter(ui.PartProps{Class: "mx-3 border-t border-sidebar-border px-0 pt-2 group-data-[collapsible=icon]:mx-2"}) {
		@ui.SidebarMenu(ui.PartProps{}) {
			@ui.SidebarMenuItem(ui.PartProps{}) {
				@ui.DropdownMenu(ui.DropdownMenuProps{ID: "user-menu" + sb.Suffix, Class: "block w-full"}) {
					@ui.DropdownMenuTrigger(ui.DropdownMenuTriggerProps{Class: "flex w-full"}) {
						@ui.SidebarMenuButton(ui.SidebarMenuButtonProps{
							ID:    "user-button" + sb.Suffix,
							Size:  "lg",
							Class: "gap-2.5 px-2",
						}) {
							<span class="grid size-7 shrink-0 place-items-center rounded-full bg-muted text-[11px] font-semibold">
								AM
							</span>
							<span class="grid min-w-0 flex-1 text-start leading-tight">
								<span class="truncate text-[13px] font-medium">
									Alex Morgan
								</span>
								<span class="truncate text-xs text-muted-foreground">{ userEmail }</span>
							</span>
							@ui.Icon(ui.IconProps{Name: "chevrons-up-down", Class: "ms-auto size-3.5"})
						}
					}
					@ui.DropdownMenuContent(ui.DropdownMenuContentProps{Side: "top", Class: "w-56"}) {
						@ui.DropdownMenuLabel(ui.DropdownMenuLabelProps{Class: "text-xs font-normal text-muted-foreground"}) {
							{ userEmail }
						}
						@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Patch: "?page=settings"}) {
							@ui.Icon(ui.IconProps{Name: "settings"})
							Settings
						}
						@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
							@ui.Icon(ui.IconProps{Name: "log-out"})
							Log out
						}
					}
				}
			}
		}
	}
	@ui.SidebarRail(ui.SidebarRailProps{})
}

templ (s *sidebarApp) view() {
	<div
		id="example"
		class="relative h-[max(40rem,calc(100svh-3rem))] w-full transform-gpu overflow-hidden rounded-xl border"
	>
		@ui.SidebarProvider(ui.SidebarProviderProps{
			Class: "h-full min-h-0",
			Style: templ.SafeCSS("--sidebar-width: 16.25rem; --sidebar: var(--background); --sidebar-accent: var(--accent);"),
		}) {
			@ui.Sidebar(ui.SidebarProps{
				ID:           "app-sidebar",
				Collapsible:  "icon",
				Collapsed:    !s.open,
				OnOpenChange: moja.Post("open_change"),
				Label:        "Main menu",
				Class:        "absolute h-full",
				Content:      s.body,
			})
			@ui.SidebarInset(ui.SidebarInsetProps{Tag: "div", Class: "min-w-0"}) {
				<header class="flex h-14 shrink-0 items-center gap-2 border-b px-4">
					@ui.SidebarTrigger(ui.SidebarTriggerProps{For: "app-sidebar", Class: "-ms-1"})
					@ui.Separator(ui.SeparatorProps{Orientation: "vertical", Class: "me-2 max-h-4"})
					<h2 id="app-page-title" class="text-sm font-medium">{ sidebarAppPageLabel(ctx, s.page) }</h2>
					@ui.Button(ui.ButtonProps{
						ID:      "app-server-toggle",
						Variant: "outline",
						Size:    "sm",
						Class:   "ms-auto",
						Attrs:   moja.OnClick(moja.Post("server_toggle")),
					}) {
						if s.open {
							Collapse from the server
						} else {
							Expand from the server
						}
					}
				</header>
				<div class="flex flex-1 flex-col gap-4 p-4">
					<p id="app-state" class="text-sm text-muted-foreground" data-changes={ strconv.Itoa(s.changes) }>
						if s.open {
							The server has it expanded.
						} else {
							The server has it collapsed.
						}
					</p>
					<div class="grid gap-4 sm:grid-cols-3">
						<div class="aspect-video rounded-xl bg-muted/50"></div>
						<div class="aspect-video rounded-xl bg-muted/50"></div>
						<div class="aspect-video rounded-xl bg-muted/50"></div>
					</div>
					<div class="min-h-40 flex-1 rounded-xl bg-muted/50"></div>
				</div>
			}
		}
	</div>
}

type sidebarAppItem struct {
	id, icon, label string
	count           int
}

type sidebarAppGroup struct {
	label string
	items []sidebarAppItem
}

var sidebarAppPages = []string{
	"overview", "calls", "tasks", "contacts",
	"routes", "team", "assistant",
	"billing", "audit", "settings",
}

func sidebarAppGroups(ctx context.Context) []sidebarAppGroup {
	return []sidebarAppGroup{
		{
			label: "Operations",
			items: []sidebarAppItem{
				{id: "overview", icon: "layout-dashboard", label: "Overview"},
				{id: "calls", icon: "phone", label: "Calls"},
				{id: "tasks", icon: "list-checks", label: "Tasks", count: 3},
				{id: "contacts", icon: "contact", label: "Contacts"},
			},
		},
		{
			label: "Setup",
			items: []sidebarAppItem{
				{id: "routes", icon: "route", label: "Numbers and routes"},
				{id: "team", icon: "users", label: "Team"},
				{id: "assistant", icon: "bot", label: "AI assistant"},
			},
		},
		{
			label: "Account",
			items: []sidebarAppItem{
				{id: "billing", icon: "credit-card", label: "Usage and billing"},
				{id: "audit", icon: "scroll-text", label: "Audit log"},
				{id: "settings", icon: "settings", label: "Settings"},
			},
		},
	}
}

func sidebarAppPageLabel(ctx context.Context, page string) string {
	for _, g := range sidebarAppGroups(ctx) {
		for _, item := range g.items {
			if item.id == page {
				return item.label
			}
		}
	}
	return ""
}
```

## Usakinishaji

```bash
mix moja_ui.add sidebar
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

Zungushia ukurasa `sidebar_provider/1`, kisha weka upau kando ya `sidebar_inset/1`.

```heex
<.sidebar_provider>
  <.sidebar id="main-sidebar">
    <.sidebar_content>
      <.sidebar_menu>
        <.sidebar_menu_item>
          <.sidebar_menu_button href="/orders">Oda</.sidebar_menu_button>
        </.sidebar_menu_item>
      </.sidebar_menu>
    </.sidebar_content>
  </.sidebar>
  <.sidebar_inset>
    <.sidebar_trigger for="main-sidebar" />
  </.sidebar_inset>
</.sidebar_provider>
```

## Muundo

```text
sidebar_provider
├── sidebar
│   ├── sidebar_header (sidebar_input)
│   ├── sidebar_content
│   │   └── sidebar_group
│   │       ├── sidebar_group_label / sidebar_group_action
│   │       └── sidebar_menu
│   │           └── sidebar_menu_item
│   │               ├── sidebar_menu_button
│   │               ├── sidebar_menu_action / sidebar_menu_badge
│   │               └── sidebar_menu_sub
│   ├── sidebar_footer
│   └── sidebar_rail
└── sidebar_inset (sidebar_trigger)
```

## Hali na vitufe

Seva inamiliki `open`; `on_open_change` inaiambia mtu anapoibadilisha. `Ctrl` au `⌘` pamoja na `B` inafungua na kufunga; weka `shortcut` kuwa herufi nyingine au `false`.

## Mifano

### Kichwa na chini

Kichwa chenye biashara na utafutaji, na sehemu ya chini inayobaki chini.

```elixir
defmodule MyAppWeb.SidebarHeaderFooter do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Sidebar

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="relative h-[28rem] w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_provider class="h-full min-h-0">
        <.sidebar
          :let={sb}
          id={"#{@id}-bar"}
          cookie={false}
          shortcut={false}
          collapsible="icon"
          label="Menu"
          class="absolute h-full"
        >
          <.sidebar_header>
            <p class="px-2 py-1 text-sm font-semibold group-data-[collapsible=icon]:hidden">
              Corner Supplies
            </p>
            <.sidebar_input
              aria-label="Search the menu"
              placeholder="Search…"
              class="group-data-[collapsible=icon]:hidden"
            />
          </.sidebar_header>
          <.sidebar_content>
            <.sidebar_group>
              <.sidebar_group_label>Work</.sidebar_group_label>
              <.sidebar_menu>
                <.sidebar_menu_item :for={
                  {icon, label, current} <- [
                    {"layout-dashboard", "Overview", true},
                    {"phone", "Calls", false},
                    {"list-checks", "Tasks", false},
                    {"contact", "Contacts", false}
                  ]
                }>
                  <.sidebar_menu_button
                    href="#menu"
                    current={current}
                    tooltip={label}
                    id={"#{@id}-#{icon}" <> sb.suffix}
                  >
                    <.icon name={icon} />
                    <span>{label}</span>
                  </.sidebar_menu_button>
                </.sidebar_menu_item>
              </.sidebar_menu>
            </.sidebar_group>
            <.sidebar_group>
              <.sidebar_group_label>Setup</.sidebar_group_label>
              <.sidebar_menu>
                <.sidebar_menu_item :for={
                  {icon, label, current} <- [
                    {"users", "Team", false},
                    {"settings", "Settings", false}
                  ]
                }>
                  <.sidebar_menu_button
                    href="#menu"
                    current={current}
                    tooltip={label}
                    id={"#{@id}-#{icon}" <> sb.suffix}
                  >
                    <.icon name={icon} />
                    <span>{label}</span>
                  </.sidebar_menu_button>
                </.sidebar_menu_item>
              </.sidebar_menu>
            </.sidebar_group>
          </.sidebar_content>
          <.sidebar_footer>
            <.sidebar_menu>
              <.sidebar_menu_item>
                <.sidebar_menu_button
                  href="#help"
                  tooltip="Help"
                  id={"#{@id}-help" <> sb.suffix}
                >
                  <.icon name="circle-question-mark" /><span>Help</span>
                </.sidebar_menu_button>
              </.sidebar_menu_item>
            </.sidebar_menu>
          </.sidebar_footer>
        </.sidebar>
        <.sidebar_inset tag="div">
          <header class="flex h-12 items-center gap-2 border-b px-3">
            <.sidebar_trigger for={"#{@id}-bar"} />
            <span class="text-sm font-medium">Overview</span>
          </header>
          <div class="grid flex-1 content-start gap-3 p-4">
            <div class="h-24 rounded-xl bg-muted/50"></div>
            <div class="h-40 rounded-xl bg-muted/50"></div>
          </div>
        </.sidebar_inset>
      </.sidebar_provider>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ sidebarHeaderFooter() {
	<div id="example" class="relative h-[28rem] w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarProvider(ui.SidebarProviderProps{Class: "h-full min-h-0"}) {
			@ui.Sidebar(ui.SidebarProps{
				ID:          "example-bar",
				NoCookie:    true,
				NoShortcut:  true,
				Collapsible: "icon",
				Label:       "Menu",
				Class:       "absolute h-full",
				Content:     sidebarHeaderFooterBody,
			})
			@sidebarSimpleInset()
		}
	</div>
}

type sidebarSimpleItem struct {
	icon, label string
	current     bool
}

templ sidebarSimpleGroups(sb ui.SidebarContext) {
	{{
		work := []sidebarSimpleItem{
			{icon: "layout-dashboard", label: "Overview", current: true},
			{icon: "phone", label: "Calls"},
			{icon: "list-checks", label: "Tasks"},
			{icon: "contact", label: "Contacts"},
		}
		setup := []sidebarSimpleItem{
			{icon: "users", label: "Team"},
			{icon: "settings", label: "Settings"},
		}
	}}
	@ui.SidebarGroup(ui.PartProps{}) {
		@ui.SidebarGroupLabel(ui.PartProps{}) {
			Work
		}
		@ui.SidebarMenu(ui.PartProps{}) {
			for _, item := range work {
				@ui.SidebarMenuItem(ui.PartProps{}) {
					@ui.SidebarMenuButton(ui.SidebarMenuButtonProps{
						ID:      "example-" + item.icon + sb.Suffix,
						Href:    "#menu",
						Current: item.current,
						Tooltip: item.label,
					}) {
						@ui.Icon(ui.IconProps{Name: item.icon})
						<span>{ item.label }</span>
					}
				}
			}
		}
	}
	@ui.SidebarGroup(ui.PartProps{}) {
		@ui.SidebarGroupLabel(ui.PartProps{}) {
			Setup
		}
		@ui.SidebarMenu(ui.PartProps{}) {
			for _, item := range setup {
				@ui.SidebarMenuItem(ui.PartProps{}) {
					@ui.SidebarMenuButton(ui.SidebarMenuButtonProps{
						ID:      "example-" + item.icon + sb.Suffix,
						Href:    "#menu",
						Current: item.current,
						Tooltip: item.label,
					}) {
						@ui.Icon(ui.IconProps{Name: item.icon})
						<span>{ item.label }</span>
					}
				}
			}
		}
	}
}

templ sidebarSimpleInset() {
	@ui.SidebarInset(ui.SidebarInsetProps{Tag: "div"}) {
		<header class="flex h-12 items-center gap-2 border-b px-3">
			@ui.SidebarTrigger(ui.SidebarTriggerProps{For: "example-bar"})
			<span class="text-sm font-medium">Overview</span>
		</header>
		<div class="grid flex-1 content-start gap-3 p-4">
			<div class="h-24 rounded-xl bg-muted/50"></div>
			<div class="h-40 rounded-xl bg-muted/50"></div>
		</div>
	}
}

templ sidebarHeaderFooterBody(sb ui.SidebarContext) {
	@ui.SidebarHeader(ui.PartProps{}) {
		<p class="px-2 py-1 text-sm font-semibold group-data-[collapsible=icon]:hidden">
			Corner Supplies
		</p>
		@ui.SidebarInput(ui.InputProps{
			Class: "group-data-[collapsible=icon]:hidden",
			Attrs: templ.Attributes{
				"aria-label":  "Search the menu",
				"placeholder": "Search…",
			},
		})
	}
	@ui.SidebarContent(ui.PartProps{}) {
		@sidebarSimpleGroups(sb)
	}
	@ui.SidebarFooter(ui.PartProps{}) {
		@ui.SidebarMenu(ui.PartProps{}) {
			@ui.SidebarMenuItem(ui.PartProps{}) {
				@ui.SidebarMenuButton(ui.SidebarMenuButtonProps{
					ID:      "example-help" + sb.Suffix,
					Href:    "#help",
					Tooltip: "Help",
				}) {
					@ui.Icon(ui.IconProps{Name: "circle-question-mark"})
					<span>Help</span>
				}
			}
		}
	}
}
```

### Alama na vitendo

Hesabu au kitufe kidogo mwishoni mwa safu ya menyu.

```elixir
defmodule MyAppWeb.SidebarBadgesActions do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Sidebar

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="relative h-[28rem] w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_provider class="h-full min-h-0">
        <.sidebar
          id={"#{@id}-bar"}
          cookie={false}
          shortcut={false}
          collapsible="icon"
          label="Menu"
          class="absolute h-full"
        >
          <.sidebar_content>
            <.sidebar_group>
              <.sidebar_group_label>Inbox</.sidebar_group_label>
              <.sidebar_menu>
                <.sidebar_menu_item :for={
                  {icon, label, count} <- [
                    {"inbox", "Messages", "12"},
                    {"phone", "Missed calls", "3"}
                  ]
                }>
                  <.sidebar_menu_button href="#menu">
                    <.icon name={icon} /><span>{label}</span>
                  </.sidebar_menu_button>
                  <.sidebar_menu_badge>{count}</.sidebar_menu_badge>
                </.sidebar_menu_item>
                <.sidebar_menu_item>
                  <.sidebar_menu_button href="#menu">
                    <.icon name="list-checks" /><span>Tasks</span>
                  </.sidebar_menu_button>
                  <.sidebar_menu_action label="Add a task">
                    <.icon name="plus" />
                  </.sidebar_menu_action>
                </.sidebar_menu_item>
              </.sidebar_menu>
            </.sidebar_group>
          </.sidebar_content>
        </.sidebar>
        <.sidebar_inset tag="div">
          <header class="flex h-12 items-center gap-2 border-b px-3">
            <.sidebar_trigger for={"#{@id}-bar"} />
            <span class="text-sm font-medium">Overview</span>
          </header>
          <div class="grid flex-1 content-start gap-3 p-4">
            <div class="h-24 rounded-xl bg-muted/50"></div>
            <div class="h-40 rounded-xl bg-muted/50"></div>
          </div>
        </.sidebar_inset>
      </.sidebar_provider>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ sidebarBadgesActions() {
	{{
		rows := []struct{ icon, label, count string }{
			{"inbox", "Messages", "12"},
			{"phone", "Missed calls", "3"},
		}
	}}
	<div id="example" class="relative h-[28rem] w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarProvider(ui.SidebarProviderProps{Class: "h-full min-h-0"}) {
			@ui.Sidebar(ui.SidebarProps{
				ID:          "example-bar",
				NoCookie:    true,
				NoShortcut:  true,
				Collapsible: "icon",
				Label:       "Menu",
				Class:       "absolute h-full",
			}) {
				@ui.SidebarContent(ui.PartProps{}) {
					@ui.SidebarGroup(ui.PartProps{}) {
						@ui.SidebarGroupLabel(ui.PartProps{}) {
							Inbox
						}
						@ui.SidebarMenu(ui.PartProps{}) {
							for _, row := range rows {
								@ui.SidebarMenuItem(ui.PartProps{}) {
									@ui.SidebarMenuButton(ui.SidebarMenuButtonProps{Href: "#menu"}) {
										@ui.Icon(ui.IconProps{Name: row.icon})
										<span>{ row.label }</span>
									}
									@ui.SidebarMenuBadge(ui.PartProps{}) {
										{ row.count }
									}
								}
							}
							@ui.SidebarMenuItem(ui.PartProps{}) {
								@ui.SidebarMenuButton(ui.SidebarMenuButtonProps{Href: "#menu"}) {
									@ui.Icon(ui.IconProps{Name: "list-checks"})
									<span>Tasks</span>
								}
								@ui.SidebarMenuAction(ui.SidebarMenuActionProps{Label: "Add a task"}) {
									@ui.Icon(ui.IconProps{Name: "plus"})
								}
							}
						}
					}
				}
			}
			@sidebarSimpleInset()
		}
	</div>
}

templ sidebarSimpleInset() {
	@ui.SidebarInset(ui.SidebarInsetProps{Tag: "div"}) {
		<header class="flex h-12 items-center gap-2 border-b px-3">
			@ui.SidebarTrigger(ui.SidebarTriggerProps{For: "example-bar"})
			<span class="text-sm font-medium">Overview</span>
		</header>
		<div class="grid flex-1 content-start gap-3 p-4">
			<div class="h-24 rounded-xl bg-muted/50"></div>
			<div class="h-40 rounded-xl bg-muted/50"></div>
		</div>
	}
}
```

### Menyu ndogo

Sehemu inayofunguka na kufunga, iliyojengwa kwa kipengele cha details cha kivinjari.

```elixir
defmodule MyAppWeb.SidebarSubmenu do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Sidebar

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="relative h-[28rem] w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_provider class="h-full min-h-0">
        <.sidebar
          id={"#{@id}-bar"}
          cookie={false}
          shortcut={false}
          collapsible="offcanvas"
          label="Menu"
          class="absolute h-full"
        >
          <.sidebar_content>
            <.sidebar_group>
              <.sidebar_group_label>Catalogue</.sidebar_group_label>
              <.sidebar_menu>
                <.sidebar_menu_item>
                  <details open class="group/menu">
                    <summary class="flex h-8 cursor-pointer items-center gap-2 rounded-md px-2 text-sm hover:bg-sidebar-accent [&::-webkit-details-marker]:hidden">
                      <.icon name="scroll-text" />
                      <span>Products</span>
                      <.icon
                        name="chevron-right"
                        class="ms-auto group-open/menu:rotate-90 rtl:-scale-x-100"
                      />
                    </summary>
                    <.sidebar_menu_sub>
                      <.sidebar_menu_sub_item :for={
                        {label, current} <- [
                          {"Kitchen", true},
                          {"Cleaning", false},
                          {"Stationery", false}
                        ]
                      }>
                        <.sidebar_menu_sub_button href="#menu" current={current}>{label}</.sidebar_menu_sub_button>
                      </.sidebar_menu_sub_item>
                    </.sidebar_menu_sub>
                  </details>
                </.sidebar_menu_item>
              </.sidebar_menu>
            </.sidebar_group>
          </.sidebar_content>
        </.sidebar>
        <.sidebar_inset tag="div">
          <header class="flex h-12 items-center gap-2 border-b px-3">
            <.sidebar_trigger for={"#{@id}-bar"} />
            <span class="text-sm font-medium">Overview</span>
          </header>
          <div class="grid flex-1 content-start gap-3 p-4">
            <div class="h-24 rounded-xl bg-muted/50"></div>
            <div class="h-40 rounded-xl bg-muted/50"></div>
          </div>
        </.sidebar_inset>
      </.sidebar_provider>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ sidebarSubmenu() {
	{{
		subs := []struct {
			label   string
			current bool
		}{
			{"Kitchen", true},
			{"Cleaning", false},
			{"Stationery", false},
		}
	}}
	<div id="example" class="relative h-[28rem] w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarProvider(ui.SidebarProviderProps{Class: "h-full min-h-0"}) {
			@ui.Sidebar(ui.SidebarProps{
				ID:          "example-bar",
				NoCookie:    true,
				NoShortcut:  true,
				Collapsible: "offcanvas",
				Label:       "Menu",
				Class:       "absolute h-full",
			}) {
				@ui.SidebarContent(ui.PartProps{}) {
					@ui.SidebarGroup(ui.PartProps{}) {
						@ui.SidebarGroupLabel(ui.PartProps{}) {
							Catalogue
						}
						@ui.SidebarMenu(ui.PartProps{}) {
							@ui.SidebarMenuItem(ui.PartProps{}) {
								<details open class="group/menu">
									<summary class="flex h-8 cursor-pointer items-center gap-2 rounded-md px-2 text-sm hover:bg-sidebar-accent [&::-webkit-details-marker]:hidden">
										@ui.Icon(ui.IconProps{Name: "scroll-text"})
										<span>Products</span>
										@ui.Icon(ui.IconProps{
											Name:  "chevron-right",
											Class: "ms-auto group-open/menu:rotate-90 rtl:-scale-x-100",
										})
									</summary>
									@ui.SidebarMenuSub(ui.PartProps{}) {
										for _, sub := range subs {
											@ui.SidebarMenuSubItem(ui.PartProps{}) {
												@ui.SidebarMenuSubButton(ui.SidebarMenuSubButtonProps{Href: "#menu", Current: sub.current}) {
													{ sub.label }
												}
											}
										}
									}
								</details>
							}
						}
					}
				}
			}
			@sidebarSimpleInset()
		}
	</div>
}

templ sidebarSimpleInset() {
	@ui.SidebarInset(ui.SidebarInsetProps{Tag: "div"}) {
		<header class="flex h-12 items-center gap-2 border-b px-3">
			@ui.SidebarTrigger(ui.SidebarTriggerProps{For: "example-bar"})
			<span class="text-sm font-medium">Overview</span>
		</header>
		<div class="grid flex-1 content-start gap-3 p-4">
			<div class="h-24 rounded-xl bg-muted/50"></div>
			<div class="h-40 rounded-xl bg-muted/50"></div>
		</div>
	}
}
```

### Inayoelea

Upau wa pembeni kama kadi yake kando ya ukurasa.

```elixir
defmodule MyAppWeb.SidebarFloating do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Sidebar

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="relative h-[28rem] w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_provider class="h-full min-h-0">
        <.sidebar
          :let={sb}
          id={"#{@id}-bar"}
          cookie={false}
          shortcut={false}
          variant="floating"
          collapsible="icon"
          label="Menu"
          class="absolute h-full"
        >
          <.sidebar_content>
            <.sidebar_group>
              <.sidebar_group_label>Work</.sidebar_group_label>
              <.sidebar_menu>
                <.sidebar_menu_item :for={
                  {icon, label, current} <- [
                    {"layout-dashboard", "Overview", true},
                    {"phone", "Calls", false},
                    {"list-checks", "Tasks", false},
                    {"contact", "Contacts", false}
                  ]
                }>
                  <.sidebar_menu_button
                    href="#menu"
                    current={current}
                    tooltip={label}
                    id={"#{@id}-#{icon}" <> sb.suffix}
                  >
                    <.icon name={icon} />
                    <span>{label}</span>
                  </.sidebar_menu_button>
                </.sidebar_menu_item>
              </.sidebar_menu>
            </.sidebar_group>
            <.sidebar_group>
              <.sidebar_group_label>Setup</.sidebar_group_label>
              <.sidebar_menu>
                <.sidebar_menu_item :for={
                  {icon, label, current} <- [
                    {"users", "Team", false},
                    {"settings", "Settings", false}
                  ]
                }>
                  <.sidebar_menu_button
                    href="#menu"
                    current={current}
                    tooltip={label}
                    id={"#{@id}-#{icon}" <> sb.suffix}
                  >
                    <.icon name={icon} />
                    <span>{label}</span>
                  </.sidebar_menu_button>
                </.sidebar_menu_item>
              </.sidebar_menu>
            </.sidebar_group>
          </.sidebar_content>
        </.sidebar>
        <.sidebar_inset tag="div">
          <header class="flex h-12 items-center gap-2 border-b px-3">
            <.sidebar_trigger for={"#{@id}-bar"} />
            <span class="text-sm font-medium">Overview</span>
          </header>
          <div class="grid flex-1 content-start gap-3 p-4">
            <div class="h-24 rounded-xl bg-muted/50"></div>
            <div class="h-40 rounded-xl bg-muted/50"></div>
          </div>
        </.sidebar_inset>
      </.sidebar_provider>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ sidebarFloating() {
	<div id="example" class="relative h-[28rem] w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarProvider(ui.SidebarProviderProps{Class: "h-full min-h-0"}) {
			@ui.Sidebar(ui.SidebarProps{
				ID:          "example-bar",
				NoCookie:    true,
				NoShortcut:  true,
				Variant:     "floating",
				Collapsible: "icon",
				Label:       "Menu",
				Class:       "absolute h-full",
				Content:     sidebarFloatingBody,
			})
			@sidebarSimpleInset()
		}
	</div>
}

type sidebarSimpleItem struct {
	icon, label string
	current     bool
}

templ sidebarSimpleGroups(sb ui.SidebarContext) {
	{{
		work := []sidebarSimpleItem{
			{icon: "layout-dashboard", label: "Overview", current: true},
			{icon: "phone", label: "Calls"},
			{icon: "list-checks", label: "Tasks"},
			{icon: "contact", label: "Contacts"},
		}
		setup := []sidebarSimpleItem{
			{icon: "users", label: "Team"},
			{icon: "settings", label: "Settings"},
		}
	}}
	@ui.SidebarGroup(ui.PartProps{}) {
		@ui.SidebarGroupLabel(ui.PartProps{}) {
			Work
		}
		@ui.SidebarMenu(ui.PartProps{}) {
			for _, item := range work {
				@ui.SidebarMenuItem(ui.PartProps{}) {
					@ui.SidebarMenuButton(ui.SidebarMenuButtonProps{
						ID:      "example-" + item.icon + sb.Suffix,
						Href:    "#menu",
						Current: item.current,
						Tooltip: item.label,
					}) {
						@ui.Icon(ui.IconProps{Name: item.icon})
						<span>{ item.label }</span>
					}
				}
			}
		}
	}
	@ui.SidebarGroup(ui.PartProps{}) {
		@ui.SidebarGroupLabel(ui.PartProps{}) {
			Setup
		}
		@ui.SidebarMenu(ui.PartProps{}) {
			for _, item := range setup {
				@ui.SidebarMenuItem(ui.PartProps{}) {
					@ui.SidebarMenuButton(ui.SidebarMenuButtonProps{
						ID:      "example-" + item.icon + sb.Suffix,
						Href:    "#menu",
						Current: item.current,
						Tooltip: item.label,
					}) {
						@ui.Icon(ui.IconProps{Name: item.icon})
						<span>{ item.label }</span>
					}
				}
			}
		}
	}
}

templ sidebarSimpleInset() {
	@ui.SidebarInset(ui.SidebarInsetProps{Tag: "div"}) {
		<header class="flex h-12 items-center gap-2 border-b px-3">
			@ui.SidebarTrigger(ui.SidebarTriggerProps{For: "example-bar"})
			<span class="text-sm font-medium">Overview</span>
		</header>
		<div class="grid flex-1 content-start gap-3 p-4">
			<div class="h-24 rounded-xl bg-muted/50"></div>
			<div class="h-40 rounded-xl bg-muted/50"></div>
		</div>
	}
}

templ sidebarFloatingBody(sb ui.SidebarContext) {
	@ui.SidebarContent(ui.PartProps{}) {
		@sidebarSimpleGroups(sb)
	}
}
```

### Iliyoingizwa ndani

Ukurasa unakaa kama kadi ndani ya rangi ya upau wa pembeni.

```elixir
defmodule MyAppWeb.SidebarInset do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Sidebar

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="relative h-[28rem] w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_provider class="h-full min-h-0">
        <.sidebar
          :let={sb}
          id={"#{@id}-bar"}
          cookie={false}
          shortcut={false}
          variant="inset"
          collapsible="icon"
          label="Menu"
          class="absolute h-full"
        >
          <.sidebar_content>
            <.sidebar_group>
              <.sidebar_group_label>Work</.sidebar_group_label>
              <.sidebar_menu>
                <.sidebar_menu_item :for={
                  {icon, label, current} <- [
                    {"layout-dashboard", "Overview", true},
                    {"phone", "Calls", false},
                    {"list-checks", "Tasks", false},
                    {"contact", "Contacts", false}
                  ]
                }>
                  <.sidebar_menu_button
                    href="#menu"
                    current={current}
                    tooltip={label}
                    id={"#{@id}-#{icon}" <> sb.suffix}
                  >
                    <.icon name={icon} />
                    <span>{label}</span>
                  </.sidebar_menu_button>
                </.sidebar_menu_item>
              </.sidebar_menu>
            </.sidebar_group>
            <.sidebar_group>
              <.sidebar_group_label>Setup</.sidebar_group_label>
              <.sidebar_menu>
                <.sidebar_menu_item :for={
                  {icon, label, current} <- [
                    {"users", "Team", false},
                    {"settings", "Settings", false}
                  ]
                }>
                  <.sidebar_menu_button
                    href="#menu"
                    current={current}
                    tooltip={label}
                    id={"#{@id}-#{icon}" <> sb.suffix}
                  >
                    <.icon name={icon} />
                    <span>{label}</span>
                  </.sidebar_menu_button>
                </.sidebar_menu_item>
              </.sidebar_menu>
            </.sidebar_group>
          </.sidebar_content>
        </.sidebar>
        <.sidebar_inset tag="div">
          <header class="flex h-12 items-center gap-2 border-b px-3">
            <.sidebar_trigger for={"#{@id}-bar"} />
            <span class="text-sm font-medium">Overview</span>
          </header>
          <div class="grid flex-1 content-start gap-3 p-4">
            <div class="h-24 rounded-xl bg-muted/50"></div>
            <div class="h-40 rounded-xl bg-muted/50"></div>
          </div>
        </.sidebar_inset>
      </.sidebar_provider>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ sidebarInset() {
	<div id="example" class="relative h-[28rem] w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarProvider(ui.SidebarProviderProps{Class: "h-full min-h-0"}) {
			@ui.Sidebar(ui.SidebarProps{
				ID:          "example-bar",
				NoCookie:    true,
				NoShortcut:  true,
				Variant:     "inset",
				Collapsible: "icon",
				Label:       "Menu",
				Class:       "absolute h-full",
				Content:     sidebarFloatingBody,
			})
			@sidebarSimpleInset()
		}
	</div>
}

type sidebarSimpleItem struct {
	icon, label string
	current     bool
}

templ sidebarSimpleGroups(sb ui.SidebarContext) {
	{{
		work := []sidebarSimpleItem{
			{icon: "layout-dashboard", label: "Overview", current: true},
			{icon: "phone", label: "Calls"},
			{icon: "list-checks", label: "Tasks"},
			{icon: "contact", label: "Contacts"},
		}
		setup := []sidebarSimpleItem{
			{icon: "users", label: "Team"},
			{icon: "settings", label: "Settings"},
		}
	}}
	@ui.SidebarGroup(ui.PartProps{}) {
		@ui.SidebarGroupLabel(ui.PartProps{}) {
			Work
		}
		@ui.SidebarMenu(ui.PartProps{}) {
			for _, item := range work {
				@ui.SidebarMenuItem(ui.PartProps{}) {
					@ui.SidebarMenuButton(ui.SidebarMenuButtonProps{
						ID:      "example-" + item.icon + sb.Suffix,
						Href:    "#menu",
						Current: item.current,
						Tooltip: item.label,
					}) {
						@ui.Icon(ui.IconProps{Name: item.icon})
						<span>{ item.label }</span>
					}
				}
			}
		}
	}
	@ui.SidebarGroup(ui.PartProps{}) {
		@ui.SidebarGroupLabel(ui.PartProps{}) {
			Setup
		}
		@ui.SidebarMenu(ui.PartProps{}) {
			for _, item := range setup {
				@ui.SidebarMenuItem(ui.PartProps{}) {
					@ui.SidebarMenuButton(ui.SidebarMenuButtonProps{
						ID:      "example-" + item.icon + sb.Suffix,
						Href:    "#menu",
						Current: item.current,
						Tooltip: item.label,
					}) {
						@ui.Icon(ui.IconProps{Name: item.icon})
						<span>{ item.label }</span>
					}
				}
			}
		}
	}
}

templ sidebarSimpleInset() {
	@ui.SidebarInset(ui.SidebarInsetProps{Tag: "div"}) {
		<header class="flex h-12 items-center gap-2 border-b px-3">
			@ui.SidebarTrigger(ui.SidebarTriggerProps{For: "example-bar"})
			<span class="text-sm font-medium">Overview</span>
		</header>
		<div class="grid flex-1 content-start gap-3 p-4">
			<div class="h-24 rounded-xl bg-muted/50"></div>
			<div class="h-40 rounded-xl bg-muted/50"></div>
		</div>
	}
}

templ sidebarFloatingBody(sb ui.SidebarContext) {
	@ui.SidebarContent(ui.PartProps{}) {
		@sidebarSimpleGroups(sb)
	}
}
```

### Unaotoka nje na reli

Unateleza wote nje. Reli nyembamba kwenye ukingo wake inaurudisha.

```elixir
defmodule MyAppWeb.SidebarOffcanvas do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Sidebar

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="relative h-[28rem] w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_provider class="h-full min-h-0">
        <.sidebar
          :let={sb}
          id={"#{@id}-bar"}
          cookie={false}
          shortcut={false}
          collapsible="offcanvas"
          label="Menu"
          class="absolute h-full"
        >
          <.sidebar_content>
            <.sidebar_group>
              <.sidebar_group_label>Work</.sidebar_group_label>
              <.sidebar_menu>
                <.sidebar_menu_item :for={
                  {icon, label, current} <- [
                    {"layout-dashboard", "Overview", true},
                    {"phone", "Calls", false},
                    {"list-checks", "Tasks", false},
                    {"contact", "Contacts", false}
                  ]
                }>
                  <.sidebar_menu_button
                    href="#menu"
                    current={current}
                    tooltip={label}
                    id={"#{@id}-#{icon}" <> sb.suffix}
                  >
                    <.icon name={icon} />
                    <span>{label}</span>
                  </.sidebar_menu_button>
                </.sidebar_menu_item>
              </.sidebar_menu>
            </.sidebar_group>
            <.sidebar_group>
              <.sidebar_group_label>Setup</.sidebar_group_label>
              <.sidebar_menu>
                <.sidebar_menu_item :for={
                  {icon, label, current} <- [
                    {"users", "Team", false},
                    {"settings", "Settings", false}
                  ]
                }>
                  <.sidebar_menu_button
                    href="#menu"
                    current={current}
                    tooltip={label}
                    id={"#{@id}-#{icon}" <> sb.suffix}
                  >
                    <.icon name={icon} />
                    <span>{label}</span>
                  </.sidebar_menu_button>
                </.sidebar_menu_item>
              </.sidebar_menu>
            </.sidebar_group>
          </.sidebar_content>
          <.sidebar_rail label="Show or hide the menu" />
        </.sidebar>
        <.sidebar_inset tag="div">
          <header class="flex h-12 items-center gap-2 border-b px-3">
            <.sidebar_trigger for={"#{@id}-bar"} />
            <span class="text-sm font-medium">Overview</span>
          </header>
          <div class="grid flex-1 content-start gap-3 p-4">
            <div class="h-24 rounded-xl bg-muted/50"></div>
            <div class="h-40 rounded-xl bg-muted/50"></div>
          </div>
        </.sidebar_inset>
      </.sidebar_provider>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ sidebarOffcanvas() {
	<div id="example" class="relative h-[28rem] w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarProvider(ui.SidebarProviderProps{Class: "h-full min-h-0"}) {
			@ui.Sidebar(ui.SidebarProps{
				ID:          "example-bar",
				NoCookie:    true,
				NoShortcut:  true,
				Collapsible: "offcanvas",
				Label:       "Menu",
				Class:       "absolute h-full",
				Content:     sidebarOffcanvasBody,
			})
			@sidebarSimpleInset()
		}
	</div>
}

type sidebarSimpleItem struct {
	icon, label string
	current     bool
}

templ sidebarSimpleGroups(sb ui.SidebarContext) {
	{{
		work := []sidebarSimpleItem{
			{icon: "layout-dashboard", label: "Overview", current: true},
			{icon: "phone", label: "Calls"},
			{icon: "list-checks", label: "Tasks"},
			{icon: "contact", label: "Contacts"},
		}
		setup := []sidebarSimpleItem{
			{icon: "users", label: "Team"},
			{icon: "settings", label: "Settings"},
		}
	}}
	@ui.SidebarGroup(ui.PartProps{}) {
		@ui.SidebarGroupLabel(ui.PartProps{}) {
			Work
		}
		@ui.SidebarMenu(ui.PartProps{}) {
			for _, item := range work {
				@ui.SidebarMenuItem(ui.PartProps{}) {
					@ui.SidebarMenuButton(ui.SidebarMenuButtonProps{
						ID:      "example-" + item.icon + sb.Suffix,
						Href:    "#menu",
						Current: item.current,
						Tooltip: item.label,
					}) {
						@ui.Icon(ui.IconProps{Name: item.icon})
						<span>{ item.label }</span>
					}
				}
			}
		}
	}
	@ui.SidebarGroup(ui.PartProps{}) {
		@ui.SidebarGroupLabel(ui.PartProps{}) {
			Setup
		}
		@ui.SidebarMenu(ui.PartProps{}) {
			for _, item := range setup {
				@ui.SidebarMenuItem(ui.PartProps{}) {
					@ui.SidebarMenuButton(ui.SidebarMenuButtonProps{
						ID:      "example-" + item.icon + sb.Suffix,
						Href:    "#menu",
						Current: item.current,
						Tooltip: item.label,
					}) {
						@ui.Icon(ui.IconProps{Name: item.icon})
						<span>{ item.label }</span>
					}
				}
			}
		}
	}
}

templ sidebarSimpleInset() {
	@ui.SidebarInset(ui.SidebarInsetProps{Tag: "div"}) {
		<header class="flex h-12 items-center gap-2 border-b px-3">
			@ui.SidebarTrigger(ui.SidebarTriggerProps{For: "example-bar"})
			<span class="text-sm font-medium">Overview</span>
		</header>
		<div class="grid flex-1 content-start gap-3 p-4">
			<div class="h-24 rounded-xl bg-muted/50"></div>
			<div class="h-40 rounded-xl bg-muted/50"></div>
		</div>
	}
}

templ sidebarOffcanvasBody(sb ui.SidebarContext) {
	@ui.SidebarContent(ui.PartProps{}) {
		@sidebarSimpleGroups(sb)
	}
	@ui.SidebarRail(ui.SidebarRailProps{Label: "Show or hide the menu"})
}
```

### Inapakia

Safu za muda menyu inapotoka kwenye seva.

```elixir
defmodule MyAppWeb.SidebarSkeleton do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Sidebar

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="relative h-[28rem] w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_provider class="h-full min-h-0">
        <.sidebar
          id={"#{@id}-bar"}
          cookie={false}
          shortcut={false}
          collapsible="icon"
          label="Menu"
          class="absolute h-full"
        >
          <.sidebar_content>
            <.sidebar_group>
              <.sidebar_group_label>Loading</.sidebar_group_label>
              <.sidebar_menu>
                <.sidebar_menu_item :for={width <- ["70%", "55%", "80%", "60%", "75%"]}>
                  <.sidebar_menu_skeleton show_icon width={width} />
                </.sidebar_menu_item>
              </.sidebar_menu>
            </.sidebar_group>
          </.sidebar_content>
        </.sidebar>
        <.sidebar_inset tag="div">
          <header class="flex h-12 items-center gap-2 border-b px-3">
            <.sidebar_trigger for={"#{@id}-bar"} />
            <span class="text-sm font-medium">Overview</span>
          </header>
          <div class="grid flex-1 content-start gap-3 p-4">
            <div class="h-24 rounded-xl bg-muted/50"></div>
            <div class="h-40 rounded-xl bg-muted/50"></div>
          </div>
        </.sidebar_inset>
      </.sidebar_provider>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ sidebarSkeleton() {
	{{ widths := []string{"70%", "55%", "80%", "60%", "75%"} }}
	<div id="example" class="relative h-[28rem] w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarProvider(ui.SidebarProviderProps{Class: "h-full min-h-0"}) {
			@ui.Sidebar(ui.SidebarProps{
				ID:          "example-bar",
				NoCookie:    true,
				NoShortcut:  true,
				Collapsible: "icon",
				Label:       "Menu",
				Class:       "absolute h-full",
			}) {
				@ui.SidebarContent(ui.PartProps{}) {
					@ui.SidebarGroup(ui.PartProps{}) {
						@ui.SidebarGroupLabel(ui.PartProps{}) {
							Loading
						}
						@ui.SidebarMenu(ui.PartProps{}) {
							for _, w := range widths {
								@ui.SidebarMenuItem(ui.PartProps{}) {
									@ui.SidebarMenuSkeleton(ui.SidebarMenuSkeletonProps{ShowIcon: true, Width: w})
								}
							}
						}
					}
				}
			}
			@sidebarSimpleInset()
		}
	</div>
}

templ sidebarSimpleInset() {
	@ui.SidebarInset(ui.SidebarInsetProps{Tag: "div"}) {
		<header class="flex h-12 items-center gap-2 border-b px-3">
			@ui.SidebarTrigger(ui.SidebarTriggerProps{For: "example-bar"})
			<span class="text-sm font-medium">Overview</span>
		</header>
		<div class="grid flex-1 content-start gap-3 p-4">
			<div class="h-24 rounded-xl bg-muted/50"></div>
			<div class="h-40 rounded-xl bg-muted/50"></div>
		</div>
	}
}
```

### Kulia kwenda kushoto

Upau unasimama mwanzoni mwa mstari, yaani kulia.

```elixir
defmodule MyAppWeb.SidebarRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Sidebar

  @impl true
  def render(assigns) do
    ~H"""
    <div
      id={@id}
      dir="rtl"
      lang="ar"
      class="relative h-[28rem] w-full transform-gpu overflow-hidden rounded-xl border"
    >
      <.sidebar_provider class="h-full min-h-0">
        <.sidebar
          id={"#{@id}-bar"}
          cookie={false}
          shortcut={false}
          collapsible="icon"
          label="Menu"
          class="absolute h-full"
        >
          <.sidebar_content>
            <.sidebar_group>
              <.sidebar_group_label>{"العمل"}</.sidebar_group_label>
              <.sidebar_menu>
                <.sidebar_menu_item :for={
                  {icon, label} <- [
                    {"layout-dashboard", "الملخص"},
                    {"phone", "المكالمات"},
                    {"users", "الفريق"}
                  ]
                }>
                  <.sidebar_menu_button href="#menu">
                    <.icon name={icon} /><span>{label}</span>
                  </.sidebar_menu_button>
                </.sidebar_menu_item>
              </.sidebar_menu>
            </.sidebar_group>
          </.sidebar_content>
        </.sidebar>
        <.sidebar_inset tag="div">
          <header class="flex h-12 items-center gap-2 border-b px-3">
            <.sidebar_trigger for={"#{@id}-bar"} />
            <span class="text-sm font-medium">Overview</span>
          </header>
          <div class="grid flex-1 content-start gap-3 p-4">
            <div class="h-24 rounded-xl bg-muted/50"></div>
            <div class="h-40 rounded-xl bg-muted/50"></div>
          </div>
        </.sidebar_inset>
      </.sidebar_provider>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ sidebarRTL() {
	{{
		rows := []struct{ icon, label string }{
			{"layout-dashboard", "الملخص"},
			{"phone", "المكالمات"},
			{"users", "الفريق"},
		}
	}}
	<div
		id="example"
		dir="rtl"
		lang="ar"
		class="relative h-[28rem] w-full transform-gpu overflow-hidden rounded-xl border"
	>
		@ui.SidebarProvider(ui.SidebarProviderProps{Class: "h-full min-h-0"}) {
			@ui.Sidebar(ui.SidebarProps{
				ID:          "example-bar",
				NoCookie:    true,
				NoShortcut:  true,
				Collapsible: "icon",
				Label:       "Menu",
				Class:       "absolute h-full",
			}) {
				@ui.SidebarContent(ui.PartProps{}) {
					@ui.SidebarGroup(ui.PartProps{}) {
						@ui.SidebarGroupLabel(ui.PartProps{}) {
							العمل
						}
						@ui.SidebarMenu(ui.PartProps{}) {
							for _, row := range rows {
								@ui.SidebarMenuItem(ui.PartProps{}) {
									@ui.SidebarMenuButton(ui.SidebarMenuButtonProps{Href: "#menu"}) {
										@ui.Icon(ui.IconProps{Name: row.icon})
										<span>{ row.label }</span>
									}
								}
							}
						}
					}
				}
			}
			@sidebarSimpleInset()
		}
	</div>
}

templ sidebarSimpleInset() {
	@ui.SidebarInset(ui.SidebarInsetProps{Tag: "div"}) {
		<header class="flex h-12 items-center gap-2 border-b px-3">
			@ui.SidebarTrigger(ui.SidebarTriggerProps{For: "example-bar"})
			<span class="text-sm font-medium">Overview</span>
		</header>
		<div class="grid flex-1 content-start gap-3 p-4">
			<div class="h-24 rounded-xl bg-muted/50"></div>
			<div class="h-40 rounded-xl bg-muted/50"></div>
		</div>
	}
}
```

## Kuhusu

Alama na hook iliyo ndani ya faili (`.Sidebar`), pamoja na `sheet` kwa simu.

```heex
<.sidebar_provider>
  <.sidebar id="app-sidebar" open={@sidebar_open} collapsible="icon" :let={sb}>
    <.sidebar_header>…</.sidebar_header>
    <.sidebar_content>
      <.sidebar_group>
        <.sidebar_group_label>Jukwaa</.sidebar_group_label>
        <.sidebar_menu>
          <.sidebar_menu_item>
            <.sidebar_menu_button navigate="/calls" current>
              <.icon name="phone" /><span>Simu</span>
            </.sidebar_menu_button>
            <.sidebar_menu_badge>3</.sidebar_menu_badge>
          </.sidebar_menu_item>
        </.sidebar_menu>
      </.sidebar_group>
    </.sidebar_content>
    <.sidebar_footer>…</.sidebar_footer>
    <.sidebar_rail />
  </.sidebar>
  <.sidebar_inset>
    <header><.sidebar_trigger for="app-sidebar" /></header>
    …
  </.sidebar_inset>
</.sidebar_provider>
```

Sehemu ni zile za shadcn, kila moja ni kipengele chake, zikiwa na madarasa yake.

### Kompyuta na simu

Kuanzia kipimo cha `md` (768 px), menyu iko kando ya ukurasa na hujikunja: nje ya ukurasa (`collapsible="offcanvas"`, kwa kawaida) au kuwa safu ya aikoni (`collapsible="icon"`). Chini ya kipimo hicho, menyu imefichwa na `sidebar_trigger` hufungua maudhui yale yale ndani ya `sheet` kutoka upande wa menyu. Kiungo kikibonyezwa ndani ya paneli, paneli hujifunga.

Kwa hiyo menyu huonyesha maudhui yake mara mbili: mara moja kando ya ukurasa na mara moja ndani ya paneli. Slot yake inapokea `%{mobile: boolean, suffix: "" | "-mobile"}` (`:let={sb}`). Kitu chochote ndani chenye `id` (`dropdown_menu`, `sidebar_menu_button` yenye `tooltip`) kiongeze `sb.suffix` kwenye `id` yake, ili nakala mbili zisishiriki `id`: `id={"user-menu" <> sb.suffix}`.

### Wazi, imekunjwa na kuki

- `open` ni hali ya seva: `true` wazi, `false` imekunjwa. Seva ikiibadilisha, menyu hufuata bila tukio kurudi.
- Mtumiaji huikunja au kuifungua kwa `sidebar_trigger`, `sidebar_rail`, `Ctrl + B` au `⌘ + B`, au `MojaUI.JS.toggle("#app-sidebar")`. Hilo hutuma `on_open_change` na `%{"id" => "app-sidebar", "open" => false}`, na huhifadhi hali kwenye kuki `sidebar_state` kwa wiki moja, kama shadcn.
- Hook inapoanza (ukurasa ukipakiwa, au uabiri wa moja kwa moja), kuki iliyohifadhiwa hushinda `open`. Kwa hiyo hali hubaki baada ya kupakia upya na baada ya uabiri, hata kama seva haifuatilii hali hiyo.
- Kuonyesha hali iliyohifadhiwa tangu mchoro wa kwanza, soma kuki kwenye session kupitia plug, kisha uipitishe kama `open`:

```elixir
# router.ex, kwenye pipeline ya :browser baada ya :fetch_session
plug :sidebar_state
defp sidebar_state(conn, _opts),
  do: put_session(conn, "sidebar_state", conn.req_cookies["sidebar_state"])

# LiveView
def mount(_params, session, socket),
  do: {:ok, assign(socket, :sidebar_open, Sidebar.sidebar_open?(session))}
```

## Marejeo ya API

### `<.sidebar_provider>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `style` | `string` | `nil` | inaongezwa baada ya vigeu vya upana, kwa hiyo inaweza kuvibadilisha. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | `sidebar` moja na `sidebar_inset` moja. |

### `<.sidebar>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | `id` ya menyu. `sidebar_trigger` huipokea kama `for`; paneli ya simu ni `<id>-mobile`. |
| `side` | `"start" \| "end"` | `"start"` | ukingo ilipo. `start` na `end` hufuata mwelekeo wa ukurasa. |
| `variant` | `"sidebar" \| "floating" \| "inset"` | `"sidebar"` | `sidebar`, `floating` au `inset`. |
| `collapsible` | `"offcanvas" \| "icon" \| "none"` | `"offcanvas"` | jinsi inavyojikunja: nje ya ukurasa, kuwa safu ya aikoni, au haijikunji kamwe (bila hook, bila paneli). |
| `open` | `boolean` | `true` | wazi au imekunjwa. Seva ndiyo inayoimiliki; ikibadilisha, hakuna tukio linalorudi. |
| `on_open_change` | `any` | `nil` | jina la tukio au `%JS{}`, linalotumwa mtumiaji akiikunja au kuifungua: `%{"id" => id, "open" => boolean}`. |
| `target` | `any` | `nil` | `phx-target` ya `on_open_change`. |
| `cookie` | `any` | `"sidebar_state"` | kuki inayohifadhi hali, au `false` kutohifadhi. |
| `shortcut` | `any` | `"b"` | herufi inayoikunja na kuifungua pamoja na `Ctrl` au `⌘`, au `false` kwa hakuna. |
| `label` | `string` | `nil` | kichwa cha paneli ya simu kwa teknolojia saidizi. Kwa kawaida ni "Menyu ya pembeni". |
| `class` | `any` | `nil` | madarasa ya ziada kwenye chombo (`className` ya shadcn). |
| `rest` | `global` | `—` | sifa nyingine kwenye chombo. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | sehemu za menyu. Huonyeshwa mara mbili; hupokea `%{mobile: boolean, suffix: string}`. |

### `<.sidebar_trigger>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `sidebar` inayoifungua na kuifunga. |
| `label` | `string` | `nil` | jina lake kwa teknolojia saidizi. Kwa kawaida ni "Fungua au funga menyu ya pembeni". |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.sidebar_rail>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | jina lake na `title`. Kwa kawaida ni "Fungua au funga menyu ya pembeni". |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.sidebar_inset>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `tag` | `"main" \| "div"` | `"main"` | `div` inside a page that has a `<main>` already: a page may hold only one. |
| `class` | `any` | `nil` | madarasa ya ziada, yanayoshinda yale ya msingi. |
| `rest` | `global` | `—` | sifa nyingine kwenye kipengele. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui. |

### `<.sidebar_input>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada, yanayoshinda yale ya msingi. |
| `rest` | `global` | `—` | sifa nyingine kwenye kipengele. |

### `<.sidebar_header>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada, yanayoshinda yale ya msingi. |
| `rest` | `global` | `—` | sifa nyingine kwenye kipengele. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui. |

### `<.sidebar_footer>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada, yanayoshinda yale ya msingi. |
| `rest` | `global` | `—` | sifa nyingine kwenye kipengele. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui. |

### `<.sidebar_separator>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada, yanayoshinda yale ya msingi. |
| `rest` | `global` | `—` | sifa nyingine kwenye kipengele. |

### `<.sidebar_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada, yanayoshinda yale ya msingi. |
| `rest` | `global` | `—` | sifa nyingine kwenye kipengele. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui. |

### `<.sidebar_group>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada, yanayoshinda yale ya msingi. |
| `rest` | `global` | `—` | sifa nyingine kwenye kipengele. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui. |

### `<.sidebar_group_label>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada, yanayoshinda yale ya msingi. |
| `rest` | `global` | `—` | sifa nyingine kwenye kipengele. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui. |

### `<.sidebar_group_action>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `label` (Inahitajika) | `string` | `—` | jina lake kwa teknolojia saidizi. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kwa kawaida aikoni moja. |

### `<.sidebar_group_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada, yanayoshinda yale ya msingi. |
| `rest` | `global` | `—` | sifa nyingine kwenye kipengele. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui. |

### `<.sidebar_menu>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada, yanayoshinda yale ya msingi. |
| `rest` | `global` | `—` | sifa nyingine kwenye kipengele. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui. |

### `<.sidebar_menu_item>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada, yanayoshinda yale ya msingi. |
| `rest` | `global` | `—` | sifa nyingine kwenye kipengele. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui. |

### `<.sidebar_menu_button>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | inahitajika pamoja na `tooltip`. Ongeza `suffix` ya slot. |
| `current` | `boolean` | `false` | kipengele cha ukurasa unaoonyeshwa (`isActive` ya shadcn): mandharinyuma ya msisitizo, na `aria-current="page"` kwenye kiungo. |
| `variant` | `"default" \| "outline"` | `"default"` | `default` au `outline`. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | `default` ni 32 px kwenda juu, `sm` 28 px, `lg` 48 px (mistari miwili, picha ya mtu). |
| `tooltip` | `string` | `nil` | maandishi yanayoonekana kando ya kitufe kwenye safu ya aikoni tu. Inahitaji `id`. |
| `navigate` | `string` | `nil` | huonyesha kiungo kinachohamia LiveView mpya. |
| `patch` | `string` | `nil` | huonyesha kiungo kinachosasisha LiveView ya sasa. |
| `href` | `string` | `nil` | huonyesha kiungo cha kawaida. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | sifa nyingine kwenye kitufe au kiungo. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | aikoni na `<span>` yenye maandishi; `span` ya mwisho hufupishwa. |

### `<.sidebar_menu_action>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `label` (Inahitajika) | `string` | `—` | jina lake kwa teknolojia saidizi. |
| `show_on_hover` | `boolean` | `false` | imefichwa hadi kipengele kiguswe na kipanya au kipate kitovu (kuanzia `md`). |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kwa kawaida aikoni moja. |

### `<.sidebar_menu_badge>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | idadi, kama `3`. |

### `<.sidebar_menu_skeleton>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `show_icon` | `boolean` | `false` | huonyesha kishika-nafasi cha aikoni pia. |
| `width` | `string` | `"70%"` | upana wa mstari wa maandishi. shadcn huchagua 50 hadi 90 % bila mpangilio; upana usiobadilika hautikisiki kila sasisho. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.sidebar_menu_sub>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada, yanayoshinda yale ya msingi. |
| `rest` | `global` | `—` | sifa nyingine kwenye kipengele. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui. |

### `<.sidebar_menu_sub_item>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | madarasa ya ziada, yanayoshinda yale ya msingi. |
| `rest` | `global` | `—` | sifa nyingine kwenye kipengele. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui. |

### `<.sidebar_menu_sub_button>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `current` | `boolean` | `false` | ukurasa unaoonyeshwa: `aria-current="page"`. |
| `size` | `"sm" \| "md"` | `"md"` | `sm` au `md`. |
| `navigate` | `string` | `nil` | huonyesha kiungo kinachohamia LiveView mpya. |
| `patch` | `string` | `nil` | huonyesha kiungo kinachosasisha LiveView ya sasa. |
| `href` | `string` | `nil` | huonyesha kiungo cha kawaida. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  |  |

## Marejeo ya API (Go)

### `ui.SidebarProvider`

`SidebarProvider(p SidebarProviderProps)`

SidebarProvider is the page frame holding a Sidebar and SidebarInset.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Style` | `templ.SafeCSS` | inaongezwa baada ya vigeu vya upana, kwa hiyo inaweza kuvibadilisha. |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.Sidebar`

`Sidebar(p SidebarProps)`

Sidebar renders a collapsible desktop sidebar and its mobile sheet counterpart.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | ID is required; SidebarTrigger uses it as For, and the phone sheet is ID+"-mobile". |
| `Side` | `string` | ukingo ilipo. `start` na `end` hufuata mwelekeo wa ukurasa. |
| `Variant` | `string` | `sidebar`, `floating` au `inset`. |
| `Collapsible` | `string` | jinsi inavyojikunja: nje ya ukurasa, kuwa safu ya aikoni, au haijikunji kamwe (bila hook, bila paneli). |
| `Collapsed` | `bool` | Collapsed starts the sidebar collapsed (false = expanded, the default). |
| `OnOpenChange` | `moja.JS` | OnOpenChange runs when the user collapses or expands the sidebar. |
| `Cookie` | `string` | Cookie is the cookie name for persisting state (default "sidebar_state"). |
| `NoCookie` | `bool` | NoCookie disables cookie persistence. |
| `Shortcut` | `string` | Shortcut is the key toggled with Ctrl/Cmd (default "b"). |
| `NoShortcut` | `bool` | NoShortcut disables the keyboard shortcut. |
| `Label` | `string` | kichwa cha paneli ya simu kwa teknolojia saidizi. Kwa kawaida ni "Menyu ya pembeni". |
| `Content` | `func(SidebarContext) templ.Component` | Content renders the sidebar body with desktop/mobile context. When nil, children are rendered. |
| `Class` | `string` | madarasa ya ziada kwenye chombo (`className` ya shadcn). |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SidebarTrigger`

`SidebarTrigger(p SidebarTriggerProps)`

SidebarTrigger is a ghost icon button that toggles the sidebar or phone sheet.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `For` | `string` | `id` ya `sidebar` inayoifungua na kuifunga. |
| `Label` | `string` | jina lake kwa teknolojia saidizi. Kwa kawaida ni "Fungua au funga menyu ya pembeni". |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SidebarRail`

`SidebarRail(p SidebarRailProps)`

SidebarRail is a thin strip on the sidebar's inner edge that toggles it when clicked.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Label` | `string` | jina lake na `title`. Kwa kawaida ni "Fungua au funga menyu ya pembeni". |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SidebarInset`

`SidebarInset(p SidebarInsetProps)`

SidebarInset is the page content beside the sidebar.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Tag` | `string` | `div` inside a page that has a `<main>` already: a page may hold only one. |
| `Class` | `string` | madarasa ya ziada, yanayoshinda yale ya msingi. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SidebarInput`

`SidebarInput(p InputProps)`

SidebarInput is a compact input styled for the sidebar.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Control.ID` | `string` | Id ya kidhibiti, ambayo lebo yake inaielekezea. |
| `Control.Name` | `string` | Jina la sehemu kwenye fomu. |
| `Control.Value` | `string` | Thamani inayoonyesha. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Kama thamani ina kosa. |
| `Control.Disabled` | `bool` | Kama kimezimwa. |
| `Type` | `string` | Type is one of the text-like types of an input. text is the default. |
| `Variant` | `string` | outline, filled or underline. |
| `Size` | `string` | sm, default or lg. |
| `Class` | `string` | madarasa ya ziada, yanayoshinda yale ya msingi. |
| `Attrs` | `templ.Attributes` | Attrs are spread on the input: placeholder, autocomplete, required, hx-*. |

### `ui.SidebarHeader`

`SidebarHeader(p PartProps)`

SidebarHeader sits at the top of the sidebar.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada, yanayoshinda yale ya msingi. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SidebarFooter`

`SidebarFooter(p PartProps)`

SidebarFooter sits at the bottom of the sidebar.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada, yanayoshinda yale ya msingi. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SidebarSeparator`

`SidebarSeparator(p PartProps)`

SidebarSeparator is a horizontal divider inside the sidebar.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada, yanayoshinda yale ya msingi. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SidebarContent`

`SidebarContent(p PartProps)`

SidebarContent is the scrolling middle section of the sidebar.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada, yanayoshinda yale ya msingi. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SidebarGroup`

`SidebarGroup(p PartProps)`

SidebarGroup groups related menu items inside SidebarContent.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada, yanayoshinda yale ya msingi. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SidebarGroupLabel`

`SidebarGroupLabel(p PartProps)`

SidebarGroupLabel is the heading of a SidebarGroup; it fades out on the icon rail.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada, yanayoshinda yale ya msingi. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SidebarGroupAction`

`SidebarGroupAction(p SidebarGroupActionProps)`

SidebarGroupAction is an icon button at the end of a SidebarGroup label row.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Label` | `string` | jina lake kwa teknolojia saidizi. |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SidebarGroupContent`

`SidebarGroupContent(p PartProps)`

SidebarGroupContent wraps the items inside a SidebarGroup.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada, yanayoshinda yale ya msingi. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SidebarMenu`

`SidebarMenu(p PartProps)`

SidebarMenu is a list of navigation items.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada, yanayoshinda yale ya msingi. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SidebarMenuItem`

`SidebarMenuItem(p PartProps)`

SidebarMenuItem is one item in a SidebarMenu.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada, yanayoshinda yale ya msingi. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SidebarMenuButton`

`SidebarMenuButton(p SidebarMenuButtonProps)`

SidebarMenuButton is a row of a SidebarMenu, rendered as a link or button.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | ID is required when Tooltip is set. Append SidebarContext.Suffix to keep desktop and mobile unique. |
| `Current` | `bool` | kipengele cha ukurasa unaoonyeshwa (`isActive` ya shadcn): mandharinyuma ya msisitizo, na `aria-current="page"` kwenye kiungo. |
| `Variant` | `string` | `default` au `outline`. |
| `Size` | `string` | `default` ni 32 px kwenda juu, `sm` 28 px, `lg` 48 px (mistari miwili, picha ya mtu). |
| `Tooltip` | `string` | maandishi yanayoonekana kando ya kitufe kwenye safu ya aikoni tu. Inahitaji `id`. |
| `Href` | `string` | huonyesha kiungo cha kawaida. |
| `Patch` | `string` |  |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SidebarMenuAction`

`SidebarMenuAction(p SidebarMenuActionProps)`

SidebarMenuAction is a small icon button at the end of a menu row.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Label` | `string` | jina lake kwa teknolojia saidizi. |
| `ShowOnHover` | `bool` | imefichwa hadi kipengele kiguswe na kipanya au kipate kitovu (kuanzia `md`). |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SidebarMenuBadge`

`SidebarMenuBadge(p PartProps)`

SidebarMenuBadge shows a count at the end of a menu row; hidden on the icon rail.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SidebarMenuSkeleton`

`SidebarMenuSkeleton(p SidebarMenuSkeletonProps)`

SidebarMenuSkeleton renders a placeholder row while the menu loads.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ShowIcon` | `bool` | huonyesha kishika-nafasi cha aikoni pia. |
| `Width` | `string` | Width of the text bar (default "70%"). |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SidebarMenuSub`

`SidebarMenuSub(p PartProps)`

SidebarMenuSub is a nested list under a menu item.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada, yanayoshinda yale ya msingi. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SidebarMenuSubItem`

`SidebarMenuSubItem(p PartProps)`

SidebarMenuSubItem is one item in a SidebarMenuSub.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | madarasa ya ziada, yanayoshinda yale ya msingi. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SidebarMenuSubButton`

`SidebarMenuSubButton(p SidebarMenuSubButtonProps)`

SidebarMenuSubButton is a link inside a SidebarMenuSub.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Current` | `bool` | ukurasa unaoonyeshwa: `aria-current="page"`. |
| `Size` | `string` | `sm` au `md`. |
| `Href` | `string` | huonyesha kiungo cha kawaida. |
| `Patch` | `string` |  |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SidebarContext`

SidebarContext is passed to SidebarProps.Content so desktop and mobile copies can build distinct element ids with Suffix ("" on desktop, "-mobile" in the sheet).

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Mobile` | `bool` |  |
| `Suffix` | `string` |  |

### `ui.SidebarOpen`

`SidebarOpen(cookies map[string]string, name string, defaultOpen bool) bool`

SidebarOpen reads the saved sidebar state from cookies: true (expanded) unless the cookie holds "false".

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Ctrl + B`, `⌘ + B` | Hukunja au kufungua menyu; kwenye simu, hufungua au kufunga paneli |
| `Tab` | Hupita kwenye viungo na vitufe vya menyu. Menyu iliyokunjwa nje ya ukurasa hurukwa |
| `Escape` | Hufunga paneli kwenye simu na kurudisha kitovu kwenye kitufe cha kufungua |
