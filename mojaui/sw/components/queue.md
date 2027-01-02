# Queue

Ambayo msaidizi bado hajafanya na aliyomaliza, kama orodha mbili zinazokunjika.

```elixir
defmodule MyAppWeb.QueueDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Trace

  @impl true
  def mount(socket), do: {:ok, assign(socket, done: 2)}

  @impl true
  def handle_event("finish", _params, socket),
    do: {:noreply, update(socket, :done, &min(&1 + 1, length(items())))}

  def handle_event("reset", _params, socket), do: {:noreply, assign(socket, done: 2)}

  defp items do
    [
      {"Read the new price list", nil},
      {"Find the prices that changed", nil},
      {"Correct the shelf labels",
       "19 labels, all in the first two rows."},
      {"Tell the shop floor", nil},
      {"Check the tills",
       "Sell one item of each new price as a test."}
    ]
  end

  attr :id, :string, required: true
  attr :items, :list, required: true
  attr :status, :string, required: true

  defp entries(assigns) do
    ~H"""
    <.trace>
      <%= for {{title, note}, i} <- @items do %>
        <.trace_step :if={note} id={"#{@id}-#{i}"} title={title} status={@status}>{note}</.trace_step>
        <.trace_step :if={!note} title={title} status={@status} />
      <% end %>
    </.trace>
    """
  end

  @impl true
  def render(assigns) do
    {done, todo} = items() |> Enum.with_index() |> Enum.split(assigns.done)
    assigns = assign(assigns, finished: done, todo: todo)

    ~H"""
    <div id={@id} class="flex min-h-64 w-full max-w-md flex-col gap-4">
      <.trace label="The assistant's list">
        <.trace_step
          :if={@todo != []}
          id={"#{@id}-todo"}
          icon="scroll-text"
          status="pending"
          title="To do"
          duration={to_string(length(@todo))}
          open
        >
          <.entries id={"#{@id}-item"} items={@todo} status="pending" />
        </.trace_step>
        <.trace_step
          id={"#{@id}-done"}
          icon="list-checks"
          title="Done"
          duration={to_string(length(@finished))}
        >
          <.entries id={"#{@id}-item"} items={@finished} status="done" />
        </.trace_step>
      </.trace>
      <.button
        variant="outline"
        size="sm"
        class="mt-auto self-start"
        phx-click={if @todo == [], do: "reset", else: "finish"}
        phx-target={@myself}
      >
        {if @todo == [],
          do: "Start over",
          else: "Finish the next one"}
      </.button>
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
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openQueueDemo() Example { return &queueDemo{done: 2} }

type queueDemo struct {
	done int
}

func (q *queueDemo) handle(e *Event) {
	switch e.Name {
	case "finish":
		if q.done < 5 {
			q.done++
		}
	case "reset":
		q.done = 2
	}
}

templ (q *queueDemo) view() {
	{{
		all := []queueDemoEntry{
			{0, "Read the new price list", ""},
			{1, "Find the prices that changed", ""},
			{2, "Correct the shelf labels", "19 labels, all in the first two rows."},
			{3, "Tell the shop floor", ""},
			{4, "Check the tills", "Sell one item of each new price as a test."},
		}
		done := all[:q.done]
		todo := all[q.done:]
	}}
	<div id="example" class="flex min-h-64 w-full max-w-md flex-col gap-4">
		@ui.Trace(ui.TraceProps{Label: "The assistant's list"}) {
			if len(todo) > 0 {
				@ui.TraceStep(ui.TraceStepProps{
					ID:       "example-todo",
					Icon:     "scroll-text",
					Status:   "pending",
					Title:    "To do",
					Duration: strconv.Itoa(len(todo)),
					Open:     true,
					Content:  queueDemoEntries(todo, "pending"),
				})
			}
			@ui.TraceStep(ui.TraceStepProps{
				ID:       "example-done",
				Icon:     "list-checks",
				Title:    "Done",
				Duration: strconv.Itoa(len(done)),
				Content:  queueDemoEntries(done, "done"),
			})
		}
		@ui.Button(ui.ButtonProps{
			Variant: "outline",
			Size:    "sm",
			Class:   "mt-auto self-start",
			Attrs:   moja.OnClick(queueDemoAction(len(todo) == 0)),
		}) {
			if len(todo) == 0 {
				Start over
			} else {
				Finish the next one
			}
		}
	</div>
}

type queueDemoEntry struct {
	index int
	title string
	note  string
}

templ queueDemoNote(note string) {
	{ note }
}

templ queueDemoEntries(entries []queueDemoEntry, status string) {
	@ui.Trace(ui.TraceProps{}) {
		for _, item := range entries {
			if item.note != "" {
				@ui.TraceStep(ui.TraceStepProps{
					ID:      fmt.Sprintf("example-item-%d", item.index),
					Title:   item.title,
					Status:  status,
					Content: queueDemoNote(item.note),
				})
			} else {
				@ui.TraceStep(ui.TraceStepProps{
					Title:  item.title,
					Status: status,
				})
			}
		}
	}
}

func queueDemoAction(empty bool) moja.JS {
	if empty {
		return moja.Post("reset")
	}
	return moja.Post("finish")
}
```

## Usakinishaji

```bash
mix moja_ui.add trace button
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.trace label="Orodha ya msaidizi">
  <.trace_step id="todo" status="pending" title="Za kufanya" duration="2" open>
    <.trace>
      <.trace_step :for={item <- @todo} title={item} status="pending" />
    </.trace>
  </.trace_step>
  <.trace_step id="done" title="Zilizokamilika" duration="1">
    <.trace>
      <.trace_step :for={item <- @done} title={item} />
    </.trace>
  </.trace_step>
</.trace>
```

Zipe orodha `id`. Hapo hubaki wazi au zimefungwa kitu kinapohama kutoka moja kwenda nyingine.

## Muundo

```text
trace
└── trace_step (moja kwa kila orodha)
    └── trace
        └── trace_step (moja kwa kila kitu)
```

## Ufikikaji

Idadi ya vitu ni maandishi kando ya kichwa, kwa hiyo husomwa pamoja nacho.

## Kuhusu

Haya ni mapishi, si kijenzi kipya: nakili msimbo wa mfano. Yametengenezwa kwa `trace` na `button`.

## Kibodi

Mtindo: hakuna

Vitufe ni vya vijenzi vilivyotumika.
