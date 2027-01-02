# Navigation Menu

Safu ya viungo vya tovuti iliyopangwa katika paneli zinazofunguka kutoka kwa vitufe, yenye ukurasa wa sasa unaowekwa alama na seva, kisanduku cha pamoja cha hiari, na vitufe vya urambazaji wa kufichua.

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

## Usakinishaji

```bash
mix moja_ui.add navigation_menu
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.navigation_menu id="nav" label="Tovuti">
  <.navigation_menu_list for="nav">
    <.navigation_menu_item for="nav" value="help">
      <.navigation_menu_trigger for="nav" value="help">Msaada</.navigation_menu_trigger>
      <.navigation_menu_content for="nav" value="help">
        <.navigation_menu_link for="nav" href="/help">Maswali</.navigation_menu_link>
      </.navigation_menu_content>
    </.navigation_menu_item>
  </.navigation_menu_list>
</.navigation_menu>
```

## Muundo

```text
navigation_menu
└── navigation_menu_list
    ├── navigation_menu_item
    │   ├── navigation_menu_trigger
    │   └── navigation_menu_content
    │       └── navigation_menu_link
    └── navigation_menu_indicator
```

## Kibodi na viungo

Hivi ni viungo, si vipengee vya menyu: Tab inapita kwavyo kama kwenye ukurasa wowote. Sehemu zinapokea `for` yenye id ya menyu.

## Mifano

### Pamoja na viungo vya LiveView

Kiungo kinapokea patch, navigate au href. Cha sasa kinaonyeshwa kwa visoma skrini.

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

### Kisanduku cha pamoja na seva

Kisanduku cha pamoja kinabadilika ukubwa unapohama kati ya paneli.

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

### Bila kisanduku cha pamoja

Kila paneli inafunguka chini ya kichochezi chake.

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

### Ukurasa wa sasa na paneli iliyofunguliwa kutoka kwa seva

Seva inajua paneli ipi iko wazi.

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

### Mwendo chini ya kielekezi

Kwenye paneli, viungo vyenye kichwa na maandishi vinaweza kupanda kidogo, au kusogeza mshale wao.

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

### Kulia kwenda kushoto

Orodha inaanzia kulia na paneli zinafuata.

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

## Kuhusu

Kimejengwa juu ya menyu ya urambazaji ya UI SDK (`import "moja_ui/navigation_menu"`). Viungo vinabaki hai na seva inaweza kuhamisha ukurasa wa sasa (`current`) bila paneli kufungwa, isipokuwa ukitumia `viewport`.

```heex
<.navigation_menu id="site-nav" label="Kuu">
  <.navigation_menu_list for="site-nav">
    <.navigation_menu_item for="site-nav" value="guides">
      <.navigation_menu_trigger for="site-nav" value="guides">Miongozo</.navigation_menu_trigger>
      <.navigation_menu_content for="site-nav" value="guides">
        <ul class="grid w-[400px] gap-2">
          <li>
            <.navigation_menu_link for="site-nav" navigate="/docs/start">
              Kuanza
            </.navigation_menu_link>
          </li>
        </ul>
      </.navigation_menu_content>
    </.navigation_menu_item>
    <.navigation_menu_item for="site-nav" value="docs">
      <.navigation_menu_link for="site-nav" navigate="/docs" class={navigation_menu_trigger_style()}>
        Nyaraka
      </.navigation_menu_link>
    </.navigation_menu_item>
  </.navigation_menu_list>
</.navigation_menu>
```

Huu ni mfumo wa urambazaji wa kufichua, si menyu ya vitendo: vitufe huonyesha makundi ya viungo vya kawaida, kwa hiyo `navigate`, `patch` na `href` hufanya kazi kama kwenye `Phoenix.Component.link/1`. Kwa orodha ya vitendo tumia `dropdown_menu`.

Kila sehemu inapokea `for`, yaani `id` ya `navigation_menu` yake. Vijenzi vya kazi havishirikiani muktadha, na UI SDK inahitaji `id` thabiti kutoka kwa seva kwenye kila sehemu, kwa hiyo kila sehemu inatengeneza `id` yake kutoka kwake: `site-nav-list`, `site-nav-item-guides`, `site-nav-trigger-guides`, `site-nav-trigger-guides-button`, `site-nav-content-guides`. Kipengee, kichocheo chake na maudhui yake hushiriki `value` moja, ambayo pia inaingia kwenye `id` hizo, kwa hiyo tumia herufi, tarakimu, `-` na `_` tu (kingine chochote kinakuwa `-`). Kipengee ambacho ni kiungo tu kinahitaji `value` pia, kwa ajili ya `id` yake. `id` ya kiungo hutoka mahali kinapoelekea (`site-nav-link-docs-start`); toa `id` viungo viwili vinapoelekea mahali pamoja.

### Mahali panapofunguka

Kwa kawaida kila paneli ni kisanduku chake, kwenye safu ya juu kabisa, kimewekwa kando ya kichocheo chake: chini yake, ukingo wake wa mwanzo ukilingana na wa kichocheo, umbali wa px 6 (`side_offset`), kikigeukia juu pasipo nafasi. Kinabaki mahali seva ilipokiweka, kwa hiyo viungo vilivyomo vinaweza kusasishwa paneli ikiwa wazi: hilo ndilo `current` linalohitaji.

`viewport` hutoa kisanduku cha pamoja cha shadcn badala yake: kisanduku kimoja chini ya upau ambamo paneli iliyo wazi huonyeshwa, kinachokua au kupungua hadi ukubwa wa paneli inayofuata mtumiaji anaposogea kwenye upau. UI SDK hufanya hivyo kwa kuhamishia alama za paneli iliyo wazi ndani ya kisanduku hicho, jambo ambalo sasisho la LiveView lingelirudisha nyuma, kwa hiyo kwa `viewport` menyu haisasishwi baada ya kupandishwa (`phx-update="ignore"`, kama `dropdown_menu`). Seva bado huweka `value`. Ili kubadilisha kinachoonyeshwa kwenye paneli, kama kiungo kipi ni `current`, mpe `remount` kitu kinachobadilika nacho (`remount={@live_action}`): menyu hupandishwa tena, ikiwa imefungwa, na kitovu kilichokuwa juu yake kinapotea. Badilisha kitu hicho menyu ikiwa imefungwa tu na paneli yake ya mwisho imemaliza kutoweka (sekunde chache baada ya kufungwa): menyu inayopandishwa tena paneli ikiwa wazi au inatoweka inaweza kubaki ikionyesha paneli ya zamani. Mfano wa viewport husubiri kufungwa.

`navigation_menu_indicator` ni ya hiari: mshale mdogo chini ya kichocheo kilicho wazi (au chini ya kiungo cha sasa cha ngazi ya juu paneli zote zikiwa zimefungwa).

### Paneli iliyo wazi

- Mtumiaji hufungua paneli kwa kuacha kielekezi juu ya kichocheo chake, au kwa `Enter`, `Space` au mguso, na kuifunga kwa `Escape`, kubofya nje, kuhamisha kitovu nje ya menyu, au kwa kufuata kiungo chake chochote. `open_on_hover={false}` hufanya ifunguke kwa kubofya tu.
- Seva ndiyo inayomiliki `value`, yaani `value` ya kipengee chenye paneli iliyo wazi (`nil`: paneli zote zimefungwa). Ikibadilisha, paneli hufunguka au hufungwa bila tukio lolote kurudi.
- Mtumiaji akifungua au kufunga paneli, `on_change` inapokea `%{"id" => "site-nav", "value" => "guides"}`, na `value` ni `nil` kila kitu kikifungwa, ili hali ya seva ifuate. Bila `on_change` seva haiambiwi.
- Kuunganishwa tena kunapandisha LiveView upya, na kivinjari kinabaki na kilicho wazi; `value` ya seva huchukua nafasi kwenye badiliko linalofuata.
- `MojaUI.JS.open/1` na `MojaUI.JS.close/1` ni za vijenzi vyenye hali ya `open` na hazifanyi kitu hapa: tumia `value`.

### Ukurasa wa sasa

`current` kwenye `navigation_menu_link` huweka alama kwenye kiungo cha ukurasa unaoonyeshwa: kinapata `aria-current="page"` na mtindo wa rangi ya msisitizo. Kiweke kutoka kwenye njia (`current={@live_action == :start}`); kinafuata `patch` au `navigate` bila paneli kufungwa. Kufuata kiungo hufunga menyu.

### Viungo vinavyosogea

`hover` kwenye `navigation_menu_link` ni ya kiungo chenye kichwa na maandishi ndani ya paneli: `lift` hukiinua kidogo, na `nudge` husogeza mshale ambao ni ikoni yake ya mwisho. Kitovu cha kibodi hufanya vivyo hivyo.

## Marejeo ya API

### `<.navigation_menu>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | `id` ya menyu. Kila sehemu inaipokea kama `for` na kutengeneza `id` yake kutoka kwake. |
| `value` | `any` | `nil` | `value` ya kipengee chenye paneli iliyo wazi (neno au atomu). Seva ndiyo inayoimiliki; ikibadilisha, paneli hufunguka au hufungwa na hakuna tukio linalorudi. `nil`: zote zimefungwa. |
| `on_change` | `any` | `nil` | jina la tukio au `%JS{}`, linalotumwa mtumiaji akifungua au kufunga paneli: `%{"id" => id, "value" => value}`, na `value` ni `nil` kila kitu kikifungwa. |
| `target` | `any` | `nil` | `phx-target` ya `on_change`. |
| `label` | `string` | `nil` | jina la urambazaji kwa teknolojia saidizi (`aria-label`). Chaguo-msingi ni neno lililotafsiriwa la "Kuu". Toa jina kwa kila menyu iliyo kwenye ukurasa. |
| `viewport` | `boolean` | `false` | `false`: kila paneli ni kisanduku chake chini ya kichocheo chake, na inabaki mahali pake, kwa hiyo seva inaweza kuendelea kuisasisha. `true`: paneli hufunguka kwenye kisanduku kimoja cha pamoja kinachobadilisha ukubwa (chaguo-msingi la shadcn); angalia "Mahali panapofunguka". |
| `remount` | `any` | `nil` | kwa `viewport` tu. Kitu chochote kinachobadilika na kinachoonyeshwa kwenye paneli, kama njia ya sasa. Thamani mpya hupandisha menyu tena; ibadilishe menyu ikiwa imefungwa. `nil`: kamwe. |
| `open_on_hover` | `boolean` | `true` | kama kuacha kielekezi juu ya kichocheo kunafungua paneli yake. `false`: kubofya tu. |
| `delay` | `integer` | `nil` | milisekunde kielekezi kinazokaa juu ya kichocheo kabla paneli yake haijafunguka. Ya UI SDK yenyewe: 50. |
| `close_delay` | `integer` | `nil` | milisekunde kabla paneli haijafungwa kielekezi kinapoondoka. Ya UI SDK yenyewe: 50. |
| `class` | `any` | `nil` | madarasa ya ziada kwenye kipengele cha urambazaji (`relative flex …`). |
| `rest` | `global` | `—` | sifa nyingine kwenye kifuniko, ambacho ni `display: contents`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | `navigation_menu_list`, na hiari `navigation_menu_indicator`. |

### `<.navigation_menu_list>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `navigation_menu` ambayo sehemu hii ni yake. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | sehemu za `navigation_menu_item`. |

### `<.navigation_menu_item>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `navigation_menu` ambayo sehemu hii ni yake. |
| `value` (Inahitajika) | `any` | `—` | hutaja kipengee, kwa ajili ya `value` na `on_change` na kwa `id` za sehemu zake. Kichocheo na maudhui yake hushiriki. Kipengee ambacho ni kiungo tu kinahitaji pia. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | kichocheo na maudhui yake, au kiungo kimoja. |

### `<.navigation_menu_trigger>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `navigation_menu` ambayo sehemu hii ni yake. |
| `value` (Inahitajika) | `any` | `—` | `value` ya `navigation_menu_item` ambayo kichocheo hiki kinafungua. |
| `disabled` | `boolean` | `false` | kichocheo hakiwezi kufungua paneli yake. |
| `class` | `any` | `nil` | madarasa ya ziada kwenye kitufe cha kichocheo. |
| `rest` | `global` | `—` | sifa nyingine kwenye kitufe cha kichocheo. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maandishi ya kitufe. Kishale kinafuata. |

### `<.navigation_menu_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `navigation_menu` ambayo sehemu hii ni yake. |
| `value` (Inahitajika) | `any` | `—` | `value` ya `navigation_menu_item` ambayo paneli hii ni yake. |
| `side_offset` | `integer` | `6` | pikseli kati ya kichocheo na paneli (`mt-1.5` ya shadcn). Bila kisanduku cha pamoja tu: pengo la kisanduku cha pamoja pia ni px 6. |
| `class` | `any` | `nil` | madarasa yanayounganishwa na ya paneli; yako hushinda (`w-96`). |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | viungo, kwa kawaida ndani ya `ul`. |

### `<.navigation_menu_link>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `navigation_menu` ambayo sehemu hii ni yake. |
| `id` | `string` | `nil` | chaguo-msingi ni `"<for>-link-<kinakoelekea>"`. Toa `id` kwa kila kiungo cha ziada kinachoelekea mahali pamoja. |
| `current` | `boolean` | `false` | kama kiungo ni cha ukurasa unaoonyeshwa: `aria-current="page"` na mtindo wa rangi ya msisitizo. Seva ndiyo inayokimiliki. |
| `navigate` | `string` | `—` | kama kwenye `Phoenix.Component.link/1`. |
| `patch` | `string` | `—` | kama kwenye `Phoenix.Component.link/1`. |
| `href` | `string` | `—` | kama kwenye `Phoenix.Component.link/1`. |
| `hover` | `"none" \| "lift" \| "nudge"` | `"none"` | mwendo chini ya kielekezi: `none`, `lift` au `nudge`. |
| `close_on_select` | `boolean` | `nil` | kama kufuata kiungo kunafunga menyu. Ya UI SDK yenyewe: ndiyo. |
| `class` | `any` | `nil` | madarasa ya ziada kwenye `<a>`. Kiungo cha ngazi ya juu kinatoa `navigation_menu_trigger_style()`. |
| `rest` | `global` | `—` | sifa nyingine kwenye `<a>`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui ya kiungo. |

### `<.navigation_menu_indicator>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `for` (Inahitajika) | `string` | `—` | `id` ya `navigation_menu` ambayo sehemu hii ni yake. |
| `follow_hover` | `boolean` | `false` | hufuata kichocheo kilicho chini ya kielekezi. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

## Marejeo ya API (Go)

### `ui.NavigationMenu`

`NavigationMenu(p NavigationMenuProps)`

NavigationMenu is a row of site links grouped into panels that open from buttons.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Value` | `string` | Value is the open item's value, or empty when all panels are closed. |
| `OnChange` | `moja.JS` | OnChange runs when the user opens or closes a panel. |
| `Label` | `string` | jina la urambazaji kwa teknolojia saidizi (`aria-label`). Chaguo-msingi ni neno lililotafsiriwa la "Kuu". Toa jina kwa kila menyu iliyo kwenye ukurasa. |
| `Viewport` | `bool` | Viewport renders a single shared box under the bar that resizes between panels. |
| `Remount` | `[]any` | Remount remounts the menu when Viewport is true and any value changes. |
| `NoOpenOnHover` | `bool` | NoOpenOnHover disables opening panels on hover (press only). |
| `Delay` | `*int` | milisekunde kielekezi kinazokaa juu ya kichocheo kabla paneli yake haijafunguka. Ya UI SDK yenyewe: 50. |
| `CloseDelay` | `*int` | milisekunde kabla paneli haijafungwa kielekezi kinapoondoka. Ya UI SDK yenyewe: 50. |
| `Class` | `string` | madarasa ya ziada kwenye kipengele cha urambazaji (`relative flex …`). |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.NavigationMenuList`

`NavigationMenuList(p NavigationMenuListProps)`

NavigationMenuList holds the NavigationMenuItem parts.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `For` | `string` | `ID` ya kijenzi ambacho hiki ni sehemu yake. |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.NavigationMenuItem`

`NavigationMenuItem(p NavigationMenuItemProps)`

NavigationMenuItem wraps a trigger and its content, or a single top-level link.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `For` | `string` | `ID` ya kijenzi ambacho hiki ni sehemu yake. |
| `Value` | `string` |  |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.NavigationMenuTrigger`

`NavigationMenuTrigger(p NavigationMenuTriggerProps)`

NavigationMenuTrigger is the button in the bar that opens its NavigationMenuContent.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `For` | `string` | `ID` ya kijenzi ambacho hiki ni sehemu yake. |
| `Value` | `string` |  |
| `Disabled` | `bool` | kichocheo hakiwezi kufungua paneli yake. |
| `Class` | `string` | madarasa ya ziada kwenye kitufe cha kichocheo. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.NavigationMenuContent`

`NavigationMenuContent(p NavigationMenuContentProps)`

NavigationMenuContent is the panel of links opened from a trigger.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `For` | `string` | `ID` ya kijenzi ambacho hiki ni sehemu yake. |
| `Value` | `string` |  |
| `SideOffset` | `*int` | pikseli kati ya kichocheo na paneli (`mt-1.5` ya shadcn). Bila kisanduku cha pamoja tu: pengo la kisanduku cha pamoja pia ni px 6. |
| `Class` | `string` | madarasa yanayounganishwa na ya paneli; yako hushinda (`w-96`). |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.NavigationMenuLink`

`NavigationMenuLink(p NavigationMenuLinkProps)`

NavigationMenuLink is a link in a panel or at the top level of the bar.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `For` | `string` | `ID` ya kijenzi ambacho hiki ni sehemu yake. |
| `ID` | `string` | chaguo-msingi ni `"<for>-link-<kinakoelekea>"`. Toa `id` kwa kila kiungo cha ziada kinachoelekea mahali pamoja. |
| `Current` | `bool` | kama kiungo ni cha ukurasa unaoonyeshwa: `aria-current="page"` na mtindo wa rangi ya msisitizo. Seva ndiyo inayokimiliki. |
| `Href` | `string` | Kinakoelekeza. |
| `Patch` | `string` |  |
| `Hover` | `string` | mwendo chini ya kielekezi: `none`, `lift` au `nudge`. |
| `CloseOnSelect` | `bool` | kama kufuata kiungo kunafunga menyu. Ya UI SDK yenyewe: ndiyo. |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.NavigationMenuIndicator`

`NavigationMenuIndicator(p NavigationMenuIndicatorProps)`

NavigationMenuIndicator renders a small arrow under the open trigger.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `For` | `string` | `ID` ya kijenzi ambacho hiki ni sehemu yake. |
| `FollowHover` | `bool` | hufuata kichocheo kilicho chini ya kielekezi. |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.NavigationMenuTriggerStyle`

`NavigationMenuTriggerStyle() string`

NavigationMenuTriggerStyle returns the class string of a trigger, for a top-level NavigationMenuLink sitting in the bar next to triggers.

## Kibodi

Mtindo: Disclosure Navigation Menu

| Kitufe | Kitendo |
| --- | --- |
| `Tab` | Husogea kwenye vichocheo na viungo vya ngazi ya juu kwa mpangilio; kutoka kwenye kichocheo kilicho wazi, ndani ya paneli yake; kupita kiungo cha mwisho cha paneli, kwenye kipengee kinachofuata |
| `Shift + Tab` | Hurudi nyuma; kutoka kiungo cha kwanza cha paneli, kwenye kichocheo chake |
| `Enter`, `Space` | Kwenye kichocheo: hufungua au hufunga paneli yake na kuacha kitovu kwenye kichocheo |
| `ArrowRight`, `ArrowLeft` | Huhamishia kitovu kwenye kipengee cha ngazi ya juu kinachofuata au kilichotangulia. Hufuata `dir`: kwenye maandishi ya kulia-kwenda-kushoto `ArrowLeft` huenda kwenye kipengee kinachofuata |
| `ArrowDown` | Kwenye kichocheo: hufungua paneli yake na kuhamishia kitovu kwenye kiungo chake cha kwanza |
| `ArrowDown`, `ArrowUp` | Ndani ya paneli, husogea kati ya viungo vyake |
| `Home`, `End` | Huenda kwenye kipengee cha kwanza au cha mwisho cha ngazi ya juu, au kiungo cha kwanza au cha mwisho cha paneli |
| `Escape` | Hufunga paneli na kurudisha kitovu kwenye kichocheo chake |
