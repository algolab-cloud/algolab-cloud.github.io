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

## Installation

```bash
mix moja_ui.add sidebar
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

## Keyboard

Pattern: none

| Key | Action |
| --- | --- |
| `Ctrl + B`, `⌘ + B` | Collapses or expands the sidebar; on a phone, opens or closes the sheet |
| `Tab` | Moves through the links and buttons in the sidebar. A sidebar collapsed off the page is skipped |
| `Escape` | Closes the sheet on a phone and returns focus to the trigger |
