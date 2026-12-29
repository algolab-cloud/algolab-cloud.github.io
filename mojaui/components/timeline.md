# Timeline

Events in order of time, grouped by day, each with an icon or an avatar, a time and text; works with a stream.

```elixir
defmodule MyAppWeb.TimelineBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Timeline

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.timeline id="timeline-basic" label="Case history">
        <.timeline_item
          at={~N[2026-12-22 14:05:00]}
          today={~D[2026-12-22]}
          icon="phone"
          title="Call answered"
        >
          Asked when the water comes back.
        </.timeline_item>
        <.timeline_item
          at={~N[2026-12-22 09:30:00]}
          today={~D[2026-12-22]}
          icon="mail"
          title="Message sent"
        >
          The repair starts today.
        </.timeline_item>
        <.timeline_item
          at={~N[2026-12-21 16:48:00]}
          today={~D[2026-12-22]}
          icon="circle-alert"
          title="Burst pipe reported"
        />
        <.timeline_item
          at={~D[2026-12-18]}
          today={~D[2026-12-22]}
          icon="circle-check"
          title="Account opened"
        />
      </.timeline>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add timeline
```

## Usage

```heex
<.timeline id="history" label="Order history">
  <.timeline_item id="created" icon="check" title="Order placed" at={~U[2026-01-05 09:00:00Z]} />
</.timeline>
```

## Composition

```text
timeline
└── timeline_item (title, at, day_label, time_label, icon, avatar)
```

## Times

`at` takes a date and time. Pass `day_label` and `time_label` when you want your own words or the person's time zone.

## Examples

### Who did what

Each entry shows who did it.

```elixir
defmodule MyAppWeb.TimelineAvatars do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Avatar
  import MyAppWeb.Components.UI.Timeline

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.timeline id="timeline-avatars" label="Team activity">
        <.timeline_item
          at={~N[2026-12-22 11:20:00]}
          today={~D[2026-12-22]}
          title="A colleague closed the ticket"
        >
          <:avatar>
            <.avatar size="default">
              <.avatar_fallback>{"AM"}</.avatar_fallback>
            </.avatar>
          </:avatar>
          The part was replaced and tested.
        </.timeline_item>
        <.timeline_item
          at={~N[2026-12-22 08:02:00]}
          today={~D[2026-12-22]}
          title="A colleague added a note"
        >
          <:avatar>
            <.avatar size="default">
              <.avatar_fallback>{"JK"}</.avatar_fallback>
            </.avatar>
          </:avatar>
          Please call before visiting.
        </.timeline_item>
      </.timeline>
    </div>
    """
  end
end
```

### With a stream

New entries arrive from a LiveView stream.

```elixir
defmodule MyAppWeb.TimelineStream do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Timeline

  @today ~D[2026-12-22]

  @impl true
  def mount(socket) do
    {:ok,
     socket
     |> assign(tick: 0, next: 3)
     |> stream(:events, [
       %{id: 2, at: ~N[2026-12-22 10:15:00]},
       %{id: 1, at: ~N[2026-12-21 17:40:00]}
     ])}
  end

  @impl true
  def handle_event("add", _params, socket) do
    n = socket.assigns.next
    event = %{id: n, at: NaiveDateTime.new!(@today, Time.new!(11, rem(n, 60), 0))}
    {:noreply, socket |> assign(next: n + 1) |> stream_insert(:events, event, at: 0)}
  end

  def handle_event("remove", %{"id" => id}, socket) do
    {:noreply, stream_delete_by_dom_id(socket, :events, id)}
  end

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :today, @today)

    ~H"""
    <div id={@id} class="grid w-full max-w-md gap-4">
      <div>
        <.button id="timeline-add" variant="outline" phx-click="add" phx-target={@myself}>
          Add a reading
        </.button>
      </div>
      <.timeline id="timeline-stream" label="Readings" phx-update="stream">
        <.timeline_item
          :for={{dom_id, event} <- @streams.events}
          id={dom_id}
          at={event.at}
          today={@today}
          icon="check"
          animate={event.id > 2}
          title={gettext("Meter reading %{n}", n: event.id)}
        >
          <button
            type="button"
            class="min-h-6 rounded-md underline underline-offset-4"
            phx-click="remove"
            phx-value-id={dom_id}
            phx-target={@myself}
          >
            Remove
          </button>
        </.timeline_item>
      </.timeline>
    </div>
    """
  end
end
```

### Short lines only

One short line for each entry.

```elixir
defmodule MyAppWeb.TimelineCompact do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Timeline

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.timeline id="timeline-compact" label="Sign-ins">
        <.timeline_item at={~N[2026-12-22 07:58:00]} today={~D[2026-12-22]}>
          Signed in on a phone
        </.timeline_item>
        <.timeline_item at={~N[2026-12-21 18:03:00]} today={~D[2026-12-22]}>
          Signed out
        </.timeline_item>
        <.timeline_item at={~N[2026-12-21 08:11:00]} today={~D[2026-12-22]}>
          Signed in on a computer
        </.timeline_item>
      </.timeline>
    </div>
    """
  end
end
```

## About

Markup only, no JavaScript. Put one `timeline_item` per event inside
`timeline`, in the order to show:

    <.timeline id="history" label="History">
      <.timeline_item :for={event <- @events} id={"event-#{event.id}"} at={event.at}
        icon="phone" title={event.title}>
        {event.text}
      </.timeline_item>
    </.timeline>

With a LiveView stream, set `phx-update="stream"` on the `timeline` and give
each item the stream's DOM id:

    <.timeline id="history" label="History" phx-update="stream">
      <.timeline_item :for={{dom_id, event} <- @streams.events} id={dom_id} at={event.at}>
        {event.text}
      </.timeline_item>
    </.timeline>

Every item carries the heading of its day. A rule in `moja_ui.css` hides it when
the item before has the same day, so the browser shows each day once from the
first paint, also after items are added, moved or taken away. It needs no
inline style, so a strict content security policy does not stop it. An app whose
`moja_ui.css` is older than that rule shows the heading on every item: copy the
rule from the end of the new file.

Times are shown as they are given: hand over `at` in the reader's time zone,
and `today` too when that zone's date may differ from UTC's.

## API Reference

### `<.timeline>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` |  |
| `label` | `string` | `nil` | The name of the list. Defaults to the translated word for "Timeline". |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the `<ol>`: `phx-update="stream"`, `phx-viewport-top`. |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | The `timeline_item` parts. |

### `<.timeline_item>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | Needed in a stream. |
| `at` (Required) | `any` | `—` | A `DateTime`, `NaiveDateTime` or `Date`. A date shows no time. |
| `today` | `Date` | `nil` | The reader's date, for "Today" and "Yesterday". Defaults to today in UTC. |
| `day_label` | `string` | `nil` | Replaces the day heading. |
| `time_label` | `string` | `nil` | Replaces the time, such as "just now". |
| `icon` | `string` | `nil` | A Lucide icon name for the marker. |
| `title` | `string` | `nil` |  |
| `animate` | `boolean` | `false` | Rises into place when it is put in the page, for an event that arrives while a person looks. Not for the first ones. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `avatar` |  | An avatar in place of the icon. |
| `inner_block` |  | The text of the event. |

## Keyboard

Pattern: none

No keys of its own. Links and buttons inside an item are reached with `Tab`.
