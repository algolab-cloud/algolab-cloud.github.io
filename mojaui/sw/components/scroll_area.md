# Scroll Area

Eneo linalosogeza maudhui yake, linaloweza kufikiwa kwa kibodi na lenye jina, na upau mwembamba wa kusogeza wenye rangi za mandhari.

```elixir
defmodule MyAppWeb.ScrollAreaTags do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ScrollArea

  @impl true
  def render(assigns) do
    assigns = assign(assigns, :tags, for(n <- 50..1//-1, do: "v1.2.0-beta.#{n}"))

    ~H"""
    <div id={@id} class="p-6">
      <.scroll_area
        id="scroll-tags"
        label="Release tags"
        class="h-72 w-48 rounded-md border"
      >
        <div class="p-4">
          <h2 class="mb-4 text-sm leading-none font-medium">Tags</h2>
          <ul>
            <li :for={tag <- @tags} class="border-b py-2 text-sm last:border-b-0">{tag}</li>
          </ul>
        </div>
      </.scroll_area>
    </div>
    """
  end
end
```

```templ
package main

import (
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ scrollAreaTags() {
	<div id="example" class="p-6">
		@ui.ScrollArea(ui.ScrollAreaProps{
			ID: "scroll-tags", Label: "Release tags", Class: "h-72 w-48 rounded-md border",
		}) {
			<div class="p-4">
				<h2 class="mb-4 text-sm leading-none font-medium">Tags</h2>
				<ul>
					for n := 50; n >= 1; n-- {
						<li class="border-b py-2 text-sm last:border-b-0">{ "v1.2.0-beta." + strconv.Itoa(n) }</li>
					}
				</ul>
			</div>
		}
	</div>
}
```

## Usakinishaji

```bash
mix moja_ui.add scroll_area
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

Lipe eneo ukubwa na `label`, ili watumiaji wa kibodi waweze kulifikia na kulisogeza.

```heex
<.scroll_area id="notes" label="Kumbukumbu za simu" class="h-72 w-64 rounded-md border">
  <div class="p-4">Kumbukumbu</div>
</.scroll_area>
```

Tumia `orientation="horizontal"` au `"both"` kwa maudhui mapana.

## Mifano

### Mlalo

Safu inayosogea kando.

```elixir
defmodule MyAppWeb.ScrollAreaImages do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ScrollArea

  @impl true
  def render(assigns) do
    # Tinted tiles stand in for pictures, so the example needs no image files.
    assigns =
      assign(assigns, :tiles, [
        {"Sunrise", "bg-chart-1/40"},
        {"Market", "bg-chart-2/40"},
        {"Harbour", "bg-chart-3/40"},
        {"Savanna", "bg-chart-4/40"},
        {"Mountain", "bg-chart-5/40"},
        {"Coast", "bg-accent"}
      ])

    ~H"""
    <div id={@id} class="p-6">
      <.scroll_area
        id="scroll-images"
        orientation="horizontal"
        label="Pictures"
        class="w-96 max-w-full rounded-md border whitespace-nowrap"
      >
        <div class="flex w-max gap-4 p-4">
          <figure :for={{name, color} <- @tiles} class="shrink-0">
            <div role="img" aria-label={name} class={["h-40 w-32 rounded-md", color]}></div>
            <figcaption class="pt-2 text-xs text-muted-foreground">{name}</figcaption>
          </figure>
        </div>
      </.scroll_area>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ scrollAreaImages() {
	{{
		tiles := []struct{ name, color string }{
			{"Sunrise", "bg-chart-1/40"},
			{"Market", "bg-chart-2/40"},
			{"Harbour", "bg-chart-3/40"},
			{"Savanna", "bg-chart-4/40"},
			{"Mountain", "bg-chart-5/40"},
			{"Coast", "bg-accent"},
		}
	}}
	<div id="example" class="p-6">
		@ui.ScrollArea(ui.ScrollAreaProps{
			ID:          "scroll-images",
			Orientation: "horizontal",
			Label:       "Pictures",
			Class:       "w-96 max-w-full rounded-md border whitespace-nowrap",
		}) {
			<div class="flex w-max gap-4 p-4">
				for _, tile := range tiles {
					<figure class="shrink-0">
						<div role="img" aria-label={ tile.name } class={ "h-40 w-32 rounded-md " + tile.color }></div>
						<figcaption class="pt-2 text-xs text-muted-foreground">{ tile.name }</figcaption>
					</figure>
				}
			</div>
		}
	</div>
}
```

### Paneli ya ujumbe

Kichwa kinabaki huku orodha chini yake ikisogea.

```elixir
defmodule MyAppWeb.ScrollAreaChat do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ScrollArea

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-sm rounded-xl border">
      <p class="border-b px-4 py-3 text-sm font-medium">Call notes</p>
      <.scroll_area id={"#{@id}-notes"} label="Call notes" class="h-64">
        <ul class="grid gap-3 p-4 text-sm">
          <li :for={n <- 1..14} class="flex justify-between gap-4">
            <span>Asked about the delivery day</span>
            <span class="text-muted-foreground tabular-nums">{n}</span>
          </li>
        </ul>
      </.scroll_area>
    </div>
    """
  end
end
```

```templ
package main

import (
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ scrollAreaChat() {
	<div id="example" class="w-full max-w-sm rounded-xl border">
		<p class="border-b px-4 py-3 text-sm font-medium">Call notes</p>
		@ui.ScrollArea(ui.ScrollAreaProps{ID: "example-notes", Label: "Call notes", Class: "h-64"}) {
			<ul class="grid gap-3 p-4 text-sm">
				for n := 1; n <= 14; n++ {
					<li class="flex justify-between gap-4">
						<span>Asked about the delivery day</span>
						<span class="text-muted-foreground tabular-nums">{ strconv.Itoa(n) }</span>
					</li>
				}
			</ul>
		}
	</div>
}
```

### Kivuli palipo na zaidi

Kivuli kinaondoka mwisho wa maudhui. Upau unaweza kufichwa hapo.

```elixir
defmodule MyAppWeb.ScrollAreaEdges do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ScrollArea

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-md gap-6">
      <.scroll_area
        id={"#{@id}-rows"}
        edges="shadow"
        class="h-48 rounded-md border"
        label="Orders"
      >
        <ul class="divide-y px-4 text-sm">
          <li :for={n <- 1040..1056} class="py-2">
            {gettext("Order %{number}", number: n)}
          </li>
        </ul>
      </.scroll_area>
      <.scroll_area
        id={"#{@id}-row"}
        orientation="horizontal"
        edges="shadow"
        scrollbar="none"
        label="Villages"
      >
        <ul class="flex w-max gap-6 px-2 py-3 text-sm">
          <li :for={n <- 1..16}>{gettext("Village %{n}", n: n)}</li>
        </ul>
      </.scroll_area>
    </div>
    """
  end
end
```

```templ
package main

import (
	"fmt"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ scrollAreaEdges() {
	<div id="example" class="grid w-full max-w-md gap-6">
		@ui.ScrollArea(ui.ScrollAreaProps{
			ID: "example-rows", Edges: "shadow", Class: "h-48 rounded-md border", Label: "Orders",
		}) {
			<ul class="divide-y px-4 text-sm">
				for n := 1040; n <= 1056; n++ {
					<li class="py-2">{ fmt.Sprintf("Order %v", n) }</li>
				}
			</ul>
		}
		@ui.ScrollArea(ui.ScrollAreaProps{
			ID: "example-row", Orientation: "horizontal", Edges: "shadow", Scrollbar: "none", Label: "Villages",
		}) {
			<ul class="flex w-max gap-6 px-2 py-3 text-sm">
				for n := 1; n <= 16; n++ {
					<li>{ fmt.Sprintf("Village %v", n) }</li>
				}
			</ul>
		}
	</div>
}
```

### Kulia kwenda kushoto

Upau wa kusogeza unahamia kushoto.

```elixir
defmodule MyAppWeb.ScrollAreaRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.ScrollArea

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" lang="ar">
      <.scroll_area id={"#{@id}-list"} label="المدن" class="h-56 w-48 rounded-md border">
        <ul class="p-4 text-sm">
          <li
            :for={
              city <- [
                "دار السلام",
                "دودوما",
                "أروشا",
                "مبيا",
                "موانزا",
                "تانغا",
                "موروغورو",
                "كيغوما",
                "طابورا",
                "سينغيدا"
              ]
            }
            class="border-b py-2"
          >
            {city}
          </li>
        </ul>
      </.scroll_area>
    </div>
    """
  end
end
```

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ scrollAreaRtl() {
	{{ cities := []string{"دار السلام", "دودوما", "أروشا", "مبيا", "موانزا", "تانغا", "موروغورو", "كيغوما", "طابورا", "سينغيدا"} }}
	<div id="example" dir="rtl" lang="ar">
		@ui.ScrollArea(ui.ScrollAreaProps{ID: "example-list", Label: "المدن", Class: "h-56 w-48 rounded-md border"}) {
			<ul class="p-4 text-sm">
				for _, city := range cities {
					<li class="border-b py-2">{ city }</li>
				}
			</ul>
		}
	</div>
}
```

## Kuhusu

Maandishi ya HTML tu, hakuna JavaScript, na hakuna upau wa kusogeza wa kwetu. Ni kipengele cha kawaida chenye `overflow: auto` na sifa za kawaida `scrollbar-width` na `scrollbar-color`, kwa hiyo usogezaji wa kivinjari chenyewe (gurudumu, mguso, vitufe) unahifadhiwa. Hii inatofautiana na ile ya shadcn, inayochora upau wake kwa Radix.

```heex
<.scroll_area class="h-72 w-48 rounded-md border" label="Lebo">
  <div class="p-4">…</div>
</.scroll_area>
```

Lipe eneo ukubwa (`h-72`, `max-h-96`, `w-96`); linasogeza maudhui yakiwa makubwa kuliko eneo. `orientation` huchagua mhimili: `vertical` (kawaida), `horizontal` au `both`.

Eneo linaweza kupewa kitovu (`tabindex="0"`) na lina jina (`role="region"` pamoja na `aria-label`), kwa hiyo mtu anayetumia kibodi anaweza kulisogeza kwa vitufe vya mishale (na eneo la wima pia kwa `Page Up`, `Page Down`, `Home` na `End`), na msomaji wa skrini hutaja ni nini. `label` kwa kawaida ni "Eneo linaloweza kusogezwa" lililotafsiriwa; weka jina mahususi zaidi ukurasa ukiwa na maeneo kadhaa.

`edges="shadow"` huchora kivuli laini ukingoni wakati kuna zaidi ya kuona, na hukiondoa mwisho. Ni CSS tu. Kinakaa juu ya rangi ya ukurasa; kwenye uso mwingine utaje: `class="[--scroll-surface:var(--card)]"`. Kitu kisichopitisha mwanga hukifunika, kwa hiyo kinafaa maandishi na mistari, si ukuta wa picha.

`scrollbar="none"` huficha upau, na eneo bado husogea kwa kila njia. Itumie pamoja na `edges="shadow"`. `auto` ni upau wa kivinjari chenyewe.

## Marejeo ya API

### `<.scroll_area>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `orientation` | `"vertical" \| "horizontal" \| "both"` | `"vertical"` | mhimili unaosogeza: `vertical`, `horizontal` au `both`. |
| `edges` | `"none" \| "shadow"` | `"none"` | `shadow` huchora kivuli laini ukingoni wakati kuna zaidi ya kuona. Kawaida ni `none`. |
| `scrollbar` | `"thin" \| "none" \| "auto"` | `"thin"` | `thin` (kawaida), `none` huficha upau, `auto` ni wa kivinjari chenyewe. |
| `label` | `string` | `nil` | jina la eneo kwa teknolojia saidizi (`aria-label`). Kwa kawaida ni "Eneo linaloweza kusogezwa" lililotafsiriwa. |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. Lipe eneo ukubwa hapa. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele cha eneo. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | maudhui yanayosogezwa. |

## Marejeo ya API (Go)

### `ui.ScrollArea`

`ScrollArea(p ScrollAreaProps)`

ScrollArea renders a focusable, named region that scrolls its content.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `Orientation` | `string` | mhimili unaosogeza: `vertical`, `horizontal` au `both`. |
| `Edges` | `string` | `shadow` huchora kivuli laini ukingoni wakati kuna zaidi ya kuona. Kawaida ni `none`. |
| `Scrollbar` | `string` | `thin` (kawaida), `none` huficha upau, `auto` ni wa kivinjari chenyewe. |
| `Label` | `string` | jina la eneo kwa teknolojia saidizi (`aria-label`). Kwa kawaida ni "Eneo linaloweza kusogezwa" lililotafsiriwa. |
| `Class` | `string` | madarasa ya ziada, yanaunganishwa mwisho. Lipe eneo ukubwa hapa. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Tab` | Huhamisha kitovu ndani ya eneo na nje yake |
| `ArrowUp`, `ArrowDown`, `ArrowLeft`, `ArrowRight` | Husogeza eneo lenye kitovu kidogo kwenye mhimili unaosogezwa |
| `PageUp`, `PageDown`, `Space`, `Home`, `End` | Husogeza eneo la wima kwa ukurasa mmoja, au hadi mwanzo au mwisho |
