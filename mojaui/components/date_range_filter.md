# Date Range Filter

A preset select with from and to date pickers for a custom range, in one toolbar row.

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

## Installation

```bash
mix moja_ui.add date_range_filter
```

## Usage

```heex
<.date_range_filter
  id="range"
  preset={@preset}
  from={@from}
  to={@to}
  options={[{"This month", "month"}, {"Custom", "custom"}]}
  on_change="range"
/>
```

The server turns a preset into `from` and `to`.

## Accessibility

Each control has its own name; keep the `summary` short.

## Examples

### Custom range

Two pickers limit each other so the range is never backwards.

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

### With a summary

The range written in words after the controls.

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

### Right to left

The controls start on the right.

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

## About

It is built on `select` and `date_picker` (`import "moja_ui/select"` and
`import "moja_ui/date_picker"`).

A preset select (This month, Last month, ..., Custom), the from and to pickers
while the preset is `custom`, and the dates the range works out to in `summary`.
The row is a `toolbar`: every change sends `on_change` with

    %{"date_range" => %{"range" => preset, "from" => iso, "to" => iso}}

(`from` and `to` only while Custom is chosen), for the page to turn into the next
URL. The range lives in the URL, not here.

    <.date_range_filter id="overview-range" preset="last_month" from={~D[2026-09-01]}
      to={~D[2026-09-30]} summary="September 2026" on_change="date_range"
      options={[{"This month", "this_month"}, {"Last month", "last_month"}, {"Custom", "custom"}]} />

## API Reference

### `<.date_range_filter>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` |  |
| `preset` (Required) | `string` | `—` | The chosen preset's value. `"custom"` shows the pickers. |
| `from` | `any` | `nil` | The first day, a `Date` or an ISO string. Anything that is not a date counts as empty. |
| `to` | `any` | `nil` | The last day, a `Date` or an ISO string. Anything that is not a date counts as empty. A range given the wrong way round is put the right way round. |
| `options` (Required) | `list` | `—` | `{label, value}` presets, `custom` among them. |
| `summary` | `string` | `nil` | The range in words, shown after the controls. |
| `on_change` | `any` | `"date_range"` | Event name or `%JS{}`, for both `phx-change` and `phx-submit`. |
| `target` | `any` | `nil` | `phx-target` for the event. |
| `label` | `string` | `nil` | The preset select's name. Defaults to the translated "Date range". |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

## Keyboard

Pattern: none

No keys of its own. The select and the date pickers follow their own keys.
