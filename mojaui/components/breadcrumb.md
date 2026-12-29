# Breadcrumb

The path to the current page: links, separators, an ellipsis for hidden levels and the current page.

```elixir
defmodule MyAppWeb.BreadcrumbBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Breadcrumb

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.breadcrumb>
        <.breadcrumb_list>
          <.breadcrumb_item>
            <.breadcrumb_link href="#">Home</.breadcrumb_link>
          </.breadcrumb_item>
          <.breadcrumb_separator />
          <.breadcrumb_item>
            <.breadcrumb_link href="#">Components</.breadcrumb_link>
          </.breadcrumb_item>
          <.breadcrumb_separator />
          <.breadcrumb_item>
            <.breadcrumb_page>Breadcrumb</.breadcrumb_page>
          </.breadcrumb_item>
        </.breadcrumb_list>
      </.breadcrumb>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add breadcrumb
```

## Usage

```heex
<.breadcrumb>
  <.breadcrumb_list>
    <.breadcrumb_item><.breadcrumb_link navigate="/">Home</.breadcrumb_link></.breadcrumb_item>
    <.breadcrumb_separator />
    <.breadcrumb_item><.breadcrumb_page>Settings</.breadcrumb_page></.breadcrumb_item>
  </.breadcrumb_list>
</.breadcrumb>
```

## Composition

```text
breadcrumb
└─ breadcrumb_list
   ├─ breadcrumb_item
   │  └─ breadcrumb_link | breadcrumb_page | breadcrumb_ellipsis
   └─ breadcrumb_separator
```

## Accessibility

The `<nav>` is named "Breadcrumb" and the current page carries `aria-current="page"`. Separators are hidden from screen readers.

## Examples

### Custom separator

Any content can separate the levels.

```elixir
defmodule MyAppWeb.BreadcrumbSeparator do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Breadcrumb
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.breadcrumb>
        <.breadcrumb_list>
          <.breadcrumb_item>
            <.breadcrumb_link href="#">Home</.breadcrumb_link>
          </.breadcrumb_item>
          <.breadcrumb_separator>
            <.icon name="slash" class="rtl:-scale-x-100" />
          </.breadcrumb_separator>
          <.breadcrumb_item>
            <.breadcrumb_link href="#">Components</.breadcrumb_link>
          </.breadcrumb_item>
          <.breadcrumb_separator>
            <.icon name="slash" class="rtl:-scale-x-100" />
          </.breadcrumb_separator>
          <.breadcrumb_item>
            <.breadcrumb_page>Breadcrumb</.breadcrumb_page>
          </.breadcrumb_item>
        </.breadcrumb_list>
      </.breadcrumb>
    </div>
    """
  end
end
```

### With an ellipsis and a menu

Levels left out, opened from a menu.

```elixir
defmodule MyAppWeb.BreadcrumbEllipsis do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Breadcrumb
  import MyAppWeb.Components.UI.DropdownMenu

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.breadcrumb>
        <.breadcrumb_list>
          <.breadcrumb_item>
            <.breadcrumb_link href="#">Home</.breadcrumb_link>
          </.breadcrumb_item>
          <.breadcrumb_separator />
          <.breadcrumb_item>
            <.dropdown_menu id="breadcrumb-levels" class="flex items-center">
              <.dropdown_menu_trigger>
                <button
                  type="button"
                  id="breadcrumb-levels-button"
                  class="flex items-center gap-1 rounded-md hover:text-foreground"
                >
                  <.breadcrumb_ellipsis
                    class="size-4"
                    label="Show hidden levels"
                  />
                </button>
              </.dropdown_menu_trigger>
              <.dropdown_menu_content align="start">
                <.dropdown_menu_item href="#">
                  Documentation
                </.dropdown_menu_item>
                <.dropdown_menu_item href="#">Themes</.dropdown_menu_item>
                <.dropdown_menu_item href="#">GitHub</.dropdown_menu_item>
              </.dropdown_menu_content>
            </.dropdown_menu>
          </.breadcrumb_item>
          <.breadcrumb_separator />
          <.breadcrumb_item>
            <.breadcrumb_link href="#">Components</.breadcrumb_link>
          </.breadcrumb_item>
          <.breadcrumb_separator />
          <.breadcrumb_item>
            <.breadcrumb_page>Breadcrumb</.breadcrumb_page>
          </.breadcrumb_item>
        </.breadcrumb_list>
      </.breadcrumb>
    </div>
    """
  end
end
```

### With a menu

A level that opens a menu of its sibling pages.

```elixir
defmodule MyAppWeb.BreadcrumbDropdown do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Breadcrumb
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.breadcrumb>
        <.breadcrumb_list>
          <.breadcrumb_item>
            <.breadcrumb_link href="#">Home</.breadcrumb_link>
          </.breadcrumb_item>
          <.breadcrumb_separator />
          <.breadcrumb_item>
            <.dropdown_menu id="breadcrumb-dropdown-menu">
              <.dropdown_menu_trigger>
                <button
                  type="button"
                  id="breadcrumb-dropdown-button"
                  class="flex items-center gap-1 rounded-md hover:text-foreground"
                >
                  Components <.icon name="chevron-down" class="size-3.5" />
                </button>
              </.dropdown_menu_trigger>
              <.dropdown_menu_content align="start">
                <.dropdown_menu_item href="#">Guides</.dropdown_menu_item>
                <.dropdown_menu_item href="#">Blocks</.dropdown_menu_item>
                <.dropdown_menu_item href="#">Charts</.dropdown_menu_item>
              </.dropdown_menu_content>
            </.dropdown_menu>
          </.breadcrumb_item>
          <.breadcrumb_separator />
          <.breadcrumb_item>
            <.breadcrumb_page>Breadcrumb</.breadcrumb_page>
          </.breadcrumb_item>
        </.breadcrumb_list>
      </.breadcrumb>
    </div>
    """
  end
end
```

### LiveView navigation

navigate and patch move between LiveViews without a full page load.

```elixir
defmodule MyAppWeb.BreadcrumbLinkComponent do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Breadcrumb

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.breadcrumb label="Documentation path">
        <.breadcrumb_list>
          <.breadcrumb_item>
            <.breadcrumb_link navigate="/">Home</.breadcrumb_link>
          </.breadcrumb_item>
          <.breadcrumb_separator />
          <.breadcrumb_item>
            <.breadcrumb_link navigate="/components/button">Button</.breadcrumb_link>
          </.breadcrumb_item>
          <.breadcrumb_separator />
          <.breadcrumb_item>
            <.breadcrumb_page>Breadcrumb</.breadcrumb_page>
          </.breadcrumb_item>
        </.breadcrumb_list>
      </.breadcrumb>
    </div>
    """
  end
end
```

### From a list, folded

The middle of a long path folds. Press the dots and it opens in place.

```elixir
defmodule MyAppWeb.BreadcrumbTrail do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Breadcrumb

  defp items do
    [
      %{label: "Home", href: "#home"},
      %{label: "Reports", href: "#reports"},
      %{label: "Sales", href: "#sales"},
      %{label: "Northern region", href: "#north"},
      %{label: "Orders by month"}
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid gap-6">
      <.breadcrumb_trail id={"#{@id}-long"} max={3} items={items()} />
      <.breadcrumb_trail
        id={"#{@id}-short"}
        label="Reports"
        separator="slash"
        items={Enum.take(items(), 3)}
      />
    </div>
    """
  end
end
```

### Other marks

A slash, a dot or an arrow between the levels.

```elixir
defmodule MyAppWeb.BreadcrumbSeparators do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Breadcrumb

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid gap-4">
      <.breadcrumb
        :for={{variant, n} <- Enum.with_index(["slash", "dot", "arrow"], 1)}
        label={gettext("Path %{n}", n: n)}
      >
        <.breadcrumb_list>
          <.breadcrumb_item>
            <.breadcrumb_link href="#home">Home</.breadcrumb_link>
          </.breadcrumb_item>
          <.breadcrumb_separator variant={variant} />
          <.breadcrumb_item>
            <.breadcrumb_link href="#reports">Reports</.breadcrumb_link>
          </.breadcrumb_item>
          <.breadcrumb_separator variant={variant} />
          <.breadcrumb_item>
            <.breadcrumb_page>Sales</.breadcrumb_page>
          </.breadcrumb_item>
        </.breadcrumb_list>
      </.breadcrumb>
    </div>
    """
  end
end
```

### Right to left

The path reads from the right and the chevrons flip.

```elixir
defmodule MyAppWeb.BreadcrumbRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Breadcrumb

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="p-6">
      <.breadcrumb>
        <.breadcrumb_list>
          <.breadcrumb_item>
            <.breadcrumb_link href="#">Home</.breadcrumb_link>
          </.breadcrumb_item>
          <.breadcrumb_separator />
          <.breadcrumb_item>
            <.breadcrumb_link href="#">Customers</.breadcrumb_link>
          </.breadcrumb_item>
          <.breadcrumb_separator />
          <.breadcrumb_item>
            <.breadcrumb_page>Details</.breadcrumb_page>
          </.breadcrumb_item>
        </.breadcrumb_list>
      </.breadcrumb>
    </div>
    """
  end
end
```

## About

Markup only, no JavaScript. Put the parts together as in shadcn/ui new-york
v4:

    <.breadcrumb>
      <.breadcrumb_list>
        <.breadcrumb_item><.breadcrumb_link navigate="/">Home</.breadcrumb_link></.breadcrumb_item>
        <.breadcrumb_separator />
        <.breadcrumb_item>
          <.breadcrumb_link navigate="/components">Components</.breadcrumb_link>
        </.breadcrumb_item>
        <.breadcrumb_separator />
        <.breadcrumb_item><.breadcrumb_page>Breadcrumb</.breadcrumb_page></.breadcrumb_item>
      </.breadcrumb_list>
    </.breadcrumb>

The `<nav>` is named "Breadcrumb" (`label` changes it). The current page is
`breadcrumb_page`, which carries `aria-current="page"` and is not a link to
follow. A separator is a list item with `role="presentation"` and
`aria-hidden="true"`; it draws a Lucide `chevron-right` (flipped in a
right-to-left page) unless you give it your own content.

`variant` on a separator picks another mark: `slash`, `dot` or `arrow`.

### From a list

`breadcrumb_trail` draws the whole path from a list, and folds the middle of a
long one. A press on the ellipsis opens the levels that were left out and puts the
focus on the first of them; no trip to the server:

    <.breadcrumb_trail
      id="path"
      max={4}
      items={[
        %{label: "Home", navigate: "/"},
        %{label: "Reports", navigate: "/reports"},
        %{label: "Sales"}
      ]}
    />

`breadcrumb_ellipsis` stands for the levels you left out. It draws a Lucide
`ellipsis` and a hidden "More". Put it inside a `dropdown_menu` trigger to let
people reach those levels.

## API Reference

### `<.breadcrumb>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | The accessible name of the `<nav>`. Defaults to the translated word for "Breadcrumb". |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.breadcrumb_list>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.breadcrumb_item>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.breadcrumb_link>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `navigate` | `string` | `nil` | Renders a link that navigates (a new LiveView). |
| `patch` | `string` | `nil` | Renders a link that patches the current LiveView. |
| `href` | `string` | `nil` | Renders a plain link. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the link: `phx-click`, `target`, `aria-*`. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.breadcrumb_page>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.breadcrumb_separator>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `variant` | `"chevron" \| "slash" \| "dot" \| "arrow"` | `"chevron"` | The mark, when there is no content. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` |  |  |

### `<.breadcrumb_trail>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | The ellipsis and the hidden levels are found by it. |
| `items` (Required) | `list` | `—` | Maps with `label` and `navigate`, `patch` or `href`. The last one is the current page. |
| `max` | `integer` | `4` | How many levels to show at most, the first one counted. At least 2. |
| `separator` | `"chevron" \| "slash" \| "dot" \| "arrow"` | `"chevron"` | The mark between two levels. |
| `label` | `string` | `nil` | The accessible name of the `<nav>`. Defaults to the translated word for "Breadcrumb". |
| `expand_label` | `string` | `nil` | The name of the ellipsis. Defaults to the translated "Show the full path". |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.breadcrumb_ellipsis>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | The hidden text. Defaults to the translated "More". |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## Keyboard

Pattern: Breadcrumb

| Key | Action |
| --- | --- |
| `Tab` | Moves to the next link in the path. The current page is not focusable |
| `Enter` | Follows the focused link. On the ellipsis of a `breadcrumb_trail`, opens the hidden levels |
| `Space` | On the ellipsis of a `breadcrumb_trail`, opens the hidden levels |
