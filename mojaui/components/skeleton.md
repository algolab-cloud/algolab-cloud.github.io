# Skeleton

A pulsing placeholder that holds the place of content that is still loading.

```elixir
defmodule MyAppWeb.SkeletonCard do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Skeleton

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} aria-busy="true" class="flex items-center gap-4 p-6">
      <.skeleton class="size-12 shrink-0 rounded-full" />
      <div class="min-w-0 flex-1 space-y-2">
        <.skeleton class="h-4 w-full max-w-[250px]" />
        <.skeleton class="h-4 w-4/5 max-w-[200px]" />
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ skeletonCard() {
	<div id="example" aria-busy="true" class="flex items-center gap-4 p-6">
		@ui.Skeleton(ui.SkeletonProps{Class: "size-12 shrink-0 rounded-full"})
		<div class="min-w-0 flex-1 space-y-2">
			@ui.Skeleton(ui.SkeletonProps{Class: "h-4 w-full max-w-[250px]"})
			@ui.Skeleton(ui.SkeletonProps{Class: "h-4 w-4/5 max-w-[200px]"})
		</div>
	</div>
}
```

## Installation

```bash
mix moja_ui.add skeleton
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

Give a skeleton the size of what is coming.

```heex
<.skeleton class="h-4 w-48" />
<.skeleton class="size-10 rounded-full" />
```

## Accessibility

The shapes say nothing to a screen reader. Put `role="status"` and a label such as "Loading" on the area around them.

## Examples

### Avatar

A circle and two lines for a person still loading.

```elixir
defmodule MyAppWeb.SkeletonAvatar do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Skeleton

  @impl true
  def render(assigns) do
    ~H"""
    <div
      id={@id}
      class="flex items-center gap-4"
      role="status"
      aria-label="Loading"
    >
      <.skeleton class="size-10 rounded-full" />
      <div class="grid gap-2">
        <.skeleton class="h-4 w-48" />
        <.skeleton class="h-4 w-32" />
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ skeletonAvatar() {
	<div
		id="example"
		class="flex items-center gap-4"
		role="status"
		aria-label="Loading"
	>
		@ui.Skeleton(ui.SkeletonProps{Class: "size-10 rounded-full"})
		<div class="grid gap-2">
			@ui.Skeleton(ui.SkeletonProps{Class: "h-4 w-48"})
			@ui.Skeleton(ui.SkeletonProps{Class: "h-4 w-32"})
		</div>
	</div>
}
```

### Text

Lines of different lengths look like a paragraph.

```elixir
defmodule MyAppWeb.SkeletonText do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Skeleton

  @impl true
  def render(assigns) do
    ~H"""
    <div
      id={@id}
      class="grid w-full max-w-sm gap-2"
      role="status"
      aria-label="Loading"
    >
      <.skeleton class="h-5 w-1/2" />
      <.skeleton class="h-4 w-full" />
      <.skeleton class="h-4 w-full" />
      <.skeleton class="h-4 w-3/4" />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ skeletonText() {
	<div
		id="example"
		class="grid w-full max-w-sm gap-2"
		role="status"
		aria-label="Loading"
	>
		@ui.Skeleton(ui.SkeletonProps{Class: "h-5 w-1/2"})
		@ui.Skeleton(ui.SkeletonProps{Class: "h-4 w-full"})
		@ui.Skeleton(ui.SkeletonProps{Class: "h-4 w-full"})
		@ui.Skeleton(ui.SkeletonProps{Class: "h-4 w-3/4"})
	</div>
}
```

### Form

Labels, inputs and a button before the form arrives.

```elixir
defmodule MyAppWeb.SkeletonForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Skeleton

  @impl true
  def render(assigns) do
    ~H"""
    <div
      id={@id}
      class="grid w-full max-w-sm gap-6"
      role="status"
      aria-label="Loading"
    >
      <div :for={_ <- 1..2} class="grid gap-2">
        <.skeleton class="h-4 w-24" />
        <.skeleton class="h-9 w-full" />
      </div>
      <.skeleton class="h-9 w-24" />
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ skeletonForm() {
	<div
		id="example"
		class="grid w-full max-w-sm gap-6"
		role="status"
		aria-label="Loading"
	>
		for range 2 {
			<div class="grid gap-2">
				@ui.Skeleton(ui.SkeletonProps{Class: "h-4 w-24"})
				@ui.Skeleton(ui.SkeletonProps{Class: "h-9 w-full"})
			</div>
		}
		@ui.Skeleton(ui.SkeletonProps{Class: "h-9 w-24"})
	</div>
}
```

### Table

Rows and columns in the size of the real table, so nothing jumps.

```elixir
defmodule MyAppWeb.SkeletonTable do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Skeleton

  @impl true
  def render(assigns) do
    ~H"""
    <div
      id={@id}
      class="grid w-full max-w-md gap-3"
      role="status"
      aria-label="Loading"
    >
      <div :for={_ <- 1..5} class="grid grid-cols-[1fr_6rem_4rem] gap-4">
        <.skeleton class="h-4" />
        <.skeleton class="h-4" />
        <.skeleton class="h-4" />
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ skeletonTable() {
	<div
		id="example"
		class="grid w-full max-w-md gap-3"
		role="status"
		aria-label="Loading"
	>
		for range 5 {
			<div class="grid grid-cols-[1fr_6rem_4rem] gap-4">
				@ui.Skeleton(ui.SkeletonProps{Class: "h-4"})
				@ui.Skeleton(ui.SkeletonProps{Class: "h-4"})
				@ui.Skeleton(ui.SkeletonProps{Class: "h-4"})
			</div>
		}
	</div>
}
```

### In a card

Rows with a round picture and two lines.

```elixir
defmodule MyAppWeb.SkeletonList do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Skeleton

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex p-6">
      <.card class="w-full max-w-sm" aria-busy="true">
        <.card_header>
          <.skeleton class="h-4 w-1/2" />
          <.skeleton class="h-4 w-3/4" />
        </.card_header>
        <.card_content class="grid gap-3">
          <.skeleton class="h-10 w-full" />
          <.skeleton class="h-10 w-full" />
          <.skeleton class="h-10 w-full" />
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

templ skeletonList() {
	<div id="example" class="flex p-6">
		@ui.Card(ui.CardProps{Class: "w-full max-w-sm", Attrs: templ.Attributes{"aria-busy": "true"}}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.Skeleton(ui.SkeletonProps{Class: "h-4 w-1/2"})
				@ui.Skeleton(ui.SkeletonProps{Class: "h-4 w-3/4"})
			}
			@ui.CardContent(ui.PartProps{Class: "grid gap-3"}) {
				@ui.Skeleton(ui.SkeletonProps{Class: "h-10 w-full"})
				@ui.Skeleton(ui.SkeletonProps{Class: "h-10 w-full"})
				@ui.Skeleton(ui.SkeletonProps{Class: "h-10 w-full"})
			}
		}
	</div>
}
```

### A light that crosses

The wave and the still block, beside the usual pulse.

```elixir
defmodule MyAppWeb.SkeletonWave do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Skeleton

  @impl true
  def render(assigns) do
    ~H"""
    <div
      id={@id}
      class="grid w-full max-w-sm gap-6"
      role="status"
      aria-label="Loading"
    >
      <div :for={kind <- ~w(pulse wave none)} class="flex items-center gap-4">
        <.skeleton animation={kind} class="size-12 shrink-0 rounded-full" />
        <div class="grid flex-1 gap-2">
          <.skeleton animation={kind} class="h-4 w-full" />
          <.skeleton animation={kind} class="h-4 w-3/4" />
        </div>
      </div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ skeletonWave() {
	<div
		id="example"
		class="grid w-full max-w-sm gap-6"
		role="status"
		aria-label="Loading"
	>
		for _, kind := range []string{"pulse", "wave", "none"} {
			<div class="flex items-center gap-4">
				@ui.Skeleton(ui.SkeletonProps{Animation: kind, Class: "size-12 shrink-0 rounded-full"})
				<div class="grid flex-1 gap-2">
					@ui.Skeleton(ui.SkeletonProps{Animation: kind, Class: "h-4 w-full"})
					@ui.Skeleton(ui.SkeletonProps{Animation: kind, Class: "h-4 w-3/4"})
				</div>
			</div>
		}
	</div>
}
```

### Right to left

The shapes mirror the content they stand for.

```elixir
defmodule MyAppWeb.SkeletonRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Skeleton

  @impl true
  def render(assigns) do
    ~H"""
    <div
      id={@id}
      dir="rtl"
      lang="ar"
      class="flex items-center gap-4"
      role="status"
      aria-label="جارٍ التحميل"
    >
      <.skeleton class="size-10 rounded-full" />
      <div class="grid gap-2"><.skeleton class="h-4 w-48" /><.skeleton class="h-4 w-32" /></div>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ skeletonRTL() {
	<div
		id="example"
		dir="rtl"
		lang="ar"
		class="flex items-center gap-4"
		role="status"
		aria-label="جارٍ التحميل"
	>
		@ui.Skeleton(ui.SkeletonProps{Class: "size-10 rounded-full"})
		<div class="grid gap-2">
			@ui.Skeleton(ui.SkeletonProps{Class: "h-4 w-48"})
			@ui.Skeleton(ui.SkeletonProps{Class: "h-4 w-32"})
		</div>
	</div>
}
```

## About

Markup only, no JavaScript. It is an empty `div` with a size you give it, so
it can stand in for a line of text, an avatar or a whole card.

    <.skeleton class="h-4 w-48" />
    <.skeleton class="size-12 rounded-full" />
    <div aria-busy="true" class="space-y-2">
      <.skeleton class="h-4 w-full" />
      <.skeleton class="h-4 w-4/5" />
    </div>

It is `bg-accent` with `animate-pulse` and `rounded-md`; `animation="wave"` sends a
light across instead, and `none` keeps it still. Either movement stops under
`prefers-reduced-motion`, leaving the block still. A skeleton has no content, so
a screen reader reads nothing for it: put `aria-busy="true"` on the region that
is loading, and say so in words where the wait matters (see the `spinner`).

## API Reference

### `<.skeleton>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` | Gives it a size: `h-4 w-48`, `size-12 rounded-full`. |
| `animation` | `"pulse" \| "wave" \| "none"` | `"pulse"` | `pulse` fades in and out, `wave` sends a light across, `none` stays still. |
| `rest` | `global` | `—` |  |

## API Reference (Go)

### `ui.Skeleton`

`Skeleton(p SkeletonProps)`

Skeleton is a placeholder that holds the place of content still loading.

| Field | Type | Description |
| --- | --- | --- |
| `Animation` | `string` | pulse (default), wave or none. |
| `Class` | `string` | Gives it a size: `h-4 w-48`, `size-12 rounded-full`. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: none

No keys of its own. It is not focusable.
