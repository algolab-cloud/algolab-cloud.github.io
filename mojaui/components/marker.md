# Marker

A separator inside a chat: a date, a status line, an icon row.

```elixir
defmodule MyAppWeb.MarkerStatus do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Marker
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-lg flex-col gap-4 p-6">
      <.marker role="status">
        <.marker_icon>
          <.icon name="loader-circle" class="animate-spin motion-reduce:animate-none" />
        </.marker_icon>
        <.marker_content>Searching the notes…</.marker_content>
      </.marker>
      <.marker>
        <.marker_icon><.icon name="check" /></.marker_icon>
        <.marker_content>
          {gettext("Notes found · %{count} matches", count: 3)}
        </.marker_content>
      </.marker>
      <.marker href="#results">
        <.marker_icon><.icon name="chevron-right" class="rtl:-scale-x-100" /></.marker_icon>
        <.marker_content>Show all results</.marker_content>
      </.marker>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add marker
```

## Usage

```heex
<.marker variant="separator">
  <.marker_content>Today</.marker_content>
</.marker>
```

While something is being worked on, let the text shine, and swap it when the work is done:

```heex
<.marker role="status">
  <.marker_content shimmer={@working}>
    {if @working, do: "Reading 12 invoices…", else: "12 invoices read"}
  </.marker_content>
</.marker>
```

## Composition

```text
marker
├── marker_icon
└── marker_content
```

## Accessibility

A line that changes by itself needs `role="status"`, so a screen reader hears the new text. The icon is hidden from it and the shine says nothing, so write what happens in words. The shine stops when the reader asks for less motion.

## Examples

### Work in progress

A calm shine passes over the text until the work is done.

```elixir
defmodule MyAppWeb.MarkerShimmer do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Marker

  @impl true
  def update(assigns, socket) do
    {:ok, socket |> assign(assigns) |> assign_new(:working, fn -> true end)}
  end

  @impl true
  def handle_event("toggle", _params, socket) do
    {:noreply, update(socket, :working, &(not &1))}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-lg flex-col items-start gap-4 p-6">
      <.marker role="status">
        <.marker_icon :if={not @working}><.icon name="check" /></.marker_icon>
        <.marker_content shimmer={@working}>
          {if @working,
            do: "Reading 12 invoices…",
            else: "12 invoices read"}
        </.marker_content>
      </.marker>
      <.button
        id={"#{@id}-toggle"}
        variant="outline"
        size="sm"
        phx-click="toggle"
        phx-target={@myself}
      >
        {if @working, do: "Finish", else: "Start again"}
      </.button>
    </div>
    """
  end
end
```

### Variants

Default, separator and border.

```elixir
defmodule MyAppWeb.MarkerVariants do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Marker

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-4">
      <.marker>
        <.marker_content>A quiet note</.marker_content>
      </.marker>
      <.marker variant="separator">
        <.marker_content>A separator</.marker_content>
      </.marker>
      <.marker variant="border">
        <.marker_content>A row with a line under it</.marker_content>
      </.marker>
    </div>
    """
  end
end
```

### Separator and border

A label between two lines marks a new day or a new part.

```elixir
defmodule MyAppWeb.MarkerSeparator do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Marker

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-lg flex-col gap-6 p-6">
      <.marker variant="separator">
        <.marker_content>Today</.marker_content>
      </.marker>
      <.marker variant="separator">
        <.marker_content>Unread</.marker_content>
      </.marker>
      <.marker variant="border">
        <.marker_content>Session ended</.marker_content>
      </.marker>
    </div>
    """
  end
end
```

### Border

A line under the row splits a long history into parts.

```elixir
defmodule MyAppWeb.MarkerBorder do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Marker

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-3">
      <.marker variant="border">
        <.marker_icon><.icon name="calendar" /></.marker_icon>
        <.marker_content>Monday</.marker_content>
      </.marker>
      <p class="text-sm">Order placed and paid.</p>
      <.marker variant="border">
        <.marker_icon><.icon name="calendar" /></.marker_icon>
        <.marker_content>Tuesday</.marker_content>
      </.marker>
      <p class="text-sm">Parcel handed to the driver.</p>
    </div>
    """
  end
end
```

### With icon

An icon says what happened. It is decoration, so the words carry the meaning.

```elixir
defmodule MyAppWeb.MarkerWithIcon do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Marker

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-3">
      <.marker :for={
        {name, text} <- [
          {"user", "The chat was given to the front desk"},
          {"file-text", "A receipt was attached"},
          {"circle-check", "The request was closed"}
        ]
      }>
        <.marker_icon><.icon name={name} /></.marker_icon>
        <.marker_content>{text}</.marker_content>
      </.marker>
    </div>
    """
  end
end
```

### Links and buttons

With href it is a link, with type it is a button.

```elixir
defmodule MyAppWeb.MarkerLinksButtons do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Marker

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns)

    {:ok,
     socket
     |> assign_new(:shown, fn -> false end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-3">
      <.marker href="#history">
        <.marker_icon><.icon name="external-link" /></.marker_icon>
        <.marker_content>Open the full history</.marker_content>
      </.marker>
      <.marker type="button" phx-click="toggle" phx-target={@myself} aria-expanded={to_string(@shown)}>
        <.marker_icon><.icon name="info" /></.marker_icon>
        <.marker_content>What changed?</.marker_content>
      </.marker>
      <p :if={@shown} class="text-sm">The delivery day moved to Friday.</p>
    </div>
    """
  end

  @impl true
  def handle_event("toggle", _params, socket), do: {:noreply, update(socket, :shown, &(!&1))}
end
```

### Right to left

The icon starts at the right.

```elixir
defmodule MyAppWeb.MarkerRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Marker

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar" class="flex w-full max-w-md flex-col gap-3">
      <.marker variant="separator">
        <.marker_content>{"اليوم"}</.marker_content>
      </.marker>
      <.marker>
        <.marker_icon><.icon name="check" /></.marker_icon>
        <.marker_content>{"تم تسليم الطلب"}</.marker_content>
      </.marker>
    </div>
    """
  end
end
```

## About

Markup only, no JavaScript. The look is shadcn/ui new-york v4's `marker` and
its parts:

    <.marker variant="separator"><.marker_content>Today</.marker_content></.marker>
    <.marker><.marker_icon><.icon name="loader-circle" /></.marker_icon><.marker_content>Searching…</.marker_content></.marker>

`variant` is `default` (a row of muted text with an optional icon),
`separator` (the content centred between two hairlines) and `border` (a
bottom hairline under the whole row).

`shimmer` on `marker_content` lets a calm shine pass over the text while
something is being worked on. It is only looks: say what happens in words and
put `role="status"` on the marker, so a screen reader hears it too. With
reduced motion the text stands still in its usual colour. The movement is the
`moja-shimmer` keyframes of `moja_ui.css`; in an app with an older copy of that
file the text just stands still.

    <.marker role="status"><.marker_content shimmer>Working…</.marker_content></.marker>

With `navigate`, `patch` or `href` the marker renders a link — an "all
reactions" or "expand" marker, for instance — and with `type` a button.
Links inside `marker_content` are underlined.

## API Reference

### `<.marker>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `variant` | `"default" \| "separator" \| "border"` | `"default"` |  |
| `navigate` | `string` | `nil` | Renders a link that navigates (a new LiveView). |
| `patch` | `string` | `nil` | Renders a link that patches the current LiveView. |
| `href` | `string` | `nil` | Renders a plain link. |
| `type` | `string` | `nil` | Renders a `<button>` of this type (`button`, `submit`, `reset`) instead of a `div`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the `div`, the link or the button: `phx-click`, `aria-*`. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | `marker_icon` and `marker_content`, or any content. |

### `<.marker_icon>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | An `icon`. |

### `<.marker_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `shimmer` | `boolean` | `false` | A calm shine moves over the text, for work in progress. Off with reduced motion. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The marker text. |

## Keyboard

Pattern: none

No keys of its own. A marker that is a link or a button is reached with
