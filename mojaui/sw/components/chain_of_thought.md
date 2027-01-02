# Chain of Thought

Mstari mmoja unaofupisha alichofanya msaidizi, unaofunguka kuonyesha hatua zake.

```elixir
defmodule MyAppWeb.ChainOfThoughtDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Message
  import MyAppWeb.Components.UI.Trace

  @last 4

  @impl true
  def mount(socket), do: {:ok, assign(socket, step: @last)}

  @impl true
  def update(%{step: step}, socket), do: {:ok, go(socket, step)}
  def update(assigns, socket), do: {:ok, assign(socket, assigns)}

  @impl true
  def handle_event("replay", _params, %{assigns: %{step: @last}} = socket),
    do: {:noreply, go(socket, 1)}

  def handle_event("replay", _params, socket), do: {:noreply, socket}

  # Your own assistant sends these; here a timer does.
  defp go(socket, step) do
    if step < @last, do: send_update_after(socket.assigns.myself, [step: step + 1], 1200)
    assign(socket, :step, step)
  end

  defp steps do
    [
      "Read 48 delivery notes",
      "Compared the routes of both vans",
      "Checked when the vans were loaded"
    ]
  end

  defp status(step, n) when n < step, do: "done"
  defp status(step, step), do: "running"
  defp status(_step, _n), do: "pending"

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex min-h-80 w-full max-w-md flex-col gap-4">
      <.message align="end">
        <.message_content>
          <.bubble variant="muted">
            <.bubble_content>
              Why are the Tuesday deliveries late?
            </.bubble_content>
          </.bubble>
        </.message_content>
      </.message>

      <.trace label="What the assistant did">
        <.trace_step
          id={"#{@id}-work"}
          status={if @step == 4, do: "done", else: "running"}
          title={
            if @step == 4,
              do: "Looked into it in 3 steps",
              else: "Looking into it"
          }
        >
          <.trace>
            <.trace_step
              :for={{title, n} <- Enum.with_index(steps(), 1)}
              title={title}
              status={status(@step, n)}
            />
          </.trace>
        </.trace_step>
      </.trace>

      <p :if={@step == 4} class="text-sm leading-relaxed">
        The second van waits an hour to be loaded, because both are packed by the same person. Pack it on Monday evening and the round starts on time.
      </p>
      <.button
        variant="outline"
        size="sm"
        class="mt-auto self-start"
        phx-click="replay"
        phx-target={@myself}
      >
        Play again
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
	"time"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openChainOfThoughtDemo() Example { return &chainOfThoughtDemo{step: 4} }

type chainOfThoughtDemo struct {
	step int
}

func (c *chainOfThoughtDemo) handle(e *Event) {
	switch e.Name {
	case "replay":
		if c.step == 4 {
			c.step = 1
			e.after(1200*time.Millisecond, "step", map[string]any{"step": 2})
		}
	case "step":
		s := e.int("step")
		c.step = s
		if s < 4 {
			e.after(1200*time.Millisecond, "step", map[string]any{"step": s + 1})
		}
	}
}

templ (c *chainOfThoughtDemo) view() {
	{{
		status := "running"
		title := "Looking into it"
		if c.step == 4 {
			status = "done"
			title = "Looked into it in 3 steps"
		}
	}}
	<div id="example" class="flex min-h-80 w-full max-w-md flex-col gap-4">
		@ui.Message(ui.MessageProps{Align: "end"}) {
			@ui.MessageContent(ui.PartProps{}) {
				@ui.Bubble(ui.BubbleProps{Variant: "muted"}) {
					@ui.BubbleContent(ui.BubbleContentProps{}) {
						Why are the Tuesday deliveries late?
					}
				}
			}
		}
		@ui.Trace(ui.TraceProps{Label: "What the assistant did"}) {
			@ui.TraceStep(ui.TraceStepProps{
				ID:      "example-work",
				Status:  status,
				Title:   title,
				Content: chainOfThoughtDemoSteps(c.step),
			})
		}
		if c.step == 4 {
			<p class="text-sm leading-relaxed">
				The second van waits an hour to be loaded, because both are packed by the same person. Pack it on Monday evening and the round starts on time.
			</p>
		}
		@ui.Button(ui.ButtonProps{
			Variant: "outline",
			Size:    "sm",
			Class:   "mt-auto self-start",
			Attrs:   moja.OnClick(moja.Post("replay")),
		}) {
			Play again
		}
	</div>
}

func chainOfThoughtStatus(step, n int) string {
	switch {
	case n < step:
		return "done"
	case n == step:
		return "running"
	default:
		return "pending"
	}
}

templ chainOfThoughtDemoSteps(step int) {
	{{
		steps := []string{
			"Read 48 delivery notes",
			"Compared the routes of both vans",
			"Checked when the vans were loaded",
		}
	}}
	@ui.Trace(ui.TraceProps{}) {
		for i, title := range steps {
			@ui.TraceStep(ui.TraceStepProps{Title: title, Status: chainOfThoughtStatus(step, i+1)})
		}
	}
}
```

## Usakinishaji

```bash
mix moja_ui.add trace
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.trace label="Alichofanya msaidizi">
  <.trace_step id="work" title="Alichunguza kwa hatua 2" status="done">
    <.trace>
      <.trace_step title="Alisoma hati za usafirishaji" />
      <.trace_step title="Alilinganisha njia" />
    </.trace>
  </.trace_step>
</.trace>
```

Hatua ya nje hubeba orodha ya ndani. Ipe `id`, ili ibaki jinsi mtu alivyoiacha wakati hatua zinaongezwa.

Andika kichwa kwa wakati uliopo inapoendelea, na kwa wakati uliopita inapokamilika.

## Muundo

```text
trace
└── trace_step (muhtasari)
    └── trace
        └── trace_step (moja kwa kila hatua)
```

## Ufikikaji

Muhtasari ni kitufe kinachofungua na kufunga. Hatua mpya hazitangazwi: sema kwamba jibu liko tayari katika `role="status"`.

## Mifano

### Wazi wakati anafanya kazi

Ianze ikiwa wazi kama watu hupenda kufuatilia. Hatua yenye maandishi nayo hufunguka.

```elixir
defmodule MyAppWeb.ChainOfThoughtOpen do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Trace

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.trace label="What the assistant is doing">
        <.trace_step
          id={"#{@id}-work"}
          title="Planning the week's menu"
          status="running"
          open
        >
          <.trace>
            <.trace_step
              id={"#{@id}-stock"}
              title="Checked what is in the store room"
              duration="2 s"
            >
              Rice, beans and onions are enough for the week. Oil is not.
            </.trace_step>
            <.trace_step
              title="Looking at last week's sales"
              status="running"
            />
            <.trace_step title="Write the menu" status="pending" />
          </.trace>
        </.trace_step>
      </.trace>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ chainOfThoughtOpen() {
	<div id="example" class="w-full max-w-md">
		@ui.Trace(ui.TraceProps{Label: "What the assistant is doing"}) {
			@ui.TraceStep(ui.TraceStepProps{
				ID:      "example-work",
				Title:   "Planning the week's menu",
				Status:  "running",
				Open:    true,
				Content: chainOfThoughtOpenNested(),
			})
		}
	</div>
}

templ chainOfThoughtOpenStock() {
	Rice, beans and onions are enough for the week. Oil is not.
}

templ chainOfThoughtOpenNested() {
	@ui.Trace(ui.TraceProps{}) {
		@ui.TraceStep(ui.TraceStepProps{
			ID:       "example-stock",
			Title:    "Checked what is in the store room",
			Duration: "2 s",
			Content:  chainOfThoughtOpenStock(),
		})
		@ui.TraceStep(ui.TraceStepProps{
			Title:  "Looking at last week's sales",
			Status: "running",
		})
		@ui.TraceStep(ui.TraceStepProps{
			Title:  "Write the menu",
			Status: "pending",
		})
	}
}
```

## Kuhusu

Haya ni mapishi, si kijenzi kipya: nakili msimbo wa mfano. Yametengenezwa kwa `trace`.

## Kibodi

Mtindo: hakuna

Vitufe ni vya vijenzi vilivyotumika.
