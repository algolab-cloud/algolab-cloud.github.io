# Animated Number

A number whose digits roll to their new value when the server changes it.

```elixir
defmodule MyAppWeb.AnimatedNumberBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.AnimatedNumber
  import MyAppWeb.Components.UI.Button

  @impl true
  def update(assigns, socket),
    do: {:ok, socket |> assign(assigns) |> assign_new(:orders, fn -> 962 end)}

  @impl true
  def handle_event("add", %{"by" => by}, socket),
    do: {:noreply, update(socket, :orders, &(&1 + String.to_integer(by)))}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid justify-items-start gap-4">
      <p class="grid gap-1">
        <span class="text-sm text-muted-foreground">Orders today</span>
        <.animated_number
          id={"#{@id}-orders"}
          value={@orders}
          class="text-4xl font-semibold tracking-tight"
        />
      </p>
      <div class="flex gap-2">
        <.button variant="outline" size="sm" phx-click="add" phx-value-by="1" phx-target={@myself}>
          Add one
        </.button>
        <.button variant="outline" size="sm" phx-click="add" phx-value-by="137" phx-target={@myself}>
          Add 137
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

func openAnimatedNumberBasic() Example { return &animatedNumberBasic{orders: 962} }

type animatedNumberBasic struct {
	orders int
}

func (a *animatedNumberBasic) handle(e *Event) {
	if e.Name == "add" {
		a.orders += e.int("by")
	}
}

templ (a *animatedNumberBasic) view() {
	<div id="example" class="grid justify-items-start gap-4">
		<p class="grid gap-1">
			<span class="text-sm text-muted-foreground">Orders today</span>
			@ui.AnimatedNumber(ui.AnimatedNumberProps{
				ID:    "example-orders",
				Value: a.orders,
				Class: "text-4xl font-semibold tracking-tight",
			})
		</p>
		<div class="flex gap-2">
			@ui.Button(ui.ButtonProps{
				Variant: "outline",
				Size:    "sm",
				Attrs:   moja.Attrs(moja.OnClick(moja.Post("add")), templ.Attributes{"phx-value-by": "1"}),
			}) {
				Add one
			}
			@ui.Button(ui.ButtonProps{
				Variant: "outline",
				Size:    "sm",
				Attrs:   moja.Attrs(moja.OnClick(moja.Post("add")), templ.Attributes{"phx-value-by": "137"}),
			}) {
				Add 137
			}
		</div>
	</div>
}
```

## Installation

```bash
mix moja_ui.add animated_number
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## About

Markup and CSS only, no JavaScript. The server renders the new value, and the
digits that changed roll; the ones that did not stay where they are.

    <.animated_number id="orders" value={@orders} />
    <.animated_number id="total" value={@total} class="text-3xl font-semibold" />
    <.animated_number id="rate" value="98.4%" />

`value` is a number or the text to show. An integer gets a comma between the
thousands. Give a decimal number as text, written as you want it read. Only the
digits 0 to 9 roll; a currency, a comma or a sign stands still.

A screen reader hears the whole number, never the digits. A change is not
announced: put the number in a `role="status"` region where it should be.

The digits are counted from the right, so 99 to 100 rolls the units and the
tens and adds a digit in front. The `id` is needed for that. The movement takes
`--motion-slow` and stops under `prefers-reduced-motion`, where the number just
changes.

## API Reference

### `<.animated_number>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | The digits' ids derive from it. |
| `value` (Required) | `any` | `—` | An integer, or the text to show, such as `98.4%`. `nil` shows a dash. |
| `class` | `any` | `nil` | The size and weight of the text. |
| `rest` | `global` | `—` |  |

## API Reference (Go)

### `ui.AnimatedNumber`

`AnimatedNumber(p AnimatedNumberProps)`

AnimatedNumber renders a number whose digits roll to their new value on change.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | ID is required; each digit's id derives from it so patches animate only the digits that changed. |
| `Value` | `any` | Value is an integer (grouped with commas), a string (such as "98.4%"), or nil (shown as an em dash). |
| `Class` | `string` | The size and weight of the text. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: none

No keys of its own. It is not focusable.
