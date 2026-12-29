# Kbd

A key on the keyboard, alone or in a combination, as written in a hint or a menu.

```elixir
defmodule MyAppWeb.KbdKeys do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Kbd

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-2 p-6">
      <.kbd>{"Esc"}</.kbd>
      <.kbd>{"Tab"}</.kbd>
      <.kbd>{"Enter"}</.kbd>
      <.kbd>{"Space"}</.kbd>
      <.kbd>{"/"}</.kbd>
      <.kbd>{"?"}</.kbd>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add kbd
```

## Usage

`kbd/1` draws one key. `kbd_group/1` keeps the keys of a shortcut together.

```heex
<.kbd_group>
  <.kbd>Ctrl</.kbd>
  <.kbd>K</.kbd>
</.kbd_group>
```

## Composition

```text
kbd_group
└── kbd
```

## Accessibility

When a key shows a symbol, give it a `label` with the key's name. A `kbd` only shows a shortcut; your code must still handle it.

## Examples

### Combinations

Keys pressed together.

```elixir
defmodule MyAppWeb.KbdCombination do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Kbd
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-6 p-6">
      <.kbd_group>
        <.kbd label="Command"><.icon name="command" class="size-3" /></.kbd>
        <.kbd>{"K"}</.kbd>
      </.kbd_group>
      <.kbd_group>
        <.kbd>{"Ctrl"}</.kbd>
        <.kbd>{"Shift"}</.kbd>
        <.kbd>{"P"}</.kbd>
      </.kbd_group>
      <.kbd_group>
        <.kbd>{"Alt"}</.kbd>
        <.kbd label="Left arrow">
          <.icon name="arrow-left" class="size-3 rtl:-scale-x-100" />
        </.kbd>
      </.kbd_group>
    </div>
    """
  end
end
```

### Group

Group keys that belong to one shortcut.

```elixir
defmodule MyAppWeb.KbdGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Kbd

  @impl true
  def render(assigns) do
    ~H"""
    <p id={@id} class="text-sm text-muted-foreground">
      Save with
      <.kbd_group>
        <.kbd>{"Ctrl"}</.kbd><.kbd>{"S"}</.kbd>
      </.kbd_group>
      and search with
      <.kbd_group>
        <.kbd>{"Ctrl"}</.kbd><.kbd>{"K"}</.kbd>
      </.kbd_group>
    </p>
    """
  end
end
```

### In a hint

A shortcut beside the thing it does.

```elixir
defmodule MyAppWeb.KbdHint do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Kbd

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-6 p-6">
      <p class="text-sm text-muted-foreground">
        Press
        <.kbd_group>
          <.kbd>{"Ctrl"}</.kbd><.kbd>{"K"}</.kbd>
        </.kbd_group>
        to open the search.
      </p>
      <%!-- A static copy of a tooltip's surface: a kbd takes the colours of
           `[data-slot=tooltip-content]`. The real tooltip is the tooltip component. --%>
      <div
        data-slot="tooltip-content"
        class="inline-flex items-center gap-2 rounded-md bg-foreground px-3 py-1.5 text-xs text-background"
      >
        Save
        <.kbd_group>
          <.kbd>{"Ctrl"}</.kbd><.kbd>{"S"}</.kbd>
        </.kbd_group>
      </div>
    </div>
    """
  end
end
```

### Button

A key inside a button shows the shortcut for it.

```elixir
defmodule MyAppWeb.KbdButton do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Kbd

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex gap-2">
      <.button variant="outline">Accept
      <.kbd>{"Enter"}</.kbd></.button>
      <.button variant="outline">Cancel
      <.kbd>{"Esc"}</.kbd></.button>
    </div>
    """
  end
end
```

### Tooltip

A tooltip can name an action and its shortcut.

```elixir
defmodule MyAppWeb.KbdTooltip do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Kbd
  import MyAppWeb.Components.UI.Tooltip

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex justify-center p-12">
      <.tooltip id={"#{@id}-tip"}>
        <.tooltip_trigger>
          <.button size="icon" variant="outline" label="Copy"><.icon name="copy" /></.button>
        </.tooltip_trigger>
        <.tooltip_content>
          Copy
          <.kbd>{"Ctrl C"}</.kbd>
        </.tooltip_content>
      </.tooltip>
    </div>
    """
  end
end
```

### Input group

The shortcut that opens search, inside the search box.

```elixir
defmodule MyAppWeb.KbdInputGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup
  import MyAppWeb.Components.UI.Kbd

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs">
      <.input_group>
        <.input_group_addon><.icon name="search" /></.input_group_addon>
        <.input_group_input
          name="q"
          aria-label="Search"
          placeholder="Search…"
        />
        <.input_group_addon align="inline-end">
          <.kbd_group>
            <.kbd>{"Ctrl"}</.kbd><.kbd>{"K"}</.kbd>
          </.kbd_group>
        </.input_group_addon>
      </.input_group>
    </div>
    """
  end
end
```

### Sizes and surfaces

Three sizes, a line, and a key that stands up. Hold K on your keyboard and the last one sinks.

```elixir
defmodule MyAppWeb.KbdLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Kbd

  @impl true
  def mount(socket), do: {:ok, assign(socket, :held, false)}

  # A key that is held down repeats, so only a change is worth an answer.
  @impl true
  def handle_event("down", %{"key" => key}, socket) when key in ["k", "K"],
    do: {:noreply, assign(socket, :held, true)}

  def handle_event("up", %{"key" => key}, socket) when key in ["k", "K"],
    do: {:noreply, assign(socket, :held, false)}

  def handle_event(_event, _params, socket), do: {:noreply, socket}

  @impl true
  def render(assigns) do
    ~H"""
    <div
      id={@id}
      class="grid justify-items-center gap-5"
      phx-window-keydown="down"
      phx-window-keyup="up"
      phx-target={@myself}
    >
      <div :for={variant <- ["default", "outline", "raised"]} class="flex items-center gap-3">
        <.kbd :for={size <- ["sm", "default", "lg"]} variant={variant} size={size}>{"Esc"}</.kbd>
      </div>
      <p class="flex items-center gap-2 text-sm">
        Hold
        <.kbd id={"#{@id}-key"} variant="raised" size="lg" pressed={@held}>{"K"}</.kbd>
      </p>
    </div>
    """
  end
end
```

### Right to left

Key names stay as printed while the sentence runs right to left.

```elixir
defmodule MyAppWeb.KbdRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Kbd

  @impl true
  def render(assigns) do
    ~H"""
    <p id={@id} dir="rtl" lang="ar" class="text-sm text-muted-foreground">
      {"للحفظ اضغط"}
      <.kbd_group>
        <.kbd>{"Ctrl"}</.kbd><.kbd>{"S"}</.kbd>
      </.kbd_group>
    </p>
    """
  end
end
```

## About

Markup only, no JavaScript. `kbd/1` is one key, `kbd_group/1` is a combination
of keys. Class strings are shadcn/ui new-york v4's, including the colours it
takes inside a tooltip (`[data-slot=tooltip-content]`).

    Press <.kbd_group><.kbd>Ctrl</.kbd><.kbd>K</.kbd></.kbd_group> to search.

    <.kbd label="Command"><.icon name="command" class="size-3" /></.kbd>

A key whose only content is an icon has no text for a screen reader, so give
it `label`: it is read in place of the icon, and is hidden from sight. `icon/1`
draws `size-4` unless told otherwise, so pass `class="size-3"` for the 12 px
icon that shadcn's keys have.

A `kbd_group` is itself a `<kbd>`, so the combination reads as one input, as
HTML describes it.

`size` is `sm`, `default` or `lg`. `variant` is the surface: `outline` has a line,
and `raised` looks like a key you can press. `pressed` shows the key held
down, for a hint that answers what the person types: the server sets it, and a
`raised` key sinks.

    <.kbd variant="raised" pressed={@key == "k"}>K</.kbd>

`pressed` is only a look. It says nothing to a screen reader, who pressed the key.

## API Reference

### `<.kbd>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `variant` | `"default" \| "outline" \| "raised"` | `"default"` | The surface: a quiet fill, a line, or a key that stands up. |
| `size` | `"sm" \| "default" \| "lg"` | `"default"` | The height: 18, 20 or 28 px. |
| `pressed` | `boolean` | `false` | Shows the key held down. Only a look. |
| `label` | `string` | `nil` | Text for a screen reader, in place of an icon. Hidden from sight. Give it when the key shows only an icon. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The key: its name, a symbol or an icon. |

### `<.kbd_group>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | Two or more `kbd` keys. |

## Keyboard

Pattern: none

No keys of its own. It is not focusable.
