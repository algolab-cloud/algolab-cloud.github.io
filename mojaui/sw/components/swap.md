# Swap

Moja kati ya maudhui kadhaa mahali pamoja, yenye mwendo mdogo inapobadilika.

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

## Usakinishaji

```bash
mix moja_ui.add swap
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

Kipe kila kipengele `value`, na swap `value` ya kile kinachoonekana. Ni ya seva.

```heex
<.swap value="on">
  <:item value="on"><.icon name="bell" /></:item>
  <:item value="off"><.icon name="x" /></:item>
</.swap>
```

`effect` inasema jinsi inavyobadilika: `fade`, `scale` au `slide`.

```heex
<.swap value="saved" effect="slide" align="start">
  <:item value="editing">Haijahifadhiwa</:item>
  <:item value="saved">Imehifadhiwa</:item>
</.swap>
```

## Jina la kitufe

Kipengele kisichoonekana hakisomwi. Ndani ya kitufe chenye `aria-label`, badilisha jina hilo pamoja na `value`. Pale badiliko lenyewe ni habari, weka swap ndani ya eneo la `role="status"`.

## Swap au button

`button/1` tayari ina hili kwa hali zake yenyewe: weka `state` yake.

## Kuhusu

```heex
<.swap value={if @muted, do: "off", else: "on"}>
  <:item value="on"><.icon name="bell" /></:item>
  <:item value="off"><.icon name="x" /></:item>
</.swap>
```

HTML na CSS tu, hakuna JavaScript. Kila kipengele kiko kwenye ukurasa tangu mwanzo, mahali pamoja, kwa hiyo nafasi ina ukubwa wa kikubwa zaidi na hakuna kinachosogea kando yake. Visivyoonekana havisomwi na kisoma skrini na havipati kitovu.

`value` ni ya seva. `effect` inasema jinsi inavyobadilika: `fade`, `scale` (kwa aikoni) au `slide`.

Ndani ya kitufe chenye jina lake (`aria-label`), badilisha na jina hilo pia. Pale badiliko lenyewe ni habari, iweke ndani ya eneo la `role="status"`.

## Marejeo ya API

### `<.swap>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` |  |
| `value` (Inahitajika) | `any` | `—` | `value` ya kipengele kinachoonekana. |
| `effect` | `"fade" \| "scale" \| "slide"` | `"scale"` | `fade`, `scale` au `slide`. |
| `align` | `"start" \| "center" \| "end"` | `"center"` | mahali pa kipengele chembamba: `start`, `center` au `end`. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `item` (Inahitajika) | `value`, `class` | maudhui moja, yenye `value` na `class`. |

## Marejeo ya API (Go)

### `ui.Swap`

`Swap(p SwapProps)`

Swap displays one of several contents in a fixed-size cell with a transition.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Value` | `string` | `value` ya kipengele kinachoonekana. |
| `Effect` | `string` | `fade`, `scale` au `slide`. |
| `Align` | `string` | mahali pa kipengele chembamba: `start`, `center` au `end`. |
| `Items` | `[]SwapItem` |  |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.SwapItem`

SwapItem is one content in a Swap.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Value` | `string` |  |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Content` | `templ.Component` |  |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Haipati kitovu cha kibodi.
