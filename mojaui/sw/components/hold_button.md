# Hold Button

Kitufe kinachofanya kazi baada tu ya kushikiliwa, kwa jambo ambalo ni gumu kulirudisha.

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

## Usakinishaji

```bash
mix moja_ui.add hold_button
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Kuhusu

```heex
<.hold_button id="delete-order" on_confirm="delete">Shikilia kufuta</.hold_button>
```

Rangi inajaza kitufe kinaposhikiliwa, kwa kidole, kipanya, `Enter` au `Space`. Ukiachia kabla ya mwisho inarudi, na hakuna kinachotokea. Maandishi yaseme kwamba kinashikiliwa.

Mtu asiyeweza kushikilia hajafungiwa nje: teknolojia saidizi inayotuma mbofyo wa kawaida (kisoma skrini, udhibiti wa sauti) inapata hatua ya pili. Mbofyo wa kwanza unasema "Bonyeza tena kuthibitisha", na wa pili ndani ya sekunde tano unathibitisha.

Ni kinga dhidi ya kuteleza, si swali. Pale mtu anapohitaji kusoma kitakachopotea, tumia `alert_dialog`.

Ujazo unaonyesha muda uliobaki, kwa hiyo unabaki hata chini ya `prefers-reduced-motion`.

## Marejeo ya API

### `<.hold_button>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | inahitajika na hook. |
| `on_confirm` (Inahitajika) | `any` | `—` | jina la tukio au `%JS{}`, hutekelezwa mara moja kinaposhikiliwa hadi mwisho. |
| `target` | `any` | `nil` | `phx-target` ya `on_confirm`. |
| `duration` | `integer` | `1200` | muda wa kushikilia, kwa milisekunde. Kawaida ni 1200. |
| `variant` | `string` | `"outline"` | As on `button`. |
| `size` | `string` | `"default"` | As on `button`. |
| `tone` | `"destructive" \| "primary"` | `"destructive"` | rangi ya kujaza: `destructive` au `primary`. |
| `again_text` | `string` | `nil` | husemwa baada ya mbofyo wa kawaida. |
| `class` | `any` | `nil` | madarasa ya ziada. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye `button`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maandishi, kama "Shikilia kufuta". |

## Marejeo ya API (Go)

### `ui.HoldButton`

`HoldButton(p HoldButtonProps)`

HoldButton is a button that acts only after it has been held.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | inahitajika na hook. |
| `OnConfirm` | `moja.JS` | OnConfirm runs once when held to the end. |
| `Duration` | `int` | muda wa kushikilia, kwa milisekunde. Kawaida ni 1200. |
| `Variant` | `string` | Variant is as on Button, outline by default. |
| `Size` | `string` | Size is as on Button, default by default. |
| `Tone` | `string` | rangi ya kujaza: `destructive` au `primary`. |
| `AgainText` | `string` | husemwa baada ya mbofyo wa kawaida. |
| `Disabled` | `bool` | Kama kimezimwa. |
| `Class` | `string` | madarasa ya ziada. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: Button

| Kitufe | Kitendo |
| --- | --- |
| `Enter` | Kikishikiliwa hadi mwisho, kinathibitisha |
| `Space` | Kikishikiliwa hadi mwisho, kinathibitisha |
| `Escape` | Kinarudisha ushikiliaji ulioanza |
