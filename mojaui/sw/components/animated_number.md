# Animated Number

Nambari ambayo tarakimu zake zinazunguka hadi thamani mpya seva inapoibadilisha.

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

## Usakinishaji

```bash
mix moja_ui.add animated_number
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Kuhusu

HTML na CSS tu, hakuna JavaScript. Seva inachora thamani mpya, na tarakimu zilizobadilika zinazunguka; zisizobadilika zinabaki mahali pake.

```heex
<.animated_number id="orders" value={@orders} />
<.animated_number id="total" value={@total} class="text-3xl font-semibold" />
<.animated_number id="rate" value="98.4%" />
```

`value` ni nambari au maandishi ya kuonyesha. Nambari kamili inapata koma kati ya maelfu. Nambari yenye desimali itoe kama maandishi, kama unavyotaka isomwe. Tarakimu 0 hadi 9 pekee ndizo zinazozunguka; sarafu, koma au alama inabaki tuli.

Kisoma skrini kinasikia nambari nzima, si tarakimu moja moja. Badiliko halitangazwi: weka nambari ndani ya eneo la `role="status"` pale inapohitajika.

Tarakimu zinahesabiwa kutoka kulia, kwa hiyo `id` inahitajika. Mwendo unachukua `--motion-slow` na unasimama chini ya `prefers-reduced-motion`; hapo nambari inabadilika tu.

## Marejeo ya API

### `<.animated_number>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | inahitajika. Vitambulisho vya tarakimu vinatokana nayo. |
| `value` (Inahitajika) | `any` | `—` | nambari kamili, au maandishi ya kuonyesha kama `98.4%`. `nil` inaonyesha kistari. |
| `class` | `any` | `nil` | ukubwa na uzito wa maandishi. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `span`. |

## Marejeo ya API (Go)

### `ui.AnimatedNumber`

`AnimatedNumber(p AnimatedNumberProps)`

AnimatedNumber renders a number whose digits roll to their new value on change.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | inahitajika. Vitambulisho vya tarakimu vinatokana nayo. |
| `Value` | `any` | Value is an integer (grouped with commas), a string (such as "98.4%"), or nil (shown as an em dash). |
| `Class` | `string` | ukubwa na uzito wa maandishi. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Haipati kitovu cha kibodi.
