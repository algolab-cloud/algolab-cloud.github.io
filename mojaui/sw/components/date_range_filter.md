# Date Range Filter

Kichagua kipindi chenye tarehe za kuanzia na hadi kwa kipindi maalum, kwenye safu moja ya zana.

```elixir
defmodule MyAppWeb.DateRangeFilterBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DateRangeFilter
  alias MyAppWeb.Components.UI.Calendar

  def mount(socket) do
    {:ok,
     assign(socket,
       tick: 0,
       preset: "last_month",
       from: ~D[2026-09-01],
       to: ~D[2026-09-30],
       event_count: 0
     )}
  end

  def handle_event("date_range", %{"date_range" => params}, socket) do
    preset = params["range"] || socket.assigns.preset

    {from, to} =
      case preset do
        "this_month" -> {~D[2026-10-01], ~D[2026-10-31]}
        "last_month" -> {~D[2026-09-01], ~D[2026-09-30]}
        _ -> {parse(params["from"], socket.assigns.from), parse(params["to"], socket.assigns.to)}
      end

    {:noreply,
     assign(socket,
       preset: preset,
       from: from,
       to: to,
       event_count: socket.assigns.event_count + 1
     )}
  end

  defp in_words(date), do: Calendar.format_date(Date.to_iso8601(date), Calendar.date_pattern())

  defp parse(nil, default), do: default

  defp parse(iso, default) do
    case Date.from_iso8601(iso) do
      {:ok, d} -> d
      _ -> default
    end
  end

  def render(assigns) do
    assigns =
      assign(assigns,
        options: [
          {"This month", "this_month"},
          {"Last month", "last_month"},
          {"Custom", "custom"}
        ]
      )

    ~H"""
    <div id={@id} class="p-6">
      <.date_range_filter
        id="range-filter"
        preset={@preset}
        from={@from}
        to={@to}
        options={@options}
        summary={"#{in_words(@from)} - #{in_words(@to)}"}
        on_change="date_range"
        target={@myself}
      />
      <p id="range-state" class="mt-4 text-sm text-muted-foreground">
        {@preset} {@from} {@to}
      </p>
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
	"time"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDateRangeFilterBasic() Example {
	return &dateRangeFilterBasic{
		preset: "last_month",
		from:   "2026-09-01",
		to:     "2026-09-30",
	}
}

type dateRangeFilterBasic struct {
	preset     string
	from       string
	to         string
	eventCount int
}

func (d *dateRangeFilterBasic) handle(e *Event) {
	if e.Name != "date_range" {
		return
	}
	if v := e.get("date_range[range]"); v != "" {
		d.preset = v
	}
	switch d.preset {
	case "this_month":
		d.from, d.to = "2026-10-01", "2026-10-31"
	case "last_month":
		d.from, d.to = "2026-09-01", "2026-09-30"
	default:
		d.from = dateRangeFilterParseOr(e.get("date_range[from]"), d.from)
		d.to = dateRangeFilterParseOr(e.get("date_range[to]"), d.to)
	}
	d.eventCount++
}

templ (d *dateRangeFilterBasic) view() {
	{{
		options := []ui.SelectOption{
			{Label: "This month", Value: "this_month"},
			{Label: "Last month", Value: "last_month"},
			{Label: "Custom", Value: "custom"},
		}
		summary := dateRangeFilterInWords(ctx, d.from) + " - " + dateRangeFilterInWords(ctx, d.to)
	}}
	<div id="example" class="p-6">
		@ui.DateRangeFilter(ui.DateRangeFilterProps{
			ID:       "range-filter",
			Preset:   d.preset,
			From:     d.from,
			To:       d.to,
			Options:  options,
			Summary:  summary,
			OnChange: moja.Post("date_range"),
		})
		<p id="range-state" class="mt-4 text-sm text-muted-foreground">
			{ d.preset } { d.from } { d.to }
		</p>
	</div>
}

var dateRangeFilterMonths = [...]string{
	"January", "February", "March", "April", "May", "June",
	"July", "August", "September", "October", "November", "December",
}

func dateRangeFilterInWords(ctx context.Context, iso string) string {
	t, err := time.Parse("2006-01-02", iso)
	if err != nil {
		return ""
	}
	r := strings.NewReplacer(
		"{month}", moja.T(ctx, dateRangeFilterMonths[t.Month()-1]),
		"{day}", strconv.Itoa(t.Day()),
		"{year}", strconv.Itoa(t.Year()),
	)
	return r.Replace(moja.T(ctx, "{month} {day}, {year}"))
}

func dateRangeFilterParseOr(iso, fallback string) string {
	if len(iso) == 10 {
		if t, err := time.Parse("2006-01-02", iso); err == nil {
			return t.Format("2006-01-02")
		}
	}
	return fallback
}
```

## Usakinishaji

```bash
mix moja_ui.add date_range_filter
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.date_range_filter
  id="range"
  preset={@preset}
  from={@from}
  to={@to}
  options={[{"Mwezi huu", "month"}, {"Maalum", "custom"}]}
  on_change="range"
/>
```

Seva inageuza chaguo kuwa `from` na `to`.

## Ufikikaji

Kila kidhibiti kina jina lake; fanya `summary` iwe fupi.

## Mifano

### Kipindi maalum

Vichagua viwili vinawekeana mipaka ili kipindi kisirudi nyuma.

```elixir
defmodule MyAppWeb.DateRangeFilterCustom do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DateRangeFilter

  def mount(socket), do: {:ok, assign(socket, tick: 0, preset: "custom")}

  def handle_event("range", %{"date_range" => params}, socket),
    do: {:noreply, assign(socket, :preset, params["range"] || socket.assigns.preset)}

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.date_range_filter
        id="date-range-custom"
        preset={@preset}
        from={~D[2027-03-01]}
        to={~D[2027-03-31]}
        options={[
          {"Today", "today"},
          {"This week", "week"},
          {"This month", "month"},
          {"Custom", "custom"}
        ]}
        on_change="range"
        target={@myself}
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

func openDateRangeFilterCustom() Example {
	return &dateRangeFilterSimple{
		id:     "date-range-custom",
		preset: "custom",
	}
}

type dateRangeFilterSimple struct {
	id      string
	preset  string
	rtl     bool
	summary bool
}

func (d *dateRangeFilterSimple) handle(e *Event) {
	if e.Name == "range" {
		if v := e.get("date_range[range]"); v != "" {
			d.preset = v
		}
	}
}

templ (d *dateRangeFilterSimple) view() {
	{{
		options := []ui.SelectOption{
			{Label: "Today", Value: "today"},
			{Label: "This week", Value: "week"},
			{Label: "This month", Value: "month"},
			{Label: "Custom", Value: "custom"},
		}
		summary := ""
		if d.summary {
			summary = "1 to 31 March 2027"
		}
	}}
	<div
		id="example"
		if d.rtl {
			dir="rtl"
		}
		class="p-6"
	>
		@ui.DateRangeFilter(ui.DateRangeFilterProps{
			ID:       d.id,
			Preset:   d.preset,
			From:     "2027-03-01",
			To:       "2027-03-31",
			Options:  options,
			Summary:  summary,
			OnChange: moja.Post("range"),
		})
	</div>
}
```

### Na muhtasari

Kipindi kikiandikwa kwa maneno baada ya vidhibiti.

```elixir
defmodule MyAppWeb.DateRangeFilterSummary do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DateRangeFilter

  def mount(socket), do: {:ok, assign(socket, tick: 0, preset: "month")}

  def handle_event("range", %{"date_range" => params}, socket),
    do: {:noreply, assign(socket, :preset, params["range"] || socket.assigns.preset)}

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6">
      <.date_range_filter
        id="date-range-summary"
        preset={@preset}
        from={~D[2027-03-01]}
        to={~D[2027-03-31]}
        options={[
          {"Today", "today"},
          {"This week", "week"},
          {"This month", "month"},
          {"Custom", "custom"}
        ]}
        summary="1 to 31 March 2027"
        on_change="range"
        target={@myself}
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

func openDateRangeFilterSummary() Example {
	return &dateRangeFilterSimple{
		id:      "date-range-summary",
		preset:  "month",
		summary: true,
	}
}

type dateRangeFilterSimple struct {
	id      string
	preset  string
	rtl     bool
	summary bool
}

func (d *dateRangeFilterSimple) handle(e *Event) {
	if e.Name == "range" {
		if v := e.get("date_range[range]"); v != "" {
			d.preset = v
		}
	}
}

templ (d *dateRangeFilterSimple) view() {
	{{
		options := []ui.SelectOption{
			{Label: "Today", Value: "today"},
			{Label: "This week", Value: "week"},
			{Label: "This month", Value: "month"},
			{Label: "Custom", Value: "custom"},
		}
		summary := ""
		if d.summary {
			summary = "1 to 31 March 2027"
		}
	}}
	<div
		id="example"
		if d.rtl {
			dir="rtl"
		}
		class="p-6"
	>
		@ui.DateRangeFilter(ui.DateRangeFilterProps{
			ID:       d.id,
			Preset:   d.preset,
			From:     "2027-03-01",
			To:       "2027-03-31",
			Options:  options,
			Summary:  summary,
			OnChange: moja.Post("range"),
		})
	</div>
}
```

### Kulia kwenda kushoto

Vidhibiti vinaanzia kulia.

```elixir
defmodule MyAppWeb.DateRangeFilterRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DateRangeFilter

  def mount(socket), do: {:ok, assign(socket, tick: 0, preset: "month")}

  def handle_event("range", %{"date_range" => params}, socket),
    do: {:noreply, assign(socket, :preset, params["range"] || socket.assigns.preset)}

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="p-6">
      <.date_range_filter
        id="date-range-rtl"
        preset={@preset}
        from={~D[2027-03-01]}
        to={~D[2027-03-31]}
        options={[
          {"Today", "today"},
          {"This week", "week"},
          {"This month", "month"},
          {"Custom", "custom"}
        ]}
        on_change="range"
        target={@myself}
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

func openDateRangeFilterRtl() Example {
	return &dateRangeFilterSimple{
		id:     "date-range-rtl",
		preset: "month",
		rtl:    true,
	}
}

type dateRangeFilterSimple struct {
	id      string
	preset  string
	rtl     bool
	summary bool
}

func (d *dateRangeFilterSimple) handle(e *Event) {
	if e.Name == "range" {
		if v := e.get("date_range[range]"); v != "" {
			d.preset = v
		}
	}
}

templ (d *dateRangeFilterSimple) view() {
	{{
		options := []ui.SelectOption{
			{Label: "Today", Value: "today"},
			{Label: "This week", Value: "week"},
			{Label: "This month", Value: "month"},
			{Label: "Custom", Value: "custom"},
		}
		summary := ""
		if d.summary {
			summary = "1 to 31 March 2027"
		}
	}}
	<div
		id="example"
		if d.rtl {
			dir="rtl"
		}
		class="p-6"
	>
		@ui.DateRangeFilter(ui.DateRangeFilterProps{
			ID:       d.id,
			Preset:   d.preset,
			From:     "2027-03-01",
			To:       "2027-03-31",
			Options:  options,
			Summary:  summary,
			OnChange: moja.Post("range"),
		})
	</div>
}
```

## Kuhusu

Kimejengwa juu ya `select` na `date_picker`. Kichagua cha vipindi vilivyowekwa (Mwezi huu, Mwezi uliopita, ..., Maalum), tarehe za kuanzia na hadi kipindi kikiwa `custom`, na `summary` inayoonyesha kipindi kwa maneno. Kila badiliko hutuma `on_change` na `%{"date_range" => %{"range" => ..., "from" => ..., "to" => ...}}`; kipindi kinakaa kwenye URL, si hapa.

## Marejeo ya API

### `<.date_range_filter>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | kitambulisho. |
| `preset` (Inahitajika) | `string` | `—` | thamani ya kipindi kilichochaguliwa. `"custom"` huonyesha vichagua tarehe. |
| `from` | `any` | `nil` | siku ya kwanza, `Date` au maandishi ya ISO. |
| `to` | `any` | `nil` | siku ya mwisho, `Date` au maandishi ya ISO. |
| `options` (Inahitajika) | `list` | `—` | vipindi vya `{jina, thamani}`, `custom` ikiwemo. |
| `summary` | `string` | `nil` | kipindi kwa maneno, huonyeshwa baada ya vidhibiti. |
| `on_change` | `any` | `"date_range"` | jina la tukio au `%JS{}`, kwa `phx-change` na `phx-submit`. |
| `target` | `any` | `nil` | `phx-target` ya tukio. |
| `label` | `string` | `nil` | jina la kichagua. Kawaida ni "Kipindi cha tarehe". |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye fomu. |

## Marejeo ya API (Go)

### `ui.DateRangeFilter`

`DateRangeFilter(p DateRangeFilterProps)`

DateRangeFilter renders a toolbar row for choosing a date range preset or custom range.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | kitambulisho. |
| `Preset` | `string` | thamani ya kipindi kilichochaguliwa. `"custom"` huonyesha vichagua tarehe. |
| `From` | `string` | siku ya kwanza, `Date` au maandishi ya ISO. |
| `To` | `string` | siku ya mwisho, `Date` au maandishi ya ISO. |
| `Options` | `[]SelectOption` | Options are the preset choices, including "custom". |
| `Summary` | `string` | kipindi kwa maneno, huonyeshwa baada ya vidhibiti. |
| `OnChange` | `moja.JS` | OnChange is sent for both change and submit; defaults to moja.Post("date_range"). |
| `Label` | `string` | jina la kichagua. Kawaida ni "Kipindi cha tarehe". |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SelectOption`

SelectOption is one choice, or with Options a group of them named by Label. An option with an empty Value ("All") is a choice like the others.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Label` | `string` |  |
| `Value` | `string` |  |
| `Disabled` | `bool` | Kama kimezimwa. |
| `Options` | `[]SelectOption` |  |

## Kibodi

Mtindo: hakuna

Hakuna vitufe vyake. Kichagua na vichagua tarehe hufuata vitufe vyao.
