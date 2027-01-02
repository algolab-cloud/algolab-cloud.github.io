# Sidebar Submenus

An app's page with a sidebar of two levels, and a search over it.

```elixir
defmodule MyAppWeb.SidebarSubmenusBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarSubmenus

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "first")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_submenus
        id={"#{@id}-app"}
        brand="Handbook"
        brand_note="For the whole team"
        brand_icon="scroll-text"
        items={items()}
        current={@page}
        class="h-full min-h-0 [&>main]:overflow-auto"
        sidebar_class="absolute h-full"
      >
        <article class="max-w-prose space-y-4 text-sm leading-relaxed">
          <h1 class="text-xl font-semibold tracking-tight">First steps</h1>
          <p class="text-muted-foreground">
            Three things to do on your first day, in about ten minutes.
          </p>
          <h2 class="pt-2 font-medium">Add what you sell</h2>
          <p>
            Give each product a name and a price. You can add pictures later.
          </p>
          <h2 class="pt-2 font-medium">Invite the people you work with</h2>
          <p>
            Each person gets a sign-in of their own, so you always know who did what.
          </p>
          <h2 class="pt-2 font-medium">Make a first order</h2>
          <p>Try it with a small one. A test order can be deleted.</p>
        </article>
      </.sidebar_submenus>
    </div>
    """
  end

  defp items do
    [
      %{
        id: "start",
        label: "Getting started",
        icon: "folder",
        children: [
          %{id: "install", label: "Installation", patch: "?page=install"},
          %{id: "first", label: "First steps", patch: "?page=first"},
          %{id: "import", label: "Import data", patch: "?page=import"}
        ]
      },
      %{
        id: "sales",
        label: "Sales",
        icon: "shopping-cart",
        children: [
          %{id: "new_order", label: "New order", patch: "?page=new_order"},
          %{id: "returns", label: "Returns", patch: "?page=returns"},
          %{id: "delivery", label: "Delivery", patch: "?page=delivery"}
        ]
      },
      %{
        id: "money",
        label: "Payments",
        icon: "credit-card",
        children: [
          %{id: "cash", label: "Cash", patch: "?page=cash"},
          %{id: "phone_pay", label: "By phone", patch: "?page=phone_pay"},
          %{id: "refunds", label: "Refunds", patch: "?page=refunds"}
        ]
      },
      %{
        id: "people",
        label: "People",
        icon: "users",
        children: [
          %{id: "roles", label: "Roles", patch: "?page=roles"},
          %{id: "invites", label: "Invitations", patch: "?page=invites"}
        ]
      },
      %{id: "help", label: "Help", icon: "life-buoy", patch: "?page=help"}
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

func openSidebarSubmenusBasic() Example { return &sidebarSubmenusBasic{page: "first"} }

type sidebarSubmenusBasic struct{ page string }

func (s *sidebarSubmenusBasic) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "first"
	}
}

templ (s *sidebarSubmenusBasic) view() {
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarSubmenus(ui.SidebarSubmenusProps{
			ID:           "example-app",
			Brand:        "Handbook",
			BrandNote:    "For the whole team",
			BrandIcon:    "scroll-text",
			Items:        sidebarSubmenusItems(ctx),
			Current:      s.page,
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		}) {
			@sidebarSubmenusArticle()
		}
	</div>
}

func sidebarSubmenusItems(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{
			ID:    "start",
			Label: "Getting started",
			Icon:  "folder",
			Children: []ui.SidebarNavItem{
				{ID: "install", Label: "Installation", Patch: "?page=install"},
				{ID: "first", Label: "First steps", Patch: "?page=first"},
				{ID: "import", Label: "Import data", Patch: "?page=import"},
			},
		},
		{
			ID:    "sales",
			Label: "Sales",
			Icon:  "shopping-cart",
			Children: []ui.SidebarNavItem{
				{ID: "new_order", Label: "New order", Patch: "?page=new_order"},
				{ID: "returns", Label: "Returns", Patch: "?page=returns"},
				{ID: "delivery", Label: "Delivery", Patch: "?page=delivery"},
			},
		},
		{
			ID:    "money",
			Label: "Payments",
			Icon:  "credit-card",
			Children: []ui.SidebarNavItem{
				{ID: "cash", Label: "Cash", Patch: "?page=cash"},
				{ID: "phone_pay", Label: "By phone", Patch: "?page=phone_pay"},
				{ID: "refunds", Label: "Refunds", Patch: "?page=refunds"},
			},
		},
		{
			ID:    "people",
			Label: "People",
			Icon:  "users",
			Children: []ui.SidebarNavItem{
				{ID: "roles", Label: "Roles", Patch: "?page=roles"},
				{ID: "invites", Label: "Invitations", Patch: "?page=invites"},
			},
		},
		{ID: "help", Label: "Help", Icon: "life-buoy", Patch: "?page=help"},
	}
}

templ sidebarSubmenusArticle() {
	<article class="max-w-prose space-y-4 text-sm leading-relaxed">
		<h1 class="text-xl font-semibold tracking-tight">First steps</h1>
		<p class="text-muted-foreground">
			Three things to do on your first day, in about ten minutes.
		</p>
		<h2 class="pt-2 font-medium">Add what you sell</h2>
		<p>
			Give each product a name and a price. You can add pictures later.
		</p>
		<h2 class="pt-2 font-medium">Invite the people you work with</h2>
		<p>
			Each person gets a sign-in of their own, so you always know who did what.
		</p>
		<h2 class="pt-2 font-medium">Make a first order</h2>
		<p>Try it with a small one. A test order can be deleted.</p>
	</article>
}
```

## Installation

```bash
mix moja_ui.add sidebar_submenus
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Examples

### Submenus that always show

```elixir
defmodule MyAppWeb.SidebarSubmenusOpen do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarSubmenus

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "first")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_submenus
        id={"#{@id}-app"}
        brand="Handbook"
        brand_note="For the whole team"
        brand_icon="scroll-text"
        items={items()}
        current={@page}
        submenus="open"
        shortcut={false}
        cookie={false}
        class="h-full min-h-0 [&>main]:overflow-auto"
        sidebar_class="absolute h-full"
      >
        <article class="max-w-prose space-y-4 text-sm leading-relaxed">
          <h1 class="text-xl font-semibold tracking-tight">First steps</h1>
          <p class="text-muted-foreground">
            Three things to do on your first day, in about ten minutes.
          </p>
          <h2 class="pt-2 font-medium">Add what you sell</h2>
          <p>
            Give each product a name and a price. You can add pictures later.
          </p>
          <h2 class="pt-2 font-medium">Invite the people you work with</h2>
          <p>
            Each person gets a sign-in of their own, so you always know who did what.
          </p>
          <h2 class="pt-2 font-medium">Make a first order</h2>
          <p>Try it with a small one. A test order can be deleted.</p>
        </article>
      </.sidebar_submenus>
    </div>
    """
  end

  defp items do
    [
      %{
        id: "start",
        label: "Getting started",
        icon: "folder",
        children: [
          %{id: "install", label: "Installation", patch: "?page=install"},
          %{id: "first", label: "First steps", patch: "?page=first"},
          %{id: "import", label: "Import data", patch: "?page=import"}
        ]
      },
      %{
        id: "sales",
        label: "Sales",
        icon: "shopping-cart",
        children: [
          %{id: "new_order", label: "New order", patch: "?page=new_order"},
          %{id: "returns", label: "Returns", patch: "?page=returns"},
          %{id: "delivery", label: "Delivery", patch: "?page=delivery"}
        ]
      },
      %{
        id: "money",
        label: "Payments",
        icon: "credit-card",
        children: [
          %{id: "cash", label: "Cash", patch: "?page=cash"},
          %{id: "phone_pay", label: "By phone", patch: "?page=phone_pay"},
          %{id: "refunds", label: "Refunds", patch: "?page=refunds"}
        ]
      },
      %{
        id: "people",
        label: "People",
        icon: "users",
        children: [
          %{id: "roles", label: "Roles", patch: "?page=roles"},
          %{id: "invites", label: "Invitations", patch: "?page=invites"}
        ]
      },
      %{id: "help", label: "Help", icon: "life-buoy", patch: "?page=help"}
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

func openSidebarSubmenusOpen() Example { return &sidebarSubmenusOpen{page: "first"} }

type sidebarSubmenusOpen struct{ page string }

func (s *sidebarSubmenusOpen) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "first"
	}
}

templ (s *sidebarSubmenusOpen) view() {
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarSubmenus(ui.SidebarSubmenusProps{
			ID:           "example-app",
			Brand:        "Handbook",
			BrandNote:    "For the whole team",
			BrandIcon:    "scroll-text",
			Items:        sidebarSubmenusItems(ctx),
			Current:      s.page,
			Submenus:     "open",
			NoShortcut:   true,
			NoCookie:     true,
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		}) {
			@sidebarSubmenusArticle()
		}
	</div>
}

func sidebarSubmenusItems(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{
			ID:    "start",
			Label: "Getting started",
			Icon:  "folder",
			Children: []ui.SidebarNavItem{
				{ID: "install", Label: "Installation", Patch: "?page=install"},
				{ID: "first", Label: "First steps", Patch: "?page=first"},
				{ID: "import", Label: "Import data", Patch: "?page=import"},
			},
		},
		{
			ID:    "sales",
			Label: "Sales",
			Icon:  "shopping-cart",
			Children: []ui.SidebarNavItem{
				{ID: "new_order", Label: "New order", Patch: "?page=new_order"},
				{ID: "returns", Label: "Returns", Patch: "?page=returns"},
				{ID: "delivery", Label: "Delivery", Patch: "?page=delivery"},
			},
		},
		{
			ID:    "money",
			Label: "Payments",
			Icon:  "credit-card",
			Children: []ui.SidebarNavItem{
				{ID: "cash", Label: "Cash", Patch: "?page=cash"},
				{ID: "phone_pay", Label: "By phone", Patch: "?page=phone_pay"},
				{ID: "refunds", Label: "Refunds", Patch: "?page=refunds"},
			},
		},
		{
			ID:    "people",
			Label: "People",
			Icon:  "users",
			Children: []ui.SidebarNavItem{
				{ID: "roles", Label: "Roles", Patch: "?page=roles"},
				{ID: "invites", Label: "Invitations", Patch: "?page=invites"},
			},
		},
		{ID: "help", Label: "Help", Icon: "life-buoy", Patch: "?page=help"},
	}
}

templ sidebarSubmenusArticle() {
	<article class="max-w-prose space-y-4 text-sm leading-relaxed">
		<h1 class="text-xl font-semibold tracking-tight">First steps</h1>
		<p class="text-muted-foreground">
			Three things to do on your first day, in about ten minutes.
		</p>
		<h2 class="pt-2 font-medium">Add what you sell</h2>
		<p>
			Give each product a name and a price. You can add pictures later.
		</p>
		<h2 class="pt-2 font-medium">Invite the people you work with</h2>
		<p>
			Each person gets a sign-in of their own, so you always know who did what.
		</p>
		<h2 class="pt-2 font-medium">Make a first order</h2>
		<p>Try it with a small one. A test order can be deleted.</p>
	</article>
}
```

### A search over the menu

```elixir
defmodule MyAppWeb.SidebarSubmenusSearch do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarSubmenus

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, q: "")}

  @impl true
  def handle_event("search", %{"q" => q}, socket), do: {:noreply, assign(socket, q: q)}

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "first")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_submenus
        id={"#{@id}-app"}
        brand="Handbook"
        brand_note="For the whole team"
        brand_icon="scroll-text"
        items={found(@q)}
        current={@page}
        search={@q}
        on_search="search"
        target={@myself}
        submenus="open"
        shortcut={false}
        cookie={false}
        class="h-full min-h-0 [&>main]:overflow-auto"
        sidebar_class="absolute h-full"
      >
        <article class="max-w-prose space-y-4 text-sm leading-relaxed">
          <h1 class="text-xl font-semibold tracking-tight">First steps</h1>
          <p class="text-muted-foreground">
            Three things to do on your first day, in about ten minutes.
          </p>
          <h2 class="pt-2 font-medium">Add what you sell</h2>
          <p>
            Give each product a name and a price. You can add pictures later.
          </p>
          <h2 class="pt-2 font-medium">Invite the people you work with</h2>
          <p>
            Each person gets a sign-in of their own, so you always know who did what.
          </p>
          <h2 class="pt-2 font-medium">Make a first order</h2>
          <p>Try it with a small one. A test order can be deleted.</p>
        </article>
      </.sidebar_submenus>
    </div>
    """
  end

  # Keeps a section when its name fits, or else only the pages that fit.
  defp found(q) do
    q = q |> String.trim() |> String.downcase()
    fits? = &String.contains?(String.downcase(&1.label), q)

    Enum.flat_map(items(), fn item ->
      children = Enum.filter(item[:children] || [], fits?)

      cond do
        fits?.(item) -> [item]
        children != [] -> [%{item | children: children}]
        true -> []
      end
    end)
  end

  defp items do
    [
      %{
        id: "start",
        label: "Getting started",
        icon: "folder",
        children: [
          %{id: "install", label: "Installation", patch: "?page=install"},
          %{id: "first", label: "First steps", patch: "?page=first"},
          %{id: "import", label: "Import data", patch: "?page=import"}
        ]
      },
      %{
        id: "sales",
        label: "Sales",
        icon: "shopping-cart",
        children: [
          %{id: "new_order", label: "New order", patch: "?page=new_order"},
          %{id: "returns", label: "Returns", patch: "?page=returns"},
          %{id: "delivery", label: "Delivery", patch: "?page=delivery"}
        ]
      },
      %{
        id: "money",
        label: "Payments",
        icon: "credit-card",
        children: [
          %{id: "cash", label: "Cash", patch: "?page=cash"},
          %{id: "phone_pay", label: "By phone", patch: "?page=phone_pay"},
          %{id: "refunds", label: "Refunds", patch: "?page=refunds"}
        ]
      },
      %{
        id: "people",
        label: "People",
        icon: "users",
        children: [
          %{id: "roles", label: "Roles", patch: "?page=roles"},
          %{id: "invites", label: "Invitations", patch: "?page=invites"}
        ]
      },
      %{id: "help", label: "Help", icon: "life-buoy", patch: "?page=help"}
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

func openSidebarSubmenusSearch() Example { return &sidebarSubmenusSearch{page: "first"} }

type sidebarSubmenusSearch struct {
	page string
	q    string
}

func (s *sidebarSubmenusSearch) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "first"
	}
}

func (s *sidebarSubmenusSearch) handle(e *Event) {
	if e.Name == "search" {
		s.q = e.get("q")
	}
}

templ (s *sidebarSubmenusSearch) view() {
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarSubmenus(ui.SidebarSubmenusProps{
			ID:           "example-app",
			Brand:        "Handbook",
			BrandNote:    "For the whole team",
			BrandIcon:    "scroll-text",
			Items:        sidebarSubmenusFilter(sidebarSubmenusItems(ctx), s.q),
			Current:      s.page,
			Search:       &s.q,
			OnSearch:     moja.Post("search"),
			Submenus:     "open",
			NoShortcut:   true,
			NoCookie:     true,
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		}) {
			@sidebarSubmenusArticle()
		}
	</div>
}

func sidebarSubmenusItems(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{
			ID:    "start",
			Label: "Getting started",
			Icon:  "folder",
			Children: []ui.SidebarNavItem{
				{ID: "install", Label: "Installation", Patch: "?page=install"},
				{ID: "first", Label: "First steps", Patch: "?page=first"},
				{ID: "import", Label: "Import data", Patch: "?page=import"},
			},
		},
		{
			ID:    "sales",
			Label: "Sales",
			Icon:  "shopping-cart",
			Children: []ui.SidebarNavItem{
				{ID: "new_order", Label: "New order", Patch: "?page=new_order"},
				{ID: "returns", Label: "Returns", Patch: "?page=returns"},
				{ID: "delivery", Label: "Delivery", Patch: "?page=delivery"},
			},
		},
		{
			ID:    "money",
			Label: "Payments",
			Icon:  "credit-card",
			Children: []ui.SidebarNavItem{
				{ID: "cash", Label: "Cash", Patch: "?page=cash"},
				{ID: "phone_pay", Label: "By phone", Patch: "?page=phone_pay"},
				{ID: "refunds", Label: "Refunds", Patch: "?page=refunds"},
			},
		},
		{
			ID:    "people",
			Label: "People",
			Icon:  "users",
			Children: []ui.SidebarNavItem{
				{ID: "roles", Label: "Roles", Patch: "?page=roles"},
				{ID: "invites", Label: "Invitations", Patch: "?page=invites"},
			},
		},
		{ID: "help", Label: "Help", Icon: "life-buoy", Patch: "?page=help"},
	}
}

templ sidebarSubmenusArticle() {
	<article class="max-w-prose space-y-4 text-sm leading-relaxed">
		<h1 class="text-xl font-semibold tracking-tight">First steps</h1>
		<p class="text-muted-foreground">
			Three things to do on your first day, in about ten minutes.
		</p>
		<h2 class="pt-2 font-medium">Add what you sell</h2>
		<p>
			Give each product a name and a price. You can add pictures later.
		</p>
		<h2 class="pt-2 font-medium">Invite the people you work with</h2>
		<p>
			Each person gets a sign-in of their own, so you always know who did what.
		</p>
		<h2 class="pt-2 font-medium">Make a first order</h2>
		<p>Try it with a small one. A test order can be deleted.</p>
	</article>
}

func sidebarSubmenusFilter(items []ui.SidebarNavItem, q string) []ui.SidebarNavItem {
	q = strings.ToLower(strings.TrimSpace(q))
	fits := func(item ui.SidebarNavItem) bool {
		return strings.Contains(strings.ToLower(item.Label), q)
	}
	var out []ui.SidebarNavItem
	for _, item := range items {
		var children []ui.SidebarNavItem
		for _, child := range item.Children {
			if fits(child) {
				children = append(children, child)
			}
		}
		if fits(item) {
			out = append(out, item)
		} else if len(children) > 0 {
			copy := item
			copy.Children = children
			out = append(out, copy)
		}
	}
	return out
}
```

### While the menu loads

```elixir
defmodule MyAppWeb.SidebarSubmenusLoading do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.SidebarSubmenus

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, assigns[:query]["page"] || "first")

    ~H"""
    <div id={@id} class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
      <.sidebar_submenus
        id={"#{@id}-app"}
        brand="Handbook"
        brand_note="For the whole team"
        brand_icon="scroll-text"
        items={[]}
        current={@page}
        loading
        shortcut={false}
        cookie={false}
        class="h-full min-h-0 [&>main]:overflow-auto"
        sidebar_class="absolute h-full"
      >
        <article class="max-w-prose space-y-4 text-sm leading-relaxed">
          <h1 class="text-xl font-semibold tracking-tight">First steps</h1>
          <p class="text-muted-foreground">
            Three things to do on your first day, in about ten minutes.
          </p>
          <h2 class="pt-2 font-medium">Add what you sell</h2>
          <p>
            Give each product a name and a price. You can add pictures later.
          </p>
          <h2 class="pt-2 font-medium">Invite the people you work with</h2>
          <p>
            Each person gets a sign-in of their own, so you always know who did what.
          </p>
          <h2 class="pt-2 font-medium">Make a first order</h2>
          <p>Try it with a small one. A test order can be deleted.</p>
        </article>
      </.sidebar_submenus>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"net/url"

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSidebarSubmenusLoading() Example { return &sidebarSubmenusLoading{page: "first"} }

type sidebarSubmenusLoading struct{ page string }

func (s *sidebarSubmenusLoading) params(query url.Values) {
	if p := query.Get("page"); p != "" {
		s.page = p
	} else {
		s.page = "first"
	}
}

templ (s *sidebarSubmenusLoading) view() {
	<div id="example" class="relative h-160 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.SidebarSubmenus(ui.SidebarSubmenusProps{
			ID:           "example-app",
			Brand:        "Handbook",
			BrandNote:    "For the whole team",
			BrandIcon:    "scroll-text",
			Current:      s.page,
			Loading:      true,
			NoShortcut:   true,
			NoCookie:     true,
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		}) {
			@sidebarSubmenusArticle()
		}
	</div>
}

templ sidebarSubmenusArticle() {
	<article class="max-w-prose space-y-4 text-sm leading-relaxed">
		<h1 class="text-xl font-semibold tracking-tight">First steps</h1>
		<p class="text-muted-foreground">
			Three things to do on your first day, in about ten minutes.
		</p>
		<h2 class="pt-2 font-medium">Add what you sell</h2>
		<p>
			Give each product a name and a price. You can add pictures later.
		</p>
		<h2 class="pt-2 font-medium">Invite the people you work with</h2>
		<p>
			Each person gets a sign-in of their own, so you always know who did what.
		</p>
		<h2 class="pt-2 font-medium">Make a first order</h2>
		<p>Try it with a small one. A test order can be deleted.</p>
	</article>
}
```

## About

A block. The frame is `sidebar_simple`'s. An item with `children` holds a
second level: `submenus="collapsible"` opens and closes it, `submenus="open"`
shows it all the time.

    <.sidebar_submenus id="app" brand="Handbook" items={@items} current={@page}
      search={@q} on_search="search">
      …the page…
    </.sidebar_submenus>

An item is `%{id: "setup", label: "Getting started", icon: "folder", children: [...]}`, and
a child is an item with `navigate`, `patch` or `href`. The submenu of the
current page starts open; so does one with `open: true`. After that the
browser keeps what is open.

### Search

Give `search` (what is typed) and `on_search`, which sends `q`. The host
answers with the `items` that fit. While `search` holds something, every
submenu shows, so nothing found is hidden. With no items left, it says so.

`sub_nav`, the menu of two levels, and `sidebar_search` are for other blocks
too.

## API Reference

### `<.sidebar_submenus>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | Part ids are derived from it. The sidebar is `<id>-sidebar`. |
| `items` (Required) | `list` | `—` | `%{id: …, label: …, icon: …}` maps with `navigate`, `patch` or `href`, or with `children`: a list of the same. Optionally `count` and `open`. |
| `current` | `any` | `nil` | The `id` of the item of the page being shown. |
| `submenus` | `"collapsible" \| "open"` | `"collapsible"` | Whether the second level opens and closes, or always shows. |
| `search` | `string` | `nil` | What is typed in the search. `nil` draws no search. |
| `on_search` | `any` | `nil` | The search's `phx-change`. Sends `q`. |
| `search_label` | `string` | `nil` | The search's name. Defaults to "Search". |
| `loading` | `boolean` | `false` | Placeholders in place of the menu. |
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

### `<.sub_nav>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` |  |
| `items` (Required) | `list` | `—` | As on `sidebar_submenus`. |
| `current` | `any` | `nil` |  |
| `sb` (Required) | `map` | `—` | What the `sidebar`'s `:let` gives. |
| `submenus` | `"collapsible" \| "open"` | `"collapsible"` |  |
| `rail` | `boolean` | `false` | For a sidebar that folds to icons: there a submenu opens as a menu beside its icon. |

### `<.sidebar_search>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` |  |
| `value` | `string` | `""` |  |
| `on_search` | `any` | `nil` | The form's `phx-change`. Sends `q`. |
| `target` | `any` | `nil` | `phx-target` for `on_search`. |
| `label` | `string` | `nil` | Its name. Defaults to "Search". |
| `class` | `any` | `nil` |  |

### `<.nav_skeleton>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `rows` | `integer` | `6` |  |

## API Reference (Go)

### `ui.SidebarSubmenus`

`SidebarSubmenus(p SidebarSubmenusProps)`

SidebarSubmenus renders a page with a two-level sidebar and optional search.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | Part ids are derived from it. The sidebar is `<id>-sidebar`. |
| `Items` | `[]SidebarNavItem` |  |
| `Current` | `string` | The `id` of the item of the page being shown. |
| `Submenus` | `string` | "collapsible" (default) or "open". |
| `Search` | `*string` | Search is the current search text; nil hides the search box. |
| `OnSearch` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `SearchLabel` | `string` | The search's name. Defaults to "Search". |
| `Loading` | `bool` | Placeholders in place of the menu. |
| `Brand` | `string` | The name at the top of the sidebar. |
| `BrandNote` | `string` | A small line under `brand`. |
| `BrandIcon` | `string` | The icon beside `brand`. |
| `User` | `*SidebarUser` |  |
| `Breadcrumb` | `[]PagePathItem` |  |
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
| `Class` | `string` | Merged into the classes of the whole block. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SidebarSubNav`

`SidebarSubNav(p SidebarSubNavProps)`

SidebarSubNav renders a two-level menu for a sidebar.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Items` | `[]SidebarNavItem` |  |
| `Current` | `string` |  |
| `SB` | `SidebarContext` |  |
| `Submenus` | `string` | "collapsible" (default) or "open". |
| `Rail` | `bool` | Rail opens submenus as dropdown menus when the sidebar collapses to icons. |

### `ui.SidebarSearch`

`SidebarSearch(p SidebarSearchProps)`

SidebarSearch renders a search field that hides when collapsed to icons.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Value` | `string` |  |
| `OnSearch` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Label` | `string` | Its name. Defaults to "Search". |
| `Class` | `string` | More classes. They win over its own. |

### `ui.SidebarNavSkeleton`

`SidebarNavSkeleton(p SidebarNavSkeletonProps)`

SidebarNavSkeleton renders placeholder menu rows while loading.

| Field | Type | Description |
| --- | --- | --- |
| `Rows` | `int` | Rows defaults to 6. |

### `ui.SidebarNavItem`

SidebarNavItem is one item in a sidebar navigation menu.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Label` | `string` |  |
| `Icon` | `string` |  |
| `Href` | `string` | Where it leads. |
| `Patch` | `string` |  |
| `Count` | `string` |  |
| `Open` | `bool` |  |
| `Children` | `[]SidebarNavItem` |  |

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
