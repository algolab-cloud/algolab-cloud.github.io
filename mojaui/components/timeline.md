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

```templ
package main

import (
	"time"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ timelineBasic() {
	<div id="example" class="w-full max-w-md">
		@ui.Timeline(ui.TimelineProps{ID: "timeline-basic", Label: "Case history"}) {
			@ui.TimelineItem(ui.TimelineItemProps{
				At:      time.Date(2026, 12, 22, 14, 5, 0, 0, time.UTC),
				Today:   timelineToday,
				Icon:    "phone",
				Title:   "Call answered",
				Content: timelineText("Asked when the water comes back."),
			})
			@ui.TimelineItem(ui.TimelineItemProps{
				At:      time.Date(2026, 12, 22, 9, 30, 0, 0, time.UTC),
				Today:   timelineToday,
				Icon:    "mail",
				Title:   "Message sent",
				Content: timelineText("The repair starts today."),
			})
			@ui.TimelineItem(ui.TimelineItemProps{
				At:    time.Date(2026, 12, 21, 16, 48, 0, 0, time.UTC),
				Today: timelineToday,
				Icon:  "circle-alert",
				Title: "Burst pipe reported",
			})
			@ui.TimelineItem(ui.TimelineItemProps{
				At:       time.Date(2026, 12, 18, 0, 0, 0, 0, time.UTC),
				DateOnly: true,
				Today:    timelineToday,
				Icon:     "circle-check",
				Title:    "Account opened",
			})
		}
	</div>
}

var timelineToday = time.Date(2026, 12, 22, 0, 0, 0, 0, time.UTC)

templ timelineText(s string) {
	{ s }
}
```

## Installation

```bash
mix moja_ui.add timeline
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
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

```templ
package main

import (
	"time"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ timelineAvatars() {
	<div id="example" class="w-full max-w-md">
		@ui.Timeline(ui.TimelineProps{ID: "timeline-avatars", Label: "Team activity"}) {
			@ui.TimelineItem(ui.TimelineItemProps{
				At:      time.Date(2026, 12, 22, 11, 20, 0, 0, time.UTC),
				Today:   timelineToday,
				Title:   "A colleague closed the ticket",
				Avatar:  timelineAvatar("AM"),
				Content: timelineText("The part was replaced and tested."),
			})
			@ui.TimelineItem(ui.TimelineItemProps{
				At:      time.Date(2026, 12, 22, 8, 2, 0, 0, time.UTC),
				Today:   timelineToday,
				Title:   "A colleague added a note",
				Avatar:  timelineAvatar("JK"),
				Content: timelineText("Please call before visiting."),
			})
		}
	</div>
}

var timelineToday = time.Date(2026, 12, 22, 0, 0, 0, 0, time.UTC)

templ timelineText(s string) {
	{ s }
}

templ timelineAvatar(initials string) {
	@ui.Avatar(ui.AvatarProps{Size: "default"}) {
		@ui.AvatarFallback(ui.PartProps{}) {
			{ initials }
		}
	}
}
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"
	"slices"
	"time"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openTimelineStream() Example {
	return &timelineStream{
		next: 3,
		events: []timelineStreamEvent{
			{id: 2, at: time.Date(2026, 12, 22, 10, 15, 0, 0, time.UTC)},
			{id: 1, at: time.Date(2026, 12, 21, 17, 40, 0, 0, time.UTC)},
		},
	}
}

type timelineStreamEvent struct {
	id    int
	at    time.Time
	isNew bool
}

type timelineStream struct {
	next    int
	events  []timelineStreamEvent
	added   []timelineStreamEvent
	deleted []string
}

func (s *timelineStream) handle(e *Event) {
	s.added = nil
	s.deleted = nil
	switch e.Name {
	case "add":
		n := s.next
		s.next++
		ev := timelineStreamEvent{
			id:    n,
			at:    time.Date(2026, 12, 22, 11, n%60, 0, 0, time.UTC),
			isNew: true,
		}
		s.events = slices.Insert(s.events, 0, ev)
		s.added = []timelineStreamEvent{ev}
	case "remove":
		target := e.get("id")
		s.events = slices.DeleteFunc(s.events, func(ev timelineStreamEvent) bool {
			return fmt.Sprintf("events-%d", ev.id) == target
		})
		s.deleted = []string{target}
	}
}

func (s *timelineStream) view() templ.Component {
	if len(s.added) > 0 || len(s.deleted) > 0 {
		added, deleted := s.added, s.deleted
		s.added, s.deleted = nil, nil
		return timelineStreamView(added, deleted)
	}
	return timelineStreamView(s.events, nil)
}

var timelineToday = time.Date(2026, 12, 22, 0, 0, 0, 0, time.UTC)

func timelineStreamItemAttrs(ev timelineStreamEvent) templ.Attributes {
	if ev.isNew {
		return moja.StreamAt(0)
	}
	return nil
}

templ timelineRemoveButton(domID string) {
	<button
		type="button"
		class="min-h-6 rounded-md underline underline-offset-4"
		{ moja.OnClick(moja.Post("remove"))... }
		phx-value-id={ domID }
	>
		Remove
	</button>
}

templ timelineStreamView(events []timelineStreamEvent, deleted []string) {
	<div id="example" class="grid w-full max-w-md gap-4">
		<div>
			@ui.Button(ui.ButtonProps{
				ID:      "timeline-add",
				Variant: "outline",
				Attrs:   moja.OnClick(moja.Post("add")),
			}) {
				Add a reading
			}
		</div>
		@ui.Timeline(ui.TimelineProps{
			ID:    "timeline-stream",
			Label: "Readings",
			Attrs: moja.Stream(moja.StreamOptions{}),
		}) {
			for _, ev := range events {
				{{ domID := fmt.Sprintf("events-%d", ev.id) }}
				@ui.TimelineItem(ui.TimelineItemProps{
					ID:      domID,
					At:      ev.at,
					Today:   timelineToday,
					Icon:    "check",
					Animate: ev.id > 2,
					Title:   fmt.Sprintf("Meter reading %v", ev.id),
					Content: timelineRemoveButton(domID),
					Attrs:   timelineStreamItemAttrs(ev),
				})
			}
			for _, id := range deleted {
				<li id={ id } { moja.StreamDelete()... }></li>
			}
		}
	</div>
}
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

```templ
package main

import (
	"time"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ timelineCompact() {
	<div id="example" class="w-full max-w-sm">
		@ui.Timeline(ui.TimelineProps{ID: "timeline-compact", Label: "Sign-ins"}) {
			@ui.TimelineItem(ui.TimelineItemProps{
				At:      time.Date(2026, 12, 22, 7, 58, 0, 0, time.UTC),
				Today:   timelineToday,
				Content: timelineText("Signed in on a phone"),
			})
			@ui.TimelineItem(ui.TimelineItemProps{
				At:      time.Date(2026, 12, 21, 18, 3, 0, 0, time.UTC),
				Today:   timelineToday,
				Content: timelineText("Signed out"),
			})
			@ui.TimelineItem(ui.TimelineItemProps{
				At:      time.Date(2026, 12, 21, 8, 11, 0, 0, time.UTC),
				Today:   timelineToday,
				Content: timelineText("Signed in on a computer"),
			})
		}
	</div>
}

var timelineToday = time.Date(2026, 12, 22, 0, 0, 0, 0, time.UTC)

templ timelineText(s string) {
	{ s }
}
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

## API Reference (Go)

### `ui.Timeline`

`Timeline(p TimelineProps)`

Timeline renders the ol container for TimelineItem entries.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | ID is required. |
| `Label` | `string` | Label names the list. Defaults to the translated "Timeline". |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.TimelineItem`

`TimelineItem(p TimelineItemProps)`

TimelineItem renders one event with its day heading, marker, time and body.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | Needed in a stream. |
| `At` | `time.Time` | At is the event timestamp or date (required). |
| `DateOnly` | `bool` | DateOnly hides the time of day, matching an Elixir Date. |
| `Today` | `time.Time` | Today is the reader's date for "Today" and "Yesterday". Defaults to moja.Now(ctx). |
| `DayLabel` | `string` | Replaces the day heading. |
| `TimeLabel` | `string` | Replaces the time, such as "just now". |
| `Icon` | `string` | A Lucide icon name for the marker. |
| `Title` | `string` |  |
| `Animate` | `bool` | Animate rises the item into place when inserted dynamically. |
| `Avatar` | `templ.Component` | An avatar in place of the icon. |
| `Content` | `templ.Component` |  |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: none

No keys of its own. Links and buttons inside an item are reached with `Tab`.
