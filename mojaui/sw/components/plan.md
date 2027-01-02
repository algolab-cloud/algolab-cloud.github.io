# Plan

Hatua ambazo msaidizi anapanga kuchukua, na alipofikia.

```elixir
defmodule MyAppWeb.PlanDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Trace

  @last 5

  @impl true
  def mount(socket), do: {:ok, assign(socket, step: 2, running: false)}

  @impl true
  def update(%{step: step}, socket), do: {:ok, go(socket, step)}
  def update(assigns, socket), do: {:ok, assign(socket, assigns)}

  @impl true
  def handle_event("start", _params, socket), do: {:noreply, go(socket, 1)}

  defp go(socket, step) do
    if step < @last, do: send_update_after(socket.assigns.myself, [step: step + 1], 1100)
    assign(socket, step: step, running: step < @last)
  end

  defp steps do
    [
      "Copy the customer list",
      "Join the customers that are in it twice",
      "Fill in the missing regions",
      "Send the new list to the team"
    ]
  end

  defp status(step, n, _running) when n < step, do: "done"
  defp status(step, step, true), do: "running"
  defp status(_step, _n, _running), do: "pending"

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-md flex-col gap-4">
      <.trace>
        <.trace_step
          id={"#{@id}-plan"}
          icon="route"
          status={if @step == 5, do: "done", else: "pending"}
          title="Plan: tidy the customer list"
          duration={gettext("%{done} of %{all}", done: @step - 1, all: 4)}
          open
        >
          <p class="mb-3">
            The old list stays as it is until the new one has been checked.
          </p>
          <.trace>
            <.trace_step
              :for={{title, n} <- Enum.with_index(steps(), 1)}
              title={title}
              status={status(@step, n, @running)}
            />
          </.trace>
        </.trace_step>
      </.trace>
      <.button
        variant="outline"
        size="sm"
        class="self-start"
        phx-click={!@running && "start"}
        phx-target={@myself}
        aria-disabled={@running && "true"}
      >
        Carry it out
      </.button>
      <p role="status" class="sr-only">
        {if @step == 5, do: "The plan is done."}
      </p>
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
	"time"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openPlanDemo() Example { return &planDemo{step: 2} }

type planDemo struct {
	step    int
	running bool
}

func (p *planDemo) handle(e *Event) {
	switch e.Name {
	case "start":
		if p.running {
			return
		}
		p.step = 1
		p.running = true
		e.after(1100*time.Millisecond, "step", map[string]any{"step": 2})
	case "step":
		s := e.int("step")
		p.step = s
		p.running = s < 5
		if s < 5 {
			e.after(1100*time.Millisecond, "step", map[string]any{"step": s + 1})
		}
	}
}

templ (p *planDemo) view() {
	{{
		status := "pending"
		if p.step == 5 {
			status = "done"
		}
	}}
	<div id="example" class="flex w-full max-w-md flex-col gap-4">
		@ui.Trace(ui.TraceProps{}) {
			@ui.TraceStep(ui.TraceStepProps{
				ID:       "example-plan",
				Icon:     "route",
				Status:   status,
				Title:    "Plan: tidy the customer list",
				Duration: fmt.Sprintf("%v of %v", p.step-1, 4),
				Open:     true,
				Content:  planDemoBody(p.step, p.running),
			})
		}
		@ui.Button(ui.ButtonProps{
			Variant: "outline",
			Size:    "sm",
			Class:   "self-start",
			Attrs:   planDemoButtonAttrs(p.running),
		}) {
			Carry it out
		}
		<p role="status" class="sr-only">
			if p.step == 5 {
				The plan is done.
			}
		</p>
	</div>
}

func planDemoStatus(step, n int, running bool) string {
	switch {
	case n < step:
		return "done"
	case n == step && running:
		return "running"
	default:
		return "pending"
	}
}

templ planDemoBody(step int, running bool) {
	{{
		steps := []string{
			"Copy the customer list",
			"Join the customers that are in it twice",
			"Fill in the missing regions",
			"Send the new list to the team",
		}
	}}
	<p class="mb-3">
		The old list stays as it is until the new one has been checked.
	</p>
	@ui.Trace(ui.TraceProps{}) {
		for i, title := range steps {
			@ui.TraceStep(ui.TraceStepProps{Title: title, Status: planDemoStatus(step, i+1, running)})
		}
	}
}

func planDemoButtonAttrs(running bool) templ.Attributes {
	if running {
		return templ.Attributes{"aria-disabled": "true"}
	}
	return moja.OnClick(moja.Post("start"))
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
<.trace>
  <.trace_step id="plan" icon="route" status="pending" title="Mpango" duration="1 kati ya 3" open>
    <.trace>
      <.trace_step title="Kunakili orodha ya wateja" status="done" />
      <.trace_step title="Kuunganisha waliojirudia" status="running" />
      <.trace_step title="Kuituma kwa timu" status="pending" />
    </.trace>
  </.trace_step>
</.trace>
```

Onyesha hatua kabla ya kazi kuanza, pamoja na kitufe cha kuianzisha. `duration` hubeba maandishi mafupi yoyote, hapa idadi ya hatua zilizokamilika.

## Muundo

```text
trace
└── trace_step (kichwa)
    └── trace
        └── trace_step (moja kwa kila hatua)
```

## Ufikikaji

Kila hatua husema hali yake kwa maneno. Sema katika `role="status"` mpango mzima unapokamilika, si kila hatua.

## Kuhusu

Haya ni mapishi, si kijenzi kipya: nakili msimbo wa mfano. Yametengenezwa kwa `trace`.

## Kibodi

Mtindo: hakuna

Vitufe ni vya vijenzi vilivyotumika.
