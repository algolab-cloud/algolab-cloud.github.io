# Badge

A small label in ten variants, which becomes a link with navigate, patch or href.

```elixir
defmodule MyAppWeb.BadgeVariants do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.badge>Default</.badge>
      <.badge variant="secondary">Secondary</.badge>
      <.badge variant="destructive">Destructive</.badge>
      <.badge variant="outline">Outline</.badge>
      <.badge variant="ghost">Ghost</.badge>
      <.badge variant="link">Link</.badge>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add badge
```

## Usage

```heex
<.badge variant="secondary">Draft</.badge>
```

With `navigate`, `patch` or `href` the badge is a link.

## Accessibility

Write the status in words. Colour and an icon help, but must not be the only sign.

## Badge or button

A badge labels something. For an action use `button`.

## Examples

### With an icon

An icon before the text.

```elixir
defmodule MyAppWeb.BadgeIcon do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.badge variant="secondary">
        <.icon name="circle-check" />Verified
      </.badge>
      <.badge variant="outline">
        <.icon name="info" />Typography
      </.badge>
      <.badge>Jogging</.badge>
      <.badge variant="destructive" class="tabular-nums">8</.badge>
    </div>
    """
  end
end
```

### With a spinner

For work that is still going on.

```elixir
defmodule MyAppWeb.BadgeWithSpinner do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Spinner

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-3 p-6">
      <.badge>
        <.spinner class="size-3" label="Syncing" />Syncing
      </.badge>
      <.badge variant="secondary">
        <.spinner class="size-3" label="Sending" />Sending
      </.badge>
      <.badge variant="outline">
        <.spinner class="size-3" label="Checking" />Checking
      </.badge>
    </div>
    """
  end
end
```

### As a link

A badge that goes somewhere is a real link.

```elixir
defmodule MyAppWeb.BadgeLink do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.badge navigate="/components/badge">Navigate</.badge>
      <.badge href="/docs/installation" variant="secondary">
        Plain link
      </.badge>
      <.badge href="/docs/installation" variant="outline">
        Outline link
      </.badge>
    </div>
    """
  end
end
```

### Status colours

A light tint with a coloured icon, for how a thing stands.

```elixir
defmodule MyAppWeb.BadgeCustomColors do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-3 p-6">
      <.badge variant="success">
        <.icon name="circle-check" />Paid
      </.badge>
      <.badge variant="warning">
        <.icon name="circle-alert" />Due soon
      </.badge>
      <.badge variant="info">
        <.icon name="info" />In review
      </.badge>
      <.badge variant="destructive-soft">
        <.icon name="triangle-alert" />Overdue
      </.badge>
    </div>
    """
  end
end
```

### With a dot

A dot in the colour of the status; the pulsing one is for something live.

```elixir
defmodule MyAppWeb.BadgeDot do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap gap-2">
      <.badge variant="success" dot="pulse">Online</.badge>
      <.badge variant="warning" dot="still">Waiting</.badge>
      <.badge variant="destructive-soft" dot="still">Offline</.badge>
      <.badge variant="outline" dot="still">Draft</.badge>
    </div>
    """
  end
end
```

### Movement under the pointer

A badge that is a link grows a little.

```elixir
defmodule MyAppWeb.BadgeHover do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.badge href="#all" variant="outline" hover="grow">All</.badge>
      <.badge href="#late" variant="destructive-soft" hover="grow">
        Late
      </.badge>
      <.badge href="#paid" variant="success" hover="grow">Paid</.badge>
    </div>
    """
  end
end
```

### Right to left

The icon leads from the right.

```elixir
defmodule MyAppWeb.BadgeRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="flex flex-wrap items-center gap-3 p-6">
      <.badge><.icon name="circle-check" />Verified</.badge>
      <.badge variant="secondary">Draft</.badge>
      <.badge variant="destructive">Overdue</.badge>
    </div>
    """
  end
end
```

## About

Markup only, no JavaScript. It renders a `<span>`, or a link when `navigate`,
`patch` or `href` is given, with the same classes. The variants are shadcn/ui
new-york v4's, with four soft ones for a status. Its corners are `rounded-sm` (6 px at the default `--radius`),
where shadcn's are fully round, so they follow the corners of your theme.

    <.badge>New</.badge>
    <.badge variant="secondary">Draft</.badge>
    <.badge variant="destructive">Overdue</.badge>
    <.badge variant="outline"><.icon name="circle-check" />Verified</.badge>
    <.badge navigate="/payments?filter=late">Late</.badge>

`success`, `warning`, `info` and `destructive-soft` are a light tint with a
coloured icon and text in the colour of the page, so it reads in both themes:

    <.badge variant="success"><.icon name="circle-check" />Paid</.badge>
    <.badge variant="warning">Due soon</.badge>

`hover="grow"` lets a badge that is a link grow a little under the pointer and with the
keyboard focus. A badge that is only a label is not pressed, so it raises there.

They name how a thing stands and not what it is: which of your states is a
`success` is for you to say. A badge that is a link is focusable and takes
the focus outline of the theme; an icon inside is `size-3`.

The text sits on a line as tall as the type (`text-xs`, 16 px), with no
clipping box tighter than that, so the tails of letters such as g, j, p, q and
y are never cut off.

## API Reference

### `<.badge>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `variant` | `"default" \| "secondary" \| "destructive" \| "outline" \| "ghost" \| "link" \| "success" \| "warning" \| "info" \| "destructive-soft"` | `"default"` | `success`, `warning`, `info` and `destructive-soft` are light tints for a status. |
| `dot` | `"none" \| "still" \| "pulse"` | `"none"` | A dot before the text, in the colour of the variant. `pulse` is for something live. |
| `hover` | `"none" \| "grow"` | `"none"` | `grow`: a badge that is a link grows a little under the pointer. |
| `navigate` | `string` | `nil` | Renders a link that navigates (a new LiveView). |
| `patch` | `string` | `nil` | Renders a link that patches the current LiveView. |
| `href` | `string` | `nil` | Renders a plain link. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the `span` or the link: `id`, `title`, `aria-*`, `phx-*`. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## Keyboard

Pattern: none

No keys of its own. A badge that is a link is reached with `Tab` and followed
