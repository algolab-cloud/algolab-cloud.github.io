# List State

The three states of a list without rows: nothing to show, failed to load with a retry, and loading.

```elixir
defmodule MyAppWeb.ListStateEmpty do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.ListState

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <.list_empty
        class="border"
        icon="phone"
        title="No calls yet"
        description="Calls to your number will show up here."
      >
        <:action>
          <.button variant="outline">Make a test call</.button>
        </:action>
      </.list_empty>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ listStateEmpty() {
	<div id="example" class="w-full p-6">
		@ui.ListEmpty(ui.ListEmptyProps{
			Class:       "border",
			Icon:        "phone",
			Title:       "No calls yet",
			Description: "Calls to your number will show up here.",
			Action:      listStateEmptyAction(),
		})
	</div>
}

templ listStateEmptyAction() {
	@ui.Button(ui.ButtonProps{Variant: "outline"}) {
		Make a test call
	}
}
```

## Installation

```bash
mix moja_ui.add list_state
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

Three states a list needs before it has rows: loading, empty and failed.

```heex
<.list_skeleton rows={3} />
<.list_empty title="No orders yet" description="New orders appear here." />
<.list_error on_retry="reload" />
```

## Choosing

Show `list_skeleton/1` while you wait, `list_empty/1` when the answer is nothing, and `list_error/1` when there is no answer.

## Examples

### Loading

Placeholder rows in the shape of the list while it loads.

```elixir
defmodule MyAppWeb.ListStateLoading do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ListState

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <.list_skeleton class="rounded-md border" />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ listStateLoading() {
	<div id="example" class="w-full p-6">
		@ui.ListSkeleton(ui.ListSkeletonProps{Class: "rounded-md border"})
	</div>
}
```

### Failed to load

A failed load with a button that asks the server again.

```elixir
defmodule MyAppWeb.ListStateError do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ListState

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, loading: false)}

  # "Try again" shows the skeleton. A real list would load its rows here.
  @impl true
  def handle_event("reload", _params, socket), do: {:noreply, assign(socket, :loading, true)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <div class="rounded-md border">
        <.list_skeleton :if={@loading} rows={3} />
        <.list_error :if={!@loading} on_retry="reload" target={@myself} />
      </div>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openListStateError() Example { return &listStateError{} }

type listStateError struct {
	loading bool
}

func (l *listStateError) handle(e *Event) {
	if e.Name == "reload" {
		l.loading = true
	}
}

templ (l *listStateError) view() {
	<div id="example" class="w-full p-6">
		<div class="rounded-md border">
			if l.loading {
				@ui.ListSkeleton(ui.ListSkeletonProps{Rows: 3})
			} else {
				@ui.ListError(ui.ListErrorProps{OnRetry: moja.Post("reload")})
			}
		</div>
	</div>
}
```

## About

Markup only, no JavaScript. A list is always in one of four states: its rows,
or one of these three. Render one of them in the place of the rows, never a
blank frame.

    <.list_skeleton :if={@loading} />
    <.list_error :if={@error} on_retry="reload" />
    <.list_empty :if={@calls == []} title="No calls yet" />

  * `list_empty` is an icon tile, a title, a line of text and an optional
    action, built from the parts of `empty`. Use it both for a list with
    nothing in it yet and for filters that match nothing, with a text that says
    which one it is.
  * `list_error` is a message with a "Try again" button that sends `on_retry`.
    It has `role="alert"`, so it is announced when it appears.
  * `list_skeleton` is `rows` placeholder rows with the hidden text "Loading".

They bring no border of their own: the list, the card or the table around them
has it. Every text has a translated default; pass your own through `dgettext`
to say what the list holds.

## API Reference

### `<.list_empty>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `icon` | `string` | `"inbox"` | The name of the `icon/1` in the tile. |
| `title` | `string` | `nil` | Defaults to the translated "Nothing here yet". |
| `description` | `string` | `nil` | The line under the title. |
| `size` | `"default" \| "sm"` | `"default"` | `sm` takes less room, for a list in a card or a column. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `action` |  | A button under the text, such as "Clear filters" or "Add the first". |

### `<.list_error>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `message` | `string` | `nil` | Defaults to the translated "Could not load. Check the connection and try again." |
| `on_retry` | `any` | `nil` | Event name or `%JS{}` of the "Try again" button. Without it there is no button. |
| `target` | `any` | `nil` | `phx-target` for `on_retry`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.list_skeleton>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `rows` | `integer` | `5` | How many placeholder rows. |
| `cols` | `integer` | `4` | Placeholder lines per row. A narrow screen shows two. |
| `label` | `string` | `nil` | The hidden text. Defaults to the translated "Loading". |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## API Reference (Go)

### `ui.ListEmpty`

`ListEmpty(p ListEmptyProps)`

ListEmpty renders an icon tile, a title, an optional description and an action.

| Field | Type | Description |
| --- | --- | --- |
| `Icon` | `string` | Icon is the name of the Icon in the tile. Defaults to "inbox". |
| `Title` | `string` | Defaults to the translated "Nothing here yet". |
| `Description` | `string` | The line under the title. |
| `Size` | `string` | default or sm. |
| `Action` | `templ.Component` | A button under the text, such as "Clear filters" or "Add the first". |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ListError`

`ListError(p ListErrorProps)`

ListError renders an alert message with an optional "Try again" button.

| Field | Type | Description |
| --- | --- | --- |
| `Message` | `string` | Defaults to the translated "Could not load. Check the connection and try again." |
| `OnRetry` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.ListSkeleton`

`ListSkeleton(p ListSkeletonProps)`

ListSkeleton renders placeholder rows with a screen-reader status label.

| Field | Type | Description |
| --- | --- | --- |
| `Rows` | `int` | Rows defaults to 5. |
| `Cols` | `int` | Cols defaults to 4. Narrow screens show two. |
| `Label` | `string` | The hidden text. Defaults to the translated "Loading". |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: none

No keys of its own. The "Try again" button and the action are ordinary buttons.
