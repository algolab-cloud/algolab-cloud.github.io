# Collapsible

A section that one trigger shows and hides, on a native details element.

```elixir
defmodule MyAppWeb.CollapsibleBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Collapsible
  import MyAppWeb.Components.UI.Button, only: [button_variants: 1]
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-sm flex-col gap-2 p-6">
      <h3 class="text-sm font-semibold">Starred repositories</h3>
      <div class="rounded-md border px-4 py-2 font-mono text-sm">{"acme/ui"}</div>
      <div class="rounded-md border px-4 py-2 font-mono text-sm">{"acme/docs"}</div>
      <.collapsible id="collapsible-basic" class="group flex flex-col gap-2">
        <.collapsible_trigger
          id="collapsible-basic-trigger"
          class={button_variants(variant: "ghost", size: "sm") <> " self-start"}
        >
          <span class="group-open:hidden">Show 3 more</span>
          <span class="hidden group-open:inline">Show less</span>
          <.icon name="chevrons-up-down" />
        </.collapsible_trigger>
        <.collapsible_content class="flex flex-col gap-2">
          <div class="rounded-md border px-4 py-2 font-mono text-sm">{"acme/billing"}</div>
          <div class="rounded-md border px-4 py-2 font-mono text-sm">{"acme/sms-gateway"}</div>
          <div class="rounded-md border px-4 py-2 font-mono text-sm">{"acme/dashboards"}</div>
        </.collapsible_content>
      </.collapsible>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ collapsibleBasic() {
	<div id="example" class="flex w-full max-w-sm flex-col gap-2 p-6">
		<h3 class="text-sm font-semibold">Starred repositories</h3>
		<div class="rounded-md border px-4 py-2 font-mono text-sm">acme/ui</div>
		<div class="rounded-md border px-4 py-2 font-mono text-sm">acme/docs</div>
		@ui.Collapsible(ui.CollapsibleProps{ID: "collapsible-basic", Class: "group flex flex-col gap-2"}) {
			@ui.CollapsibleTrigger(ui.CollapsibleTriggerProps{
				Class: collapsibleBtn("ghost", "sm", "self-start"),
				Attrs: templ.Attributes{"id": "collapsible-basic-trigger"},
			}) {
				<span class="group-open:hidden">Show 3 more</span>
				<span class="hidden group-open:inline">Show less</span>
				@ui.Icon(ui.IconProps{Name: "chevrons-up-down"})
			}
			@ui.CollapsibleContent(ui.PartProps{Class: "flex flex-col gap-2"}) {
				<div class="rounded-md border px-4 py-2 font-mono text-sm">acme/billing</div>
				<div class="rounded-md border px-4 py-2 font-mono text-sm">acme/sms-gateway</div>
				<div class="rounded-md border px-4 py-2 font-mono text-sm">acme/dashboards</div>
			}
		}
	</div>
}

func collapsibleBtn(variant, size, extra string) string {
	cls, _ := ui.ButtonClasses(variant, size)
	return cls + " " + extra
}
```

## Installation

```bash
mix moja_ui.add collapsible
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.collapsible id="more">
  <.collapsible_trigger>Show more</.collapsible_trigger>
  <.collapsible_content>The rest of it.</.collapsible_content>
</.collapsible>
```

With `on_open_change` the server owns `open`; spread `:let` onto the trigger.

## Composition

```text
collapsible
├─ collapsible_trigger
└─ collapsible_content
```

## Accessibility

The trigger reports whether it is open. Write text that makes sense in both states.

## Collapsible or accordion

Use `collapsible` for one section and `accordion` for a set of headed sections.

## Examples

### Settings panel

The everyday settings show; the rest wait behind a heading.

```elixir
defmodule MyAppWeb.CollapsibleSettings do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Collapsible
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Input

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm p-6">
      <.card>
        <.card_header>
          <.card_title>Call settings</.card_title>
        </.card_header>
        <.card_content class="grid gap-4">
          <.field
            :let={c}
            id="collapsible-settings-ring"
            name="ring"
            label="Ring for (seconds)"
          >
            <.input {c} type="number" value="20" />
          </.field>
          <.collapsible id="collapsible-settings" class="group grid gap-4">
            <.collapsible_trigger class="flex w-full items-center justify-between rounded-md text-sm font-medium">
              Advanced <.icon name="chevrons-up-down" />
            </.collapsible_trigger>
            <.collapsible_content class="grid gap-4">
              <.field
                :let={c}
                id="collapsible-settings-retry"
                name="retry"
                label="Retry after (minutes)"
              >
                <.input {c} type="number" value="5" />
              </.field>
              <.field
                :let={c}
                id="collapsible-settings-limit"
                name="limit"
                label="Calls at once"
              >
                <.input {c} type="number" value="3" />
              </.field>
            </.collapsible_content>
          </.collapsible>
        </.card_content>
      </.card>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ collapsibleSettings() {
	{{
		ring := ui.FieldProps{ID: "collapsible-settings-ring", Name: "ring", Label: "Ring for (seconds)"}
		retry := ui.FieldProps{ID: "collapsible-settings-retry", Name: "retry", Label: "Retry after (minutes)"}
		limit := ui.FieldProps{ID: "collapsible-settings-limit", Name: "limit", Label: "Calls at once"}
	}}
	<div id="example" class="w-full max-w-sm p-6">
		@ui.Card(ui.CardProps{}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					Call settings
				}
			}
			@ui.CardContent(ui.PartProps{Class: "grid gap-4"}) {
				@ui.Field(ring) {
					@ui.Input(ui.InputProps{Control: ui.Control{ID: ring.ID, Name: ring.Name, Value: "20"}, Type: "number"})
				}
				@ui.Collapsible(ui.CollapsibleProps{ID: "collapsible-settings", Class: "group grid gap-4"}) {
					@ui.CollapsibleTrigger(ui.CollapsibleTriggerProps{
						Class: "flex w-full items-center justify-between rounded-md text-sm font-medium",
					}) {
						Advanced
						@ui.Icon(ui.IconProps{Name: "chevrons-up-down"})
					}
					@ui.CollapsibleContent(ui.PartProps{Class: "grid gap-4"}) {
						@ui.Field(retry) {
							@ui.Input(ui.InputProps{Control: ui.Control{ID: retry.ID, Name: retry.Name, Value: "5"}, Type: "number"})
						}
						@ui.Field(limit) {
							@ui.Input(ui.InputProps{Control: ui.Control{ID: limit.ID, Name: limit.Name, Value: "3"}, Type: "number"})
						}
					}
				}
			}
		}
	</div>
}
```

### File tree

Folders that open one inside another.

```elixir
defmodule MyAppWeb.CollapsibleFileTree do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Collapsible
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs p-6">
      <.collapsible id="collapsible-tree-lib" open class="group">
        <.collapsible_trigger class="flex w-full items-center gap-2 rounded-md px-2 py-1 text-sm hover:bg-accent">
          <.icon
            name="chevron-right"
            class="transition-transform group-open:rotate-90 rtl:-scale-x-100"
          />{"lib"}
        </.collapsible_trigger>
        <.collapsible_content class="ms-4 border-s ps-2">
          <.collapsible id="collapsible-tree-web" class="group/web">
            <.collapsible_trigger class="flex w-full items-center gap-2 rounded-md px-2 py-1 text-sm hover:bg-accent">
              <.icon
                name="chevron-right"
                class="transition-transform group-open/web:rotate-90 rtl:-scale-x-100"
              />{"web"}
            </.collapsible_trigger>
            <.collapsible_content class="ms-4 border-s ps-2">
              <p class="flex items-center gap-2 px-2 py-1 text-sm">
                <.icon name="file-text" />{"router.ex"}
              </p>
            </.collapsible_content>
          </.collapsible>
          <p class="flex items-center gap-2 px-2 py-1 text-sm">
            <.icon name="file-text" />{"app.ex"}
          </p>
        </.collapsible_content>
      </.collapsible>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ collapsibleFileTree() {
	<div id="example" class="w-full max-w-xs p-6">
		@ui.Collapsible(ui.CollapsibleProps{ID: "collapsible-tree-lib", Open: true, Class: "group"}) {
			@ui.CollapsibleTrigger(ui.CollapsibleTriggerProps{
				Class: "flex w-full items-center gap-2 rounded-md px-2 py-1 text-sm hover:bg-accent",
			}) {
				@ui.Icon(ui.IconProps{
					Name:  "chevron-right",
					Class: "transition-transform group-open:rotate-90 rtl:-scale-x-100",
				})
				lib
			}
			@ui.CollapsibleContent(ui.PartProps{Class: "ms-4 border-s ps-2"}) {
				@ui.Collapsible(ui.CollapsibleProps{ID: "collapsible-tree-web", Class: "group/web"}) {
					@ui.CollapsibleTrigger(ui.CollapsibleTriggerProps{
						Class: "flex w-full items-center gap-2 rounded-md px-2 py-1 text-sm hover:bg-accent",
					}) {
						@ui.Icon(ui.IconProps{
							Name:  "chevron-right",
							Class: "transition-transform group-open/web:rotate-90 rtl:-scale-x-100",
						})
						web
					}
					@ui.CollapsibleContent(ui.PartProps{Class: "ms-4 border-s ps-2"}) {
						<p class="flex items-center gap-2 px-2 py-1 text-sm">
							@ui.Icon(ui.IconProps{Name: "file-text"})
							router.ex
						</p>
					}
				}
				<p class="flex items-center gap-2 px-2 py-1 text-sm">
					@ui.Icon(ui.IconProps{Name: "file-text"})
					app.ex
				</p>
			}
		}
	</div>
}
```

### Owned by the server

The server owns the open state.

```elixir
defmodule MyAppWeb.CollapsibleServerOwned do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Collapsible
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def mount(socket), do: {:ok, assign(socket, tick: 0, open: false, changes: 0)}

  def handle_event("open-change", %{"open" => open}, socket) do
    {:noreply, assign(socket, open: open == "true", changes: socket.assigns.changes + 1)}
  end

  def handle_event("server-open", _params, socket), do: {:noreply, assign(socket, :open, true)}
  def handle_event("server-close", _params, socket), do: {:noreply, assign(socket, :open, false)}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-sm flex-col items-start gap-3 p-6" data-tick={@tick}>
      <div class="flex flex-wrap gap-2">
        <.button
          id="collapsible-server-open"
          variant="outline"
          size="sm"
          phx-click="server-open"
          phx-target={@myself}
        >
          Open from the server
        </.button>
        <.button
          id="collapsible-server-close"
          variant="ghost"
          size="sm"
          phx-click="server-close"
          phx-target={@myself}
        >
          Close from the server
        </.button>
      </div>
      <p id="collapsible-server-state" class="text-sm text-muted-foreground">
        {if @open,
          do: "The server sees the section open.",
          else: "The server sees the section closed."}
      </p>
      <p id="collapsible-server-changes" class="text-sm text-muted-foreground">
        {gettext("Changes by the person: %{count}", count: @changes)}
      </p>
      <.collapsible
        :let={c}
        id="collapsible-server"
        open={@open}
        on_open_change="open-change"
        target={@myself}
        class="flex w-full flex-col gap-2"
      >
        <.collapsible_trigger
          {c}
          id="collapsible-server-trigger"
          label="Toggle details"
          class={button_variants(variant: "outline", size: "icon") <> " self-start"}
        >
          <.icon name="chevrons-up-down" />
        </.collapsible_trigger>
        <.collapsible_content class="rounded-md border px-4 py-3 text-sm">
          {gettext("Server updates: %{count}", count: @tick)}
        </.collapsible_content>
      </.collapsible>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openCollapsibleServerOwned() Example { return &collapsibleServerOwned{} }

type collapsibleServerOwned struct {
	count   int
	open    bool
	changes int
}

func (c *collapsibleServerOwned) tick(n int) { c.count = n }

func (c *collapsibleServerOwned) handle(e *Event) {
	switch e.Name {
	case "open-change":
		c.open = e.get("open") == "true"
		c.changes++
	case "server-open":
		c.open = true
	case "server-close":
		c.open = false
	}
}

templ (c *collapsibleServerOwned) view() {
	<div id="example" class="flex w-full max-w-sm flex-col items-start gap-3 p-6" data-tick={ strconv.Itoa(c.count) }>
		<div class="flex flex-wrap gap-2">
			@ui.Button(ui.ButtonProps{
				ID:      "collapsible-server-open",
				Variant: "outline",
				Size:    "sm",
				Attrs:   moja.OnClick(moja.Post("server-open")),
			}) {
				Open from the server
			}
			@ui.Button(ui.ButtonProps{
				ID:      "collapsible-server-close",
				Variant: "ghost",
				Size:    "sm",
				Attrs:   moja.OnClick(moja.Post("server-close")),
			}) {
				Close from the server
			}
		</div>
		<p id="collapsible-server-state" class="text-sm text-muted-foreground">
			if c.open {
				The server sees the section open.
			} else {
				The server sees the section closed.
			}
		</p>
		<p id="collapsible-server-changes" class="text-sm text-muted-foreground">
			{ fmt.Sprintf("Changes by the person: %v", c.changes) }
		</p>
		@ui.Collapsible(ui.CollapsibleProps{
			ID:           "collapsible-server",
			Open:         c.open,
			OnOpenChange: moja.Post("open-change"),
			Class:        "flex w-full flex-col gap-2",
		}) {
			@ui.CollapsibleTrigger(ui.CollapsibleTriggerProps{
				For:          "collapsible-server",
				Open:         c.open,
				OnOpenChange: moja.Post("open-change"),
				Label:        "Toggle details",
				Class:        collapsibleBtn("outline", "icon", "self-start"),
				Attrs:        templ.Attributes{"id": "collapsible-server-trigger"},
			}) {
				@ui.Icon(ui.IconProps{Name: "chevrons-up-down"})
			}
			@ui.CollapsibleContent(ui.PartProps{Class: "rounded-md border px-4 py-3 text-sm"}) {
				{ fmt.Sprintf("Server updates: %v", c.count) }
			}
		}
	</div>
}

func collapsibleBtn(variant, size, extra string) string {
	cls, _ := ui.ButtonClasses(variant, size)
	return cls + " " + extra
}
```

### Open across server updates

Stays open while the server updates the page.

```elixir
defmodule MyAppWeb.CollapsibleTick do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Collapsible
  import MyAppWeb.Components.UI.Button, only: [button_variants: 1]
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6" data-tick={@tick}>
      <.collapsible id="collapsible-tick" class="flex w-full max-w-sm flex-col gap-2">
        <.collapsible_trigger
          id="collapsible-tick-trigger"
          label="Toggle details"
          class={button_variants(variant: "outline", size: "icon") <> " self-start"}
        >
          <.icon name="chevrons-up-down" />
        </.collapsible_trigger>
        <.collapsible_content class="rounded-md border px-4 py-3 text-sm">
          <p id="collapsible-tick-count">
            {gettext("Server updates: %{count}", count: @tick)}
          </p>
        </.collapsible_content>
      </.collapsible>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openCollapsibleTick() Example { return &collapsibleTick{} }

type collapsibleTick struct{ count int }

func (c *collapsibleTick) tick(n int) { c.count = n }

templ (c *collapsibleTick) view() {
	<div id="example" class="p-6" data-tick={ strconv.Itoa(c.count) }>
		@ui.Collapsible(ui.CollapsibleProps{
			ID:    "collapsible-tick",
			Class: "flex w-full max-w-sm flex-col gap-2",
		}) {
			@ui.CollapsibleTrigger(ui.CollapsibleTriggerProps{
				Label: "Toggle details",
				Class: collapsibleBtn("outline", "icon", "self-start"),
				Attrs: templ.Attributes{"id": "collapsible-tick-trigger"},
			}) {
				@ui.Icon(ui.IconProps{Name: "chevrons-up-down"})
			}
			@ui.CollapsibleContent(ui.PartProps{Class: "rounded-md border px-4 py-3 text-sm"}) {
				<p id="collapsible-tick-count">
					{ fmt.Sprintf("Server updates: %v", c.count) }
				</p>
			}
		}
	</div>
}

func collapsibleBtn(variant, size, extra string) string {
	cls, _ := ui.ButtonClasses(variant, size)
	return cls + " " + extra
}
```

### Right to left

The heading reads from the right.

```elixir
defmodule MyAppWeb.CollapsibleRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Collapsible
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-sm p-6">
      <.collapsible id="collapsible-rtl">
        <.collapsible_trigger class="flex w-full items-center justify-between rounded-md border px-3 py-2 text-sm font-medium">
          Order details <.icon name="chevrons-up-down" />
        </.collapsible_trigger>
        <.collapsible_content class="mt-2 rounded-md border px-3 py-2 text-sm">
          Two items, delivered on Friday.
        </.collapsible_content>
      </.collapsible>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ collapsibleRTL() {
	<div id="example" dir="rtl" class="w-full max-w-sm p-6">
		@ui.Collapsible(ui.CollapsibleProps{ID: "collapsible-rtl"}) {
			@ui.CollapsibleTrigger(ui.CollapsibleTriggerProps{
				Class: "flex w-full items-center justify-between rounded-md border px-3 py-2 text-sm font-medium",
			}) {
				Order details
				@ui.Icon(ui.IconProps{Name: "chevrons-up-down"})
			}
			@ui.CollapsibleContent(ui.PartProps{Class: "mt-2 rounded-md border px-3 py-2 text-sm"}) {
				Two items, delivered on Friday.
			}
		}
	</div>
}
```

## About

Markup only, no JavaScript. It is a native `<details>`: the trigger is its
`<summary>`, so the browser opens and closes it, and Enter and Space work with
no code of ours.

    <.collapsible id="more">
      <.collapsible_trigger class={button_variants(variant: "ghost", size: "sm")}>
        Show more
      </.collapsible_trigger>
      <.collapsible_content>The rest of the list</.collapsible_content>
    </.collapsible>

A `<summary>` must be the first child of its `<details>`, so the trigger is a
`<summary>` that you style (`button_variants/1` gives the classes of a button),
not a button inside one. With only an icon in it, give the trigger a `label`.

### Who owns the open state

Without `on_open_change` the browser owns it. `open` is only the starting
state, and LiveView leaves the element's `open` attribute alone in later
patches (`phx-mounted={JS.ignore_attributes("open")}`), so a section a person
opened stays open while the server updates what is inside it.

With `on_open_change` the server owns it. A click on the trigger pushes the
event with `%{"id" => id, "open" => "true" | "false"}` (the new state, as a
string), and your handler assigns `open`, which the next render shows. The
trigger needs the same event, so spread the root's `:let` map onto it:

    <.collapsible :let={c} id="more" open={@open} on_open_change="toggle_more">
      <.collapsible_trigger {c}>Show more</.collapsible_trigger>
      <.collapsible_content>…</.collapsible_content>
    </.collapsible>

A server-owned section that a patch reaches in the instant between the click
and your handler's answer can flicker once.

## API Reference

### `<.collapsible>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | Required with `on_open_change`, which sends it back as `id`. |
| `open` | `boolean` | `false` | The open state: the starting state, or the server's state with `on_open_change`. |
| `on_open_change` | `any` | `nil` | Event name or `%JS{}`; the server then owns `open`. Receives `%{"id" => id, "open" => "true" \| "false"}`, the state the click asks for. |
| `target` | `any` | `nil` | `phx-target` for `on_open_change`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | A `collapsible_trigger` and a `collapsible_content`. `:let` gives `%{for:, open:, on_open_change:, target:}`: spread it on the trigger. |

### `<.collapsible_trigger>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | The accessible name (`aria-label`). Required when the trigger holds only an icon. |
| `for` | `string` | `nil` | The root's id, from the root's `:let`. |
| `open` | `boolean` | `false` | The server's open state, from the root's `:let`. |
| `on_open_change` | `any` | `nil` | From the root's `:let`. |
| `target` | `any` | `nil` | From the root's `:let`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.collapsible_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## API Reference (Go)

### `ui.Collapsible`

`Collapsible(p CollapsibleProps)`

Collapsible is a section that one trigger shows and hides.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Open` | `bool` |  |
| `OnOpenChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.CollapsibleTrigger`

`CollapsibleTrigger(p CollapsibleTriggerProps)`

CollapsibleTrigger is the summary element of a Collapsible.

| Field | Type | Description |
| --- | --- | --- |
| `Label` | `string` | Label is the accessible name (aria-label), required when showing only an icon. |
| `For` | `string` | The `ID` of the component that this is a part of. |
| `Open` | `bool` |  |
| `OnOpenChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.CollapsibleContent`

`CollapsibleContent(p PartProps)`

CollapsibleContent is the body shown when the Collapsible is open.

| Field | Type | Description |
| --- | --- | --- |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: Disclosure (Show/Hide)

| Key | Action |
| --- | --- |
| `Enter`, `Space` | Opens or closes the section the focused trigger controls |
| `Tab`, `Shift+Tab` | Moves focus to the next or the previous focusable element |
