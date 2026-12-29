# Pagination

Links to the pages of a list, with previous, next, the current page and an ellipsis.

```elixir
defmodule MyAppWeb.PaginationEllipsis do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Pagination

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.pagination>
        <.pagination_content>
          <.pagination_item><.pagination_previous href="#" /></.pagination_item>
          <.pagination_item><.pagination_link href="#">1</.pagination_link></.pagination_item>
          <.pagination_item><.pagination_ellipsis /></.pagination_item>
          <.pagination_item><.pagination_link href="#">4</.pagination_link></.pagination_item>
          <.pagination_item>
            <.pagination_link href="#" current>5</.pagination_link>
          </.pagination_item>
          <.pagination_item><.pagination_link href="#">6</.pagination_link></.pagination_item>
          <.pagination_item><.pagination_ellipsis /></.pagination_item>
          <.pagination_item><.pagination_link href="#">10</.pagination_link></.pagination_item>
          <.pagination_item><.pagination_next href="#" /></.pagination_item>
        </.pagination_content>
      </.pagination>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add pagination
```

## Usage

Links take `patch`, `navigate` or `href`, so the page can live in the address.

```heex
<.pagination>
  <.pagination_content>
    <.pagination_item><.pagination_previous patch="?page=1" /></.pagination_item>
    <.pagination_item><.pagination_link patch="?page=2" current>2</.pagination_link></.pagination_item>
    <.pagination_item><.pagination_next patch="?page=3" /></.pagination_item>
  </.pagination_content>
</.pagination>
```

## Composition

```text
pagination
└── pagination_content
    └── pagination_item
        ├── pagination_previous / pagination_next
        ├── pagination_link
        └── pagination_ellipsis
```

## Examples

### Basic

Previous, page numbers and next.

```elixir
defmodule MyAppWeb.PaginationBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Pagination

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.pagination>
        <.pagination_content>
          <.pagination_item><.pagination_previous href="#" /></.pagination_item>
          <.pagination_item><.pagination_link href="#">1</.pagination_link></.pagination_item>
          <.pagination_item>
            <.pagination_link href="#" current>2</.pagination_link>
          </.pagination_item>
          <.pagination_item><.pagination_link href="#">3</.pagination_link></.pagination_item>
          <.pagination_item><.pagination_next href="#" /></.pagination_item>
        </.pagination_content>
      </.pagination>
    </div>
    """
  end
end
```

### Simple

Numbers only.

```elixir
defmodule MyAppWeb.PaginationSimple do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Pagination

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.pagination>
        <.pagination_content>
          <.pagination_item :for={n <- 1..5}>
            <.pagination_link href={"#page-#{n}"} current={n == 2}>{n}</.pagination_link>
          </.pagination_item>
        </.pagination_content>
      </.pagination>
    </div>
    """
  end
end
```

### Arrows and rows per page

For a table: how many rows to show, and arrows only.

```elixir
defmodule MyAppWeb.PaginationIconsOnly do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.NativeSelect
  import MyAppWeb.Components.UI.Pagination

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md items-center justify-between gap-4">
      <label class="flex items-center gap-2 text-sm">
        Rows per page
        <.native_select
          id={"#{@id}-rows"}
          name="rows"
          size="sm"
          options={[10, 25, 50]}
          wrapper_class="w-20"
        />
      </label>
      <.pagination class="mx-0 w-auto">
        <.pagination_content>
          <.pagination_item>
            <.pagination_link
              href="#previous"
              size="icon"
              aria-label="Previous page"
            ><.icon name="chevron-left" class="rtl:rotate-180" /></.pagination_link>
          </.pagination_item>
          <.pagination_item>
            <.pagination_link href="#next" size="icon" aria-label="Next page"><.icon
              name="chevron-right"
              class="rtl:rotate-180"
            /></.pagination_link>
          </.pagination_item>
        </.pagination_content>
      </.pagination>
    </div>
    """
  end
end
```

### First and last page

On the first and last page one of the arrows is off.

```elixir
defmodule MyAppWeb.PaginationDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Pagination

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col gap-6 p-6">
      <.pagination id="first-page" label="First page">
        <.pagination_content>
          <.pagination_item><.pagination_previous disabled /></.pagination_item>
          <.pagination_item>
            <.pagination_link href="#" current>1</.pagination_link>
          </.pagination_item>
          <.pagination_item><.pagination_link href="#">2</.pagination_link></.pagination_item>
          <.pagination_item><.pagination_link href="#">3</.pagination_link></.pagination_item>
          <.pagination_item><.pagination_next href="#" /></.pagination_item>
        </.pagination_content>
      </.pagination>
      <.pagination id="last-page" label="Last page">
        <.pagination_content>
          <.pagination_item><.pagination_previous href="#" /></.pagination_item>
          <.pagination_item><.pagination_link href="#">8</.pagination_link></.pagination_item>
          <.pagination_item><.pagination_link href="#">9</.pagination_link></.pagination_item>
          <.pagination_item>
            <.pagination_link href="#" current>10</.pagination_link>
          </.pagination_item>
          <.pagination_item><.pagination_next disabled /></.pagination_item>
        </.pagination_content>
      </.pagination>
    </div>
    """
  end
end
```

### Driven by the URL

The page number lives in the address and the links patch the LiveView.

```elixir
defmodule MyAppWeb.PaginationPatch do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Pagination

  @total 10

  # The page lives in the URL: `?page=3`. The links `patch`, the LiveView gets
  # the new query and passes it down as `query`, and no page reloads.
  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)
    query = socket.assigns[:query] || %{}
    {:ok, assign(socket, query: query, page: page(query["page"]))}
  end

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :total, @total)

    ~H"""
    <div id={@id} class="flex flex-col gap-4 p-6">
      <p id="patch-status" class="text-center text-sm text-muted-foreground" aria-live="polite">
        {gettext("Page %{page} of %{total}", page: @page, total: @total)}
      </p>
      <.pagination>
        <.pagination_content>
          <.pagination_item>
            <.pagination_previous patch={url(@query, @page - 1)} disabled={@page <= 1} />
          </.pagination_item>
          <.pagination_item :for={entry <- window(@page, @total)}>
            <.pagination_ellipsis :if={entry == :gap} />
            <.pagination_link
              :if={entry != :gap}
              patch={url(@query, entry)}
              current={entry == @page}
            >
              {entry}
            </.pagination_link>
          </.pagination_item>
          <.pagination_item>
            <.pagination_next patch={url(@query, @page + 1)} disabled={@page >= @total} />
          </.pagination_item>
        </.pagination_content>
      </.pagination>
    </div>
    """
  end

  defp page(value) do
    case Integer.parse(to_string(value)) do
      {n, ""} when n in 1..@total -> n
      _ -> 1
    end
  end

  # The first and last page, the current one and its neighbours, and a gap
  # wherever pages are left out.
  defp window(page, total) do
    pages =
      [1, page - 1, page, page + 1, total]
      |> Enum.filter(&(&1 in 1..total))
      |> Enum.uniq()
      |> Enum.sort()

    pages
    |> Enum.chunk_every(2, 1)
    |> Enum.flat_map(fn
      [a, b] when b - a > 2 -> [a, :gap]
      [a, b] when b - a == 2 -> [a, a + 1]
      [a, _] -> [a]
      [a] -> [a]
    end)
  end

  # A query-only link: it keeps the theme and the language of the page.
  defp url(query, page) do
    "?" <> URI.encode_query(Map.put(Map.take(query, ~w(theme locale)), "page", page))
  end
end
```

### From a number of pages

The component works out which pages to show. The arrows stay where they are.

```elixir
defmodule MyAppWeb.PaginationPages do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Pagination

  @impl true
  def mount(socket), do: {:ok, assign(socket, page: 4, step: 2)}

  @impl true
  def handle_event("page", %{"page" => page}, socket),
    do: {:noreply, assign(socket, :page, String.to_integer(page))}

  def handle_event("step", %{"page" => page}, socket),
    do: {:noreply, assign(socket, :step, String.to_integer(page))}

  defp look("numbers"), do: "numbers"
  defp look("segmented"), do: "in a tray"
  defp look("compact"), do: "short"
  defp look("dots"), do: "dots"

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full justify-items-center gap-6">
      <.pagination
        :for={variant <- ["numbers", "segmented", "compact"]}
        id={"#{@id}-#{variant}"}
        label={gettext("Pages, %{look}", look: look(variant))}
      >
        <.pagination_pages
          page={@page}
          count={12}
          variant={variant}
          size="sm"
          on_page="page"
          target={@myself}
        />
      </.pagination>
      <.pagination
        id={"#{@id}-dots"}
        label={gettext("Pages, %{look}", look: look("dots"))}
      >
        <.pagination_pages
          page={@step}
          count={5}
          variant="dots"
          on_page="step"
          target={@myself}
        />
      </.pagination>
    </div>
    """
  end
end
```

### Right to left

Previous sits at the right and the arrows turn round.

```elixir
defmodule MyAppWeb.PaginationRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Pagination

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar">
      <.pagination label="الصفحات">
        <.pagination_content>
          <.pagination_item>
            <.pagination_previous href="#previous" label="السابق" />
          </.pagination_item>
          <.pagination_item :for={n <- 1..3}>
            <.pagination_link href={"#page-#{n}"} current={n == 1}>{n}</.pagination_link>
          </.pagination_item>
          <.pagination_item><.pagination_next href="#next" label="التالي" /></.pagination_item>
        </.pagination_content>
      </.pagination>
    </div>
    """
  end
end
```

## About

Markup only, no JavaScript. The parts are shadcn/ui new-york v4's, and a page
link borrows the classes of `button/1` (`outline` when it is the current page,
`ghost` otherwise):

    <.pagination>
      <.pagination_content>
        <.pagination_item><.pagination_previous patch="?page=1" /></.pagination_item>
        <.pagination_item><.pagination_link patch="?page=1">1</.pagination_link></.pagination_item>
        <.pagination_item>
          <.pagination_link patch="?page=2" current>2</.pagination_link>
        </.pagination_item>
        <.pagination_item><.pagination_ellipsis /></.pagination_item>
        <.pagination_item><.pagination_next patch="?page=3" /></.pagination_item>
      </.pagination_content>
    </.pagination>

The `<nav>` is named "Pagination" (`label` changes it). The current page has
`aria-current="page"`. Every link takes `navigate`, `patch` or `href`, as on
`Phoenix.Component.link/1`: with `patch` the page number can live in the URL
and the LiveView changes it in `handle_params/3`, with no reload.

A previous or next link that has nowhere to go is `disabled`: it keeps its
place, loses its `href`, and carries `role="link"` and `aria-disabled="true"`,
so it is neither focusable nor followed. The words "Previous" and "Next" are
hidden on a narrow screen; the link keeps its accessible name there.

The ellipsis has the hidden text "More pages".

### From a number of pages

`pagination_pages` works out which pages to show, and draws all of it:

    <.pagination>
      <.pagination_pages page={@page} count={@count} path={&("?page=" <> to_string(&1))} />
    </.pagination>

The row keeps its number of places, so previous and next stay where they are while
the person goes through the pages. With `on_page` in place of `path` it sends that
event with `page` (a string), as `data_table` does.

`variant` picks the look: `numbers`; `segmented`, a tray in which the mark of the current
page slides to the next one; `compact`, "Page 2 of 9" between the two arrows; or
`dots`, for a handful of pages where the number says little.

## API Reference

### `<.pagination>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | The accessible name of the `<nav>`. Defaults to the translated word for "Pagination". |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.pagination_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.pagination_item>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.pagination_link>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `current` | `boolean` | `false` | The current page: `aria-current="page"` and the `outline` look. |
| `size` | `"default" \| "xs" \| "sm" \| "lg" \| "icon" \| "icon-xs" \| "icon-sm" \| "icon-lg"` | `"icon"` | A button size. `icon` is a 36 px square. |
| `disabled` | `boolean` | `false` | No `href`, `aria-disabled="true"` and not focusable. |
| `navigate` | `string` | `nil` | Renders a link that navigates (a new LiveView). |
| `patch` | `string` | `nil` | Renders a link that patches the current LiveView. |
| `href` | `string` | `nil` | Renders a plain link. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the link: `aria-label`, `phx-click`, `target`. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.pagination_previous>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | The accessible name. Defaults to the translated "Go to previous page" (the visible word hides on a narrow screen). |
| `disabled` | `boolean` | `false` | No `href`, `aria-disabled="true"` and not focusable. |
| `navigate` | `string` | `nil` | Renders a link that navigates (a new LiveView). |
| `patch` | `string` | `nil` | Renders a link that patches the current LiveView. |
| `href` | `string` | `nil` | Renders a plain link. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` |  | Replaces the visible word. Defaults to the translated "Previous". |

### `<.pagination_next>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | The accessible name. Defaults to the translated "Go to next page" (the visible word hides on a narrow screen). |
| `disabled` | `boolean` | `false` | No `href`, `aria-disabled="true"` and not focusable. |
| `navigate` | `string` | `nil` | Renders a link that navigates (a new LiveView). |
| `patch` | `string` | `nil` | Renders a link that patches the current LiveView. |
| `href` | `string` | `nil` | Renders a plain link. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` |  | Replaces the visible word. Defaults to the translated "Next". |

### `<.pagination_ellipsis>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | The hidden text. Defaults to the translated "More pages". |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.pagination_pages>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `page` (Required) | `integer` | `—` | The current page, from 1. |
| `count` (Required) | `integer` | `—` | How many pages there are. |
| `path` | `any` | `nil` | A function from a page to a path, which the links patch to. |
| `on_page` | `any` | `nil` | Event name or `%JS{}`, in place of `path`. Sends `page`. |
| `target` | `any` | `nil` | `phx-target` for `on_page`. |
| `variant` | `"numbers" \| "segmented" \| "compact" \| "dots"` | `"numbers"` | The look. `dots` is for a handful of pages. |
| `siblings` | `integer` | `1` | How many pages to show on each side of the current one. |
| `size` | `"default" \| "sm"` | `"default"` | 36 or 32 px. |
| `class` | `any` | `nil` | Merged on the list. |
| `rest` | `global` | `—` |  |

## Keyboard

Pattern: none

No keys of its own. `Tab` moves between the links and `Enter` follows one. A
