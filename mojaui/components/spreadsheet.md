# Spreadsheet

A grid of cells to type, copy, paste, fill and undo in, as in a spreadsheet.

```elixir
defmodule MyAppWeb.SpreadsheetBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Spreadsheet

  alias MojaUI.TableQuery

  def mount(socket), do: {:ok, assign(socket, tick: 0, table: TableQuery.new(), goods: goods())}

  def handle_event("edit", params, socket),
    do:
      {:noreply,
       update(
         socket,
         :table,
         &TableQuery.edit(&1, params, fn _id, column, text -> check(column, text) end)
       )}

  def handle_event("undo", params, socket),
    do:
      {:noreply,
       update(
         socket,
         :table,
         &TableQuery.undo(&1, params, fn _id, column, text -> check(column, text) end)
       )}

  def handle_event("discard", _params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.discard/1)}

  def handle_event("save", _params, socket) do
    changes = TableQuery.changes(socket.assigns.table)

    goods =
      for item <- socket.assigns.goods do
        # only the columns that `check/2` lets through can be here
        for {column, value} <- Map.get(changes, to_string(item.id), %{}), into: item do
          {String.to_existing_atom(column), value}
        end
      end

    {:noreply, socket |> assign(goods: goods) |> update(:table, &TableQuery.discard/1)}
  end

  defp check("name", text), do: {:ok, String.trim(text)}

  defp check(column, "") when column in ~w(stock price), do: {:ok, nil}

  defp check(column, text) when column in ~w(stock price) do
    case text |> String.replace([",", " "], "") |> Integer.parse() do
      {number, ""} when number >= 0 -> {:ok, number}
      {_number, ""} -> {:error, "Not below zero."}
      _ -> {:error, "Write a whole number."}
    end
  end

  defp check("shelf", shelf) when shelf in ~w(A B C), do: {:ok, shelf}
  defp check("shelf", _shelf), do: {:error, "The shelf is A, B or C."}
  defp check("sold", text) when text in ~w(true false), do: {:ok, text == "true"}
  defp check(_column, _text), do: {:error, "This cannot be changed."}

  defp goods do
    [
      %{
        id: 1,
        name: "Rice, 5 kg",
        stock: 42,
        price: 18_000,
        shelf: "A",
        sold: true
      },
      %{
        id: 2,
        name: "Beans, 1 kg",
        stock: 8,
        price: 3_500,
        shelf: "A",
        sold: true
      },
      %{
        id: 3,
        name: "Cooking oil, 3 l",
        stock: 0,
        price: 16_500,
        shelf: "B",
        sold: false
      },
      %{
        id: 4,
        name: "Tea, 250 g",
        stock: 65,
        price: 4_200,
        shelf: "C",
        sold: true
      },
      %{
        id: 5,
        name: "Sugar, 1 kg",
        stock: 20,
        price: 2_900,
        shelf: "C",
        sold: true
      }
    ]
  end

  defp worth(%{stock: stock, price: price}) when is_integer(stock) and is_integer(price),
    do: (stock * price) |> Integer.to_string() |> String.replace(~r/\B(?=(\d{3})+$)/, ",")

  defp worth(_item), do: "—"

  def render(assigns) do
    ~H"""
    <div id={@id} data-tick={@tick} class="w-full p-6">
      <.spreadsheet
        id="sheet"
        label="Stock"
        rows={@goods}
        query={@table}
        on_edit="edit"
        on_undo="undo"
        on_save="save"
        on_discard="discard"
        target={@myself}
      >
        <:col label="Item" key="name" kind="text" width={180} />
        <:col label="In stock" key="stock" kind="number" width={96} />
        <:col label="Price in TZS" key="price" kind="number" />
        <:col :let={g} label="Worth" align="end">{worth(g)}</:col>
        <:col
          label="Shelf"
          key="shelf"
          kind="select"
          options={~w(A B C)}
          width={80}
        />
        <:col label="On sale" key="sold" kind="switch" width={88} />
      </.spreadsheet>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add spreadsheet
```

## Usage

A column with a `kind` can be changed; one without is only read.

```heex
<.spreadsheet
  id="stock"
  label="Stock"
  rows={@goods}
  query={@query}
  on_edit="edit"
  on_undo="undo"
  on_save="save"
  on_discard="discard"
>
  <:col label="Item" key="name" kind="text" width={200} />
  <:col label="In stock" key="stock" kind="number" />
  <:col label="Shelf" key="shelf" kind="select" options={~w(A B C)} />
</.spreadsheet>
```

```elixir
alias MojaUI.TableQuery

def handle_event("edit", params, socket),
  do: {:noreply, update(socket, :query, &TableQuery.edit(&1, params, fn _id, column, text -> check(column, text) end))}

def handle_event("undo", params, socket),
  do: {:noreply, update(socket, :query, &TableQuery.undo(&1, params, fn _id, column, text -> check(column, text) end))}

def handle_event("discard", _params, socket),
  do: {:noreply, update(socket, :query, &TableQuery.discard/1)}
```

Start with `query: MojaUI.TableQuery.new()` in `mount/3`.

## Composition

```text
spreadsheet
└─ :col
```

## Check every column

`check/2` is yours. It returns `{:ok, value}` or `{:error, message}`, and it needs a last clause that refuses: the name of the column and the text come from the browser. Keep a blank text in mind too, because `Delete` sends one.

## Save the changes yourself

`MojaUI.TableQuery.changes/1` gives what changed, as `%{id => %{column => value}}`. Store it, assign the new `rows`, and call `discard/1`. Without that last step the cells stay marked as not saved.

## Spreadsheet or data table

Use `spreadsheet` to type and paste many values. Use `data_table` with `editable` for a table that is read first and changed now and then.

## Examples

### A budget by month

The line under the grid adds up the cells you choose. The total of a row follows what you type.

```elixir
defmodule MyAppWeb.SpreadsheetBudget do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Spreadsheet

  alias MojaUI.TableQuery

  @months ~w(jan feb mar apr may jun)

  def mount(socket), do: {:ok, assign(socket, table: TableQuery.new())}

  def handle_event("edit", params, socket),
    do:
      {:noreply,
       update(
         socket,
         :table,
         &TableQuery.edit(&1, params, fn _id, month, text -> check(month, text) end)
       )}

  def handle_event("undo", params, socket),
    do:
      {:noreply,
       update(
         socket,
         :table,
         &TableQuery.undo(&1, params, fn _id, month, text -> check(month, text) end)
       )}

  defp check(month, "") when month in @months, do: {:ok, nil}

  defp check(month, text) when month in @months do
    case text |> String.replace(",", "") |> Integer.parse() do
      {number, ""} -> {:ok, number}
      _ -> {:error, "Write a whole number."}
    end
  end

  defp check(_month, _text), do: {:error, "This cannot be changed."}

  defp rows do
    for {{id, name}, n} <-
          Enum.with_index([
            {"rent", "Rent"},
            {"wages", "Wages"},
            {"power", "Power and water"},
            {"travel", "Travel"},
            {"other", "Other costs"}
          ]) do
      costs = for {month, m} <- Enum.with_index(@months), into: %{}, do: {month, cost(n, m)}
      Map.merge(costs, %{id: id, name: name})
    end
  end

  defp cost(0, _month), do: 600
  defp cost(n, month), do: rem(n * 137 + month * 53, 400) + 80

  defp names do
    [
      "January",
      "February",
      "March",
      "April",
      "May",
      "June"
    ]
  end

  defp total(row), do: @months |> Enum.map(&(row[&1] || 0)) |> Enum.sum()

  def render(assigns) do
    assigns = assign(assigns, months: Enum.zip(@months, names()))

    ~H"""
    <div id={@id} class="w-full p-6">
      <.spreadsheet
        id="budget"
        label="Budget in thousands"
        rows={rows()}
        row_key={& &1.id}
        query={@table}
        on_edit="edit"
        on_undo="undo"
        target={@myself}
      >
        <:col :let={row} label="Cost" width={150}>{row.name}</:col>
        <:col :for={{key, name} <- @months} label={name} key={key} kind="number" width={92} />
        <:col :let={row} label="Total" align="end" width={96}>
          <span class="font-medium text-foreground">{total(row)}</span>
        </:col>
      </.spreadsheet>
    </div>
    """
  end
end
```

### Shifts to fill in

Write M, E or N, or leave the day free. Choose a few cells and press Control and D to fill them down. There is no night on Friday, and the server says so.

```elixir
defmodule MyAppWeb.SpreadsheetRoster do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Spreadsheet

  alias MojaUI.TableQuery

  @days ~w(mon tue wed thu fri)

  def mount(socket), do: {:ok, assign(socket, table: TableQuery.new())}

  def handle_event("edit", params, socket),
    do:
      {:noreply,
       update(
         socket,
         :table,
         &TableQuery.edit(&1, params, fn _id, day, text -> check(day, text) end)
       )}

  def handle_event("undo", params, socket),
    do:
      {:noreply,
       update(
         socket,
         :table,
         &TableQuery.undo(&1, params, fn _id, day, text -> check(day, text) end)
       )}

  defp check(day, text) when day in @days do
    case {day, text |> String.trim() |> String.upcase()} do
      {_day, ""} -> {:ok, nil}
      {"fri", "N"} -> {:error, "There is no night on Friday."}
      {_day, shift} when shift in ~w(M E N) -> {:ok, shift}
      _ -> {:error, "Write M, E or N."}
    end
  end

  defp check(_day, _text), do: {:error, "This cannot be changed."}

  defp people do
    [
      %{
        id: "1",
        name: "Counter 1",
        mon: "M",
        tue: "M",
        wed: "E",
        thu: "E",
        fri: nil
      },
      %{
        id: "2",
        name: "Counter 2",
        mon: "E",
        tue: "E",
        wed: "N",
        thu: nil,
        fri: "M"
      },
      %{
        id: "3",
        name: "Store",
        mon: "N",
        tue: nil,
        wed: "M",
        thu: "M",
        fri: "E"
      },
      %{
        id: "4",
        name: "Delivery",
        mon: nil,
        tue: "N",
        wed: nil,
        thu: "M",
        fri: "M"
      }
    ]
  end

  defp days do
    [
      {"mon", "Monday"},
      {"tue", "Tuesday"},
      {"wed", "Wednesday"},
      {"thu", "Thursday"},
      {"fri", "Friday"}
    ]
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <.spreadsheet
        id="roster"
        label="Shifts of the week"
        rows={people()}
        query={@table}
        on_edit="edit"
        on_undo="undo"
        target={@myself}
      >
        <:col :let={p} label="Place" width={128}>{p.name}</:col>
        <:col :for={{key, name} <- days()} label={name} key={key} kind="text" width={104} />
      </.spreadsheet>
    </div>
    """
  end
end
```

### To read and copy

No column has a kind, so nothing can be typed. A range still copies and adds up.

```elixir
defmodule MyAppWeb.SpreadsheetReadonly do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Spreadsheet

  alias MojaUI.TableQuery

  def mount(socket), do: {:ok, assign(socket, table: TableQuery.new())}

  # nothing can be changed, so an event here is not from the grid
  def handle_event("edit", _params, socket), do: {:noreply, socket}

  defp readings do
    for {place, n} <-
          Enum.with_index([
            "Main tank",
            "Roof tank",
            "Garden"
          ]) do
      %{
        id: n,
        place: place,
        morning: 1240 - n * 310,
        noon: 1105 - n * 280,
        evening: 980 - n * 265
      }
    end
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <.spreadsheet
        id="readings"
        label="Water in litres"
        rows={readings()}
        query={@table}
        on_edit="edit"
        target={@myself}
      >
        <:col label="Place" key="place" width={160} />
        <:col label="Morning" key="morning" align="end" />
        <:col label="Noon" key="noon" align="end" />
        <:col label="Evening" key="evening" align="end" />
      </.spreadsheet>
    </div>
    """
  end
end
```

## About

The server owns every value. The cells are drawn from your rows and from the
drafts in a `MojaUI.TableQuery`; a small hook moves between the cells, chooses a
range and sends one event with all the cells that a person changed:

    <.spreadsheet id="stock" label="Stock" rows={@goods} query={@query}
      on_edit="edit" on_undo="undo" on_save="save" on_discard="discard">
      <:col label="Item" key="name" kind="text" width={200} />
      <:col label="In stock" key="stock" kind="number" />
      <:col :let={g} label="Status">{status(g)}</:col>
    </.spreadsheet>

    def handle_event("edit", params, socket),
      do: {:noreply, update(socket, :query, &MojaUI.TableQuery.edit(&1, params, fn id, column, text -> check(id, column, text) end))}

    def handle_event("undo", params, socket),
      do: {:noreply, update(socket, :query, &MojaUI.TableQuery.undo(&1, params, fn id, column, text -> check(id, column, text) end))}

It is a grid, and so one stop for `Tab`: the arrow keys move inside it. For a table
that is read first and changed now and then, take `data_table` with `editable`.

### Cells

A column with a `kind` can be changed: `text`, `number`, `select` with `options`, or
`switch`. Without one it is only read, and a paste goes past it. The check that you
give to `MojaUI.TableQuery.edit/3` may refuse single cells of a paste: each keeps
its text, is marked, and its message stands under the grid. `:col` may draw the
cell itself; without content it shows the value.

### Copy and paste

A range is copied as text with tabs, which every spreadsheet reads, and pasted
from it. One copied value fills the whole range. What does not fit in the grid is
left out, and a screen reader hears how many cells were pasted. The values are
copied as they are stored, not as `:col` draws them.

### Undo

`Undo` goes back one step, a typed cell or a whole paste, and asks the same check
again. The steps are in the query, so they hold over a reconnect of the page only if
you keep the query. A save does not end them.

### Touch

A tap chooses a cell and a second tap opens it. A range, copy and fill need a
keyboard: a drag with a finger scrolls the grid.

## API Reference

### `<.spreadsheet>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` |  |
| `label` (Required) | `string` | `—` | The accessible name of the grid. |
| `rows` (Required) | `list` | `—` | The rows, in the order in which they show. |
| `query` (Required) | `any` | `—` | The `MojaUI.TableQuery` that holds what is not saved. |
| `row_key` | `any` | `nil` | A function from a row to its unique key. Defaults to the row's `id`. |
| `on_edit` (Required) | `any` | `—` | Event name or `%JS{}`. Sends `cells`, a list. |
| `on_undo` | `any` | `nil` | Event name or `%JS{}`. Sends `way`: `undo` or `redo`. |
| `on_save` | `any` | `nil` | Event name or `%JS{}` of "Save". |
| `on_discard` | `any` | `nil` | Event name or `%JS{}` of "Discard". |
| `target` | `any` | `nil` | `phx-target` for every event. |
| `scroll_class` | `any` | `"max-h-96"` | The height of the box in which the rows scroll, under a heading that stays. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `col` (Required) | `label`, `key`, `kind`, `options`, `width`, `align` | A column. `:let` gives the row with what was typed in it. |

## Keyboard

Pattern: Grid

| Key | Action |
| --- | --- |
| `Tab` | Moves into the grid and out of it. While typing, keeps the value and goes to the next cell |
| `ArrowUp`, `ArrowDown`, `ArrowLeft`, `ArrowRight` | Move to the next cell; with `Shift` make the range larger; with `Control` go to the edge |
| `Home`, `End` | Move to the first or last cell of the row; with `Control` of the grid |
| `PageUp`, `PageDown` | Move ten rows |
| `Enter`, `F2` | Opens the cell for typing. While typing, `Enter` keeps the value and goes down |
| A letter or a digit | Starts typing in place of the value |
| `Escape` | Gives up what is being typed, or the range |
| `Space` | Turns a switch |
| `Delete`, `Backspace` | Clear the range |
| `Control+A` | Chooses every cell |
| `Control+C`, `Control+X`, `Control+V` | Copy, cut and paste the range |
| `Control+D` | Fills the range down from its first row |
| `Control+Z`, `Control+Y` | Undo and redo, also `Control+Shift+Z` |
