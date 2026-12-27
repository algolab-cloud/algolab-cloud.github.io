# Toggle

A two-state button with aria-pressed, in two variants and three sizes.

```elixir
defmodule MyAppWeb.ToggleWithText do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Toggle
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-2 p-6">
      <.toggle id="toggle-text-italic">
        <.icon name="italic" />Italic
      </.toggle>
      <.toggle id="toggle-text-bold" pressed>
        <.icon name="bold" />Bold
      </.toggle>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add toggle
```

## Usage

```heex
<.toggle id="bold" label="Bold">B</.toggle>
```

Give an icon-only toggle a `label`. Its pressed state is announced by screen readers.

## Toggle or switch

A toggle is a button that stays pressed, such as bold. A switch turns a setting on or off.

## Examples

### Icons

A button that stays pressed, with only an icon.

```elixir
defmodule MyAppWeb.ToggleIcon do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Toggle
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket), do: {:ok, assign(socket, :tick, 0)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-2 p-6" data-tick={@tick}>
      <.toggle id="toggle-bold" label="Bold"><.icon name="bold" /></.toggle>
      <.toggle id="toggle-italic" label="Italic" pressed>
        <.icon name="italic" />
      </.toggle>
      <.toggle id="toggle-underline" label="Underline">
        <.icon name="underline" />
      </.toggle>
    </div>
    """
  end
end
```

### Outline

With a border.

```elixir
defmodule MyAppWeb.ToggleOutline do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Toggle
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-2 p-6">
      <.toggle id="toggle-outline-italic" variant="outline" label="Italic">
        <.icon name="italic" />
      </.toggle>
      <.toggle
        id="toggle-outline-bold"
        variant="outline"
        label="Bold"
        pressed
      >
        <.icon name="bold" />
      </.toggle>
      <.toggle id="toggle-outline-text" variant="outline">
        <.icon name="underline" />Underline
      </.toggle>
    </div>
    """
  end
end
```

### Sizes

Small, default and large.

```elixir
defmodule MyAppWeb.ToggleSizes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Toggle
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-2 p-6">
      <.toggle id="toggle-size-sm" size="sm" variant="outline" label="Bold">
        <.icon name="bold" />
      </.toggle>
      <.toggle id="toggle-size-default" variant="outline" label="Bold">
        <.icon name="bold" />
      </.toggle>
      <.toggle id="toggle-size-lg" size="lg" variant="outline" label="Bold">
        <.icon name="bold" />
      </.toggle>
    </div>
    """
  end
end
```

### Disabled

A toggle that cannot be pressed.

```elixir
defmodule MyAppWeb.ToggleDisabled do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Toggle
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex items-center gap-2 p-6">
      <.toggle id="toggle-disabled" disabled>
        <.icon name="underline" />Underline
      </.toggle>
      <.toggle id="toggle-disabled-pressed" variant="outline" disabled pressed>
        <.icon name="underline" />Underline
      </.toggle>
    </div>
    """
  end
end
```

### Owned by the server

The server presses and releases it.

```elixir
defmodule MyAppWeb.ToggleServerSet do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Toggle
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, pressed: false, changes: 0)}

  @impl true
  def handle_event("change", %{"value" => "bold", "pressed" => pressed}, socket) do
    {:noreply, assign(socket, pressed: pressed == "true", changes: socket.assigns.changes + 1)}
  end

  def handle_event("server-set", %{"pressed" => pressed}, socket),
    do: {:noreply, assign(socket, :pressed, pressed == "true")}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-3 p-6" data-tick={@tick}>
      <.toggle
        id="toggle-server"
        value="bold"
        pressed={@pressed}
        on_change="change"
        target={@myself}
        variant="outline"
        label="Bold"
      >
        <.icon name="bold" />
      </.toggle>
      <div class="flex flex-wrap gap-2">
        <.button
          id="toggle-server-on"
          variant="outline"
          size="sm"
          phx-click="server-set"
          phx-value-pressed="true"
          phx-target={@myself}
        >
          Press from the server
        </.button>
        <.button
          id="toggle-server-off"
          variant="ghost"
          size="sm"
          phx-click="server-set"
          phx-value-pressed="false"
          phx-target={@myself}
        >
          Release from the server
        </.button>
      </div>
      <p id="toggle-server-state" class="text-sm text-muted-foreground">
        {if @pressed,
          do: "The server sees the toggle pressed.",
          else: "The server sees the toggle not pressed."}
      </p>
      <p id="toggle-server-changes" class="text-sm text-muted-foreground">
        {gettext("Changes by the person: %{count}", count: @changes)}
      </p>
    </div>
    """
  end
end
```

### Right to left

The icon sits to the right of its word.

```elixir
defmodule MyAppWeb.ToggleRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Toggle

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar">
      <.toggle id={"#{@id}-bold"} variant="outline"><.icon name="bold" />{"عريض"}</.toggle>
    </div>
    """
  end
end
```

## About

Markup only, no JavaScript of ours. It is a `<button>` with `aria-pressed`,
which is what a screen reader announces as "pressed". The variants and sizes
are shadcn/ui new-york v4's.

    <.toggle label="Bold" value="bold" on_change="format" target={@myself} pressed={@bold}>
      <.icon name="bold" />
    </.toggle>

Two ways to own the state:

  * With `on_change`, the server owns it. A click pushes the event with
    `%{"value" => value, "pressed" => "true" | "false"}` (the state the click
    asks for, as a string), and your handler assigns `pressed`, which the next
    render shows. The server may also set `pressed` itself.
  * Without it, the browser owns it. `pressed` is only the starting state: a
    click flips `aria-pressed` with a LiveView JS command
    (`JS.toggle_attribute`) and LiveView leaves that attribute alone in later
    patches (`phx-mounted={JS.ignore_attributes("aria-pressed")}`).

A toggle with no visible text has no name, so it raises an `ArgumentError`
at render time unless it has a `label` (its `aria-label`).

`toggle_variants/1` returns the same classes as a string, so another component
can borrow them.

## API Reference

### `<.toggle>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `pressed` | `boolean` | `false` | Whether the toggle is on. The starting state, or the server's state with `on_change`. |
| `value` | `string` | `nil` | The button's `value`. LiveView sends it as `value` with the event, so one handler can serve many toggles. |
| `on_change` | `any` | `nil` | Event name or `%JS{}`; the server then owns `pressed`. Receives `%{"value" => value, "pressed" => "true" \| "false"}`, the state the click asks for. |
| `target` | `any` | `nil` | `phx-target` for `on_change`. |
| `variant` | `"default" \| "outline"` | `"default"` |  |
| `size` | `"default" \| "sm" \| "lg"` | `"default"` |  |
| `disabled` | `boolean` | `false` |  |
| `label` | `string` | `nil` | The accessible name (`aria-label`). Required when the toggle has no visible text. |
| `id` | `string` | `nil` | Required with no `on_change` (the browser then owns the state). |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## Keyboard

Pattern: Button

| Key | Action |
| --- | --- |
| `Enter`, `Space` | Flips the toggle between pressed and not pressed |
