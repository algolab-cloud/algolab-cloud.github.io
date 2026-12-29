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

## Installation

```bash
mix moja_ui.add skeleton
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

## Keyboard

Pattern: none

No keys of its own. It is not focusable.
