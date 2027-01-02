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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"slices"
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSidebarCalendarBasic() Example {
	return &sidebarCalendarDay{day: "2026-10-16", off: []string{"birthdays"}, withGroups: true}
}

type sidebarCalendarDay struct {
	day        string
	off        []string
	withGroups bool
	noKeys     bool
}

func (s *sidebarCalendarDay) handle(e *Event) {
	switch e.Name {
	case "day":
		if v := e.get("value"); v != "" {
			s.day = v
		}
	case "toggle":
		id := e.get("id")
		if slices.Contains(s.off, id) {
			s.off = slices.DeleteFunc(s.off, func(x string) bool { return x == id })
		} else {
			s.off = append(s.off, id)
		}
	}
}

templ (s *sidebarCalendarDay) view() {
	{{
		var groups []ui.SidebarCalendarGroup
		var onToggle moja.JS
		if s.withGroups {
			groups = sidebarCalendarGroups(ctx, s.off)
			onToggle = moja.Post("toggle")
		}
		plan := sidebarCalendarPlan(ctx, s.day, s.off)
	}}
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarCalendar(ui.SidebarCalendarProps{
			ID:           "example-app",
			Brand:        "Workspace",
			BrandNote:    "Main branch",
			User:         sidebarCalendarUser(ctx),
			Value:        s.day,
			OnDateChange: moja.Post("day"),
			Groups:       groups,
			OnToggle:     onToggle,
			NoShortcut:   s.noKeys,
			NoCookie:     s.noKeys,
			AccountMenu:  sidebarCalendarAccountMenu(),
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		}) {
			<ul id="example-plan" class="max-w-md divide-y text-sm">
				for _, ev := range plan {
					<li class="flex gap-4 py-2">
						<span class="text-muted-foreground tabular-nums">{ ev.time }</span>
						<span class="font-medium">{ ev.what }</span>
					</li>
				}
			</ul>
			if len(plan) == 0 {
				<p class="text-sm text-muted-foreground">
					Nothing on this day.
				</p>
			}
		}
	</div>
}

func sidebarCalendarUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

templ sidebarCalendarAccountMenu() {
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Patch: "?page=settings"}) {
		@ui.Icon(ui.IconProps{Name: "settings"})
		Settings
	}
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
		@ui.Icon(ui.IconProps{Name: "log-out"})
		Sign out
	}
}

func sidebarCalendarGroups(ctx context.Context, off []string) []ui.SidebarCalendarGroup {
	return []ui.SidebarCalendarGroup{
		{
			ID:    "mine",
			Label: "My calendars",
			Items: []ui.SidebarCalendarItem{
				{ID: "work", Label: "Work", Checked: !slices.Contains(off, "work")},
				{ID: "home", Label: "Family", Checked: !slices.Contains(off, "home")},
			},
		},
		{
			ID:    "other",
			Label: "Others",
			Items: []ui.SidebarCalendarItem{
				{ID: "holidays", Label: "Public holidays", Checked: !slices.Contains(off, "holidays")},
				{ID: "birthdays", Label: "Birthdays", Checked: !slices.Contains(off, "birthdays")},
			},
		},
	}
}

type sidebarCalendarEvent struct{ time, what string }

func sidebarCalendarPlan(ctx context.Context, day string, off []string) []sidebarCalendarEvent {
	if strings.HasSuffix(day, "-25") {
		return nil
	}
	all := []struct{ time, what, list string }{
		{"09:00", "Stock count", "work"},
		{"11:30", "Supplier visit", "work"},
		{"17:00", "School meeting", "home"},
	}
	var out []sidebarCalendarEvent
	for _, ev := range all {
		if !slices.Contains(off, ev.list) {
			out = append(out, sidebarCalendarEvent{time: ev.time, what: ev.what})
		}
	}
	return out
}
```

## Installation

```bash
mix moja_ui.add sidebar_calendar
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"slices"
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSidebarCalendarPlain() Example {
	return &sidebarCalendarDay{day: "2026-10-25", noKeys: true}
}

type sidebarCalendarDay struct {
	day        string
	off        []string
	withGroups bool
	noKeys     bool
}

func (s *sidebarCalendarDay) handle(e *Event) {
	switch e.Name {
	case "day":
		if v := e.get("value"); v != "" {
			s.day = v
		}
	case "toggle":
		id := e.get("id")
		if slices.Contains(s.off, id) {
			s.off = slices.DeleteFunc(s.off, func(x string) bool { return x == id })
		} else {
			s.off = append(s.off, id)
		}
	}
}

templ (s *sidebarCalendarDay) view() {
	{{
		var groups []ui.SidebarCalendarGroup
		var onToggle moja.JS
		if s.withGroups {
			groups = sidebarCalendarGroups(ctx, s.off)
			onToggle = moja.Post("toggle")
		}
		plan := sidebarCalendarPlan(ctx, s.day, s.off)
	}}
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarCalendar(ui.SidebarCalendarProps{
			ID:           "example-app",
			Brand:        "Workspace",
			BrandNote:    "Main branch",
			User:         sidebarCalendarUser(ctx),
			Value:        s.day,
			OnDateChange: moja.Post("day"),
			Groups:       groups,
			OnToggle:     onToggle,
			NoShortcut:   s.noKeys,
			NoCookie:     s.noKeys,
			AccountMenu:  sidebarCalendarAccountMenu(),
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		}) {
			<ul id="example-plan" class="max-w-md divide-y text-sm">
				for _, ev := range plan {
					<li class="flex gap-4 py-2">
						<span class="text-muted-foreground tabular-nums">{ ev.time }</span>
						<span class="font-medium">{ ev.what }</span>
					</li>
				}
			</ul>
			if len(plan) == 0 {
				<p class="text-sm text-muted-foreground">
					Nothing on this day.
				</p>
			}
		}
	</div>
}

func sidebarCalendarUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

templ sidebarCalendarAccountMenu() {
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Patch: "?page=settings"}) {
		@ui.Icon(ui.IconProps{Name: "settings"})
		Settings
	}
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
		@ui.Icon(ui.IconProps{Name: "log-out"})
		Sign out
	}
}

func sidebarCalendarGroups(ctx context.Context, off []string) []ui.SidebarCalendarGroup {
	return []ui.SidebarCalendarGroup{
		{
			ID:    "mine",
			Label: "My calendars",
			Items: []ui.SidebarCalendarItem{
				{ID: "work", Label: "Work", Checked: !slices.Contains(off, "work")},
				{ID: "home", Label: "Family", Checked: !slices.Contains(off, "home")},
			},
		},
		{
			ID:    "other",
			Label: "Others",
			Items: []ui.SidebarCalendarItem{
				{ID: "holidays", Label: "Public holidays", Checked: !slices.Contains(off, "holidays")},
				{ID: "birthdays", Label: "Birthdays", Checked: !slices.Contains(off, "birthdays")},
			},
		},
	}
}

type sidebarCalendarEvent struct{ time, what string }

func sidebarCalendarPlan(ctx context.Context, day string, off []string) []sidebarCalendarEvent {
	if strings.HasSuffix(day, "-25") {
		return nil
	}
	all := []struct{ time, what, list string }{
		{"09:00", "Stock count", "work"},
		{"11:30", "Supplier visit", "work"},
		{"17:00", "School meeting", "home"},
	}
	var out []sidebarCalendarEvent
	for _, ev := range all {
		if !slices.Contains(off, ev.list) {
			out = append(out, sidebarCalendarEvent{time: ev.time, what: ev.what})
		}
	}
	return out
}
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"net/url"

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSidebarCalendarPanel() Example {
	return &sidebarCalendarPanel{page: "invoice-1041.pdf"}
}

type sidebarCalendarPanel struct{ page string }

func (s *sidebarCalendarPanel) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "invoice-1041.pdf"
	}
}

templ (s *sidebarCalendarPanel) panel(_ ui.SidebarContext) {
	{{ files := []string{"invoice-1041.pdf", "price-list.csv", "shop.jpg"} }}
	@ui.SidebarGroup(ui.PartProps{}) {
		@ui.SidebarGroupLabel(ui.PartProps{}) {
			Files
		}
		@ui.SidebarMenu(ui.PartProps{}) {
			for _, name := range files {
				@ui.SidebarMenuItem(ui.PartProps{}) {
					@ui.SidebarMenuButton(ui.SidebarMenuButtonProps{
						Patch:   "?page=" + name,
						Current: s.page == name,
						Class:   "max-md:h-10",
					}) {
						@ui.Icon(ui.IconProps{Name: "scroll-text"})
						<span>{ name }</span>
					}
				}
			}
		}
	}
}

templ (s *sidebarCalendarPanel) view() {
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarCalendar(ui.SidebarCalendarProps{
			ID:           "example-app",
			Brand:        "Workspace",
			BrandNote:    "Main branch",
			User:         sidebarCalendarUser(ctx),
			Breadcrumb:   []ui.PagePathItem{{Label: s.page}},
			NoShortcut:   true,
			NoCookie:     true,
			AccountMenu:  sidebarCalendarAccountMenu(),
			Panel:        s.panel,
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		}) {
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
	</div>
}

func sidebarCalendarUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

templ sidebarCalendarAccountMenu() {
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

## API Reference (Go)

### `ui.SidebarCalendar`

`SidebarCalendar(p SidebarCalendarProps)`

SidebarCalendar renders a page with a calendar and filter checkboxes in its sidebar.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | Part ids are derived from it. The sidebar is `<id>-sidebar`. |
| `Value` | `string` | Value is the chosen ISO date ("2026-10-16"). |
| `Month` | `string` |  |
| `OnDateChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Groups` | `[]SidebarCalendarGroup` |  |
| `OnToggle` | `moja.JS` | Sends `group` and `id` when one is ticked. |
| `Brand` | `string` | The name at the top of the sidebar. |
| `BrandNote` | `string` | A small line under `brand`. |
| `BrandIcon` | `string` | The icon beside `brand`. |
| `User` | `*SidebarUser` |  |
| `Breadcrumb` | `[]PagePathItem` | Breadcrumb overrides the header path; nil defaults to the formatted Value date. |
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
| `Panel` | `func(SidebarContext) templ.Component` | Panel replaces the calendar and checklist groups when set. |
| `Class` | `string` | Merged into the classes of the whole block. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SidebarCalendarGroup`

SidebarCalendarGroup is a labelled group of checkboxes under the sidebar calendar.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Label` | `string` |  |
| `Items` | `[]SidebarCalendarItem` |  |

### `ui.SidebarCalendarItem`

SidebarCalendarItem is one checkbox row under the sidebar calendar.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Label` | `string` |  |
| `Checked` | `bool` |  |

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
