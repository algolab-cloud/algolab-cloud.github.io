# Filter Builder

Filters that a person puts together from a field, an operator and a value, shown as chips and sent as plain data.

```elixir
defmodule MyAppWeb.FilterBuilderBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FilterBuilder

  @invoices [
    %{number: "2041", tenant: "Amina Juma", status: "paid", amount: 450_000, due: "2026-10-05"},
    %{
      number: "2042",
      tenant: "Baraka Mushi",
      status: "overdue",
      amount: 320_000,
      due: "2026-10-05"
    },
    %{number: "2043", tenant: "Neema Paulo", status: "open", amount: 610_000, due: "2026-11-05"},
    %{number: "2044", tenant: "Juma Said", status: "overdue", amount: 275_000, due: "2026-11-05"},
    %{number: "2045", tenant: "Rehema Ally", status: "paid", amount: 540_000, due: "2026-12-05"}
  ]

  @impl true
  def mount(socket) do
    first = %{"id" => "first", "field" => "status", "operator" => "is", "value" => "overdue"}
    {:ok, assign(socket, filter: %{"match" => "all", "filters" => [first]}, tick: 0)}
  end

  @impl true
  def handle_event("filter", params, socket),
    do: {:noreply, assign(socket, filter: cast(params, fields()))}

  defp fields do
    [
      %{id: "tenant", label: "Tenant", type: "text", icon: "user"},
      %{
        id: "status",
        label: "Status",
        type: "select",
        icon: "circle-dashed",
        operators: ~w(is is_not any_of),
        options: Enum.map(~w(paid open overdue), &{status(&1), &1})
      },
      %{
        id: "amount",
        label: "Amount",
        type: "number",
        icon: "calculator",
        unit: "TZS",
        format: &money/1
      },
      %{id: "due", label: "Due date", type: "date", icon: "calendar"}
    ]
  end

  defp status("paid"), do: "Paid"
  defp status("open"), do: "Not paid yet"
  defp status("overdue"), do: "Overdue"

  # In an app this is a query; here the list is in memory.
  defp keep?(_invoice, %{"filters" => []}), do: true

  defp keep?(invoice, %{"match" => "any", "filters" => filters}),
    do: Enum.any?(filters, &fits?(invoice, &1))

  defp keep?(invoice, %{"filters" => filters}), do: Enum.all?(filters, &fits?(invoice, &1))

  defp fits?(invoice, %{"field" => "tenant", "operator" => operator, "value" => value}),
    do: compare(operator, String.downcase(invoice.tenant), value && String.downcase(value))

  defp fits?(invoice, %{"field" => "amount", "operator" => operator, "value" => value}),
    do: compare(operator, invoice.amount, number(value))

  defp fits?(invoice, %{"field" => field, "operator" => operator, "value" => value}),
    do: compare(operator, Map.fetch!(invoice, String.to_existing_atom(field)), value)

  defp compare("is", have, value), do: have == value
  defp compare("is_not", have, value), do: have != value
  defp compare("contains", have, value), do: String.contains?(have, value)
  defp compare("not_contains", have, value), do: not String.contains?(have, value)
  defp compare("starts_with", have, value), do: String.starts_with?(have, value)
  defp compare("any_of", have, values), do: have in values
  defp compare(operator, have, value) when operator in ~w(more after), do: have > value
  defp compare(operator, have, value) when operator in ~w(less before), do: have < value
  defp compare("between", have, [low, high]), do: have >= low and have <= high
  defp compare("empty", have, _value), do: have in [nil, ""]
  defp compare("not_empty", have, _value), do: have not in [nil, ""]

  defp number(values) when is_list(values), do: Enum.map(values, &number/1)
  defp number(nil), do: nil
  defp number(value), do: value |> Float.parse() |> elem(0)

  defp money(value) do
    value
    |> number()
    |> round()
    |> Integer.to_string()
    |> String.replace(~r/(?<=\d)(?=(\d{3})+$)/, ",")
  end

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns,
        fields: fields(),
        invoices: Enum.filter(@invoices, &keep?(&1, assigns.filter))
      )

    ~H"""
    <div id={@id} data-tick={@tick} class="grid w-full max-w-2xl gap-4">
      <.filter_builder
        id="invoices-filter"
        fields={@fields}
        value={@filter}
        on_change="filter"
        target={@myself}
      />
      <ul id="invoices" class="divide-y rounded-lg border text-sm">
        <li :for={invoice <- @invoices} class="flex items-center gap-4 px-4 py-2.5">
          <span class="text-muted-foreground tabular-nums">{invoice.number}</span>
          <span class="flex-1 truncate font-medium">{invoice.tenant}</span>
          <span class="text-muted-foreground max-sm:hidden">{status(invoice.status)}</span>
          <span class="tabular-nums">{money("#{invoice.amount}")}</span>
        </li>
        <li :if={@invoices == []} class="px-4 py-6 text-center text-muted-foreground">
          No invoice fits these filters.
        </li>
      </ul>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add filter_builder
```

## Usage

```heex
<.filter_builder
  id="invoices-filter"
  fields={[
    %{id: "tenant", label: "Tenant", type: "text"},
    %{id: "status", label: "Status", type: "select", options: [{"Paid", "paid"}, {"Overdue", "overdue"}]},
    %{id: "amount", label: "Amount", type: "number", unit: "TZS"}
  ]}
  value={@filter}
  on_change="filter"
/>
```

Keep the fields in one function, since the event needs them too.

```elixir
def handle_event("filter", params, socket) do
  {:noreply, assign(socket, :filter, cast(params, fields()))}
end
```

## Keep what cast gives back

The chips show what the server holds. If the event does not assign the new `value`, a filter does not appear. `cast/2` drops every field, operator and value that is not yours, so never build a query from the raw params.

## One fixed choice

For a filter with one field and a short list, `filter_chip/1` is simpler.

## Examples

### What the server gets

Plain data, ready for a query or an address. This server takes three filters at most, so a fourth does not stay.

```elixir
defmodule MyAppWeb.FilterBuilderUrl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FilterBuilder

  @impl true
  def mount(socket) do
    filters = [
      %{"id" => "a", "field" => "city", "operator" => "any_of", "value" => ["dar", "mwanza"]},
      %{"id" => "b", "field" => "rent", "operator" => "between", "value" => ["200000", "500000"]}
    ]

    {:ok, assign(socket, filter: %{"match" => "all", "filters" => filters})}
  end

  @impl true
  def handle_event("filter", params, socket) do
    filter = cast(params, fields())

    if length(filter["filters"]) <= 3,
      do: {:noreply, assign(socket, filter: filter)},
      else: {:noreply, socket}
  end

  defp fields do
    [
      %{
        id: "city",
        label: "City",
        type: "select",
        options: [
          {"Dar es Salaam", "dar"},
          {"Mwanza", "mwanza"},
          {"Arusha", "arusha"},
          {"Dodoma", "dodoma"}
        ]
      },
      %{id: "rent", label: "Monthly rent", type: "number"},
      %{id: "free", label: "Free now", type: "boolean"}
    ]
  end

  @impl true
  def render(assigns) do
    assigns = assign(assigns, fields: fields())

    ~H"""
    <div id={@id} class="grid w-full max-w-2xl gap-4">
      <.filter_builder
        id="rooms-filter"
        fields={@fields}
        value={@filter}
        on_change="filter"
        target={@myself}
        label="Filters for rooms"
      />
      <pre
        id={"#{@id}-kept"}
        tabindex="0"
        class="overflow-x-auto rounded-lg bg-muted p-4 text-xs whitespace-pre-wrap"
        phx-no-format
      >{inspect(@filter)}</pre>
    </div>
    """
  end
end
```

### Many fields and options

A long list of fields or options gets a search field of its own.

```elixir
defmodule MyAppWeb.FilterBuilderManyFields do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FilterBuilder

  @regions ~w(Arusha Dodoma Geita Iringa Kagera Katavi Kigoma Kilimanjaro Lindi Manyara Mara
              Mbeya Morogoro Mtwara Mwanza Njombe Pwani Rukwa Ruvuma Shinyanga Simiyu Singida
              Songwe Tabora Tanga)

  @impl true
  def mount(socket), do: {:ok, assign(socket, filter: %{})}

  @impl true
  def handle_event("filter", params, socket),
    do: {:noreply, assign(socket, filter: cast(params, fields()))}

  defp fields do
    [
      %{id: "region", label: "Region", type: "select", options: @regions},
      %{id: "name", label: "Name", type: "text"},
      %{id: "phone", label: "Phone", type: "text"},
      %{id: "email", label: "Email", type: "text"},
      %{id: "rooms", label: "Rooms", type: "number"},
      %{id: "floor", label: "Floor", type: "number"},
      %{id: "moved_in", label: "Moved in", type: "date"},
      %{id: "moved_out", label: "Moved out", type: "date"},
      %{id: "pets", label: "Has pets", type: "boolean"}
    ]
  end

  @impl true
  def render(assigns) do
    assigns = assign(assigns, fields: fields())

    ~H"""
    <div id={@id} class="w-full max-w-2xl">
      <.filter_builder
        id="people-filter"
        fields={@fields}
        value={@filter}
        on_change="filter"
        target={@myself}
        label="Filters for people"
      />
    </div>
    """
  end
end
```

### Small, plain and disabled

Smaller chips, a button text of your own, no choice between all and any, and one that is disabled.

```elixir
defmodule MyAppWeb.FilterBuilderOptions do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FilterBuilder

  @impl true
  def mount(socket) do
    filters = [
      %{"field" => "task", "operator" => "contains", "value" => "roof"},
      %{"field" => "done", "operator" => "is", "value" => "false"}
    ]

    {:ok, assign(socket, filter: %{"filters" => filters})}
  end

  @impl true
  def handle_event("filter", params, socket),
    do: {:noreply, assign(socket, filter: cast(params, fields()))}

  defp fields do
    [
      %{id: "task", label: "Task", type: "text", operators: ["contains"]},
      %{id: "done", label: "Finished", type: "boolean"}
    ]
  end

  @impl true
  def render(assigns) do
    assigns = assign(assigns, fields: fields())

    ~H"""
    <div id={@id} class="grid w-full max-w-2xl gap-6">
      <.filter_builder
        id="tasks-small"
        fields={@fields}
        value={@filter}
        on_change="filter"
        target={@myself}
        size="sm"
        match={false}
        clearable={false}
        add_text="Narrow down"
        label="Small"
      />
      <.filter_builder
        id="tasks-off"
        fields={@fields}
        value={@filter}
        on_change="filter"
        target={@myself}
        disabled
        label="Disabled"
      />
    </div>
    """
  end
end
```

### Right to left

The chips begin on the right, and the arrow back turns.

```elixir
defmodule MyAppWeb.FilterBuilderRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.FilterBuilder

  @fields [
    %{
      id: "status",
      label: "الحالة",
      type: "select",
      options: [{"مدفوع", "paid"}, {"متأخر", "late"}]
    },
    %{id: "name", label: "الاسم", type: "text"}
  ]

  @impl true
  def mount(socket) do
    first = %{"id" => "a", "field" => "status", "operator" => "is", "value" => "late"}
    {:ok, assign(socket, filter: %{"filters" => [first]})}
  end

  @impl true
  def handle_event("filter", params, socket),
    do: {:noreply, assign(socket, filter: cast(params, @fields))}

  @impl true
  def render(assigns) do
    assigns = assign(assigns, fields: @fields)

    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="w-full max-w-2xl">
      <.filter_builder
        id="rtl-filter"
        fields={@fields}
        value={@filter}
        on_change="filter"
        target={@myself}
        label="عوامل التصفية"
        add_text="إضافة عامل"
      />
    </div>
    """
  end
end
```

## About

Built on `popover` (`import "moja_ui/popover"`), with a small colocated hook for the steps.

    <.filter_builder id="invoices-filter" fields={fields()} value={@filter} on_change="filter" />

    def fields do
      [
        %{id: "tenant", label: "Tenant", type: "text"},
        %{id: "status", label: "Status", type: "select", options: [{"Paid", "paid"}, {"Overdue", "overdue"}]},
        %{id: "amount", label: "Amount", type: "number"},
        %{id: "due", label: "Due date", type: "date"}
      ]
    end

"Add filter" asks for the field, then the operator, then the value. Every filter becomes a chip: a press
on it changes it, the cross removes it. With two filters or more a list says whether all
of them must match, or any.

Where a filter is one fixed choice, `filter_chip` is simpler.

### The event

Each change sends one event with everything there is, as plain data:

    %{
      "id" => "invoices-filter",
      "match" => "all",
      "filters" => [
        %{"id" => "f1", "field" => "status", "operator" => "any_of", "value" => ["paid", "overdue"]},
        %{"id" => "f2", "field" => "amount", "operator" => "between", "value" => ["100", "500"]}
      ]
    }

It comes from a browser, so `cast/2` it first. That drops a filter with a field, an operator, an
option, a number or a date that is not yours, and puts a range the right way round. What it
returns is the `value` to keep, to put in the URL, or to turn into a query:

    def handle_event("filter", params, socket) do
      {:noreply, assign(socket, :filter, cast(params, fields()))}
    end

    defp where(query, %{"field" => "status", "operator" => "any_of", "value" => list}),
      do: from(i in query, where: i.status in ^list)

The chips are what the server holds. A filter it leaves out is not shown.

### Fields

A field is a map with `:id`, `:label` and `:type` (`text`, `number`, `date`, `select` or `boolean`), and
if you like:

- `:options` for `select`: texts, or `{label, value}`
- `:operators`: the ones to offer, instead of all that fit the type
- `:icon`: the name of an icon
- `:unit`: a text after a number, such as a currency
- `:format`: a function that writes a number or a date on the chip

The operators are `is`, `is_not`, `contains`, `not_contains`, `starts_with`, `more`, `less`, `before`,
`after`, `between` (two values), `any_of`, `none_of` (a list), `empty` and `not_empty` (no value).

## API Reference

### `<.filter_builder>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` |  |
| `fields` (Required) | `list` | `—` | The fields that can be filtered, as maps. See "Fields". |
| `value` | `map` | `%{}` | What `cast/2` returned: `%{"match" => "all", "filters" => [...]}`. |
| `on_change` (Required) | `any` | `—` | Event name or `%JS{}`; receives all the filters and `match`, after every change. See "The event". |
| `target` | `any` | `nil` | `phx-target` for `on_change`. |
| `size` | `"sm" \| "default"` | `"default"` | The height of the chips: 28 or 32 px. |
| `match` | `boolean` | `true` | Offers "all" or "any" when there are two filters or more. |
| `clearable` | `boolean` | `true` | Adds a button that takes all filters away. |
| `add_text` | `string` | `nil` | The text of the button. Defaults to the translated "Add filter". |
| `label` | `string` | `nil` | The accessible name. Defaults to the translated "Filters". |
| `disabled` | `boolean` | `false` |  |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## Keyboard

Pattern: Dialog (non-modal)

| Key | Action |
| --- | --- |
| `Enter`, `Space` | On a chip or on "Add filter": opens the steps. On a choice: takes it |
| `ArrowDown`, `ArrowUp` | Moves through the choices of a step |
| `Enter` | In a value: applies the filter |
| `Delete`, `Backspace` | On a chip: removes the filter |
| `Escape` | Closes the steps, with no change |
