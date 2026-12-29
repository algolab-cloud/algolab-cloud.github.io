# Button

A button, or a link that looks like one, in six variants and eight sizes, with a loading state and labels that report back.

```elixir
defmodule MyAppWeb.ButtonDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button>Send quote</.button>
      <.button variant="outline">Save draft</.button>
      <.button variant="ghost">Discard</.button>
      <.button variant="outline" size="icon" label="More options"><.icon name="ellipsis" /></.button>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add button
```

## Usage

```heex
<.button variant="outline">Save</.button>
```

`variant` and `size` pick the look; `loading` shows a spinner.

Use `state` when a person waits for an answer, such as after Save: the label says what is going on and how it ended. Set it back to `idle` after about two seconds. For work that takes longer or can be left alone, use a toast.

## Accessibility

An icon-only button needs `label`. A button that goes to a page should be a link: pass `navigate`, `patch` or `href`. The theme decides the pointer cursor, not the component.

## Button or toggle

A `button` does something once. A `toggle` stays on or off.

## Examples

### Sizes

xs, sm, the default and lg.

```elixir
defmodule MyAppWeb.ButtonSizes do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.button size="xs" variant="outline">Extra small</.button>
      <.button size="sm" variant="outline">Small</.button>
      <.button size="default" variant="outline">Default</.button>
      <.button size="lg" variant="outline">Large</.button>
    </div>
    """
  end
end
```

### Default

The primary action of a screen. Use one.

```elixir
defmodule MyAppWeb.ButtonDefault do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button variant="default">Create order</.button>
      <.button variant="default" disabled>Disabled</.button>
    </div>
    """
  end
end
```

### Outline

A secondary action with a border.

```elixir
defmodule MyAppWeb.ButtonOutline do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button variant="outline">Export</.button>
      <.button variant="outline" disabled>Disabled</.button>
    </div>
    """
  end
end
```

### Secondary

A filled but quiet action.

```elixir
defmodule MyAppWeb.ButtonSecondary do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button variant="secondary">Preview</.button>
      <.button variant="secondary" disabled>Disabled</.button>
    </div>
    """
  end
end
```

### Ghost

No surface until hovered, for toolbars and rows.

```elixir
defmodule MyAppWeb.ButtonGhost do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button variant="ghost">Skip for now</.button>
      <.button variant="ghost" disabled>Disabled</.button>
    </div>
    """
  end
end
```

### Destructive

For actions that remove something.

```elixir
defmodule MyAppWeb.ButtonDestructive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button variant="destructive">Delete account</.button>
      <.button variant="destructive" disabled>Disabled</.button>
    </div>
    """
  end
end
```

### Link

A button that looks like a text link.

```elixir
defmodule MyAppWeb.ButtonTextLink do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button variant="link">Read the terms</.button>
      <.button variant="link" disabled>Disabled</.button>
    </div>
    """
  end
end
```

### Icon

Square buttons with an icon alone. Each needs a label.

```elixir
defmodule MyAppWeb.ButtonIcon do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col gap-6 p-6">
      <div class="flex flex-wrap items-center gap-4">
        <.button size="icon-xs" variant="outline" label="Add item">
          <.icon name="plus" />
        </.button>
        <.button size="icon-sm" variant="outline" label="Add item">
          <.icon name="plus" />
        </.button>
        <.button size="icon" variant="outline" label="Add item">
          <.icon name="plus" />
        </.button>
        <.button size="icon-lg" variant="outline" label="Add item">
          <.icon name="plus" />
        </.button>
        <.button size="icon" variant="ghost" label="More options">
          <.icon name="ellipsis" />
        </.button>
      </div>
      <div class="flex flex-wrap items-center gap-4">
        <.button>
          <.icon name="plus" />
          New item
        </.button>
        <.button variant="secondary">
          Next
          <.icon name="arrow-right" class="rtl:-scale-x-100" />
        </.button>
      </div>
    </div>
    """
  end
end
```

### With an icon

An icon before or after the text.

```elixir
defmodule MyAppWeb.ButtonWithIcon do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button><.icon name="plus" />New contact</.button>
      <.button variant="outline"><.icon name="download" />Download</.button>
      <.button variant="secondary">Next step<.icon
        name="arrow-right"
        class="rtl:-scale-x-100"
      /></.button>
    </div>
    """
  end
end
```

### Loading

loading shows a spinner and stops a second press.

```elixir
defmodule MyAppWeb.ButtonLoading do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.button loading>Saving</.button>
      <.button loading variant="outline">Saving</.button>
      <.button loading variant="secondary" size="sm">Saving</.button>
      <.button loading variant="destructive">Deleting</.button>
    </div>
    """
  end
end
```

### A button that reports back

state changes the label in place, and the button keeps its width.

```elixir
defmodule MyAppWeb.ButtonStates do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket), do: {:ok, assign(socket, save: "idle", send: "idle")}

  # The "work" is a timer: what the button says follows the server.
  @impl true
  def update(%{step: {button, state}} = assigns, socket) do
    if state != "idle", do: next(assigns.id, button, "idle", 1800)
    {:ok, assign(socket, button, state)}
  end

  def update(assigns, socket), do: {:ok, assign(socket, assigns)}

  @impl true
  def handle_event("save", _params, socket) do
    next(socket.assigns.id, :save, "success", 1400)
    {:noreply, assign(socket, save: "loading")}
  end

  def handle_event("send", _params, socket) do
    next(socket.assigns.id, :send, "error", 1400)
    {:noreply, assign(socket, send: "loading")}
  end

  defp next(id, button, state, after_ms),
    do: send_update_after(__MODULE__, [id: id, step: {button, state}], after_ms)

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.button
        id="button-state-save"
        state={@save}
        loading_label="Saving"
        phx-click="save"
        phx-target={@myself}
      >
        Save changes
      </.button>
      <.button
        id="button-state-send"
        variant="outline"
        state={@send}
        loading_label="Sending"
        error_label="Not sent"
        phx-click="send"
        phx-target={@myself}
      >
        <.icon name="send" />Send receipt
      </.button>
    </div>
    """
  end
end
```

### Button group

Related actions joined into one control.

```elixir
defmodule MyAppWeb.ButtonButtonGroup do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.ButtonGroup
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button_group label="Message actions">
        <.button variant="outline">Reply</.button>
        <.button variant="outline">Forward</.button>
        <.button variant="outline" size="icon" label="More options"><.icon name="ellipsis" /></.button>
      </.button_group>
    </div>
    """
  end
end
```

### As a link

With navigate, patch or href the button is a real link.

```elixir
defmodule MyAppWeb.ButtonLink do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.button navigate="/components/button">Navigate</.button>
      <.button href="/docs/installation" variant="outline">
        Plain link
      </.button>
      <.button href="/docs/installation" variant="link">
        Text link
      </.button>
      <.button href="/docs/installation" variant="secondary" disabled>
        Disabled link
      </.button>
    </div>
    """
  end
end
```

### Variants

All six variants side by side.

```elixir
defmodule MyAppWeb.ButtonVariants do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-4 p-6">
      <.button variant="default">Default</.button>
      <.button variant="secondary">Secondary</.button>
      <.button variant="destructive">Destructive</.button>
      <.button variant="outline">Outline</.button>
      <.button variant="ghost">Ghost</.button>
      <.button variant="link">Link</.button>
      <.button disabled>Disabled</.button>
    </div>
    """
  end
end
```

### Movement under the pointer

An arrow that leads on, and one that leads back. Rest the pointer on them, or use Tab.

```elixir
defmodule MyAppWeb.ButtonHover do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center justify-center gap-3 p-6">
      <.button variant="outline" hover="nudge-back">
        <.icon name="arrow-left" class="rtl:-scale-x-100" />Back
      </.button>
      <.button hover="nudge">
        Next step<.icon name="arrow-right" class="rtl:-scale-x-100" />
      </.button>
    </div>
    """
  end
end
```

### Right to left

Icons stay on the leading side and arrows flip.

```elixir
defmodule MyAppWeb.ButtonRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="flex flex-wrap items-center gap-3 p-6">
      <.button><.icon name="plus" />New contact</.button>
      <.button variant="outline">Next step<.icon
        name="arrow-right"
        class="rtl:-scale-x-100"
      /></.button>
    </div>
    """
  end
end
```

## About

Markup only, no JavaScript. It renders a `<button>`, or a link when
`navigate`, `patch` or `href` is given, with the same classes. Variants and
sizes are shadcn/ui new-york v4's.

    <.button>Save</.button>
    <.button variant="outline" size="sm" phx-click="refresh">Refresh</.button>
    <.button variant="destructive" loading={@deleting}>Delete</.button>
    <.button navigate="/payments">View payments</.button>
    <.button size="icon" label="Close"><.icon name="x" /></.button>

A disabled link has no `href` and carries `aria-disabled="true"`, because a
link has no `disabled` state of its own. `loading` disables the button, sets
`aria-busy="true"` and puts a spinner and the word "Loading" (for screen
readers) before the content.

For work the server does, `state` lets the button report back. The label changes
in place, from yours to "Loading", then "Done" or "Failed", and the button keeps
the width of its longest label. The server sets the state, and sets it back to
`idle` when the answer has been read:

    <.button state={@save} loading_label="Saving" phx-click="save">Save changes</.button>

A press makes the button a little smaller while it is held. `--motion: 0` in the
theme, or a person's own setting for less motion, turns both movements off.

`hover="nudge"` moves the last icon a little along the line while the pointer or the
keyboard focus is on the button, for an arrow that leads on. `nudge-back` moves the
first one back. Both turn round in right-to-left text:

    <.button hover="nudge">Next<.icon name="arrow-right" class="rtl:-scale-x-100" /></.button>

An icon size (`icon`, `icon-xs`, `icon-sm`, `icon-lg`) has no visible text, so
`label` is required there: it becomes the `aria-label`. Rendering without it
raises an `ArgumentError`.

`button_variants/1` returns the same classes as a string, so another component
(a pagination link, a dialog action) can borrow them.

## API Reference

### `<.button>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `"button" \| "submit" \| "reset"` | `"button"` | The `type` of the `<button>`. Ignored when the button renders a link. |
| `variant` | `"default" \| "destructive" \| "outline" \| "secondary" \| "ghost" \| "link"` | `"default"` |  |
| `size` | `"default" \| "xs" \| "sm" \| "lg" \| "icon" \| "icon-xs" \| "icon-sm" \| "icon-lg"` | `"default"` | `icon`, `icon-xs`, `icon-sm` and `icon-lg` are squares and need `label`. |
| `hover` | `"none" \| "nudge" \| "nudge-back"` | `"none"` | Under the pointer the last icon moves a little on, or the first one a little back. |
| `navigate` | `string` | `nil` | Renders a link that navigates (a new LiveView). |
| `patch` | `string` | `nil` | Renders a link that patches the current LiveView. |
| `href` | `string` | `nil` | Renders a plain link. |
| `loading` | `boolean` | `false` | Disables the button, sets `aria-busy` and shows a spinner and a hidden "Loading" before the content. |
| `state` | `nil \| "idle" \| "loading" \| "success" \| "error"` | `nil` | For a button that reports back: the label changes in place, and the width stays that of the longest one. `loading` also disables the button. The server owns it. |
| `loading_label` | `string` | `nil` | Shown in the state `loading`. Defaults to "Loading". |
| `success_label` | `string` | `nil` | Shown in the state `success`. Defaults to "Done". |
| `error_label` | `string` | `nil` | Shown in the state `error`. Defaults to "Failed". |
| `disabled` | `boolean` | `false` | A link has no `href` and `aria-disabled="true"` while disabled. |
| `label` | `string` | `nil` | The accessible name (`aria-label`). Required for the icon sizes. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the `button` or the link: `phx-click`, `form`, `name`, `value`, `aria-*`. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## Keyboard

Pattern: Button

| Key | Action |
| --- | --- |
| `Enter` | Activates the button, or follows the link |
| `Space` | Activates the button (a link is not activated by it) |
