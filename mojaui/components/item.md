# Item

A flexible row with media, a title, a description and actions, which can be a link.

```elixir
defmodule MyAppWeb.ItemList do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Item
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-lg p-6">
      <.item_group role="list">
        <div role="listitem">
          <.item>
            <.item_media variant="icon"><.icon name="bell" /></.item_media>
            <.item_content>
              <.item_title>Notifications</.item_title>
              <.item_description>
                Choose what we tell you about, and how.
              </.item_description>
            </.item_content>
            <.item_actions>
              <.button size="sm" variant="outline">Manage</.button>
            </.item_actions>
          </.item>
        </div>
        <.item_separator />
        <div role="listitem">
          <.item>
            <.item_media variant="icon"><.icon name="mail" /></.item_media>
            <.item_content>
              <.item_title>Email digest</.item_title>
              <.item_description>
                One summary each Monday.
              </.item_description>
            </.item_content>
            <.item_actions>
              <.button size="sm" variant="outline">Manage</.button>
            </.item_actions>
          </.item>
        </div>
      </.item_group>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add item
```

## Usage

`item/1` lays out one row: media, content and actions. Give it `navigate`, `patch` or `href` to make the whole row a link.

```heex
<.item variant="outline">
  <.item_content>
    <.item_title>Notifications</.item_title>
    <.item_description>Choose what we tell you about.</.item_description>
  </.item_content>
  <.item_actions>Manage</.item_actions>
</.item>
```

## Composition

```text
item_group
├── item
│   ├── item_header
│   ├── item_media
│   ├── item_content
│   │   ├── item_title
│   │   └── item_description
│   ├── item_actions
│   └── item_footer
└── item_separator
```

## Item or field

Use `item/1` to show something. Use `field/1` when the row holds a form control with a label and an error.

## Examples

### Variants and sizes

A bordered or filled row that stands on its own.

```elixir
defmodule MyAppWeb.ItemOutline do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Item
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-lg flex-col gap-4 p-6">
      <.item variant="outline">
        <.item_content>
          <.item_title>Outline</.item_title>
          <.item_description>A border, no fill.</.item_description>
        </.item_content>
        <.item_actions>
          <.button size="sm">Open</.button>
        </.item_actions>
      </.item>
      <.item variant="muted">
        <.item_content>
          <.item_title>Muted</.item_title>
          <.item_description>A soft fill.</.item_description>
        </.item_content>
        <.item_actions>
          <.button size="sm" variant="outline">Open</.button>
        </.item_actions>
      </.item>
      <.item variant="outline" size="sm">
        <.item_media><.icon name="circle-check" class="text-success" /></.item_media>
        <.item_content>
          <.item_title>Small, with an icon</.item_title>
        </.item_content>
      </.item>
    </div>
    """
  end
end
```

### Variants

Default, outline and muted.

```elixir
defmodule MyAppWeb.ItemVariants do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Item

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-md gap-4">
      <.item
        :for={
          {variant, name, note} <- [
            {"default", "Default",
             "No border, for lists inside a card."},
            {"outline", "Outline",
             "A border to set one row apart."},
            {"muted", "Muted",
             "A quiet fill for secondary content."}
          ]
        }
        variant={variant}
      >
        <.item_content>
          <.item_title>{name}</.item_title>
          <.item_description>{note}</.item_description>
        </.item_content>
      </.item>
    </div>
    """
  end
end
```

### Size

The small size for dense lists.

```elixir
defmodule MyAppWeb.ItemSizes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Item

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-md gap-4">
      <.item variant="outline">
        <.item_media><.icon name="circle-check" /></.item_media>
        <.item_content>
          <.item_title>Payment received</.item_title>
        </.item_content>
      </.item>
      <.item variant="outline" size="sm">
        <.item_media><.icon name="circle-check" /></.item_media>
        <.item_content>
          <.item_title>Payment received, small</.item_title>
        </.item_content>
      </.item>
    </div>
    """
  end
end
```

### Icon

An icon in a small box before the text.

```elixir
defmodule MyAppWeb.ItemIcon do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Item

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.item variant="outline">
        <.item_media variant="icon"><.icon name="triangle-alert" /></.item_media>
        <.item_content>
          <.item_title>New sign-in to your account</.item_title>
          <.item_description>
            From a browser we have not seen before.
          </.item_description>
        </.item_content>
        <.item_actions>
          <.button size="sm" variant="outline">Review</.button>
        </.item_actions>
      </.item>
    </div>
    """
  end
end
```

### Avatar

Initials or a picture for a person or a team.

```elixir
defmodule MyAppWeb.ItemAvatar do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Avatar
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Item

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-md gap-4">
      <.item variant="outline">
        <.item_media>
          <.avatar>
            <.avatar_fallback>{"FD"}</.avatar_fallback>
          </.avatar>
        </.item_media>
        <.item_content>
          <.item_title>Front desk</.item_title>
          <.item_description>
            Answering calls until 18:00.
          </.item_description>
        </.item_content>
        <.item_actions>
          <.button size="icon-sm" variant="ghost" label="Add a person"><.icon name="plus" /></.button>
        </.item_actions>
      </.item>
      <.item variant="outline">
        <.item_media>
          <.avatar_group>
            <.avatar>
              <.avatar_fallback>{"SA"}</.avatar_fallback>
            </.avatar>
            <.avatar>
              <.avatar_fallback>{"DL"}</.avatar_fallback>
            </.avatar>
            <.avatar>
              <.avatar_fallback>{"AC"}</.avatar_fallback>
            </.avatar>
          </.avatar_group>
        </.item_media>
        <.item_content>
          <.item_title>Three teams</.item_title>
          <.item_description>
            Sales, delivery and accounts.
          </.item_description>
        </.item_content>
      </.item>
    </div>
    """
  end
end
```

### Image

A square picture, for a product or a file preview.

```elixir
defmodule MyAppWeb.ItemImage do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Item

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:art, fn ->
       "data:image/svg+xml," <>
         URI.encode(
           ~s(<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 40 40"><rect width="40" height="40" fill="slategray"/><circle cx="14" cy="14" r="6" fill="gainsboro"/><path d="M0 40l16-16 8 8 6-6 10 10v4z" fill="lightsteelblue"/></svg>)
         )
     end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.item_group role="list">
        <div
          :for={
            {name, note, price} <- [
              {"Ceramic mug", "In stock: 24",
               "TZS 12,000"},
              {"Cotton tote", "In stock: 8", "TZS 18,500"}
            ]
          }
          role="listitem"
        >
          <.item>
            <.item_media variant="image"><img src={@art} alt="" /></.item_media>
            <.item_content>
              <.item_title>{name}</.item_title>
              <.item_description>{note}</.item_description>
            </.item_content>
            <.item_content>
              <.item_description>{price}</.item_description>
            </.item_content>
          </.item>
        </div>
      </.item_group>
    </div>
    """
  end
end
```

### Group

Several items with separators read as one list.

```elixir
defmodule MyAppWeb.ItemGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Avatar
  import MyAppWeb.Components.UI.Item

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.item_group role="list">
        <div
          :for={
            {mark, name, note, last} <- [
              {"SA", "Sales", "4 people online", false},
              {"DL", "Delivery", "2 people online",
               false},
              {"AC", "Accounts", "Nobody online", true}
            ]
          }
          role="listitem"
        >
          <.item>
            <.item_media>
              <.avatar>
                <.avatar_fallback>{mark}</.avatar_fallback>
              </.avatar>
            </.item_media>
            <.item_content>
              <.item_title>{name}</.item_title>
              <.item_description>{note}</.item_description>
            </.item_content>
          </.item>
          <.item_separator :if={!last} />
        </div>
      </.item_group>
    </div>
    """
  end
end
```

### Header and footer

A full-width row above or below the main content.

```elixir
defmodule MyAppWeb.ItemHeader do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Item

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-md gap-4 sm:grid-cols-2">
      <.item
        :for={
          {name, state, note} <- [
            {"Morning round", "On the way",
             "6 stops, 2 left"},
            {"Evening round", "Planned",
             "4 stops"}
          ]
        }
        variant="outline"
      >
        <.item_header>
          <.badge variant="secondary">{state}</.badge>
        </.item_header>
        <.item_content>
          <.item_title>{name}</.item_title>
        </.item_content>
        <.item_footer><span class="text-sm text-muted-foreground">{note}</span></.item_footer>
      </.item>
    </div>
    """
  end
end
```

### Links

A whole row can be a link.

```elixir
defmodule MyAppWeb.ItemLinks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Item
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-lg flex-col gap-4 p-6">
      <.item variant="outline" href="#plain">
        <.item_content>
          <.item_title>A plain link</.item_title>
          <.item_description>The whole row is the link.</.item_description>
        </.item_content>
        <.item_actions>
          <.icon name="chevron-right" class="rtl:-scale-x-100" />
        </.item_actions>
      </.item>
      <.item variant="outline" navigate="/components/item">
        <.item_content>
          <.item_title>Another link</.item_title>
          <.item_description>It dims on hover.</.item_description>
        </.item_content>
        <.item_actions>
          <.icon name="chevron-right" class="rtl:-scale-x-100" />
        </.item_actions>
      </.item>
    </div>
    """
  end
end
```

### Dropdown

A menu in the actions of a row.

```elixir
defmodule MyAppWeb.ItemDropdown do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Item

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.item variant="outline">
        <.item_content>
          <.item_title>Invoice 1042</.item_title>
          <.item_description>Due on Friday.</.item_description>
        </.item_content>
        <.item_actions>
          <.dropdown_menu id={"#{@id}-menu"}>
            <.dropdown_menu_trigger>
              <button
                type="button"
                aria-label="Invoice actions"
                class="inline-flex size-8 items-center justify-center rounded-md hover:bg-accent"
              >
                <.icon name="ellipsis" />
              </button>
            </.dropdown_menu_trigger>
            <.dropdown_menu_content align="end">
              <.dropdown_menu_item>Send a reminder</.dropdown_menu_item>
              <.dropdown_menu_item>Download</.dropdown_menu_item>
              <.dropdown_menu_separator />
              <.dropdown_menu_item variant="destructive">
                Cancel invoice
              </.dropdown_menu_item>
            </.dropdown_menu_content>
          </.dropdown_menu>
        </.item_actions>
      </.item>
    </div>
    """
  end
end
```

### Movement under the pointer

The first row goes up a little. In the second, the arrow moves and the icon turns.

```elixir
defmodule MyAppWeb.ItemHover do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Item
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.IconTile

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-lg flex-col gap-4 p-6">
      <.item variant="outline" href="#lift" hover="lift">
        <.item_content>
          <.item_title>A plain link</.item_title>
          <.item_description>The whole row is the link.</.item_description>
        </.item_content>
      </.item>
      <.item variant="outline" href="#nudge" hover="nudge">
        <.item_media>
          <.icon_tile hover="tilt"><.icon name="bell" /></.icon_tile>
        </.item_media>
        <.item_content>
          <.item_title>Another link</.item_title>
          <.item_description>The whole row is the link.</.item_description>
        </.item_content>
        <.item_actions>
          <.icon name="chevron-right" class="rtl:-scale-x-100" />
        </.item_actions>
      </.item>
    </div>
    """
  end
end
```

### Right to left

Media starts at the right and actions end at the left.

```elixir
defmodule MyAppWeb.ItemRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Item

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="w-full max-w-md">
      <.item variant="outline">
        <.item_media variant="icon"><.icon name="bell" /></.item_media>
        <.item_content>
          <.item_title>{"التنبيهات"}</.item_title>
          <.item_description>{"اختر ما نخبرك به."}</.item_description>
        </.item_content>
        <.item_actions><.button size="sm" variant="outline">{"إدارة"}</.button></.item_actions>
      </.item>
    </div>
    """
  end
end
```

## About

Markup only, no JavaScript. shadcn/ui new-york v4's `item` and its parts. An
item is a flexible row with an optional media tile, a title and description,
and actions at the end.

    <.item_group>
      <.item variant="outline">
        <.item_media variant="icon"><.icon name="bell" /></.item_media>
        <.item_content>
          <.item_title>Notifications</.item_title>
          <.item_description>Choose what we tell you about.</.item_description>
        </.item_content>
        <.item_actions><.button size="sm" variant="outline">Open</.button></.item_actions>
      </.item>
      <.item_separator />
      <.item navigate="/billing">…</.item>
    </.item_group>

### Links

`navigate`, `patch` or `href` makes the whole item a link, as on
`Phoenix.Component.link/1`: the same classes on an `<a>`, which dims on hover
(`hover:bg-accent/50`). A link item should not hold another link or a button.
shadcn does this with `asChild`.

`hover="lift"` raises the row a little, and `hover="nudge"` moves the arrow at its end:

    <.item navigate="/billing" hover="nudge">
      <.item_content>…</.item_content>
      <.item_actions><.icon name="chevron-right" class="rtl:-scale-x-100" /></.item_actions>
    </.item>

### Lists

`item_group` is a plain container. shadcn gives it `role="list"`, but a list
may contain only `listitem`s, and an item is a `div` or a link, which axe
reports as a broken list. To announce a list, put `role="list"` on the group
and wrap every item in an element with `role="listitem"` (do not put the role
on a link item: it would replace the link).

## API Reference

### `<.item>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `variant` | `"default" \| "outline" \| "muted"` | `"default"` |  |
| `size` | `"default" \| "sm"` | `"default"` | `default` is `p-4`; `sm` is `px-4 py-3`. |
| `hover` | `"none" \| "lift" \| "nudge"` | `"none"` | Movement under the pointer: the row goes up a little, or the arrow at its end moves. |
| `navigate` | `string` | `nil` | Makes the item a link that navigates (a new LiveView). |
| `patch` | `string` | `nil` | Makes the item a link that patches the current LiveView. |
| `href` | `string` | `nil` | Makes the item a plain link. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the item or the link: `id`, `phx-click`, `aria-*`, `target`. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.item_media>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `variant` | `"default" \| "icon" \| "image"` | `"default"` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | An icon or an `img`. |

### `<.item_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | An `item_title` and an `item_description`. |

### `<.item_title>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.item_description>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.item_actions>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | Buttons or links at the end of the row. |

### `<.item_header>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.item_footer>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.item_group>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The items and separators. |

### `<.item_separator>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## Keyboard

Pattern: none

No keys of its own. A plain item is not focusable; a link item is a link, and
