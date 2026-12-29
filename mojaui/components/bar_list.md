# Bar List

A ranked list of horizontal bars with the value and the share of each row, open by default.

```elixir
defmodule MyAppWeb.BarListBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.BarList

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.bar_list
        id={"#{@id}-list"}
        title="Who answered today"
        note="Calls"
        items={[
          %{label: "AI assistant", value: 42, tone: "primary"},
          %{label: "Neema Mushi", value: 31},
          %{label: "Juma Salim", value: 18},
          %{label: "Asha Komba", value: 9}
        ]}
      />
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add bar_list
```

## Usage

```heex
<.bar_list
  id="channels"
  title="Calls by channel"
  items={[%{label: "Phone", value: 18}, %{label: "Web", value: 7}]}
/>
```

Each item takes `:label`, `:value`, and optionally `:display` and `:tone`.

## Accessibility

The title names the list and every row carries its value and share as text; the bars are decoration.

## Bar list or chart

Use `bar_list` for a ranking of a few named things. Use `chart` for trends over time.

## Examples

### Framed, with text values

A bordered list whose values are written as money.

```elixir
defmodule MyAppWeb.BarListFramed do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.BarList

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.bar_list
        id={"#{@id}-list"}
        framed
        title="Revenue by line"
        items={[
          %{label: "Support", value: 1_200_000, display: "TZS 1.2M"},
          %{label: "Sales", value: 800_000, display: "TZS 0.8M"},
          %{label: "Billing", value: 300_000, display: "TZS 0.3M"}
        ]}
      />
    </div>
    """
  end
end
```

### Updated by the server

Each press adds a call on the server, and the bars move to their new shares.

```elixir
defmodule MyAppWeb.BarListLive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.BarList
  import MyAppWeb.Components.UI.Button

  def mount(socket), do: {:ok, assign(socket, tick: 0, phone: 18)}

  def handle_event("call", _params, socket), do: {:noreply, update(socket, :phone, &(&1 + 1))}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-xl flex-col gap-4 p-6">
      <.bar_list
        id="bar-list-live"
        title="Calls by channel"
        items={[
          %{label: "Phone", value: @phone, tone: "chart-1"},
          %{label: "App", value: 12, tone: "chart-2"},
          %{label: "Web", value: 7, tone: "chart-3"}
        ]}
      />
      <.button variant="outline" size="sm" class="self-start" phx-click="call" phx-target={@myself}>
        Add a phone call
      </.button>
    </div>
    """
  end
end
```

### No data

What shows when there is nothing to rank.

```elixir
defmodule MyAppWeb.BarListEmpty do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.BarList

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.bar_list id={"#{@id}-list"} title="Call topics" items={[]} />
    </div>
    """
  end
end
```

### Movement under the pointer

The other bars step back while you read one.

```elixir
defmodule MyAppWeb.BarListHover do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.BarList

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.bar_list
        id={"#{@id}-list"}
        hover="dim"
        title="Who answered today"
        note="Calls"
        items={[
          %{label: "AI assistant", value: 42, tone: "primary"},
          %{label: "Neema Mushi", value: 31},
          %{label: "Juma Salim", value: 18},
          %{label: "Asha Komba", value: 9}
        ]}
      />
    </div>
    """
  end
end
```

### Right to left

Bars grow from the right.

```elixir
defmodule MyAppWeb.BarListRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.BarList

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-xl p-6">
      <.bar_list
        id="bar-list-rtl"
        title="Top pages"
        items={[
          %{label: "Prices", value: 120},
          %{label: "Contact", value: 74},
          %{label: "Help", value: 33}
        ]}
      />
    </div>
    """
  end
end
```

## About

Markup only, no JavaScript. Open by default (no frame); `framed` draws a
border around it. The tracks are `rounded-full`, the figures are in tabular
numbers, and the widest bar is the largest value.

    <.bar_list
      id="who-answered"
      title="Who answered today"
      note="Calls"
      items={[
        %{label: "Neema Mushi", value: 3},
        %{label: "AI assistant", value: 5, tone: "primary", display: "5 calls"}
      ]}
    />

Each item is a map with `:label` and `:value` (a number), and optionally
`:display` (the value as text, such as "TZS 1.2M") and `:tone` (`"chart-1"`
to `"chart-5"`, or `"primary"`). The share is the value's part of the sum of
all values above zero. A `nil` value is missing: it shows a dash, not a zero.
A value below zero keeps its number but has no bar and no share. With no items, `empty` is shown in place of the list.

`hover="dim"` lets the other bars step back while the pointer is on a row. The words stay
as they are.

`title` is the heading and also the list's accessible name. The bars are
decorative: the value and the share are in the text beside them.

## API Reference

### `<.bar_list>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `title` (Required) | `string` | `—` | The heading, also the list's accessible name. |
| `note` | `string` | `nil` | Text at the end of the heading, such as the unit. |
| `items` (Required) | `list` | `—` | Maps of `:label`, `:value`, and optionally `:display` and `:tone`. |
| `show_share` | `boolean` | `true` | Show each row's share of the total. |
| `framed` | `boolean` | `false` | Draw a border around the list. |
| `empty` | `string` | `nil` | Shown when there are no items. Defaults to "No data". |
| `class` | `any` | `nil` |  |
| `animate` | `boolean` | `false` | The bars fill from nothing when the list first shows. A later change always moves. |
| `hover` | `"none" \| "dim"` | `"none"` | `dim`: the other bars step back while the pointer is on a row. |
| `rest` | `global` | `—` |  |

## Keyboard

Pattern: none

No keys of its own. Nothing here is focusable.
