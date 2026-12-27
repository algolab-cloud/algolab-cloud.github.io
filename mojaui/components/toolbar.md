# Toolbar

A one-row filter form with a search field, range buttons, actions and a window for the filters that do not fit.

```elixir
defmodule MyAppWeb.ToolbarBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Select
  import MyAppWeb.Components.UI.Toolbar
  import MyAppWeb.Components.UI.Segmented

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, q: "", status: nil, range: "7")}

  @impl true
  def handle_event("filter", params, socket) do
    {:noreply,
     assign(socket,
       q: get_in(params, ["filters", "q"]) || "",
       status: blank(get_in(params, ["filters", "status"]))
     )}
  end

  def handle_event("clear", _params, socket), do: {:noreply, assign(socket, q: "", status: nil)}
  def handle_event("range", %{"value" => v}, socket), do: {:noreply, assign(socket, :range, v)}

  defp blank(""), do: nil
  defp blank(v), do: v

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns,
        form: to_form(%{}, as: :filters),
        statuses: [
          {"Paid", "paid"},
          {"Overdue", "overdue"}
        ],
        ranges: [
          %{value: "7", label: "7D"},
          %{value: "30", label: "30D"}
        ]
      )

    ~H"""
    <div id={@id} class="p-6">
      <.toolbar
        for={@form}
        id="basic-toolbar"
        phx-change="filter"
        phx-target={@myself}
        active={@q != "" or @status != nil}
        on_clear="clear"
        target={@myself}
      >
        <.toolbar_search
          id="basic-q"
          name="filters[q]"
          value={@q}
          label="Search invoices"
          placeholder="Search invoices"
          on_clear="clear"
          target={@myself}
          phx-debounce="100"
        />
        <div class="w-44">
          <.select
            id="basic-status"
            name="filters[status]"
            value={@status}
            label="Status"
            placeholder="All statuses"
            options={@statuses}
          />
        </div>
        <:range>
          <.range_buttons
            label="Range"
            items={@ranges}
            value={@range}
            on_change="range"
            target={@myself}
          />
        </:range>
        <:actions>
          <.button variant="outline" type="button">Export</.button>
        </:actions>
      </.toolbar>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add toolbar
```

## Usage

```heex
<.toolbar for={@form} id="invoices" phx-change="filter">
  <.toolbar_search id="q" name="filters[q]" label="Search invoices" />
</.toolbar>
```

## Composition

```text
toolbar
├── toolbar_search
├── (your filters)
├── range
├── more
└── actions
```

## Active filters

Set `active` when any filter is on, and give `on_clear`, so there is always one way back to the full list.

## Examples

### Search only

A search box that filters the list the server draws.

```elixir
defmodule MyAppWeb.ToolbarSearch do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Toolbar

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:q, fn -> "" end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-md gap-3">
      <.toolbar
        for={to_form(%{}, as: :f)}
        id={"#{@id}-bar"}
        phx-change="filter"
        phx-target={@myself}
        active={@q != ""}
        on_clear="clear"
        target={@myself}
      >
        <.toolbar_search
          id={"#{@id}-q"}
          name="f[q]"
          value={@q}
          label="Search towns"
          placeholder="Search towns"
          on_clear="clear"
          target={@myself}
        />
      </.toolbar>
      <div role="status">
        <ul class="grid gap-1 text-sm">
          <li :for={
            town <-
              Enum.filter(
                ["Arusha", "Dodoma", "Mbeya", "Morogoro", "Mwanza", "Tanga"],
                &String.contains?(String.downcase(&1), String.downcase(@q))
              )
          }>
            {town}
          </li>
        </ul>
      </div>
    </div>
    """
  end

  @impl true
  def handle_event("filter", params, socket),
    do: {:noreply, assign(socket, :q, get_in(params, ["f", "q"]) || "")}

  def handle_event("clear", _params, socket), do: {:noreply, assign(socket, :q, "")}
end
```

### More filters in a window

Extra filters folded into a More button with their count.

```elixir
defmodule MyAppWeb.ToolbarMore do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Segmented, only: [range_buttons: 1]
  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Toolbar

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, q: "", owner: "", city: "")}

  @impl true
  def handle_event("filter", %{"filters" => f}, socket) do
    {:noreply, assign(socket, q: f["q"] || "", owner: f["owner"] || "", city: f["city"] || "")}
  end

  def handle_event("clear", _params, socket),
    do: {:noreply, assign(socket, q: "", owner: "", city: "")}

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns,
        form: to_form(%{}, as: :filters),
        more_count: Enum.count([assigns.owner, assigns.city], &(&1 != ""))
      )

    ~H"""
    <div id={@id} class="p-6">
      <.toolbar
        for={@form}
        id="more-toolbar"
        phx-change="filter"
        phx-target={@myself}
        more_count={@more_count}
        active={@more_count > 0 or @q != ""}
        on_clear="clear"
        target={@myself}
      >
        <.toolbar_search
          id="more-q"
          name="filters[q]"
          value={@q}
          label="Search accounts"
          placeholder="Search accounts"
        />
        <:range>
          <.range_buttons
            label="Range"
            items={[
              %{value: "7", label: "7D"},
              %{value: "30", label: "30D"}
            ]}
            value="7"
          />
        </:range>
        <:actions>
          <.button variant="outline" type="button">Export</.button>
        </:actions>
        <:more>
          <div class="grid gap-2">
            <.label for="more-owner">Owner</.label>
            <.input id="more-owner" name="filters[owner]" value={@owner} />
          </div>
          <div class="grid gap-2">
            <.label for="more-city">City</.label>
            <.input id="more-city" name="filters[city]" value={@city} />
          </div>
        </:more>
      </.toolbar>
    </div>
    """
  end
end
```

## About

Markup only. The optional "more filters" window is a `dialog`, so a page that
uses it needs `import "moja_ui/dialog"`.

The row shows no visible field labels: a placeholder or a select's own text says
enough, and every control keeps an accessible name. The controls and the buttons
sit on one bottom-aligned line that wraps on a phone. Forms in a dialog, a sheet
or on a record page keep their visible labels and do not use this component.

    <.toolbar for={@filter_form} id="account-filters" phx-change="filter" active={@filtered?}>
      <.toolbar_search name="filters[q]" value={@q} label="Search accounts" />
      <.select id="status" field={@filter_form[:status]} label="Status" options={@statuses} />
      <:range><.range_buttons ... /></:range>
      <:actions><.button variant="outline">Export</.button></:actions>
    </.toolbar>

Extras: `:range` (a group such as Today, 7D, 30D after the filters), `active`
(while any filter is set, a "Clear filters" button sends `on_clear`), `:actions`
(buttons pushed to the end of the row) and `:more`: filters that do not fit the
row. They open in a `dialog` from a "Filters" button, inside the same form, so a
change there filters at once like one in the row; `more_count` is shown on the
button.

`toolbar_search/1` is the search field: a magnifier, the field and, once it has
text, a button that sends `on_clear`.

## API Reference

### `<.toolbar>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `any` | `—` | The form data, as for `Phoenix.Component.form/1`. |
| `id` (Required) | `string` | `—` | The form's id. The parts derive their ids from it. |
| `active` | `boolean` | `false` | Whether any filter is set. The Clear filters button shows only then. |
| `more_count` | `integer` | `0` | How many of the `:more` filters are set, shown on the Filters button. |
| `on_clear` | `any` | `nil` | Event name or `%JS{}` sent by the Clear filters button. |
| `clear_label` | `string` | `nil` | The Clear filters button. Defaults to the translated "Clear filters". |
| `target` | `any` | `nil` | `phx-target` for `on_clear`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the form: `phx-change`, and `phx-submit`, which defaults to the same event. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The filters. Gets the form. |
| `range` |  | A group of range buttons after the filters. |
| `actions` |  | Buttons at the end of the row. |
| `more` |  | Filters that do not fit the row. They open in a dialog. Gets the form. |

### `<.toolbar_search>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `name` (Required) | `string` | `—` |  |
| `value` | `string` | `""` |  |
| `label` (Required) | `string` | `—` | The accessible name. The field shows no label of its own. |
| `placeholder` | `string` | `nil` |  |
| `on_clear` | `any` | `nil` | Event name or `%JS{}` sent by the clear button. |
| `clear_label` | `string` | `nil` | The clear button's name. Defaults to the translated "Clear search". |
| `target` | `any` | `nil` | `phx-target` for `on_clear`. |
| `class` | `any` | `nil` | Merged onto the wrapper. |
| `rest` | `global` | `—` |  |

## Keyboard

Pattern: none

No keys of its own. `Tab` moves between the controls; the "Filters" window
