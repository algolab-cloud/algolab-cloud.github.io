# Table

A plain table in shadcn's parts: header, body, footer, rows, heads, cells and a caption.

```elixir
defmodule MyAppWeb.TableBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Table

  @invoices [
    {"INV001", "Paid", "Credit card", "250.00"},
    {"INV002", "Pending", "Bank transfer", "150.00"},
    {"INV003", "Unpaid", "Bank transfer", "350.00"},
    {"INV004", "Paid", "Credit card", "450.00"}
  ]

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :invoices, @invoices)

    ~H"""
    <div id={@id} class="w-full max-w-lg">
      <.table label="Recent invoices">
        <.table_header>
          <.table_row>
            <.table_head class="w-[100px]">Invoice</.table_head>
            <.table_head>Status</.table_head>
            <.table_head>Method</.table_head>
            <.table_head class="text-end">Amount</.table_head>
          </.table_row>
        </.table_header>
        <.table_body>
          <.table_row :for={{number, status, method, amount} <- @invoices}>
            <.table_cell class="font-medium">{number}</.table_cell>
            <.table_cell>{status(status)}</.table_cell>
            <.table_cell>{method(method)}</.table_cell>
            <.table_cell class="text-end tabular-nums">{amount}</.table_cell>
          </.table_row>
        </.table_body>
      </.table>
    </div>
    """
  end

  defp status("Paid"), do: "Paid"
  defp status("Pending"), do: "Pending"
  defp status("Unpaid"), do: "Unpaid"

  defp method("Credit card"), do: "Credit card"
  defp method("Bank transfer"), do: "Bank transfer"
end
```

## Installation

```bash
mix moja_ui.add table
```

## Usage

```heex
<.table label="Invoices">
  <.table_header>
    <.table_row><.table_head>Invoice</.table_head></.table_row>
  </.table_header>
  <.table_body>
    <.table_row><.table_cell>1042</.table_cell></.table_row>
  </.table_body>
</.table>
```

## Composition

```text
table
├── table_caption
├── table_header
│   └── table_row → table_head
├── table_body
│   └── table_row → table_cell
└── table_footer
```

## Table or data table

`table/1` draws markup. For sorting, filters and pages use `data_table/1`.

## Examples

### Row actions

A menu at the end of each row.

```elixir
defmodule MyAppWeb.TableActions do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Table

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-lg">
      <.table label="Products">
        <.table_header>
          <.table_row>
            <.table_head>Product</.table_head>
            <.table_head class="text-end">Price</.table_head>
            <.table_head class="w-12">
              <span class="sr-only">Actions</span>
            </.table_head>
          </.table_row>
        </.table_header>
        <.table_body>
          <.table_row :for={
            {key, name, price} <- [
              {"mug", "Ceramic mug", "12,000"},
              {"tote", "Cotton tote", "18,500"},
              {"pad", "Notepad", "3,000"}
            ]
          }>
            <.table_cell class="font-medium">{name}</.table_cell>
            <.table_cell class="text-end tabular-nums">{price}</.table_cell>
            <.table_cell>
              <.dropdown_menu id={"#{@id}-#{key}"}>
                <.dropdown_menu_trigger>
                  <button
                    type="button"
                    aria-label={gettext("Actions for %{name}", name: name)}
                    class="inline-flex size-8 items-center justify-center rounded-md hover:bg-accent"
                  >
                    <.icon name="ellipsis" />
                  </button>
                </.dropdown_menu_trigger>
                <.dropdown_menu_content align="end">
                  <.dropdown_menu_item>Edit</.dropdown_menu_item>
                  <.dropdown_menu_item>Duplicate</.dropdown_menu_item>
                  <.dropdown_menu_separator />
                  <.dropdown_menu_item variant="destructive">
                    Delete
                  </.dropdown_menu_item>
                </.dropdown_menu_content>
              </.dropdown_menu>
            </.table_cell>
          </.table_row>
        </.table_body>
      </.table>
    </div>
    """
  end
end
```

### With a footer

A total under the columns.

```elixir
defmodule MyAppWeb.TableFooter do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Table

  @lines [{"INV001", "250.00"}, {"INV002", "150.00"}, {"INV003", "350.00"}]

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :lines, @lines)

    ~H"""
    <div id={@id} class="w-full max-w-lg">
      <.table label="Recent invoices">
        <.table_header>
          <.table_row>
            <.table_head class="w-[100px]">Invoice</.table_head>
            <.table_head class="text-end">Amount</.table_head>
          </.table_row>
        </.table_header>
        <.table_body>
          <.table_row :for={{number, amount} <- @lines}>
            <.table_cell class="font-medium">{number}</.table_cell>
            <.table_cell class="text-end tabular-nums">{amount}</.table_cell>
          </.table_row>
        </.table_body>
        <.table_footer>
          <.table_row>
            <.table_cell>Total</.table_cell>
            <.table_cell class="text-end tabular-nums">750.00</.table_cell>
          </.table_row>
        </.table_footer>
      </.table>
    </div>
    """
  end
end
```

### With a checkbox column

Rows that can be ticked, with the selection on the server.

```elixir
defmodule MyAppWeb.TableCheckbox do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Table

  @lines [{"INV001", "250.00"}, {"INV002", "150.00"}, {"INV003", "350.00"}]

  # A native checkbox stands in for the `checkbox` component: the row carries
  # `data-state="selected"` and the table does the rest.
  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, selected: MapSet.new(["INV002"]))}

  @impl true
  def handle_event("toggle", %{"id" => id}, socket) do
    selected = socket.assigns.selected

    selected =
      if MapSet.member?(selected, id),
        do: MapSet.delete(selected, id),
        else: MapSet.put(selected, id)

    {:noreply, assign(socket, :selected, selected)}
  end

  def handle_event("toggle_all", _params, socket) do
    ids = for {id, _} <- @lines, do: id
    all? = Enum.all?(ids, &MapSet.member?(socket.assigns.selected, &1))
    {:noreply, assign(socket, :selected, if(all?, do: MapSet.new(), else: MapSet.new(ids)))}
  end

  @impl true
  def render(assigns) do
    ids = for {id, _} <- @lines, do: id

    assigns =
      assigns
      |> assign(:lines, @lines)
      |> assign(:all?, Enum.all?(ids, &MapSet.member?(assigns.selected, &1)))

    ~H"""
    <div id={@id} class="w-full max-w-lg">
      <.table>
        <.table_header>
          <.table_row>
            <.table_head class="w-10">
              <input
                type="checkbox"
                id="select-all"
                class="size-4 accent-primary"
                aria-label="Select all rows"
                checked={@all?}
                phx-click="toggle_all"
                phx-target={@myself}
              />
            </.table_head>
            <.table_head>Invoice</.table_head>
            <.table_head class="text-end">Amount</.table_head>
          </.table_row>
        </.table_header>
        <.table_body>
          <.table_row
            :for={{number, amount} <- @lines}
            data-state={MapSet.member?(@selected, number) && "selected"}
          >
            <.table_cell>
              <input
                type="checkbox"
                id={"select-" <> number}
                class="size-4 accent-primary"
                aria-label={gettext("Select row %{number}", number: number)}
                checked={MapSet.member?(@selected, number)}
                phx-click="toggle"
                phx-value-id={number}
                phx-target={@myself}
              />
            </.table_cell>
            <.table_cell class="font-medium">{number}</.table_cell>
            <.table_cell class="text-end tabular-nums">{amount}</.table_cell>
          </.table_row>
        </.table_body>
      </.table>
    </div>
    """
  end
end
```

### Rows from a stream

New rows are added with a LiveView stream; the rows already there are not sent again.

```elixir
defmodule MyAppWeb.TableStream do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Table

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-md gap-3">
      <.button
        variant="outline"
        size="sm"
        class="justify-self-start"
        phx-click="add"
        phx-target={@myself}
      >Add a call</.button>
      <.table label="Calls">
        <.table_header>
          <.table_row>
            <.table_head>Call</.table_head>
            <.table_head class="text-end">Minutes</.table_head>
          </.table_row>
        </.table_header>
        <.table_body id={"#{@id}-rows"} phx-update="stream">
          <.table_row :for={{dom_id, call} <- @streams.calls} id={dom_id}>
            <.table_cell>{gettext("Call %{n}", n: call.id)}</.table_cell>
            <.table_cell class="text-end tabular-nums">{call.minutes}</.table_cell>
          </.table_row>
        </.table_body>
      </.table>
    </div>
    """
  end

  @impl true
  def mount(socket) do
    {:ok,
     socket
     |> assign(tick: 0, next: 3)
     |> stream_configure(:calls, dom_id: &"call-#{&1.id}")
     |> stream(:calls, [%{id: 1, minutes: 4}, %{id: 2, minutes: 7}])}
  end

  @impl true
  def handle_event("add", _params, socket) do
    n = socket.assigns.next

    {:noreply,
     socket
     |> assign(:next, n + 1)
     |> stream_insert(:calls, %{id: n, minutes: rem(n * 3, 11) + 1})}
  end
end
```

### With a caption

A caption names the table for everyone.

```elixir
defmodule MyAppWeb.TableCaption do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Table

  @lines [{"INV001", "250.00"}, {"INV002", "150.00"}, {"INV003", "350.00"}]

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :lines, @lines)

    ~H"""
    <div id={@id} class="w-full max-w-lg">
      <.table label="Recent invoices">
        <.table_caption>A list of your recent invoices</.table_caption>
        <.table_header>
          <.table_row>
            <.table_head class="w-[100px]">Invoice</.table_head>
            <.table_head class="text-end">Amount</.table_head>
          </.table_row>
        </.table_header>
        <.table_body>
          <.table_row :for={{number, amount} <- @lines}>
            <.table_cell class="font-medium">{number}</.table_cell>
            <.table_cell class="text-end tabular-nums">{amount}</.table_cell>
          </.table_row>
        </.table_body>
      </.table>
    </div>
    """
  end
end
```

### Low rows under a heading that stays

Low, shaded rows that scroll under their heading.

```elixir
defmodule MyAppWeb.TableLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Table

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-lg overflow-hidden rounded-md border">
      <.table
        size="sm"
        striped
        sticky
        lines="none"
        container_class="max-h-56"
        label="Orders"
      >
        <.table_header>
          <.table_row class="hover:bg-transparent">
            <.table_head class="ps-4">Order number</.table_head>
            <.table_head class="pe-4 text-end">Amount</.table_head>
          </.table_row>
        </.table_header>
        <.table_body>
          <.table_row :for={n <- 1..14}>
            <.table_cell class="ps-4">{"A-#{1040 + n}"}</.table_cell>
            <.table_cell class="pe-4 text-end tabular-nums">
              {rem(n * 37, 90) + 10}{",000"}
            </.table_cell>
          </.table_row>
        </.table_body>
      </.table>
    </div>
    """
  end
end
```

### A row that comes in

Only a row that is added while you look comes in. The first ones are simply there.

```elixir
defmodule MyAppWeb.TableEnter do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Table
  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket) do
    {:ok,
     socket
     |> assign(:next, 3)
     |> stream_configure(:calls, dom_id: &"enter-call-#{&1.id}")
     |> stream(:calls, [%{id: 2, minutes: 7, new: false}, %{id: 1, minutes: 4, new: false}])}
  end

  @impl true
  def handle_event("add", _params, socket) do
    n = socket.assigns.next
    call = %{id: n, minutes: rem(n * 3, 11) + 1, new: true}
    {:noreply, socket |> assign(:next, n + 1) |> stream_insert(:calls, call, at: 0)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-md gap-3">
      <.button
        id={"#{@id}-add"}
        variant="outline"
        size="sm"
        class="justify-self-start"
        phx-click="add"
        phx-target={@myself}
      >Add a call</.button>
      <.table label="Calls">
        <.table_header>
          <.table_row>
            <.table_head>Call</.table_head>
            <.table_head class="text-end">Minutes</.table_head>
          </.table_row>
        </.table_header>
        <.table_body id={"#{@id}-rows"} phx-update="stream">
          <.table_row :for={{dom_id, call} <- @streams.calls} id={dom_id} enter={call.new}>
            <.table_cell>{gettext("Call %{n}", n: call.id)}</.table_cell>
            <.table_cell class="text-end tabular-nums">{call.minutes}</.table_cell>
          </.table_row>
        </.table_body>
      </.table>
    </div>
    """
  end
end
```

### Right to left

Columns start at the right.

```elixir
defmodule MyAppWeb.TableRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Table

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="w-full max-w-md">
      <.table label="الفواتير">
        <.table_header>
          <.table_row>
            <.table_head>{"الفاتورة"}</.table_head><.table_head class="text-end">
              {"المبلغ"}
            </.table_head>
          </.table_row>
        </.table_header>
        <.table_body>
          <.table_row>
            <.table_cell>1042</.table_cell><.table_cell class="text-end">12,000</.table_cell>
          </.table_row>
          <.table_row>
            <.table_cell>1043</.table_cell><.table_cell class="text-end">18,500</.table_cell>
          </.table_row>
        </.table_body>
      </.table>
    </div>
    """
  end
end
```

## About

Markup only, no JavaScript. `table/1` wraps the `<table>` in a
`relative w-full overflow-x-auto` container, so a wide table scrolls inside
the page and not the page itself. This is the plain table; the data table
(sorting, filtering, selection) is a separate component.

    <.table>
      <.table_caption>A list of recent invoices</.table_caption>
      <.table_header>
        <.table_row>
          <.table_head>Invoice</.table_head>
          <.table_head class="text-end">Amount</.table_head>
        </.table_row>
      </.table_header>
      <.table_body>
        <.table_row>
          <.table_cell class="font-medium">INV001</.table_cell>
          <.table_cell class="text-end tabular-nums">250.00</.table_cell>
        </.table_row>
      </.table_body>
    </.table>

Numbers line up when you add the `tabular-nums` class to their cells (and
`text-end` to align them to the end of the column). A selected row has
`data-state="selected"`, which gives it the `bg-muted` fill; the row carries no
`aria-selected`, because a table row is not selectable by itself. Name the
selection with a checkbox in the row.

### Looks

`size` is the height of the rows (`sm`, `default`, `lg`), `striped` shades every second
one, and `lines` draws them between the `cells` too, or not at all (`none`). `sticky`
keeps the heading in view while the rows scroll under it; give the container a
height, and name the surface when it is not the page's:

    <.table size="sm" striped sticky container_class="max-h-96">…</.table>
    <.table sticky class="[--table-surface:var(--card)]" container_class="max-h-96">…</.table>

`enter` on a `table_row` lets that row come in when it is added. Set it only on a row that
arrives while the person is looking, such as one that `stream_insert/3` puts in,
and not on the rows the page starts with.

## API Reference

### `<.table>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | Names the scrolling container and makes it focusable, so the arrow keys scroll a table that is wider than the screen. Give it when no cell holds a link or a control. |
| `size` | `"sm" \| "default" \| "lg"` | `"default"` | The height of the rows. |
| `striped` | `boolean` | `false` | Shades every second row. |
| `lines` | `"rows" \| "cells" \| "none"` | `"rows"` | The lines between rows, between rows and columns, or none. |
| `sticky` | `boolean` | `false` | The heading stays while the rows scroll. Needs a height in `container_class`. |
| `container_class` | `any` | `nil` | Merged on the scrolling container, for instance `max-h-96` to scroll down in it too. |
| `class` | `any` | `nil` | Merged after the base classes, on the `<table>`. |
| `rest` | `global` | `—` | Spread on the `<table>`. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.table_header>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.table_body>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.table_footer>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.table_row>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `enter` | `boolean` | `false` | The row comes in when it is added. For a row that arrives later, as from a stream. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the `<tr>`: `data-state`, `id`, `phx-*`. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.table_head>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.table_cell>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.table_caption>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## Keyboard

Pattern: none

No keys of its own. Cells are not focusable; links and controls inside them are. With
