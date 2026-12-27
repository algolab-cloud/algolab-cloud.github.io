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

## Usakinishaji

```bash
mix moja_ui.add sidebar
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

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Ctrl + B`, `⌘ + B` | Hukunja au kufungua menyu; kwenye simu, hufungua au kufunga paneli |
| `Tab` | Hupita kwenye viungo na vitufe vya menyu. Menyu iliyokunjwa nje ya ukurasa hurukwa |
| `Escape` | Hufunga paneli kwenye simu na kurudisha kitovu kwenye kitufe cha kufungua |
