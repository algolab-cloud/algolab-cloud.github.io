# Sidebar

An app's side navigation, with groups, counts and the current page, that collapses to an icon rail or off the page, keeps its state in a cookie, and becomes a sheet on phones.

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

## Installation

```bash
mix moja_ui.add sidebar
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

Wrap the page in `sidebar_provider/1`, then place the sidebar beside `sidebar_inset/1`.

```heex
<.sidebar_provider>
  <.sidebar id="main-sidebar">
    <.sidebar_content>
      <.sidebar_menu>
        <.sidebar_menu_item>
          <.sidebar_menu_button href="/orders">Orders</.sidebar_menu_button>
        </.sidebar_menu_item>
      </.sidebar_menu>
    </.sidebar_content>
  </.sidebar>
  <.sidebar_inset>
    <.sidebar_trigger for="main-sidebar" />
  </.sidebar_inset>
</.sidebar_provider>
```

## Composition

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

## State and keys

The server owns `open`; `on_open_change` tells it when the person changes it. `Ctrl` or `⌘` with `B` toggles the sidebar; set `shortcut` to another letter or `false`.

## Examples

### Header and footer

A header with the business and a search, and a footer that stays at the bottom.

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

### Badges and actions

A count or a small button at the end of a menu row.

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

### Submenu

A section that opens and closes, built with the native details element.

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

### Floating

The sidebar as its own card beside the page.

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

### Inset

The page sits as a rounded card inside the sidebar's colour.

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

### Off canvas with a rail

It slides fully away. The thin rail on its edge brings it back.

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

### Loading

Placeholder rows while the menu comes from the server.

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

### Right to left

The sidebar stands at the start of the line, which is the right.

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

## About

Markup and a colocated hook (`.Sidebar`), plus `sheet` for phones.

    <.sidebar_provider>
      <.sidebar id="app-sidebar" open={@sidebar_open} collapsible="icon" :let={sb}>
        <.sidebar_header>…</.sidebar_header>
        <.sidebar_content>
          <.sidebar_group>
            <.sidebar_group_label>Platform</.sidebar_group_label>
            <.sidebar_menu>
              <.sidebar_menu_item>
                <.sidebar_menu_button navigate="/calls" current>
                  <.icon name="phone" /><span>Calls</span>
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

The parts are shadcn's, one function each, with its class strings.

### Desktop and phone

From the `md` breakpoint (768 px) up, the sidebar sits beside the page and
collapses: off the page (`collapsible="offcanvas"`, the default) or to a rail
of icons (`collapsible="icon"`). Below it, the sidebar is hidden and
`sidebar_trigger` opens the same content in a `sheet` from the sidebar's
side. A link pressed inside the sheet closes it.

So the sidebar renders its content twice: once beside the page and once in
the sheet. Its slot gets `%{mobile: boolean, suffix: "" | "-mobile"}`
(`:let={sb}`). Anything inside that has an `id` (a `dropdown_menu`, a
`sidebar_menu_button` with a `tooltip`) must add `sb.suffix` to it, so the two
copies never share an id: `id={"user-menu" <> sb.suffix}`.

### Open, collapsed and the cookie

- `open` is the server's state: `true` expanded, `false` collapsed. When the
  server changes it, the sidebar follows without sending an event back.
- The person collapses or expands it with `sidebar_trigger`, `sidebar_rail`,
  `Ctrl + B` or `⌘ + B`, or `MojaUI.JS.toggle("#app-sidebar")`. That sends
  `on_open_change` with `%{"id" => "app-sidebar", "open" => false}`, and saves
  the state in the cookie `sidebar_state` for a week, as shadcn does.
- When the hook mounts (a page load, a live navigation), a saved cookie wins
  over `open`. So the state survives a reload and a live navigation even when
  the server does not track it.
- To render the saved state on the first paint, read the cookie into the
  session in a plug, and pass it as `open`:

      # router.ex, in the :browser pipeline after :fetch_session
      plug :sidebar_state
      defp sidebar_state(conn, _opts),
        do: put_session(conn, "sidebar_state", conn.req_cookies["sidebar_state"])

      # the LiveView
      def mount(_params, session, socket),
        do: {:ok, assign(socket, :sidebar_open, Sidebar.sidebar_open?(session))}

## API Reference

### `<.sidebar_provider>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `style` | `string` | `nil` | Added after the width variables, so it can change them. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | One `sidebar` and one `sidebar_inset`. |

### `<.sidebar>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | The sidebar's id. `sidebar_trigger` takes it as `for`; the phone sheet is `<id>-mobile`. |
| `side` | `"start" \| "end"` | `"start"` | The edge it sits on. `start` and `end` follow the page's direction. |
| `variant` | `"sidebar" \| "floating" \| "inset"` | `"sidebar"` |  |
| `collapsible` | `"offcanvas" \| "icon" \| "none"` | `"offcanvas"` | How it collapses: off the page, to an icon rail, or not at all (no hook, no sheet). |
| `open` | `boolean` | `true` | Expanded or collapsed. The server owns it; changing it sends no event back. |
| `on_open_change` | `any` | `nil` | Event name or `%JS{}`, sent when the person collapses or expands it: `%{"id" => id, "open" => boolean}`. |
| `target` | `any` | `nil` | `phx-target` for `on_open_change`. |
| `cookie` | `any` | `"sidebar_state"` | The cookie that keeps the state, or `false` to keep none. |
| `shortcut` | `any` | `"b"` | The letter that toggles it with `Ctrl` or `⌘`, or `false` for none. |
| `label` | `string` | `nil` | The phone sheet's title for assistive technology. Defaults to the translated "Sidebar". |
| `class` | `any` | `nil` | Merged onto the container (shadcn's `className`). |
| `rest` | `global` | `—` | Spread on the container. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The parts. Rendered twice; gets `%{mobile: boolean, suffix: string}`. |

### `<.sidebar_trigger>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `sidebar` it toggles. |
| `label` | `string` | `nil` | Its name for assistive technology. Defaults to the translated "Toggle Sidebar". |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.sidebar_rail>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | Its name and title. Defaults to the translated "Toggle Sidebar". |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.sidebar_inset>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `tag` | `"main" \| "div"` | `"main"` | `div` inside a page that has a `<main>` already: a page may hold only one. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.sidebar_input>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.sidebar_header>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.sidebar_footer>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.sidebar_separator>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.sidebar_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.sidebar_group>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.sidebar_group_label>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.sidebar_group_action>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `label` (Required) | `string` | `—` | Its name for assistive technology. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | Usually one icon. |

### `<.sidebar_group_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.sidebar_menu>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.sidebar_menu_item>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.sidebar_menu_button>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | Required with `tooltip`. Add the slot's `suffix`. |
| `current` | `boolean` | `false` | The item of the page being shown (shadcn's `isActive`): the accent background, and `aria-current="page"` on a link. |
| `variant` | `"default" \| "outline"` | `"default"` |  |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` | `default` is 32 px high, `sm` 28 px, `lg` 48 px (two lines, an avatar). |
| `tooltip` | `string` | `nil` | Text shown beside the button on the icon rail only. Needs `id`. |
| `navigate` | `string` | `nil` | Renders a link that navigates (a new LiveView). |
| `patch` | `string` | `nil` | Renders a link that patches the current LiveView. |
| `href` | `string` | `nil` | Renders a plain link. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the button or link. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | An icon and a `<span>` with the text; the last `span` is truncated. |

### `<.sidebar_menu_action>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `label` (Required) | `string` | `—` | Its name for assistive technology. |
| `show_on_hover` | `boolean` | `false` | Hidden until the item is hovered or has focus (from `md` up). |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | Usually one icon. |

### `<.sidebar_menu_badge>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | A count, such as `3`. |

### `<.sidebar_menu_skeleton>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `show_icon` | `boolean` | `false` |  |
| `width` | `string` | `"70%"` | The text bar's width. shadcn picks 50 to 90 % at random; a fixed one does not move on every patch. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.sidebar_menu_sub>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.sidebar_menu_sub_item>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.sidebar_menu_sub_button>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `current` | `boolean` | `false` | The page being shown: `aria-current="page"`. |
| `size` | `"sm" \| "md"` | `"md"` |  |
| `navigate` | `string` | `nil` |  |
| `patch` | `string` | `nil` |  |
| `href` | `string` | `nil` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## API Reference (Go)

### `ui.SidebarProvider`

`SidebarProvider(p SidebarProviderProps)`

SidebarProvider is the page frame holding a Sidebar and SidebarInset.

| Field | Type | Description |
| --- | --- | --- |
| `Style` | `templ.SafeCSS` | Style is appended after the --sidebar-width and --sidebar-width-icon variables. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.Sidebar`

`Sidebar(p SidebarProps)`

Sidebar renders a collapsible desktop sidebar and its mobile sheet counterpart.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | ID is required; SidebarTrigger uses it as For, and the phone sheet is ID+"-mobile". |
| `Side` | `string` | "start" (default) or "end". |
| `Variant` | `string` | "sidebar" (default), "floating", or "inset". |
| `Collapsible` | `string` | "offcanvas" (default), "icon", or "none". |
| `Collapsed` | `bool` | Collapsed starts the sidebar collapsed (false = expanded, the default). |
| `OnOpenChange` | `moja.JS` | OnOpenChange runs when the user collapses or expands the sidebar. |
| `Cookie` | `string` | Cookie is the cookie name for persisting state (default "sidebar_state"). |
| `NoCookie` | `bool` | NoCookie disables cookie persistence. |
| `Shortcut` | `string` | Shortcut is the key toggled with Ctrl/Cmd (default "b"). |
| `NoShortcut` | `bool` | NoShortcut disables the keyboard shortcut. |
| `Label` | `string` | Label is the phone sheet's accessible title (defaults to "Sidebar"). |
| `Content` | `func(SidebarContext) templ.Component` | Content renders the sidebar body with desktop/mobile context. When nil, children are rendered. |
| `Class` | `string` | Merged onto the container (shadcn's `className`). |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SidebarTrigger`

`SidebarTrigger(p SidebarTriggerProps)`

SidebarTrigger is a ghost icon button that toggles the sidebar or phone sheet.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | For is the ID of the Sidebar it toggles. |
| `Label` | `string` | Its name for assistive technology. Defaults to the translated "Toggle Sidebar". |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SidebarRail`

`SidebarRail(p SidebarRailProps)`

SidebarRail is a thin strip on the sidebar's inner edge that toggles it when clicked.

| Field | Type | Description |
| --- | --- | --- |
| `Label` | `string` | Its name and title. Defaults to the translated "Toggle Sidebar". |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SidebarInset`

`SidebarInset(p SidebarInsetProps)`

SidebarInset is the page content beside the sidebar.

| Field | Type | Description |
| --- | --- | --- |
| `Tag` | `string` | "main" (default) or "div". |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SidebarInput`

`SidebarInput(p InputProps)`

SidebarInput is a compact input styled for the sidebar.

| Field | Type | Description |
| --- | --- | --- |
| `Control.ID` | `string` | The id of the control, which its label points to. |
| `Control.Name` | `string` | The name of the field in the form. |
| `Control.Value` | `string` | The value it shows. |
| `Control.DescribedBy` | `string` | DescribedBy holds the ids of the description and of the error. |
| `Control.Invalid` | `bool` | Whether the value is wrong. |
| `Control.Disabled` | `bool` | Whether it is switched off. |
| `Type` | `string` | Type is one of the text-like types of an input. text is the default. |
| `Variant` | `string` | outline, filled or underline. |
| `Size` | `string` | sm, default or lg. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | Attrs are spread on the input: placeholder, autocomplete, required, hx-*. |

### `ui.SidebarHeader`

`SidebarHeader(p PartProps)`

SidebarHeader sits at the top of the sidebar.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SidebarFooter`

`SidebarFooter(p PartProps)`

SidebarFooter sits at the bottom of the sidebar.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SidebarSeparator`

`SidebarSeparator(p PartProps)`

SidebarSeparator is a horizontal divider inside the sidebar.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SidebarContent`

`SidebarContent(p PartProps)`

SidebarContent is the scrolling middle section of the sidebar.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SidebarGroup`

`SidebarGroup(p PartProps)`

SidebarGroup groups related menu items inside SidebarContent.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SidebarGroupLabel`

`SidebarGroupLabel(p PartProps)`

SidebarGroupLabel is the heading of a SidebarGroup; it fades out on the icon rail.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SidebarGroupAction`

`SidebarGroupAction(p SidebarGroupActionProps)`

SidebarGroupAction is an icon button at the end of a SidebarGroup label row.

| Field | Type | Description |
| --- | --- | --- |
| `Label` | `string` | Label is required for assistive technology. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SidebarGroupContent`

`SidebarGroupContent(p PartProps)`

SidebarGroupContent wraps the items inside a SidebarGroup.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SidebarMenu`

`SidebarMenu(p PartProps)`

SidebarMenu is a list of navigation items.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SidebarMenuItem`

`SidebarMenuItem(p PartProps)`

SidebarMenuItem is one item in a SidebarMenu.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SidebarMenuButton`

`SidebarMenuButton(p SidebarMenuButtonProps)`

SidebarMenuButton is a row of a SidebarMenu, rendered as a link or button.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | ID is required when Tooltip is set. Append SidebarContext.Suffix to keep desktop and mobile unique. |
| `Current` | `bool` | The item of the page being shown (shadcn's `isActive`): the accent background, and `aria-current="page"` on a link. |
| `Variant` | `string` | "default" or "outline". |
| `Size` | `string` | "default" (32px), "sm" (28px), or "lg" (48px). |
| `Tooltip` | `string` | Tooltip text shown on the icon rail only. Requires ID. |
| `Href` | `string` | Href renders a link; Patch renders an htmx link; neither renders a button. |
| `Patch` | `string` |  |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SidebarMenuAction`

`SidebarMenuAction(p SidebarMenuActionProps)`

SidebarMenuAction is a small icon button at the end of a menu row.

| Field | Type | Description |
| --- | --- | --- |
| `Label` | `string` | Label is required for assistive technology. |
| `ShowOnHover` | `bool` | ShowOnHover hides the button until the row is hovered or focused on md+. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SidebarMenuBadge`

`SidebarMenuBadge(p PartProps)`

SidebarMenuBadge shows a count at the end of a menu row; hidden on the icon rail.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SidebarMenuSkeleton`

`SidebarMenuSkeleton(p SidebarMenuSkeletonProps)`

SidebarMenuSkeleton renders a placeholder row while the menu loads.

| Field | Type | Description |
| --- | --- | --- |
| `ShowIcon` | `bool` |  |
| `Width` | `string` | Width of the text bar (default "70%"). |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SidebarMenuSub`

`SidebarMenuSub(p PartProps)`

SidebarMenuSub is a nested list under a menu item.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SidebarMenuSubItem`

`SidebarMenuSubItem(p PartProps)`

SidebarMenuSubItem is one item in a SidebarMenuSub.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SidebarMenuSubButton`

`SidebarMenuSubButton(p SidebarMenuSubButtonProps)`

SidebarMenuSubButton is a link inside a SidebarMenuSub.

| Field | Type | Description |
| --- | --- | --- |
| `Current` | `bool` | The page being shown: `aria-current="page"`. |
| `Size` | `string` | "md" (default) or "sm". |
| `Href` | `string` | Where it leads. |
| `Patch` | `string` |  |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SidebarContext`

SidebarContext is passed to SidebarProps.Content so desktop and mobile copies can build distinct element ids with Suffix ("" on desktop, "-mobile" in the sheet).

| Field | Type | Description |
| --- | --- | --- |
| `Mobile` | `bool` |  |
| `Suffix` | `string` |  |

### `ui.SidebarOpen`

`SidebarOpen(cookies map[string]string, name string, defaultOpen bool) bool`

SidebarOpen reads the saved sidebar state from cookies: true (expanded) unless the cookie holds "false".

## Keyboard

Pattern: none

| Key | Action |
| --- | --- |
| `Ctrl + B`, `⌘ + B` | Collapses or expands the sidebar; on a phone, opens or closes the sheet |
| `Tab` | Moves through the links and buttons in the sidebar. A sidebar collapsed off the page is skipped |
| `Escape` | Closes the sheet on a phone and returns focus to the trigger |
