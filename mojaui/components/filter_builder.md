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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"math"
	"slices"
	"strconv"
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openFilterBuilderBasic() Example {
	return &filterBuilderBasic{
		filter: ui.FilterState{
			Match: "all",
			Filters: []ui.FilterRule{
				{ID: "first", Field: "status", Operator: "is", Value: "overdue"},
			},
		},
	}
}

type filterBuilderBasic struct {
	filter ui.FilterState
	count  int
}

func (f *filterBuilderBasic) tick(n int) { f.count = n }

func (f *filterBuilderBasic) handle(e *Event) {
	if e.Name == "filter" {
		f.filter = ui.CastFilters(filterBuilderEventState(e), filterBuilderBasicFields(e.ctx))
	}
}

templ (f *filterBuilderBasic) view() {
	{{
		fields := filterBuilderBasicFields(ctx)
		var shown []filterBuilderInvoice
		for _, inv := range filterBuilderInvoices {
			if filterBuilderKeep(inv, f.filter) {
				shown = append(shown, inv)
			}
		}
	}}
	<div id="example" data-tick={ strconv.Itoa(f.count) } class="grid w-full max-w-2xl gap-4">
		@ui.FilterBuilder(ui.FilterBuilderProps{
			ID:       "invoices-filter",
			Fields:   fields,
			Value:    f.filter,
			OnChange: moja.Post("filter"),
		})
		<ul id="invoices" class="divide-y rounded-lg border text-sm">
			for _, inv := range shown {
				<li class="flex items-center gap-4 px-4 py-2.5">
					<span class="text-muted-foreground tabular-nums">{ inv.number }</span>
					<span class="flex-1 truncate font-medium">{ inv.tenant }</span>
					<span class="text-muted-foreground max-sm:hidden">{ filterBuilderStatusLabel(ctx, inv.status) }</span>
					<span class="tabular-nums">{ filterBuilderMoney(strconv.Itoa(inv.amount)) }</span>
				</li>
			}
			if len(shown) == 0 {
				<li class="px-4 py-6 text-center text-muted-foreground">
					No invoice fits these filters.
				</li>
			}
		</ul>
	</div>
}

func filterBuilderEventState(e *Event) ui.FilterState {
	var rules []ui.FilterRule
	_ = e.json("filters", &rules)
	return ui.FilterState{Match: e.get("match"), Filters: rules}
}

type filterBuilderInvoice struct {
	number, tenant, status, due string
	amount                      int
}

var filterBuilderInvoices = []filterBuilderInvoice{
	{number: "2041", tenant: "Amina Juma", status: "paid", amount: 450000, due: "2026-10-05"},
	{number: "2042", tenant: "Baraka Mushi", status: "overdue", amount: 320000, due: "2026-10-05"},
	{number: "2043", tenant: "Neema Paulo", status: "open", amount: 610000, due: "2026-11-05"},
	{number: "2044", tenant: "Juma Said", status: "overdue", amount: 275000, due: "2026-11-05"},
	{number: "2045", tenant: "Rehema Ally", status: "paid", amount: 540000, due: "2026-12-05"},
}

func filterBuilderMoney(val string) string {
	n, _ := strconv.ParseFloat(val, 64)
	s := strconv.Itoa(int(math.Round(n)))
	neg := ""
	if strings.HasPrefix(s, "-") {
		neg = "-"
		s = s[1:]
	}
	var parts []string
	for len(s) > 3 {
		parts = append(parts, s[len(s)-3:])
		s = s[:len(s)-3]
	}
	parts = append(parts, s)
	slices.Reverse(parts)
	return neg + strings.Join(parts, ",")
}

func filterBuilderStatusLabel(ctx context.Context, s string) string {
	switch s {
	case "paid":
		return "Paid"
	case "open":
		return "Not paid yet"
	default:
		return "Overdue"
	}
}

func filterBuilderBasicFields(ctx context.Context) []ui.FilterField {
	return []ui.FilterField{
		{ID: "tenant", Label: "Tenant", Type: "text", Icon: "user"},
		{
			ID:        "status",
			Label:     "Status",
			Type:      "select",
			Icon:      "circle-dashed",
			Operators: []string{"is", "is_not", "any_of"},
			Options: []ui.FilterOption{
				{Label: filterBuilderStatusLabel(ctx, "paid"), Value: "paid"},
				{Label: filterBuilderStatusLabel(ctx, "open"), Value: "open"},
				{Label: filterBuilderStatusLabel(ctx, "overdue"), Value: "overdue"},
			},
		},
		{
			ID:     "amount",
			Label:  "Amount",
			Type:   "number",
			Icon:   "calculator",
			Unit:   "TZS",
			Format: filterBuilderMoney,
		},
		{ID: "due", Label: "Due date", Type: "date", Icon: "calendar"},
	}
}

func filterBuilderKeep(inv filterBuilderInvoice, state ui.FilterState) bool {
	if len(state.Filters) == 0 {
		return true
	}
	if state.Match == "any" {
		for _, r := range state.Filters {
			if filterBuilderFits(inv, r) {
				return true
			}
		}
		return false
	}
	for _, r := range state.Filters {
		if !filterBuilderFits(inv, r) {
			return false
		}
	}
	return true
}

func filterBuilderFits(inv filterBuilderInvoice, r ui.FilterRule) bool {
	if r.Field == "amount" {
		have := float64(inv.amount)
		switch r.Operator {
		case "empty":
			return false
		case "not_empty":
			return true
		case "between":
			if pair, ok := r.Value.([]string); ok && len(pair) == 2 {
				lo, _ := strconv.ParseFloat(pair[0], 64)
				hi, _ := strconv.ParseFloat(pair[1], 64)
				return have >= lo && have <= hi
			}
			return false
		default:
			s, _ := r.Value.(string)
			want, _ := strconv.ParseFloat(s, 64)
			switch r.Operator {
			case "is":
				return have == want
			case "is_not":
				return have != want
			case "more":
				return have > want
			case "less":
				return have < want
			}
			return false
		}
	}
	var have string
	switch r.Field {
	case "tenant":
		have = strings.ToLower(inv.tenant)
	case "status":
		have = inv.status
	case "due":
		have = inv.due
	}
	switch r.Operator {
	case "empty":
		return have == ""
	case "not_empty":
		return have != ""
	case "any_of":
		if list, ok := r.Value.([]string); ok {
			return slices.Contains(list, have)
		}
		return false
	case "between":
		if pair, ok := r.Value.([]string); ok && len(pair) == 2 {
			return have >= pair[0] && have <= pair[1]
		}
		return false
	default:
		want, _ := r.Value.(string)
		if r.Field == "tenant" {
			want = strings.ToLower(want)
		}
		switch r.Operator {
		case "is":
			return have == want
		case "is_not":
			return have != want
		case "contains":
			return strings.Contains(have, want)
		case "not_contains":
			return !strings.Contains(have, want)
		case "starts_with":
			return strings.HasPrefix(have, want)
		case "after":
			return have > want
		case "before":
			return have < want
		}
		return false
	}
}
```

## Installation

```bash
mix moja_ui.add filter_builder
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"strconv"
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openFilterBuilderUrl() Example {
	return &filterBuilderURL{
		filter: ui.FilterState{
			Match: "all",
			Filters: []ui.FilterRule{
				{ID: "a", Field: "city", Operator: "any_of", Value: []string{"dar", "mwanza"}},
				{ID: "b", Field: "rent", Operator: "between", Value: []string{"200000", "500000"}},
			},
		},
	}
}

type filterBuilderURL struct{ filter ui.FilterState }

func (f *filterBuilderURL) handle(e *Event) {
	if e.Name == "filter" {
		next := ui.CastFilters(filterBuilderEventState(e), filterBuilderURLFields(e.ctx))
		if len(next.Filters) <= 3 {
			f.filter = next
		}
	}
}

templ (f *filterBuilderURL) view() {
	<div id="example" class="grid w-full max-w-2xl gap-4">
		@ui.FilterBuilder(ui.FilterBuilderProps{
			ID:       "rooms-filter",
			Fields:   filterBuilderURLFields(ctx),
			Value:    f.filter,
			OnChange: moja.Post("filter"),
			Label:    "Filters for rooms",
		})
		<pre
			id="example-kept"
			tabindex="0"
			class="overflow-x-auto rounded-lg bg-muted p-4 text-xs whitespace-pre-wrap"
		>{ filterBuilderInspect(f.filter) }</pre>
	</div>
}

func filterBuilderEventState(e *Event) ui.FilterState {
	var rules []ui.FilterRule
	_ = e.json("filters", &rules)
	return ui.FilterState{Match: e.get("match"), Filters: rules}
}

func filterBuilderURLFields(ctx context.Context) []ui.FilterField {
	return []ui.FilterField{
		{
			ID: "city", Label: "City", Type: "select",
			Options: []ui.FilterOption{
				{Label: "Dar es Salaam", Value: "dar"},
				{Label: "Mwanza", Value: "mwanza"},
				{Label: "Arusha", Value: "arusha"},
				{Label: "Dodoma", Value: "dodoma"},
			},
		},
		{ID: "rent", Label: "Monthly rent", Type: "number"},
		{ID: "free", Label: "Free now", Type: "boolean"},
	}
}

func filterBuilderInspect(s ui.FilterState) string {
	match := s.Match
	if match == "" {
		match = "all"
	}
	var b strings.Builder
	b.WriteString(`%{"filters" => [`)
	for i, r := range s.Filters {
		if i > 0 {
			b.WriteString(", ")
		}
		b.WriteString(`%{"field" => `)
		b.WriteString(strconv.Quote(r.Field))
		b.WriteString(`, "id" => `)
		b.WriteString(strconv.Quote(r.ID))
		b.WriteString(`, "operator" => `)
		b.WriteString(strconv.Quote(r.Operator))
		b.WriteString(`, "value" => `)
		switch v := r.Value.(type) {
		case nil:
			b.WriteString("nil")
		case string:
			b.WriteString(strconv.Quote(v))
		case []string:
			b.WriteByte('[')
			for j, item := range v {
				if j > 0 {
					b.WriteString(", ")
				}
				b.WriteString(strconv.Quote(item))
			}
			b.WriteByte(']')
		}
		b.WriteByte('}')
	}
	b.WriteString(`], "match" => `)
	b.WriteString(strconv.Quote(match))
	b.WriteByte('}')
	return b.String()
}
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openFilterBuilderManyFields() Example { return &filterBuilderMany{} }

type filterBuilderMany struct{ filter ui.FilterState }

func (f *filterBuilderMany) handle(e *Event) {
	if e.Name == "filter" {
		f.filter = ui.CastFilters(filterBuilderEventState(e), filterBuilderManyFields(e.ctx))
	}
}

templ (f *filterBuilderMany) view() {
	<div id="example" class="w-full max-w-2xl">
		@ui.FilterBuilder(ui.FilterBuilderProps{
			ID:       "people-filter",
			Fields:   filterBuilderManyFields(ctx),
			Value:    f.filter,
			OnChange: moja.Post("filter"),
			Label:    "Filters for people",
		})
	</div>
}

func filterBuilderEventState(e *Event) ui.FilterState {
	var rules []ui.FilterRule
	_ = e.json("filters", &rules)
	return ui.FilterState{Match: e.get("match"), Filters: rules}
}

var filterBuilderRegions = []string{
	"Arusha", "Dodoma", "Geita", "Iringa", "Kagera", "Katavi", "Kigoma", "Kilimanjaro",
	"Lindi", "Manyara", "Mara", "Mbeya", "Morogoro", "Mtwara", "Mwanza", "Njombe",
	"Pwani", "Rukwa", "Ruvuma", "Shinyanga", "Simiyu", "Singida", "Songwe", "Tabora", "Tanga",
}

func filterBuilderManyFields(ctx context.Context) []ui.FilterField {
	regionOpts := make([]ui.FilterOption, len(filterBuilderRegions))
	for i, r := range filterBuilderRegions {
		regionOpts[i] = ui.FilterOption{Label: r, Value: r}
	}
	return []ui.FilterField{
		{ID: "region", Label: "Region", Type: "select", Options: regionOpts},
		{ID: "name", Label: "Name", Type: "text"},
		{ID: "phone", Label: "Phone", Type: "text"},
		{ID: "email", Label: "Email", Type: "text"},
		{ID: "rooms", Label: "Rooms", Type: "number"},
		{ID: "floor", Label: "Floor", Type: "number"},
		{ID: "moved_in", Label: "Moved in", Type: "date"},
		{ID: "moved_out", Label: "Moved out", Type: "date"},
		{ID: "pets", Label: "Has pets", Type: "boolean"},
	}
}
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openFilterBuilderOptions() Example {
	return &filterBuilderOptions{
		filter: ui.FilterState{
			Match: "all",
			Filters: []ui.FilterRule{
				{Field: "task", Operator: "contains", Value: "roof"},
				{Field: "done", Operator: "is", Value: "false"},
			},
		},
	}
}

type filterBuilderOptions struct{ filter ui.FilterState }

func (f *filterBuilderOptions) handle(e *Event) {
	if e.Name == "filter" {
		f.filter = ui.CastFilters(filterBuilderEventState(e), filterBuilderOptionFields(e.ctx))
	}
}

templ (f *filterBuilderOptions) view() {
	{{ fields := filterBuilderOptionFields(ctx) }}
	<div id="example" class="grid w-full max-w-2xl gap-6">
		@ui.FilterBuilder(ui.FilterBuilderProps{
			ID:           "tasks-small",
			Fields:       fields,
			Value:        f.filter,
			OnChange:     moja.Post("filter"),
			Size:         "sm",
			HideMatch:    true,
			NotClearable: true,
			AddText:      "Narrow down",
			Label:        "Small",
		})
		@ui.FilterBuilder(ui.FilterBuilderProps{
			ID:       "tasks-off",
			Fields:   fields,
			Value:    f.filter,
			OnChange: moja.Post("filter"),
			Disabled: true,
			Label:    "Disabled",
		})
	</div>
}

func filterBuilderEventState(e *Event) ui.FilterState {
	var rules []ui.FilterRule
	_ = e.json("filters", &rules)
	return ui.FilterState{Match: e.get("match"), Filters: rules}
}

func filterBuilderOptionFields(ctx context.Context) []ui.FilterField {
	return []ui.FilterField{
		{ID: "task", Label: "Task", Type: "text", Operators: []string{"contains"}},
		{ID: "done", Label: "Finished", Type: "boolean"},
	}
}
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openFilterBuilderRtl() Example {
	return &filterBuilderRTL{
		filter: ui.FilterState{
			Match: "all",
			Filters: []ui.FilterRule{
				{ID: "a", Field: "status", Operator: "is", Value: "late"},
			},
		},
	}
}

type filterBuilderRTL struct{ filter ui.FilterState }

func (f *filterBuilderRTL) handle(e *Event) {
	if e.Name == "filter" {
		f.filter = ui.CastFilters(filterBuilderEventState(e), filterBuilderRTLFields)
	}
}

templ (f *filterBuilderRTL) view() {
	<div id="example" dir="rtl" lang="ar" class="w-full max-w-2xl">
		@ui.FilterBuilder(ui.FilterBuilderProps{
			ID:       "rtl-filter",
			Fields:   filterBuilderRTLFields,
			Value:    f.filter,
			OnChange: moja.Post("filter"),
			Label:    "عوامل التصفية",
			AddText:  "إضافة عامل",
		})
	</div>
}

func filterBuilderEventState(e *Event) ui.FilterState {
	var rules []ui.FilterRule
	_ = e.json("filters", &rules)
	return ui.FilterState{Match: e.get("match"), Filters: rules}
}

var filterBuilderRTLFields = []ui.FilterField{
	{
		ID: "status", Label: "الحالة", Type: "select",
		Options: []ui.FilterOption{{Label: "مدفوع", Value: "paid"}, {Label: "متأخر", Value: "late"}},
	},
	{ID: "name", Label: "الاسم", Type: "text"},
}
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

## API Reference (Go)

### `ui.FilterBuilder`

`FilterBuilder(p FilterBuilderProps)`

FilterBuilder lets a person build filters step by step: field, operator, value.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Fields` | `[]FilterField` | Fields are the filterable fields. |
| `Value` | `FilterState` | Value is the current FilterState (validated against Fields). |
| `OnChange` | `moja.JS` | OnChange runs after every filter change with id, match and filters. |
| `Size` | `string` | default (h-8) or sm (h-7). |
| `HideMatch` | `bool` | HideMatch hides the "All of these" / "Any of these" selector. |
| `NotClearable` | `bool` | NotClearable hides the "Clear filters" button. |
| `AddText` | `string` | AddText replaces the default "Add filter" button label. |
| `Label` | `string` | Label is the accessible name; defaults to "Filters". |
| `Disabled` | `bool` | Whether it is switched off. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.FilterField`

FilterField describes one field that can be filtered in a FilterBuilder.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Label` | `string` |  |
| `Type` | `string` | text, number, date, select or boolean. |
| `Operators` | `[]string` |  |
| `Options` | `[]FilterOption` |  |
| `Icon` | `string` |  |
| `Unit` | `string` |  |
| `Format` | `func(string) string` |  |

### `ui.FilterOption`

FilterOption is one choice for a select or boolean FilterField.

| Field | Type | Description |
| --- | --- | --- |
| `Label` | `string` |  |
| `Value` | `string` |  |

### `ui.FilterState`

FilterState is the full state of a FilterBuilder.

| Field | Type | Description |
| --- | --- | --- |
| `Match` | `string` |  |
| `Filters` | `[]FilterRule` |  |

### `ui.FilterRule`

FilterRule is one active filter. Value is nil (empty/not_empty), a string (single value), or []string (between, any_of, none_of).

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Field` | `string` |  |
| `Operator` | `string` |  |
| `Value` | `any` |  |

### `ui.CastFilters`

`CastFilters(state FilterState, fields []FilterField) FilterState`

CastFilters validates and normalizes state against fields, dropping unknown fields, operators, options, invalid numbers/dates or empty values.

## Keyboard

Pattern: Dialog (non-modal)

| Key | Action |
| --- | --- |
| `Enter`, `Space` | On a chip or on "Add filter": opens the steps. On a choice: takes it |
| `ArrowDown`, `ArrowUp` | Moves through the choices of a step |
| `Enter` | In a value: applies the filter |
| `Delete`, `Backspace` | On a chip: removes the filter |
| `Escape` | Closes the steps, with no change |
