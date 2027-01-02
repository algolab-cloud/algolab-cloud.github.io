# Stepper

Hatua zenye namba za kazi ndefu, kwa upana au kwa kushuka, zikionyesha kilichokamilika, mtu alipo na kinachohitaji marekebisho.

```elixir
defmodule MyAppWeb.StepperBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Stepper

  @impl true
  def mount(socket), do: {:ok, assign(socket, tick: 0, step: 2)}

  @impl true
  def handle_event("move", %{"by" => by}, socket) do
    {:noreply,
     assign(socket, step: (socket.assigns.step + String.to_integer(by)) |> max(1) |> min(6))}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-3xl gap-6">
      <.stepper id="stepper-basic" value={@step} label="New clinic visit">
        <:step label="Patient" />
        <:step label="Symptoms" />
        <:step label="Tests" />
        <:step label="Medicine" />
        <:step label="Payment" />
      </.stepper>
      <div class="flex gap-2">
        <.button variant="outline" phx-click="move" phx-value-by="-1" phx-target={@myself}>
          Back
        </.button>
        <.button phx-click="move" phx-value-by="1" phx-target={@myself}>
          Continue
        </.button>
      </div>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openStepperBasic() Example { return &stepperBasic{step: 2} }

type stepperBasic struct {
	step int
}

func (s *stepperBasic) handle(e *Event) {
	if e.Name == "move" {
		s.step = min(max(s.step+e.int("by"), 1), 6)
	}
}

templ (s *stepperBasic) view() {
	<div id="example" class="grid w-full max-w-3xl gap-6">
		@ui.Stepper(ui.StepperProps{
			ID:    "stepper-basic",
			Value: s.step,
			Label: "New clinic visit",
			Steps: []ui.StepperStep{
				{Label: "Patient"},
				{Label: "Symptoms"},
				{Label: "Tests"},
				{Label: "Medicine"},
				{Label: "Payment"},
			},
		})
		<div class="flex gap-2">
			@ui.Button(ui.ButtonProps{
				Variant: "outline",
				Attrs:   moja.Attrs(moja.OnClick(moja.Post("move")), templ.Attributes{"phx-value-by": "-1"}),
			}) {
				Back
			}
			@ui.Button(ui.ButtonProps{
				Attrs: moja.Attrs(moja.OnClick(moja.Post("move")), templ.Attributes{"phx-value-by": "1"}),
			}) {
				Continue
			}
		</div>
	</div>
}
```

## Usakinishaji

```bash
mix moja_ui.add stepper
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

`value` inasema mtu yuko hatua gani. Seva inaimiliki.

```heex
<.stepper label="Oda mpya" value="address">
  <:step value="items" label="Bidhaa" />
  <:step value="address" label="Anwani" />
  <:step value="pay" label="Malipo" />
</.stepper>
```

## Muundo

```text
stepper
└── step (value, label, description, optional, error, done, navigate, patch, href)
```

## Stepper, progress au tabs

Stepper inaonyesha mpangilio wa kazi. `progress/1` inaonyesha kiasi. `tabs/1` haina mpangilio.

## Mifano

### Kwa kushuka chini

Hatua kwenda chini, kila moja na mstari wa maelezo.

```elixir
defmodule MyAppWeb.StepperVertical do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Stepper

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm">
      <.stepper
        id="stepper-vertical"
        orientation="vertical"
        value={3}
        label="Delivery"
      >
        <:step
          label="Order received"
          description="Monday, 09:12"
        />
        <:step
          label="Packed"
          description="Monday, 11:40"
        />
        <:step
          label="On the way"
          description="The rider has left the shop."
        />
        <:step label="Delivered" />
      </.stepper>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ stepperVertical() {
	<div id="example" class="w-full max-w-sm">
		@ui.Stepper(ui.StepperProps{
			ID:          "stepper-vertical",
			Orientation: "vertical",
			Value:       3,
			Label:       "Delivery",
			Steps: []ui.StepperStep{
				{Label: "Order received", Description: "Monday, 09:12"},
				{Label: "Packed", Description: "Monday, 11:40"},
				{Label: "On the way", Description: "The rider has left the shop."},
				{Label: "Delivered"},
			},
		})
	</div>
}
```

### Hatua ambazo ni viungo

Hatua zilizokamilika zinaweza kufunguliwa tena.

```elixir
defmodule MyAppWeb.StepperLinks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Stepper

  @impl true
  def update(assigns, socket) do
    socket = assign(socket, assigns) |> assign_new(:step, fn -> "details" end)

    case assigns do
      %{params: %{"step" => step}} -> {:ok, assign(socket, :step, step)}
      _ -> {:ok, socket}
    end
  end

  defp step_name("time"), do: "Time"
  defp step_name("confirm"), do: "Confirm"
  defp step_name(_), do: "Details"

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-2xl gap-4">
      <.stepper id="stepper-links" value={@step} label="Booking">
        <:step value="details" label="Details" patch="?step=details" />
        <:step value="time" label="Time" patch="?step=time" />
        <:step value="confirm" label="Confirm" patch="?step=confirm" />
      </.stepper>
      <p id="stepper-links-step" class="text-sm text-muted-foreground">
        {gettext("Open step: %{step}", step: step_name(@step))}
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
	"context"
	"fmt"
	"net/url"

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openStepperLinks() Example { return &stepperLinks{step: "details"} }

type stepperLinks struct {
	step string
}

func (s *stepperLinks) params(query url.Values) {
	if step := query.Get("step"); step != "" {
		s.step = step
	}
}

templ (s *stepperLinks) view() {
	<div id="example" class="grid w-full max-w-2xl gap-4">
		@ui.Stepper(ui.StepperProps{
			ID:    "stepper-links",
			Value: s.step,
			Label: "Booking",
			Steps: []ui.StepperStep{
				{Value: "details", Label: "Details", Patch: "?step=details"},
				{Value: "time", Label: "Time", Patch: "?step=time"},
				{Value: "confirm", Label: "Confirm", Patch: "?step=confirm"},
			},
		})
		<p id="stepper-links-step" class="text-sm text-muted-foreground">
			{ fmt.Sprintf("Open step: %v", stepperLinkName(ctx, s.step)) }
		</p>
	</div>
}

func stepperLinkName(ctx context.Context, step string) string {
	switch step {
	case "time":
		return "Time"
	case "confirm":
		return "Confirm"
	default:
		return "Details"
	}
}
```

### Hitilafu na hatua zisizo za lazima

Hatua inayohitaji kuangaliwa, na nyingine inayoweza kurukwa.

```elixir
defmodule MyAppWeb.StepperStates do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Stepper

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-3xl">
      <.stepper id="stepper-states" value={3} label="Loan request">
        <:step label="Applicant" href="#applicant" />
        <:step
          label="Documents"
          description="A file is missing"
          error
          href="#documents"
        />
        <:step label="Guarantor" optional />
        <:step label="Review" />
      </.stepper>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ stepperStates() {
	<div id="example" class="w-full max-w-3xl">
		@ui.Stepper(ui.StepperProps{
			ID:    "stepper-states",
			Value: 3,
			Label: "Loan request",
			Steps: []ui.StepperStep{
				{Label: "Applicant", Href: "#applicant"},
				{Label: "Documents", Description: "A file is missing", Error: true, Href: "#documents"},
				{Label: "Guarantor", Optional: true},
				{Label: "Review"},
			},
		})
	</div>
}
```

## Kuhusu

Alama tu, hakuna JavaScript. `:step` moja kwa kila hatua, kwa mpangilio:

```heex
<.stepper value={@step} label="Usanidi">
  <:step label="Akaunti" patch="?step=1" />
  <:step label="Anwani" patch="?step=2" />
  <:step label="Maelezo" optional patch="?step=3" />
</.stepper>
```

`value` ni hatua ya sasa: namba yake, ukianzia 1, au `value` yake. Hatua zilizo kabla yake zimekamilika na zilizo baada yake bado. `value` iliyopita hatua ya mwisho ina maana zote zimekamilika. Hatua inaweza pia kusema `done` yenyewe, mpangilio ukiwa huru, na `error` inapohitaji marekebisho.

Hatua yenye `navigate`, `patch` au `href` ni kiungo; bila hizo ni maandishi tu. Stepper ya mlalo kwenye skrini nyembamba (chini ya 640 px) huwa "2 kati ya 5" pamoja na jina la hatua ya sasa na mstari mwembamba; ya wima hubaki ilivyo.

## Marejeo ya API

### `<.stepper>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | `id` ya kipengele, si lazima. |
| `label` | `string` | `nil` | jina la orodha ya hatua. Bila hiyo ni neno "Hatua". |
| `value` | `any` | `1` | hatua ya sasa: namba yake ukianzia 1, au `value` ya `:step` yake. |
| `orientation` | `"horizontal" \| "vertical"` | `"horizontal"` | `horizontal` huweka hatua kwa upana, `vertical` kwa kushuka. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `step` (Inahitajika) | `label`, `value`, `description`, `optional`, `error`, `done`, `navigate`, `patch`, `href` | hatua moja, yenye `label`, `value`, `description`, `optional`, `error`, `done`, `navigate`, `patch` na `href`. |

## Marejeo ya API (Go)

### `ui.Stepper`

`Stepper(p StepperProps)`

Stepper renders the numbered steps of a task, across or down the page.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | `id` ya kipengele, si lazima. |
| `Label` | `string` | jina la orodha ya hatua. Bila hiyo ni neno "Hatua". |
| `Value` | `any` | Value is the current step: a 1-based int, or a string matching a step's Value. Nil defaults to 1. A number past the last step marks all steps done. |
| `Orientation` | `string` | `horizontal` huweka hatua kwa upana, `vertical` kwa kushuka. |
| `Steps` | `[]StepperStep` |  |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.StepperStep`

StepperStep describes one step in a Stepper.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Label` | `string` |  |
| `Value` | `string` | Value is matched against StepperProps.Value. Defaults to the 1-based step number. |
| `Description` | `string` |  |
| `Optional` | `bool` |  |
| `Error` | `bool` |  |
| `Done` | `*bool` | Done overrides whether the step is marked done. Nil defaults to number < current. |
| `Href` | `string` | Href makes the step a plain link. |
| `Patch` | `string` | Patch makes the step an htmx patch link. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake. `Tab` husogea kati ya hatua ambazo ni viungo na `Enter` hufuata kiungo.
