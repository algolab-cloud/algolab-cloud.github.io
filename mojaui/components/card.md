# Card

A bordered surface with a header, title, description, action, content and footer.

```elixir
defmodule MyAppWeb.CardBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Card

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex p-6">
      <.card class="w-full max-w-sm">
        <.card_header>
          <.card_title>Balance</.card_title>
          <.card_description>
            Outstanding on the main account
          </.card_description>
        </.card_header>
        <.card_content>
          <p class="text-2xl font-semibold tabular-nums">{"TZS 1,240,000"}</p>
        </.card_content>
        <.card_footer class="gap-2">
          <.button>Pay now</.button>
          <.button variant="outline">Statement</.button>
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add card
```

## Usage

```heex
<.card>
  <.card_header>
    <.card_title>Balance</.card_title>
    <.card_description>Owed on the account</.card_description>
  </.card_header>
  <.card_content>TZS 1,240,000</.card_content>
</.card>
```

## Composition

```text
card
├─ card_header
│  ├─ card_title
│  ├─ card_description
│  └─ card_action
├─ card_content
└─ card_footer
```

Use only the parts you need.

## Accessibility

The title is a `div`. Where it is a heading of the page, add `role="heading"` and `aria-level`.

## Examples

### With an action

card_action sits at the end of the header.

```elixir
defmodule MyAppWeb.CardAction do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Card

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full justify-center p-6">
      <.card class="w-full max-w-sm">
        <.card_header class="border-b">
          <.card_title>Team members</.card_title>
          <.card_description>
            Three people can edit this account.
          </.card_description>
          <.card_action>
            <.button variant="link">Invite</.button>
          </.card_action>
        </.card_header>
        <.card_content class="grid gap-2 text-sm">
          <p>{"Amina Juma"}</p>
          <p>{"Baraka Mushi"}</p>
          <p>{"Neema Kileo"}</p>
        </.card_content>
        <.card_footer class="border-t">
          <p class="text-sm text-muted-foreground">
            Updated today
          </p>
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

### With a picture

A picture at the top of the card, edge to edge.

```elixir
defmodule MyAppWeb.CardImage do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Badge

  # A small landscape drawn here, so the example needs no network.
  defp scene do
    svg =
      ~s|<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 160 90">| <>
        ~s|<rect width="160" height="90" fill="hsl(205 40% 82%)"/>| <>
        ~s|<circle cx="122" cy="24" r="12" fill="hsl(45 80% 85%)"/>| <>
        ~s|<path d="M0 90 48 36l34 36 24-22 54 40z" fill="hsl(150 25% 38%)"/></svg>|

    "data:image/svg+xml," <> URI.encode(svg, &URI.char_unreserved?/1)
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-6">
      <.card class="w-full max-w-sm overflow-hidden pt-0">
        <img src={scene()} alt="" class="aspect-video w-full object-cover" />
        <.card_header>
          <.card_title>Field visit</.card_title>
          <.card_description>
            Saturday, 9:00, at the north site.
          </.card_description>
          <.card_action>
            <.badge variant="secondary">New</.badge>
          </.card_action>
        </.card_header>
        <.card_footer>
          <.button class="w-full">Join the visit</.button>
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

### Small card

Less space and a smaller title, for a page with many cards.

```elixir
defmodule MyAppWeb.CardSize do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Card

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full justify-center p-6">
      <.card size="sm" class="w-full max-w-xs">
        <.card_header>
          <.card_title>Small card</.card_title>
          <.card_description>
            The same parts, closer together.
          </.card_description>
        </.card_header>
        <.card_content class="text-sm">
          Use it where several cards share a row.
        </.card_content>
        <.card_footer>
          <.button variant="outline" size="sm" class="w-full">Open</.button>
        </.card_footer>
      </.card>
    </div>
    """
  end
end
```

### Spacing

One variable changes the space above, between and beside the parts.

```elixir
defmodule MyAppWeb.CardSpacing do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full justify-center p-6">
      <.card class="w-full max-w-xs [--card-spacing:0.75rem]">
        <.card_header>
          <.card_title>Compact card</.card_title>
          <.card_description>Less space, more rows.</.card_description>
        </.card_header>
        <.card_content class="grid gap-1 text-sm">
          <p class="flex justify-between">
            <span>Open calls</span><span class="tabular-nums">12</span>
          </p>
          <p class="flex justify-between">
            <span>Missed calls</span><span class="tabular-nums">3</span>
          </p>
        </.card_content>
      </.card>
    </div>
    """
  end
end
```

### Content only

A card with content alone.

```elixir
defmodule MyAppWeb.CardPlain do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap gap-4 p-6">
      <.card class="w-56">
        <.card_content>
          <p class="text-sm text-muted-foreground">Sales today</p>
          <p class="text-2xl font-semibold tabular-nums">128</p>
        </.card_content>
      </.card>
      <.card class="w-56">
        <.card_content>
          <p class="text-sm text-muted-foreground">Open invoices</p>
          <p class="text-2xl font-semibold tabular-nums">14</p>
        </.card_content>
      </.card>
    </div>
    """
  end
end
```

### Right to left

The header action moves to the left.

```elixir
defmodule MyAppWeb.CardRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="flex w-full justify-center p-6">
      <.card class="w-full max-w-sm">
        <.card_header>
          <.card_title>Balance</.card_title>
          <.card_description>Owed on the account</.card_description>
          <.card_action>
            <.button variant="link">Details</.button>
          </.card_action>
        </.card_header>
        <.card_content class="text-2xl font-semibold">{"TZS 1,240,000"}</.card_content>
      </.card>
    </div>
    """
  end
end
```

## About

Markup only, no JavaScript. Seven parts, as in shadcn/ui new-york v4:
`card/1`, `card_header/1`, `card_title/1`, `card_description/1`,
`card_action/1`, `card_content/1` and `card_footer/1`. Use the ones you need.

    <.card class="w-96">
      <.card_header>
        <.card_title>Balance</.card_title>
        <.card_description>Outstanding on the account</.card_description>
        <.card_action><.button variant="link">Details</.button></.card_action>
      </.card_header>
      <.card_content>TZS 1,240,000</.card_content>
      <.card_footer class="gap-2">
        <.button>Pay</.button>
        <.button variant="outline">Statement</.button>
      </.card_footer>
    </.card>

`card_action` sits at the end of the header, beside the title and the
description. A card is `rounded-xl` with a border and `shadow-sm`.

One variable, `--card-spacing`, is the space above, below, between and beside
the parts: 1.5rem, or 1rem with `size="sm"`. Set your own with
`class="[--card-spacing:1.25rem]"`. A part you add yourself lines up with
`px-(--card-spacing)`, and `-mx-(--card-spacing)` takes something inside a part
to the card's edges.

The title is a `div`, as in shadcn. Where a heading level matters to the page,
give it one: `<.card_title role="heading" aria-level="2">`.

## API Reference

### `<.card>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `size` | `"default" \| "sm"` | `"default"` | `sm`: less space and a smaller title, for a dense page. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.card_header>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.card_title>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.card_description>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.card_action>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.card_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.card_footer>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## Keyboard

Pattern: none

No keys of its own. It is not focusable.
