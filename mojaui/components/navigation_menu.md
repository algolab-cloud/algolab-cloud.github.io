# Navigation Menu

A row of site links grouped into panels that open from buttons, with the current page marked by the server, an optional shared viewport, and the disclosure navigation keys.

```elixir
defmodule MyAppWeb.NavigationMenuBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.NavigationMenu
  import MyAppWeb.Components.UI.Icon

  # The links go to anchors on the same page, so a press leaves the example in
  # place; a host passes `navigate` or `patch`.
  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex min-h-80 w-full items-start justify-center">
      <.navigation_menu id="nav-basic" label="Site" viewport>
        <.navigation_menu_list for="nav-basic">
          <.navigation_menu_item for="nav-basic" value="home">
            <.navigation_menu_trigger for="nav-basic" value="home">
              Home
            </.navigation_menu_trigger>
            <.navigation_menu_content for="nav-basic" value="home">
              <ul class="grid gap-2 md:w-[400px] lg:w-[500px] lg:grid-cols-[.75fr_1fr]">
                <li class="row-span-3">
                  <.navigation_menu_link
                    for="nav-basic"
                    href="#welcome"
                    class="h-full w-full justify-end bg-linear-to-b from-muted/50 to-muted p-4 no-underline duration-200 select-none focus:shadow-md"
                  >
                    <div class="mt-4 mb-2 text-lg font-medium">
                      Welcome
                    </div>
                    <p class="text-sm leading-tight text-muted-foreground">
                      Beautifully designed components that you can copy and paste into your apps.
                    </p>
                  </.navigation_menu_link>
                </li>
                <.list_item href="#introduction" title="Introduction">
                  Re-usable components built with Tailwind CSS.
                </.list_item>
                <.list_item href="#installation" title="Installation">
                  How to install dependencies and structure your app.
                </.list_item>
                <.list_item href="#typography" title="Typography">
                  Styles for headings, paragraphs, lists and more.
                </.list_item>
              </ul>
            </.navigation_menu_content>
          </.navigation_menu_item>
          <.navigation_menu_item for="nav-basic" value="components">
            <.navigation_menu_trigger for="nav-basic" value="components">
              Components
            </.navigation_menu_trigger>
            <.navigation_menu_content for="nav-basic" value="components">
              <ul class="grid w-[400px] gap-2 md:w-[500px] md:grid-cols-2 lg:w-[600px]">
                <.list_item :for={{title, href, text} <- components()} href={href} title={title}>
                  {text}
                </.list_item>
              </ul>
            </.navigation_menu_content>
          </.navigation_menu_item>
          <.navigation_menu_item for="nav-basic" value="docs">
            <.navigation_menu_link
              for="nav-basic"
              href="#docs"
              class={navigation_menu_trigger_style()}
            >
              Docs
            </.navigation_menu_link>
          </.navigation_menu_item>
          <.navigation_menu_item for="nav-basic" value="list" class="hidden md:block">
            <.navigation_menu_trigger for="nav-basic" value="list">
              List
            </.navigation_menu_trigger>
            <.navigation_menu_content for="nav-basic" value="list">
              <ul class="grid w-[300px] gap-4">
                <li>
                  <.navigation_menu_link for="nav-basic" href="#components-list">
                    <div class="font-medium">Components</div>
                    <div class="text-muted-foreground">
                      Browse all components in the library.
                    </div>
                  </.navigation_menu_link>
                  <.navigation_menu_link for="nav-basic" href="#documentation">
                    <div class="font-medium">Documentation</div>
                    <div class="text-muted-foreground">
                      Learn how to use the library.
                    </div>
                  </.navigation_menu_link>
                  <.navigation_menu_link for="nav-basic" href="#blog">
                    <div class="font-medium">Blog</div>
                    <div class="text-muted-foreground">
                      Read our latest blog posts.
                    </div>
                  </.navigation_menu_link>
                </li>
              </ul>
            </.navigation_menu_content>
          </.navigation_menu_item>
          <.navigation_menu_item for="nav-basic" value="simple" class="hidden md:block">
            <.navigation_menu_trigger for="nav-basic" value="simple">
              Simple
            </.navigation_menu_trigger>
            <.navigation_menu_content for="nav-basic" value="simple">
              <ul class="grid w-[200px] gap-4">
                <li>
                  <.navigation_menu_link for="nav-basic" href="#simple-components">
                    Components
                  </.navigation_menu_link>
                  <.navigation_menu_link for="nav-basic" href="#simple-documentation">
                    Documentation
                  </.navigation_menu_link>
                  <.navigation_menu_link for="nav-basic" href="#simple-blocks">
                    Blocks
                  </.navigation_menu_link>
                </li>
              </ul>
            </.navigation_menu_content>
          </.navigation_menu_item>
          <.navigation_menu_item for="nav-basic" value="icons" class="hidden md:block">
            <.navigation_menu_trigger for="nav-basic" value="icons">
              With icon
            </.navigation_menu_trigger>
            <.navigation_menu_content for="nav-basic" value="icons">
              <ul class="grid w-[200px] gap-4">
                <li>
                  <.navigation_menu_link
                    for="nav-basic"
                    href="#backlog"
                    class="flex-row items-center gap-2"
                  >
                    <.icon name="circle-question-mark" />
                    Backlog
                  </.navigation_menu_link>
                  <.navigation_menu_link
                    for="nav-basic"
                    href="#todo"
                    class="flex-row items-center gap-2"
                  >
                    <.icon name="circle" />
                    To do
                  </.navigation_menu_link>
                  <.navigation_menu_link
                    for="nav-basic"
                    href="#done"
                    class="flex-row items-center gap-2"
                  >
                    <.icon name="circle-check" />
                    Done
                  </.navigation_menu_link>
                </li>
              </ul>
            </.navigation_menu_content>
          </.navigation_menu_item>
        </.navigation_menu_list>
      </.navigation_menu>
    </div>
    """
  end

  attr :title, :string, required: true
  attr :href, :string, required: true
  slot :inner_block, required: true

  defp list_item(assigns) do
    ~H"""
    <li>
      <.navigation_menu_link for="nav-basic" href={@href}>
        <div class="text-sm leading-none font-medium">{@title}</div>
        <p class="line-clamp-2 text-sm leading-snug text-muted-foreground">
          {render_slot(@inner_block)}
        </p>
      </.navigation_menu_link>
    </li>
    """
  end

  defp components do
    [
      {"Alert Dialog", "#alert-dialog",
       "A modal dialog that interrupts the user with important content and expects a response."},
      {"Hover Card", "#hover-card",
       "For sighted users to preview content available behind a link."},
      {"Progress", "#progress",
       "Displays an indicator showing the completion progress of a task, typically displayed as a progress bar."},
      {"Scroll Area", "#scroll-area",
       "Visually or semantically separates content."},
      {"Tabs", "#tabs",
       "A set of layered sections of content, known as tab panels, that are displayed one at a time."},
      {"Tooltip", "#tooltip",
       "A popup that displays information related to an element when the element receives keyboard focus or the mouse hovers over it."}
    ]
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ navigationMenuBasic() {
	{{
		components := []struct{ title, href, text string }{
			{
				"Alert Dialog",
				"#alert-dialog",
				"A modal dialog that interrupts the user with important content and expects a response.",
			},
			{
				"Hover Card",
				"#hover-card",
				"For sighted users to preview content available behind a link.",
			},
			{
				"Progress",
				"#progress",
				"Displays an indicator showing the completion progress of a task, typically displayed as a progress bar.",
			},
			{
				"Scroll Area",
				"#scroll-area",
				"Visually or semantically separates content.",
			},
			{
				"Tabs",
				"#tabs",
				"A set of layered sections of content, known as tab panels, that are displayed one at a time.",
			},
			{
				"Tooltip",
				"#tooltip",
				"A popup that displays information related to an element when the element receives keyboard focus or the mouse hovers over it.",
			},
		}
	}}
	<div id="example" class="flex min-h-80 w-full items-start justify-center">
		@ui.NavigationMenu(ui.NavigationMenuProps{ID: "nav-basic", Label: "Site", Viewport: true}) {
			@ui.NavigationMenuList(ui.NavigationMenuListProps{For: "nav-basic"}) {
				@ui.NavigationMenuItem(ui.NavigationMenuItemProps{For: "nav-basic", Value: "home"}) {
					@ui.NavigationMenuTrigger(ui.NavigationMenuTriggerProps{For: "nav-basic", Value: "home"}) {
						Home
					}
					@ui.NavigationMenuContent(ui.NavigationMenuContentProps{For: "nav-basic", Value: "home"}) {
						<ul class="grid gap-2 md:w-[400px] lg:w-[500px] lg:grid-cols-[.75fr_1fr]">
							<li class="row-span-3">
								@ui.NavigationMenuLink(ui.NavigationMenuLinkProps{
									For:   "nav-basic",
									Href:  "#welcome",
									Class: "h-full w-full justify-end bg-linear-to-b from-muted/50 to-muted p-4 no-underline duration-200 select-none focus:shadow-md",
								}) {
									<div class="mt-4 mb-2 text-lg font-medium">
										Welcome
									</div>
									<p class="text-sm leading-tight text-muted-foreground">
										Beautifully designed components that you can copy and paste into your apps.
									</p>
								}
							</li>
							@navigationMenuBasicListItem("#introduction", "Introduction") {
								Re-usable components built with Tailwind CSS.
							}
							@navigationMenuBasicListItem("#installation", "Installation") {
								How to install dependencies and structure your app.
							}
							@navigationMenuBasicListItem("#typography", "Typography") {
								Styles for headings, paragraphs, lists and more.
							}
						</ul>
					}
				}
				@ui.NavigationMenuItem(ui.NavigationMenuItemProps{For: "nav-basic", Value: "components"}) {
					@ui.NavigationMenuTrigger(ui.NavigationMenuTriggerProps{For: "nav-basic", Value: "components"}) {
						Components
					}
					@ui.NavigationMenuContent(ui.NavigationMenuContentProps{For: "nav-basic", Value: "components"}) {
						<ul class="grid w-[400px] gap-2 md:w-[500px] md:grid-cols-2 lg:w-[600px]">
							for _, item := range components {
								@navigationMenuBasicListItem(item.href, item.title) {
									{ item.text }
								}
							}
						</ul>
					}
				}
				@ui.NavigationMenuItem(ui.NavigationMenuItemProps{For: "nav-basic", Value: "docs"}) {
					@ui.NavigationMenuLink(ui.NavigationMenuLinkProps{
						For:   "nav-basic",
						Href:  "#docs",
						Class: ui.NavigationMenuTriggerStyle(),
					}) {
						Docs
					}
				}
				@ui.NavigationMenuItem(ui.NavigationMenuItemProps{For: "nav-basic", Value: "list", Class: "hidden md:block"}) {
					@ui.NavigationMenuTrigger(ui.NavigationMenuTriggerProps{For: "nav-basic", Value: "list"}) {
						List
					}
					@ui.NavigationMenuContent(ui.NavigationMenuContentProps{For: "nav-basic", Value: "list"}) {
						<ul class="grid w-[300px] gap-4">
							<li>
								@ui.NavigationMenuLink(ui.NavigationMenuLinkProps{For: "nav-basic", Href: "#components-list"}) {
									<div class="font-medium">Components</div>
									<div class="text-muted-foreground">
										Browse all components in the library.
									</div>
								}
								@ui.NavigationMenuLink(ui.NavigationMenuLinkProps{For: "nav-basic", Href: "#documentation"}) {
									<div class="font-medium">Documentation</div>
									<div class="text-muted-foreground">
										Learn how to use the library.
									</div>
								}
								@ui.NavigationMenuLink(ui.NavigationMenuLinkProps{For: "nav-basic", Href: "#blog"}) {
									<div class="font-medium">Blog</div>
									<div class="text-muted-foreground">
										Read our latest blog posts.
									</div>
								}
							</li>
						</ul>
					}
				}
				@ui.NavigationMenuItem(ui.NavigationMenuItemProps{For: "nav-basic", Value: "simple", Class: "hidden md:block"}) {
					@ui.NavigationMenuTrigger(ui.NavigationMenuTriggerProps{For: "nav-basic", Value: "simple"}) {
						Simple
					}
					@ui.NavigationMenuContent(ui.NavigationMenuContentProps{For: "nav-basic", Value: "simple"}) {
						<ul class="grid w-[200px] gap-4">
							<li>
								@ui.NavigationMenuLink(ui.NavigationMenuLinkProps{For: "nav-basic", Href: "#simple-components"}) {
									Components
								}
								@ui.NavigationMenuLink(ui.NavigationMenuLinkProps{For: "nav-basic", Href: "#simple-documentation"}) {
									Documentation
								}
								@ui.NavigationMenuLink(ui.NavigationMenuLinkProps{For: "nav-basic", Href: "#simple-blocks"}) {
									Blocks
								}
							</li>
						</ul>
					}
				}
				@ui.NavigationMenuItem(ui.NavigationMenuItemProps{For: "nav-basic", Value: "icons", Class: "hidden md:block"}) {
					@ui.NavigationMenuTrigger(ui.NavigationMenuTriggerProps{For: "nav-basic", Value: "icons"}) {
						With icon
					}
					@ui.NavigationMenuContent(ui.NavigationMenuContentProps{For: "nav-basic", Value: "icons"}) {
						<ul class="grid w-[200px] gap-4">
							<li>
								@ui.NavigationMenuLink(ui.NavigationMenuLinkProps{
									For:   "nav-basic",
									Href:  "#backlog",
									Class: "flex-row items-center gap-2",
								}) {
									@ui.Icon(ui.IconProps{Name: "circle-question-mark"})
									Backlog
								}
								@ui.NavigationMenuLink(ui.NavigationMenuLinkProps{
									For:   "nav-basic",
									Href:  "#todo",
									Class: "flex-row items-center gap-2",
								}) {
									@ui.Icon(ui.IconProps{Name: "circle"})
									To do
								}
								@ui.NavigationMenuLink(ui.NavigationMenuLinkProps{
									For:   "nav-basic",
									Href:  "#done",
									Class: "flex-row items-center gap-2",
								}) {
									@ui.Icon(ui.IconProps{Name: "circle-check"})
									Done
								}
							</li>
						</ul>
					}
				}
			}
		}
	</div>
}

templ navigationMenuBasicListItem(href, title string) {
	<li>
		@ui.NavigationMenuLink(ui.NavigationMenuLinkProps{For: "nav-basic", Href: href}) {
			<div class="text-sm leading-none font-medium">{ title }</div>
			<p class="line-clamp-2 text-sm leading-snug text-muted-foreground">
				{ children... }
			</p>
		}
	</li>
}
```

## Installation

```bash
mix moja_ui.add navigation_menu
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.navigation_menu id="nav" label="Site">
  <.navigation_menu_list for="nav">
    <.navigation_menu_item for="nav" value="help">
      <.navigation_menu_trigger for="nav" value="help">Help</.navigation_menu_trigger>
      <.navigation_menu_content for="nav" value="help">
        <.navigation_menu_link for="nav" href="/help">Questions</.navigation_menu_link>
      </.navigation_menu_content>
    </.navigation_menu_item>
  </.navigation_menu_list>
</.navigation_menu>
```

## Composition

```text
navigation_menu
└── navigation_menu_list
    ├── navigation_menu_item
    │   ├── navigation_menu_trigger
    │   └── navigation_menu_content
    │       └── navigation_menu_link
    └── navigation_menu_indicator
```

## Keyboard and links

These are links, not menu items: Tab moves through them as on any page. Parts take `for` with the menu's id.

## Examples

### With LiveView links

A link takes patch, navigate or href. The current one is marked for screen readers.

```elixir
defmodule MyAppWeb.NavigationMenuLinks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.NavigationMenu

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full justify-center">
      <.navigation_menu id={"#{@id}-nav"} label="Sections">
        <.navigation_menu_list for={"#{@id}-nav"}>
          <.navigation_menu_item
            :for={
              {value, label, current} <- [
                {"overview", "Overview", true},
                {"orders", "Orders", false},
                {"help", "Help", false}
              ]
            }
            for={"#{@id}-nav"}
            value={value}
          >
            <.navigation_menu_link
              for={"#{@id}-nav"}
              href={"##{value}"}
              current={current}
              class={navigation_menu_trigger_style()}
            >{label}</.navigation_menu_link>
          </.navigation_menu_item>
        </.navigation_menu_list>
      </.navigation_menu>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ navigationMenuLinks() {
	{{
		items := []struct {
			value, label string
			current      bool
		}{
			{"overview", "Overview", true},
			{"orders", "Orders", false},
			{"help", "Help", false},
		}
	}}
	<div id="example" class="flex w-full justify-center">
		@ui.NavigationMenu(ui.NavigationMenuProps{ID: "example-nav", Label: "Sections"}) {
			@ui.NavigationMenuList(ui.NavigationMenuListProps{For: "example-nav"}) {
				for _, item := range items {
					@ui.NavigationMenuItem(ui.NavigationMenuItemProps{For: "example-nav", Value: item.value}) {
						@ui.NavigationMenuLink(ui.NavigationMenuLinkProps{
							For:     "example-nav",
							Href:    "#" + item.value,
							Current: item.current,
							Class:   ui.NavigationMenuTriggerStyle(),
						}) {
							{ item.label }
						}
					}
				}
			}
		}
	</div>
}
```

### Shared viewport with a server

The shared box changes size as you move between panels.

```elixir
defmodule MyAppWeb.NavigationMenuViewport do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.NavigationMenu
  import MyAppWeb.Components.UI.Button

  # `viewport` is not patched after it mounts, so a server tick leaves an open
  # panel alone. The links patch the URL (`?page=…`); `remount` follows the
  # page, so the menu is mounted again, closed, with the new `current` link.
  # It follows once the menu has closed and its panel has finished leaving
  # (`@settle` ms): mounting a menu again while a panel is still open or
  # closing can leave the new menu showing a stale panel.
  @settle 400

  @impl true
  def mount(socket),
    do: {:ok, assign(socket, tick: 0, value: nil, changes: 0, closing: false, mounted: nil)}

  @impl true
  def update(%{settled: true}, socket) do
    {:ok, assign(socket, closing: false, mounted: socket.assigns.page)}
  end

  def update(assigns, socket) do
    socket = assign(socket, assigns)
    page = page(socket.assigns[:params])
    socket = assign(socket, :page, page)

    if socket.assigns.value || socket.assigns.closing do
      {:ok, socket}
    else
      {:ok, assign(socket, :mounted, page)}
    end
  end

  @impl true
  def handle_event("open", %{"item" => item}, socket),
    do: {:noreply, assign(socket, :value, item)}

  def handle_event("close", _params, socket), do: {:noreply, assign(socket, :value, nil)}

  def handle_event("changed", %{"value" => value}, socket) do
    if is_nil(value) do
      Phoenix.LiveView.send_update_after(
        __MODULE__,
        [id: socket.assigns.id, settled: true],
        @settle
      )
    end

    {:noreply,
     assign(socket, value: value, closing: is_nil(value), changes: socket.assigns.changes + 1)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex min-h-80 w-full flex-col gap-4">
      <div class="flex flex-wrap justify-center gap-2">
        <.button
          id="nav-viewport-open-billing"
          variant="outline"
          size="sm"
          phx-click="open"
          phx-value-item="billing"
          phx-target={@myself}
        >
          Open billing
        </.button>
        <.button
          id="nav-viewport-close"
          variant="outline"
          size="sm"
          phx-click="close"
          phx-target={@myself}
        >
          Close
        </.button>
      </div>
      <p class="text-center text-sm text-muted-foreground">
        Page:
        <span id="nav-viewport-page" class="font-medium text-foreground">{@page}</span>
        · Open on the server:
        <span id="nav-viewport-value" class="font-medium text-foreground">{@value || "-"}</span>
        <span id="nav-viewport-changes" class="sr-only">{@changes}</span>
        <span id="nav-viewport-tick" class="sr-only">{@tick}</span>
      </p>
      <div class="flex items-start justify-center">
        <.navigation_menu
          id="nav-viewport"
          label="Account"
          viewport
          remount={@mounted}
          value={@value}
          on_change="changed"
          target={@myself}
        >
          <.navigation_menu_list for="nav-viewport">
            <.navigation_menu_item for="nav-viewport" value="settings">
              <.navigation_menu_trigger for="nav-viewport" value="settings">
                Settings
              </.navigation_menu_trigger>
              <.navigation_menu_content for="nav-viewport" value="settings">
                <ul class="grid w-[220px] gap-1">
                  <li :for={{key, title} <- pages(:settings)}>
                    <.navigation_menu_link
                      for="nav-viewport"
                      patch={"?page=#{key}"}
                      current={@page == key}
                    >
                      {title}
                    </.navigation_menu_link>
                  </li>
                </ul>
              </.navigation_menu_content>
            </.navigation_menu_item>
            <.navigation_menu_item for="nav-viewport" value="billing">
              <.navigation_menu_trigger for="nav-viewport" value="billing">
                Billing
              </.navigation_menu_trigger>
              <.navigation_menu_content for="nav-viewport" value="billing">
                <ul class="grid w-[300px] gap-1">
                  <li :for={{key, title} <- pages(:billing)}>
                    <.navigation_menu_link
                      for="nav-viewport"
                      patch={"?page=#{key}"}
                      current={@page == key}
                    >
                      {title}
                    </.navigation_menu_link>
                  </li>
                </ul>
              </.navigation_menu_content>
            </.navigation_menu_item>
            <.navigation_menu_item for="nav-viewport" value="help">
              <.navigation_menu_link
                for="nav-viewport"
                patch="?page=help"
                current={@page == "help"}
                class={navigation_menu_trigger_style()}
              >
                Help
              </.navigation_menu_link>
            </.navigation_menu_item>
          </.navigation_menu_list>
        </.navigation_menu>
      </div>
    </div>
    """
  end

  defp pages(:settings) do
    [
      {"profile", "Profile"},
      {"security", "Security"},
      {"notifications", "Notifications"}
    ]
  end

  defp pages(:billing) do
    [
      {"plan", "Plan"},
      {"invoices", "Invoices"},
      {"payment-methods", "Payment methods"}
    ]
  end

  defp page(%{"page" => p})
       when p in ~w(profile security notifications plan invoices payment-methods help),
       do: p

  defp page(_params), do: "profile"
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"net/url"
	"slices"
	"strconv"
	"time"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openNavigationMenuViewport() Example {
	return &navigationMenuViewport{page: "profile", mounted: "profile"}
}

type navigationMenuViewport struct {
	ticks   int
	value   string
	changes int
	page    string
	mounted string
	closing bool
}

func (n *navigationMenuViewport) tick(t int) {
	n.ticks = t
	n.mount()
}

func (n *navigationMenuViewport) params(query url.Values) {
	n.page = navigationMenuValidPage(query.Get("page"))
	n.mount()
}

// mount puts a new menu there once the last one is closed and its panel gone:
// while it is open or closing, the new one could show an old panel.
func (n *navigationMenuViewport) mount() {
	if n.value == "" && !n.closing {
		n.mounted = n.page
	}
}

func (n *navigationMenuViewport) handle(e *Event) {
	switch e.Name {
	case "open":
		n.value = e.get("item")
	case "close":
		n.value = ""
	case "changed":
		n.value = e.get("value")
		n.closing = n.value == ""
		n.changes++
		if n.closing {
			e.after(400*time.Millisecond, "settled", nil)
		}
	case "settled":
		n.closing = false
		n.mount()
	}
}

templ (n *navigationMenuViewport) view() {
	{{
		settings := []struct{ key, title string }{
			{"profile", "Profile"},
			{"security", "Security"},
			{"notifications", "Notifications"},
		}
		billing := []struct{ key, title string }{
			{"plan", "Plan"},
			{"invoices", "Invoices"},
			{"payment-methods", "Payment methods"},
		}
		shownValue := n.value
		if shownValue == "" {
			shownValue = "-"
		}
	}}
	<div id="example" class="flex min-h-80 w-full flex-col gap-4">
		<div class="flex flex-wrap justify-center gap-2">
			@ui.Button(ui.ButtonProps{
				ID:      "nav-viewport-open-billing",
				Variant: "outline",
				Size:    "sm",
				Attrs:   moja.Attrs(moja.OnClick(moja.Post("open")), templ.Attributes{"phx-value-item": "billing"}),
			}) {
				Open billing
			}
			@ui.Button(ui.ButtonProps{
				ID:      "nav-viewport-close",
				Variant: "outline",
				Size:    "sm",
				Attrs:   moja.OnClick(moja.Post("close")),
			}) {
				Close
			}
		</div>
		<p class="text-center text-sm text-muted-foreground">
			Page:
			<span id="nav-viewport-page" class="font-medium text-foreground">{ n.page }</span>
			· Open on the server:
			<span id="nav-viewport-value" class="font-medium text-foreground">{ shownValue }</span>
			<span id="nav-viewport-changes" class="sr-only">{ strconv.Itoa(n.changes) }</span>
			<span id="nav-viewport-tick" class="sr-only">{ strconv.Itoa(n.ticks) }</span>
		</p>
		<div class="flex items-start justify-center">
			@ui.NavigationMenu(ui.NavigationMenuProps{
				ID:       "nav-viewport",
				Label:    "Account",
				Viewport: true,
				Remount:  []any{n.mounted},
				Value:    n.value,
				OnChange: moja.Post("changed"),
			}) {
				@ui.NavigationMenuList(ui.NavigationMenuListProps{For: "nav-viewport"}) {
					@ui.NavigationMenuItem(ui.NavigationMenuItemProps{For: "nav-viewport", Value: "settings"}) {
						@ui.NavigationMenuTrigger(ui.NavigationMenuTriggerProps{For: "nav-viewport", Value: "settings"}) {
							Settings
						}
						@ui.NavigationMenuContent(ui.NavigationMenuContentProps{For: "nav-viewport", Value: "settings"}) {
							<ul class="grid w-[220px] gap-1">
								for _, item := range settings {
									<li>
										@ui.NavigationMenuLink(ui.NavigationMenuLinkProps{
											For:     "nav-viewport",
											Patch:   "?page=" + item.key,
											Current: n.page == item.key,
										}) {
											{ item.title }
										}
									</li>
								}
							</ul>
						}
					}
					@ui.NavigationMenuItem(ui.NavigationMenuItemProps{For: "nav-viewport", Value: "billing"}) {
						@ui.NavigationMenuTrigger(ui.NavigationMenuTriggerProps{For: "nav-viewport", Value: "billing"}) {
							Billing
						}
						@ui.NavigationMenuContent(ui.NavigationMenuContentProps{For: "nav-viewport", Value: "billing"}) {
							<ul class="grid w-[300px] gap-1">
								for _, item := range billing {
									<li>
										@ui.NavigationMenuLink(ui.NavigationMenuLinkProps{
											For:     "nav-viewport",
											Patch:   "?page=" + item.key,
											Current: n.page == item.key,
										}) {
											{ item.title }
										}
									</li>
								}
							</ul>
						}
					}
					@ui.NavigationMenuItem(ui.NavigationMenuItemProps{For: "nav-viewport", Value: "help"}) {
						@ui.NavigationMenuLink(ui.NavigationMenuLinkProps{
							For:     "nav-viewport",
							Patch:   "?page=help",
							Current: n.page == "help",
							Class:   ui.NavigationMenuTriggerStyle(),
						}) {
							Help
						}
					}
				}
			}
		</div>
	</div>
}

func navigationMenuValidPage(p string) string {
	valid := []string{"profile", "security", "notifications", "plan", "invoices", "payment-methods", "help"}
	if slices.Contains(valid, p) {
		return p
	}
	return "profile"
}
```

### Without a viewport

Each panel opens under its own trigger.

```elixir
defmodule MyAppWeb.NavigationMenuNoViewport do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.NavigationMenu

  # `viewport={false}`: each panel is its own box under its own trigger, and the
  # indicator marks the open trigger.
  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex min-h-64 w-full items-start justify-center">
      <.navigation_menu id="nav-plain" label="Site">
        <.navigation_menu_list for="nav-plain" class="flex-wrap">
          <.navigation_menu_item for="nav-plain" value="guides">
            <.navigation_menu_trigger for="nav-plain" value="guides">
              Guides
            </.navigation_menu_trigger>
            <.navigation_menu_content for="nav-plain" value="guides">
              <ul class="grid w-[200px] gap-1">
                <li :for={{title, href} <- guides()}>
                  <.navigation_menu_link for="nav-plain" href={href}>{title}</.navigation_menu_link>
                </li>
              </ul>
            </.navigation_menu_content>
          </.navigation_menu_item>
          <.navigation_menu_item for="nav-plain" value="reference">
            <.navigation_menu_trigger for="nav-plain" value="reference">
              Reference
            </.navigation_menu_trigger>
            <.navigation_menu_content for="nav-plain" value="reference">
              <ul class="grid w-[260px] gap-1">
                <li :for={{title, href} <- reference()}>
                  <.navigation_menu_link for="nav-plain" href={href}>{title}</.navigation_menu_link>
                </li>
              </ul>
            </.navigation_menu_content>
          </.navigation_menu_item>
          <.navigation_menu_item for="nav-plain" value="changelog">
            <.navigation_menu_link
              for="nav-plain"
              href="#changelog"
              class={navigation_menu_trigger_style()}
            >
              Changelog
            </.navigation_menu_link>
          </.navigation_menu_item>
        </.navigation_menu_list>
        <.navigation_menu_indicator for="nav-plain" />
      </.navigation_menu>
    </div>
    """
  end

  defp guides do
    [
      {"Getting started", "#getting-started"},
      {"Installation", "#installation"},
      {"Theming", "#theming"}
    ]
  end

  defp reference do
    [
      {"Components", "#components"},
      {"Keyboard shortcuts", "#shortcuts"},
      {"Browser support", "#browsers"}
    ]
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ navigationMenuNoViewport() {
	{{
		guides := []struct{ title, href string }{
			{"Getting started", "#getting-started"},
			{"Installation", "#installation"},
			{"Theming", "#theming"},
		}
		reference := []struct{ title, href string }{
			{"Components", "#components"},
			{"Keyboard shortcuts", "#shortcuts"},
			{"Browser support", "#browsers"},
		}
	}}
	<div id="example" class="flex min-h-64 w-full items-start justify-center">
		@ui.NavigationMenu(ui.NavigationMenuProps{ID: "nav-plain", Label: "Site"}) {
			@ui.NavigationMenuList(ui.NavigationMenuListProps{For: "nav-plain", Class: "flex-wrap"}) {
				@ui.NavigationMenuItem(ui.NavigationMenuItemProps{For: "nav-plain", Value: "guides"}) {
					@ui.NavigationMenuTrigger(ui.NavigationMenuTriggerProps{For: "nav-plain", Value: "guides"}) {
						Guides
					}
					@ui.NavigationMenuContent(ui.NavigationMenuContentProps{For: "nav-plain", Value: "guides"}) {
						<ul class="grid w-[200px] gap-1">
							for _, item := range guides {
								<li>
									@ui.NavigationMenuLink(ui.NavigationMenuLinkProps{For: "nav-plain", Href: item.href}) {
										{ item.title }
									}
								</li>
							}
						</ul>
					}
				}
				@ui.NavigationMenuItem(ui.NavigationMenuItemProps{For: "nav-plain", Value: "reference"}) {
					@ui.NavigationMenuTrigger(ui.NavigationMenuTriggerProps{For: "nav-plain", Value: "reference"}) {
						Reference
					}
					@ui.NavigationMenuContent(ui.NavigationMenuContentProps{For: "nav-plain", Value: "reference"}) {
						<ul class="grid w-[260px] gap-1">
							for _, item := range reference {
								<li>
									@ui.NavigationMenuLink(ui.NavigationMenuLinkProps{For: "nav-plain", Href: item.href}) {
										{ item.title }
									}
								</li>
							}
						</ul>
					}
				}
				@ui.NavigationMenuItem(ui.NavigationMenuItemProps{For: "nav-plain", Value: "changelog"}) {
					@ui.NavigationMenuLink(ui.NavigationMenuLinkProps{
						For:   "nav-plain",
						Href:  "#changelog",
						Class: ui.NavigationMenuTriggerStyle(),
					}) {
						Changelog
					}
				}
			}
			@ui.NavigationMenuIndicator(ui.NavigationMenuIndicatorProps{For: "nav-plain"})
		}
	</div>
}
```

### Current page and open panel from the server

The server knows which panel is open.

```elixir
defmodule MyAppWeb.NavigationMenuServerState do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.NavigationMenu
  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, value: nil, changes: 0)}

  @impl true
  def handle_event("open", %{"item" => item}, socket),
    do: {:noreply, assign(socket, :value, item)}

  def handle_event("close", _params, socket), do: {:noreply, assign(socket, :value, nil)}

  # on_change: the person's choice.
  def handle_event("changed", %{"value" => value}, socket) do
    {:noreply, assign(socket, value: value, changes: socket.assigns.changes + 1)}
  end

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :page, page(assigns[:params]))

    ~H"""
    <div id={@id} class="flex min-h-80 w-full flex-col gap-4">
      <div class="flex flex-wrap justify-center gap-2">
        <.button
          id="nav-server-open-billing"
          variant="outline"
          size="sm"
          phx-click="open"
          phx-value-item="billing"
          phx-target={@myself}
        >
          Open billing
        </.button>
        <.button
          id="nav-server-close"
          variant="outline"
          size="sm"
          phx-click="close"
          phx-target={@myself}
        >
          Close
        </.button>
      </div>
      <p class="text-center text-sm text-muted-foreground">
        Page:
        <span id="nav-server-page" class="font-medium text-foreground">{@page}</span>
        · Open on the server:
        <span id="nav-server-value" class="font-medium text-foreground">{@value || "-"}</span>
        <span id="nav-server-changes" class="sr-only">{@changes}</span>
        <span id="nav-server-tick" class="sr-only">{@tick}</span>
      </p>
      <div class="flex items-start justify-center">
        <.navigation_menu
          id="nav-server"
          label="Account"
          value={@value}
          on_change="changed"
          target={@myself}
        >
          <.navigation_menu_list for="nav-server">
            <.navigation_menu_item for="nav-server" value="settings">
              <.navigation_menu_trigger for="nav-server" value="settings">
                Settings
              </.navigation_menu_trigger>
              <.navigation_menu_content for="nav-server" value="settings">
                <ul class="grid w-[220px] gap-1">
                  <li :for={{key, title} <- pages(:settings)}>
                    <.navigation_menu_link
                      for="nav-server"
                      patch={"?page=#{key}"}
                      current={@page == key}
                    >
                      {title}
                    </.navigation_menu_link>
                  </li>
                </ul>
              </.navigation_menu_content>
            </.navigation_menu_item>
            <.navigation_menu_item for="nav-server" value="billing">
              <.navigation_menu_trigger for="nav-server" value="billing">
                Billing
              </.navigation_menu_trigger>
              <.navigation_menu_content for="nav-server" value="billing">
                <ul class="grid w-[220px] gap-1">
                  <li :for={{key, title} <- pages(:billing)}>
                    <.navigation_menu_link
                      for="nav-server"
                      patch={"?page=#{key}"}
                      current={@page == key}
                    >
                      {title}
                    </.navigation_menu_link>
                  </li>
                </ul>
              </.navigation_menu_content>
            </.navigation_menu_item>
            <.navigation_menu_item for="nav-server" value="help">
              <.navigation_menu_link
                for="nav-server"
                patch="?page=help"
                current={@page == "help"}
                class={navigation_menu_trigger_style()}
              >
                Help
              </.navigation_menu_link>
            </.navigation_menu_item>
          </.navigation_menu_list>
          <.navigation_menu_indicator for="nav-server" />
        </.navigation_menu>
      </div>
    </div>
    """
  end

  defp pages(:settings) do
    [
      {"profile", "Profile"},
      {"security", "Security"},
      {"notifications", "Notifications"}
    ]
  end

  defp pages(:billing) do
    [
      {"plan", "Plan"},
      {"invoices", "Invoices"},
      {"payment-methods", "Payment methods"}
    ]
  end

  defp page(%{"page" => p})
       when p in ~w(profile security notifications plan invoices payment-methods help), do: p

  defp page(_params), do: "profile"
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"net/url"
	"slices"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openNavigationMenuServerState() Example { return &navigationMenuServerState{page: "profile"} }

type navigationMenuServerState struct {
	ticks   int
	value   string
	changes int
	page    string
}

func (n *navigationMenuServerState) tick(t int) { n.ticks = t }

func (n *navigationMenuServerState) params(query url.Values) {
	n.page = navigationMenuValidPage(query.Get("page"))
}

func (n *navigationMenuServerState) handle(e *Event) {
	switch e.Name {
	case "open":
		n.value = e.get("item")
	case "close":
		n.value = ""
	case "changed":
		n.value = e.get("value")
		n.changes++
	}
}

templ (n *navigationMenuServerState) view() {
	{{
		settings := []struct{ key, title string }{
			{"profile", "Profile"},
			{"security", "Security"},
			{"notifications", "Notifications"},
		}
		billing := []struct{ key, title string }{
			{"plan", "Plan"},
			{"invoices", "Invoices"},
			{"payment-methods", "Payment methods"},
		}
		shownValue := n.value
		if shownValue == "" {
			shownValue = "-"
		}
	}}
	<div id="example" class="flex min-h-80 w-full flex-col gap-4">
		<div class="flex flex-wrap justify-center gap-2">
			@ui.Button(ui.ButtonProps{
				ID:      "nav-server-open-billing",
				Variant: "outline",
				Size:    "sm",
				Attrs:   moja.Attrs(moja.OnClick(moja.Post("open")), templ.Attributes{"phx-value-item": "billing"}),
			}) {
				Open billing
			}
			@ui.Button(ui.ButtonProps{
				ID:      "nav-server-close",
				Variant: "outline",
				Size:    "sm",
				Attrs:   moja.OnClick(moja.Post("close")),
			}) {
				Close
			}
		</div>
		<p class="text-center text-sm text-muted-foreground">
			Page:
			<span id="nav-server-page" class="font-medium text-foreground">{ n.page }</span>
			· Open on the server:
			<span id="nav-server-value" class="font-medium text-foreground">{ shownValue }</span>
			<span id="nav-server-changes" class="sr-only">{ strconv.Itoa(n.changes) }</span>
			<span id="nav-server-tick" class="sr-only">{ strconv.Itoa(n.ticks) }</span>
		</p>
		<div class="flex items-start justify-center">
			@ui.NavigationMenu(ui.NavigationMenuProps{
				ID:       "nav-server",
				Label:    "Account",
				Value:    n.value,
				OnChange: moja.Post("changed"),
			}) {
				@ui.NavigationMenuList(ui.NavigationMenuListProps{For: "nav-server"}) {
					@ui.NavigationMenuItem(ui.NavigationMenuItemProps{For: "nav-server", Value: "settings"}) {
						@ui.NavigationMenuTrigger(ui.NavigationMenuTriggerProps{For: "nav-server", Value: "settings"}) {
							Settings
						}
						@ui.NavigationMenuContent(ui.NavigationMenuContentProps{For: "nav-server", Value: "settings"}) {
							<ul class="grid w-[220px] gap-1">
								for _, item := range settings {
									<li>
										@ui.NavigationMenuLink(ui.NavigationMenuLinkProps{
											For:     "nav-server",
											Patch:   "?page=" + item.key,
											Current: n.page == item.key,
										}) {
											{ item.title }
										}
									</li>
								}
							</ul>
						}
					}
					@ui.NavigationMenuItem(ui.NavigationMenuItemProps{For: "nav-server", Value: "billing"}) {
						@ui.NavigationMenuTrigger(ui.NavigationMenuTriggerProps{For: "nav-server", Value: "billing"}) {
							Billing
						}
						@ui.NavigationMenuContent(ui.NavigationMenuContentProps{For: "nav-server", Value: "billing"}) {
							<ul class="grid w-[220px] gap-1">
								for _, item := range billing {
									<li>
										@ui.NavigationMenuLink(ui.NavigationMenuLinkProps{
											For:     "nav-server",
											Patch:   "?page=" + item.key,
											Current: n.page == item.key,
										}) {
											{ item.title }
										}
									</li>
								}
							</ul>
						}
					}
					@ui.NavigationMenuItem(ui.NavigationMenuItemProps{For: "nav-server", Value: "help"}) {
						@ui.NavigationMenuLink(ui.NavigationMenuLinkProps{
							For:     "nav-server",
							Patch:   "?page=help",
							Current: n.page == "help",
							Class:   ui.NavigationMenuTriggerStyle(),
						}) {
							Help
						}
					}
				}
				@ui.NavigationMenuIndicator(ui.NavigationMenuIndicatorProps{For: "nav-server"})
			}
		</div>
	</div>
}

func navigationMenuValidPage(p string) string {
	valid := []string{"profile", "security", "notifications", "plan", "invoices", "payment-methods", "help"}
	if slices.Contains(valid, p) {
		return p
	}
	return "profile"
}
```

### Movement under the pointer

In a panel, links with a title and a text can go up a little, or move their arrow.

```elixir
defmodule MyAppWeb.NavigationMenuHover do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.NavigationMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full justify-center">
      <.navigation_menu id="nav-hover" label="Sections">
        <.navigation_menu_list for="nav-hover">
          <.navigation_menu_item for="nav-hover" value="orders">
            <.navigation_menu_trigger for="nav-hover" value="orders">
              Orders
            </.navigation_menu_trigger>
            <.navigation_menu_content for="nav-hover" value="orders">
              <ul class="grid w-72 gap-2">
                <li>
                  <.navigation_menu_link for="nav-hover" href="#lift" hover="lift">
                    <span class="font-medium">Overview</span>
                    <span class="text-muted-foreground">
                      Added to the main account
                    </span>
                  </.navigation_menu_link>
                </li>
                <li>
                  <.navigation_menu_link for="nav-hover" href="#nudge" hover="nudge">
                    <span class="flex items-center gap-1 font-medium">
                      Help
                      <.icon name="arrow-right" class="rtl:-scale-x-100" />
                    </span>
                  </.navigation_menu_link>
                </li>
              </ul>
            </.navigation_menu_content>
          </.navigation_menu_item>
        </.navigation_menu_list>
      </.navigation_menu>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ navigationMenuHover() {
	<div id="example" class="flex w-full justify-center">
		@ui.NavigationMenu(ui.NavigationMenuProps{ID: "nav-hover", Label: "Sections"}) {
			@ui.NavigationMenuList(ui.NavigationMenuListProps{For: "nav-hover"}) {
				@ui.NavigationMenuItem(ui.NavigationMenuItemProps{For: "nav-hover", Value: "orders"}) {
					@ui.NavigationMenuTrigger(ui.NavigationMenuTriggerProps{For: "nav-hover", Value: "orders"}) {
						Orders
					}
					@ui.NavigationMenuContent(ui.NavigationMenuContentProps{For: "nav-hover", Value: "orders"}) {
						<ul class="grid w-72 gap-2">
							<li>
								@ui.NavigationMenuLink(ui.NavigationMenuLinkProps{For: "nav-hover", Href: "#lift", Hover: "lift"}) {
									<span class="font-medium">Overview</span>
									<span class="text-muted-foreground">
										Added to the main account
									</span>
								}
							</li>
							<li>
								@ui.NavigationMenuLink(ui.NavigationMenuLinkProps{For: "nav-hover", Href: "#nudge", Hover: "nudge"}) {
									<span class="flex items-center gap-1 font-medium">
										Help
										@ui.Icon(ui.IconProps{Name: "arrow-right", Class: "rtl:-scale-x-100"})
									</span>
								}
							</li>
						</ul>
					}
				}
			}
		}
	</div>
}
```

### Right to left

The list starts at the right and panels follow.

```elixir
defmodule MyAppWeb.NavigationMenuRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.NavigationMenu

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="flex min-h-56 w-full items-start justify-center">
      <.navigation_menu id={"#{@id}-nav"} label="الأقسام">
        <.navigation_menu_list for={"#{@id}-nav"}>
          <.navigation_menu_item for={"#{@id}-nav"} value="help">
            <.navigation_menu_trigger for={"#{@id}-nav"} value="help">
              {"المساعدة"}
            </.navigation_menu_trigger>
            <.navigation_menu_content for={"#{@id}-nav"} value="help">
              <ul class="grid w-48 gap-1">
                <li>
                  <.navigation_menu_link for={"#{@id}-nav"} href="#faq">{"الأسئلة الشائعة"}</.navigation_menu_link>
                </li>
                <li>
                  <.navigation_menu_link for={"#{@id}-nav"} href="#contact">{"اتصل بنا"}</.navigation_menu_link>
                </li>
              </ul>
            </.navigation_menu_content>
          </.navigation_menu_item>
        </.navigation_menu_list>
      </.navigation_menu>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ navigationMenuRTL() {
	<div id="example" dir="rtl" lang="ar" class="flex min-h-56 w-full items-start justify-center">
		@ui.NavigationMenu(ui.NavigationMenuProps{ID: "example-nav", Label: "الأقسام"}) {
			@ui.NavigationMenuList(ui.NavigationMenuListProps{For: "example-nav"}) {
				@ui.NavigationMenuItem(ui.NavigationMenuItemProps{For: "example-nav", Value: "help"}) {
					@ui.NavigationMenuTrigger(ui.NavigationMenuTriggerProps{For: "example-nav", Value: "help"}) {
						المساعدة
					}
					@ui.NavigationMenuContent(ui.NavigationMenuContentProps{For: "example-nav", Value: "help"}) {
						<ul class="grid w-48 gap-1">
							<li>
								@ui.NavigationMenuLink(ui.NavigationMenuLinkProps{For: "example-nav", Href: "#faq"}) {
									الأسئلة الشائعة
								}
							</li>
							<li>
								@ui.NavigationMenuLink(ui.NavigationMenuLinkProps{For: "example-nav", Href: "#contact"}) {
									اتصل بنا
								}
							</li>
						</ul>
					}
				}
			}
		}
	</div>
}
```

## About

Built on UI SDK's navigation menu (`import "moja_ui/navigation_menu"`). The
links stay live, and the server can move the current page (`current`) without a
panel closing, except with `viewport`.

    <.navigation_menu id="site-nav" label="Main">
      <.navigation_menu_list for="site-nav">
        <.navigation_menu_item for="site-nav" value="guides">
          <.navigation_menu_trigger for="site-nav" value="guides">Guides</.navigation_menu_trigger>
          <.navigation_menu_content for="site-nav" value="guides">
            <ul class="grid w-[400px] gap-2">
              <li>
                <.navigation_menu_link for="site-nav" navigate="/docs/start">
                  Getting started
                </.navigation_menu_link>
              </li>
            </ul>
          </.navigation_menu_content>
        </.navigation_menu_item>
        <.navigation_menu_item for="site-nav" value="docs">
          <.navigation_menu_link for="site-nav" navigate="/docs" class={navigation_menu_trigger_style()}>
            Docs
          </.navigation_menu_link>
        </.navigation_menu_item>
      </.navigation_menu_list>
    </.navigation_menu>

This is the disclosure navigation pattern, not a menu of actions: the buttons
show groups of ordinary links, so `navigate`, `patch` and `href` work as they
do on `Phoenix.Component.link/1`. For a list of actions use `dropdown_menu`.

Every part takes `for`, the `id` of its `navigation_menu`. Function components
share no context, and UI SDK needs a stable server-rendered `id` on every
part, so each part derives its own from it: `site-nav-list`,
`site-nav-item-guides`, `site-nav-trigger-guides`,
`site-nav-trigger-guides-button`, `site-nav-content-guides`. An item, its
trigger and its content share one `value`, which also goes into those ids, so
keep values to letters, digits, `-` and `_` (anything else becomes `-`). An
item that is only a link needs a `value` too, for its id. A link's id comes
from where it goes (`site-nav-link-docs-start`); give `id` when two links go
to the same place.

### Where a panel opens

By default each panel is its own box, in the top layer, placed against its
own trigger: under it, its start edge lined up with the trigger's, 6 px away
(`side_offset`), flipping above when there is no room. It stays where the
server rendered it, so the links in it can be patched while it is open: that
is what `current` needs.

`viewport` gives shadcn's shared box instead: one box under the bar that the
open panel is shown in, which grows or shrinks to the next panel's size as the
person moves along the bar. UI SDK does this by moving the open panel's markup
into the viewport, which a LiveView patch would move back, so with `viewport`
the menu is not patched after it is mounted (`phx-update="ignore"`, as
`dropdown_menu`). The server still sets `value`. To change what the panels
show, such as which link is `current`, give `remount` a term that changes with
it (`remount={@live_action}`): the menu is then mounted again, closed, and
focus on it is lost. Change the term only while the menu is closed and its
last panel has finished leaving (a few hundred milliseconds after the
close): a menu mounted again while a panel is open or leaving can be left
showing a stale panel. The viewport example waits for the close.

`navigation_menu_indicator` is optional: a small arrow under the open trigger
(or under the current top-level link while every panel is closed).

### The open panel

- The person opens a panel by resting the pointer on its trigger, or with
  `Enter`, `Space` or a tap, and closes it with `Escape`, a press outside,
  moving focus out of the menu, or by following one of its links.
  `open_on_hover={false}` makes it open on a press only.
- The server owns `value`, the open item's `value` (`nil`: every panel is
  closed). Changing it opens or closes a panel without an event coming back.
- When the person opens or closes a panel, `on_change` receives
  `%{"id" => "site-nav", "value" => "guides"}`, with `nil` for `value` when
  everything closed, so the server's state can follow. Without `on_change`
  the server is not told.
- A reconnect mounts the LiveView again, and the browser keeps what is open;
  the server's `value` takes over at the next change.
- `MojaUI.JS.open/1` and `MojaUI.JS.close/1` are for widgets with an
  `open` state and do nothing here: use `value`.

### The current page

`current` on a `navigation_menu_link` marks the link for the page being shown:
it gets `aria-current="page"` and the accent style. Set it from the route
(`current={@live_action == :start}`); it follows a `patch` or a `navigate`
without the panels closing. Following a link closes the menu.

### Links that move

`hover` on a `navigation_menu_link` is for a link with a title and a text in a panel:
`lift` raises it a little, and `nudge` moves the arrow that is its last icon. The keyboard
focus does the same.

## API Reference

### `<.navigation_menu>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | The menu's id. Every part takes it as `for` and derives its own id from it. |
| `value` | `any` | `nil` | The `value` of the item whose panel is open (a string or an atom). The server owns it; changing it opens or closes a panel and sends no event back. `nil`: all closed. |
| `on_change` | `any` | `nil` | Event name or `%JS{}`, sent when the person opens or closes a panel: `%{"id" => id, "value" => value}`, with `value` `nil` when everything closed. |
| `target` | `any` | `nil` | `phx-target` for `on_change`. |
| `label` | `string` | `nil` | The navigation's name for assistive technology (`aria-label`). Defaults to the translated word for "Main". Give each menu on a page its own. |
| `viewport` | `boolean` | `false` | `false`: each panel is its own box under its trigger, and stays in place, so the server can keep patching it. `true`: panels open in one shared box that resizes between them (shadcn's default); see "The viewport". |
| `remount` | `any` | `nil` | Only with `viewport`. Any term that changes with what the panels show, such as the current route. A new value mounts the menu again (see "The viewport"); change it while the menu is closed. `nil`: never. |
| `open_on_hover` | `boolean` | `true` | Whether resting the pointer on a trigger opens its panel. `false`: a press only. |
| `delay` | `integer` | `nil` | Milliseconds the pointer rests on a trigger before its panel opens. UI SDK's own: 50. |
| `close_delay` | `integer` | `nil` | Milliseconds before the panel closes once the pointer leaves. UI SDK's own: 50. |
| `class` | `any` | `nil` | Merged onto the navigation element (`relative flex …`). |
| `rest` | `global` | `—` | Spread on the wrapper, which is `display: contents`. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | A `navigation_menu_list`, and optionally a `navigation_menu_indicator`. |

### `<.navigation_menu_list>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `navigation_menu` this part belongs to. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The `navigation_menu_item` parts. |

### `<.navigation_menu_item>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `navigation_menu` this part belongs to. |
| `value` (Required) | `any` | `—` | Names the item, for `value` and `on_change` and for the ids of its parts. A trigger and its content share it. An item that is only a link needs one too. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | A trigger and its content, or one link. |

### `<.navigation_menu_trigger>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `navigation_menu` this part belongs to. |
| `value` (Required) | `any` | `—` | The `value` of the `navigation_menu_item` this trigger opens. |
| `disabled` | `boolean` | `false` | The trigger cannot open its panel. |
| `class` | `any` | `nil` | Merged onto the trigger's button. |
| `rest` | `global` | `—` | Spread on the trigger's button. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The button's text. The chevron follows it. |

### `<.navigation_menu_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `navigation_menu` this part belongs to. |
| `value` (Required) | `any` | `—` | The `value` of the `navigation_menu_item` this panel belongs to. |
| `side_offset` | `integer` | `6` | Pixels between the trigger and the panel (shadcn's `mt-1.5`). Without a viewport only: the viewport's gap is fixed at 6 px too. |
| `class` | `any` | `nil` | Merged with the panel's classes; yours win (`w-96`). |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The links, usually in a `ul`. |

### `<.navigation_menu_link>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `navigation_menu` this part belongs to. |
| `id` | `string` | `nil` | Defaults to `"<for>-link-<where it goes>"`. Give each further link to the same place its own. |
| `current` | `boolean` | `false` | Whether the link is for the page being shown: `aria-current="page"` and the accent style. The server owns it. |
| `navigate` | `string` | `—` | As on `Phoenix.Component.link/1`. |
| `patch` | `string` | `—` | As on `Phoenix.Component.link/1`. |
| `href` | `string` | `—` | As on `Phoenix.Component.link/1`. |
| `hover` | `"none" \| "lift" \| "nudge"` | `"none"` | Movement under the pointer: the link goes up a little, or its last icon moves on. |
| `close_on_select` | `boolean` | `nil` | Whether following the link closes the menu. UI SDK's own: yes. |
| `class` | `any` | `nil` | Merged onto the `<a>`. A top-level link passes `navigation_menu_trigger_style()`. |
| `rest` | `global` | `—` | Spread on the `<a>`. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The link's content. |

### `<.navigation_menu_indicator>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `navigation_menu` this part belongs to. |
| `follow_hover` | `boolean` | `false` | Follows the trigger under the pointer. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## API Reference (Go)

### `ui.NavigationMenu`

`NavigationMenu(p NavigationMenuProps)`

NavigationMenu is a row of site links grouped into panels that open from buttons.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Value` | `string` | Value is the open item's value, or empty when all panels are closed. |
| `OnChange` | `moja.JS` | OnChange runs when the user opens or closes a panel. |
| `Label` | `string` | Label is the accessible name; defaults to the translated "Main". |
| `Viewport` | `bool` | Viewport renders a single shared box under the bar that resizes between panels. |
| `Remount` | `[]any` | Remount remounts the menu when Viewport is true and any value changes. |
| `NoOpenOnHover` | `bool` | NoOpenOnHover disables opening panels on hover (press only). |
| `Delay` | `*int` | Delay is milliseconds before hover opens a panel. |
| `CloseDelay` | `*int` | CloseDelay is milliseconds before hover leave closes a panel. |
| `Class` | `string` | Class is merged onto the navigation element, Attrs onto the wrapper. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.NavigationMenuList`

`NavigationMenuList(p NavigationMenuListProps)`

NavigationMenuList holds the NavigationMenuItem parts.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `ID` of the component that this is a part of. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.NavigationMenuItem`

`NavigationMenuItem(p NavigationMenuItemProps)`

NavigationMenuItem wraps a trigger and its content, or a single top-level link.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `ID` of the component that this is a part of. |
| `Value` | `string` |  |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.NavigationMenuTrigger`

`NavigationMenuTrigger(p NavigationMenuTriggerProps)`

NavigationMenuTrigger is the button in the bar that opens its NavigationMenuContent.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `ID` of the component that this is a part of. |
| `Value` | `string` |  |
| `Disabled` | `bool` | The trigger cannot open its panel. |
| `Class` | `string` | Merged onto the trigger's button. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.NavigationMenuContent`

`NavigationMenuContent(p NavigationMenuContentProps)`

NavigationMenuContent is the panel of links opened from a trigger.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `ID` of the component that this is a part of. |
| `Value` | `string` |  |
| `SideOffset` | `*int` | SideOffset defaults to 6 px when nil. |
| `Class` | `string` | Merged with the panel's classes; yours win (`w-96`). |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.NavigationMenuLink`

`NavigationMenuLink(p NavigationMenuLinkProps)`

NavigationMenuLink is a link in a panel or at the top level of the bar.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `ID` of the component that this is a part of. |
| `ID` | `string` | ID overrides the id derived from For and the target address. |
| `Current` | `bool` | Whether the link is for the page being shown: `aria-current="page"` and the accent style. The server owns it. |
| `Href` | `string` | Where it leads. |
| `Patch` | `string` |  |
| `Hover` | `string` | none (the default), lift or nudge. |
| `CloseOnSelect` | `bool` | Whether following the link closes the menu. UI SDK's own: yes. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.NavigationMenuIndicator`

`NavigationMenuIndicator(p NavigationMenuIndicatorProps)`

NavigationMenuIndicator renders a small arrow under the open trigger.

| Field | Type | Description |
| --- | --- | --- |
| `For` | `string` | The `ID` of the component that this is a part of. |
| `FollowHover` | `bool` | Follows the trigger under the pointer. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.NavigationMenuTriggerStyle`

`NavigationMenuTriggerStyle() string`

NavigationMenuTriggerStyle returns the class string of a trigger, for a top-level NavigationMenuLink sitting in the bar next to triggers.

## Keyboard

Pattern: Disclosure Navigation Menu

| Key | Action |
| --- | --- |
| `Tab` | Moves through the triggers and top-level links in order; from an open trigger, into its panel; past the panel's last link, to the next item |
| `Shift + Tab` | Moves back; from the first link of a panel, to its trigger |
| `Enter`, `Space` | On a trigger: opens or closes its panel and leaves focus on the trigger |
| `ArrowRight`, `ArrowLeft` | Move focus to the next or previous top-level item. They follow `dir`: in right-to-left text `ArrowLeft` goes to the next item |
| `ArrowDown` | On a trigger: opens its panel and moves focus to its first link |
| `ArrowDown`, `ArrowUp` | In a panel, move between its links |
| `Home`, `End` | Move to the first or last top-level item, or the first or last link of a panel |
| `Escape` | Closes the panel and returns focus to its trigger |
