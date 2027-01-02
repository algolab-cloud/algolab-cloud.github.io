# Filter Builder

Vichujio ambavyo mtu anaviunda kwa sehemu, kilinganishi na thamani, vinavyoonyeshwa kama lebo na kutumwa kama data ya kawaida.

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

## Usakinishaji

```bash
mix moja_ui.add filter_builder
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.filter_builder
  id="invoices-filter"
  fields={[
    %{id: "tenant", label: "Mpangaji", type: "text"},
    %{id: "status", label: "Hali", type: "select", options: [{"Imelipwa", "paid"}, {"Imechelewa", "overdue"}]},
    %{id: "amount", label: "Kiasi", type: "number", unit: "TZS"}
  ]}
  value={@filter}
  on_change="filter"
/>
```

Weka sehemu za kuchuja kwenye function moja, kwa sababu tukio linazihitaji pia.

```elixir
def handle_event("filter", params, socket) do
  {:noreply, assign(socket, :filter, cast(params, fields()))}
end
```

## Hifadhi kinachorudishwa na cast

Vichujio vinavyoonekana ni vile ambavyo seva inavyo. Tukio lisipoweka `value` mpya, kichujio hakionekani. `cast/2` inaondoa kila sehemu, kiendeshi na thamani isiyo yako, kwa hiyo usitengeneze query kutoka kwenye params ghafi.

## Chaguo moja lisilobadilika

Kwa kichujio chenye sehemu moja na orodha fupi, `filter_chip/1` ni rahisi zaidi.

## Mifano

### Seva inapata nini

Data ya kawaida, tayari kwa hoja au anwani. Seva hii inapokea vichujio vitatu tu, kwa hiyo cha nne hakibaki.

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

### Sehemu na chaguo nyingi

Orodha ndefu ya sehemu au chaguo inapata sehemu yake ya kutafuta.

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

### Ndogo, rahisi na iliyozimwa

Lebo ndogo zaidi, maandishi yako ya kitufe, bila uchaguzi kati ya zote na yoyote, na moja iliyozimwa.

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

### Kulia kwenda kushoto

Lebo zinaanzia kulia, na mshale wa kurudi unageuka.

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

## Kuhusu

Kimejengwa juu ya `popover` (`import "moja_ui/popover"`), na hook ndogo ya ndani kwa hatua.

```heex
<.filter_builder id="invoices-filter" fields={fields()} value={@filter} on_change="filter" />
```

```elixir
def fields do
  [
    %{id: "tenant", label: "Mpangaji", type: "text"},
    %{id: "status", label: "Hali", type: "select", options: [{"Imelipwa", "paid"}, {"Imechelewa", "overdue"}]},
    %{id: "amount", label: "Kiasi", type: "number"},
    %{id: "due", label: "Tarehe ya mwisho", type: "date"}
  ]
end
```

"Ongeza kichujio" inauliza sehemu, kisha kilinganishi, kisha thamani. Kila kichujio kinakuwa lebo: kuibonyeza kunaibadilisha, msalaba unaiondoa. Kukiwa na vichujio viwili au zaidi, orodha inasema kama vyote lazima vilingane, au chochote.

Pale kichujio ni uchaguzi mmoja tu, `filter_chip` ni rahisi zaidi.

### Tukio

Kila badiliko linatuma tukio moja lenye kila kitu, kama data ya kawaida:

```elixir
%{
  "id" => "invoices-filter",
  "match" => "all",
  "filters" => [
    %{"id" => "f1", "field" => "status", "operator" => "any_of", "value" => ["paid", "overdue"]},
    %{"id" => "f2", "field" => "amount", "operator" => "between", "value" => ["100", "500"]}
  ]
}
```

Linatoka kwenye kivinjari, kwa hiyo lipitishe `cast/2` kwanza. Hiyo inaondoa kichujio chenye sehemu, kilinganishi, chaguo, namba au tarehe isiyo yako, na kupanga masafa kwa mpangilio sahihi. Inachorudisha ndicho `value` ya kuhifadhi, kuweka kwenye URL, au kugeuza kuwa hoja:

```elixir
def handle_event("filter", params, socket) do
  {:noreply, assign(socket, :filter, cast(params, fields()))}
end
```

Lebo ni kile ambacho seva inashikilia. Kichujio ambacho inakiacha hakionyeshwi.

### Sehemu

Sehemu ni map yenye `:id`, `:label` na `:type` (`text`, `number`, `date`, `select` au `boolean`), na ukipenda:

- `:options` kwa `select`: maandishi, au `{label, value}`
- `:operators`: vya kutoa, badala ya vyote vinavyofaa aina hiyo
- `:icon`: jina la ikoni
- `:unit`: maandishi baada ya namba, kama sarafu
- `:format`: function inayoandika namba au tarehe kwenye lebo

Vilinganishi ni `is`, `is_not`, `contains`, `not_contains`, `starts_with`, `more`, `less`, `before`, `after`, `between` (thamani mbili), `any_of`, `none_of` (orodha), `empty` na `not_empty` (bila thamani).

## Marejeo ya API

### `<.filter_builder>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | inahitajika. |
| `fields` (Inahitajika) | `list` | `—` | sehemu zinazoweza kuchujwa, kama map. Tazama "Sehemu". |
| `value` | `map` | `%{}` | kile `cast/2` ilichorudisha: `%{"match" => "all", "filters" => [...]}`. |
| `on_change` (Inahitajika) | `any` | `—` | jina la tukio au `%JS{}`; hupokea vichujio vyote na `match`, baada ya kila badiliko. |
| `target` | `any` | `nil` | `phx-target` ya `on_change`. |
| `size` | `"sm" \| "default"` | `"default"` | urefu wa lebo: pikseli 28 au 32. |
| `match` | `boolean` | `true` | hutoa "zote" au "yoyote" kukiwa na vichujio viwili au zaidi. |
| `clearable` | `boolean` | `true` | huongeza kitufe kinachoondoa vichujio vyote. |
| `add_text` | `string` | `nil` | maandishi ya kitufe. Kawaida ni "Ongeza kichujio". |
| `label` | `string` | `nil` | jina la kisoma skrini. Kawaida ni "Vichujio". |
| `disabled` | `boolean` | `false` | imezimwa. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

## Marejeo ya API (Go)

### `ui.FilterBuilder`

`FilterBuilder(p FilterBuilderProps)`

FilterBuilder lets a person build filters step by step: field, operator, value.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | inahitajika. |
| `Fields` | `[]FilterField` | Fields are the filterable fields. |
| `Value` | `FilterState` | Value is the current FilterState (validated against Fields). |
| `OnChange` | `moja.JS` | OnChange runs after every filter change with id, match and filters. |
| `Size` | `string` | urefu wa lebo: pikseli 28 au 32. |
| `HideMatch` | `bool` | HideMatch hides the "All of these" / "Any of these" selector. |
| `NotClearable` | `bool` | NotClearable hides the "Clear filters" button. |
| `AddText` | `string` | maandishi ya kitufe. Kawaida ni "Ongeza kichujio". |
| `Label` | `string` | jina la kisoma skrini. Kawaida ni "Vichujio". |
| `Disabled` | `bool` | imezimwa. |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.FilterField`

FilterField describes one field that can be filtered in a FilterBuilder.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Label` | `string` |  |
| `Type` | `string` | text, number, date, select or boolean. |
| `Operators` | `[]string` |  |
| `Options` | `[]FilterOption` |  |
| `Icon` | `string` |  |
| `Unit` | `string` |  |
| `Format` | `func(string) string` |  |

### `ui.FilterOption`

FilterOption is one choice for a select or boolean FilterField.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Label` | `string` |  |
| `Value` | `string` |  |

### `ui.FilterState`

FilterState is the full state of a FilterBuilder.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Match` | `string` |  |
| `Filters` | `[]FilterRule` |  |

### `ui.FilterRule`

FilterRule is one active filter. Value is nil (empty/not_empty), a string (single value), or []string (between, any_of, none_of).

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Field` | `string` |  |
| `Operator` | `string` |  |
| `Value` | `any` |  |

### `ui.CastFilters`

`CastFilters(state FilterState, fields []FilterField) FilterState`

CastFilters validates and normalizes state against fields, dropping unknown fields, operators, options, invalid numbers/dates or empty values.

## Kibodi

Mtindo: Dialog (non-modal)

| Kitufe | Kitendo |
| --- | --- |
| `Enter`, `Space` | Kwenye lebo au "Ongeza kichujio": hufungua hatua. Kwenye chaguo: hulichukua |
| `ArrowDown`, `ArrowUp` | Hupita kwenye chaguo za hatua |
| `Enter` | Kwenye thamani: hutumia kichujio |
| `Delete`, `Backspace` | Kwenye lebo: huondoa kichujio |
| `Escape` | Hufunga hatua, bila badiliko |
