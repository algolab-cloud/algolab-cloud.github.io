# Sidebar Calendar

Ukurasa wa programu wenye kalenda na orodha za kutia alama kwenye menyu ya pembeni, ukionyesha siku iliyochaguliwa.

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

## Usakinishaji

```bash
mix moja_ui.add sidebar_calendar
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Mifano

### Kalenda peke yake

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

### Kitu kingine kwenye menyu ya pembeni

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

## Kuhusu

Sehemu tayari. Menyu ya pembeni ina `calendar` na orodha chini yake; kichwa kinataja siku iliyochaguliwa na ukurasa unaionyesha. `:panel` inachukua nafasi ya kalenda na orodha, kwa kitu kingine kama mti wa faili; toa pia `breadcrumb`.

## Marejeo ya API

### `<.sidebar_calendar>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya sehemu zake vinatokana nayo. Menyu ya pembeni ni `<id>-sidebar`. |
| `value` | `any` | `nil` | siku iliyochaguliwa: `Date` au `"2026-10-16"`. |
| `month` | `any` | `nil` | kama kwenye `calendar`. |
| `on_date_change` | `any` | `nil` | kama `on_change` ya `calendar`; hutuma `value`. |
| `groups` | `list` | `[]` | ramani `%{id: …, label: …, items: […]}`, na `open` ya hiari. |
| `on_toggle` | `any` | `nil` | hutuma `group` na `id` kitu kinapotiwa alama. |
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
| `panel` |  | badala ya kalenda na orodha. |

## Marejeo ya API (Go)

### `ui.SidebarCalendar`

`SidebarCalendar(p SidebarCalendarProps)`

SidebarCalendar renders a page with a calendar and filter checkboxes in its sidebar.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | vitambulisho vya sehemu zake vinatokana nayo. Menyu ya pembeni ni `<id>-sidebar`. |
| `Value` | `string` | siku iliyochaguliwa: `Date` au `"2026-10-16"`. |
| `Month` | `string` | kama kwenye `calendar`. |
| `OnDateChange` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
| `Groups` | `[]SidebarCalendarGroup` |  |
| `OnToggle` | `moja.JS` | hutuma `group` na `id` kitu kinapotiwa alama. |
| `Brand` | `string` | jina juu ya menyu ya pembeni. |
| `BrandNote` | `string` | mstari mdogo chini ya `brand`. |
| `BrandIcon` | `string` | aikoni kando ya `brand`. |
| `User` | `*SidebarUser` |  |
| `Breadcrumb` | `[]PagePathItem` | Breadcrumb overrides the header path; nil defaults to the formatted Value date. |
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
| `Panel` | `func(SidebarContext) templ.Component` | badala ya kalenda na orodha. |
| `Class` | `string` | madarasa ya ziada, yanaunganishwa mwisho. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SidebarCalendarGroup`

SidebarCalendarGroup is a labelled group of checkboxes under the sidebar calendar.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Label` | `string` |  |
| `Items` | `[]SidebarCalendarItem` |  |

### `ui.SidebarCalendarItem`

SidebarCalendarItem is one checkbox row under the sidebar calendar.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Label` | `string` |  |
| `Checked` | `bool` |  |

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
