# Sonner

Toasts: short notices in a corner of the screen from the flash or from push_event, which hide by themselves.

```elixir
defmodule MyAppWeb.SonnerAction do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, archived: 0, undone: 0)}

  # The action's `target` is this component's root, so the Undo event comes
  # back here and not to the page's LiveView.
  @impl true
  def handle_event("archive", _params, socket) do
    {:noreply,
     socket
     |> update(:archived, &(&1 + 1))
     |> MojaUI.Toast.push("Message archived",
       action: [
         label: "Undo",
         event: "undo",
         target: "#" <> socket.assigns.id
       ]
     )}
  end

  def handle_event("undo", %{"id" => _toast_id}, socket) do
    {:noreply, socket |> update(:archived, &max(&1 - 1, 0)) |> update(:undone, &(&1 + 1))}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-col items-start gap-3">
      <.button id="sonner-archive" variant="outline" phx-click="archive" phx-target={@myself}>
        Archive message
      </.button>
      <p id="sonner-archived" class="text-sm text-muted-foreground">
        {gettext("Archived: %{count}", count: @archived)}
      </p>
      <p id="sonner-undone" class="text-sm text-muted-foreground">
        {gettext("Undone: %{count}", count: @undone)}
      </p>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add sonner
```

## Usage

Put one `toaster/1` in your layout, then push toasts from the server.

```heex
<.toaster id="toaster" flash={%{}} />
```

In an event handler: `MojaUI.Toast.push(socket, "Saved", variant: "success")`.

## What to say

A toast disappears. Use it to confirm something done, never for the only copy of an error the person must act on.

## Examples

### Variants

Default, success, info, warning and error.

```elixir
defmodule MyAppWeb.SonnerVariants do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  @impl true
  def handle_event("show", %{"variant" => variant}, socket) do
    {:noreply, MojaUI.Toast.push(socket, text(variant), variant: variant)}
  end

  defp text("default"), do: "Event has been created"
  defp text("success"), do: "Event has been created"
  defp text("info"), do: "Be at the area 10 minutes before the event time"
  defp text("warning"), do: "Event start time cannot be earlier than 8am"
  defp text("error"), do: "Event has not been created"

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-2">
      <.button
        :for={
          {variant, label} <- [
            {"default", "Default"},
            {"success", "Success"},
            {"info", "Info"},
            {"warning", "Warning"},
            {"error", "Error"}
          ]
        }
        id={"sonner-variant-" <> variant}
        variant="outline"
        phx-click="show"
        phx-value-variant={variant}
        phx-target={@myself}
      >
        {label}
      </.button>
    </div>
    """
  end
end
```

### Loading, then done

A loading toast that turns into the result when the server finishes.

```elixir
defmodule MyAppWeb.SonnerPromiseLike do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, saving: false)}

  # A loading toast first; when the work is done, a toast with the same id
  # replaces it in place. The "work" here is a timer.
  @impl true
  def update(%{saved: true}, socket) do
    {:ok,
     socket
     |> assign(:saving, false)
     |> MojaUI.Toast.push("Settings saved",
       id: "settings-save",
       variant: "success",
       description: "Your changes are live."
     )}
  end

  def update(assigns, socket), do: {:ok, assign(socket, assigns)}

  @impl true
  def handle_event("save", _params, socket) do
    send_update_after(__MODULE__, [id: socket.assigns.id, saved: true], 1500)

    {:noreply,
     socket
     |> assign(:saving, true)
     |> MojaUI.Toast.push("Saving settings…",
       id: "settings-save",
       variant: "loading"
     )}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.button id="sonner-save" phx-click="save" phx-target={@myself} loading={@saving}>
        Save settings
      </.button>
    </div>
    """
  end
end
```

### From push_event

The server pushes a toast from any event.

```elixir
defmodule MyAppWeb.SonnerPushEvent do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  # The raw event, without the MojaUI.Toast helper. Two seconds, so the
  # browser test can watch it hide.
  @impl true
  def handle_event("show", _params, socket) do
    {:noreply,
     push_event(socket, "moja:toast", %{
       title: "Event has been created",
       description: "Sunday, December 03, 2023 at 9:00 AM",
       duration: 2000
     })}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id}>
      <.button id="sonner-push" variant="outline" phx-click="show" phx-target={@myself}>
        Show toast
      </.button>
    </div>
    """
  end
end
```

### From the flash

LiveView flash messages shown as toasts.

```elixir
defmodule MyAppWeb.SonnerFlash do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button

  @impl true
  def handle_event("flash", %{"kind" => kind}, socket) when kind in ~w(info success error) do
    {:noreply,
     socket |> put_flash(kind, message(kind)) |> push_navigate(to: socket.assigns.this_page)}
  end

  def handle_event("save-and-continue", _params, socket) do
    {:noreply,
     socket
     |> put_flash(:success, "Saved. This is the next page.")
     |> push_navigate(to: socket.assigns.next_page)}
  end

  def handle_event("continue", _params, socket),
    do: {:noreply, push_navigate(socket, to: socket.assigns.next_page)}

  defp message("info"), do: "Your profile was updated."
  defp message("success"), do: "The invoice was sent."
  defp message("error"), do: "The payment failed."

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex flex-wrap items-center gap-2">
      <.button
        :for={
          {kind, label} <- [
            {"info", "Info"},
            {"success", "Success"},
            {"error", "Error"}
          ]
        }
        id={"sonner-flash-" <> kind}
        variant="outline"
        phx-click="flash"
        phx-value-kind={kind}
        phx-target={@myself}
      >
        {label}
      </.button>
      <.button id="sonner-flash-save" phx-click="save-and-continue" phx-target={@myself}>
        Save and continue
      </.button>
      <.button id="sonner-flash-continue" variant="ghost" phx-click="continue" phx-target={@myself}>
        Continue without saving
      </.button>
    </div>
    """
  end
end
```

## About

Markup plus a colocated hook (`phx-hook=".Sonner"`), no UI SDK. Put one
`toaster` in the app layout, where the flash used to be:

    <.toaster id="toaster" flash={@flash} />

Toasts come from two places:

- **The flash.** `put_flash(socket, :info, "Saved")`, and `:error`,
  `:success` and `:warning` the same way. The server renders the message and
  the hook shows it, then clears the flash with `lv:clear-flash`, so a toast
  already shown is not shown again after a live navigation. A flash set just
  before `push_navigate/2` appears on the next page.
- **An event.** `MojaUI.Toast.push(socket, "Saved", description: "…",
  variant: "success")`, or the event itself:
  `push_event(socket, "moja:toast", %{title: "Saved", variant: "success"})`.
  The payload takes `title`, `description`, `variant` (`default`, `success`,
  `info`, `warning`, `error`, `loading`), `duration` (milliseconds, or
  `"infinity"`), `id` and `action` (`%{label: "Undo", event: "undo"}`, with
  `target`, a CSS selector inside a live component, for `phx-target`). The
  action button sends its `event` with `%{"id" => toast_id}` and closes the
  toast. A toast with the `id` of one already shown replaces it in place,
  so a `loading` toast can turn into a `success` toast.

A toast hides after its `duration` (4 seconds unless set; a `loading` toast
stays until it is replaced). The clock stops while the pointer is over the
toasts or focus is inside them. At most `visible` toasts (3) show at once;
the others wait and show as the first ones close. The region is
`aria-live="polite"`, and `assertive` while an error toast is shown. Motion
is off when the person asks for reduced motion.

The look is shadcn/ui new-york v4's `sonner`: a 356 px card, `rounded-lg`,
`bg-popover`, `shadow-lg`, 14 px between toasts, a Lucide icon per variant.
Each toast also has a close button.

## API Reference

### `<.toaster>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | The region's id. One toaster per page. |
| `flash` | `map` | `%{}` | The LiveView's `@flash`. `info`, `success`, `warning` and `error` become toasts. |
| `position` | `"top-start" \| "top-center" \| "top-end" \| "bottom-start" \| "bottom-center" \| "bottom-end"` | `"bottom-end"` | The corner or edge. `start` and `end` follow the text direction. |
| `duration` | `integer` | `4000` | How long a toast stays, in milliseconds, unless its payload sets `duration`. |
| `visible` | `integer` | `3` | How many toasts show at once. The rest wait. |
| `label` | `string` | `nil` | The region's accessible name. Defaults to "Notifications". |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the region. |

## Keyboard

Pattern: none

| Key | Action |
| --- | --- |
| `Alt + T` | Moves focus to the newest toast |
| `Tab` | Moves between the toasts and their buttons |
| `Escape` | Closes the focused toast and moves focus to the next one, or back to where it was |
| `Enter`, `Space` | On the close button, closes the toast; on the action button, sends the action |
