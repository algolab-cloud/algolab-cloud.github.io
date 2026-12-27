# Collapsible

A section that one trigger shows and hides, on a native details element.

```elixir
defmodule MyAppWeb.CollapsibleBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Collapsible
  import MyAppWeb.Components.UI.Button, only: [button_variants: 1]
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-sm flex-col gap-2 p-6">
      <h3 class="text-sm font-semibold">Starred repositories</h3>
      <div class="rounded-md border px-4 py-2 font-mono text-sm">{"acme/ui"}</div>
      <div class="rounded-md border px-4 py-2 font-mono text-sm">{"acme/docs"}</div>
      <.collapsible id="collapsible-basic" class="group flex flex-col gap-2">
        <.collapsible_trigger
          id="collapsible-basic-trigger"
          class={button_variants(variant: "ghost", size: "sm") <> " self-start"}
        >
          <span class="group-open:hidden">Show 3 more</span>
          <span class="hidden group-open:inline">Show less</span>
          <.icon name="chevrons-up-down" />
        </.collapsible_trigger>
        <.collapsible_content class="flex flex-col gap-2">
          <div class="rounded-md border px-4 py-2 font-mono text-sm">{"acme/billing"}</div>
          <div class="rounded-md border px-4 py-2 font-mono text-sm">{"acme/sms-gateway"}</div>
          <div class="rounded-md border px-4 py-2 font-mono text-sm">{"acme/dashboards"}</div>
        </.collapsible_content>
      </.collapsible>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add collapsible
```

## Usage

```heex
<.collapsible id="more">
  <.collapsible_trigger>Show more</.collapsible_trigger>
  <.collapsible_content>The rest of it.</.collapsible_content>
</.collapsible>
```

With `on_open_change` the server owns `open`; spread `:let` onto the trigger.

## Composition

```text
collapsible
├─ collapsible_trigger
└─ collapsible_content
```

## Accessibility

The trigger reports whether it is open. Write text that makes sense in both states.

## Collapsible or accordion

Use `collapsible` for one section and `accordion` for a set of headed sections.

## Examples

### Settings panel

The everyday settings show; the rest wait behind a heading.

```elixir
defmodule MyAppWeb.CollapsibleSettings do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Card
  import MyAppWeb.Components.UI.Collapsible
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Input

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm p-6">
      <.card>
        <.card_header>
          <.card_title>Call settings</.card_title>
        </.card_header>
        <.card_content class="grid gap-4">
          <.field
            :let={c}
            id="collapsible-settings-ring"
            name="ring"
            label="Ring for (seconds)"
          >
            <.input {c} type="number" value="20" />
          </.field>
          <.collapsible id="collapsible-settings" class="group grid gap-4">
            <.collapsible_trigger class="flex w-full items-center justify-between rounded-md text-sm font-medium">
              Advanced <.icon name="chevrons-up-down" />
            </.collapsible_trigger>
            <.collapsible_content class="grid gap-4">
              <.field
                :let={c}
                id="collapsible-settings-retry"
                name="retry"
                label="Retry after (minutes)"
              >
                <.input {c} type="number" value="5" />
              </.field>
              <.field
                :let={c}
                id="collapsible-settings-limit"
                name="limit"
                label="Calls at once"
              >
                <.input {c} type="number" value="3" />
              </.field>
            </.collapsible_content>
          </.collapsible>
        </.card_content>
      </.card>
    </div>
    """
  end
end
```

### File tree

Folders that open one inside another.

```elixir
defmodule MyAppWeb.CollapsibleFileTree do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Collapsible
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xs p-6">
      <.collapsible id="collapsible-tree-lib" open class="group">
        <.collapsible_trigger class="flex w-full items-center gap-2 rounded-md px-2 py-1 text-sm hover:bg-accent">
          <.icon
            name="chevron-right"
            class="transition-transform group-open:rotate-90 rtl:-scale-x-100"
          />{"lib"}
        </.collapsible_trigger>
        <.collapsible_content class="ms-4 border-s ps-2">
          <.collapsible id="collapsible-tree-web" class="group/web">
            <.collapsible_trigger class="flex w-full items-center gap-2 rounded-md px-2 py-1 text-sm hover:bg-accent">
              <.icon
                name="chevron-right"
                class="transition-transform group-open/web:rotate-90 rtl:-scale-x-100"
              />{"web"}
            </.collapsible_trigger>
            <.collapsible_content class="ms-4 border-s ps-2">
              <p class="flex items-center gap-2 px-2 py-1 text-sm">
                <.icon name="file-text" />{"router.ex"}
              </p>
            </.collapsible_content>
          </.collapsible>
          <p class="flex items-center gap-2 px-2 py-1 text-sm">
            <.icon name="file-text" />{"app.ex"}
          </p>
        </.collapsible_content>
      </.collapsible>
    </div>
    """
  end
end
```

### Owned by the server

The server owns the open state.

```elixir
defmodule MyAppWeb.CollapsibleServerOwned do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Collapsible
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  def mount(socket), do: {:ok, assign(socket, tick: 0, open: false, changes: 0)}

  def handle_event("open-change", %{"open" => open}, socket) do
    {:noreply, assign(socket, open: open == "true", changes: socket.assigns.changes + 1)}
  end

  def handle_event("server-open", _params, socket), do: {:noreply, assign(socket, :open, true)}
  def handle_event("server-close", _params, socket), do: {:noreply, assign(socket, :open, false)}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-sm flex-col items-start gap-3 p-6" data-tick={@tick}>
      <div class="flex flex-wrap gap-2">
        <.button
          id="collapsible-server-open"
          variant="outline"
          size="sm"
          phx-click="server-open"
          phx-target={@myself}
        >
          Open from the server
        </.button>
        <.button
          id="collapsible-server-close"
          variant="ghost"
          size="sm"
          phx-click="server-close"
          phx-target={@myself}
        >
          Close from the server
        </.button>
      </div>
      <p id="collapsible-server-state" class="text-sm text-muted-foreground">
        {if @open,
          do: "The server sees the section open.",
          else: "The server sees the section closed."}
      </p>
      <p id="collapsible-server-changes" class="text-sm text-muted-foreground">
        {gettext("Changes by the person: %{count}", count: @changes)}
      </p>
      <.collapsible
        :let={c}
        id="collapsible-server"
        open={@open}
        on_open_change="open-change"
        target={@myself}
        class="flex w-full flex-col gap-2"
      >
        <.collapsible_trigger
          {c}
          id="collapsible-server-trigger"
          label="Toggle details"
          class={button_variants(variant: "outline", size: "icon") <> " self-start"}
        >
          <.icon name="chevrons-up-down" />
        </.collapsible_trigger>
        <.collapsible_content class="rounded-md border px-4 py-3 text-sm">
          {gettext("Server updates: %{count}", count: @tick)}
        </.collapsible_content>
      </.collapsible>
    </div>
    """
  end
end
```

### Open across server updates

Stays open while the server updates the page.

```elixir
defmodule MyAppWeb.CollapsibleTick do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Collapsible
  import MyAppWeb.Components.UI.Button, only: [button_variants: 1]
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} class="p-6" data-tick={@tick}>
      <.collapsible id="collapsible-tick" class="flex w-full max-w-sm flex-col gap-2">
        <.collapsible_trigger
          id="collapsible-tick-trigger"
          label="Toggle details"
          class={button_variants(variant: "outline", size: "icon") <> " self-start"}
        >
          <.icon name="chevrons-up-down" />
        </.collapsible_trigger>
        <.collapsible_content class="rounded-md border px-4 py-3 text-sm">
          <p id="collapsible-tick-count">
            {gettext("Server updates: %{count}", count: @tick)}
          </p>
        </.collapsible_content>
      </.collapsible>
    </div>
    """
  end
end
```

### Right to left

The heading reads from the right.

```elixir
defmodule MyAppWeb.CollapsibleRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Collapsible
  import MyAppWeb.Components.UI.Icon

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full max-w-sm p-6">
      <.collapsible id="collapsible-rtl">
        <.collapsible_trigger class="flex w-full items-center justify-between rounded-md border px-3 py-2 text-sm font-medium">
          Order details <.icon name="chevrons-up-down" />
        </.collapsible_trigger>
        <.collapsible_content class="mt-2 rounded-md border px-3 py-2 text-sm">
          Two items, delivered on Friday.
        </.collapsible_content>
      </.collapsible>
    </div>
    """
  end
end
```

## About

Markup only, no JavaScript. It is a native `<details>`: the trigger is its
`<summary>`, so the browser opens and closes it, and Enter and Space work with
no code of ours.

    <.collapsible id="more">
      <.collapsible_trigger class={button_variants(variant: "ghost", size: "sm")}>
        Show more
      </.collapsible_trigger>
      <.collapsible_content>The rest of the list</.collapsible_content>
    </.collapsible>

A `<summary>` must be the first child of its `<details>`, so the trigger is a
`<summary>` that you style (`button_variants/1` gives the classes of a button),
not a button inside one. With only an icon in it, give the trigger a `label`.

### Who owns the open state

Without `on_open_change` the browser owns it. `open` is only the starting
state, and LiveView leaves the element's `open` attribute alone in later
patches (`phx-mounted={JS.ignore_attributes("open")}`), so a section a person
opened stays open while the server updates what is inside it.

With `on_open_change` the server owns it. A click on the trigger pushes the
event with `%{"id" => id, "open" => "true" | "false"}` (the new state, as a
string), and your handler assigns `open`, which the next render shows. The
trigger needs the same event, so spread the root's `:let` map onto it:

    <.collapsible :let={c} id="more" open={@open} on_open_change="toggle_more">
      <.collapsible_trigger {c}>Show more</.collapsible_trigger>
      <.collapsible_content>…</.collapsible_content>
    </.collapsible>

A server-owned section that a patch reaches in the instant between the click
and your handler's answer can flicker once.

## API Reference

### `<.collapsible>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | Required with `on_open_change`, which sends it back as `id`. |
| `open` | `boolean` | `false` | The open state: the starting state, or the server's state with `on_open_change`. |
| `on_open_change` | `any` | `nil` | Event name or `%JS{}`; the server then owns `open`. Receives `%{"id" => id, "open" => "true" \| "false"}`, the state the click asks for. |
| `target` | `any` | `nil` | `phx-target` for `on_open_change`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | A `collapsible_trigger` and a `collapsible_content`. `:let` gives `%{for:, open:, on_open_change:, target:}`: spread it on the trigger. |

### `<.collapsible_trigger>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `string` | `nil` | The accessible name (`aria-label`). Required when the trigger holds only an icon. |
| `for` | `string` | `nil` | The root's id, from the root's `:let`. |
| `open` | `boolean` | `false` | The server's open state, from the root's `:let`. |
| `on_open_change` | `any` | `nil` | From the root's `:let`. |
| `target` | `any` | `nil` | From the root's `:let`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

### `<.collapsible_content>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  |  |

## Keyboard

Pattern: Disclosure (Show/Hide)

| Key | Action |
| --- | --- |
| `Enter`, `Space` | Opens or closes the section the focused trigger controls |
| `Tab`, `Shift+Tab` | Moves focus to the next or the previous focusable element |
