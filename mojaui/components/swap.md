# Swap

One of several contents in one place, with a small movement when it changes.

```elixir
defmodule MyAppWeb.SwapBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Swap

  @impl true
  def update(assigns, socket),
    do: {:ok, socket |> assign(assigns) |> assign_new(:step, fn -> 0 end)}

  @impl true
  def handle_event("next", _params, socket),
    do: {:noreply, update(socket, :step, &rem(&1 + 1, 3))}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid justify-items-start gap-5">
      <.button
        variant="outline"
        size="icon"
        label={if @step == 0, do: "Open", else: "Close"}
        phx-click="next"
        phx-target={@myself}
      >
        <.swap value={if @step == 0, do: "closed", else: "open"}>
          <:item value="closed"><.icon name="plus" /></:item>
          <:item value="open"><.icon name="x" /></:item>
        </.swap>
      </.button>
      <p role="status" class="text-sm font-medium">
        <.swap id={"#{@id}-words"} value={@step} effect="slide" align="start">
          <:item value={0}>Order received</:item>
          <:item value={1}>Being packed</:item>
          <:item value={2}>On its way</:item>
        </.swap>
      </p>
      <.button size="sm" phx-click="next" phx-target={@myself}>Next step</.button>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSwapBasic() Example { return &swapBasic{} }

type swapBasic struct {
	step int
}

func (s *swapBasic) handle(e *Event) {
	if e.Name == "next" {
		s.step = (s.step + 1) % 3
	}
}

templ (s *swapBasic) view() {
	{{
		btnLabel := "Close"
		swapVal := "open"
		if s.step == 0 {
			btnLabel = "Open"
			swapVal = "closed"
		}
	}}
	<div id="example" class="grid justify-items-start gap-5">
		@ui.Button(ui.ButtonProps{
			Variant: "outline",
			Size:    "icon",
			Label:   btnLabel,
			Attrs:   moja.OnClick(moja.Post("next")),
		}) {
			@ui.Swap(ui.SwapProps{
				Value: swapVal,
				Items: []ui.SwapItem{
					{Value: "closed", Content: ui.Icon(ui.IconProps{Name: "plus"})},
					{Value: "open", Content: ui.Icon(ui.IconProps{Name: "x"})},
				},
			})
		}
		<p role="status" class="text-sm font-medium">
			@ui.Swap(ui.SwapProps{
				ID:     "example-words",
				Value:  strconv.Itoa(s.step),
				Effect: "slide",
				Align:  "start",
				Items: []ui.SwapItem{
					{Value: "0", Content: swapText("Order received")},
					{Value: "1", Content: swapText("Being packed")},
					{Value: "2", Content: swapText("On its way")},
				},
			})
		</p>
		@ui.Button(ui.ButtonProps{
			Size:  "sm",
			Attrs: moja.OnClick(moja.Post("next")),
		}) {
			Next step
		}
	</div>
}

templ swapText(s string) {
	{ s }
}
```

## Installation

```bash
mix moja_ui.add swap
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

Give every item a `value`, and the swap the one that shows. The server owns it.

```heex
<.swap value="on">
  <:item value="on"><.icon name="bell" /></:item>
  <:item value="off"><.icon name="x" /></:item>
</.swap>
```

`effect` says how it changes: `fade`, `scale` or `slide`.

```heex
<.swap value="saved" effect="slide" align="start">
  <:item value="editing">Not saved</:item>
  <:item value="saved">Saved</:item>
</.swap>
```

## The name of a button

An item that does not show is not read out. In a button with an `aria-label`, change that name together with `value`. Where the change is news in itself, put the swap in a `role="status"` region.

## Swap or button

`button/1` has this built in for its own states: set its `state`.

## About

<.swap value={if @muted, do: "off", else: "on"}>
      <:item value="on"><.icon name="bell" /></:item>
      <:item value="off"><.icon name="x" /></:item>
    </.swap>

Markup and CSS only, no JavaScript. Every item is in the page from the start, in one
cell, so the place is as large as the largest and nothing around it moves. Those that
do not show are `visibility: hidden`: a screen reader does not read them, and nothing
in them takes focus.

The server owns `value`. `effect` says how it changes: `fade`, `scale` (for an icon)
or `slide`, where a later item comes from below and an earlier one from above.

Inside a button with a name of its own (`aria-label`), change that name too. Where the
change itself is news, put the swap in a `role="status"` region.

A `button` has this built in for its own states: see its `state`.

## API Reference

### `<.swap>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `value` (Required) | `any` | `—` | The `value` of the item that shows (a string or an atom). |
| `effect` | `"fade" \| "scale" \| "slide"` | `"scale"` |  |
| `align` | `"start" \| "center" \| "end"` | `"center"` | Where a narrower item stands in the place of the widest. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `item` (Required) | `value`, `class` | One content. |

## API Reference (Go)

### `ui.Swap`

`Swap(p SwapProps)`

Swap displays one of several contents in a fixed-size cell with a transition.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Value` | `string` | Value selects which item is shown. Must match one of Items. |
| `Effect` | `string` | scale (default), fade or slide. |
| `Align` | `string` | center (default), start or end. |
| `Items` | `[]SwapItem` |  |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.SwapItem`

SwapItem is one content in a Swap.

| Field | Type | Description |
| --- | --- | --- |
| `Value` | `string` |  |
| `Class` | `string` | More classes. They win over its own. |
| `Content` | `templ.Component` |  |

## Keyboard

Pattern: none

No keys of its own. It is not focusable.
