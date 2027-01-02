# Timeline

Matukio kwa mpangilio wa muda, yaliyopangwa kwa siku, kila moja likiwa na aikoni au picha, saa na maandishi; hufanya kazi na mtiririko.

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

## Usakinishaji

```bash
mix moja_ui.add timeline
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.timeline id="history" label="Historia ya oda">
  <.timeline_item id="created" icon="check" title="Oda imewekwa" at={~U[2026-01-05 09:00:00Z]} />
</.timeline>
```

## Muundo

```text
timeline
└── timeline_item (title, at, day_label, time_label, icon, avatar)
```

## Saa

`at` inapokea tarehe na saa. Toa `day_label` na `time_label` ukitaka maneno yako au saa za eneo la mtu.

## Mifano

### Nani alifanya nini

Kila ingizo linaonyesha aliyelifanya.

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

### Kwa mtiririko

Maingizo mapya yanafika kwa stream ya LiveView.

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

### Mistari mifupi tu

Mstari mmoja mfupi kwa kila ingizo.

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

## Kuhusu

HTML na CSS tu, hakuna JavaScript. Weka `timeline_item` moja kwa kila tukio ndani ya `timeline`, kwa mpangilio wa kuonyesha:

```heex
<.timeline id="history" label="Historia">
  <.timeline_item :for={event <- @events} id={"event-#{event.id}"} at={event.at} icon="phone" title={event.title}>
    {event.text}
  </.timeline_item>
</.timeline>
```

Ukitumia mtiririko (stream) wa LiveView, weka `phx-update="stream"` kwenye `timeline` na upe kila tukio `id` ya DOM ya mtiririko. Kila tukio lina kichwa cha siku yake. Kanuni iliyo kwenye `moja_ui.css` inakificha tukio lililotangulia likiwa la siku hiyo hiyo, kwa hiyo kivinjari huonyesha kila siku mara moja tangu mwanzo, hata matukio yanapoongezwa, kuhamishwa au kuondolewa. Haihitaji mtindo wa ndani ya ukurasa, kwa hiyo sera kali ya usalama wa maudhui (CSP) haiizuii. Programu yenye `moja_ui.css` ya zamani isiyo na kanuni hiyo itaonyesha kichwa kwenye kila tukio: nakili kanuni hiyo kutoka mwisho wa faili jipya.

Saa zinaonyeshwa kama zilivyotolewa: toa `at` kwa saa za eneo la msomaji, na `today` pia pale tarehe ya eneo hilo inapoweza kutofautiana na ya UTC.

## Marejeo ya API

### `<.timeline>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | `id` ya orodha, inahitajika. |
| `label` | `string` | `nil` | jina la orodha. Bila hiyo ni "Matukio kwa mfuatano". |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine kwenye `<ol>`, kama `phx-update="stream"`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | sehemu za `timeline_item`. |

### `<.timeline_item>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | inahitajika kwenye mtiririko. |
| `at` (Inahitajika) | `any` | `—` | `DateTime`, `NaiveDateTime` au `Date`. Tarehe haionyeshi saa. |
| `today` | `Date` | `nil` | tarehe ya msomaji, kwa "Leo" na "Jana". Bila hiyo ni leo kwa UTC. |
| `day_label` | `string` | `nil` | hubadilisha kichwa cha siku. |
| `time_label` | `string` | `nil` | hubadilisha saa, kama "sasa hivi". |
| `icon` | `string` | `nil` | jina la aikoni ya Lucide ya alama. |
| `title` | `string` | `nil` | kichwa cha tukio. |
| `animate` | `boolean` | `false` | tukio linapanda mahali pake linapowekwa kwenye ukurasa. Kwa tukio jipya tu, si ya mwanzo. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `avatar` |  | picha ya mtu badala ya aikoni. |
| `inner_block` |  | maandishi ya tukio. |

## Marejeo ya API (Go)

### `ui.Timeline`

`Timeline(p TimelineProps)`

Timeline renders the ol container for TimelineItem entries.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | `id` ya orodha, inahitajika. |
| `Label` | `string` | jina la orodha. Bila hiyo ni "Matukio kwa mfuatano". |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.TimelineItem`

`TimelineItem(p TimelineItemProps)`

TimelineItem renders one event with its day heading, marker, time and body.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | inahitajika kwenye mtiririko. |
| `At` | `time.Time` | `DateTime`, `NaiveDateTime` au `Date`. Tarehe haionyeshi saa. |
| `DateOnly` | `bool` | DateOnly hides the time of day, matching an Elixir Date. |
| `Today` | `time.Time` | tarehe ya msomaji, kwa "Leo" na "Jana". Bila hiyo ni leo kwa UTC. |
| `DayLabel` | `string` | hubadilisha kichwa cha siku. |
| `TimeLabel` | `string` | hubadilisha saa, kama "sasa hivi". |
| `Icon` | `string` | jina la aikoni ya Lucide ya alama. |
| `Title` | `string` | kichwa cha tukio. |
| `Animate` | `bool` | tukio linapanda mahali pake linapowekwa kwenye ukurasa. Kwa tukio jipya tu, si ya mwanzo. |
| `Avatar` | `templ.Component` | picha ya mtu badala ya aikoni. |
| `Content` | `templ.Component` |  |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake. Viungo na vitufe vilivyo ndani ya tukio hufikiwa kwa `Tab`.
