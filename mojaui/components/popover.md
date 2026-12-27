# Popover

Rich content in a box beside its trigger, opened with a press, that keeps its content live while it is open.

```elixir
defmodule MyAppWeb.PopoverBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Popover
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.popover id="popover-basic">
        <.popover_trigger for="popover-basic">
          Open popover
        </.popover_trigger>
        <.popover_content for="popover-basic" class="w-80">
          <div class="grid gap-4">
            <.popover_header>
              <.popover_title for="popover-basic" class="leading-none">
                Dimensions
              </.popover_title>
              <.popover_description for="popover-basic">
                Set the dimensions for the layer.
              </.popover_description>
            </.popover_header>
            <div class="grid gap-2">
              <div :for={{key, label, value} <- fields()} class="grid grid-cols-3 items-center gap-4">
                <.label for={"popover-basic-#{key}"}>{label}</.label>
                <.input
                  id={"popover-basic-#{key}"}
                  name={key}
                  value={value}
                  size="sm"
                  class="col-span-2"
                />
              </div>
            </div>
          </div>
        </.popover_content>
      </.popover>
    </div>
    """
  end

  defp fields do
    [
      {"width", "Width", "100%"},
      {"max-width", "Max. width", "300px"},
      {"height", "Height", "25px"},
      {"max-height", "Max. height", "none"}
    ]
  end
end
```

## Installation

```bash
mix moja_ui.add popover
```

## Usage

Every part takes `for` with the popover's id.

```heex
<.popover id="filters">
  <.popover_trigger for="filters">Filters</.popover_trigger>
  <.popover_content for="filters">
    <.popover_header>
      <.popover_title for="filters">Filters</.popover_title>
      <.popover_description for="filters">Narrow the list.</.popover_description>
    </.popover_header>
  </.popover_content>
</.popover>
```

## Composition

```text
popover
├── popover_trigger or popover_anchor
└── popover_content
    ├── popover_header: popover_title, popover_description
    └── popover_close
```

## Popover or dialog

A popover leaves the page usable and closes on a press outside. Use `dialog/1` when the person must decide before going on.

## Examples

### Sides and alignment

Every side and alignment.

```elixir
defmodule MyAppWeb.PopoverPlacement do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Popover

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid gap-6 py-32">
      <div class="flex flex-wrap items-center justify-center gap-4">
        <.popover :for={{side, label} <- sides()} id={"popover-side-#{side}"}>
          <.popover_trigger for={"popover-side-#{side}"}>{label}</.popover_trigger>
          <.popover_content for={"popover-side-#{side}"} side={side} class="w-48 text-sm">
            <.popover_title for={"popover-side-#{side}"}>{label}</.popover_title>
            <.popover_description for={"popover-side-#{side}"}>
              It opens on this side of the button.
            </.popover_description>
          </.popover_content>
        </.popover>
      </div>
      <div class="flex flex-wrap items-center justify-center gap-4">
        <.popover :for={{align, label} <- aligns()} id={"popover-align-#{align}"}>
          <.popover_trigger for={"popover-align-#{align}"} class="w-40">{label}</.popover_trigger>
          <.popover_content for={"popover-align-#{align}"} align={align} class="text-sm">
            <.popover_title for={"popover-align-#{align}"}>{label}</.popover_title>
            <.popover_description for={"popover-align-#{align}"}>
              It lines up with this edge of the button.
            </.popover_description>
          </.popover_content>
        </.popover>
      </div>
    </div>
    """
  end

  defp sides do
    [
      {"top", "Top"},
      {"right", "Right"},
      {"bottom", "Bottom"},
      {"left", "Left"}
    ]
  end

  defp aligns do
    [
      {"start", "Start"},
      {"center", "Centre"},
      {"end", "End"}
    ]
  end
end
```

### Align

Line the panel up with the start, centre or end of its button.

```elixir
defmodule MyAppWeb.PopoverAlign do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Popover

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-4 py-24">
      <.popover
        :for={
          {align, label} <- [
            {"start", "Start"},
            {"center", "Centre"},
            {"end", "End"}
          ]
        }
        id={"#{@id}-#{align}"}
      >
        <.popover_trigger for={"#{@id}-#{align}"}>{label}</.popover_trigger>
        <.popover_content for={"#{@id}-#{align}"} align={align} class="w-48 text-sm">
          Lined up with its button.
        </.popover_content>
      </.popover>
    </div>
    """
  end
end
```

### A live form

A form inside a popover, saved by the server.

```elixir
defmodule MyAppWeb.PopoverForm do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Popover
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input

  @impl true
  def mount(socket) do
    {:ok, assign(socket, tick: 0, open: false, saved: nil, params: %{"name" => ""}, errors: %{})}
  end

  @impl true
  def handle_event("open-change", %{"open" => open}, socket) do
    {:noreply, assign(socket, :open, open)}
  end

  def handle_event("validate", %{"label" => params}, socket) do
    # LiveView marks a field nobody has touched yet with `_unused_`, also when it
    # sends the form back after a lost connection. Its error waits.
    errors = Map.reject(validate(params), fn {field, _} -> params["_unused_" <> field] end)
    {:noreply, assign(socket, params: params, errors: errors)}
  end

  def handle_event("save", %{"label" => params}, socket) do
    case validate(params) do
      errors when errors == %{} ->
        {:noreply, assign(socket, open: false, saved: String.trim(params["name"]), errors: %{})}

      errors ->
        {:noreply, assign(socket, params: params, errors: errors)}
    end
  end

  defp validate(params) do
    if String.length(String.trim(params["name"] || "")) < 2,
      do: %{"name" => "A label needs at least 2 characters."},
      else: %{}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-3">
      <.popover id="popover-form" open={@open} on_open_change="open-change" target={@myself}>
        <.popover_trigger for="popover-form">Add a label</.popover_trigger>
        <.popover_content for="popover-form">
          <form
            id="popover-form-form"
            class="grid gap-4"
            phx-change="validate"
            phx-submit="save"
            phx-target={@myself}
          >
            <.popover_header>
              <.popover_title for="popover-form">New label</.popover_title>
              <.popover_description for="popover-form">
                The name is checked as you type.
              </.popover_description>
            </.popover_header>
            <.field
              :let={c}
              id="popover-form-name"
              name="label[name]"
              value={@params["name"]}
              label="Name"
              errors={List.wrap(@errors["name"])}
            >
              <.input {c} autocomplete="off" />
            </.field>
            <p id="popover-form-tick" class="text-xs text-muted-foreground">
              {gettext("Server updates: %{count}", count: @tick)}
            </p>
            <div class="flex justify-end gap-2">
              <.popover_close for="popover-form">
                <.button variant="outline" size="sm">Cancel</.button>
              </.popover_close>
              <.button type="submit" size="sm">Save</.button>
            </div>
          </form>
        </.popover_content>
      </.popover>
      <p id="popover-form-state" class="text-sm text-muted-foreground">
        {if @open,
          do: "The server sees the popover open.",
          else: "The server sees the popover closed."}
      </p>
      <p :if={@saved} id="popover-form-saved" class="text-sm">
        {gettext("Saved the label %{name}.", name: @saved)}
      </p>
    </div>
    """
  end
end
```

### Opened from the server

The server opens and closes it.

```elixir
defmodule MyAppWeb.PopoverServerOpen do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Popover
  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, open: false, user_closes: 0)}

  @impl true
  def handle_event("server-open", _params, socket), do: {:noreply, assign(socket, :open, true)}
  def handle_event("server-close", _params, socket), do: {:noreply, assign(socket, :open, false)}

  def handle_event("open-change", %{"open" => open}, socket) do
    closes = socket.assigns.user_closes + if(open, do: 0, else: 1)
    {:noreply, assign(socket, open: open, user_closes: closes)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-3">
      <div class="flex flex-wrap gap-2">
        <.button
          id="popover-server-open"
          variant="secondary"
          phx-click="server-open"
          phx-target={@myself}
        >
          Open from the server
        </.button>
        <.button
          id="popover-server-open-client"
          variant="ghost"
          phx-click={MojaUI.JS.open("#popover-server")}
        >
          Open in the browser
        </.button>
      </div>
      <.popover id="popover-server" open={@open} on_open_change="open-change" target={@myself}>
        <.popover_trigger for="popover-server">Open</.popover_trigger>
        <.popover_content for="popover-server">
          <div class="grid gap-4">
            <.popover_header>
              <.popover_title for="popover-server">
                Opened from the server
              </.popover_title>
              <.popover_description for="popover-server">
                {gettext("Server updates: %{count}", count: @tick)}
              </.popover_description>
            </.popover_header>
            <div class="flex flex-wrap justify-end gap-2">
              <.button
                id="popover-server-close"
                variant="outline"
                size="sm"
                phx-click="server-close"
                phx-target={@myself}
              >
                Close from the server
              </.button>
              <.button
                id="popover-server-close-client"
                size="sm"
                phx-click={MojaUI.JS.close("#popover-server")}
              >
                Close in the browser
              </.button>
            </div>
          </div>
        </.popover_content>
      </.popover>
      <p id="popover-server-state" class="text-sm text-muted-foreground">
        {if @open,
          do: "The server sees the popover open.",
          else: "The server sees the popover closed."}
      </p>
      <p id="popover-server-closes" class="text-sm text-muted-foreground">
        {gettext("Closed by the person: %{count}", count: @user_closes)}
      </p>
    </div>
    """
  end
end
```

### Content the server updates

The content keeps updating while it is open.

```elixir
defmodule MyAppWeb.PopoverLiveContent do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Popover
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label

  @impl true
  def mount(socket), do: {:ok, assign(socket, :tick, 0)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.popover id="popover-live">
        <.popover_trigger for="popover-live">Queue</.popover_trigger>
        <.popover_content for="popover-live">
          <div class="grid gap-4">
            <.popover_header>
              <.popover_title for="popover-live">
                Calls waiting
              </.popover_title>
              <.popover_description for="popover-live">
                {gettext("%{count} people are waiting.", count: waiting(@tick))}
              </.popover_description>
            </.popover_header>
            <ul id="popover-live-rows" class="grid gap-1 text-sm">
              <li :for={n <- rows(@tick)} id={"popover-live-row-#{n}"} class="flex justify-between">
                <span>{gettext("Caller %{n}", n: n)}</span>
                <span class="text-muted-foreground">
                  {gettext("%{s} s", s: @tick - n + 1)}
                </span>
              </li>
            </ul>
            <div class="grid gap-2">
              <.label for="popover-live-note">Note</.label>
              <.input id="popover-live-note" name="note" autocomplete="off" />
            </div>
          </div>
        </.popover_content>
      </.popover>
    </div>
    """
  end

  defp waiting(tick), do: rem(tick, 5) + 1

  defp rows(tick), do: Enum.to_list(tick..max(tick - 2, 0)//-1)
end
```

### Right to left

Start and end follow the reading direction.

```elixir
defmodule MyAppWeb.PopoverRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Popover

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="flex justify-center py-20">
      <.popover id={"#{@id}-pop"}>
        <.popover_trigger for={"#{@id}-pop"}>{"الإعدادات"}</.popover_trigger>
        <.popover_content for={"#{@id}-pop"} align="start" class="w-56">
          <.popover_header>
            <.popover_title for={"#{@id}-pop"}>{"المظهر"}</.popover_title>
            <.popover_description for={"#{@id}-pop"}>{"اختر ما يناسبك."}</.popover_description>
          </.popover_header>
        </.popover_content>
      </.popover>
    </div>
    """
  end
end
```

## About

Built on UI SDK's popover (`import "moja_ui/popover"`). The content stays
live, so forms and server updates inside it work while it is open.

    <.popover id="dimensions" open={@editing} on_open_change="editing">
      <.popover_trigger for="dimensions" variant="outline">Open popover</.popover_trigger>
      <.popover_content for="dimensions">
        <.popover_header>
          <.popover_title for="dimensions">Dimensions</.popover_title>
          <.popover_description for="dimensions">Set the dimensions for the layer.</.popover_description>
        </.popover_header>
        …
      </.popover_content>
    </.popover>

Every part takes `for`, the `id` of its `popover`. Function components share
no context, and UI SDK needs a stable server-rendered `id` on every part, so
each part derives its own from it: `dimensions-trigger`,
`dimensions-content`, `dimensions-title` and so on.

`popover_trigger` renders its own button, styled with the button's `variant`
and `size` (`button_variants/1`), so that the button has a server-rendered
`id` (`dimensions-trigger-button`). UI SDK gives a trigger button without an
`id` one of its own; the next patch then replaces that button, and focus can
no longer return to it when the popover closes. `popover_close` wraps the
caller's button, which needs no `id`.

The content opens under the trigger (`side="bottom"`), its start edge lined
up with the trigger's (`align="start"`), 4 px away (`side_offset`). It flips
to the other side when there is no room. `popover_anchor` marks another
element to place it against: give the content `anchor`.

`popover_title` is optional. When it is there, UI SDK points the content's
`aria-labelledby` at it, which gives the popover its name;
`popover_description` becomes `aria-describedby`.

### Opening and closing

- The person opens it with the trigger, and closes it with the trigger,
  Escape, a press outside, moving focus out of it, or a `popover_close`.
- The server owns `open`. Changing it opens or closes the popover without an
  event coming back.
- `MojaUI.JS.open("#dimensions")` and `MojaUI.JS.close("#dimensions")` open
  and close it from any `phx-click`, in the browser only: like a server
  change, they send no `on_open_change`.
- When the person opens or closes it, `on_open_change` receives
  `%{"id" => "dimensions", "open" => false}`, so the server's state can
  follow. Without `on_open_change` the server is not told.

## API Reference

### `<.popover>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | The popover's id. Every part takes it as `for` and derives its own id from it. |
| `open` | `boolean` | `false` | Whether the popover is open. The server owns it; changing it sends no event back. |
| `on_open_change` | `any` | `nil` | Event name or `%JS{}`, sent when the person opens or closes it: `%{"id" => id, "open" => boolean}`. |
| `target` | `any` | `nil` | `phx-target` for `on_open_change`. |
| `class` | `any` | `nil` | Merged onto the wrapper, which is `display: contents`. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.popover_trigger>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `popover` this part belongs to. |
| `variant` | `string` | `"outline"` | The button's variant, as on `button`: `default`, `outline`, `secondary`, `ghost`… |
| `size` | `string` | `"default"` | The button's size, as on `button`. |
| `label` | `string` | `nil` | The button's name for assistive technology. Required when it shows only an icon. |
| `class` | `any` | `nil` | Merged onto the button. |
| `rest` | `global` | `—` | Spread on the button. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The button's content. |

### `<.popover_anchor>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `popover` this part belongs to. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.popover_close>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `popover` this part belongs to. |
| `id` | `string` | `nil` | Defaults to `"<for>-close"`. Give each further `popover_close` in one popover its own. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | One button (`<.button>` or `<button>`), which closes the popover. |

### `<.popover_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `popover` this part belongs to. |
| `side` | `"top" \| "right" \| "bottom" \| "left"` | `"bottom"` | The trigger's edge it opens on. It flips to the other side when there is no room. |
| `align` | `"start" \| "center" \| "end"` | `"start"` | How it lines up with the trigger along that edge. `start` and `end` follow `dir`. |
| `side_offset` | `integer` | `4` | Pixels between the trigger and the content. |
| `align_offset` | `integer` | `0` | Pixels it shifts along the trigger's edge. |
| `anchor` | `boolean` | `false` | Places it against the `popover_anchor` of the same popover instead of the trigger. |
| `class` | `any` | `nil` | Merged with the content's classes; yours win (`w-80`). |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.popover_header>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.popover_title>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `popover` this part belongs to. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.popover_description>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `for` (Required) | `string` | `—` | The `id` of the `popover` this part belongs to. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## Keyboard

Pattern: Dialog (non-modal)

| Key | Action |
| --- | --- |
| `Enter` | On the trigger: opens or closes the popover. Focus moves to the first focusable element inside |
| `Space` | On the trigger: opens or closes the popover |
| `Tab` | Moves through the popover in order; from the last element, to the element after the trigger, which closes it |
| `Shift + Tab` | From the first element, back to the trigger |
| `Escape` | Closes the popover and returns focus to the trigger |
