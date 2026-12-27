# Sidebar Calendar

An app's page with a calendar and lists to tick in the sidebar, showing the chosen day.

```elixir
defmodule MyAppWeb.SidebarCalendarBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarCalendar
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, day: ~D[2026-10-16], off: ["birthdays"])}

  @impl true
  def handle_event("day", %{"value" => value}, socket),
    do: {:noreply, assign(socket, day: Date.from_iso8601!(value))}

  def handle_event("toggle", %{"id" => id}, socket) do
    off = socket.assigns.off
    {:noreply, assign(socket, off: if(id in off, do: off -- [id], else: [id | off]))}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_calendar
        id={"#{@id}-app"}
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        value={@day}
        on_date_change="day"
        target={@myself}
        groups={groups(@off)}
        on_toggle="toggle"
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
        <ul id={"#{@id}-plan"} class="max-w-md divide-y text-sm">
          <li :for={{time, what} <- plan(@day, @off)} class="flex gap-4 py-2">
            <span class="text-muted-foreground tabular-nums">{time}</span>
            <span class="font-medium">{what}</span>
          </li>
        </ul>
        <p :if={plan(@day, @off) == []} class="text-sm text-muted-foreground">
          Nothing on this day.
        </p>
      </.sidebar_calendar>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp groups(off) do
    for {id, label, items} <- [
          {"mine", "My calendars",
           [{"work", "Work"}, {"home", "Family"}]},
          {"other", "Others",
           [
             {"holidays", "Public holidays"},
             {"birthdays", "Birthdays"}
           ]}
        ] do
      %{
        id: id,
        label: label,
        items: for({key, name} <- items, do: %{id: key, label: name, checked: key not in off})
      }
    end
  end

  defp plan(day, off) do
    for {time, what, list} <- [
          {"09:00", "Stock count", "work"},
          {"11:30", "Supplier visit", "work"},
          {"17:00", "School meeting", "home"}
        ],
        day.day != 25,
        list not in off,
        do: {time, what}
  end
end
```

## Installation

```bash
mix moja_ui.add sidebar_calendar
```

## Examples

### The calendar alone

```elixir
defmodule MyAppWeb.SidebarCalendarPlain do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarCalendar
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, day: ~D[2026-10-25], off: [])}

  @impl true
  def handle_event("day", %{"value" => value}, socket),
    do: {:noreply, assign(socket, day: Date.from_iso8601!(value))}

  def handle_event("toggle", %{"id" => id}, socket) do
    off = socket.assigns.off
    {:noreply, assign(socket, off: if(id in off, do: off -- [id], else: [id | off]))}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_calendar
        id={"#{@id}-app"}
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        value={@day}
        on_date_change="day"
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
        <ul id={"#{@id}-plan"} class="max-w-md divide-y text-sm">
          <li :for={{time, what} <- plan(@day, @off)} class="flex gap-4 py-2">
            <span class="text-muted-foreground tabular-nums">{time}</span>
            <span class="font-medium">{what}</span>
          </li>
        </ul>
        <p :if={plan(@day, @off) == []} class="text-sm text-muted-foreground">
          Nothing on this day.
        </p>
      </.sidebar_calendar>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp plan(day, off) do
    for {time, what, list} <- [
          {"09:00", "Stock count", "work"},
          {"11:30", "Supplier visit", "work"},
          {"17:00", "School meeting", "home"}
        ],
        day.day != 25,
        list not in off,
        do: {time, what}
  end
end
```

### Something else in the sidebar

```elixir
defmodule MyAppWeb.SidebarCalendarPanel do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarCalendar
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Sidebar

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "invoice-1041.pdf")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_calendar
        id={"#{@id}-app"}
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        breadcrumb={[%{label: @page}]}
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
        <:panel>
          <.sidebar_group>
            <.sidebar_group_label>Files</.sidebar_group_label>
            <.sidebar_menu>
              <.sidebar_menu_item :for={name <- ~w(invoice-1041.pdf price-list.csv shop.jpg)}>
                <.sidebar_menu_button
                  patch={"?page=#{name}"}
                  current={@page == name}
                  class="max-md:h-10"
                >
                  <.icon name="scroll-text" />
                  <span>{name}</span>
                </.sidebar_menu_button>
              </.sidebar_menu_item>
            </.sidebar_menu>
          </.sidebar_group>
        </:panel>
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
      </.sidebar_calendar>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}
end
```

## About

A block. The frame is `sidebar_simple`'s. The sidebar holds a `calendar` with
lists under it, such as calendars to show or filters; the header names the
chosen day and the page shows it. The host holds the day and what is ticked.
On a phone the sidebar is a sheet.

    <.sidebar_calendar id="app" value={@day} on_date_change="day" groups={@groups}
      on_toggle="toggle" user={@user}>
      …the chosen day…
    </.sidebar_calendar>

`:panel` takes the place of the calendar and the lists, for anything else the
sidebar should hold, such as a tree of files. It is drawn twice, beside the
page and in the sheet: add the `:let`'s `suffix` to any `id` in it. Give
`breadcrumb` too, as there is then no chosen day.

## API Reference

### `<.sidebar_calendar>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | Part ids are derived from it. The sidebar is `<id>-sidebar`. |
| `value` | `any` | `nil` | The chosen day: a `Date` or `"2026-10-16"`. |
| `month` | `any` | `nil` | As on `calendar`. |
| `on_date_change` | `any` | `nil` | As `calendar`'s `on_change`; sends `value`. |
| `groups` | `list` | `[]` | The lists to tick: `%{id: …, label: …, items: […]}`, each item `%{id: …, label: …, checked: …}`. |
| `on_toggle` | `any` | `nil` | Sends `group` and `id` when one is ticked. |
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
| `panel` |  | In place of the calendar and the lists. |

## Keyboard

Pattern: none

| Key | Action |
| --- | --- |
| `Ctrl + B`, `⌘ + B` | Collapses or expands the sidebar; on a phone, opens or closes the sheet |
| `Tab` | Moves through the trigger, the breadcrumb, the sidebar's links and the account button |
| `Enter`, `Space` | On the account button, opens its menu |
| `Escape` | Closes the account menu, or the sheet on a phone |
