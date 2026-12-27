# Toggle Group

A row of toggle buttons that share one value, single or multiple, with optional icons.

```elixir
defmodule MyAppWeb.ToggleGroupSingle do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ToggleGroup
  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, value: "week", changes: 0)}

  @impl true
  def handle_event("set", %{"period" => period}, socket) do
    {:noreply, assign(socket, :value, if(period == "", do: nil, else: period))}
  end

  # on_change: the person's choice, a string or nil.
  def handle_event("changed", %{"value" => value}, socket) do
    {:noreply, assign(socket, value: value, changes: socket.assigns.changes + 1)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4">
      <.toggle_group
        id="toggle-group-single"
        type="single"
        value={@value}
        on_change="changed"
        target={@myself}
        label="Period"
      >
        <:item value="day">Day</:item>
        <:item value="week">Week</:item>
        <:item value="month">Month</:item>
      </.toggle_group>
      <div class="flex flex-wrap gap-2">
        <.button
          id="toggle-group-single-set-month"
          variant="outline"
          size="sm"
          phx-click="set"
          phx-value-period="month"
          phx-target={@myself}
        >
          Choose month
        </.button>
        <.button
          id="toggle-group-single-clear"
          variant="outline"
          size="sm"
          phx-click="set"
          phx-value-period=""
          phx-target={@myself}
        >
          Clear
        </.button>
      </div>
      <p class="text-sm text-muted-foreground">
        Value on the server:
        <span id="toggle-group-single-value" class="font-medium text-foreground">{@value}</span>
        <span id="toggle-group-single-changes" class="sr-only">{@changes}</span>
        <span id="toggle-group-single-tick" class="sr-only">{@tick}</span>
      </p>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add toggle_group
```

## Usage

```heex
<.toggle_group id="align" type="single" value="start" label="Alignment">
  <:item value="start">Start</:item>
  <:item value="end">End</:item>
</.toggle_group>
```

`type` is `single` or `multiple`.

## Composition

```text
toggle_group
└── item (value, label, icon)
```

## Examples

### Outline, in three sizes

Joined buttons with a border.

```elixir
defmodule MyAppWeb.ToggleGroupOutline do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ToggleGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4">
      <.toggle_group
        :for={size <- ~w(sm default lg)}
        id={"toggle-group-outline-#{size}"}
        variant="outline"
        size={size}
        value="left"
        label="Alignment"
      >
        <:item value="left">Left</:item>
        <:item value="center">Centre</:item>
        <:item value="right">Right</:item>
      </.toggle_group>
    </div>
    """
  end
end
```

### Several at once

Any number can be pressed.

```elixir
defmodule MyAppWeb.ToggleGroupMultiple do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ToggleGroup

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, value: ["bold"])}

  # on_change: the pressed values, a list in the buttons' order.
  @impl true
  def handle_event("changed", %{"value" => value}, socket),
    do: {:noreply, assign(socket, :value, value)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4">
      <.toggle_group
        id="toggle-group-multiple"
        type="multiple"
        value={@value}
        on_change="changed"
        target={@myself}
        label="Text formatting"
      >
        <:item value="bold">Bold</:item>
        <:item value="italic">Italic</:item>
        <:item value="underline">Underline</:item>
      </.toggle_group>
      <p class="text-sm text-muted-foreground">
        Value on the server:
        <span id="toggle-group-multiple-value" class="font-medium text-foreground">
          {Enum.join(@value, ", ")}
        </span>
      </p>
    </div>
    """
  end
end
```

### With icons

Icons only, each with a name.

```elixir
defmodule MyAppWeb.ToggleGroupIcons do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ToggleGroup

  # An icon-only item needs `label`, its accessible name.
  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4">
      <.toggle_group
        id="toggle-group-sort"
        variant="outline"
        value="up"
        label="Sort order"
      >
        <:item value="up" icon="arrow-up" label="Sort ascending" />
        <:item value="down" icon="arrow-down" label="Sort descending" />
      </.toggle_group>
      <.toggle_group
        id="toggle-group-visibility"
        type="multiple"
        value={["shown"]}
        label="Show"
      >
        <:item value="shown" icon="eye">Visible</:item>
        <:item value="hidden" icon="eye-off">Hidden</:item>
      </.toggle_group>
    </div>
    """
  end
end
```

### Size

Small, default and large.

```elixir
defmodule MyAppWeb.ToggleGroupSize do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ToggleGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid justify-items-center gap-4">
      <.toggle_group
        :for={size <- ["sm", "default", "lg"]}
        id={"#{@id}-#{size}"}
        type="single"
        variant="outline"
        size={size}
        value="day"
        label="Period"
      >
        <:item value="day">Day</:item>
        <:item value="week">Week</:item>
        <:item value="month">Month</:item>
      </.toggle_group>
    </div>
    """
  end
end
```

### Spaced

A gap between the buttons instead of joined edges.

```elixir
defmodule MyAppWeb.ToggleGroupSpacing do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ToggleGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center">
      <.toggle_group
        id={"#{@id}-days"}
        type="multiple"
        variant="outline"
        value={["mon", "wed"]}
        label="Delivery days"
        class="gap-2 [&_button]:rounded-md! [&_button]:border!"
      >
        <:item value="mon">Mon</:item>
        <:item value="wed">Wed</:item>
        <:item value="fri">Fri</:item>
      </.toggle_group>
    </div>
    """
  end
end
```

### Custom items

Each item can hold more than one line.

```elixir
defmodule MyAppWeb.ToggleGroupCustom do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ToggleGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center">
      <.toggle_group
        id={"#{@id}-weight"}
        type="single"
        variant="outline"
        value="light"
        label="Text weight"
        class="[&_button]:h-auto [&_button]:flex-col [&_button]:gap-1 [&_button]:px-5 [&_button]:py-3"
      >
        <:item value="light">
          <span class="text-2xl font-light">{"Aa"}</span><span class="text-xs">Light</span>
        </:item>
        <:item value="medium">
          <span class="text-2xl font-medium">{"Aa"}</span><span class="text-xs">Medium</span>
        </:item>
        <:item value="bold">
          <span class="text-2xl font-bold">{"Aa"}</span><span class="text-xs">Bold</span>
        </:item>
      </.toggle_group>
    </div>
    """
  end
end
```

### Disabled

The group or one item can be off.

```elixir
defmodule MyAppWeb.ToggleGroupDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ToggleGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4">
      <.toggle_group
        id="toggle-group-disabled-item"
        type="multiple"
        value={["bold"]}
        label="Text formatting"
      >
        <:item value="bold">Bold</:item>
        <:item value="italic" disabled>Italic</:item>
        <:item value="underline">Underline</:item>
      </.toggle_group>
      <.toggle_group
        id="toggle-group-disabled-all"
        disabled
        value="week"
        label="Period"
      >
        <:item value="day">Day</:item>
        <:item value="week">Week</:item>
        <:item value="month">Month</:item>
      </.toggle_group>
    </div>
    """
  end
end
```

### The server decides

The server may say no: Sunday is closed, and two extras are the most. The button goes back.

```elixir
defmodule MyAppWeb.ToggleGroupRefused do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ToggleGroup

  @impl true
  def mount(socket),
    do: {:ok, assign(socket, tick: 0, day: "friday", extras: ["wrapping"], answers: 0)}

  # A refusal changes no value, so nothing new is rendered for the buttons.
  # `data-moja-controlled` tells them that this server always keeps their value.
  @impl true
  def handle_event("day", %{"value" => day}, socket) when day in ~w(friday saturday),
    do: {:noreply, socket |> assign(:day, day) |> update(:answers, &(&1 + 1))}

  def handle_event("extras", %{"value" => extras}, socket) when length(extras) <= 2,
    do: {:noreply, socket |> assign(:extras, extras) |> update(:answers, &(&1 + 1))}

  def handle_event(_refused, _params, socket),
    do: {:noreply, update(socket, :answers, &(&1 + 1))}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-4">
      <.toggle_group
        id="toggle-group-day"
        type="single"
        variant="outline"
        value={@day}
        on_change="day"
        target={@myself}
        label="Delivery day"
        data-moja-controlled
      >
        <:item value="friday">Friday</:item>
        <:item value="saturday">Saturday</:item>
        <:item value="sunday">Sunday</:item>
      </.toggle_group>
      <.toggle_group
        id="toggle-group-extras"
        type="multiple"
        variant="outline"
        value={@extras}
        on_change="extras"
        target={@myself}
        label="Extras"
        data-moja-controlled
      >
        <:item value="wrapping">Wrapping</:item>
        <:item value="card">Card</:item>
        <:item value="ribbon">Ribbon</:item>
      </.toggle_group>
      <p class="text-sm text-muted-foreground">
        Value on the server:
        <span id="toggle-group-day-value" class="font-medium text-foreground">{@day}</span>
        <span id="toggle-group-extras-value" class="font-medium text-foreground">
          {Enum.join(@extras, ", ")}
        </span>
        <span id="toggle-group-refused-answers" class="sr-only">{@answers}</span>
        <span id="toggle-group-refused-tick" class="sr-only">{@tick}</span>
      </p>
    </div>
    """
  end
end
```

### Right to left

The first item is on the right.

```elixir
defmodule MyAppWeb.ToggleGroupRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ToggleGroup

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="flex justify-center">
      <.toggle_group
        id={"#{@id}-align"}
        type="single"
        variant="outline"
        value="one"
        label="العرض"
      >
        <:item value="one">{"يوم"}</:item>
        <:item value="two">{"أسبوع"}</:item>
      </.toggle_group>
    </div>
    """
  end
end
```

## About

Built on UI SDK's toggle group (`import "moja_ui/toggle_group"`).

    <.toggle_group id="format" type="multiple" value={@format} on_change="format"
                   label="Text formatting" variant="outline">
      <:item value="bold">Bold</:item>
      <:item value="italic">Italic</:item>
      <:item value="up" icon="arrow-up" label="Sort ascending" />
    </.toggle_group>

Each `:item` is a button with `aria-pressed`. With `type="single"` pressing
one releases the others, and pressing the pressed one again releases it; with
`type="multiple"` each stays pressed until pressed again. The group is one tab
stop, and the arrow keys move between its buttons without pressing them.

An item can hold a Lucide icon (`icon`), shown before its text. An item with
an icon and no text needs `label`, its accessible name: rendering one without
raises `ArgumentError`. Keep `label` the same whatever the state: a screen
reader already says whether the button is pressed.

### The value

- `type="single"`: `value` is the pressed item's value or `nil`, and
  `on_change` receives `%{"id" => id, "value" => "bold"}` (or `nil`).
- `type="multiple"`: `value` is a list, and `on_change` receives
  `%{"id" => id, "value" => ["bold", "italic"]}`, in the items' order.
- The server owns `value`. Changing it presses other buttons without an event
  coming back. Without `on_change` the server is not told.
- Values are compared as strings; atoms are accepted.

The wrapper is `phx-update="ignore"`, so a patch never strips what UI SDK
wrote. When the items change (other values, labels, icons or text), the
wrapper's id carries a short hash of them, so LiveView mounts the group again.
A change of `value` alone does not remount it.

## API Reference

### `<.toggle_group>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | The group's id, sent in every `on_change`. The wrapper adds a hash when the items change. |
| `type` | `"single" \| "multiple"` | `"single"` | `single`: at most one button pressed. `multiple`: any number. |
| `value` | `any` | `nil` | The pressed item's value (`single`, or `nil`) or a list of values (`multiple`). The server owns it; changing it sends no event back. |
| `on_change` | `any` | `nil` | Event name or `%JS{}`, sent when the person presses a button: `%{"id" => id, "value" => value}`. |
| `target` | `any` | `nil` | `phx-target` for `on_change`. |
| `label` | `string` | `nil` | The group's name for assistive technology (`aria-label`), such as "Text formatting". |
| `variant` | `"default" \| "outline"` | `"default"` | `default`: plain buttons. `outline`: bordered buttons joined into one bar. |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` |  |
| `disabled` | `boolean` | `false` | No button can be pressed. They stay focusable. |
| `class` | `any` | `nil` | Merged onto the group. |
| `rest` | `global` | `—` | Spread on the wrapper. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `item` (Required) | `value`, `label`, `icon`, `disabled`, `class` | One toggle button. Its inner block is its text. |

## Keyboard

Pattern: Toolbar

| Key | Action |
| --- | --- |
| `Tab` | Moves focus into the group, onto the first pressed button (or the first button), and out of it |
| `ArrowRight`, `ArrowLeft` | Move focus to the next or previous button, without pressing it. Focus wraps at both ends |
| `Home`, `End` | Move focus to the first or last button |
| `Enter`, `Space` | Press or release the focused button |
