# Badge

A small label in six variants, which becomes a link with navigate, patch or href.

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

The theme's success, warning and info colours through class.

```elixir
defmodule MyAppWeb.BadgeCustomColors do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-3 p-6">
      <.badge variant="outline" class="border-success/30 bg-success/10">
        <.icon name="circle-check" class="text-success" />Paid
      </.badge>
      <.badge variant="outline" class="border-warning/40 bg-warning/10">
        <.icon name="circle-alert" class="text-warning" />Due soon
      </.badge>
      <.badge variant="outline" class="border-info/30 bg-info/10">
        <.icon name="info" class="text-info" />In review
      </.badge>
      <.badge variant="outline" class="border-destructive/30 bg-destructive/10">
        <.icon name="triangle-alert" class="text-destructive" />Overdue
      </.badge>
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
new-york v4's. Its corners are `rounded-sm` (6 px at the default `--radius`),
where shadcn's are fully round, so they follow the corners of your theme.

    <.badge>New</.badge>
    <.badge variant="secondary">Draft</.badge>
    <.badge variant="destructive">Overdue</.badge>
    <.badge variant="outline"><.icon name="circle-check" />Verified</.badge>
    <.badge navigate="/payments?filter=late">Late</.badge>

The badge has no colours of its own for product states. A "paid" or "pending"
word is a plain `variant` with your text in it, so the library stays free of
any one product's vocabulary. A badge that is a link is focusable and takes
the focus outline of the theme; an icon inside is `size-3`.

The text sits on a line as tall as the type (`text-xs`, 16 px), with no
clipping box tighter than that, so the tails of letters such as g, j, p, q and
y are never cut off.

## API Reference

### `<.badge>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `variant` | `"default" \| "secondary" \| "destructive" \| "outline" \| "ghost" \| "link"` | `"default"` |  |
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
