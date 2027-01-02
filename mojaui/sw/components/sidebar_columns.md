# Sidebar Columns

Ukurasa wa programu wenye menyu ya pembeni ya safu mbili: sehemu, na orodha ya iliyochaguliwa.

```elixir
defmodule MyAppWeb.SidebarColumnsBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarColumns
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, section: "inbox", q: "", unread: false)}

  @impl true
  def handle_event("section", %{"id" => id}, socket),
    do: {:noreply, assign(socket, section: id)}

  def handle_event("search", %{"q" => q}, socket), do: {:noreply, assign(socket, q: q)}
  def handle_event("unread", _params, socket), do: {:noreply, update(socket, :unread, &(!&1))}

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "1")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_columns
        id={"#{@id}-app"}
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        sections={sections()}
        section={@section}
        on_section="section"
        entries={entries(@section, @q, @unread == true, @page)}
        target={@myself}
        search={@q}
        on_search="search"
        unread={@unread}
        on_unread="unread"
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
        <div aria-hidden="true" class="grid gap-4 md:grid-cols-3">
          <div :for={_ <- 1..3} class="aspect-video rounded-xl bg-muted/60"></div>
        </div>
        <div aria-hidden="true" class="h-80 rounded-xl bg-muted/60"></div>
      </.sidebar_columns>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp sections do
    [
      %{id: "inbox", label: "Inbox", icon: "inbox"},
      %{id: "sent", label: "Sent", icon: "mail"},
      %{id: "team", label: "Team", icon: "users"}
    ]
  end

  defp entries(section, q, unread, current) do
    needle = String.downcase(q)

    for m <- mail(section),
        String.contains?(String.downcase(m.title <> " " <> m.sub), needle),
        !unread or m.unread,
        do: Map.merge(m, %{patch: "?page=#{m.id}", current: m.id == current})
  end

  defp mail("inbox") do
    [
      %{
        id: "1",
        title: "Asha K.",
        sub: "Order A-1041 is ready?",
        value: "10:42",
        unread: true
      },
      %{
        id: "2",
        title: "Neema J.",
        sub: "Receipt for yesterday",
        value: "09:15",
        unread: true
      },
      %{
        id: "3",
        title: "Juma R.",
        sub: "New delivery address",
        value: "Monday",
        unread: false
      }
    ]
  end

  defp mail("sent") do
    [
      %{
        id: "4",
        title: "Baraka M.",
        sub: "Your order has left",
        value: "Monday",
        unread: false
      }
    ]
  end

  defp mail(_section), do: []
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

func openSidebarColumnsBasic() Example {
	return &sidebarColumnsExample{section: "inbox", page: "1", showFilters: true}
}

type sidebarColumnsExample struct {
	section     string
	q           string
	unread      bool
	page        string
	showFilters bool
	noKeys      bool
}

func (s *sidebarColumnsExample) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "1"
	}
}

func (s *sidebarColumnsExample) handle(e *Event) {
	switch e.Name {
	case "section":
		s.section = e.get("id")
	case "search":
		s.q = e.get("q")
	case "unread":
		s.unread = !s.unread
	}
}

templ (s *sidebarColumnsExample) view() {
	{{
		var search *string
		var unread *bool
		var onSearch, onUnread moja.JS
		if s.showFilters {
			search = &s.q
			unread = &s.unread
			onSearch = moja.Post("search")
			onUnread = moja.Post("unread")
		}
	}}
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarColumns(ui.SidebarColumnsProps{
			ID:           "example-app",
			Brand:        "Workspace",
			BrandNote:    "Main branch",
			User:         sidebarColumnsUser(ctx),
			Sections:     sidebarColumnsSections(ctx),
			Section:      s.section,
			OnSection:    moja.Post("section"),
			Entries:      sidebarColumnsEntries(ctx, s.section, s.q, s.unread, s.page),
			Search:       search,
			OnSearch:     onSearch,
			Unread:       unread,
			OnUnread:     onUnread,
			NoShortcut:   s.noKeys,
			NoCookie:     s.noKeys,
			AccountMenu:  sidebarColumnsAccountMenu(),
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
			if !s.noKeys {
				<div aria-hidden="true" class="grid gap-4 md:grid-cols-3">
					for range 3 {
						<div class="aspect-video rounded-xl bg-muted/60"></div>
					}
				</div>
				<div aria-hidden="true" class="h-80 rounded-xl bg-muted/60"></div>
			}
		}
	</div>
}

func sidebarColumnsUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

func sidebarColumnsSections(ctx context.Context) []ui.SidebarColumnsSection {
	return []ui.SidebarColumnsSection{
		{ID: "inbox", Label: "Inbox", Icon: "inbox"},
		{ID: "sent", Label: "Sent", Icon: "mail"},
		{ID: "team", Label: "Team", Icon: "users"},
	}
}

type sidebarColumnsMail struct {
	id, title, sub, value string
	unread                bool
}

func sidebarColumnsEntries(ctx context.Context, section, q string, unread bool, current string) []ui.SidebarColumnsEntry {
	var mail []sidebarColumnsMail
	switch section {
	case "inbox":
		mail = []sidebarColumnsMail{
			{id: "1", title: "Asha K.", sub: "Order A-1041 is ready?", value: "10:42", unread: true},
			{id: "2", title: "Neema J.", sub: "Receipt for yesterday", value: "09:15", unread: true},
			{id: "3", title: "Juma R.", sub: "New delivery address", value: "Monday", unread: false},
		}
	case "sent":
		mail = []sidebarColumnsMail{
			{id: "4", title: "Baraka M.", sub: "Your order has left", value: "Monday", unread: false},
		}
	}
	needle := strings.ToLower(q)
	var out []ui.SidebarColumnsEntry
	for _, m := range mail {
		if !strings.Contains(strings.ToLower(m.title+" "+m.sub), needle) {
			continue
		}
		if unread && !m.unread {
			continue
		}
		out = append(out, ui.SidebarColumnsEntry{
			Title:   m.title,
			Sub:     m.sub,
			Value:   m.value,
			Unread:  m.unread,
			Current: m.id == current,
			Patch:   "?page=" + m.id,
		})
	}
	return out
}

templ sidebarColumnsAccountMenu() {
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
mix moja_ui.add sidebar_columns
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Mifano

### Zisizosomwa tu

```elixir
defmodule MyAppWeb.SidebarColumnsSearch do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarColumns
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, section: "inbox", q: "", unread: true)}

  @impl true
  def handle_event("section", %{"id" => id}, socket),
    do: {:noreply, assign(socket, section: id)}

  def handle_event("search", %{"q" => q}, socket), do: {:noreply, assign(socket, q: q)}
  def handle_event("unread", _params, socket), do: {:noreply, update(socket, :unread, &(!&1))}

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "1")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_columns
        id={"#{@id}-app"}
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        sections={sections()}
        section={@section}
        on_section="section"
        entries={entries(@section, @q, @unread == true, @page)}
        target={@myself}
        search={@q}
        on_search="search"
        unread={@unread}
        on_unread="unread"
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
      </.sidebar_columns>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp sections do
    [
      %{id: "inbox", label: "Inbox", icon: "inbox"},
      %{id: "sent", label: "Sent", icon: "mail"},
      %{id: "team", label: "Team", icon: "users"}
    ]
  end

  defp entries(section, q, unread, current) do
    needle = String.downcase(q)

    for m <- mail(section),
        String.contains?(String.downcase(m.title <> " " <> m.sub), needle),
        !unread or m.unread,
        do: Map.merge(m, %{patch: "?page=#{m.id}", current: m.id == current})
  end

  defp mail("inbox") do
    [
      %{
        id: "1",
        title: "Asha K.",
        sub: "Order A-1041 is ready?",
        value: "10:42",
        unread: true
      },
      %{
        id: "2",
        title: "Neema J.",
        sub: "Receipt for yesterday",
        value: "09:15",
        unread: true
      },
      %{
        id: "3",
        title: "Juma R.",
        sub: "New delivery address",
        value: "Monday",
        unread: false
      }
    ]
  end

  defp mail("sent") do
    [
      %{
        id: "4",
        title: "Baraka M.",
        sub: "Your order has left",
        value: "Monday",
        unread: false
      }
    ]
  end

  defp mail(_section), do: []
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

func openSidebarColumnsSearch() Example {
	return &sidebarColumnsExample{section: "inbox", page: "1", unread: true, showFilters: true, noKeys: true}
}

type sidebarColumnsExample struct {
	section     string
	q           string
	unread      bool
	page        string
	showFilters bool
	noKeys      bool
}

func (s *sidebarColumnsExample) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "1"
	}
}

func (s *sidebarColumnsExample) handle(e *Event) {
	switch e.Name {
	case "section":
		s.section = e.get("id")
	case "search":
		s.q = e.get("q")
	case "unread":
		s.unread = !s.unread
	}
}

templ (s *sidebarColumnsExample) view() {
	{{
		var search *string
		var unread *bool
		var onSearch, onUnread moja.JS
		if s.showFilters {
			search = &s.q
			unread = &s.unread
			onSearch = moja.Post("search")
			onUnread = moja.Post("unread")
		}
	}}
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarColumns(ui.SidebarColumnsProps{
			ID:           "example-app",
			Brand:        "Workspace",
			BrandNote:    "Main branch",
			User:         sidebarColumnsUser(ctx),
			Sections:     sidebarColumnsSections(ctx),
			Section:      s.section,
			OnSection:    moja.Post("section"),
			Entries:      sidebarColumnsEntries(ctx, s.section, s.q, s.unread, s.page),
			Search:       search,
			OnSearch:     onSearch,
			Unread:       unread,
			OnUnread:     onUnread,
			NoShortcut:   s.noKeys,
			NoCookie:     s.noKeys,
			AccountMenu:  sidebarColumnsAccountMenu(),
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
			if !s.noKeys {
				<div aria-hidden="true" class="grid gap-4 md:grid-cols-3">
					for range 3 {
						<div class="aspect-video rounded-xl bg-muted/60"></div>
					}
				</div>
				<div aria-hidden="true" class="h-80 rounded-xl bg-muted/60"></div>
			}
		}
	</div>
}

func sidebarColumnsUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

func sidebarColumnsSections(ctx context.Context) []ui.SidebarColumnsSection {
	return []ui.SidebarColumnsSection{
		{ID: "inbox", Label: "Inbox", Icon: "inbox"},
		{ID: "sent", Label: "Sent", Icon: "mail"},
		{ID: "team", Label: "Team", Icon: "users"},
	}
}

type sidebarColumnsMail struct {
	id, title, sub, value string
	unread                bool
}

func sidebarColumnsEntries(ctx context.Context, section, q string, unread bool, current string) []ui.SidebarColumnsEntry {
	var mail []sidebarColumnsMail
	switch section {
	case "inbox":
		mail = []sidebarColumnsMail{
			{id: "1", title: "Asha K.", sub: "Order A-1041 is ready?", value: "10:42", unread: true},
			{id: "2", title: "Neema J.", sub: "Receipt for yesterday", value: "09:15", unread: true},
			{id: "3", title: "Juma R.", sub: "New delivery address", value: "Monday", unread: false},
		}
	case "sent":
		mail = []sidebarColumnsMail{
			{id: "4", title: "Baraka M.", sub: "Your order has left", value: "Monday", unread: false},
		}
	}
	needle := strings.ToLower(q)
	var out []ui.SidebarColumnsEntry
	for _, m := range mail {
		if !strings.Contains(strings.ToLower(m.title+" "+m.sub), needle) {
			continue
		}
		if unread && !m.unread {
			continue
		}
		out = append(out, ui.SidebarColumnsEntry{
			Title:   m.title,
			Sub:     m.sub,
			Value:   m.value,
			Unread:  m.unread,
			Current: m.id == current,
			Patch:   "?page=" + m.id,
		})
	}
	return out
}

templ sidebarColumnsAccountMenu() {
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

### Bila vichujio

```elixir
defmodule MyAppWeb.SidebarColumnsRail do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarColumns
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, section: "sent", q: "", unread: nil)}

  @impl true
  def handle_event("section", %{"id" => id}, socket),
    do: {:noreply, assign(socket, section: id)}

  def handle_event("search", %{"q" => q}, socket), do: {:noreply, assign(socket, q: q)}
  def handle_event("unread", _params, socket), do: {:noreply, update(socket, :unread, &(!&1))}

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "1")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_columns
        id={"#{@id}-app"}
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        sections={sections()}
        section={@section}
        on_section="section"
        entries={entries(@section, @q, @unread == true, @page)}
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
      </.sidebar_columns>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp sections do
    [
      %{id: "inbox", label: "Inbox", icon: "inbox"},
      %{id: "sent", label: "Sent", icon: "mail"},
      %{id: "team", label: "Team", icon: "users"}
    ]
  end

  defp entries(section, q, unread, current) do
    needle = String.downcase(q)

    for m <- mail(section),
        String.contains?(String.downcase(m.title <> " " <> m.sub), needle),
        !unread or m.unread,
        do: Map.merge(m, %{patch: "?page=#{m.id}", current: m.id == current})
  end

  defp mail("inbox") do
    [
      %{
        id: "1",
        title: "Asha K.",
        sub: "Order A-1041 is ready?",
        value: "10:42",
        unread: true
      },
      %{
        id: "2",
        title: "Neema J.",
        sub: "Receipt for yesterday",
        value: "09:15",
        unread: true
      },
      %{
        id: "3",
        title: "Juma R.",
        sub: "New delivery address",
        value: "Monday",
        unread: false
      }
    ]
  end

  defp mail("sent") do
    [
      %{
        id: "4",
        title: "Baraka M.",
        sub: "Your order has left",
        value: "Monday",
        unread: false
      }
    ]
  end

  defp mail(_section), do: []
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

func openSidebarColumnsRail() Example {
	return &sidebarColumnsExample{section: "sent", page: "1", noKeys: true}
}

type sidebarColumnsExample struct {
	section     string
	q           string
	unread      bool
	page        string
	showFilters bool
	noKeys      bool
}

func (s *sidebarColumnsExample) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "1"
	}
}

func (s *sidebarColumnsExample) handle(e *Event) {
	switch e.Name {
	case "section":
		s.section = e.get("id")
	case "search":
		s.q = e.get("q")
	case "unread":
		s.unread = !s.unread
	}
}

templ (s *sidebarColumnsExample) view() {
	{{
		var search *string
		var unread *bool
		var onSearch, onUnread moja.JS
		if s.showFilters {
			search = &s.q
			unread = &s.unread
			onSearch = moja.Post("search")
			onUnread = moja.Post("unread")
		}
	}}
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarColumns(ui.SidebarColumnsProps{
			ID:           "example-app",
			Brand:        "Workspace",
			BrandNote:    "Main branch",
			User:         sidebarColumnsUser(ctx),
			Sections:     sidebarColumnsSections(ctx),
			Section:      s.section,
			OnSection:    moja.Post("section"),
			Entries:      sidebarColumnsEntries(ctx, s.section, s.q, s.unread, s.page),
			Search:       search,
			OnSearch:     onSearch,
			Unread:       unread,
			OnUnread:     onUnread,
			NoShortcut:   s.noKeys,
			NoCookie:     s.noKeys,
			AccountMenu:  sidebarColumnsAccountMenu(),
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
			if !s.noKeys {
				<div aria-hidden="true" class="grid gap-4 md:grid-cols-3">
					for range 3 {
						<div class="aspect-video rounded-xl bg-muted/60"></div>
					}
				</div>
				<div aria-hidden="true" class="h-80 rounded-xl bg-muted/60"></div>
			}
		}
	</div>
}

func sidebarColumnsUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

func sidebarColumnsSections(ctx context.Context) []ui.SidebarColumnsSection {
	return []ui.SidebarColumnsSection{
		{ID: "inbox", Label: "Inbox", Icon: "inbox"},
		{ID: "sent", Label: "Sent", Icon: "mail"},
		{ID: "team", Label: "Team", Icon: "users"},
	}
}

type sidebarColumnsMail struct {
	id, title, sub, value string
	unread                bool
}

func sidebarColumnsEntries(ctx context.Context, section, q string, unread bool, current string) []ui.SidebarColumnsEntry {
	var mail []sidebarColumnsMail
	switch section {
	case "inbox":
		mail = []sidebarColumnsMail{
			{id: "1", title: "Asha K.", sub: "Order A-1041 is ready?", value: "10:42", unread: true},
			{id: "2", title: "Neema J.", sub: "Receipt for yesterday", value: "09:15", unread: true},
			{id: "3", title: "Juma R.", sub: "New delivery address", value: "Monday", unread: false},
		}
	case "sent":
		mail = []sidebarColumnsMail{
			{id: "4", title: "Baraka M.", sub: "Your order has left", value: "Monday", unread: false},
		}
	}
	needle := strings.ToLower(q)
	var out []ui.SidebarColumnsEntry
	for _, m := range mail {
		if !strings.Contains(strings.ToLower(m.title+" "+m.sub), needle) {
			continue
		}
		if unread && !m.unread {
			continue
		}
		out = append(out, ui.SidebarColumnsEntry{
			Title:   m.title,
			Sub:     m.sub,
			Value:   m.value,
			Unread:  m.unread,
			Current: m.id == current,
			Patch:   "?page=" + m.id,
		})
	}
	return out
}

templ sidebarColumnsAccountMenu() {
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

Sehemu tayari. Fremu ni ya `sidebar_simple`. Safu nyembamba ya aikoni inachagua sehemu; kando yake ni orodha ya sehemu hiyo, yenye utafutaji na swichi ya "Zisizosomwa tu" pale mfumo wako unapozitoa. Ikikunjwa, aikoni tu zinabaki. Kwenye simu ni paneli moja: sehemu kwanza, kisha orodha.

## Marejeo ya API

### `<.sidebar_columns>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya sehemu zake vinatokana nayo. Menyu ya pembeni ni `<id>-sidebar`. |
| `sections` (Inahitajika) | `list` | `—` | ramani `%{id: …, label: …, icon: …}`: safu nyembamba. |
| `section` | `any` | `nil` | `id` ya sehemu iliyochaguliwa. |
| `on_section` (Inahitajika) | `any` | `—` | jina la tukio au `%JS{}`; hutuma `id` ya sehemu. |
| `entries` | `list` | `[]` | orodha ya sehemu iliyochaguliwa: ramani `%{title: …}`, na `sub`, `value`, `unread`, `current` na `navigate`, `patch` au `href`. |
| `search` | `string` | `nil` | kinachotafutwa. `nil` inaacha sehemu ya kutafuta. |
| `on_search` | `any` | `nil` | `phx-change` ya fomu ya kutafuta; hutuma `q`. |
| `unread` | `boolean` | `nil` | kama zisizosomwa tu zinaonekana. `nil` inaacha swichi. |
| `on_unread` | `any` | `nil` | jina la tukio au `%JS{}` la swichi. |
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

### `ui.SidebarColumns`

`SidebarColumns(p SidebarColumnsProps)`

SidebarColumns renders a page with a two-column sidebar of sections and entries.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | vitambulisho vya sehemu zake vinatokana nayo. Menyu ya pembeni ni `<id>-sidebar`. |
| `Sections` | `[]SidebarColumnsSection` |  |
| `Section` | `string` | `id` ya sehemu iliyochaguliwa. |
| `OnSection` | `moja.JS` | OnSection is required; it sends the chosen section's id. |
| `Entries` | `[]SidebarColumnsEntry` |  |
| `Search` | `*string` | Search is the current query; nil omits the search field. |
| `OnSearch` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
| `Unread` | `*bool` | Unread toggles unread-only filtering; nil omits the switch. |
| `OnUnread` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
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

### `ui.SidebarColumnsSection`

SidebarColumnsSection is one icon section in the narrow first column.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Label` | `string` |  |
| `Icon` | `string` |  |

### `ui.SidebarColumnsEntry`

SidebarColumnsEntry is one row in the second column's list.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Title` | `string` |  |
| `Sub` | `string` |  |
| `Value` | `string` |  |
| `Unread` | `bool` |  |
| `Current` | `bool` |  |
| `Href` | `string` | Kinakoelekeza. |
| `Patch` | `string` |  |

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
