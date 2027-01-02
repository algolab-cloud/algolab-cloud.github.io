# Sidebar Submenus

Ukurasa wa programu wenye menyu ya pembeni ya ngazi mbili, na utafutaji juu yake.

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

## Usakinishaji

```bash
mix moja_ui.add sidebar_submenus
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Mifano

### Menyu ndogo zinazoonekana wakati wote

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

### Utafutaji juu ya menyu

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

### Wakati menyu inapakia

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

## Kuhusu

Sehemu tayari. Fremu ni ya `sidebar_simple`. Kipengele chenye `children` kina ngazi ya pili: `submenus="collapsible"` inaifungua na kuifunga, `submenus="open"` inaionyesha wakati wote.

```heex
<.sidebar_submenus id="app" brand="Mwongozo" items={@items} current={@page}
  search={@q} on_search="search">
  …ukurasa…
</.sidebar_submenus>
```

Menyu ndogo ya ukurasa wa sasa inaanza ikiwa wazi; vivyo hivyo yenye `open: true`. Baada ya hapo kivinjari kinakumbuka zilizo wazi.

### Utafutaji

Toa `search` (kinachoandikwa) na `on_search`, inayotuma `q`. Mfumo wako unajibu kwa `items` zinazolingana. Wakati `search` ina maneno, menyu ndogo zote zinaonekana. Kama hakuna kinacholingana, inasema hivyo.

`sub_nav`, menyu ya ngazi mbili, na `sidebar_search` ni za sehemu nyingine pia.

## Marejeo ya API

### `<.sidebar_submenus>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya sehemu zake vinatokana nayo. Menyu ya pembeni ni `<id>-sidebar`. |
| `items` (Inahitajika) | `list` | `—` | ramani `%{id: …, label: …, icon: …}` zenye `navigate`, `patch` au `href`, au zenye `children`: orodha ya namna hiyohiyo. Kwa hiari `count` na `open`. |
| `current` | `any` | `nil` | `id` ya kipengele cha ukurasa unaoonyeshwa. |
| `submenus` | `"collapsible" \| "open"` | `"collapsible"` | kama ngazi ya pili inafunguka na kufungwa, au inaonekana wakati wote. |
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

### `<.sub_nav>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | id ya sehemu. |
| `items` (Inahitajika) | `list` | `—` | kama kwenye `sidebar_submenus`. |
| `current` | `any` | `nil` | `id` ya kipengele cha ukurasa unaoonyeshwa. |
| `sb` (Inahitajika) | `map` | `—` | kinachotolewa na `:let` ya `sidebar`. |
| `submenus` | `"collapsible" \| "open"` | `"collapsible"` | kama kwenye `sidebar_submenus`. |
| `rail` | `boolean` | `false` | kwa menyu ya pembeni inayokunjwa kuwa aikoni: hapo menyu ndogo inafunguka kando ya aikoni yake. |

### `<.sidebar_search>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | id ya fomu. |
| `value` | `string` | `""` | kinachoandikwa. |
| `on_search` | `any` | `nil` | `phx-change` ya utafutaji. Hutuma `q`. |
| `target` | `any` | `nil` | `phx-target` ya `on_search`. |
| `label` | `string` | `nil` | jina lake. Chaguo-msingi ni "Tafuta". |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |

### `<.nav_skeleton>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `rows` | `integer` | `6` | idadi ya mistari. |

## Marejeo ya API (Go)

### `ui.SidebarSubmenus`

`SidebarSubmenus(p SidebarSubmenusProps)`

SidebarSubmenus renders a page with a two-level sidebar and optional search.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | vitambulisho vya sehemu zake vinatokana nayo. Menyu ya pembeni ni `<id>-sidebar`. |
| `Items` | `[]SidebarNavItem` |  |
| `Current` | `string` | `id` ya kipengele cha ukurasa unaoonyeshwa. |
| `Submenus` | `string` | kama ngazi ya pili inafunguka na kufungwa, au inaonekana wakati wote. |
| `Search` | `*string` | Search is the current search text; nil hides the search box. |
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

### `ui.SidebarSubNav`

`SidebarSubNav(p SidebarSubNavProps)`

SidebarSubNav renders a two-level menu for a sidebar.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Items` | `[]SidebarNavItem` |  |
| `Current` | `string` |  |
| `SB` | `SidebarContext` |  |
| `Submenus` | `string` | "collapsible" (default) or "open". |
| `Rail` | `bool` | Rail opens submenus as dropdown menus when the sidebar collapses to icons. |

### `ui.SidebarSearch`

`SidebarSearch(p SidebarSearchProps)`

SidebarSearch renders a search field that hides when collapsed to icons.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | id ya fomu. |
| `Value` | `string` | kinachoandikwa. |
| `OnSearch` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
| `Label` | `string` | jina lake. Chaguo-msingi ni "Tafuta". |
| `Class` | `string` | madarasa ya ziada, yanaunganishwa mwisho. |

### `ui.SidebarNavSkeleton`

`SidebarNavSkeleton(p SidebarNavSkeletonProps)`

SidebarNavSkeleton renders placeholder menu rows while loading.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Rows` | `int` | Rows defaults to 6. |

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
