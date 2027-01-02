# Hold Button

A button that acts only after it has been held, for something that is hard to undo.

```elixir
defmodule MyAppWeb.HoldButtonBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.HoldButton
  import MyAppWeb.Components.UI.Icon

  @impl true
  def update(assigns, socket),
    do: {:ok, socket |> assign(assigns) |> assign_new(:deleted, fn -> 0 end)}

  @impl true
  def handle_event("delete", _params, socket), do: {:noreply, update(socket, :deleted, &(&1 + 1))}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid justify-items-start gap-3">
      <.hold_button id={"#{@id}-hold"} on_confirm="delete" target={@myself}>
        <.icon name="trash-2" /> Hold to delete
      </.hold_button>
      <p role="status" class="text-sm text-muted-foreground tabular-nums">
        Deleted: {@deleted}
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
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openHoldButtonBasic() Example { return &holdButtonBasic{} }

type holdButtonBasic struct {
	deleted int
}

func (h *holdButtonBasic) handle(e *Event) {
	if e.Name == "delete" {
		h.deleted++
	}
}

templ (h *holdButtonBasic) view() {
	<div id="example" class="grid justify-items-start gap-3">
		@ui.HoldButton(ui.HoldButtonProps{
			ID:        "example-hold",
			OnConfirm: moja.Post("delete"),
		}) {
			@ui.Icon(ui.IconProps{Name: "trash-2"})
			{ " " }
			Hold to delete
		}
		<p role="status" class="text-sm text-muted-foreground tabular-nums">
			Deleted: { strconv.Itoa(h.deleted) }
		</p>
	</div>
}
```

## Installation

```bash
mix moja_ui.add hold_button
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## About

<.hold_button id="delete-order" on_confirm="delete">Hold to delete</.hold_button>

A colour fills the button while it is held, with a finger, the mouse, `Enter` or
`Space`. Letting go before the end takes it back, and nothing happens. The text
should say that it is to be held.

A person who cannot hold is not shut out: assistive technology that sends a plain
click (a screen reader, voice control) gets a second step instead. The first click
says "Press again to confirm", and a second one within five seconds confirms.

It is a guard against a slip, not a question. Where the person has to read what
will be lost, use an `alert_dialog`.

The filling shows how long is left, so it stays under `prefers-reduced-motion`.

## API Reference

### `<.hold_button>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | The hook needs it. |
| `on_confirm` (Required) | `any` | `—` | Event name or `%JS{}`, run once when it has been held to the end. |
| `target` | `any` | `nil` | `phx-target` for `on_confirm`. |
| `duration` | `integer` | `1200` | How long to hold, in milliseconds. |
| `variant` | `string` | `"outline"` | As on `button`. |
| `size` | `string` | `"default"` | As on `button`. |
| `tone` | `"destructive" \| "primary"` | `"destructive"` | The colour that fills it. |
| `again_text` | `string` | `nil` | Said after a plain click. Defaults to "Press again to confirm". |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `inner_block` (Required) |  | Say that it is held: "Hold to delete". |

## API Reference (Go)

### `ui.HoldButton`

`HoldButton(p HoldButtonProps)`

HoldButton is a button that acts only after it has been held.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | ID is required by the hook. |
| `OnConfirm` | `moja.JS` | OnConfirm runs once when held to the end. |
| `Duration` | `int` | Duration is how long to hold in milliseconds, 1200 when 0. |
| `Variant` | `string` | Variant is as on Button, outline by default. |
| `Size` | `string` | Size is as on Button, default by default. |
| `Tone` | `string` | destructive (default) or primary. |
| `AgainText` | `string` | AgainText is announced after a plain click. Defaults to "Press again to confirm". |
| `Disabled` | `bool` | Whether it is switched off. |
| `Class` | `string` | More classes. They win over its own. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

## Keyboard

Pattern: Button

| Key | Action |
| --- | --- |
| `Enter` | Held to the end, confirms |
| `Space` | Held to the end, confirms |
| `Escape` | Takes a started hold back |
