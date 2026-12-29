# Segmented

Choices on a muted track as links or buttons, a group of range buttons, and a pulsing live dot.

```elixir
defmodule MyAppWeb.SegmentedBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Segmented

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)
    query = socket.assigns[:query] || %{}
    view = if query["view"] in ~w(all missed), do: query["view"], else: "all"
    {:ok, assign(socket, query: query, view: view, mode: socket.assigns[:mode] || "day")}
  end

  @impl true
  def handle_event("mode", %{"value" => v}, socket), do: {:noreply, assign(socket, :mode, v)}

  @impl true
  def render(assigns) do
    assigns =
      assign(assigns,
        links:
          for {v, l} <- [
                {"all", "All"},
                {"missed", "Missed"}
              ] do
            %{
              value: v,
              label: l,
              patch:
                "?" <>
                  URI.encode_query(Map.put(Map.take(assigns.query, ~w(theme locale)), "view", v))
            }
          end,
        buttons: [
          %{value: "day", label: "Day"},
          %{value: "week", label: "Week"}
        ]
      )

    ~H"""
    <div id={@id} class="flex flex-col items-start gap-6 p-6">
      <.segmented_tabs
        id="seg-links"
        label="Calls"
        items={@links}
        value={@view}
      />
      <p id="seg-view" class="text-sm text-muted-foreground">{@view}</p>
      <.segmented_tabs
        id="seg-buttons"
        label="View period"
        items={@buttons}
        value={@mode}
        on_change="mode"
        target={@myself}
      />
      <p id="seg-mode" class="text-sm text-muted-foreground">{@mode}</p>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add segmented
```

## Usage

```heex
<.range_buttons label="Period" items={[%{value: "7", label: "7 days"}, %{value: "30", label: "30 days"}]} value="7" on_change="range" />
```

`segmented_tabs/1` takes the same items for switching views.

## Segmented, tabs or toggle group

Use these when the server owns the choice and re-draws the content. `tabs/1` switches panels that are already on the page.

## Examples

### Above a figure

The range buttons change the figure the server shows.

```elixir
defmodule MyAppWeb.SegmentedDashboard do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Segmented

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:range, fn -> "7" end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.card>
        <.card_header>
          <.card_title>Calls answered</.card_title>
          <.card_action>
            <.range_buttons
              id={"#{@id}-range"}
              label="Period"
              items={[
                %{value: "7", label: "7 days"},
                %{value: "30", label: "30 days"}
              ]}
              value={@range}
              on_change="range"
              target={@myself}
            />
          </.card_action>
        </.card_header>
        <.card_content>
          <p class="text-3xl font-semibold tabular-nums" role="status">
            {if @range == "7", do: "214", else: "908"}
          </p>
        </.card_content>
      </.card>
    </div>
    """
  end

  @impl true
  def handle_event("range", %{"value" => value}, socket),
    do: {:noreply, assign(socket, :range, value)}
end
```

### Range buttons and a live dot

Small buttons that pick a time range, and a dot for live data.

```elixir
defmodule MyAppWeb.SegmentedRange do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Segmented

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, range: "14")}

  @impl true
  def handle_event("range", %{"value" => v}, socket), do: {:noreply, assign(socket, :range, v)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.range_buttons
        id="range-buttons"
        label="Range"
        items={[
          %{value: "7", label: "7D"},
          %{value: "14", label: "14D"},
          %{value: "30", label: "30D"}
        ]}
        value={@range}
        on_change="range"
        target={@myself}
      />
      <.live_dot id="live-text" class="text-sm">Live</.live_dot>
      <.live_dot id="live-bare" />
    </div>
    """
  end
end
```

## About

Markup only, no JavaScript. `items` are maps with a `:value`, a `:label`
(already translated by the caller) and, for `segmented_tabs/1`, a `:patch`
path.

`segmented_tabs/1` with `:patch` on every item is a `<nav>` of links; the chosen
one has `aria-current="page"`. Without `:patch` it is a group of buttons that send
`on_change` with `value`, and the chosen one has `aria-pressed="true"`.
`label` names the nav or the group and is required. A button that sends more than its
value takes its own attributes as `:rest`, such as `%{"phx-value-view": "week"}`.

    <.segmented_tabs label="Calls" value="all"
      items={[%{value: "all", label: "All", patch: "?v=all"},
              %{value: "missed", label: "Missed", patch: "?v=missed"}]} />

    <.range_buttons label="Range" value="14" on_change="set_range"
      items={[%{value: "7", label: "7D"}, %{value: "14", label: "14D"}]} />

    <.live_dot>Live</.live_dot>

`live_dot/1` is a small dot with a soft pulse that stops for reduced motion. With
no text of its own it says "Live" to a screen reader.

## API Reference

### `<.segmented_tabs>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `items` (Required) | `list` | `—` | Maps with `:value`, `:label` and, for links, `:patch`. |
| `value` | `any` | `nil` | The chosen item's value. |
| `label` | `string` | `nil` | The accessible name of the nav or the group. Required. |
| `on_change` | `any` | `nil` | Event name or `%JS{}` for the button form. |
| `target` | `any` | `nil` | `phx-target` for `on_change`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.range_buttons>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `items` (Required) | `list` | `—` | Maps with `:value` and `:label`. |
| `value` | `any` | `nil` |  |
| `label` | `string` | `nil` | The accessible name of the group. Required. |
| `on_change` | `any` | `nil` | Event name or `%JS{}`, sent with `value`. |
| `target` | `any` | `nil` | `phx-target` for `on_change`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

### `<.live_dot>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | Spoken when there is no text. Defaults to the translated "Live". |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` |  | Text next to the dot. |

## Keyboard

Pattern: none

No keys of its own. `Tab` moves between the links or buttons; `Enter` and `Space`
